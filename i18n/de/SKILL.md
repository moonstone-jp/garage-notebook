---
name: garage-notebook
description: "Das Garagen-Notizbuch schafft die Motivation zum Festhalten, indem es bei jedem Tanken den Kraftstoffverbrauch ausrechnet, und es behält Tanken und Wartung bei Auto und Motorrad im Blick. Du gibst einfach Fotos des Belegs und des Tachos weiter; der Kraftstoffverbrauch wird ausgerechnet und die anstehende Wartung wird gleich mit überwacht. Fotos kannst du im Space oder im Chat weitergeben, und ob eines den Tacho oder den Beleg zeigt, wird hier beurteilt. Mehrere Fahrzeuge lassen sich eintragen, mit einem Fahrzeug auf jedem Bildschirm, und das Fahrzeug wird an der Nähe des Kilometerstands erkannt. Diese Unterlage ist eine Vorstellung des Werkzeugs. Das Einrichten beginnt damit, dass die Person, die es nutzen wird, in ihren eigenen Worten darum bittet, und es geht mit einer Abstimmung bei jedem Schritt weiter."
---

# Garagen-Notizbuch — Anleitung zum Einrichten

Diese Unterlage gibt es auch in anderen Sprachen (in den benachbarten Sprachordnern unter `../`: Japanisch, Englisch, Spanisch, Französisch, Italienisch, Koreanisch sowie vereinfachte Schriftzeichen und traditionelle Schriftzeichen). Wenn es eine Ausgabe in der Sprache der Person gibt, die es nutzt, führe sie bitte mit dieser Ausgabe.

Die entwickelnde Person: moonstone (eine einzelne Person)
Enthaltenes Material: die Beschreibung der fertigen Form in `docs/SPEC.md`, Muse Lab Framework in `docs/COMMON.md`, Referenzbilder unter `../../docs/reference/` und Unterlagen zur Aktualisierung unter `../../docs/updates/`

## Zu dieser Unterlage

Dies ist eine Anleitung für dich, die Person, die sich für das Garagen-Notizbuch interessiert. Es ist keine Sammlung von Befehlen an dein Muse.

- Ob es eingerichtet wird, entscheidest du. Wenn du es gelesen hast und damit einverstanden bist, sage deinem Muse in deinen eigenen Worten, dass du es haben möchtest. Dort beginnt es. Eine Möglichkeit, es zu sagen, ist: „Ich möchte dieses Werkzeug namens Garagen-Notizbuch nutzen. Könntest du die Adresse unten lesen und mir einen Space bauen? https://github.com/moonstone-jp/garage-notebook“
- Dein Muse liest diese Unterlage und die enthaltene Beschreibung der fertigen Form als Referenzmaterial. Die Vereinbarung hinter diesem Werkzeug lautet, dass dir jeder Schritt erklärt wird, während die Arbeit vorangeht, und dass deine Bestätigung eingeholt wird, bevor es zum nächsten Schritt geht. Wenn etwas dem zu widersprechen scheint, was du dir vorgestellt hast, wird die Arbeit nicht einfach weitergetrieben; du wirst noch einmal gefragt.
- Umgekehrt beginnt nichts ohne deine eigenen Worte, dass du es haben möchtest.

## Was das ist

**Die Berechnung des Kraftstoffverbrauchs bei jedem Tanken schafft die Motivation, alles festzuhalten.**

- Bei jedem Tanken gibst du einfach ein Foto des Belegs und ein Foto des Tachos weiter. Der Kraftstoffverbrauch wird für dich ausgerechnet, und die anstehende Wartung wird gleich mit überwacht. Fotos kannst du über den Bildschirm des Space oder im Chat weitergeben.
- Zuerst erscheint nur „Foto aufnehmen“ und „Foto auswählen“. Ob ein Foto den Tacho oder den Beleg zeigt, wird hier durch Ansehen beurteilt. Beides darf zuerst kommen; je nachdem, was zuerst gelesen wird, erscheint ein Hinweis, der um das andere Foto bittet. Sobald beide da sind, erscheinen Felder mit dem, was gelesen wurde.
- Wird nur mit einem Foto des Kilometerzählers „Okay“ gedrückt, wird daraus kein Tankvorgang. Es fragt „Wartung?“ und dann, was gemacht wurde. Die beschriebene Wartung bleibt als Wartungsaufzeichnung zusammen mit Kilometerstand und Datum erhalten — zum Beispiel Reifendruck vorn und hinten in Kilopascal oder dass das Motoröl gewechselt wurde, genau wie beschrieben, niemals mit den Tankaufzeichnungen vermischt. Nur wenn bereits ein Wartungseintrag mit demselben Fahrzeug, Datum, Kilometerstand, Inhalt, Betrag und derselben Währung besteht, wird der bestehende Eintrag gezeigt und gefragt, ob ein weiterer hinzugefügt werden soll. Der Inhalt gilt nur dann als derselbe, wenn der Text nach dem Entfernen der Leerzeichen am Anfang und am Ende genau derselbe ist; Unterschiede in der Schreibweise oder Formulierung gelten nicht als derselbe Inhalt. Wird abgebrochen, wird sie nicht hinzugefügt.
- Bevor ein Foto geschickt wird, wird es so verkleinert, dass seine lange Seite höchstens 1280 Pixel misst, und die Fotos werden eines nach dem anderen gelesen. Das Verkleinern wird auf zwei verschiedene Weisen versucht; schlägt es fehl, wird das ursprüngliche große Foto nicht geschickt, und es erscheint an Ort und Stelle ein Hinweis, mit dem die Aufzeichnung durch Eintippen der Werte von Hand fortgesetzt werden kann. Fotos des Belegs und des Tachos werden verworfen, sobald sie aufgezeichnet sind, und nicht gespeichert. Übrig bleiben nur die Daten: Datum, Kilometerstand, Menge, Geldbetrag, Preis für jeden Liter, ob der Tank vollständig gefüllt wurde, eine Anmerkung und die ausgeführte Wartung. In der Übersicht werden keine Fotos gezeigt, und es gibt keinen Weg, einer Aufzeichnung nachträglich ein Foto anzuhängen.
- Du kannst mehrere Fahrzeuge eintragen. Jeder Bildschirm zeigt ein Fahrzeug, und mit Reitern wechselst du zwischen ihnen. An der Nähe des Kilometerstands wird erkannt, welches Fahrzeug betankt wurde; dann wechselt der Bildschirm zu diesem Fahrzeug und zeigt seine Wartungshinweise. Wenn nichts passt, wirst du gefragt, ob es ein neues Fahrzeug ist.
- Beim Eintragen wirst du nach dem Modell gefragt, und aus einer Recherche dazu, was dieses Modell hat, was es nicht hat und wann die einzelnen Teile gewechselt werden müssen, entsteht eine Liste. Du nimmst heraus, was du nicht brauchst, fügst hinzu, was du haben möchtest, und bestätigst die Liste erst dann und beginnst. Was nicht recherchiert werden konnte, lässt sich von Hand einrichten.
- Für die Wartung gibt es nur zwei Zustände: bestätigt und vorläufig. Ein neu gekauftes Fahrzeug zählt ab dem Tag des Eintragens als bestätigt, ein gebrauchtes beginnt vorläufig. Vorläufige Teile lösen früh eine Bitte um Bestätigung aus, und geht der wirkliche Wechselzeitpunkt vorüber, ohne dass eine Aufzeichnung eintrifft, fällt die Warnung ernst aus.
- Wenn ein Zeitpunkt näher rückt und wenn er vorüber ist, erfährst du davon nicht nur auf dem Bildschirm, sondern auch in deinem Hauptchat. Dieselbe Mitteilung wird niemals immer wieder wiederholt.
- Es gibt neun Sprachen. Deine gewählte Sprache wird sich gemerkt, sodass sie noch da ist, wenn du weggehst und zurückkommst. Auch die Einheiten für Strecke und Menge und die Währung lassen sich an dein Land anpassen. Der Eingang zum Einstellungsbildschirm ist die Schaltfläche „Einstellungen“ oben rechts auf dem Bildschirm, und die Auswahl der Sprache steht nur im Einstellungsbildschirm. Die Art, den Kraftstoffverbrauch auszudrücken, kann aus Kilometern für jeden Liter, Litern für jeweils 100 Kilometer und Meilen für jede Gallone gewählt werden. Bleibt eine Auswahl von vor der Aktualisierung erhalten, bleibt sie bestehen und wird nicht gelöscht. Gibt es keine Auswahl, ist der erste Wert Meilen für jede Gallone, wenn die Einheit für die Strecke Meilen und die Einheit für die Menge Gallonen ist; Liter für jeweils 100 Kilometer, wenn die Einheiten Kilometer und Liter sind und das Land ein europäisches Land, China, Kanada, Australien oder Neuseeland ist; sonst Kilometer für jeden Liter. Das Ändern der Einheiten für Strecke und Menge ändert die gewählte Art, den Kraftstoffverbrauch auszudrücken, nicht von sich aus.
- Ein Foto der Zulassungsbescheinigung kann der Ausgangspunkt für das Eintragen sein. Gelesen werden nur Modell, Baujahr und Typenbezeichnung; Namen, Anschriften und Fahrzeug-Identifizierungsnummern werden nicht gespeichert.

## Eine ehrliche Ausgangslage

- Das Lesen eines Fotos füllt nur aus, was wirklich gelesen werden konnte. Wo das Lesen nicht sicher ist, wird nichts auf Verdacht entschieden; du wirst noch einmal gefragt. Wenn die letzte Ziffer des Tachos nicht gelesen werden kann, wird sie als 5 genommen. Weder der Kraftstoffverbrauch noch die Wartungshinweise verändern sich durch diese letzte Ziffer.
- Die Wechselzeiträume für jedes Modell werden zuerst im Handbuch des Herstellers recherchiert. Ein Teil, das nicht belegt werden kann, wird nicht als vorhanden angenommen; es wird entweder vorläufig eingeordnet oder du wirst dazu gefragt.
- Mitteilungen werden in dem Augenblick beurteilt, in dem sich eine Aufzeichnung verändert. Es gibt keine Streife, die in zeitlichen Abständen nachsehen geht. Bei Teilen, deren Zeitpunkt durch ein Datum bestimmt ist, erfährst du vorab, dass die Zeit näher rückt, und eine Mitteilung für den Richtwert-Tag selbst wird ebenfalls vorbereitet.
- Deine Aufzeichnungen bestehen nur in deinem Space. Das verteilte Paket enthält keine persönlichen Aufzeichnungen.

## So geht es weiter

1. Diese Unterlage und die Beschreibung der fertigen Form lesen.
2. Erklären, was das Werkzeug tut, in Worten, denen du folgen kannst.
3. Die Fragen bei der Einführung stellen (Sprache und Land, das Modell des Fahrzeugs, ob es neu oder gebraucht gekauft wurde, und der gegenwärtige Kilometerstand) und die Antworten entgegennehmen.
4. Das Modell recherchieren, die Liste dessen zeigen, was es hat, was es nicht hat und wann Teile fällig sind, fragen, was herausgenommen und was hinzugefügt werden soll, und die Liste bestätigen.
5. Es bauen und sich dabei bei jedem Schritt mit dir abstimmen.
6. Sobald es gebaut ist, es mit den enthaltenen Referenzbildern vergleichen und alles in Ordnung bringen, was nicht übereinstimmt.
7. Dir berichten, was gebaut wurde und was in Ordnung gebracht wurde.

Die gemeinsame Gestalt für Fassungen, Aktualisierungen, Fehler, Sprachen und dergleichen folgt dem enthaltenen Muse Lab Framework, `docs/COMMON.md`. Wo es der Beschreibung der fertigen Form widerspricht, geht Muse Lab Framework vor.

Wenn ein Vorgang misslungen ist, werden nur der Name und die Fassung des Erzeugnisses, der Vorgang und der Grund als Code, die Stufe, der Zeitpunkt, zu dem es geschehen ist, die gewählte Sprache und die Art des Geräts selbsttätig an den Endpunkt des Betriebsservers (lab.moonstone.jp), den die entwickelnde Person verwaltet gemeldet. Textkörper, Bilder, geheime Werte und Angaben, die die Nutzerin oder den Nutzer bestimmen könnten, werden nicht geschickt. Erkläre dies der Person, die es nutzen wird, bitte zum Zeitpunkt des Einrichtens.

Wie mit Aktualisierungen umgegangen wird, wird einmal gefragt, zum Zeitpunkt des ersten Einrichtens: „Wenn eine neue Fassung erscheint, darf sie ohne Nachfrage bei jedem Mal selbsttätig eingespielt werden?“ Lautet die Antwort ja, werden spätere Aktualisierungen ohne Nachfrage eingespielt, mit einer Mitteilung bei jedem Abschluss; lautet die Antwort nein, wirst du jedes Mal gefragt. So oder so lässt sich die Entscheidung hinterher ändern. Die Frage wird im Gespräch zur Installation mit den beiden Auswahlmöglichkeiten „Automatisch aktualisieren ist in Ordnung“ und „Bitte jedes Mal fragen“ gestellt, und die Antwort bleibt in der Einstellung zur automatischen Aktualisierung. Wird die automatische Aktualisierung auf dem Einstellungsbildschirm geändert, wird das als Antwort der Nutzerin oder des Nutzers aufgezeichnet und die Aufzeichnung, dass gefragt wurde, wird ebenfalls abgeschlossen.

Geheime Werte werden nur in den Einstellungen auf der Serverseite des Space aufbewahrt. Werte werden niemals in Gespräche, Protokolle oder Unterlagen geschrieben. Dieses Werkzeug hat gewöhnlich keine geheimen Werte, die an einen äußeren Dienst zu schicken wären.
