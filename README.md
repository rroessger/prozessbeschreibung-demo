# Von Stichpunkten zur Arbeitsanweisung

Interaktive Demo: Eine Fachkraft notiert Stichpunkte zu einem Ablauf. Daraus werden Auslöser, Rolle, Schritte, Ergebnis und Ausnahme erfasst, die Vollständigkeit wird geprüft, es entsteht ein Entwurf einer Arbeitsanweisung, den die Fachkraft freigibt. Dazu kommen eine Bewertung von Risiko und Datenschutz und eine einfache Rechnung zur Einführung.

**Demo öffnen:** https://rroessger.github.io/prozessbeschreibung-demo/

Erstellt im Dezember 2026 von René Rößger für eine Bewerbung als Mitarbeiter Digitalisierung und Künstliche Intelligenz. Dauer eines Durchlaufs: etwa 5 bis 10 Minuten.

## Was die Demo zeigt

1. **Erfassen:** Feste Regeln suchen in den Stichpunkten nach Auslöser, Reihenfolge, Rolle, Dokument oder System, Ausnahme und Ergebnis. Treffer sind markiert, fehlende Pflichtfelder stehen als "nicht gefunden" da. Der Text ist änderbar und lässt sich neu auswerten.
2. **Prüfen:** Vollständigkeit (gefundene Pflichtfelder geteilt durch fünf), Personenbezug und eine Ampel mit Begründung. Bei Personenbezug stoppt die Demo (Datenklasse C), unter 80 Prozent Vollständigkeit entsteht ein Entwurf mit Rückfragen an die Fachkraft, sonst geht es weiter.
3. **Beschreibung:** Entwurf in festem Format (Titel, Zweck, Geltungsbereich, Verantwortlich, Auslöser, Ablauf, Ausnahmen, Dokumente und Systeme, Checkliste, Version, Status). Er enthält nur, was in den Stichpunkten steht. Erst "Freigeben (Fachkraft)" setzt den Status auf "freigegeben".
4. **Risiko und Datenschutz:** Drei Ansätze (Sprachmodell als Entwurfshilfe, Vorlage und Regeln ohne KI, Aufnahme und Transkription von Gesprächen) nach Nutzen, Aufwand, Risiko, Datenklasse und KI-Verordnung. Die Einschätzungen sind Hypothesen.
5. **Einführung:** Einweisung in drei Bausteinen, Rückmeldeschleife nach zwei Wochen, Pflegeaufwand und eine Rechnung aus Ihren Eingaben. Die Startwerte sind als Beispielannahme gekennzeichnet. Es wird keine Einsparung behauptet.

Drei erfundene Fälle stehen zur Auswahl: vollständig, lückenhaft und ungeeignet (Notiz mit Angaben zu einer Person). Je Schritt zeigt ein aufklappbarer Block "So entscheidet die Demo" die Regeln und Schwellenwerte. Er wird aus denselben Konstanten erzeugt, die auch die Logik nutzt.

## Was simuliert ist

- Alle Fälle, Firmen und Zahlen sind erfunden. Der Hersteller "Beispiel Behälterbau GmbH" ist fiktiv. Die Demo beschreibt keine internen Abläufe eines bestimmten Unternehmens und zeigt ein Vorgehen, keine Erfahrung in einem Unternehmen.
- Die "KI-Schritte" sind feste Regeln (reguläre Ausdrücke und Schwellenwerte). Es ist kein Sprachmodell eingebaut. Ein anders formulierter Text kann deshalb unvollständig ausgewertet werden.
- Die Personenerkennung findet nur, was in ihren Regeln steht. Sie ist kein Datenschutzwerkzeug.
- Die Demo speichert nirgends und sendet nichts.
- Die Zahlen im Einführungsschritt stammen aus Beispielannahmen und Ihren Eingaben. Sie zeigen die Methode, keine gemessene Wirkung.
- Die Datenklassen A (öffentlich), B (intern) und C (personenbezogen oder vertraulich) sind eine Beispielannahme der Demo, keine Vorgabe einer Firma oder Norm.

## Datenschutz und Technik

- Eine einzelne Datei `index.html` mit HTML, CSS und JavaScript. Keine externen Bibliotheken, Schriften, Bilder oder Tracker, keine Cookies, kein Server, kein lokaler Speicher.
- Strikte Content-Security-Policy: Das Skript ist per SHA-256-Hash freigegeben, Anfragen an andere Adressen sind gesperrt.
- Eingaben bleiben im Browserfenster und sind nach dem Schließen weg.
- Die Datei funktioniert auch lokal ohne Internet: herunterladen und im Browser öffnen.
- Inhalte, Regeln und Schwellenwerte stehen als Konstanten am Anfang des Skripts (`CASES`, `REGELN`, `PFLICHT`, `PERSONENBEZUG`, `Q`, `ANSAETZE`, `EIN_START`). Wer das Skript ändert, muss den Hash in der Content-Security-Policy neu berechnen.
- Bedienbar mit der Tastatur, lesbar auf dem Handy, Kontraste nach WCAG AA ausgelegt.

## Was eine echte Lösung bräuchte

Die Mitarbeit der Fachkräfte, eine Datenschutzprüfung, eine Einordnung nach EU-KI-Verordnung, die Einbindung von IT-Sicherheit und Mitbestimmung und einen Pilot mit Messung des Ist-Zustands.

## Entstehung

Mit Claude Code gebaut (Agentic Coding). Geprüft durch automatische Durchläufe aller drei Fälle, der Rückfrage-Schleife, der Freigabe und der Rechnung in Edge (Entscheidungen, Personenerkennung, keine Netzwerkanfragen, keine Cookies, kein lokaler Speicher, keine Konsolenfehler) sowie Sichtprüfung auf Handy- und Desktopbreite.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
