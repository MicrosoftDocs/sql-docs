---
title: "Report server feature switches"
description: Learn how to configure feature switches in SQL Server 2022 Reporting Services.
ms.date: 12/18/2026
ms.service: reporting-services
ms.subservice: report-server
ms.topic: how-to
ai-usage: ai-generated
---

# Report server feature switches

Feature switches control specific report server behaviors. Starting with SQL Server 2022 Reporting Services (SSRS) product version 16.0.1122.6, configure the switches described in this article in `RSReportServer.config`.

## Configure a feature switch

1. Back up `RSReportServer.config`, and open it in a text editor. For the file location and editing guidance, see [RsReportServer.config configuration file](rsreportserver-config-configuration-file.md).
1. Find every `RdlSandboxValidateReportParameterExpressions` entry in each `FeatureSwitches` section directly under `Configuration`. New installations include this entry with `Value="True"`. If multiple valid entries exist, edit the last valid entry because it determines the effective value. If the section or entry is missing, add the section under `Configuration` if needed, then add a `FeatureSwitch` child with the switch name and Boolean value. Keep other switch entries.
1. Save the file and restart the report server service. See [Start and stop the report server service](start-and-stop-the-report-server-service.md).

During installation and upgrade, setup adds the entry with `Value="True"` only if no matching switch name exists in a root-level `FeatureSwitches` section. Setup adds it to the first existing section or creates a section, and preserves existing entries and values, including `False` and missing or invalid `Value` attributes. If you remove every matching entry, validation stays off until the next upgrade adds the entry again. To keep validation disabled across upgrades, ensure the last valid matching entry has `Value="False"`.

Switch names and Boolean values are case-insensitive. A `FeatureSwitch` without a `Value` attribute sets the switch to `False`. An empty or invalid `Value` produces a warning and the server skips that entry. The last valid entry wins across all `FeatureSwitches` sections; invalid entries don't replace an earlier valid value, and duplicate entries don't produce a warning. If no valid entry exists, the switch is off. The server warns and ignores entries with a missing or blank `Name`, and unknown child elements in `FeatureSwitches`. It passes unknown switch names to the RDL engine, which ignores them. The previous root-level `<Add>` form, element-only switch form, and `Enabled` attribute form aren't supported. For information about the log, see [Report server service trace log](report-server-service-trace-log.md).

## RdlSandboxValidateReportParameterExpressions

When the [RDLSandboxing element](rsreportserver-config-configuration-file.md#bkmk_rdlsandboxing) is configured in `RSReportServer.config`, this switch controls additional validation of report parameter expressions during publishing and recompilation. New installations include the switch with `Value="True"`. The switch is off if no valid entry exists. If `RDLSandboxing` isn't configured, the additional validation is inactive regardless of the switch value. The switch doesn't enable RDL sandboxing.

The RDL sandboxing article in Related content was written for SharePoint integrated mode, but its `RDLSandboxing` element settings also apply to native-mode SQL Server 2022 Reporting Services; the article's SharePoint-specific instructions don't apply to native mode.

To disable the additional parameter-expression validation, ensure the last valid matching entry sets the switch to `False`:

```xml
<FeatureSwitches>
  <FeatureSwitch Name="RdlSandboxValidateReportParameterExpressions" Value="False" />
</FeatureSwitches>
```

Edit the last valid matching entry's `Value`, or add a new last entry to an existing `FeatureSwitches` section. To restore the shipped setting, ensure the last valid matching entry has `Value="True"`. If you remove every matching entry, validation is off until the next upgrade adds the entry again. Use `Value="False"` on the last valid matching entry to keep validation disabled across upgrades.

> [!IMPORTANT]
> Disabling this switch reduces validation of report parameter expressions. Use the opt-out only if you understand the implications for your environment. It doesn't disable the other configured RDL sandbox restrictions.

Changing the switch doesn't recompile existing reports. The setting takes effect the next time a definition is published or recompiled.

## Related content

- [RsReportServer.config configuration file](rsreportserver-config-configuration-file.md)
- [Modify a Reporting Services configuration file](modify-a-reporting-services-configuration-file-rsreportserver-config.md)
- [Enable and disable RDL sandboxing for SharePoint integrated mode](../report-server-sharepoint/enable-and-disable-rdl-sandboxing.md)
