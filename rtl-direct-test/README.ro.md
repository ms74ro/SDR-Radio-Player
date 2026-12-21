# Test RTL-SDR eșantionare directă (experimental)

[English](README.md)

**Copie separată de test** a SDR Radio Player 0.8.4, cu un driver RTL-SDR mai robust pentru LW / MW / SW. Aplicația principală
(`sdr-radio-player/`, `sdr-radio-player-web/`) nu este modificată.

## De ce

Pe un PC, un RTL-SDR Blog V3 merge pe FM, dar pe SW, MW și LW dă o eroare USB de tipul
`Failed to execute 'controlTransferOut' on 'USBDevice': A transfer error has occurred … [pas: acord: eșantionare directă]`.
Sub 24 MHz, V3 folosește *eșantionarea directă*, care trimite o rafală de comenzi USB una după alta; un port sau un cablu instabil poate pierde una.

## Ce e diferit

Doar `extension/rtlsdr.js` (plus eticheta „RTL test” și versiunea):
- transferurile USB de control se reiau de până la 6 ori (înainte 3), cu pauze mai lungi;
- intrarea și ieșirea din eșantionarea directă închid întâi repeater-ul I2C (ca în librtlsdr) și fac pauză de 5 ms între scrierile de registre;
- dacă o comandă tot eșuează, tot pasul se reia de până la 4 ori după o pauză, cu resetarea stării endpoint-ului între încercări;
- **(0.8.4-rtl.2)** fluxul de date se oprește cât se trimit comenzile din modul direct (unele controllere USB refuză comenzile de control cât timp cele 8 cereri de date sunt în zbor), apoi repornește. Dacă tot eșuează, mesajul roșu se termină cu o parte `[diagnostic: …]` care spune dacă stick-ul mai răspunde.

## Încearcă-l

Deschide **https://ms74ro.github.io/SDR-Radio-Player/rtl-direct-test/** în Chrome sau Edge pe PC-ul cu eroarea, conectează RTL-SDR, apoi alege **SW**, **MW** sau **LW**.

- Dacă merge acum, spune-mi și modificările intră în aplicația principală.
- Dacă tot dă eroare, trimite-mi **textul complet al mesajului roșu** din bara de stare. Încearcă și un port USB 2 direct pe PC (fără hub și fără prelungitor) și compară cu SDR# în modul *Direct sampling (Q branch)*.

Cu **F12 → Console** vezi liniile `[RTL] eroare USB în modul direct, reiau …`: arată reluările care au fost necesare.

## Starea testelor

Testat doar cu un **RTL-SDR V3 simulat** care pierde intenționat transferuri USB: 5 eșecuri la rând sunt absorbite; un eșec permanent se termină tot cu eroarea. **Netestat pe PC-ul cu problema.**
