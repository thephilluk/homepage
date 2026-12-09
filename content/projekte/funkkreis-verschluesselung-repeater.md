---
title: "Funkkreis, Teil 2: Verschlüsselung, Repeater und Verwaltung"
date: 2026-12-16
tags: ["funkkreis", "funk", "rust", "kryptografie", "docker"]
categories: ["Projekte"]
series: ["Funkkreis"]
series_order: 2
summary: "Ende-zu-Ende-Verschlüsselung mit AES-GCM, signierte Sprache, ein Repeater, der nichts mitlesen kann, und eine Verwaltung, die Geräte zulässt und Konfigurationen verteilt."
---

In [Teil 1](/projekte/funkkreis-eigenes-funknetz/) ging es um das Grundgerüst: Paketformat, Sprechtaste, Audio. Damit konnten zwei Rechner im LAN miteinander funken – und jeder andere im selben Netz konnte mithören und sich als beliebiger Teilnehmer ausgeben. Für einen ersten Test völlig in Ordnung, für alles danach nicht.

Dieser Teil handelt davon, wie aus „alle hören alles“ ein Netz wurde, in dem nur Berechtigte mithören, jede Sendung einem Gerät zugeordnet werden kann und ich nicht für jede Änderung jede Konfigurationsdatei von Hand anfassen muss.

## Verschlüsselung: AES-256-GCM

Jedes Paket wird Ende-zu-Ende mit **AES-256-GCM** verschlüsselt. Welcher Schlüssel, steht im Header als Key-ID:

| Key-ID | Schlüssel | wofür |
| --- | --- | --- |
| 0 | keiner | Klartext, für Tests |
| 1–252 | Gruppenschlüssel | Rufe in eine Gruppe |
| 253 | Systemschlüssel | All Call und Notruf |
| 254 | Paarschlüssel | Einzelruf, SMS an eine Person |
| 255 | Admin-Schlüssel | Fernbefehle (Sperren, Mithören) |

„Mithören“ ist das, was bei DMR „Remote Monitor“ heißt: Das Zielgerät öffnet für 10 oder 30 Sekunden sein Mikrofon und schickt den Ton als Einzelruf an den Admin, ohne Anzeige und ohne Ton am Gerät. Gedacht ist das für den Notfall, etwa wenn jemand nach einem Notruf nicht mehr antwortet. Das Gerät führt den Befehl nur aus, wenn er mit dem Admin-Schlüssel verschlüsselt und signiert ist und der Absender in seiner Freigabeliste steht. Alle, die Funkkreis nutzen, wissen davon.

Der Header selbst bleibt lesbar, geht aber als „Additional Authenticated Data“ in die Verschlüsselung ein. Wer ein Bit im Header ändert, bricht die Prüfung. Das ist wichtig, weil der Repeater den Header lesen muss, um zu wissen, wohin ein Paket geht – den Inhalt braucht er nie. Er hat keine Schlüssel und kann nichts mitlesen.

Die **Paarschlüssel** für Einzelrufe werden nicht verteilt, sondern von beiden Seiten selbst berechnet. Ein eigenes Schlüsselpaar dafür gibt es nicht: Der eigene Ed25519-Signaturschlüssel und der öffentliche Ed25519-Schlüssel des Gegenübers werden für X25519 umgerechnet, das gemeinsame Geheimnis geht danach durch HKDF. Wer die öffentlichen Schlüssel kennt, kann damit trotzdem nichts entschlüsseln.

### Die Nonce

GCM hat eine harte Regel: Eine Nonce darf mit demselben Schlüssel nie zweimal vorkommen. Passiert das doch, ist die Verschlüsselung praktisch wertlos. Bei mir ist die Nonce 12 Byte lang: System-ID (2 Byte), Quell-ID (3 Byte) und die unteren 7 Byte eines 64-Bit-**Sender-Zählers**, der pro Gerät nur steigt. 2⁵⁶ Werte reichen bei 25 Paketen pro Sekunde für rund 90 Millionen Jahre Dauersenden.

Nur: Wo speichert man einen Zähler, der 25-mal pro Sekunde hochzählt, ohne bei späteren ESP32-Geräten den Flash kaputtzuschreiben? Lösung: Beim Start reserviert das Gerät einen Block von 65 536 Werten und speichert nur dessen Obergrenze. Das reicht für gut 40 Minuten Dauersenden. Ist nur noch ein Achtel übrig, wird der nächste Block reserviert und gespeichert, bevor weitergezählt wird. Klappt das Speichern nicht, sendet das Gerät nicht mehr. Stürzt es ab, geht es beim nächsten Start ab der gespeicherten Grenze weiter. Ein paar verschenkte Zählerwerte sind egal, eine doppelte Nonce nicht.

Auf der Empfängerseite merkt sich jedes Gerät pro Absender den höchsten Zählerstand und ein Fenster der letzten 64 Werte. Alte oder doppelte Pakete fliegen raus – so lässt sich ein mitgeschnittener Ruf nicht später wieder einspielen.

## Signaturen: wer hat das gesagt?

Verschlüsselung allein beweist nur, dass jemand mit dem Gruppenschlüssel gesendet hat. Bei zehn Geräten in einer Gruppe ist das nicht sehr aussagekräftig. Deshalb hat jedes Gerät zusätzlich ein eigenes **Ed25519**-Schlüsselpaar und signiert seine Pakete.

Bei Kurznachrichten, Status und Notruf ist das einfach: jedes Paket eine Signatur. Bei Sprache wären 25 Signaturen pro Sekunde für spätere Handgeräte zu viel und kosten zu viel Bandbreite. Daher:

- Rufbeginn und Rufende werden einzeln signiert.
- Jedes 12. Sprachpaket (alle 480 ms) trägt einen **Signaturblock**: die Hashes der elf vorangegangenen Pakete (je 8 Byte gekürztes SHA-256) plus eine Signatur, die diese Liste und das Paket selbst abdeckt.
- Fehlt ein Paket, prüft der Empfänger die übrigen trotzdem gegen ihre Hashes. Stimmt ein vorhandenes nicht, wird der Ruf abgebrochen.

Das kostet etwa 3 kbit/s pro Ruf. Der Preis dafür: Ein gefälschtes Stück Sprache ist höchstens eine halbe Sekunde zu hören, bevor es auffliegt.

## Der Repeater

Für alles außerhalb des eigenen LANs gibt es den **Repeater**: ein kleiner Rust-Dienst, der Pakete an die richtigen Teilnehmer verteilt, die Sendeerlaubnis vergibt und weiß, wer gerade angemeldet ist. Er läuft bei mir als Docker-Container mit einem `scratch`-Image, also nur das statisch gelinkte Programm ohne Betriebssystem drumherum. Gebaut und ausgerollt wird per CI, sobald ich einen Versions-Tag setze.

Daneben gibt es ein **Gateway**, das ein LAN im Multicast-Modus mit dem Repeater verbindet, sodass Geräte zu Hause und unterwegs in derselben Gruppe sprechen.

## Verwaltung: Geräte zulassen, Konfiguration verteilen

Jedes Gerät hat einen **Codeplug** – so heißt bei Funkgeräten die Konfiguration: eigene ID, Kanäle, Gruppen, Kontakte mit ihren öffentlichen Schlüsseln. Bei zwei Geräten pflegt man das von Hand. Bei zehn wird es lästig, und spätestens beim ersten Schlüsselwechsel fehleranfällig.

Deshalb gibt es eine **Verwaltung** mit Web-Oberfläche:

- **Geräte zulassen:** Ein neues Gerät wird per Code oder Link eingerichtet. Die Verwaltung führt eine signierte Liste der zugelassenen Geräte, und der Repeater lässt nur diese herein.
- **Zentrale Codeplugs:** Rollen, Gruppen und Kanalplan werden in der Verwaltung gepflegt und als signierte Pakete an die Geräte verteilt. Vor dem Verteilen zeigt sie, was sich für welches Gerät ändert.
- **Kreise:** Geräte lassen sich in getrennte Kreise einteilen, die sich nicht gegenseitig hören, nicht im Notruf landen und sich nicht in der Teilnehmerliste sehen.
- **Leitstelle:** Eine Browser-Oberfläche zeigt den Funkverkehr der Gruppen, Status und Notrufe und kann selbst rufen.

Wichtig war mir: Zentrale Verwaltung ist ein Angebot, keine Pflicht. Ein Gerät mit lokal gepflegtem Codeplug ist gleichwertig.

Die geheimen Schlüssel der Verwaltung liegen in einem Tresor, den der Browser mit einer eigenen Passphrase ver- und entschlüsselt. Der Server speichert nur das Chiffrat und sieht die Schlüssel nie im Klartext – die Kryptografie läuft als WebAssembly im Browser, mit demselben Rust-Code wie auf den Geräten.

## Wo ich hängengeblieben bin

**Das Replay-Fenster darf sich nicht verschieben lassen.** Naheliegend wäre, den Zählerstand gleich beim Empfang fortzuschreiben. Dann könnte aber jemand ein Paket mit gefälschtem, sehr hohem Zähler schicken, und alle echten Pakete danach würden als „zu alt“ verworfen. Lösung: Das Fenster wird erst nach erfolgreicher Entschlüsselung und Signaturprüfung fortgeschrieben.

**Die Admin-Oberfläche lud nicht fertig.** Manchmal hing die Seite einfach, ohne Fehlermeldung. Ursache war die kleine HTTP-Bibliothek **tiny_http**: Ihr Thread-Pool startete nur dann einen neuen Thread, wenn gerade keiner wartete. Kamen zwei Verbindungen kurz hintereinander, blieb die zweite liegen, bis eine Keep-Alive-Verbindung geschlossen wurde. Gelöst mit einer gepatchten Kopie der Bibliothek im Repo – eine geänderte Zeile – und einem Test mit sechs gleichzeitigen Verbindungen.

**Neue Konfigurationen kamen zu spät an.** Anfangs fragten die Geräte beim Start und danach alle zehn Minuten nach, ob es einen neuen Stand gibt. Nach einer Änderung hieß das: bis zu zehn Minuten warten. Öfter fragen hätte Last und Akku gekostet. Jetzt schreibt die Verwaltung beim Verteilen eine signierte Übersicht der Stände, der Repeater gibt angemeldeten Geräten Bescheid, und die holen sich den neuen Stand sofort.

**Eine Sperre muss einen Neustart überleben.** Per Fernbefehl lässt sich ein verlorenes Gerät stummschalten. In der ersten Version war die Sperre nach einem Neustart der App wieder weg, was den Sinn ziemlich verfehlt. Jetzt speichert das Gerät sie lokal, und sie übersteht Neustart, Neuladen und neue Codeplugs. Ehrlicherweise ist das ein Betriebsmittel und kein Diebstahlschutz: Wer an das Gerät kommt, kann die Datei löschen.

## Was ich mitgenommen habe

Kryptografie ist selten an der offensichtlichen Stelle schwierig. AES-GCM und Ed25519 aufzurufen ist eine Zeile. Die Arbeit steckt in den Fragen drumherum: Woher kommt die Nonce nach einem Absturz? Wann darf ich einer Information aus einem Paket trauen? Was passiert, wenn ein Gerät verloren geht?

Und: Auch kleine, unscheinbare Abhängigkeiten können Fehler haben, die erst unter echter Nutzung im Browser auffallen.

## Stand

Verschlüsselung, Signaturen, Repeater, Gateway, Verwaltung, Kreise und Leitstelle laufen. Ein Schlüsselaustausch per Funk – öffentliche Schlüssel übertragen und per kurzer Zahlenfolge abgleichen – ist angedacht, aber noch nicht gebaut. In Teil 3 geht es darum, wie das Ganze in den Browser und aufs Handy kam.
