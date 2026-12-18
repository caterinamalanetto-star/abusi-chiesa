# Abusi nella Chiesa – dataviz Radar QN

- [La scheda della CEI registrava al massimo due vittime per ogni segnalazione](https://caterinamalanetto-star.github.io/abusi-chiesa/scheda/)
- [Francia e Spagna hanno chiesto alla popolazione, l'Italia no](https://caterinamalanetto-star.github.io/abusi-chiesa/contare/)
- [Segnalazioni e popolazione per area](https://caterinamalanetto-star.github.io/abusi-chiesa/aree/)
- [Che cosa è successo ai presunti autori](https://caterinamalanetto-star.github.io/abusi-chiesa/accusati/)
- [Quando arrivano le segnalazioni e chi sono le vittime](https://caterinamalanetto-star.github.io/abusi-chiesa/tempi/)
- [I centri di ascolto delle diocesi](https://caterinamalanetto-star.github.io/abusi-chiesa/ascolto/)

Dati in `data/` (CSV con `;` e virgola decimale).

Fonti: CEI, Studio pilota sugli archivi diocesani italiani (2026); CEI, Terza rilevazione sulla rete territoriale per la tutela dei minori (2025); rapporto finale sulla diocesi di Treviri (2026); CIASE (2021); studio MHG (2018); Defensor del Pueblo (2023); Commissione indipendente portoghese (2023); Istat, popolazione residente al 31 dicembre 2025 (dati provvisori).

Trasformazioni:
- `accusati.csv`, vista «oggi»: i numeri di persone sono ricavati dalle percentuali dello studio su 356 presunti autori; «Le carte non lo dicono o altro» unisce 7,3% e 0,3%.
- `aree.csv`: la quota di popolazione è calcolata dai residenti Istat per ripartizione; il rapporto è la quota di segnalazioni divisa per la quota di popolazione.
- `tempi.csv`, sesso: 70% arrotondato (lo studio riporta 69,8% e 70,2% in due punti).
