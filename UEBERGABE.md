# Nachatmen (Lou A. Probsthayn) - Buchwelt

> Titel seit 22.12.2026 „Nachatmen“ (vorher „Nachleben“). Repo-Name bleibt nachleben-buchwelt.

Landingpage zum Roman „Nachatmen“, TELL Verlag. Eine Datei (`index.html`) plus `bilder/`, `downloads/`, `audio/`. Kein Build nötig, läuft als statische Seite auf Vercel.

## Aufbau (nach Skript von Sonja)
1. **Die Tür** - Tür öffnet sich beim Scrollen, „Tritt ein“ führt in die Küche. Ton nur nach Klick auf „Ton an“ (Klingeln einmal, per Web Audio erzeugt).
2. **Die Küche** - Telefon (klingelt kurz und wackelt beim Antippen, wenn Ton an ist), blaue Tasse, Salzstreuer (Frage, dann Antwort), Schlüssel, Kaffee + Apfelkuchen. Uhr 12:15 mit Minutenzeiger „PEER“, zittert einmal.
3. **Das LOUxikon** - vier Post-its (pudelwohlen, blockweitwärts, Gärtlichkeit, schlingeln), schwingen beim Antippen. Link springt zum Newsletter-Block.
4. **Die Kammer der Geschenke** - Toaster und Paket im freien Fach, danach die fünf Wörter.
5. **Das Familienbrett** - nur Peer bewegt sich, vier Knöpfe, je eine Frage.
6. **Der Hausbriefkasten** - Karte schaut heraus, herausziehen, umdrehen, PDF-Download.
7. **Buch, Leseprobe, LOUxikon-Post** - Cover, Buchdaten, Vorbestellen, Newsletter-Block (`#louxikon-post`).

## Für den ITler: noch offen
- **Bestellen**: Nachatmen ist noch nicht vorbestellbar. Bis dahin heißen die Knöpfe „LOUxikon-Post bekommen“ (fest oben rechts / mobil unten) und „Erinnere mich, wenn es vorbestellbar ist“ (Buchbereich) und führen beide zur LOUxikon-Anmeldung `#louxikon-post`. Ab Vorbestell-Start: wieder „Buch vorbestellen“ auf `#buch` und „Nachatmen vorbestellen“ mit echtem Bestelllink.
- **Newsletter**: Anmeldung ist angebunden (21.12.2026). Das Formular in `#louxikon-post` schickt an `/api/tell-me-more` (Weg `nachatmen`) der Verlagsseite; Brevo trägt nach der Bestätigungsmail in die Listen 74 (LOUxikon-Post) und 69 (TELL me more) ein. Funktioniert nur unter tell-verlag.de/nachatmen, nicht in der GitHub-Pages-Vorschau.
- **Schriften**: Bebas Neue und Inter liegen lokal in `schrift/` (kein Google Fonts mehr). Bitte keine Google-Fonts-Links wieder einbauen.
- **Leseprobe**: Datei fehlt noch. Sobald sie da ist als `downloads/leseprobe-viertel-nach.pdf` ablegen, dann lädt der Knopf sie automatisch.
- **Lous Aufnahme (Telefon)**: als `audio/lou-telefon.mp3` ablegen. Bis dahin öffnet „Hörer abnehmen“ den Text.
- **Postkarte**: `downloads/nachatmen-postkarte.pdf` ist Sonjas Version (hellblau).
- **Impressum/Datenschutz** im Fuß zeigen auf tell-verlag.de/impressum und tell-verlag.de/datenschutz.
- Erscheinungstermin steht nicht auf der Seite (noch unbekannt).

## Bilder
- Alle Bilder kommen aus `../bilder-lila/` (umgefärbt aus ChatGPT-Originalen), hier als WebP verkleinert.
- `paket-zu.webp` ist da (19.12.). Die weinrote Seitenwand wurde von Hand in Pappbraun geändert statt mit umfaerben.py.
- Cover stammt aus dem neuen Umschlag (Bild vom 19.12., nur 480 px breit). Für scharfe Darstellung die Druckdatei als großes Bild nachliefern.
- Helen ist die Marten-Figur, etwas kleiner und heller.

## Vorschau lokal
Der Desktop-Ordner ist für den Vorschau-Server gesperrt (macOS). Vorschau läuft aus einer Kopie in `~/.vorschau/nachatmen` (Port 8834). Nach Änderungen: `rsync -a --delete ~/Desktop/Nachatmen-Buchwelt/seite/ ~/.vorschau/nachatmen/`

## Links für die Newsletter-Buttons
Die Newsletterstrecke (liegt in `../Von Sonja /Newsletterstrecke_Nachleben.md`) verlinkt auf die Seite. Diese Adressen springen direkt an die richtige Stelle, manche öffnen den Gegenstand gleich:

| Ausgabe | Button | Link (an die Seitenadresse anhängen) |
|---|---|---|
| 01 Weltkommen | Ins Wörterzimmer | `#woerterzimmer` |
| 02 Hauptschweigen | Das LOUxikon entdecken | `#woerterzimmer` |
| 03 Die Postkarte | Postkarte zum Ausdrucken herunterladen | `downloads/nachatmen-postkarte.pdf` (oder `#postkarte` für den Briefkasten) |
| 04 alltagen | Mehr Wörter entdecken | `#woerterzimmer` |
| 05 Wählscheibentelefon | Hörer abnehmen | `#telefon` (öffnet das Telefon mit Hörer-Knopf und Text) |
| 06 Kammer der Geschenke | In die Kammer schauen | `#paket` (öffnet das Paket) oder `#kammer` |
| 07 Sinnflut | LOUxikon-Auszug herunterladen | `downloads/louxikon-auszug.pdf` (unter tell-verlag.de: `/nachatmen/downloads/louxikon-auszug.pdf`) |
| 08 Leseprobe | Leseprobe herunterladen | `#leseprobe` |
| 09 Familienbrett | Das Familienbrett ausprobieren | `#familienbrett` (Touch, Tastatur und Ziehen gehen) |
| 10 Vorbestellung | Nachatmen vorbestellen | echter Bestelllink, sonst `#vorbestellen` |

Weitere: `#tasse`, `#toaster`, `#uhr`.

Wichtig für die Anmeldung: Laut Strecke bekommt jede Person, die sich einträgt, auch den allgemeinen TELL.-Newsletter. Das muss im Anmeldeformular stehen.

## Tempo (21.12.2026, Grundsatz: Webseiten laufen auch auf schwachen Geräten flüssig)
- Große Bilder haben eine 1200-px-Fassung fürs Handy (`kueche-1200.webp`, `kammer-1200.webp`, per `srcset`). Neue große Hintergrundbilder bitte genauso anlegen.
- Alle Bilder `decoding="async"`, alles unterhalb der Tür `loading="lazy"`.
- Das Leuchten der Gegenstände läuft nur, solange die Szene zu sehen ist (`.im-bild`).
- Schwache Geräte (wenig Speicher, wenige Kerne, Datensparen) bekommen die Klasse `sparsam`: ruhiges Leuchten, keine Körnung.
- Die Tür rechnet beim Scrollen nur, wenn sich ihr Fortschritt ändert.
