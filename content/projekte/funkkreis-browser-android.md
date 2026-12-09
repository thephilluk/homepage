---
title: "Funkkreis, Teil 3: Funken im Browser, auf Android und mit einem echten PTT-Gerät"
date: 2026-12-23
tags: ["funkkreis", "funk", "rust", "webassembly", "android"]
categories: ["Projekte"]
series: ["Funkkreis"]
series_order: 3
summary: "Derselbe Rust-Kern als WebAssembly im Browser, als Bibliothek in einer Android-App und auf einem günstigen PoC-Funkgerät mit Android 9 – und warum die Sprechtaste das schwierigste Bauteil ist."
---

Nach [Teil 1](/projekte/funkkreis-eigenes-funknetz/) und [Teil 2](/projekte/funkkreis-verschluesselung-repeater/) lief Funkkreis verschlüsselt und verwaltet – aber nur auf Rechnern. Funken am Schreibtisch ist ungefähr so praktisch wie ein Festnetztelefon mit Sprechtaste. Es musste also aufs Handy.

Für das iPhone gibt es bewusst keine eigene App: Ohne bezahltes Entwicklerkonto lassen sich iOS-Apps nur für sieben Tage selbst installieren. Das iPhone bekommt den Web-Client. Android bekommt eine richtige App. Und seit Kurzem liegt hier ein günstiges PTT-Funkgerät mit Android, das genau dafür gebaut ist.

## Im Browser

Browser können kein UDP. Deshalb steht zwischen Browser und Repeater eine kleine **Web-Brücke**, die Pakete aus einer WebSocket-Verbindung unverändert als UDP an den Repeater weitergibt und umgekehrt. Sie verschlüsselt nichts und entschlüsselt nichts – das macht der Browser selbst.

Denn der Kern läuft im Browser als **WebAssembly**: derselbe Rust-Code wie auf dem Desktop, mit Zustandsautomat, Verschlüsselung und Signaturen. Die Oberfläche drumherum ist schlichtes JavaScript.

Für Opus nutze ich die **WebCodecs**-API des Browsers (`AudioEncoder`/`AudioDecoder`) statt einer eigenen Opus-Bibliothek als WebAssembly. Ob **Safari** auf dem iPhone das mitmacht, war vorher nicht klar. Der Test war eindeutig: Encoder und Decoder laufen mit 16 kHz, 12 kbit/s ergeben dieselben 30 Byte pro 20-ms-Frame wie auf dem Desktop. Browser ohne WebCodecs-Audio werden nicht unterstützt und zeigen einen Hinweis.

Der erste echte Test war ein iPhone und ein Mac, beide im Browser, über Web-Brücke und Repeater: Gruppenruf und Notruf liefen – mit einem Haken, siehe unten.

## Android

Die Android-App ist in **Kotlin** mit **Jetpack Compose** geschrieben, der Funk-Teil ist wieder der Rust-Kern, diesmal als native Bibliothek über **UniFFI** eingebunden. Die App läuft als Vordergrunddienst, damit sie auch bei gesperrtem Bildschirm empfängt.

Der spannende Teil war die Sprechtaste. Ein Funkgerät, bei dem man erst das Handy entsperren und einen Knopf auf dem Bildschirm suchen muss, ist keins. Ich wollte die Lautstärketaste als PTT – auch bei ausgeschaltetem Bildschirm.

Bevor die echte App entstand, habe ich deshalb eine Wegwerf-App gebaut, die genau zwei Fragen beantworten sollte:

1. Kommt die Lautstärketaste bei gesperrtem und bei ausgeschaltetem Bildschirm an, mit Drücken **und** Loslassen?
2. Überlebt ein Vordergrunddienst unter **MIUI** eine Stunde im Hintergrund?

| Weg | Bildschirm an | gesperrt | aus |
| --- | --- | --- | --- |
| Bedienungshilfe | ✅ | ✅ | ❌ |
| MediaSession im Vordergrunddienst | ✅ | ✅ | ✅ |

Gewonnen hat die **MediaSession**: Der Dienst meldet sich wie ein Mediaplayer, und Android schickt ihm die Lautstärketasten auch bei dunklem Bildschirm. Eine Bedienungshilfe hätte zusätzlich bedeutet, der App sehr weitreichende Rechte zu geben – gut, dass sie nicht nötig war. Und ja, der Dienst hat die Stunde gesperrt in der Tasche durchgehalten, mit Autostart an und ohne Energiespar-Einschränkung.

## Ein echtes PTT-Funkgerät

Handys sind als Funkgerät nur bedingt geeignet: zerbrechlich, große Displays, keine richtige Sprechtaste. Es gibt aber günstige **PoC-Funkgeräte** („Push-to-talk over Cellular“): robuste Handfunkgeräte mit großer PTT-Taste, Drehknopf, SOS-Knopf – und Android drinnen. Ich habe mir eines davon besorgt, ein **MKMXPTT** mit Android 9.

Kleine Überraschungen beim Auspacken:

- **Nur 32 Bit.** Der Prozessor kann nur `armeabi-v7a`, die App musste zusätzlich dafür gebaut werden.
- **240 × 320 Pixel Display.** Die normale App-Oberfläche passt da nicht drauf. Es gibt jetzt eine kompakte Ansicht, die sich mit Drehknopf und Tasten bedienen lässt.
- **Keine Kamera.** Der übliche Einrichtungscode für die Verwaltung ist rund 100 Zeichen lang – das tippt niemand auf einem Funkgerät ein. Neue Lösung: Die Serveradresse steckt fest in der App, am Gerät gibt man nur einen sechsstelligen **Kurzcode** ein und vergleicht danach eine Prüfzahl mit der Anzeige im Admin-Browser (mehr dazu unten).

Die Tasten melden sich nicht als normale Tastendrücke, sondern die Firmware verschickt sie als systemweite Nachrichten, die auf eine vorinstallierte PTT-App zugeschnitten sind. Die App hört jetzt auf genau diese Nachrichten, im Hintergrund und bei dunklem Bildschirm. Sprechtaste und Notruf liegen dabei auf getrennten Knöpfen – Notruf aus Versehen beim Sprechen auszulösen, wäre das Letzte, was ich will.

## Wo ich hängengeblieben bin

**Nach dem Notruf war auf dem iPhone Stille.** Beim Beenden eines Notrufs fragte der Web-Client per `confirm()` nach. So ein modaler Dialog kann auf iOS den `AudioContext` anhalten, und danach kam kein Ton mehr, bis man die Seite neu lud. Jetzt reicht zweimal Tippen statt Dialog, jede Berührung weckt angehaltenes Audio wieder auf, und Encoder bzw. Decoder werden nach einem Fehler neu angelegt, statt stumm zu bleiben. Nebenbei zeigte die Teilnehmerliste „Akku 255 %“ – der Wert steht eigentlich für „Netzbetrieb oder unbekannt“.

**MIUI will nicht, dass du Apps selbst installierst.** Auf meinem **Redmi**-Testhandy geht „Über USB installieren“ nur mit eingelegter SIM-Karte. Play Protect hat bei mir die Wegwerf-App blockiert, weil sie eine Bedienungshilfe mitbrachte, und Android 13 sperrt die Bedienungshilfe zusätzlich hinter „Eingeschränkte Einstellungen zulassen“. Gelöst: APK per adb aufs Gerät schieben, mit dem Dateimanager installieren, Bedienungshilfe gar nicht erst verwenden.

**Run ▶ in Android Studio baut eine Test-APK.** Die lässt sich per Dateimanager nicht installieren. Für die Verteilung braucht es Build → Build APK(s).

**Die Lautstärketaste kommt doppelt.** Bei ausgeschaltetem Bildschirm schickt Android nach dem Loslassen noch ein, zwei Nachzügler hinterher, die man leicht für ein neues Drücken halten kann. Lösung: 150 ms nach dem Loslassen werden diese Ereignisse ignoriert.

**Sechs Ziffern sind kein Geheimnis.** Der lange Einrichtungscode enthält ein Geheimnis, mit dem das Gerät seinen Schlüssel bei der Verwaltung beglaubigt – so kann auch ein kompromittierter Server kein fremdes Gerät unterschieben. Einen sechsstelligen Code muss der Server aber kennen, um das Gerät zuzuordnen, und eine Prüfzahl, die nur aus dem Geräteschlüssel berechnet wird, könnte ein böswilliger Server in Sekunden nachbauen. Gelöst wie beim Zahlenvergleich bei Bluetooth: Gerät und Admin-Browser legen sich zuerst verdeckt auf je einen Zufallswert fest, erst danach entsteht daraus die Prüfzahl. Ein Betrüger hat damit genau einen Versuch mit einer Chance von 1 : 1 000 000, und der fällt auf.

**Das PoC-Gerät ließ zunächst keine fremden Apps zu.** Ab Werk war die Installation aus anderen Quellen gesperrt. Freigeschaltet habe ich sie über einen Wählcode in der Telefon-App.

**Die App-Verteilung ist Handarbeit.** Jede neue Version baue ich auf meinem Windows-PC und bringe sie einzeln auf jedes Gerät. Bei einem Handy geht das, bei mehreren Funkgeräten nicht mehr. Daran arbeite ich gerade (siehe unten).

## Was ich mitgenommen habe

Der Plan, einen Rust-Kern ohne Netz-, Datei- und Uhrzugriff zu bauen, hat sich hier ausgezahlt. Browser, Android und Desktop teilen sich Protokoll, Verschlüsselung und Rufsteuerung. Was je Plattform neu entstehen musste, war fast nur Bedienung und Audio.

Und eine Wegwerf-App für die riskanteste Frage – hier die Sprechtaste – ist gut investierte Zeit. Hätte die Lautstärketaste bei dunklem Bildschirm nicht funktioniert, wäre die ganze Android-App sinnlos gewesen.

## Stand

Der Web-Client läuft auf iPhone und Mac, die Android-App auf meinem Redmi und auf dem PoC-Funkgerät. Gerade entsteht ein Auto-Update für die Android-App mit einem Testkanal für mich und einem stabilen Kanal für alle anderen.

Geplant sind außerdem eigene Handgeräte auf **ESP32-S3**-Basis. Der Kern ist dafür schon vorbereitet, die Hardware aber noch nicht so weit. Wenn es dazu etwas zu erzählen gibt, wird das wohl Teil 4.
