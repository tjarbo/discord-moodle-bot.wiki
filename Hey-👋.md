Willkommen im Wiki-Bereich des Fancy Moodle Discord Bots 🎉
Hier findest du alle Anleitungen wie du deinen eigenen Bot zum Laufen bekommen kannst. 

> ⚠️ Es gibt **nicht den einen globalen** FMDB, sondern jede Gemeinschaft muss sich ihren eigenen einrichten

## 🍳 Allgemeine Vorbereitung

Bevor du deinen Bot zum Laufen bringen kannst musst du einige Vorbereitungen treffen, wie einen Discord-Bot erstellen und dir einen Moodle Zugang erstellen.

### 🤖 Discord-Bot erstellen

Die Schritte, wie du einen Discord-Bot einrichtest, findest du [hier](https://discordpy.readthedocs.io/en/latest/discord.html). In Bezug auf die Berechtigungen, welche der Bot benötigt, aktiviere einfach alle "*Text Permissions*". Anschließen kopierst und sicherst du dir den Token deines Bots. Diesen fügst du später in die Umgebungsvariablen (.env) ein unter dem Wert `DISCORD_TOKEN=`. Aber dazu später mehr.

### 🏫 Moodle Zugang erstellen

Hierfür benötigst du einen bestehenden Moodle-Account (es kann dein eigener sein). Dieses Konto braucht Zugriff auf alle Moodle-Kurse, für die Benachrichtigungen verschickt werden sollen. Besuche [fmdb.tjarbo.me](http://fmdb.tjarbo.me) und generiere entsprechende Zugangsdaten für deinen FMDB. (**Beachte**: Deine Daten werden nirgends gespeichert! Sie werden nur innerhalb deiner Browsersitzung verarbeitet und an die offizielle API deiner Moodle-Instanz verschickt, um einen Token zu erhalten). Die Daten welche auf [fmdb.tjarbo.me](http://fmdb.tjarbo.me) angezeigt werden speicherst du dir, sie werden später in den Umgebungsvariablen `MOODLE_TOKEN=` und `MOODLE_USERID=`verwendet.

## ⛴️ Erstellen einer eigenen Instanz mit Hilfe von Docker

In dieser Anleitung findest du alle Schritte, welche Notwendig sind



