# MathStep — download

**Matematica passo per passo** per gli studenti delle superiori e dell'università.
Scrivi una formula, oppure fotografala o importala da un'immagine. MathStep la fa
confermare, la risolve **mostrando e spiegando ogni passaggio** e verifica il risultato.

- **Algebra:** espressioni (sviluppa, scomponi, semplifica, calcola), equazioni di primo,
  secondo grado e superiore, fratte, irrazionali, con valore assoluto, esponenziali,
  logaritmiche, goniometriche, letterali; sistemi lineari.
- **Numeri complessi** (dalla 1.1): calcoli con *i*, equazioni in *z* con coniugato,
  modulo, parte reale e immaginaria, risolte con *z = x + iy*; le infinite soluzioni come
  rette e circonferenze del piano di Gauss.
- **Disequazioni** (dalla 1.2): di ogni tipo in una incognita (fratte, irrazionali, con valore
  assoluto, esponenziali, logaritmiche, goniometriche), doppie, sistemi con lo schema delle
  soluzioni, letterali; in due incognite con la **regione del piano disegnata**.
- **Equazione di Schrödinger** (dalla 1.2): separazione delle variabili e soluzioni esatte
  verificate per particella libera, buca infinita, oscillatore armonico, gradino, barriera
  e atomo di idrogeno.
- **Analisi:** limiti (forme indeterminate, limiti notevoli, De L'Hôpital), derivate,
  integrali indefiniti, definiti e impropri, **studio di funzione** con il grafico.
- **«Controlla la tua risposta»:** scrivi il tuo risultato e MathStep ti dice se è giusto.
- **Formule dalle immagini:** foto (Android), immagine o appunti (Windows e Linux).
  La formula letta va sempre confermata prima del calcolo.
- **Un passaggio alla volta**, spiegazioni aperte o chiuse, cronologia, tastiera matematica,
  formule lette in italiano dal lettore di schermo, testo grande.

Funziona **senza Internet** e **senza account**: formule, immagini e cronologia restano
sul dispositivo. Gratis, senza pubblicità.

## ⬇️ Scarica

| | Download diretto (ultima versione) | Note |
|---|---|---|
| **Windows** 10 / 11 (64 bit) | **[MathStep-Setup.exe](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-Setup.exe)** | installer, ~68 MB |
| **Android** 7.0 o successivo (64 bit) | **[MathStep.apk](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep.apk)** | ~116 MB |
| **Linux** 64 bit (Ubuntu 22.04+, Debian 12+) | **[MathStep-amd64.deb](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-amd64.deb)** | ~82 MB |

Note di versione e versioni precedenti: **[Releases](../../releases)**.

Questo repository contiene solo i file da scaricare e la documentazione: il codice sorgente non è pubblico.

## Windows
1. Scarica ed esegui `MathStep-Setup.exe`.
2. L'installer non è firmato digitalmente, quindi Windows può mostrare l'avviso
   **"Windows ha protetto il PC"** (SmartScreen): fai clic su **Ulteriori informazioni → Esegui comunque**.
3. Scegli se installare **solo per te** (senza diritti di amministratore) o **per tutti gli utenti**.

Per aggiornare esegui il nuovo `MathStep-Setup.exe`: cronologia e impostazioni restano.
Disinstallando, MathStep chiede se cancellare anche cronologia e impostazioni.

## Android
1. Scarica `MathStep.apk` sul telefono e aprilo (da Download, File o Drive).
2. Android chiede di consentire l'installazione di app da **origini sconosciute** per l'app con cui
   apri il file: consentila.
3. **Google Play Protect** può avvisare che lo sviluppatore non è noto: tocca **Installa comunque**.
4. Il primo avvio richiede qualche secondo in più: l'app prepara il motore matematico.

Il nuovo APK si installa sopra la versione precedente e la cronologia resta.
⚠️ Disinstallando l'app la cronologia viene cancellata. Non finisce nemmeno nei backup del
telefono, per scelta: le formule restano sul dispositivo.

L'APK è per i telefoni a 64 bit, cioè quasi tutti quelli dal 2017 in poi.

## Linux
```bash
sudo apt install ./MathStep-amd64.deb
```
`apt` installa anche le librerie che servono. MathStep compare nel menu delle applicazioni
(categoria Istruzione) e si avvia anche con il comando `mathstep`.
Per disinstallarlo: `sudo apt remove mathstep`.

## Verifica dei file (facoltativa)
Ogni release riporta l'impronta **SHA-256** dei file nel file `SHA256SUMS`. Su Windows:
```powershell
Get-FileHash .\MathStep-Setup.exe -Algorithm SHA256
```
Su Linux: `sha256sum -c SHA256SUMS --ignore-missing`.

L'APK è firmato sempre con la stessa chiave. Impronta SHA-256 del certificato:
`8A:08:E9:DC:14:B6:3E:B6:2B:FF:BC:93:33:15:E7:6B:A7:8E:48:6E:1C:ED:E2:D7:E2:73:59:32:09:FD:E9:B4`

## Limiti noti
- La **scrittura a mano** viene riconosciuta solo in parte. Le formule stampate o scritte
  in modo ordinato vanno molto meglio. Una formula per immagine.
- Nessun aggiornamento automatico: le versioni nuove si scaricano da qui.

## Privacy
Informativa sulla privacy: [PRIVACY.md](PRIVACY.md).

---

## English
**MathStep** solves school and university maths step by step, with an explanation for
every step and a check of the result: expressions, equations (complex numbers too),
inequalities (with the region drawn in the plane), systems, limits, derivatives, integrals,
function analysis and the Schrödinger equation. It reads formulas from photos and
images, works offline and without an account. The app is in Italian.

Downloads: [Windows installer](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-Setup.exe) ·
[Android APK](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep.apk) ·
[Linux .deb](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-amd64.deb)
