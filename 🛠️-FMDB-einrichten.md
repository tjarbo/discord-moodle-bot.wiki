## 🍳 Allgemeine Vorbereitung

Bevor du deinen Bot zum Laufen bringen kannst musst du dir zuerst einen Discord-Bot sowie den Moodle Zugang erstellen.

### 🤖 Discord-Bot erstellen

Die Schritte, wie du einen Discord-Bot einrichtest und einem bestehenden Server hinzufügst, findest du [hier](https://discordpy.readthedocs.io/en/latest/discord.html). Der Bot benötigt dabei alle Berechtigungen unter "*Text Permissions*". Anschließend sichere dir den Token deines Bots, diesen fügst du später in die Umgebungsvariablen (.env) ein unter dem Wert `DISCORD_TOKEN=`.

### 🏫 Moodle Zugang erstellen

Hierfür benötigst du einen bestehenden Moodle-Account (es kann dein eigener sein). Dieses Konto braucht Zugriff auf alle Moodle-Kurse, für die Benachrichtigungen verschickt werden sollen. Besuche [fmdb.tjarbo.me](http://fmdb.tjarbo.me) und generiere entsprechende Zugangsdaten für deinen FMDB (**Info**: Deine Daten werden nirgends gespeichert! Sie werden nur innerhalb deiner Browsersitzung verarbeitet und an die offizielle API deiner Moodle-Instanz verschickt, um einen Token zu erhalten). Die Daten welche auf [fmdb.tjarbo.me](http://fmdb.tjarbo.me) angezeigt werden speichere dir. Diese werden später in den Umgebungsvariablen (.env) `MOODLE_TOKEN=` und `MOODLE_USERID=` benötigt.

## ⛴️ Erstellen einer eigenen Instanz mit Hilfe von Docker

> :warning: 
> Eventuell musst du die nächsten Schritte als Admin (`sudo`) ausführen - abhängig von deiner Konfiguration!

Solltest du schon eine mongoDB Instanz haben, kannst du die Schritte 1 und 2 überspringen. Passe in Schritt 3 entsprechend die Variable `MONGO_HOST` an.

#### 1. Neues Netzwerk erstellen

Erstelle ein neues Netzwerk, damit sich der FMDB-Container mit dem mongo-Container verbinden kann:
```bash
docker network create fmdb-network
```

#### 2. mongoDB Container erstellen

Nutze folgenden Befehl, um deinen mongoDB Container zu starten:
> :warning: Solltest du an dieser Stelle den Namen des Containers ändern (`--name`) muss eventuell der `MONGO_HOST` in `.env` angepasst werden
```bash
docker run -d --net fmdb-network --name mongo mongo:latest
```

#### 3. `.env` Datei erstellen

In der `.env` Datei werden alle deine Einstellungen gespeichert. Erstelle eine neue Datei mit dem Name `.env` auf deinem System und passe die Werte an. Was welche Einstellungen bewirken findest du [hier](https://github.com/tjarbo/discord-moodle-bot/wiki/%F0%9F%97%83%EF%B8%8F-.env). Wäre zu viel für diese Seite gewesen :sweat_smile:. Verwende hier die Werte aus der *allgemeinen Vorbereitung*.

#### 4. FMDB Container starten

Jetzt kommen wir zum coolsten Moment: Starte den FMDB mit dem folgenden Befehl, passe aber den Pfad zur `.env` Datei an:

```bash 
docker run -d --env-file <pathto.env> --net fmdb-network --name fmdb -p 80:4040/tcp tjarbo/fmdb:latest
```

#### Fertig :white_check_mark: 

Überprüfe nochmal alles mit `docker logs fmdb` und schaue nach den Zeilen `Mongoose connected` und `Logged in as <BOT-NAME>#<BOT-ID>`. Wenn du diese beiden Zeilen siehst, ist alles eingerichtet und du erreichst das FMDB Web-Interface unter Port 80 :tada: 


## :cloud: Erstellen einer eigenen Instanz in Azure

Leider kam noch keiner dazu eine Anleitung für Azure zu schreiben :confused:. Wir werden versuchen, das sobald es geht nachzuholen! Sollte dir das zu lange dauern, kannst du gerne eine Anleitung schreiben: Eröffne dazu einfach ein neues Issue :ticket: und wir werden uns bei dir melden :+1:  

