## TPDev.DatabaseFactory Documentation

### Einleitung


### Requirements
* DatabaseFactory.dll
* MySQL DLL's (Sind im Projekt oder im Download enthalten)
* SQLite DLL's (Sind im Projekt oder im Download enthalten)


### Inhaltsverzeichniss
+ Installation
+ Initialisierung
 + Database
 + Logger
+ Funktionen
 + Insert
 + Update
 + Delete
 + Check
 + Get
 + Execute
+ Logger


### Installation


### Initialisierung (Database)
`using DatabaseFactory;`  
`using DbInterface.Models;`  
  
`var connectionData = new DbConnectionData();`  
`DbFactory m_dbFactory new DbFactory(DbType.SQLite, connectionData);`

### Initialisierung (Logger)