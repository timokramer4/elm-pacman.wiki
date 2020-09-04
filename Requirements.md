# Anforderungen PacMan
## Spielfeld
*  [x] Es soll ein statisches Spielbrett geben, welches sich nicht verändert.
*  [x] Es soll an beiden Seiten des Spielbretts einen Tunnel geben, der als Portal zum anderen Tunnel fungieren soll.
## Spieler
* [x] Es soll einen beweglichen Spieler geben, der mit Tasteneingaben (Pfeiltasten) zu steuern ist.
* [x] Der PacMan soll beim Fressen von Items sein Mund auf und zu machen.
## Gegner
* [x] soll vier Gegner beinhalten, die sich in Abhängigkeit zum Spieler bewegen und sich farblich voneinander unterscheiden (KI)
    * [x] Blinky (Rot) = zielt direkt auf die aktuelle PacMan Position
    * [x] Pinky(Pink) = zielt immer 2 Felder vor PacMan
    * [x] Inky (Hellblau) = zielt auf zwei Felder vor PacMan (in Bewegungsrichtung), berechnet den Abstand von Blinky zu diesem Punkt und verdoppelt diesen Wert
    * [x] Clyde (Orange) = wenn PacMan näher als 8 Felder ist, visiert er ihn direkt an, sonst bleibt er in der unteren rechten Ecke
* [x] Wenn ein Geist den PacMan berührt verliert dieser ein Leben.
* [x] Die Gespenster sollen jeder einen EIGENEN Itemzähler besitzen, der festlegt wann diese Loslaufen
    * [x] Blinky: direkt
    * [x] Pinky: ab 0 Items
    * [x] Inky: ab 30 Items
    * [x] Clyde: ab 60 Items
* [x] Nachdem PacMan ein Leben verloren hat, haben die Gespenster ein gemeinsamer Zähler:
    * [x] Pinky: ab 7 Items
    * [x] Inky: ab 17 Items
    * [x] Clyde: ab 32 Items
* [x] Ab dem dritten Level starten alle Gespenster direkt nach Spielstart
* [x] Wenn PacMan 3-4 Sekunden keine Items aufsammelt, dann soll ein Geist auf die Reise geschickt werden
* [x] Die Augen der Gespenster sollen im „normalen“ Modus in die Laufrichtung des Gespenstes gucken.
## Spielobjekte
#### Items
* [x] Jeder Weg soll mit Items bestückt sein, die eingesammelt werden können.
* [x] Durch das Einsammeln eines jeden Item soll der Score sich um 10 Punkte erhöhen
#### Kraftpille
* [x] Es sollen 4 statisch im Spiel verteilte Kraftpillen existieren
* [x] Durch das Einsammeln einer Kraftpille soll der Score sich um 50 Punkte erhöhen
* [x] Sobald eine Kraftpille eingesammelt wird, sollen die Geister sich für 10 Sekunden blau färben
* [x] In dieser Zeit soll PacMan die Geister fangen können.
* [x] Bei einem Gefangene Geist soll sich der Score erhöhen --> Beim ersten um 200, beim zweiten um 400 etc.
* [x] Sobald ein Geist gefangen wurde, soll dieser zurück ins Gefängnis gehen.
* [x] Wenn der Geist ins Gefängnis geschickt wird, soll dieser zu zwei Augen werden.
* [x] Nachdem ein Geist ins Gefängnis geschickt wurde, soll dieser als normaler Geist aus dem Gefängnis zurückkommen.
* [x] Die letzten drei Sekunden soll der Geist immer weiß aufflackern, um dem PacMan zu signalisieren, dass die Jagtphase bald vorbei ist.
#### Früchte
* [x] Zweimal im Spiel sollen Früchte angezeigt werden.
* [x] Diese sollen immer statisch direkt unter dem Gefängnis liegen.
* [x] Früchte sollen für 10 Sekunden sichtbar sein.
* [x] Wenn man eine Frucht eingesammelt hat soll sich der Score erhöhen
    * [x] 100 Punkte im 1. Level (Kirsche),
    * [x] 300 Punkte im 2. (Erdbeere),
    * [x] 500 Punkte im 3. und 4. (Orange),
    * [x] 700 Punkte im 5 und 6. (Apfel),
    * [x] 1000 im 7. und 8. (Weintrauben),
    * [x] 2000 im 9. und 10. (Galaxian Raumschiff),
    * [x] 3000 im 11 und 12. (Glocke),
    * [x] immer 5000 Punkte ab dem 13. Level (Schlüssel)
## Neues Level
* [x] Nachdem alle Punkte eingesammelt wurden, soll das Level als abgeschlossen gelten
* [x] Die Geister sollen zurück auf die Startposition gesetzt werden
* [x] Die Items sollen im Spiel neu verteilt werden.
* [x] Die Kraftpillen sollen erneut an ihren Plätzen erscheinen.
* [x] Im neuen Level sollen nun ggf. andere Früchte angezeigt werden.
## Allgemeines
* [x] Jedes Spiel soll initial mit drei Leben starten
* [x] Wenn alle Leben verbraucht wurden, soll das Spiel „Game Over“ melden
* [x] Sobald ein Spielelement aufgesammelt wird, erscheint der Score dieses Elements für 4 Sekunden
## Spielmusik
* [x] Wenn das Spiel starten, soll es eine 3,5 Sekunden Startphase geben.
