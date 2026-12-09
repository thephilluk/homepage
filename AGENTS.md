# Briefing: Beiträge für thephilluk.de schreiben

Private Homepage von Philip Zirzow (Systemadministrator, Hannover). Hugo + Blowfish-Theme,
statisch, deployt per GitHub Actions auf einen Hetzner-vServer. Technisches Setup: `SETUP.md`.

**Nicht committen und nicht pushen.** Philip committet selbst. Jeder Push auf `main` geht sofort live.

---

## 1. Wo Beiträge hingehören

| Section  | Pfad                         | Inhalt                                                      | `categories`   |
| -------- | ---------------------------- | ----------------------------------------------------------- | -------------- |
| Projekte | `content/projekte/<slug>.md` | Dinge, die gebaut wurden (Hardware, Software, Museum-Tools) | `["Projekte"]` |
| Homelab  | `content/homelab/<slug>.md`  | Setups, Fehlersuche, Notizen aus dem Serverschrank          | `["Homelab"]`  |

- Dateiname = URL-Slug: klein, Kebab-Case, keine Umlaute (`hsm-badge.md`, `proxmox-backup.md`).
- Mit Bildern: Page Bundle statt Einzeldatei, also `content/projekte/<slug>/index.md` und die Bilder im selben Ordner.
- **Beiträge nur auf Deutsch.** Keine `.en.md`-Fassung anlegen. Die englischen Section-Seiten verweisen bewusst auf die deutschen Listen.
- Neue Sections nur nach Rücksprache. Sie müssten auch in `mainSections` (`config/_default/params.toml`), in den Menüs und als EN-Index angelegt werden.

## 2. Front Matter

YAML, wie im bestehenden Beitrag `content/projekte/hsm-badge.md`:

```yaml
---
title: "Kurzer Titel: Untertitel, der neugierig macht"
date: 2026-12-09
draft: true
tags: ["kleinbuchstaben", "mit-bindestrich", "produktname"]
categories: ["Projekte"]
summary: "Ein bis zwei Sätze für Listenansicht, Startseite und Meta-Description."
---
```

- `draft: true` lassen. Philip entscheidet, wann ein Beitrag veröffentlicht wird.
- `summary` ist Pflicht. Weil `summaryLength = 0` gesetzt ist, erzeugt Hugo keine automatische Zusammenfassung. Ohne `summary` bleibt die Vorschau in Listen und auf der Startseite (`showRecent`) leer. Sie ist außerdem die Meta-Description (`metaDescriptionOrder`: summary → description → site).
- `date` im Format `JJJJ-MM-TT`, nicht in der Zukunft (`buildFuture = false`), sonst fehlt der Beitrag im Build.
- Tags: klein geschrieben, vorhandene Tags wiederverwenden (z. B. `hsm` für alles rund ums Straßenbahnmuseum).
- Inhaltsverzeichnis, Lesezeit, Wortzahl und Autor werden automatisch angezeigt, also nicht im Front Matter abschalten.
- Achtung: `archetypes/default.md` erzeugt TOML-Front-Matter (`+++`) ohne `summary`/`tags`. Nach `hugo new` auf das YAML-Schema oben umstellen.

## 3. Aufbau und Stil

Vorbild ist `content/projekte/hsm-badge.md`.

- **Ich-Perspektive, Leser wird geduzt.** Nicht „wir“, außer es ist wirklich eine Gruppe gemeint (z. B. das Museumsteam).
- **Ton:** locker, trocken, leicht selbstironisch, ohne Marketing-Sprache und Superlative. Ehrlich sagen, was nicht funktioniert hat oder noch offen ist.
- **Typischer Aufbau:**
  1. Einstieg ohne Überschrift: zwei, drei Absätze, wie es dazu kam
  2. `##`-Abschnitte zur Sache (Warum, Was drauf ist, Umsetzung)
  3. `## Wo ich hängengeblieben bin`: Stolpersteine, jeweils **fett eingeleitet**, mit Lösung
  4. `## Was ich mitgenommen habe`: kurze Reflexion
  5. `## Stand`: was läuft, was offen ist
- Nur `##` und `###`. `#` ist der Titel. Das Inhaltsverzeichnis nimmt `##` bis `####` auf.
- Rohes HTML im Markdown wird gerendert (`goldmark.renderer.unsafe = true`). Es gibt also keinen technischen Schutz gegen eingefügte `<iframe>`- oder `<script>`-Tags, die Regeln unten gelten umso strenger.
- Gedankenstrich `–` mit Leerzeichen, kein `-`/`--`.
- Code, Dateinamen, Funktionen und Befehle in Backticks, längere Snippets als Codeblock mit Sprachangabe.
- Eigennamen von Geräten und Apps beim ersten Auftreten **fett**.
- Links sparsam und sinnvoll: Hersteller-/Projektseite, Repo, Doku.

### Verfügbare Shortcodes

- Eigene: `columns` (zweispaltig, Trenner `<--->`), `center`, siehe `SETUP.md`.
- Unbedenkliche Blowfish-Shortcodes (geprüft gegen `themes/blowfish/layouts/shortcodes/`, laden nichts von außen, JS/CSS wird lokal gebündelt):
  `lead`, `alert`, `badge`, `button`, `icon`, `keyword`, `keywordList`, `list`, `article`, `accordion`/`accordionItem`, `tabs`/`tab`, `timeline`/`timelineItem`, `mermaid`, `katex`, `chart`, `swatches`, `typeit`, `email`, `ltr`/`rtl`.
- Nur mit **lokalen Dateien** aus dem Page Bundle: `figure`, `gallery`, `carousel`, `video`, `screenshot`. Keine `http(s)://`-Quellen.
- **Verboten**, weil sie Inhalte von fremden Servern laden (im Browser der Besucher oder als Remote-Abruf beim Build):
  - Blowfish: `youtubeLite`, `gist`, `github`, `gitlab`, `codeberg`, `gitea`, `forgejo`, `huggingface`, `ansible`, `codeimporter`, `mdimporter`
  - Hugo-intern: `youtube`, `vimeo`, `x`, `instagram`
  - jedes `<iframe>`, `<script src=…>` und externe Bild-URLs

  Stattdessen normal verlinken. Code ins Repo kopieren statt importieren.

## 4. Interne Leitplanken (verbindlich)

Die Seite ist auf `/kontakt/` als **rein privat, nicht-kommerziell und nicht journalistisch-redaktionell** eingeordnet. Deshalb gibt es kein Impressum mit Postanschrift. `/datenschutz/` geht von einer statischen Seite ganz ohne Drittanbieter aus. Daraus folgt:

1. **Keine Monetarisierung:** keine Werbung, Affiliate- oder Tracking-Links (`?ref=`, `?tag=`, Partner-Links), Sponsoring, Spenden-Buttons, Dienstleistungsangebote.
2. **Keine externen Ressourcen:** keine Fonts, Skripte, CDNs, Tracker, Embeds oder hotgelinkten Bilder. Alles liegt im Repo.
3. **Inhaltlich bei persönlichen Notizen bleiben:** eigene Projekte, Homelab, Ehrenamt. Keine Nachrichten, Kommentare zum Zeitgeschehen, Meinungsbeiträge zu öffentlichen Themen oder Rezensionen im Stil eines Magazins. Damit würde die Seite zum redaktionellen Angebot (§ 18 Abs. 2 MStV), und das erfordert Impressum und Verantwortlichen mit Anschrift.
4. **Keine Theme-Funktionen einschalten, die Daten erheben oder Fremdinhalte laden**, weder in `config/` noch im Front Matter eines Beitrags. Blowfish bringt dafür fertige Schalter mit, die alle aus sind und aus bleiben:
   - Analytics (`[umamiAnalytics]`, `[fathomAnalytics]`, `[selineAnalytics]`, `[services.googleAnalytics]` in `hugo.toml`), Werbung (`[advertisement]`), `[buymeacoffee]`
   - `showViews` / `showLikes` (Firebase, schreibt zusätzlich in den localStorage), `showComments`
   - `enableA11y` und `showZenMode`: speichern Einstellungen im localStorage. Die Datenschutzerklärung (Abschnitt 5.2) nennt nur die Theme-Einstellung hell/dunkel.
   - `languageRedirect.enabled`: speichert die Sprachwahl im localStorage, gleiches Problem.
5. Wenn ein Beitrag gegen 1–4 verstoßen müsste: **abbrechen und Philip fragen.** Vorher müssten `/kontakt/` und `/datenschutz/` angepasst werden.

## 5. Gesetzliche Punkte beim Schreiben

Keine Rechtsberatung, sondern die Punkte, die bei dieser Art Beitrag regelmäßig relevant sind:

- **Urheberrecht (UrhG):** Nur eigene Fotos, Screenshots und Texte oder Material mit passender Lizenz (z. B. CC mit Namensnennung im Bildtext). Keine Produktfotos von Herstellerseiten übernehmen. Fremden Code oder Text nur als kurzes Zitat mit Quellenangabe und eigenem Bezug darauf (§ 51 UrhG), sonst verlinken.
- **Recht am eigenen Bild (§ 22 KUG) und DSGVO:** Erkennbare Personen (Kolleginnen und Kollegen, Museumsgäste, Kinder) nur mit deren Einwilligung zeigen, sonst Ausschnitt wählen oder unkenntlich machen. Dritte nicht mit vollem Namen nennen, Kontaktdaten Dritter nie veröffentlichen. Philip im Zweifel fragen.
- **Bild-Metadaten:** Vor dem Einchecken EXIF-Daten (insbesondere GPS) entfernen, z. B. `exiftool -all= bild.jpg`.
- **Verein / Straßenbahnmuseum:** Interna (Termindaten, Funkkanäle, Notfallinformationen, Dienstpläne, interne Kontakte) nicht veröffentlichen. Bei Inhalten über das Museum nur Öffentliches verwenden und offizielle Stellen nicht als Aussage des Vereins darstellen.
- **Werbekennzeichnung:** Produktnennungen sind als Erfahrungsbericht in Ordnung. Wurde ein Gerät geschenkt oder vergünstigt gestellt, muss das offengelegt werden. Das berührt dann aber Leitplanke 1, also vorher Philip fragen.
- **Links:** Nicht auf offensichtlich rechtswidrige Inhalte verlinken (Warez, Leaks und Ähnliches).
- **Marken:** Produktnamen beschreibend nennen ist in Ordnung. Keine fremden Logos verwenden.

## 6. Sicherheit (besonders Homelab)

Vor dem Abgeben auf Folgendes prüfen und gegebenenfalls schwärzen bzw. durch Platzhalter ersetzen:

- Passwörter, API-Tokens, Keys, Zertifikate, WLAN-Zugangsdaten (auch als QR-Code in Fotos und Screenshots)
- Öffentliche IPs, interne Hostnamen/Domains, Portfreigaben, Seriennummern, MAC-Adressen
- Screenshots: Browser-Tabs, Lesezeichen, Benachrichtigungen, Dateipfade mit Benutzernamen

Beispielwerte: `192.0.2.x` / `example.com` (RFC 5737 / RFC 2606).

## 7. Prüfen vor der Übergabe

```bash
hugo server -D        # Beitrag ansehen (Drafts sichtbar)
hugo --minify --quiet # Build-Check, entspricht dem pre-commit-Hook
```

Checkliste:
- [ ] Richtige Section, Slug ohne Umlaute, `draft: true`
- [ ] Front Matter vollständig (`title`, `date`, `tags`, `categories`, `summary`)
- [ ] Keine externen Embeds/Ressourcen, keine Affiliate-Links, keine Theme-Schalter aus Leitplanke 4 angefasst
- [ ] Bilder eigen/lizenziert, Personen nur mit Einwilligung, EXIF entfernt
- [ ] Keine Secrets, Interna oder Daten Dritter
- [ ] Build läuft durch
- [ ] Nicht committet. Philip übergeben, was geändert wurde.
