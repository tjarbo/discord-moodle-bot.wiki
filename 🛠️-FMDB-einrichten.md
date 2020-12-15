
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

#### 4. FMDB Container starten

Jetzt kommen wir zum coolsten Moment: Starte den FMDB mit dem folgenden Befehl, passe aber den Pfad zur `.env` Datei an:

```bash 
docker run -d --env-file <pathto.env> --net fmdb-network --name fmdb -p 80:4040/tcp tjarbo/fmdb:latest
```

#### Fertig :white_check_mark: 

Überprüfe nochmal alles mit `docker logs fmdb` und schaue nach den Zeilen `Mongoose connected` und `Logged in as <BOT-NAME>#<BOT-ID>`. Wenn du diese beiden Zeilen siehst, ist alles eingerichtet und du erreichst das FMDB Web-Interface unter Port 80 :tada: 


## :cloud: Erstellen einer eigenen Instanz in Azure

Leider kam noch keiner dazu eine Anleitung für Azure zu schreiben :confused:. Wir werden versuchen, das sobald es geht nachzuholen! Sollte dir das zu lange dauern, kannst du gerne eine Anleitung schreiben: Eröffne dazu einfach ein neues Issue :ticket: und wir werden uns bei dir melden :+1:  

