![](ZyanConnection-Klasse_germany.gif) **Deutsch**
### ZyanConnection-Klasse
Namensraum: **Zyan.Communication**

Stellt eine Verbindung zu einem laufenden Zyan-Komponentenhost her.

||Member||Beschreibung
|![](ZyanConnection-Klasse_method.png) _Konstruktor_|Erzeugt eine neue Verbindung.
|![](ZyanConnection-Klasse_method.png) CreateProxy<T>|Erzeugt ein lokales Stellvertreterobjekt für die Kommunikation mit einer bestimmten Serverkomponente.
|![](ZyanConnection-Klasse_method.png) SubscribeEvent|Registriert einen Client für den Empfang von Benachrichtigungen bei einem bestimmten Ereignis.
|![](ZyanConnection-Klasse_method.png) UnsubscribeEvent|Hebt eine Registrierung für den Empfang von Benachrichtigungen eines bestimmten Ereignisses auf.
|![](ZyanConnection-Klasse_method.png) Dispose|Schließt die Serververbindung und gibt verwaltete Resourcen frei
|![](ZyanConnection-Klasse_property.png) ComponentHostName|Gibt den Namen des Komponentenhosts zurück.
|![](ZyanConnection-Klasse_property.png) Connections _**(statisch)**_|Gibt eine Auflistung aller bekanten Verbindungen zurück.
|![](ZyanConnection-Klasse_property.png) ServerUrl|Gibt den URL zum Server-Prozess zurück.
|![](ZyanConnection-Klasse_property.png) CallInterceptionEnabled|Gibt zurück, ob registrierte Aufrufabfangvorrichtungen verarbeitet werden, oder legt diest fest.
|![](ZyanConnection-Klasse_property.png) CallInterceptors|Gibt eine Auflistung der registrierten Aufrufabfangvorrichtungen zurück.
|![](ZyanConnection-Klasse_property.png) SerializationHandling|Gibt die Verwaltung für benutzerdefinierte Serialisierungsbehandlung zurück.
|![](ZyanConnection-Klasse_event.png) AfterInvoke|Ereignis: Nachdem ein Komponentenaufruf durchgeführt wurde.
|![](ZyanConnection-Klasse_event.png) BeforeInvoke|Ereignis: Bevor ein Komponentenaufruf durchgeführt wird.
|![](ZyanConnection-Klasse_event.png) InvokeCanceled|Ereignis: Wenn ein Komponentenaufruf abgebrochen wurde.
|![](ZyanConnection-Klasse_event.png) Error|Ereignis: Wenn während der Verarbeitung eines entfernten Methodenaufrufs ein Fehler auftritt.|