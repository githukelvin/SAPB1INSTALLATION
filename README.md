# SAP Business One 10.0 Installation Guide
## Local Installation on Windows with MS SQL Server

**Document Version:** 1.1
**Date:** December 2025
**SAP B1 Version:** 10.0 FP2502 (version 1000250)
**Server:** DESKTOP-EGI73PQ
**Database:** Microsoft SQL Server 2019

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [SQL Server Configuration](#2-sql-server-configuration)
3. [SAP Business One Installation](#3-sap-business-one-installation)
4. [SLD Configuration](#4-sld-configuration)
5. [Demo Database Setup](#5-demo-database-setup)
6. [Central Deployment Configuration](#6-central-deployment-configuration)
7. [Troubleshooting](#7-troubleshooting)
8. [Login Credentials](#8-login-credentials)

---

## 1. Prerequisites

### Hardware Requirements
- Windows 10/11 Pro or Windows Server
- Minimum 8GB RAM (16GB recommended)
- 50GB free disk space

### Software Requirements
- Microsoft SQL Server 2019 (or 2016/2017)
- SQL Server Management Studio (SSMS)
- .NET Framework 4.8
- Microsoft ODBC Driver 17.3+

### Installation Files Required
- SAP Business One installation package (unified_SAPB1)
- Demo database files (SQL_FP2502_United States.zip, SQL_FP2502_South Africa.zip)

---

## 2. SQL Server Configuration

### 2.1 Verify SQL Server is Running
```cmd
wmic service where "name like '%SQL%'" get name,state
```

Expected output:
```
MSSQLSERVER     Running
SQLBrowser      Running
SQLSERVERAGENT  Running/Stopped
SQLTELEMETRY    Running
SQLWriter       Running
```

### 2.2 Enable and Start SQL Browser Service
SQL Browser is required for SAP B1 to discover SQL Server instances.

```cmd
sc config SQLBrowser start= auto
net start SQLBrowser
```

### 2.3 Configure Firewall Rules
Open these ports for SQL Server:

```cmd
netsh advfirewall firewall add rule name="SQL Server TCP 1433" dir=in action=allow protocol=TCP localport=1433
netsh advfirewall firewall add rule name="SQL Browser UDP 1434" dir=in action=allow protocol=UDP localport=1434
```

### 2.4 Enable TCP/IP Protocol
1. Open **SQL Server Configuration Manager**
2. Navigate to: SQL Server Network Configuration > Protocols for MSSQLSERVER
3. Right-click **TCP/IP** > Enable
4. Restart SQL Server service:
```cmd
net stop MSSQLSERVER
net start MSSQLSERVER
```

### 2.5 Verify SQL Server Connectivity
```cmd
sqlcmd -S localhost -Q "SELECT @@VERSION"
```

### 2.6 SQL Server Credentials
- **SA Username:** sa
- **SA Password:** [Your SQL Server SA password]

---

## 3. SAP Business One Installation

### 3.1 Installation Path
```
C:\Users\Decoder\Downloads\unified_SAPB1\SAPB1\SAPB1\SAPB1\
```

### 3.2 Installation Components
The installation package contains:
```
Packages.x64/
├── ComponentsWizard/
│   ├── install.exe
│   └── MSI/
│       ├── B1ServerToolsSLD-10.00.250.15.0.x64.msi
│       ├── B1ServerToolsLicense-10.00.250.15.0.x64.msi
│       ├── B1ServiceLayerComponent-10.00.250.15.0.x64.msi
│       └── [other MSI files]
├── Client/
├── Server/
└── SDK/
```

### 3.3 Installation Order
1. Run `Setup.exe` from the root installation folder
2. Select components to install:
   - System Landscape Directory (SLD)
   - License Server
   - SAP Business One Server
   - Service Layer
   - SAP Business One Client

### 3.4 Database Server Specification
During installation, when prompted for database settings:
- **MS SQL Server:** `DESKTOP-EGI73PQ` or `localhost`
- **Trusted Connection:** Checked (for Windows Authentication)

Or use SQL Authentication:
- **Username:** sa
- **Password:** [your SA password]

### 3.5 Service Layer Settings
- **Port:** 50000
- **Load Balancer Port:** 50000
- **Starting Port:** 50001
- **Node Count:** 10

### 3.6 Browser Access Service
- **Internal URL:** https://desktop-egi73pq:8100/dispatcher
- **Certificate:** Use Self-Signed Certificate

---

## 4. SLD Configuration

### 4.1 SLD Control Center Access
- **URL:** https://localhost:40000/ControlCenter
- **Username:** B1SiteUser
- **Password:** SiteUser (default)

### 4.2 Verify SLD is Running
```cmd
netstat -an | findstr "40000"
```

### 4.3 SAP Services Status Check
```cmd
wmic service where "name like '%SAP%' or name like '%B1%' or name like '%SLD%'" get name,state
```

Key services that should be running:
- B1ServerTools64
- B1ServerToolsAuthentication
- B1Workflow
- SLDAgentOP
- b1s50000 through b1s50010
- b1authensvc
- b1gatewaysvc

---

## 5. Demo Database Setup

### 5.1 Demo Database Files
Download demo databases matching your SAP B1 version:
- `SQL_FP2502_United States.zip` → SBODemoUS
- `SQL_FP2502_South Africa.zip` → SBODemoZA

Download from: https://help.sap.com/doc/1660bf9ea40a46e1916736665d024dc6/10.0/en-US/B1_Demo_Databases_Overview.pdf

### 5.2 Extract Demo Databases
```powershell
Expand-Archive -Path "C:\Users\Decoder\Downloads\SQL_FP2502_United States.zip" -DestinationPath "C:\SQLBackups\US" -Force
Expand-Archive -Path "C:\Users\Decoder\Downloads\SQL_FP2502_South Africa.zip" -DestinationPath "C:\SQLBackups\ZA" -Force
```

### 5.3 Restore Demo Databases

**IMPORTANT:** Demo database version must match or be lower than your SAP B1 installation version.

Check backup file structure:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "RESTORE FILELISTONLY FROM DISK = 'C:\SQLBackups\US\SBODemoUS.bak'"
```

Restore SBODemoUS:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "RESTORE DATABASE SBODemoUS FROM DISK = 'C:\SQLBackups\US\SBODemoUS.bak' WITH MOVE 'SBODemoUS' TO 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\SBODemoUS.mdf', MOVE 'SBODemoUS_log' TO 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\SBODemoUS_log.ldf', REPLACE, RECOVERY"
```

Restore SBODemoZA:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "RESTORE DATABASE SBODemoZA FROM DISK = 'C:\SQLBackups\ZA\SBODemoZA.bak' WITH MOVE 'SBODemoZA' TO 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\SBODemoZA.mdf', MOVE 'SBODemoZA_log' TO 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\SBODemoZA_log.ldf', REPLACE, RECOVERY"
```

### 5.4 Version Matching

Check database versions:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "SELECT 'SBO-COMMON' as DB, Version FROM [SBO-COMMON].dbo.SINF UNION ALL SELECT 'SBODemoUS', Version FROM SBODemoUS.dbo.CINF UNION ALL SELECT 'SBODemoZA', Version FROM SBODemoZA.dbo.CINF"
```

**Version Reference:**
| Feature Pack | Version Number |
|--------------|----------------|
| FP 2502 | 1000250 |
| FP 2508 | 1000300 |
| FP 2802 | 1000280 |

If versions don't match, update to match your client version:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -d "SBO-COMMON" -Q "UPDATE SINF SET Version = 1000250"
sqlcmd -S localhost -U sa -P "YourPassword" -d "SBODemoUS" -Q "UPDATE CINF SET Version = 1000250"
sqlcmd -S localhost -U sa -P "YourPassword" -d "SBODemoZA" -Q "UPDATE CINF SET Version = 1000250"
```

---

## 6. Central Deployment Configuration

### 6.1 Create Shared Folders
```cmd
mkdir C:\SAP_CD_Repository
mkdir C:\SAP_CD_Logs
```

### 6.2 Create Dedicated Service Account
Create a dedicated user for SAP CD Repository access:
```cmd
net user B1TechUser YourPassword /add
net localgroup Administrators B1TechUser /add
```

### 6.3 Set Folder Permissions
```cmd
icacls C:\SAP_CD_Repository /grant Everyone:(OI)(CI)F /T
icacls C:\SAP_CD_Logs /grant Everyone:(OI)(CI)F /T
icacls C:\SAP_CD_Repository /grant B1TechUser:(OI)(CI)F /T
icacls C:\SAP_CD_Logs /grant B1TechUser:(OI)(CI)F /T
```

### 6.4 Share the Folders
```cmd
net share SAP_CD_Repository=C:\SAP_CD_Repository /grant:Everyone,Full
net share SAP_CD_Logs=C:\SAP_CD_Logs /grant:Everyone,Full
```

### 6.5 Copy SAP Installation Files to CD Repository
**IMPORTANT:** The CD Repository must contain the SAP B1 installation files (including info.txt).

```cmd
xcopy "C:\Users\Decoder\Downloads\unified_SAPB1\SAPB1\SAPB1\SAPB1\*" "C:\SAP_CD_Repository\" /E /I /Y
```

This copies the entire SAP installation package to the CD Repository, enabling centralized deployment.

### 6.6 Verify Shares Work
```cmd
net use \\DESKTOP-EGI73PQ\SAP_CD_Repository /user:DESKTOP-EGI73PQ\B1TechUser YourPassword
```

Or test in browser/explorer:
```
\\192.168.100.186\SAP_CD_Repository
\\192.168.100.186\SAP_CD_Logs
```

### 6.7 SAP Service Manager Configuration
In SAP Business One Service Manager Global Settings:

| Field | Value |
|-------|-------|
| CD Repository Folder | `\\192.168.100.186\SAP_CD_Repository` |
| Repository Access User Name | `.\B1TechUser` |
| Repository Access User Password | [B1TechUser Password] |
| Central Log Directory | `\\192.168.100.186\SAP_CD_Logs` |
| Log Access User Name | `.\B1TechUser` |
| Log Access User Password | [B1TechUser Password] |

**Note:** Using IP address (192.168.100.186) instead of hostname often resolves access issues.

### 6.8 Troubleshooting CD Repository Access

#### Error: "User does not have read access to folder"
1. Ensure the user account has a password set
2. Use IP address instead of hostname
3. Create a dedicated service account (B1TechUser)
4. Verify folder permissions with icacls

#### Error: "Failed to get repository version (check info.txt file)"
**Cause:** The CD Repository folder is empty or missing SAP installation files.

**Solution:** Copy SAP installation files to the repository:
```cmd
xcopy "C:\Users\Decoder\Downloads\unified_SAPB1\SAPB1\SAPB1\SAPB1\*" "C:\SAP_CD_Repository\" /E /I /Y
```

#### Alternative Credentials to Try
If B1TechUser doesn't work, try:
- Username: `DESKTOP-EGI73PQ\Decoder` with Windows password
- Username: `B1SiteUser` with password `SiteUser`

---

## 7. Troubleshooting

### 7.1 "Failed to connect System Landscape Directory (SLD)"
**Cause:** SLD service not running or port 50001 blocked

**Solution:**
1. Check if SLD is installed
2. Verify port 50001 is listening:
```cmd
netstat -an | findstr "50001"
```
3. Install SLD from: `Packages.x64\ComponentsWizard\MSI\B1ServerToolsSLD-10.00.250.15.0.x64.msi`

### 7.2 "Your software version is not updated [Message 130-4]"
**Cause:** Version mismatch between client and database

**Solution:**
1. Check versions:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "SELECT 'SBO-COMMON' as DB, Version FROM [SBO-COMMON].dbo.SINF UNION ALL SELECT 'SBODemoUS', Version FROM SBODemoUS.dbo.CINF"
```

2. Update versions to match client:
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -d "SBO-COMMON" -Q "UPDATE SINF SET Version = 1000250"
sqlcmd -S localhost -U sa -P "YourPassword" -d "SBODemoUS" -Q "UPDATE CINF SET Version = 1000250"
```

### 7.3 "Connection to the database is lost (ODBC -1102) [Message 131-183]"
**Cause:** ODBC connection issue, often due to hostname vs IP configuration

**Solutions:**
1. Refresh Database User in SLD Control Center:
   - Go to https://localhost:40000/ControlCenter
   - Login with B1SiteUser/SiteUser
   - Go to DB Instances and Companies
   - Select company > Click "Refresh Database User"

2. Use IP address instead of hostname in SAP B1 login

3. Restart services:
```cmd
net stop MSSQLSERVER && net start MSSQLSERVER
net stop B1ServerTools64 && net start B1ServerTools64
```

### 7.4 SQL Server Connection Failed
**Cause:** SQL Server not accessible or firewall blocking

**Solution:**
1. Enable SQL Browser:
```cmd
sc config SQLBrowser start= auto
net start SQLBrowser
```

2. Add firewall rules:
```cmd
netsh advfirewall firewall add rule name="SQL Server TCP 1433" dir=in action=allow protocol=TCP localport=1433
netsh advfirewall firewall add rule name="SQL Browser UDP 1434" dir=in action=allow protocol=UDP localport=1434
```

3. Enable TCP/IP in SQL Server Configuration Manager

### 7.5 Demo Databases Not Showing in Change Company
**Cause:** Databases not registered in SLD

**Solution:**
1. Access SLD Control Center
2. Register company databases manually
3. Or restore databases and they should auto-register

---

## 8. Login Credentials

### SAP Business One Client
| User | Password | Description |
|------|----------|-------------|
| manager | manager | Default superuser |

### SLD Control Center
| User | Password | Description |
|------|----------|-------------|
| B1SiteUser | SiteUser | Site administrator |

### SQL Server
| User | Password | Description |
|------|----------|-------------|
| sa | [Your Password] | SQL Server admin |

### Demo Companies
| Company Name | Database | Localization |
|--------------|----------|--------------|
| OEC Computers | SBODemoUS | United States |
| OEC Computers South | SBODemoZA | South Africa |

---

## 9. Useful Commands Reference

### Check All SAP Services
```cmd
wmic service where "name like '%SAP%' or name like '%B1%' or name like '%SLD%'" get name,state
```

### Check SQL Services
```cmd
wmic service where "name like '%SQL%'" get name,state
```

### Check Listening Ports
```cmd
netstat -an | findstr "1433\|1434\|40000\|50000\|50001"
```

### Test SQL Connection
```cmd
sqlcmd -S localhost -U sa -P "YourPassword" -Q "SELECT @@VERSION"
```

### Restart SQL Server
```cmd
net stop MSSQLSERVER
net start MSSQLSERVER
```

### Restart SAP Services
```cmd
net stop B1ServerTools64
net start B1ServerTools64
```

---

## 10. File Locations

| Component | Location |
|-----------|----------|
| SAP B1 Client | `C:\Program Files\SAP\SAP Business One\` |
| SAP Server Tools | `C:\Program Files\SAP\SAP Business One ServerTools\` |
| SLD | `C:\Program Files\SAP\SAP Business One ServerTools\System Landscape Directory\` |
| SQL Server Data | `C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA\` |
| CD Repository | `C:\SAP_CD_Repository\` |
| CD Logs | `C:\SAP_CD_Logs\` |
| SQL Backups | `C:\SQLBackups\` |

---

## 11. Known Issues & Solutions

### Issue: Demo database version higher than client
**Workaround:** Update CINF/SINF version numbers to match client version (not recommended for production)

### Issue: CD Repository folder access denied
**Status:** RESOLVED
**Solution:**
1. Create dedicated service account (B1TechUser)
2. Use IP address instead of hostname
3. Copy SAP installation files to CD Repository folder
4. See Section 6 for complete steps

### Issue: "Failed to get repository version (check info.txt file)"
**Status:** RESOLVED
**Solution:** Copy SAP B1 installation files to the CD Repository:
```cmd
xcopy "C:\Users\Decoder\Downloads\unified_SAPB1\SAPB1\SAPB1\SAPB1\*" "C:\SAP_CD_Repository\" /E /I /Y
```

### Issue: Automatic upgrade fails with "Unhandled Exception"
**Workaround:** Manually match database versions to client version

---

## Document History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Dec 2025 | Initial documentation |
| 1.1 | Dec 2025 | Added CD Repository fix with B1TechUser account and xcopy solution |

---

**Note:** This guide is for local development/testing purposes. For production installations, consult official SAP documentation and your SAP Partner.
