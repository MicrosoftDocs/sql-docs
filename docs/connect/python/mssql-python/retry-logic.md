---
title: Retry Logic and Connection Resiliency with mssql-python
description: Learn how to implement robust retry logic and handle transient failures when connecting to SQL Server and Azure SQL using the mssql-python driver.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: sumitsar, spaitandi
ms.date: 12/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Retry logic and connection resiliency with mssql-python

Transient failures are temporary errors that can occur when connecting to SQL Server and Azure SQL through the mssql-python driver. These errors often resolve on their own:

- Network connectivity blips.
- Server resource constraints.
- Azure SQL throttling.
- Failover events.

Implementing retry logic improves application reliability, especially for cloud-hosted databases.

Don't use retries to hide configuration or coding mistakes. A missing database, bad credentials, or exhausted connection pool needs a fix, not another attempt.

With pooling and the default `msodbcsql18` provider, the driver temporarily applies a native connection-operation timeout during validation of a reused connection: the positive login timeout, or 15 seconds when the login timeout is zero or unspecified. This isn't a total validation or checkout deadline. Multiple native operations, cleanup, and opening a replacement connection can add time. If validation fails, the driver attempts a replacement instead of waiting on each remaining idle connection. This recovery doesn't replay your statements or retry pool exhaustion. For more information, see [Connection pooling](connection-pooling.md).

## Built-in connection retry

Starting with version 1.19.0, `connect()` can retry a failed connection attempt for you. Pass a `RetryPolicy` as the `retry_policy` argument:

```python
import mssql_python

policy = mssql_python.RetryPolicy(max_attempts=5, base_delay=0.5, max_delay=10.0)
conn = mssql_python.connect(connection_string, retry_policy=policy)
```

Without a policy, `connect()` makes one attempt, the same as earlier versions. Passing anything other than a `RetryPolicy` or `None` raises `TypeError`. The `Connection` constructor accepts the same argument.

`RetryPolicy` takes these arguments:

| Argument | Default | Description |
| --- | --- | --- |
| `max_attempts` | `3` | Total number of tries, including the first. `1` means never retry. |
| `backoff` | `"exponential"` | `"exponential"` doubles the delay after each failed attempt. `"fixed"` waits `base_delay` every time. |
| `base_delay` | `1.0` | Seconds to wait before the second attempt, before jitter. |
| `max_delay` | `30.0` | Upper limit in seconds for any single delay. Must be at least `base_delay`. |
| `jitter` | `True` | Multiplies each delay by a random factor from 0 up to 1, so many clients don't reconnect at the same moment. A delay can be shorter than `base_delay`, or zero. |
| `retriable_sqlstates` | `None` | The SQLSTATE codes to retry. `None` uses the default set. |

Delays can be from 0 through 86,400 seconds. The driver checks every argument when you create the policy and raises `ValueError` for an invalid value. A policy can't be changed after you create it, so you can share one policy across connections.

By default, the policy retries these SQLSTATE codes: `HYT00`, `HYT01`, `08001`, `08S01`, `08007`, `40001`, and `40003`. These codes are the transient signals listed in [Reliable transient signals](#reliable-transient-signals). The default set doesn't include `08004` (server rejected the connection), because the server answered and refused.

The default policy also retries a connection attempt that fails with one of these Azure SQL engine errors: `10928`, `10929`, `40197`, `40501`, `40613`, `49918`, `49919`, and `49920`. The driver checks the `native_error` number, so other errors that share the same SQLSTATE aren't retried.

To retry a different set, pass a list or set of five-character codes. Your set replaces the default set instead of adding to it, and it turns off the Azure SQL engine error check. Codes are case-insensitive. Passing a single string, such as `"08S01"`, raises `ValueError`.

```python
policy = mssql_python.RetryPolicy(
    max_attempts=4,
    backoff="fixed",
    base_delay=2.0,
    retriable_sqlstates={"HYT00", "08001", "08S01"},
)
```

The policy behaves as follows:

- It retries only the connection attempt. Cursors on the connection don't inherit it. To retry statements, give the cursor its own policy, as described in [Built-in statement retry](#built-in-statement-retry). For transactions, use the patterns later in this article.
- It retries only errors that come from the native connection attempt with a SQLSTATE in the set or, with the default set, one of the Azure SQL engine errors listed earlier. Other errors, such as a failure in your token provider, are raised right away with their original type.
- The driver parses the connection string once. A token that the Python layer gets, from `token_provider`, `Authentication=ActiveDirectoryDefault`, or a token in `attrs_before`, is acquired once and reused for every attempt. With managed identity, interactive, and device code authentication, the driver might get a new token for each attempt.
- The login timeout applies to each attempt separately. The total time is about the sum of the attempt timeouts plus the delays.
- The driver logs each retry, and the final failure after a retry, at the `WARNING` level. These messages appear after you call `setup_logging()`. For more information, see [Enable driver logging](troubleshooting.md#enable-driver-logging).

Azure SQL throttling errors usually arrive with SQLSTATE `42000`, which also covers syntax errors and permission errors. Don't add `42000` to `retriable_sqlstates`. To handle throttling after the connection opens, use the patterns in [Azure SQL throttling](#azure-sql-throttling-best-effort).

## Built-in statement retry

A cursor can retry a statement that fails with a transient error. Connect with autocommit on, and pass a `RetryPolicy` to `cursor()`:

```python
import mssql_python

conn = mssql_python.connect(connection_string, autocommit=True)
policy = mssql_python.RetryPolicy(max_attempts=5, backoff="fixed", base_delay=1.0)
cursor = conn.cursor(retry_policy=policy)

cursor.execute("UPDATE dbo.Inventory SET Qty = Qty - 1 WHERE ID = ?", 42)
```

If the `UPDATE` waits on a lock longer than the session's `LOCK_TIMEOUT`, the server returns error `1222`. The cursor waits up to one second, because the policy adds random jitter by default, and runs the statement again, up to five tries in total. When the lock clears, `execute()` returns normally and your code doesn't see the failed attempts.

To set a policy for one call, pass `retry_policy` to `execute()`. It overrides the cursor's policy for that call only. To make a single attempt on a cursor that has a policy, pass `RetryPolicy(max_attempts=1)`. Passing `None` uses the cursor's policy.

```python
cursor.execute(
    "UPDATE dbo.Inventory SET Qty = Qty - 1 WHERE ID = ?",
    42,
    retry_policy=mssql_python.RetryPolicy(max_attempts=1),
)
```

A statement is retried only when all these conditions are true:

- The connection is in autocommit mode when the statement fails. With autocommit off, the driver can't tell what the failure did to the open transaction, so it raises the error right away. Retry the whole transaction in your code instead. The driver can't see a transaction that you open in SQL with `BEGIN TRANSACTION` or `SET IMPLICIT_TRANSACTIONS ON`. After a deadlock rolls back that transaction, the driver reruns only the failed statement, so don't use a retry policy with those transactions.
- The error's SQLSTATE is in the policy's `retriable_sqlstates`. Class `08` codes, `HYT01`, and `40003` are never retried on the same connection, because the connection itself is suspect. If the set includes `HYT00`, which the default set does, lock timeout error `1222` is also retried.
- The error isn't one of the Azure SQL engine errors listed in [Built-in connection retry](#built-in-connection-retry). Those errors need a new connection. The cursor doesn't reconnect.

A policy that you pass to `connect()` doesn't apply to statements. `Connection.execute()` never retries, because it runs on a new cursor without a policy. `bulkcopy()` doesn't retry. Retry covers running the statement only. Errors from fetching rows, or from moving past leading results with `skip_non_query_results=True`, aren't retried.

> [!IMPORTANT]
> A retried statement runs again from its beginning. Autocommit doesn't make a statement run exactly once. In a batch or stored procedure, statements that completed before the failure run again. A query timeout can also arrive after the server committed the statement. For writes that must not repeat, use an idempotency key, or check what was committed before you run the statement again.

Each attempt gets its own query timeout, so the total time is about the sum of the timeouts plus the delays. Table-valued parameter rows from an iterator are never retried, because the first attempt used them up. Rows that you pass as a list or tuple are sent again. If you call `cursor.cancel()` from another thread during a delay, the statement doesn't run again, and `execute()` raises `OperationalError` with SQLSTATE `HY008`. The original error is its `__cause__`.

The driver logs each retry at the `WARNING` level, without the SQL text or parameter values.

## Identify transient errors

Starting with version 1.19.0, every exception that comes from an ODBC diagnostic record has `sqlstate` and `native_error` attributes. `native_error` contains the SQL Server engine error number, such as `1205` or `40501`. For more information, see [SQLSTATE and native error number](error-handling.md#sqlstate-and-native-error-number).

Earlier versions don't expose the engine error number as an attribute. In every version, the driver maps SQLSTATE codes to a fixed set of PEP 249 exception subclasses (`OperationalError`, `ProgrammingError`, and so on) and to standardized English text in the `driver_error` attribute. The examples in this article use that combination as the basis for transient classification, so they work with every version.

### Reliable transient signals

The following SQLSTATE values come through as `OperationalError` and indicate a condition worth retrying. The right-hand column shows the exact `driver_error` text set by the driver:

| SQLSTATE | `driver_error` text | Condition |
| --- | --- | --- |
| `HYT00` | `Timeout expired` | Statement-level timeout. |
| `HYT01` | `Connection timeout expired` | Connect-time timeout. |
| `08001` | `Client unable to establish connection` | Couldn't open a connection. |
| `08S01` | `Communication link failure` | Network drop, server reset, TCP failure. |
| `08007` | `Connection failure during transaction` | Connection lost mid-transaction. |
| `40001` | `Serialization failure` | Deadlock victim. |
| `40003` | `Statement completion unknown` | Indeterminate transaction state. |

```python
import mssql_python


TRANSIENT_DRIVER_ERRORS = frozenset({
    "Timeout expired",
    "Connection timeout expired",
    "Client unable to establish connection",
    "Communication link failure",
    "Connection failure during transaction",
    "Serialization failure",
    "Statement completion unknown",
})


def is_transient_error(error: BaseException) -> bool:
    """Return True if the exception represents a retryable transient failure.

    Classification is based on the driver's PEP 249 exception subclass and
    on the standardized `driver_error` text that mssql-python sets from
    the SQLSTATE returned by the server.
    """
    if isinstance(error, mssql_python.OperationalError):
        return getattr(error, "driver_error", "") in TRANSIENT_DRIVER_ERRORS
    return False
```

### Azure SQL throttling (best-effort)

Azure SQL throttling errors (`40197`, `40501`, `40613`, `49918`, `49919`, `49920`, and related codes) typically come through with SQLSTATE `42000`, which mssql-python maps to `ProgrammingError`. Starting with version 1.19.0, check the `native_error` attribute for the engine error number. In earlier versions, the only signal is the server message text in the `ddbc_error` attribute.

When `native_error` isn't set, check `ddbc_error` for known numbers and for the standard English error 40501 message. The number can be absent, and the message text isn't a stable contract. Localized or differently formatted diagnostics might not match:

```python
import re

# Azure SQL throttling and reconfiguration error numbers.
AZURE_THROTTLING_ERRORS = frozenset({
    40197, 40501, 40540, 40613, 40680, 49918, 49919, 49920, 10928, 10929,
})

_ERROR_NUMBER_RE = re.compile(r"\b(?:Error|Msg)\s+(\d+)\b")
_AZURE_40501_MESSAGE = "The service is currently busy. Retry the request after 10 seconds."


def is_azure_throttling(error: BaseException) -> bool:
    """Best-effort detection of Azure SQL throttling."""
    if not isinstance(error, mssql_python.ProgrammingError):
        return False
    native_error = getattr(error, "native_error", None)  # Version 1.19.0 and later
    if native_error is not None:
        return native_error in AZURE_THROTTLING_ERRORS
    ddbc_text = getattr(error, "ddbc_error", "") or ""
    return (
        _AZURE_40501_MESSAGE in ddbc_text
        or any(int(m) in AZURE_THROTTLING_ERRORS for m in _ERROR_NUMBER_RE.findall(ddbc_text))
    )


def is_retryable(error: BaseException) -> bool:
    return is_transient_error(error) or is_azure_throttling(error)
```

### What not to retry

Examples of errors that should fail fast instead of retrying include invalid credentials (`OperationalError` with driver text `Invalid authorization specification`), a missing database or insufficient permissions, syntax errors (`ProgrammingError`), missing objects, and connection pool exhaustion. The `is_transient_error` function above excludes all of these by construction.

## Basic retry decorator

### Simple retry with fixed delay

A decorator that retries the wrapped function a fixed number of times with a constant delay:

```python
import time
import functools
import mssql_python

def retry_on_failure(max_retries: int = 3, delay: float = 1.0):
    """Decorator to retry database operations on transient failures."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except mssql_python.Error as e:
                    last_exception = e
                    if not is_transient_error(e) or attempt == max_retries:
                        raise
                    print(f"Attempt {attempt + 1} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
            raise last_exception
        return wrapper
    return decorator

# Usage
@retry_on_failure(max_retries=3, delay=2.0)
def get_user(cursor, user_id: int):
    cursor.execute("SELECT * FROM Person.Person WHERE BusinessEntityID = %(id)s", {"id": user_id})
    return cursor.fetchone()
```

### Exponential backoff

Increase the delay between retries exponentially with optional jitter to spread out concurrent retries:

```python
import time
import random

def retry_with_backoff(max_retries: int = 5, 
                       base_delay: float = 1.0,
                       max_delay: float = 30.0,
                       jitter: bool = True):
    """Retry with exponential backoff and optional jitter."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except mssql_python.Error as e:
                    last_exception = e
                    if not is_transient_error(e) or attempt == max_retries:
                        raise
                    
                    # Calculate delay with exponential backoff
                    delay = min(base_delay * (2 ** attempt), max_delay)
                    if jitter:
                        delay = delay * (0.5 + random.random())
                    
                    print(f"Attempt {attempt + 1} failed. Retrying in {delay:.2f}s...")
                    time.sleep(delay)
            raise last_exception
        return wrapper
    return decorator

@retry_with_backoff(max_retries=5, base_delay=1.0, max_delay=30.0)
def execute_query(cursor, query: str, params: dict):
    cursor.execute(query, params)
    return cursor.fetchall()
```

## Connection retry class

### Resilient connection manager

A connection wrapper that handles both retry and automatic reconnection:

```python
import mssql_python
import time
import logging

# This example uses is_transient_error from the "Identify transient errors"
# section earlier in this article. Include that helper in your module.

# Configure logging so the retry and reconnect messages are visible
logging.basicConfig(level=logging.INFO)

class ResilientConnection:
    """Connection wrapper with automatic retry and reconnection."""
    
    def __init__(self, connection_string: str, max_retries: int = 5,
                 base_delay: float = 1.0, max_delay: float = 60.0):
        self.connection_string = connection_string
        self.max_retries = max_retries
        self.base_delay = base_delay
        self.max_delay = max_delay
        self._conn = None
        self._logger = logging.getLogger(__name__)
    
    def _connect(self) -> mssql_python.Connection:
        """Establish connection with retry logic."""
        last_exception = None
        
        for attempt in range(self.max_retries + 1):
            try:
                self._logger.debug(f"Connection attempt {attempt + 1}")
                return mssql_python.connect(self.connection_string)
            except mssql_python.Error as e:
                last_exception = e
                if not is_transient_error(e) or attempt == self.max_retries:
                    self._logger.error(f"Connection failed: {e}")
                    raise
                
                delay = min(self.base_delay * (2 ** attempt), self.max_delay)
                self._logger.warning(f"Connection attempt {attempt + 1} failed. "
                                   f"Retrying in {delay:.1f}s...")
                time.sleep(delay)
        
        raise last_exception
    
    @property
    def connection(self) -> mssql_python.Connection:
        """Get or create connection."""
        if self._conn is None:
            self._conn = self._connect()
        return self._conn
    
    def execute(self, query: str, params: dict = None):
        """Execute query with automatic retry and reconnection."""
        return self._execute_with_retry(
            lambda c: self._do_execute(c, query, params)
        )
    
    def _do_execute(self, cursor, query: str, params: dict):
        cursor.execute(query, params or {})
        return cursor.fetchall()
    
    def _execute_with_retry(self, operation):
        """Execute an operation with retry logic."""
        last_exception = None
        
        for attempt in range(self.max_retries + 1):
            try:
                cursor = self.connection.cursor()
                return operation(cursor)
            except mssql_python.Error as e:
                last_exception = e
                
                if not is_transient_error(e):
                    raise
                
                if attempt == self.max_retries:
                    raise
                
                # Try to reconnect
                self._logger.warning(f"Operation failed. Reconnecting...")
                self._close()
                
                delay = min(self.base_delay * (2 ** attempt), self.max_delay)
                time.sleep(delay)
        
        raise last_exception
    
    def _close(self):
        """Close connection."""
        if self._conn:
            try:
                self._conn.close()
            except:
                pass
            self._conn = None
    
    def close(self):
        """Public close method."""
        self._close()
    
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.close()
        return False

# Usage
with ResilientConnection(connection_string) as db:
    users = db.execute("SELECT * FROM Person.Person WHERE EmailPromotion = %(promo)s", 
                       {"promo": 1})
    print(f"Retrieved {len(users)} rows")
```

## Azure SQL specific handling

Use the mssql-python exception mapping in [Identify transient errors](#identify-transient-errors) to classify errors from the following catalog.

[!INCLUDE [transient-connection-errors](../../includes/transient-connection-errors.md)]

### Handle Azure throttling

Azure SQL throttling errors need longer delays and more retries than standard transient errors. Reuse `is_azure_throttling` from [Identify transient errors](#identify-transient-errors):

```python
def execute_with_throttle_handling(cursor, query: str, params: dict,
                                   max_retries: int = 10,
                                   base_delay: float = 10.0):
    """Execute with extended retry for Azure SQL throttling."""
    for attempt in range(max_retries + 1):
        try:
            cursor.execute(query, params)
            return cursor.fetchall()
        except mssql_python.Error as e:
            if is_azure_throttling(e):
                if attempt < max_retries:
                    # Longer delays for throttling
                    delay = base_delay * (2 ** min(attempt, 4))  # Cap at 16 times the base delay
                    print(f"Throttled. Waiting {delay}s before retry...")
                    time.sleep(delay)
                    continue
            raise
```

### Handle failover

Reconnect and retry when Azure SQL or availability group failover interrupts a connection:

```python
def execute_with_failover_retry(connect, query: str, params: dict,
                                max_retries: int = 3,
                                recovery_delay: float = 10.0):
    """Reconnect and retry during Azure SQL failover scenarios."""
    failover_numbers = frozenset({40613, 40197, 40540})
    last_exception = None

    for attempt in range(max_retries + 1):
        conn = None
        try:
            conn = connect()
            cursor = conn.cursor()
            cursor.execute(query, params)
            return cursor.fetchall()
        except mssql_python.Error as e:
            last_exception = e

            # Failover surfaces either as a transient OperationalError or as
            # a ProgrammingError whose ddbc_error text contains the engine
            # error number. Treat both as recoverable.
            ddbc_text = getattr(e, "ddbc_error", "") or ""
            is_failover = is_transient_error(e) or any(
                int(m) in failover_numbers for m in _ERROR_NUMBER_RE.findall(ddbc_text)
            )

            if is_failover and attempt < max_retries:
                print(f"Failover detected. Reconnecting in {recovery_delay}s...")
                if conn is not None:
                    try:
                        conn.close()
                    except mssql_python.Error:
                        pass
                time.sleep(recovery_delay)
                continue
            raise

    raise last_exception


# Usage
connection_string = (
    "Server=tcp:<server>.database.windows.net,1433;"
    "Database=AdventureWorks2025;"
    "Authentication=ActiveDirectoryDefault;"
    "Encrypt=yes;TrustServerCertificate=no"
)

rows = execute_with_failover_retry(
    lambda: mssql_python.connect(connection_string),
    "SELECT TOP 10 ProductID, Name FROM Production.Product WHERE Color = %(color)s",
    {"color": "Silver"}
)
```

## Deadlock handling

### Retry on deadlock

Deadlocks (error 1205) are transient. The server rolls back the whole transaction, so retry the whole transaction after a short random delay to break the deadlock cycle. Retrying handles the immediate failure, but recurring deadlocks indicate a design problem that you should investigate server-side. For guidance on analyzing and resolving the root cause, see [Deadlock errors](troubleshoot-query-data-and-operations.md#deadlock-errors).

```python
def run_with_deadlock_retry(conn, work, max_retries: int = 3):
    """Run work(cursor) as one transaction and retry the whole transaction on deadlock.

    Deadlocks (SQL Server error 1205) surface as OperationalError with
    driver_error == "Serialization failure" (SQLSTATE 40001). The server
    rolls back the whole transaction, so every statement runs again.
    """
    conn.autocommit = False
    for attempt in range(max_retries + 1):
        try:
            cursor = conn.cursor()
            result = work(cursor)
            conn.commit()
            return result
        except mssql_python.OperationalError as e:
            conn.rollback()
            if getattr(e, "driver_error", "") == "Serialization failure":
                if attempt < max_retries:
                    delay = random.uniform(0.1, 0.5) * (attempt + 1)
                    print(f"Deadlock detected. Retry {attempt + 1} in {delay:.2f}s")
                    time.sleep(delay)
                    continue
            raise
        except Exception:
            conn.rollback()
            raise

def reprice(cursor):
    cursor.execute(
        "UPDATE Production.Product SET ListPrice = ListPrice * 1.05 WHERE ProductID = %(id)s",
        {"id": 680},
    )
    cursor.execute(
        "SELECT Name, ListPrice FROM Production.Product WHERE ProductID = %(id)s",
        {"id": 680},
    )
    return cursor.fetchall()

rows = run_with_deadlock_retry(conn, reprice)
```

## Structured retry with configuration

### Retry policy class

Encapsulate retry configuration in a dataclass for reuse across different operations. The example uses a different class name from the driver's built-in `mssql_python.RetryPolicy` so the two don't conflict. `execute_with_policy()` retries one statement, so use it only for statements that are safe to run again in autocommit mode. A deadlock rolls back the whole transaction, so for transactional work, retry the whole transaction instead. The following example defines the policy and a helper that applies it:

```python
from dataclasses import dataclass, field
from typing import FrozenSet
import time
import random

# This example uses TRANSIENT_DRIVER_ERRORS from the "Identify transient errors"
# section earlier in this article. Include that allowlist in your module.

@dataclass
class QueryRetryPolicy:
    """Configuration for retry behavior."""
    max_retries: int = 3
    base_delay: float = 1.0
    max_delay: float = 30.0
    exponential_base: float = 2.0
    jitter: bool = True
    transient_driver_errors: FrozenSet[str] = field(default_factory=lambda: TRANSIENT_DRIVER_ERRORS)

    def get_delay(self, attempt: int) -> float:
        """Calculate delay for given attempt number."""
        delay = min(
            self.base_delay * (self.exponential_base ** attempt),
            self.max_delay,
        )
        if self.jitter:
            delay *= (0.5 + random.random())
        return delay

    def should_retry(self, error: BaseException, attempt: int) -> bool:
        """Determine if operation should be retried."""
        if attempt >= self.max_retries:
            return False
        if isinstance(error, mssql_python.OperationalError):
            return getattr(error, "driver_error", "") in self.transient_driver_errors
        return False

def execute_with_policy(cursor, query: str, params: dict,
                        policy: QueryRetryPolicy = None):
    """Execute query with configurable retry policy."""
    policy = policy or QueryRetryPolicy()
    last_exception = None

    for attempt in range(policy.max_retries + 1):
        try:
            cursor.execute(query, params)
            return cursor.fetchall()
        except mssql_python.Error as e:
            last_exception = e
            if not policy.should_retry(e, attempt):
                raise

            delay = policy.get_delay(attempt)
            time.sleep(delay)

    raise last_exception

# Usage with custom policy
aggressive_retry = QueryRetryPolicy(max_retries=10, base_delay=0.5, max_delay=60.0)
conservative_retry = QueryRetryPolicy(max_retries=2, base_delay=5.0, max_delay=10.0)

results = execute_with_policy(cursor, query, params, aggressive_retry)
```

## Circuit breaker pattern

Prevent cascading failures by tracking consecutive errors and temporarily blocking calls when a threshold is reached:

```python
import time
from enum import Enum
from threading import Lock

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject all calls
    HALF_OPEN = "half_open"  # Testing if service recovered

class CircuitBreaker:
    """Circuit breaker to prevent cascading failures."""
    
    def __init__(self, failure_threshold: int = 5,
                 recovery_timeout: float = 30.0):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = None
        self._lock = Lock()
    
    def can_execute(self) -> bool:
        """Check if circuit allows execution."""
        with self._lock:
            if self.state == CircuitState.CLOSED:
                return True
            
            if self.state == CircuitState.OPEN:
                # Check if recovery timeout has passed
                if time.time() - self.last_failure_time > self.recovery_timeout:
                    self.state = CircuitState.HALF_OPEN
                    return True
                return False
            
            # HALF_OPEN: allow one test request
            return True
    
    def record_success(self):
        """Record successful operation."""
        with self._lock:
            self.failure_count = 0
            self.state = CircuitState.CLOSED
    
    def record_failure(self):
        """Record failed operation."""
        with self._lock:
            self.failure_count += 1
            self.last_failure_time = time.time()
            
            if self.failure_count >= self.failure_threshold:
                self.state = CircuitState.OPEN

# Usage
circuit = CircuitBreaker(failure_threshold=5, recovery_timeout=30.0)

def execute_with_circuit_breaker(cursor, query: str, params: dict):
    if not circuit.can_execute():
        raise Exception("Circuit breaker is open")
    
    try:
        cursor.execute(query, params)
        result = cursor.fetchall()
        circuit.record_success()
        return result
    except mssql_python.Error as e:
        if is_transient_error(e):
            circuit.record_failure()
        raise
```

## Don't retry configuration errors

Not every error is transient. Retrying a configuration or coding error wastes time and can mask the real problem. Only retry errors that might resolve on their own. The tables classify errors by exception subclass plus the `driver_error` text, which works in every version. Starting with version 1.19.0, you can also use the engine error number in `native_error`.

**Never retry these** (fix the code or configuration instead):

| Condition | Exception type | `driver_error` text | Fix |
| --- | --- | --- | --- |
| Invalid object name (engine 208) | `ProgrammingError` | `Base table or view not found` | The table doesn't exist. Fix the query or create the table. |
| Invalid column name (engine 207) | `ProgrammingError` | `Column not found` | The column doesn't exist. Check the schema. |
| Incorrect syntax (engine 102) | `ProgrammingError` | `Syntax error or access violation` | Fix the query. |
| Login failed (engine 18456) | `OperationalError` | `Invalid authorization specification` | Wrong credentials. Fix the connection string. |
| Missing database or denied access (engine 4060) | `OperationalError` | `Server rejected the connection` | Database doesn't exist or isn't accessible to the login. Fix the target or permissions. |
| Connection pool exhaustion | `OperationalError` | (varies) | Increase pool capacity, release connections promptly, or reduce concurrency. |
| `ConnectionStringParseError` | Standalone | n/a | Typo in connection string keyword. Fix the string. |
| Unsupported feature | `NotSupportedError` | `Optional feature not implemented` | Use an alternative approach. |

**Always retry these** (they resolve on their own):

| Condition | Exception type | `driver_error` text |
| --- | --- | --- |
| Statement timeout | `OperationalError` | `Timeout expired` |
| Connect timeout | `OperationalError` | `Connection timeout expired` |
| Couldn't open connection | `OperationalError` | `Client unable to establish connection` |
| Network drop | `OperationalError` | `Communication link failure` |
| Connection dropped mid-transaction | `OperationalError` | `Connection failure during transaction` |
| Deadlock victim (engine 1205) | `OperationalError` | `Serialization failure` |
| Indeterminate transaction state | `OperationalError` | `Statement completion unknown` |
| Azure SQL throttling (40197, 40501, 40613, 49918&ndash;49920) | `ProgrammingError` | `Syntax error or access violation` (use `is_azure_throttling` to match `ddbc_error` text) |

## Related content

- [Error handling and SQLSTATE codes for mssql-python](error-handling.md)
- [Connection pooling with mssql-python](connection-pooling.md)
- [Troubleshoot mssql-python](troubleshooting.md)
- [Troubleshoot transient connection errors](/azure/azure-sql/database/troubleshoot-common-connectivity-issues)
