# Capacity Planning

Use excel spreadsheet provided before for resource planning

https://blog.ctglobalservices.com/configuration-manager-sccm/kea/system-center-2012-configuration-manager-sql-recommendations/

# SQL planning

In most scenario, co-locate your SQL installation on your SCCM Primary Server. This is always debatable and often an unpopular topic among Database Administrators. DBA likes to have control and centralized databases as much as possible, however, co-location ensures better performance of you SCCM server.

# Config Mgr Disk layout

C:\ Operating System

E:\ Config Manager Installation

F:\ SQL Installation and Backup 

G:\ SQL Data  (64KB allocation)

H:\ SQL Log (64KB allocation)

I:\ SQL TempDB (64KB allocation)

J:\ SQL TempDB Log (64KB allocation)

K:\ WSUS Contents

L:\ Config Manager Sources

M:\ ContentLib

# Require artifacts

SQL Installation media

SQL Report Service Installation media (if require)

SQL Management Studio Installation media

SQL Report Builder Installation media (Report Builder3, ReportViewer, SQLSysClrType)

Config Mgr Installation media 

Config Mgr pre-req file (if no internet connection)

ADK Installtion file

WinPE add on

MDT Installtion media

# Active Directory Preparation Steps (On Domain Controller)

Create ConfigMgr_Admin Security Group

Create CM_ADM user, Create CM_CP user, Create CM_DJ user, Create CM_NAA user, Create CM_RP user

Create managed service account to be used with SQL installation: http://www.rebeladmin.com/2018/01/active-directory-managed-service-accounts-powershell-guide/

Assign ConfigMgr server object (CM01$) and CM_ADM user to ConfigMgr_Admin security group

Extend Active Directory Schema

Create System Management Container using ADSI and assign ConfigMgr_Admin group full access

# SQL Installation

Installation resources: https://www.systemcenterdudes.com/sccm-2012-sql-install-guide/

Install (enable) Managed Service Account on ConfigMgr server

Install SQL Database Engine and SQL Report (if report is bundle with SQL installation media).
Assign the following component to these disks:
1) SQL Installation --> F:\
2) SQL Data         --> G:\
3) SQL Log          --> H:\
4) SQL TempDB       --> I:\
5) SQL TempDB Log   --> J:\
6) SQL Backup       --> F:\

Sizing TempDB and TempDB log during SQL installation per excel spreadsheet recommendation

# SPN Creation

When you configure SQL Server to use the local system account, a Service Principal Name (SPN) for the account is automatically created in Active Directory Domain Services. When the local system account is not in use, you must manually register the SPN for the SQL Server service account.

Since we are using a domain account, we must run the Setspn tool on a computer that resides in the domain of the SQL Server. It must use Domain Administrator credentials to run.

Run both commands to create the SPN, Change the server name and account name in each commands.

setspn -A MSSQLSvc/yourservername:1433 yourdomain\SQLSA

setspn -A MSSQLSvc/yourserver.fullfqdn.com:1433 yourdomain\SQLSA

To verify the domain user SPN is correctly registered, use the Setspn -L command

setspn –L yourdomain\SQLSA









