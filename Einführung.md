
Dieser Skill integriert die Bibliothek samsungctl. Mehr Informationen dazu unter https://github.com/Ape/samsungctl.

Benutzeraussagen sind _kursiv_ dargestellt.
Ausgiebig getestet ist der Skill in Deutsch. Ich hoffe er funktioniert auch in Englisch. Eine ausführliche Referenz zu den Intents gibt es auf dieser Seite: [Refenz](./Referenz) 

Unkompliziert sind Anweisungen, die nur eine einfache (single) Aktion nach sich ziehen. Beispiel: _Fernseher lauter_. Das übermittelt nur das einfache Kommando um die Lautsärke um eine Stufe zu erhöhen.

Ein anderes Beispiel: _Fernseher nächster Sender_. Diese Aufforderung sendet einen Befehl von der (aktuellen) Senderliste den nächsten Eintrag auszuwählen.

Etwas mehr Hintergrundaktion wird gemacht bei einer Aussage wie: _Fernseher Sender 123_. Dort wird die Zahl 123 zerlegt in die einzelnen Ziffer 1 - 2 - 3. Diese drei Zahlen werden mit einer gewissen Verzögerung nacheinander an den Fernseher übertragen und erst dann umgesetzt.

Eine Auswahl der Sender nach Sendernamen ist in Vorbereitung. Da weiß ich noch nicht, wie ich es umsetzen werde. Entweder über die Konfiguration auf home.mycroft.ai oder über eine strukturierte Datei, die der Nutzer selbst anlegen muss. Über Vorschläge würde ich mich freuen!
 
Etwas Sprech-Übung ist erforderlich bei allen Intents, die ein Auswahlmenü auf den Bildschirm des Samsung TV aufrufen. Beispiel: _Fernseher Senderauswahl_. Dies ruft die (aktuelle) Senderliste auf dem Fernseher auf. Mit der klassischen IR-Fernbedienung würde man nun die Cursortasten für oben und unten  drücken (oder links und rechts verwenden, wenn man eine andere Senderliste aufrufen möchte), bis man auf dem Sender ist, den man sehen möchte, und dann ENTER drücken.

Ich habe es in Mycroft mit der get_response() Funktion gelöst. Wenn ein solches Auswahlmenü aufgerufen wird, erfolgt zunächst eine akustische Bedienungsanleitung. Dabei wird das Aufforderungs Schlüsselwort genannt: Richtung (in Englisch: direction). Danach macht Mycroft immer eine kleine Pause, bis der Bestätigungston erklingt. Erst dann darf die Richtung genannt werden, z. B. _nach unten_.

Der Dialog ist als Rekursion programmiert. Mycroft wird solange nach einer 'Richtung' fragen, bis die Worte _nehmen_ oder _verlassen_ fallen. Diese beiden Worte beenden die Rekursion (bzw. ein Schweigen). Besser ist es jedoch das Menü mit 'nehmen' oder 'verlassen' zu beenden. Falls das Menü am Fernsehbildschirm stehen bleibt, lautet der Befehl: _Fernseher Menü verlassen_.

Die Rekursion wird ebenfalls verwendet bei: _Fernseher Smart Hub_ oder bei _Fernseher Auswahl Eingang_. Bei letzterem reicht allerdings die Einblendzeit des Quellenmenüs nicht aus, den Sprachdialog sinnvoll zu führen. Mir ist keine Möglichkeit bekannt, die Standzeit des Menüs zu verlängern. Falls außer dem Antennanschluss nur ein weiteres Gerät angeschlossen ist, kann man mit dem Befehl: _Fernseher Antenne_ und _Fernseher Videorecorder_ (oder _Fernseher Kodi_ ;-)) zwischen den beiden belegten Anschlüssen hin und her schalten.

Weitere Nutzungen ergeben sich bei einem Blick in die Referenz. Dort sind alles Intents aufgelistet.