# Datenschutzerklärung für CustomBydApp („Mein Atto")

Stand 30. Dezember 2026

CustomBydApp ist eine private App für ein einzelnes Fahrzeug mit Android Automotive OS. Sie wird
nicht öffentlich angeboten, sondern nur über einen internen Test bei Google Play verteilt.

## Kurz gesagt

Die App sammelt keine Daten für ihren Entwickler. Sie enthält keine Werbung, keine Analyse- und
keine Tracking-Dienste, und sie hat keinen eigenen Server.

## Welche Daten die App verarbeitet

**Fahrzeugdaten.** Akkustand, Reichweite, Geschwindigkeit, Kilometerstand und weitere Werte, die
das Fahrzeug Apps bereitstellt, werden im Auto angezeigt oder auf Anfrage vorgelesen. Die App
übermittelt ausgelesene Werte weder an Claude noch an die Navigation.

**Eigene Reichweite.** Solange die Menüansicht sichtbar ist, berechnet die App aus Akkustand,
Ladestatus und Kilometerstand oder Geschwindigkeit den Verbrauch. Sie speichert im Auto die
Summen für Strecke und Energie in Abschnitten für die letzten bis zu 100 gemessenen Kilometer.
Für eine freiwillige Referenzfahrt merkt sie sich Strecke und verbrauchte Prozentpunkte. Sie
zeichnet keine Standorte, Routen oder einzelnen Geschwindigkeitswerte auf.

**Ziele und Navigation.** Wenn du nach einem Ort suchst oder eine Navigation anforderst, gibt
die App das Ziel oder den Suchbegriff an Google Maps weiter. Fehlt Maps, kann die Navigation
des Autos eine konkrete Adresse erhalten. Für Zuhause und Arbeit reichen die Bezeichnungen
der in Maps gespeicherten Orte. Unter „Meine Ziele“ kannst du eigene Adressen hinterlegen.
Sie werden lokal gespeichert und bei der Navigation anstelle der Bezeichnung übergeben.

**Videos und Dateien.** Die App listet Videodateien auf dem Speicher des Fahrzeugs und auf
angeschlossenen Speichern, spielt sie ab und löscht sie auf Wunsch. Die Dateien bleiben im Fahrzeug.
Mit „Abholen“ lädt die App Dateien aus einem fest eingestellten Ordner bei Google Drive, auch während etwas
anderes auf dem Bildschirm ist. Google erfährt dabei, welche Dateien abgerufen werden, und die IP-Adresse.
Für die Sprachfunktion merkt sich die App lokal den Titel und den Speicherort des zuletzt gezeigten Videos.
Zu den letzten 300 abgespielten Videos speichert sie im Auto, wie weit sie gelaufen sind und welche
Tonspur und Untertitel gewählt waren, damit ein Video dort weitergeht, wo es aufgehört hat. Welche
Videos zu Ende gesehen oder von Hand so markiert wurden, merkt sie sich ohne diese Grenze, ebenso für
jede Serie die gewählte Sprache und Untertitel.

**Serien.** Erkennt die App ein Video am Namen als Folge einer Serie, fragt sie einen Dienst im Internet
nach Titel, Beschreibung und Bildern: TVmaze oder, falls eingerichtet, zuerst TMDB (The Movie Database).
Übermittelt wird, was der Ordner oder die Datei als Namen der Serie enthält, dazu die Nummern der
Staffeln, und wie bei jedem Aufruf im Internet die IP-Adresse. Welche Folgen du ansiehst oder gesehen
hast, erfährt keiner der Dienste, ebenso wenig Angaben zum Fahrzeug. Die Antworten bleiben im Auto
gespeichert.

**Übertragung über WLAN.** Solange der Bildschirm „Dateien übertragen“ geöffnet ist, nimmt die App
Dateien von einem Gerät im selben lokalen Netz entgegen, geschützt durch einen Code, der auf
dem Bildschirm des Fahrzeugs steht. Die Dateien gehen direkt vom Gerät an das Fahrzeug, nicht über
das Internet.

**Mikrofon.** Die Spracheingabe beginnt durch Antippen von „Assistent“ oder „Sprechen“. Die Aufnahme
verarbeitet die Spracherkennung, die das Fahrzeug bereitstellt (bei Fahrzeugen mit Google built-in
ein Dienst von Google); die App selbst speichert keinen Ton. Auf dem Bildschirm „Claude" kann
außerdem die Website claude.ai das Mikrofon anfragen; nur diese Website bekommt es dann.

**claude.ai.** Der Bildschirm „Claude" zeigt die Website claude.ai von Anthropic. Anmeldung, Fragen
und Antworten gehen direkt zwischen dem Fahrzeug und Anthropic hin und her; dafür gilt die
Datenschutzerklärung von Anthropic. Die Anmeldung wird, wie in einem Browser, als Cookie im Fahrzeug
gespeichert. Der Knopf „Sprechen" trägt den erkannten Satz in das Eingabefeld dieser Website ein.

**Assistent.** Häufige Anfragen erkennt die App lokal. Ist ein Claude-API-Schlüssel eingerichtet,
gehen andere Anfragen als Text zusammen mit vorangegangenen Fragen und Antworten des Gesprächs
an die Claude-API von Anthropic. Claude kann eine Antwort geben oder eine der vorgesehenen
Funktionen auswählen. Der Fragetext kann persönliche Angaben wie ein ausgesprochenes Ziel
enthalten. Ohne API-Schlüssel kannst du durch Antippen der Zeile „Antwort“ die erkannte Frage
zum Einfügen an claude.ai übergeben. Die App drückt dort nicht auf Senden.

**Diagnose.** „Verbindung“ prüft, welche Adressen im Internet das Auto erreicht: von Google, Anthropic,
Dropbox, Microsoft, GitHub, TVmaze und TMDB. Dasselbe geschieht, wenn sich der Ordner bei Google Drive
nicht lesen lässt. Übermittelt wird dabei nur, was zu jedem Aufruf im Internet gehört, also die
IP-Adresse. „Befehle“ übergibt dem Sprachassistenten des Autos den Befehl, den du auswählst oder
eingibst, als Text oder über die Lautsprecher. Was er damit macht, bestimmt der Hersteller des Autos.

## Berechtigungen

- Fahrzeugdaten (unter anderem Energie und Geschwindigkeit) für die Anzeige und die Reichweitenschätzung.
- Mikrofon: für die Spracheingabe.
- Videos lesen: für die Videoliste und den Dateibrowser.
- Internet: für claude.ai, die Claude-API, Angaben zu Serien, „Abholen“, die Prüfung der Verbindung und
  den Empfang von Dateien im lokalen Netz.
- Benachrichtigungen: zeigen, wie weit „Abholen“ ist. Das geht auch ohne diese Erlaubnis.

## Weitergabe an Dritte

Die App gibt keine Daten an den Entwickler oder an Werbe- und Analysefirmen weiter. Je nach
gewählter Funktion verarbeitet die Spracherkennung des Autos deine Sprache, die Navigation dein
Ziel, Anthropic den übergebenen Text, TVmaze und TMDB den Namen einer Serie oder Google den Abruf aus Drive.

## Löschen

Eigene Adressen entfernst du unter „Meine Ziele“ beim jeweiligen Eintrag mit „Löschen“.
Unter „Reichweite“ entfernt „Zurücksetzen“ nach Bestätigung die Messwerte und die Referenzfahrt.
Videos lassen sich im Dateibrowser löschen, Folgen auch auf der Seite ihrer Serie. Die Website bietet eine Abmeldung an.
„Speicher leeren“ in den App-Einstellungen entfernt lokale App-Daten wie den Verweis auf das
letzte Video, die gemerkten Stellen in Videos, was gesehen wurde, die Angaben zu Serien, die Anmeldedaten der Website und die eigenen Ziele. In Google Maps und auf
claude.ai gespeicherte Inhalte verwaltest du beim jeweiligen Anbieter.

## Kontakt

Kontakt zum Entwickler: gabor-schulze@posteo.de
