---
title: "Step 1: Configure development environment for Node.js"
description: "You will need to configure your development environment with the prerequisites in order to develop an application using the Node.js Driver for SQL Server."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel
ms.date: 11/30/2026
ms.service: sql
ms.subservice: connectivity
ms.custom: linux-related-content
ms.topic: install-set-up-deploy
---
# Step 1:  Configure development environment for Node.js development
To develop an application with the Node.js Driver for SQL Server, first configure your development environment with the prerequisites. The most common method is to use the Node package manager (npm) to install the `tedious` module. You can also download the module directly from [GitHub](https://github.com/tediousjs/tedious).
  
The Node.js Driver uses the TDS protocol, which is enabled by default in SQL Server and Azure SQL Database.  No additional configuration is required.  
  
## Windows  
  
1. **Install Node.js runtime and npm package manager.**  
a. Go to [Node.js](https://nodejs.org/en/download/)  
b. Click on the appropriate Windows installer msi link.   
c. Once downloaded, run the msi to install Node.js  
  
2. **Open cmd.exe**  
  
3. **Create a project directory** and navigate to it.    
```  
> mkdir HelloWorld  
> cd HelloWorld  
```  
4. **Create a Node project.**  To retain the defaults during your project creation, press enter until the project is created. At the end of this step, you should see a package.json file in your project directory.  
```  
> npm init  
```  
  
5. **Install tedious module in your project.**  Tedious is the implementation of the TDS protocol, which is used to communicate to SQL Server.  
```  
> npm install tedious  
```  
  
## Ubuntu Linux  
  
1.  **Open terminal**  
  
2. **Install Node.js runtime.**  
```  
>sudo apt-get install node  
```  
3. **Install npm (node package manager).**  
```  
> sudo apt-get install npm  
```  
4. **Create a project directory** and navigate to it.    
```  
> mkdir HelloWorld  
> cd HelloWorld  
```  
  
5. **Create a Node project.**  To retain the defaults during your project creation, press enter until the project is created. At the end of this step, you should see a package.json file in your project directory.  
```  
> sudo npm init  
```  
  
6. **Install tedious module in your project.**  Tedious is the implementation of the TDS protocol, which is used to communicate to SQL Server.  
```  
> sudo npm install tedious  
```  
  
## macOS  
  
1. **Install Node.js runtime and npm package manager.**  
a. Go to [Node.js](https://nodejs.org/en/download/)  
b. Click on the appropriate macOS installer link.  
c. Once downloaded, run 'dmg' to install Node.js  
  
2. **Open terminal**  
  
3. **Create a project directory** and navigate to it.    
```  
> mkdir HelloWorld  
> cd HelloWorld  
```  
  
4. **Create a Node project.**  To retain the defaults during your project creation, press enter until the project is created. At the end of this step, you should see a package.json file in your project directory.  
```  
> npm init  
```  
  
5. **Install tedious module in your project.**  This is the implementation of the TDS protocol which the driver uses to communicate to SQL Server.  
```  
> npm install tedious  
```  
