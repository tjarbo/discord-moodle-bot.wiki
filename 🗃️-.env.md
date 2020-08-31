Hier findest du eine Übersicht über alle Einstellungen und Werte in der `.env` Datei.

## Vorlage :performing_arts:

```bash
ADMIN_ID=00000...000
ADMIN_NAME=username#00000
DISCORD_CHANNEL=00000...000
DISCORD_TOKEN=XXXXXX....XXX
JWT_SECRET=ChooseTheSecretWisely
JWT_EXPIRESIN=1h
MONGO_HOST=mongodb://mongo:27017/fmdb
MONGOOSE_DEBUG=false
MOODLE_BASE_URL=https://moodle.example.com/
MOODLE_FETCH_INTERVAL=900000
MOODLE_REMINDER_TIME_LEFT=86400
MOODLE_TOKEN=XXXXXXXXXXXXXXXXX
MOODLE_USE_COURSE_SHORTNAME=true
MOODLE_USERID=00000
NODE_ENV=production
SERVER_PORT=4040
```

### Erklärung :nerd_face: 

#### ADMIN_ID

Dies ist die DISCORD-ID des "initialen" Administrators (weitere können anschließend über das Web Interface hinzugefügt werden). Aktiviere dafür den "Developer Modus" in Discord. Alles notwendige dafür findest du [hier](https://support.discord.com/hc/de/articles/206346498-Wie-finde-ich-meine-Server-ID-)

#### ADMIN_NAME

Dies ist der "klassische" Username des Administrators. Also irgendwas der Form von "username#00000"

#### DISCORD_CHANNEL

Id des Channels, in welchen der FMDB die Benachrichtigungen schicken soll. Aktiviere dafür den "Developer Modus" in Discord. Alles notwendige dafür findest du [hier](https://support.discord.com/hc/de/articles/206346498-Wie-finde-ich-meine-Server-ID-)

#### DISCORD_TOKEN

Zugangstoken des FDMBs um sich auf Discord anzumelden. Wie du einen Token erstellen kannst, findest du [hier](https://github.com/tjarbo/discord-moodle-bot/wiki/%F0%9F%9B%A0%EF%B8%8F-FMDB-einrichten)

#### JWT_SECRET :warning: 

Unbedingt ändern und ein sicheres Geheimnis wählen! Dieses musst du dir nicht merken, deshalb ~darf~ muss es kompliziert und lange sein.

#### JWT_EXPIRESIN

Gibt an, wie lange du auf dem Web Interface angemeldet bleibst. `10m` reicht eigentlich vollkommen aus.

#### MONGO_HOST

Pfad zu der mongoDB Instanz an, mit der sich der FMDB verbinden soll. 

#### MONGOOSE_DEBUG

Aktiviert das Loggen von Datenbank-Operationen. Nur zum Entwickeln benötigt.

#### MOODLE_BASE_URL

URL der Moodle-Instanz.

#### MOODLE_FETCH_INTERVAL

Intervall in Millisekunden in welchem nach neuen Updates auf Moodle geschaut wird.

#### MOODLE_REMINDER_TIME_LEFT

Zeit in Sekunden. Sollte die verbleibende Zeit einer Abgabe kleiner sein als die angegebene Zeit, wird eine Benachrichtigung verschickt.

#### MOODLE_TOKEN

Zugangstoken, welchen du dir auf [fmdb.tjarbo.me](http://fmdb.tjarbo.me) generieren lassen kannst.

#### MOODLE_USE_COURSE_SHORTNAME

Verwende die Kursform oder den vollständigen Kursnamen in Discord Nachrichten (`true/false`).

#### MOODLE_USERID

User Id auf Moodle, welche du dir auf [fmdb.tjarbo.me](http://fmdb.tjarbo.me) generieren lassen kannst.

#### NODE_ENV

Gibt an, in welcher Umgebung der FMDB gestartet wird. 

#### SERVER_PORT

Gibt den Port an, auf dem die App lauscht. Solltest du gerade deinen eigenen Bot mithilfe von Docker einrichten, lasse diesen auf Port 4040.


