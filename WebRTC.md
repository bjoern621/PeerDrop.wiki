# **Technische Klassen**

### `WebRTCService`
Eine Klasse, welche die gesamte technische Funktionalität implementiert für das Verbinden und Aufrechterhalten einer Peer-To-Peer Connection. Zusätzlich ist diese Klasse auch für die DataChannels (Dateiübertragung) verantwortlich.

### `PeerConnectionManager`
Eine Abstraktionsschicht, welche auf dem `WebRTCService` sitzt und benötigende Kommunikationen über den Server (websocket) mit dem anderen Peer verwaltet. Unter anderem die Close Nachricht an den anderen Peer zwecks einem sauberen Verbindungsabbau sowie der Handshake für die Verbindungsabsprache.

***

# **Interklassikale Kommunikation zwischen den Components und WebRTC Dienst**

### `WebRTC` -- `PeerConnectionManager`
Der `PeerConnectionManager` ist eine Zwischenschicht, welche den Übergang von der technischen WebRTC Logik zu den einzelnen UI Components wie `LandingPage` oder `DataSharingPage` darstellt. Um Abhängigkeiten zu minimieren und eine loose Kopplung zu haben, kommuniziert der `WebRTCService` ganz abstrakt mit dem `PeerConnectionManager` über Events. Das heißt für alle relevanten beobachtbaren Dinge werden Events emittiert, auf denen bestimmte Klassen (wie der PeerConnectionManager) hören und darauf entsprechend reagieren.

### `PeerConnectionManager` -- Components (`LandingPage`, `DataSharingPage`)
Der `PeerConnectionManager` kommuniziert mit den Components über sogenannte Callback Funktionen. Das heißt im `PeerConnectionManager` gibt es Referenzen auf Methoden, welche undefined oder gesetzt werden können durch entsprechende Setter. Somit kann dann entsprechend eine Callback Funktion ausgeführt werden bei einem bestimmten Event der `WebRTCService` Klasse. Dafür muss aber im UseEffect (beim Mounten der Komponente) der entsprechende benötigte Callback für den `PeerConnectionManager` gesetzt werden.