# Byggfag Mehamn – Kundeportal

Kundeportalen på https://mehamn.net/portal/ (også vist på skjermen i butikken).

## Publisering
Serveren hos Nordhost henter filene herfra selv. En cron-jobb i DirectAdmin kjører hvert 5. minutt og
laster ned filene under fra `main` til `domains/mehamn.net/public_html/portal`. En fil byttes bare ut
hvis nedlastingen lyktes.

Endringer i dette repoet er derfor ute i portalen innen ca. 5 minutter. Ingen FTP, ingen passord her.

Filer som hentes (cron-linjen må oppdateres hvis nye filer legges til):

| Fil | Innhold | Endres |
|---|---|---|
| `index.html` | Selve portalen | Sjelden |
| `materialkalkulator.html` | Byggfags materialkalkulator | Sjelden |
| `dm.html` | DM-knappen (kundeavisen) | Hver kampanje |
| `kampanje.html` | Kampanjebanner (f.eks. leverandørkampanje) | Ved kampanjer |

## DM-knapp og kampanjebanner
`index.html` henter `dm.html` og `kampanje.html` når siden lastes. Er filen tom, eller inneholder bare
en HTML-kommentar, vises ingenting. For å skjule en knapp: erstatt innholdet med bare kommentarlinjen.
