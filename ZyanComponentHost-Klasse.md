![](ZyanComponentHost-Klasse_germany.gif) **Deutsch**
### ZyanComponentHost-Klasse
Namensraum: **Zyan.Communication**

Hostet Komponenten und veröffentlicht diese für den entfernten Zugriff. 

||Member||Beschreibung
|![](ZyanComponentHost-Klasse_method.png) _Konstruktor_|Erzeugt eine neue Instanz des Komponentenhosts.
|![](ZyanComponentHost-Klasse_method.png) Dispose|Beendet das Komponentenhosting und gibt alle verwendeten Ressourcen frei.
|![](ZyanComponentHost-Klasse_method.png) GetRegisteredComponents|Gibt eine Liste mit allen registrierten Komponenten zurück.
|![](ZyanComponentHost-Klasse_method.png) PublishEvent|Veröffentlicht ein Ereignis einer Serverkomponente über den Benachrichtigungsdienst.
|![](ZyanComponentHost-Klasse_method.png) RegisterComponent|Registriert eine bestimmte Komponente im Komponentenkatalog des Hosts.
|![](ZyanComponentHost-Klasse_method.png) StartNotificationService|Startet den Benachrichtigungsdienst.
|![](ZyanComponentHost-Klasse_method.png) StopNotificationService|Beendet den Benachrichtigungsdienst.
|![](ZyanComponentHost-Klasse_method.png) UnregisterComponent|Hebt die Registrierung einer bestimmten Komponente auf.
|![](ZyanComponentHost-Klasse_property.png) ComponentCatalog|Gibt den zu veröffentlichenden Komponenten-Katalog zurück, oder legt ihn fest.
|![](ZyanComponentHost-Klasse_property.png) Hosts **_(statisch)_**|Gibt eine Auflistung aller bekanten Komponentenhosts in der Anwendungsdomäne zurück.
|![](ZyanComponentHost-Klasse_property.png) IsNotificationServiceRunning|Gibt zurück, ob der Benachrichtigungsdienst läuft, oder nicht.
|![](ZyanComponentHost-Klasse_property.png) Name|Gibt den Namen des Komponentenhosts zurück.
|![](ZyanComponentHost-Klasse_property.png) NotificationService|Gibt den Benachrichtigungsdienst zurück.
|![](ZyanComponentHost-Klasse_property.png) SessionManager|Gibt die Sitzungsverwaltung zurück.
|![](ZyanComponentHost-Klasse_property.png) SerializationHandling|Gibt die Verwaltung für benutzerdefinierte Serialisierungsbehandlung zurück.
|![](ZyanComponentHost-Klasse_event.png) AfterInvoke|Ereignis: Nachdem ein Komponentenaufruf durchgeführt wurde.
|![](ZyanComponentHost-Klasse_event.png) BeforeInvoke|Ereignis: Bevor ein Komponentenaufruf durchgeführt wird.
|![](ZyanComponentHost-Klasse_event.png) InvokeCanceled|Ereignis: Wenn ein Komponentenaufruf abgebrochen wurde.|
|![](ZyanComponentHost-Klasse_event.png) ClientLoggedOn|Ereignis: Nachdem sich ein Client angemeldet hat.|
|![](ZyanComponentHost-Klasse_event.png) ClientLoggedOff|Ereignis: Nachdem sich ein Client abgemeldet hat.|





