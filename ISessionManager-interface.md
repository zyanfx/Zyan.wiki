[[ISessionManager interface_usa.gif]] **English**
[[ISessionManager interface_method.png]]
### ISessionManager interface
Namespace: **Zyan.Communication.SessionMgmt**

Interface for session management system.

|Member|Description|
|------|-----------|
|[[ISessionManager interface_method.png]] ExistSession|Checks whether the given session exists.|
|[[ISessionManager interface_method.png]] GetSessionBySessionID|Returns session by session identifier.|
|[[ISessionManager interface_method.png]] StoreSession|Saves session.|
|[[ISessionManager interface_method.png]] RemoveSession|Removes given session.|
|[[ISessionManager interface_method.png]] SetSessionVariable|Assigns a value to the session variable.|
|[[ISessionManager interface_method.png]] GetSessionVariable|Returns session variable value.|
|[[ISessionManager interface_method.png]] Dispose|Disposes unmanaged resources.|
|[[ISessionManager interface_property.png]] SessionAgeLimit|Gets or sets maximal session lifetime (in minutes).|
|[[ISessionManager interface_property.png]] SessionSweepInterval|Gets or sets session cleanup interval (in minutes).|
