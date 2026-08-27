# Prosjekt: Automatisk-backup Python-skript
<img width="701" height="224" alt="PYTONG" src="https://github.com/user-attachments/assets/299a2639-c799-4f6b-b8f3-ee4c9201eb54" />

Dette prosjektet er et **enkelt Python-verktøy** desinget for å ta automatisk sikkerhetskopi av valgte mapper på en lokal server.

***
# Funskjoner og krav
Følgende funksjoner er inkludert i nåværende versjon:
* Automatisk kompromering via [Python zipfile-biblioteket](https://docs.python.org/3/library/zipfile.html)
* Loggføring av alle handlinger til en tekstfil
* Varsling på e-post dersom feil oppstår

***
# Installasjon og oppstart
Følg disse trinnene for å sette opp prosjektet:
1. Klon kildekoden fra GitHub.
2. Installer nødvendige avhengigheter.
3. Kjør skriptet fra terminalen

### Eksempel på kjøring

Bruk følgende kommando i terminalen for å starte backupen manuelt:

`python backup.py --source /data --target /backup`