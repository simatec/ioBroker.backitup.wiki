## Konfiguration von ioBroker.backitup sichern
Um bei der Einrichtung eines neuen Systems den Restore auszuführen, ist es meist wichtig, den ioBroker.backitup Adapter im Vorfeld zu konfigurieren.
Dafür gibt es eine einfache Möglichkeit.

Man kann sich auf dem alten System die Konfiguration sichern und / oder auch sehr einfach wieder laden.

Das sichern und laden der Konfiguration erfolgt im Menü des Adapters über die Pfeiltasten oben rechts.
Des Weiteren besteht im Tab-Menü des Adapters die Möglichkeit über den Button "KONFIGURATION SICHERN"

----------------------------------------------------------------------------------------------------------------

## Externe Datenbanken im Docker Container sichern.
Um externe Datenbanken wie mySql oder influxDB mit ioBroker.Backitup sichern zu können, muss der Container eine Environment Variable(ENV) gesetzt bekommen.
Diese sollte wie folgt aussehen:

`IOB_BACKITUP_EXTDB`

Diese Variable aktiviert die Sicherung externer Datenbanken im ioBroker.backitup Adapter und kann "true" oder "false" sein.