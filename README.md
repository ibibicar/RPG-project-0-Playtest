# Project RPG 0 · Playtest pubblico

Project RPG 0 è un gioco di ruolo d’azione sperimentale con visuale dall’alto. In questa fase ci interessa soprattutto capire quali movimenti e attacchi risultano naturali e quando un colpo subito sembra difficile da prevedere.

**[Scarica il gioco](https://github.com/ibibicar/RPG-project-0-Playtest/releases)** · **[Invia feedback](https://github.com/ibibicar/RPG-project-0-Playtest/issues/new/choose)** · [Segnalazioni aperte](https://github.com/ibibicar/RPG-project-0-Playtest/issues)

## Inizia su Windows

1. Il download è pubblico e non richiede un account o un invito. Apri **Releases** e scegli la versione indicata per il test.
2. Nella sezione **Assets** scarica il file che termina in `Windows-x64.zip`. Gli archivi automatici *Source code* contengono solo i materiali di questa pagina.
3. Prima di estrarre, apri PowerShell nella cartella del download. Per la v0.5.0 esegui `Get-FileHash .\Project-RPG-0-v0.5.0-Windows-x64.zip -Algorithm SHA256`. Per altre versioni usa il nome del rispettivo ZIP. Confronta tutte le 64 cifre esadecimali con lo SHA-256 nelle note della stessa release, ignorando maiuscole e minuscole. **Se differiscono, non estrarre né avviare il gioco.** Scarica di nuovo dalla pagina ufficiale e segnala eventuali differenze persistenti.
4. Scegli **Estrai tutto** e apri `Project-RPG-0.exe` dalla cartella estratta. Mantieni il file `.pck` accanto all’eseguibile. Non occorre installare Godot.
5. L’eseguibile non è firmato digitalmente. Windows può mostrare un avviso. In caso di dubbi sulla provenienza o sull’integrità del file, fermati. I riferimenti agli inviti nella v0.5.0 risalgono al test privato.

## Una prova di cinque minuti

Apri **Addestramento** e premi **F3**. Seleziona un nemico, scegli la quantità e premi **Genera**. Con **F3** o **Esc** riprendi lo scontro. Prova a evitare un colpo alto abbassandoti e una spazzata saltando. Cambia arma dal pannello e confronta i tempi di risposta. **Azzera scontro** svuota l’arena. Per uscire chiudi il pannello e usa **Esc → Torna al titolo**.

| Comando | Azione |
| --- | --- |
| WASD o frecce, Shift | Muoviti, corri |
| Spazio, Alt sinistro, Ctrl sinistro | Salta, schiva, abbassati |
| Mouse sinistro, destro breve, destro tenuto | Attacco leggero (L), pesante (P), caricato (C) |
| Sinistro con l’arco | Tieni per mirare e rilascia per scoccare |
| Q con lo scudo | Tieni per bloccare verso il cursore. Premi poco prima del colpo per parare |
| E, I, C, M in campagna | Interagisci, borsa, caratteristiche, mappa |
| 1, 2, 3 | Consumabili e cambio arma |
| Esc, Invio | Pausa, rinascita dopo la sconfitta |

Con la spada prova **LLC**, **LPP** e **PPP**. Rilascia Alt prima di premere Spazio o Esc.

## Bug e suggerimenti

**Le Issues e gli allegati sono pubblici.** Per scrivere accedi a GitHub. Evita log integrali e percorsi personali. Cerca prima fra le segnalazioni esistenti. Se hai riscontrato lo stesso problema, aggiungi un commento con la versione e le circostanze. Altrimenti scegli **Issues → New issue** e il modulo per bug, combattimento, suggerimenti o prestazioni. Per un’idea spiega cosa vorresti fare e in quale situazione ti sarebbe utile. Usa una segnalazione per argomento. Evita dati personali, credenziali e salvataggi. Controlla cosa appare nelle immagini e nei video prima di allegarli.

## Aggiornamenti e salvataggi

In alto seleziona **Watch → Custom → Releases** per ricevere gli avvisi di nuove versioni. Il gioco si aggiorna manualmente. Chiudilo, leggi le note e scarica ogni nuova versione in una cartella separata. Conserva quella precedente finché il nuovo gioco funziona.

L’addestramento è separato dalla campagna. In campagna salva con Esc prima di chiudere. Prima di un aggiornamento copia in un luogo sicuro la cartella `%APPDATA%\Godot\app_userdata\progetto 1 rpg`. Le versioni possono condividere i salvataggi. Usa **Continua** per riprendere la partita e verifica le note prima di tornare a una versione precedente.

Puoi condividere il link ufficiale alla pagina Releases. La disponibilità pubblica del gioco non concede il diritto di ridistribuirne le parti proprietarie. Restano validi i diritti concessi dalle licenze dei singoli componenti. Grazie per la prova!
