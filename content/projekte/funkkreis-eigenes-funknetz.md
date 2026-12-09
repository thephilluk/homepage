---
title: "Funkkreis, Teil 1: Ein eigenes Funknetz über WLAN"
date: 2026-12-09
tags: ["funkkreis", "funk", "rust", "opus"]
categories: ["Projekte"]
series: ["Funkkreis"]
series_order: 1
summary: "Gruppenruf per Sprechtaste, Notruf, Kurznachrichten – wie Digitalfunk, nur über WLAN und Internet. Teil 1 der Reihe: warum ich mir das antue und wie das Protokoll aussieht."
---

Ich mag Funkgeräte. Sprechtaste drücken, reden, loslassen, und alle in der Gruppe haben es gehört – ohne Wählen, ohne Klingeln, ohne „Hörst du mich?“. Digitalfunk wie DMR macht das richtig gut: Gruppenrufe, Einzelrufe, Notruf mit Vorrang, Statusmeldungen, Kurznachrichten. Nur braucht man dafür eben Funkgeräte, Frequenzen und je nach Einsatz eine Zuteilung.

Gleichzeitig hat heute jeder ein Handy in der Tasche und fast überall WLAN oder mobiles Netz. Also war die Frage naheliegend: Wie viel von dem DMR-Gefühl bekomme ich hin, wenn ich die Funkstrecke einfach durch IP ersetze?

Daraus ist **Funkkreis** geworden: ein Sprech- und Datenfunksystem über WLAN und Internet, das sich wie ein Funkgerät bedient. Es läuft inzwischen auf dem Desktop, im Browser und auf Android. Diese Reihe hat drei Teile:

1. **Grundlagen und Protokoll** (dieser Beitrag)
2. Verschlüsselung, Repeater und Verwaltung
3. Browser, Android und ein echtes Funkgerät

## Was es können soll

Ich habe mir vorher aufgeschrieben, was rein soll und was ausdrücklich nicht:

- **Gruppenruf per PTT**: Taste halten, sprechen, alle in der Gruppe hören mit
- **Einzelruf** an einen bestimmten Teilnehmer, **All Call** an alle
- **Notruf** mit Vorrang, der so lange Alarm schlägt, bis ihn jemand quittiert
- **Kurznachrichten, Statusmeldungen, Radio Check** und eine Teilnehmerliste, wer gerade online ist
- **Ende-zu-Ende-Verschlüsselung und Signaturen**, im Protokoll von Anfang an vorgesehen
- bis zu 20 Teilnehmer pro System – es ist ein Hobbyprojekt, kein Leitstellen-Netz

Nicht dabei: Kompatibilität zu echtem DMR oder zu Funkgeräten über HF. Funkkreis klingt nach DMR und bedient sich ähnlich, ist aber ein eigenes Protokoll.

## Erst die Spezifikation, dann der Code

Bevor eine Zeile Code entstand, gab es eine Spezifikation: Paketformat Byte für Byte, Zustandsautomat, Zeitwerte, Sicherheitsverfahren. Das klingt nach Overkill für ein Bastelprojekt, war aber die beste Entscheidung des ganzen Projekts. Jede spätere Frage („Was passiert, wenn zwei gleichzeitig drücken?“) hatte eine Stelle, an der die Antwort steht – und wenn nicht, wurde sie dort nachgetragen, bevor jemand sie im Code anders beantwortet.

Geschrieben ist das Ganze in **Rust**, als ein Workspace mit Crates für Protokoll, Kryptografie, Kern, Audio und die einzelnen Anwendungen. Protokoll und Kern haben bewusst keinen Zugriff auf Netz, Dateien oder Uhr. Zeit und Zufall kommen von außen rein. Dadurch läuft derselbe Kern auf dem Desktop, als WebAssembly im Browser und auf Android, und lässt sich mit simulierter Zeit durchtesten.

Ehrlicherweise: Den größten Teil des Codes hat **Claude Code** geschrieben, auf einer eigenen Entwicklungs-VM. Spezifikation, Entscheidungen, Tests an echten Geräten und das Fluchen, wenn etwas nicht ging, kamen von mir.

## Zwei Betriebsarten, ein Paketformat

Funkkreis kennt zwei Modi:

- **LAN-Modus:** Alle Geräte im selben Netz senden per UDP-Multicast direkt aneinander. Kein Server, nichts einzurichten außer der Konfiguration.
- **Repeater-Modus:** Die Geräte sprechen per UDP mit einem zentralen Repeater, der die Pakete verteilt und vergibt, wer gerade senden darf. Damit geht es auch übers Internet.

{{< mermaid >}}
flowchart LR
  subgraph LAN["LAN-Modus (Multicast)"]
    A[Desktop] <--> BUS[(WLAN / LAN)]
    B[Desktop] <--> BUS
  end
  subgraph REP["Repeater-Modus (Unicast)"]
    C[Desktop] <-->|UDP| R[Repeater]
    D[Android] <-->|UDP| R
    E[Browser] <-->|WebSocket| R
  end
{{< /mermaid >}}

Das Paketformat ist in beiden Modi gleich. Jedes Paket beginnt mit einem festen Header von 30 Byte:

| Bytes | Feld | Inhalt |
| --- | --- | --- |
| 2 | Magic | `0x46 0x4B`, also „FK“ |
| 1 | Version / Flags | verschlüsselt, letztes Paket, Notruf, Quittung erbeten |
| 1 | Pakettyp | Sprache, Rufende, SMS, Status, Notruf … |
| 2 | System-ID | trennt mehrere Netze |
| 3 + 3 | Quell- und Ziel-ID | 24 Bit, wie bei DMR |
| 1 | Zieltyp / Priorität | Gruppe, Einzel, Alle; normal, hoch, Notruf |
| 1 | Key-ID | welcher Schlüssel, 0 = Klartext |
| 4 | Ruf-ID | Zufallswert pro Ruf |
| 2 | Sequenz | zählt innerhalb des Rufs |
| 8 | Sender-Zähler | steigt monoton, nie wiederholt |
| 2 | Nutzlastlänge | |

Die Teilnehmer- und Gruppennummern sind wie bei DMR 24 Bit breit, `0xFFFFFF` ist „alle“. Der Header ist bei verschlüsselten Paketen lesbar, aber gegen Veränderung geschützt – dazu mehr in Teil 2.

## Wer darf sprechen?

Das Spannendste an einem Funkprotokoll ist nicht die Sprache, sondern die Frage, wer gerade senden darf. Im LAN-Modus gibt es keinen Server, der das entscheidet. Deshalb gilt **Listen before talk**:

1. PTT gedrückt: Das Gerät prüft, ob in den letzten 300 ms jemand in der Gruppe gesendet hat. Wenn ja, kommt der Busy-Ton.
2. Ist der Kanal frei, schickt das Gerät 80 ms lang Ankündigungen („ich rufe gleich“), erst dann kommt Sprache.
3. Drücken zwei gleichzeitig, sehen beide während dieser 80 ms die Ankündigung des anderen. Gewinner ist der mit der höheren Priorität, bei Gleichstand der mit der kleineren Ruf-ID. Der andere bekommt den Busy-Ton.

Danach kommt die **Hangtime**: Nach einem Ruf bleibt der Kanal kurz reserviert, damit die Antwort auf denselben Ruf geht. Und es gibt eine Sendezeitbegrenzung, damit eine eingeklemmte Taste nicht ewig den Kanal blockiert. Im Repeater-Modus übernimmt der Repeater die Vergabe, das Ergebnis fühlt sich gleich an.

Der Kern ist ein Zustandsautomat mit den Zuständen `IDLE`, `TX_REQ`, `TX`, `RX` und `HANG`, und weil die Zeit von außen kommt, lassen sich Kollisionen, Abrisse und Hangtime in Tests auf die Millisekunde nachstellen.

## Audio

Für Sprache nutze ich **Opus**: 16 kHz mono, 12 kbit/s, mit eingebauter Fehlerkorrektur (FEC). Zwei Frames à 20 ms pro Paket ergeben 25 Pakete pro Sekunde. Mit Header, Verschlüsselung und IPv4/UDP-Overhead sind das rund 28 kbit/s pro Ruf – das schafft jedes WLAN und jedes Mobilnetz.

Auf Empfängerseite sitzt ein Jitterbuffer, der bei 80 ms startet und sich anpasst. Fehlt ein Paket, überbrückt Opus die Lücke. Kommt 300 ms lang nichts, gilt der Ruf als abgerissen.

Die Töne – Sprecherlaubnis, Belegt, Rogerpiep, Notruf – erzeugt jedes Gerät selbst, übertragen wird davon nichts.

Ziel für die erste Abnahme war: zwei Rechner im LAN hören sich gegenseitig, Mund-zu-Ohr unter 250 ms, und bei gleichzeitigem Drücken sendet nur einer. Gruppenruf und Kollision haben mit einem Windows-PC und einem MacBook geklappt. Die Latenz habe ich nicht nachgemessen, verzögert angefühlt hat sie sich aber nicht.

## Wo ich hängengeblieben bin

**Multicast im WLAN ist schlechter als sein Ruf.** Access Points senden Multicast mit niedriger Basisrate, ohne Wiederholung, und Geräte im Stromsparmodus verpassen ihn einfach. Für Sprache ist das keine gute Grundlage. Abhilfe: „Multicast-to-Unicast“ am Access Point einschalten oder auch im LAN einen Repeater nutzen. Weil das Protokoll beides kann, musste ich nichts umbauen. Browser und Android laufen ohnehin über den Repeater.

**Ein Terminal weiß nicht, wann du eine Taste loslässt.** Die erste Oberfläche war eine reine Kommandozeile mit Leertaste als Sprechtaste. Nur melden die meisten Terminals zwar, dass eine Taste gedrückt wurde, aber nicht, dass sie wieder losgelassen wurde. Gelöst: Halten, wo das Terminal das Loslassen meldet (Windows, Terminals mit Kitty-Tastaturprotokoll), sonst Umschalten per Leertaste. Richtige Sprechtasten kamen erst mit der grafischen Oberfläche.

**Das „letzte Paket“-Flag kostet Latenz.** Ursprünglich sollte das letzte Sprachpaket markiert werden. Beim Festlegen der Details fiel auf: Das Gerät weiß erst beim nächsten Frame, dass keiner mehr kommt – 20 ms verschenkt. Jetzt beendet ein eigenes Paket den Ruf, dreimal gesendet, falls eines verloren geht.

**Die Entwicklungs-VM ist zu klein für Windows-Builds.** Entwickelt wird auf einer VM mit 3 GB RAM. Für Tests und Linux reicht das, aber der Cross-Build der grafischen Oberfläche für Windows lief in den Speicher. Ich habe eine Weile an Speichergrenzen und Debug-Infos gedreht und es dann gelassen: Die Windows-Version baue ich nativ auf meinem PC.

## Was ich mitgenommen habe

Eine Spezifikation vorab hat sich mehr als gelohnt, gerade wenn ein Großteil des Codes nicht von mir selbst getippt wird. Sie ist die Stelle, an der ich Entscheidungen treffe, statt sie mir aus dem Code zurückzuholen. Und: Netzwerkprotokolle, die im Kabel perfekt laufen, sollte man früh im echten WLAN testen.

## Stand

Gruppenruf, Einzelruf, All Call, Notruf, Kurznachrichten, Status und Teilnehmerliste laufen, im LAN wie über den Repeater. Es gibt eine Kommandozeile und eine grafische Oberfläche für Windows, macOS und Linux. Wie aus „alle hören alles“ ein verschlüsseltes und verwaltetes Netz wurde, steht in Teil 2.
