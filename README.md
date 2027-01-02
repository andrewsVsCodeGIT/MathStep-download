# MathStep — download

*[English version below](#mathstep--downloads)*

**Matematica passo per passo** per gli studenti delle superiori e dell'università.
Scrivi una formula, oppure fotografala o importala da un'immagine. MathStep la fa
confermare, la risolve **mostrando e spiegando ogni passaggio** e verifica il risultato.
In **italiano** e in **inglese**.

- **Algebra:** espressioni, radicali e logaritmi da semplificare; equazioni di ogni grado,
  fratte, irrazionali, con valore assoluto, esponenziali, logaritmiche, goniometriche,
  letterali e in due incognite; sistemi lineari (sostituzione, riduzione, confronto, Cramer,
  Gauss) e non lineari. Quando una formula esatta non c'è (`cos(x) = x`), metodi numerici
  con l'errore dichiarato.
- **Disequazioni:** di ogni tipo in una incognita, doppie, sistemi, letterali; in due
  incognite con la **regione disegnata**; programmazione lineare.
- **Numeri complessi:** forma algebrica, trigonometrica ed esponenziale, De Moivre, radici
  n-esime, equazioni in *z*, regioni del **piano di Gauss**.
- **Analisi:** limiti, derivate (anche parziali), integrali indefiniti, definiti, impropri e
  doppi, somme e serie, **studio di funzione** con il grafico.
- **Logica e insiemi:** tavole di verità, forme minime con la mappa di Karnaugh, validità dei
  ragionamenti, diagrammi di Venn, quantificatori, dimostrazioni per **induzione**.
- **Fisica quantistica:** equazione di **Schrödinger** ed equazione di **Dirac**, con le
  soluzioni verificate.
- **Soluzioni che si muovono:** vedi quale termine passa dall'altra parte e quali si annullano.
  Puoi provare prima tu, con un indizio alla volta, oppure ascoltare la spiegazione a voce.
- **Grafici da toccare:** sposti i numeri dell'equazione e vedi cambiare la curva e il risultato.
- **Esercizi sempre nuovi:** 49 tipi su tre livelli, con un percorso in cui non si perde mai niente.
- **«Controlla la tua risposta»:** scrivi il tuo risultato e MathStep ti dice se è giusto.
- **249 schede di teoria** collegate ai passaggi, con la ricerca; 75 hanno una figura da muovere.
- **Formule dalle immagini:** foto (Android), immagine o appunti (Windows e Linux), anche più
  formule nella stessa immagine. La formula letta va sempre confermata prima del calcolo.
- **Formule scritte in caselle**, come si vedono sul libro, con «Annulla» e «Ripeti»; un passaggio
  alla volta, presentazione per la LIM, cronologia con le soluzioni salvate, formule lette dal
  lettore di schermo, testo e formule grandi, sei atmosfere fra cui scegliere.

Funziona **senza Internet** e **senza account**: formule, immagini, cronologia e percorso
restano sul dispositivo. Gratis, senza pubblicità.

## ⬇️ Scarica

| | Download diretto (ultima versione) | Note |
|---|---|---|
| **Windows** 10 / 11 (64 bit) | **[MathStep-Setup.exe](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-Setup.exe)** | installer, ~71 MB |
| **Android** 7.0 o successivo (64 bit) | **[MathStep.apk](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep.apk)** | ~129 MB |
| **Linux** 64 bit (Ubuntu 22.04+, Debian 12+) | **[MathStep-amd64.deb](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-amd64.deb)** | ~85 MB |

Note di versione e versioni precedenti: **[Releases](../../releases)**.

Questo repository contiene solo i file da scaricare e la documentazione: il codice sorgente non è pubblico.

## Windows
1. Scarica ed esegui `MathStep-Setup.exe`.
2. L'installer non è firmato digitalmente, quindi Windows può mostrare l'avviso
   **"Windows ha protetto il PC"** (SmartScreen): fai clic su **Ulteriori informazioni → Esegui comunque**.
3. Scegli se installare **solo per te** (senza diritti di amministratore) o **per tutti gli utenti**.

Per aggiornare esegui il nuovo `MathStep-Setup.exe`: cronologia e impostazioni restano.
Disinstallando, MathStep chiede se cancellare anche i dati: cronologia, percorso degli esercizi,
impostazioni e, se l'hai scaricato, il modello per la scrittura a mano.

## Android
1. Scarica `MathStep.apk` sul telefono e aprilo (da Download, File o Drive).
2. Android chiede di consentire l'installazione di app da **origini sconosciute** per l'app con cui
   apri il file: consentila.
3. **Google Play Protect** può avvisare che lo sviluppatore non è noto: tocca **Installa comunque**.
4. Il primo avvio richiede qualche secondo in più: l'app prepara il motore matematico.

Il nuovo APK si installa sopra la versione precedente e la cronologia resta.
⚠️ Disinstallando l'app la cronologia e il percorso vengono cancellati. Non finiscono nemmeno nei
backup del telefono, per scelta: restano sul dispositivo.

L'APK è per i telefoni a 64 bit, cioè quasi tutti quelli dal 2017 in poi.

## Linux
```bash
sudo apt install ./MathStep-amd64.deb
```
`apt` installa anche le librerie che servono. MathStep compare nel menu delle applicazioni
(categoria Istruzione) e si avvia anche con il comando `mathstep`.
Per disinstallarlo: `sudo apt remove mathstep`. I tuoi dati restano nella cartella utente: se hai
scaricato il modello per la scrittura a mano, toglilo prima da **Impostazioni → Riconoscimento
potenziato**.

## Scrittura a mano (facoltativo, solo PC)
In **Impostazioni → Riconoscimento potenziato** puoi scaricare un modello più preciso, di circa
320 MB. Sulle nostre immagini di prova legge bene 90 formule scritte a mano su 128, contro 37
del modello incluso. Deriva da [TexTeller](https://github.com/OleehyO/TexTeller)
(licenza Apache 2.0).

## Verifica dei file (facoltativa)
Ogni release riporta l'impronta **SHA-256** dei file nel file `SHA256SUMS`. Su Windows:
```powershell
Get-FileHash .\MathStep-Setup.exe -Algorithm SHA256
```
Su Linux: `sha256sum -c SHA256SUMS --ignore-missing`.

L'APK è firmato sempre con la stessa chiave. Impronta SHA-256 del certificato:
`8A:08:E9:DC:14:B6:3E:B6:2B:FF:BC:93:33:15:E7:6B:A7:8E:48:6E:1C:ED:E2:D7:E2:73:59:32:09:FD:E9:B4`

## Limiti noti
- La **scrittura a mano** viene riconosciuta solo in parte, soprattutto sul telefono. Le formule
  stampate o scritte in modo ordinato vanno molto meglio.
- Le traduzioni in inglese non sono state riviste da una persona madrelingua.
- Vibrazione, suoni e fluidità delle animazioni non sono stati provati su un telefono vero.
- Nessun aggiornamento automatico: le versioni nuove si scaricano da qui. Nelle Impostazioni si
  può accendere un avviso.

## Privacy
Informativa sulla privacy: [PRIVACY.md](PRIVACY.md).

---

# MathStep — downloads

**Step-by-step maths** for high school and university students. Type a formula, photograph it or
import it from an image. MathStep asks you to confirm it, solves it **showing and explaining
every step**, and checks the result. In **English** and **Italian**.

- **Algebra:** expressions, radicals and logarithms; equations of every kind, with parameters
  and in two unknowns; linear systems (substitution, elimination, Cramer, Gauss) and nonlinear
  ones. When there is no exact formula (`cos(x) = x`), numerical methods with a stated error.
- **Inequalities**, with the region drawn in the plane, and linear programming.
- **Complex numbers:** polar and exponential form, De Moivre, nth roots, the complex plane.
- **Calculus:** limits, derivatives, integrals, sums and series, **function analysis** with graphs.
- **Logic and sets:** truth tables, Karnaugh maps, Venn diagrams, quantifiers, **induction**.
- **Quantum physics:** the Schrödinger and Dirac equations, with verified solutions.
- **Solutions that move:** see which term changes side and which ones cancel out. Try first, with one
  hint at a time, or listen to the spoken explanation.
- **Graphs you can touch:** move the numbers of an equation and watch the curve and the result change.
- **Endless practice:** 49 kinds of exercises on three levels, with a path where you never lose progress.
- **"Check your answer"**, 249 theory cards (75 with a figure to move), formulas typed in boxes, six
  themes, screen reader support.
- **Formulas from images:** photos on Android, images or the clipboard on Windows and Linux.

It works **offline** and **without an account**. Free, with no ads.

| | Direct download (latest version) | Notes |
|---|---|---|
| **Windows** 10 / 11 (64-bit) | **[MathStep-Setup.exe](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-Setup.exe)** | installer, ~71 MB. If SmartScreen warns you, click **More info → Run anyway** |
| **Android** 7.0 or later (64-bit) | **[MathStep.apk](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep.apk)** | ~129 MB. Allow installing from **unknown sources** |
| **Linux** 64-bit (Ubuntu 22.04+, Debian 12+) | **[MathStep-amd64.deb](https://github.com/andrewsVsCodeGIT/MathStep-download/releases/latest/download/MathStep-amd64.deb)** | ~85 MB. `sudo apt install ./MathStep-amd64.deb` |

The packages are not signed by a recognised authority, which is why Windows and Android show a
warning. New versions install over the old one and keep your history.

Known limits: handwriting is only partly recognised (on a PC you can download a better model in
**Settings → Enhanced recognition**), the English translation has not been reviewed by a native
speaker, and vibration, sounds and smooth animations have not been tested on a real phone.

Privacy: [PRIVACY.md](PRIVACY.md#mathstep-privacy-policy).
