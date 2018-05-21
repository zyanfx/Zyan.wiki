![](ISessionManager_germany.gif) **Deutsch**

### ISessionManager-Schnittstelle
Namensraum: **Zyan.Communication.SessionMgmt**

Schnittstelle für Sitzungsverwaltungssystem.

|Member|Beschreibung|
|------|------------|
|![](ISessionManager_method.png) ExistSession|Prüft, ob eine Sitzung mit einer bestimmten Sitzungskennung.|
|![](ISessionManager_method.png) GetSessionBySessionID|Gibt eine bestimmte Sitzung zurück.|
|![](ISessionManager_method.png) StoreSession|Speichert eine bestimmte Sitzung.|
|![](ISessionManager_method.png) RemoveSession|Löscht eine bestimmte Sitzung|
|![](ISessionManager_method.png) SetSessionVariable|Legt den Wert einer Sitzungsvariablen fest.|
|![](ISessionManager_method.png) GetSessionVariable|Gibt den Wert einer Sitzungsvariablen zurück.|
|![](ISessionManager_method.png) Dispose|Gibt verwaltete Ressourcen frei.|
|![](ISessionManager_property.png) SessionAgeLimit|Gibt die maximale Sitzungslebensdauer (in Minuten) zurück oder legt sie fest.|
|![](ISessionManager_property.png) SessionSweepInterval|Gibt den Intervall für den Sitzungs-Aufräumvorgang (in Minuten) zurück oder legt ihn fest.|