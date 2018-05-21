[[ISessionManager interface_usa.gif]] **English**
### ISessionManager interface
Namespace: **Zyan.Communication.SessionMgmt**

Interface for session management system.

|Member|Description|
|------|-----------|
|:runner: ExistSession|Checks whether the given session exists.|
|:runner: GetSessionBySessionID|Returns session by session identifier.|
|:runner: StoreSession|Saves session.|
|:runner: RemoveSession|Removes given session.|
|:runner: SetSessionVariable|Assigns a value to the session variable.|
|:runner: GetSessionVariable|Returns session variable value.|
|:runner: Dispose|Disposes unmanaged resources.|
|:point_right: SessionAgeLimit|Gets or sets maximal session lifetime (in minutes).|
|:point_right: SessionSweepInterval|Gets or sets session cleanup interval (in minutes).|
