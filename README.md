# Datenschutzerklärung für CustomBydApp („Mein Atto")

Stand: 19. Dezember 2026

CustomBydApp ist eine private App für ein einzelnes Fahrzeug mit Android Automotive OS. Sie wird
nicht öffentlich angeboten, sondern nur über einen internen Test bei Google Play verteilt.

## Kurz gesagt

Die App sammelt keine Daten für ihren Entwickler. Sie enthält keine Werbung, keine Analyse- und
keine Tracking-Dienste, und sie hat keinen eigenen Server.

## Welche Daten die App verarbeitet

**Fahrzeugdaten.** Akkustand, Reichweite, Geschwindigkeit, Kilometerstand und weitere Werte, die
das Fahrzeug Apps bereitstellt, werden gelesen und auf dem Bildschirm des Fahrzeugs angezeigt. Sie
verlassen das Fahrzeug nicht.

**Videos und Dateien.** Die App listet Videodateien auf dem Speicher des Fahrzeugs und auf
angeschlossenen Speichern, spielt sie ab und löscht sie auf Wunsch. Die Dateien bleiben im Fahrzeug.

**Übertragung über WLAN.** Solange der Bildschirm „Videos übertragen" geöffnet ist, nimmt die App
Videodateien von einem Gerät im selben lokalen Netz entgegen, geschützt durch einen Code, der auf
dem Bildschirm des Fahrzeugs steht. Die Dateien gehen direkt vom Gerät an das Fahrzeug, nicht über
das Internet.

**Mikrofon.** Die App nutzt das Mikrofon nur, nachdem „Sprechen" angetippt wurde. Die Aufnahme
verarbeitet die Spracherkennung, die das Fahrzeug bereitstellt (bei Fahrzeugen mit Google built-in
ein Dienst von Google); die App selbst speichert keinen Ton. Auf dem Bildschirm „Claude" kann
außerdem die Website claude.ai das Mikrofon anfragen; nur diese Website bekommt es dann.

**claude.ai.** Der Bildschirm „Claude" zeigt die Website claude.ai von Anthropic. Anmeldung, Fragen
und Antworten gehen direkt zwischen dem Fahrzeug und Anthropic hin und her; dafür gilt die
Datenschutzerklärung von Anthropic. Die Anmeldung wird, wie in einem Browser, als Cookie im Fahrzeug
gespeichert. Der Knopf „Sprechen" trägt den erkannten Satz in das Eingabefeld dieser Website ein.

**Claude per Sprache.** Diese Funktion arbeitet nur, wenn beim Bauen der App ein eigener
API-Schlüssel hinterlegt wurde. Dann wird der Text der gestellten Frage, zusammen mit den Fragen und
Antworten desselben Gesprächs, an die Claude-API von Anthropic gesendet. Auch dafür gilt die
Datenschutzerklärung von Anthropic.

## Berechtigungen

- Fahrzeugdaten (unter anderem Energie und Geschwindigkeit): für die Anzeige der Fahrzeugwerte.
- Mikrofon: für die Spracheingabe.
- Videos lesen: für die Videoliste und den Dateibrowser.
- Internet: für claude.ai, die Claude-API und den Empfang von Videos im lokalen Netz.

## Weitergabe an Dritte

Die App gibt keine Daten an den Entwickler oder an Werbe- und Analysefirmen weiter. Daten gehen nur
an die oben genannten Dienste, und nur, wenn die jeweilige Funktion benutzt wird: an die
Spracherkennung des Fahrzeugs und an Anthropic.

## Löschen

Die App legt außer der Anmeldung bei claude.ai und den empfangenen Videos nichts dauerhaft ab.
Beides lässt sich im Fahrzeug löschen: die Videos im Dateibrowser der App, die Anmeldung über
„Speicher leeren" in den App-Einstellungen des Fahrzeugs oder durch Abmelden auf claude.ai.

## Kontakt

Kontakt zum Entwickler: gabor-schulze@posteo.de
