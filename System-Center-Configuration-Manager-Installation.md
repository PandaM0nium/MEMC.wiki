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

SQL Studio Installation media

SQL Report Builder Installation media (Report Builder3, ReportViewer, SQLSysClrType)

Config Mgr Installation media 

Config Mgr pre-req file (if no internet connection)

ADK Installtion file

WinPE add on

MDT Installtion media

# Active Directory Preparation Steps

Create ConfigMgr_Admin Security Group

Create CM_ADM user, Create CM_CP user, Create CM_DJ user, Create CM_NAA user, Create CM_RP user

Assign ConfigMgr server object (CM01$) and CM_ADM user to ConfigMgr_Admin security group

Extend Active Directory Schema

Create System Management Container using ADSI and assign ConfigMgr_Admin group full access

# SQL Installation
Install SQL Database Engine and SQL Report (if report is bundle with SQL installation media).
Assign the following component to these disks:
1) SQL Installation --> F:\
2) SQL Data         --> G:\
3) SQL Log          --> H:\
4) SQL TempDB       --> I:\
5) SQL TempDB Log   --> J:\
6) SQL Backup       --> F:\









