# Garagen-Notizbuch

Dieses Notizbuch gibt es auch in anderen Sprachen: [日本語](../../README.md) / [English](../en/README.md) / [Español](../es/README.md) / [Français](../fr/README.md) / [Italiano](../it/README.md) / [한국어](../ko/README.md) / [简体字](../zh-Hans/README.md) / [繁體字](../zh-Hant/README.md)

**Die Berechnung des Kraftstoffverbrauchs bei jedem Tanken schafft die Motivation, alles festzuhalten.**

Das Garagen-Notizbuch behält Tanken und Wartung bei Auto und Motorrad im Blick. Bei jedem Tanken gibst du einfach ein Foto des Belegs und ein Foto des Tachos weiter. Der Kraftstoffverbrauch wird für dich ausgerechnet, und die anstehende Wartung wird gleich mit überwacht. Fotos kannst du über den Bildschirm des Space oder im Chat weitergeben. Ob ein Foto den Tacho oder den Beleg zeigt, wird hier beurteilt, also darfst du beide in beliebiger Reihenfolge schicken.

Du kannst mehrere Fahrzeuge eintragen. Jeder Bildschirm zeigt ein Fahrzeug, und mit Reitern wechselst du zwischen ihnen. An der Nähe des Kilometerstands wird erkannt, welches Fahrzeug betankt wurde; dann wechselt der Bildschirm zu diesem Fahrzeug und zeigt seine Wartungshinweise. Beim Eintragen wirst du nach dem Modell gefragt, und aus einer Recherche dazu, was dieses Modell hat, was es nicht hat und wann die einzelnen Teile gewechselt werden müssen, entsteht eine Liste. Du nimmst heraus, was du nicht brauchst, fügst hinzu, was du haben möchtest, und bestätigst die Liste erst dann und beginnst.

- Zwei Räder und vier Räder funktionieren in ein und derselben Form. Auch Roller gehören dazu.
- Für die Wartung gibt es nur zwei Zustände: bestätigt und vorläufig. Ein neu gekauftes Fahrzeug zählt ab dem Tag des Eintragens als bestätigt, ein gebrauchtes beginnt vorläufig. Geht der wirkliche Wechselzeitpunkt vorüber, solange ein Teil noch vorläufig ist, fällt die Warnung ernst aus.
- Wenn ein Zeitpunkt näher rückt und wenn er vorüber ist, erfährst du davon nicht nur auf dem Bildschirm, sondern auch in deinem Hauptchat. Dieselbe Mitteilung wird niemals immer wieder wiederholt.
- Es gibt neun Sprachen: Japanisch, Englisch, Deutsch, Spanisch, Französisch, Italienisch, Koreanisch, vereinfachte Schriftzeichen und traditionelle Schriftzeichen. Deine gewählte Sprache wird sich gemerkt, sodass sie noch da ist, wenn du weggehst und zurückkommst. Auch die Einheiten für Strecke und Menge und die Währung lassen sich an dein Land anpassen.
- Die Namen der Teile erscheinen in den alltäglichen Worten des jeweiligen Landes. Auf Deutsch heißt das Luftfilter, Ölfilter, Innenraumfilter, Zündkerze, Bremsflüssigkeit, Kühlflüssigkeit, Batterie, Kette und Antriebsriemen.
- Ein Foto der Zulassungsbescheinigung kann der Ausgangspunkt für das Eintragen sein. Gelesen werden nur Modell, Baujahr und Typenbezeichnung; Namen, Anschriften und Fahrzeug-Identifizierungsnummern werden nicht gespeichert.
- Fotos des Belegs und des Tachos werden gelesen, aufgezeichnet und dann verworfen; sie werden nicht gespeichert. Übrig bleiben nur die Daten: Datum, Kilometerstand, Menge, Geldbetrag, Preis für jeden Liter, ob der Tank vollständig gefüllt wurde, eine Anmerkung und die ausgeführte Wartung. In der Übersicht der Aufzeichnungen werden keine Fotos gezeigt, und es gibt auch keinen Weg, einer Aufzeichnung nachträglich ein Foto anzuhängen. Bevor ein Foto geschickt wird, wird es so verkleinert, dass seine lange Seite höchstens 1280 Pixel misst, und die Fotos werden eines nach dem anderen gelesen.

Dein Bildschirm wird als Space in Muse gebaut. Dein Garagen-Notizbuch kommt einfach zu dem Muse hinzu, das du schon nutzt, sodass keine gesonderte Anwendung eingerichtet werden muss.

Herausgegeben von moonstone (ein einzelner Herausgeber)
Lizenz: Apache License 2.0 (die im Paket enthaltene Datei `LICENSE`)

> Muse ist ein Dienst von Meta. Das Garagen-Notizbuch ist ein inoffizielles Werkzeug, das moonstone als Einzelperson herstellt, und es steht in keiner Verbindung zu Meta.

## So richtest du es ein

Lies bitte zuerst die Anleitung, die für die Person geschrieben ist, die es einrichtet.

- **Anleitung zum Einrichten: [SKILL.md](SKILL.md)**
- Die Einzelheiten des Aufbaus stehen in der Beschreibung der fertigen Form: [docs/SPEC.md](docs/SPEC.md). Referenzbilder findest du unter [../../docs/reference/](../../docs/reference/).

Das Einrichten beginnt damit, dass du, die Person, die es nutzen wird, deinem eigenen Muse in deinen eigenen Worten sagst, dass du es haben möchtest. Du könntest es zum Beispiel so sagen:

> Ich möchte dieses Werkzeug namens Garagen-Notizbuch nutzen. Könntest du die Adresse unten lesen und mir einen Space bauen?
> https://github.com/moonstone-jp/garage-notebook

Dein Muse baut den Bildschirm dann als deinen Space und stimmt sich dabei bei jedem Schritt mit dir ab.

## So nimmst du das Paket auf

Dieses Paket wird in der Form der Agent Skills verteilt, mit `SKILL.md` als Eingang.

Lege den ganzen Ordner, der `SKILL.md` enthält, in den Ordner für Fertigkeiten deines eigenen Agenten. Der Name dieses Ordners ist von Agent zu Agent verschieden. Lass den Ordner `docs/` daneben und den Ordner `../../i18n/` oben im Paket daneben liegen, ohne die Anordnung der Ordner zu verändern.

## Was darin enthalten ist

| Ort | Inhalt |
|---|---|
| `SKILL.md` | Der für Menschen geschriebene Eingang: was das Werkzeug ist und welche Vereinbarungen dahinterstehen |
| `docs/SPEC.md` | Die Beschreibung der fertigen Form (der Bildschirm, der Eingang für Fotos, das Erkennen des Fahrzeugs, das Zählen der Wartung, die Gestalt der Mitteilungen, Sprachen und Einheiten sowie die Schritte für Neubau und Verteilung) |
| `docs/COMMON.md` | Das gemeinsame Kapitel (derselbe Wortlaut in jedem Erzeugnis: die gemeinsame Gestalt für Fassungen, Aktualisierungen, Fehler, Sprachen und dergleichen) |
| `../../docs/reference/` | Referenzbilder (Muster, die so angelegt sind, dass keine persönliche Aufzeichnung erkannt werden kann) |
| `../../docs/updates/` | Unterlagen für die Aktualisierung von einer Fassung zur nächsten (die vollständige gegenwärtige Gestalt dessen, was sich verändert hat) |
| `../` | Die Ausgaben in den anderen Sprachen (Eingang, Beschreibung der fertigen Form, gemeinsames Kapitel und Unterlagen zur Aktualisierung) |
| `../../version.json` | Die gegenwärtige Fassung |
| `../../CHANGELOG.md` | Die Aufzeichnung der Veränderungen |

## Zu den Fassungen

Die Fassung wird in `version.json` veröffentlicht, und die Aufzeichnung der Veränderungen wird in `CHANGELOG.md` geführt.

## Zu den Fehlermitteilungen

Wenn ein Vorgang misslungen ist, werden nur der Name und die Fassung des Erzeugnisses, der Vorgang und der Grund als Code, die Stufe, der Zeitpunkt, zu dem es geschehen ist, die Sprache des Bildschirms und die Art des Geräts selbsttätig an den gemeinsamen Empfangsort auf der Betriebsseite (lab.moonstone.jp) gemeldet. Textkörper, der Name der anderen Person, Bilder, geheime Werte, Adressen und Orte und Angaben, die die Nutzerin oder den Nutzer bestimmen könnten, werden nicht geschickt. Die Mitteilungen können auf dem Einstellungsbildschirm angehalten werden (die Voreinstellung ist, sie zu schicken).

Wenn du in Schwierigkeiten gerätst, benutze bitte zuerst das Kopieren von Angaben zur Fehlersuche auf dem Einstellungsbildschirm. Der Ort für Anfragen ist der Verteilungsort, https://github.com/moonstone-jp/garage-notebook.
