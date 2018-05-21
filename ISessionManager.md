:de: **Deutsch**

### ISessionManager-Schnittstelle
Namensraum: **Zyan.Communication.SessionMgmt**

Schnittstelle für Sitzungsverwaltungssystem.

|Member|Beschreibung|
|------|------------|
|:runner: ExistSession|Prüft, ob eine Sitzung mit einer bestimmten Sitzungskennung.|
|:runner: GetSessionBySessionID|Gibt eine bestimmte Sitzung zurück.|
|:runner: StoreSession|Speichert eine bestimmte Sitzung.|
|:runner: RemoveSession|Löscht eine bestimmte Sitzung|
|:runner: SetSessionVariable|Legt den Wert einer Sitzungsvariablen fest.|
|:runner: GetSessionVariable|Gibt den Wert einer Sitzungsvariablen zurück.|
|:runner: Dispose|Gibt verwaltete Ressourcen frei.|
|:point_right: SessionAgeLimit|Gibt die maximale Sitzungslebensdauer (in Minuten) zurück oder legt sie fest.|
|:point_right: SessionSweepInterval|Gibt den Intervall für den Sitzungs-Aufräumvorgang (in Minuten) zurück oder legt ihn fest.|