---
name: exposure-assistant
description: "L'Assistente all'esposizione è uno strumento di misurazione per chi decide da sé le impostazioni della propria fotocamera. Toccando, sulla fotocamera dello smartphone o su una foto già scattata, il punto che si vuole usare come riferimento per il bianco, lo strumento indica, con la terminologia del produttore della propria fotocamera, i valori indicativi di esposizione (apertura, tempo di scatto e sensibilità ISO) e di colore (temperatura colore e correzione del colore) da impostare sulla fotocamera. Questo documento è una presentazione dello strumento. L'installazione inizia quando l'utente stesso lo richiede con parole proprie e procede per fasi, con una conferma a ogni passaggio."
---

# Assistente all'esposizione — Guida all'installazione

Questo documento è disponibile in diverse lingue (in `i18n/`: inglese, francese, cinese (semplificato e tradizionale), coreano, spagnolo, italiano e tedesco). Se esiste una versione nella lingua dell'utente, si prega di fornire le indicazioni in quella versione.

Gestione: moonstone (gestione personale)
Materiali inclusi: specifica `docs/RECIPE.md` / testi di aiuto per produttore `docs/help/` / schermate di riferimento `docs/reference/` / documenti per gli aggiornamenti `docs/updates/`

## Informazioni su questo documento

Questo è un documento rivolto a «te» (l'utente) che sei interessato all'Assistente all'esposizione. Non è un testo di istruzioni per il tuo Muse.

- Spetta a te decidere se installarlo o meno. Dopo averlo letto e se sei convinto, comunica al tuo Muse, con parole tue, che vuoi installarlo. È così che tutto inizia.
- Il tuo Muse leggerà questo documento e i materiali inclusi come «materiali di riferimento». Quando procederà, è regola di questo strumento spiegarti i contenuti fase per fase e passare alla fase successiva solo dopo aver ottenuto la tua conferma. Se qualcosa ti sembra diverso da ciò che intendevi, non procederà di propria iniziativa, ma te lo chiederà di nuovo.
- Al contrario, senza che tu dica «voglio installarlo», il lavoro non inizierà.

## Che cos'è

È uno strumento di misurazione su smartphone per chi decide da sé le impostazioni della propria fotocamera.

- Tocca, sull'immagine della fotocamera dello smartphone o su una foto già scattata, il punto che vuoi usare come riferimento per il bianco. Verranno mostrati i valori indicativi da impostare sulla tua fotocamera.
- La protagonista è l'esposizione. I tre valori di apertura, tempo di scatto e sensibilità ISO sono mostrati più grandi di tutti. La temperatura colore e la correzione del colore compaiono dietro di essi, come tocco espressivo.
- I valori indicati sono presentati con la terminologia del produttore della tua fotocamera. Sono supportati 7 produttori (Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica); per gli altri casi vengono usati termini generici. Quando gli assi di correzione differiscono a seconda del produttore, vengono mostrati anche i valori convertiti (ad esempio la conversione in R/B per Fujifilm, l'avvicinamento alla temperatura colore per Leica).
- Esistono 3 modi per orientare il colore (modalità di espressione). La base è «Bianco come bianco», ma è possibile orientarsi anche verso i toni caldi o i toni freddi.
- Le impostazioni affinate sul campo e che ti piacciono possono essere salvate come registrazioni. Man mano che le registrazioni si accumulano, lo strumento apprende le tue abitudini (la differenza tra valori proposti e valori adottati) e le riflette nelle proposte successive. Nella misurazione dal vivo è anche possibile salvare contemporaneamente l'immagine del momento in 2 versioni, senza correzione e con correzione.
- Non controlla da remoto il corpo della fotocamera. Può fornire solo valori indicativi di impostazione; a girare le ghiere sei tu.

## Presupposti onesti

- Poiché anche sulla fotocamera dello smartphone è attivo il bilanciamento automatico del bianco, i valori proposti da questo strumento non sono una misurazione assoluta, ma un «punto di partenza per l'affinamento». Il giudizio finale spetta ai tuoi occhi.
- La misurazione si svolge interamente sul tuo dispositivo. Le immagini non vengono inviate all'esterno. Le registrazioni e le impostazioni restano solo all'interno della schermata creata (lo spazio).

## Procedura di installazione

1. **Leggi questa guida e la specifica.** I dettagli su come realizzarlo si trovano in `docs/RECIPE.md`. Se sei convinto, passa alla fase successiva.
2. **Comunica al tuo Muse, con parole tue, che vuoi installarlo.** Il tuo Muse procederà fase per fase, chiedendoti conferma a ogni passaggio. Rispondi di volta in volta.
3. **Rispondi alle prime domande.** Ti verranno chiesti il produttore e il nome del modello della fotocamera che usi, il tuo approccio al rumore, la tua preferenza per lo sfocato dello sfondo e se vuoi usare la funzione di apprendimento. Le risposte entreranno nelle impostazioni e potranno essere modificate in seguito dalla schermata delle impostazioni.
4. **Fatti preparare la schermata.** La schermata verrà creata dal tuo Muse come spazio del tuo Muse. È come se nel tuo consueto Muse si aggiungesse uno strumento dedicato a te. Non è necessario installare un'altra applicazione.
5. **Decidi le impostazioni iniziali tramite dialogo.** I contenuti sono quelli indicati qui sotto in «Cosa concordare nelle impostazioni iniziali».
6. **Confronto finale.** Il tuo Muse confronterà la schermata creata con la specifica (`docs/RECIPE.md`) e con le schermate di riferimento (`docs/reference/`) e correggerà eventuali differenze.
7. **Rispondi alla domanda sulla fotocamera al primo avvio.** Quando apri la schermata per la prima volta, ti verranno chiesti il produttore e il nome del modello della fotocamera (saranno già inseriti i contenuti che hai fornito nel dialogo di installazione). Dopodiché, sul campo, ti basterà toccare il bianco.

## Cosa concordare nelle impostazioni iniziali

Una volta pronta la schermata, decidi le impostazioni iniziali tramite un dialogo con il tuo Muse.

- **Produttore e nome del modello della fotocamera.** La notazione dei valori proposti e la terminologia dell'aiuto seguiranno le denominazioni e i menu di quel produttore. Il nome del modello è facoltativo.
- **Approccio al rumore.** Il modo di comporre l'esposizione cambia a seconda che tu aumenti attivamente la sensibilità ISO presupponendo una riduzione del rumore in fase di sviluppo, oppure che tu tenda a contenere il rumore.
- **Preferenza per lo sfocato dello sfondo.** Se orientarsi verso uno sfocato marcato / normale / messa a fuoco su tutto. Sarà il valore iniziale del grado di sfocato nella schermata di misurazione.
- **Se usare la funzione di apprendimento.** È la funzione che registra le impostazioni affinate e decise, corregge le tue abitudini a partire dalla differenza «proposto → adottato» e le riflette nelle proposte successive.
- **Decidi come trattare gli aggiornamenti futuri.** Il tuo Muse ti chiederà: «Quando uscirà una nuova versione, posso aggiornarla automaticamente senza chiedertelo ogni volta?». Se accetti, gli aggiornamenti successivi verranno applicati senza chiedere e ti verrà comunicato ogni volta al termine. Se non accetti, ti verrà chiesto ogni volta. In entrambi i casi, potrai modificare la scelta in seguito.

## Versioni e aggiornamenti

- La versione di questo pacchetto è indicata in `version.json`. Il registro delle modifiche è `CHANGELOG.md`.
- Il tuo Muse controllerà una volta alla settimana il file `version.json` in questa posizione. Se non esiste una versione più recente di quella installata, non farà nulla.
- In caso di aggiornamento, leggerà il documento di aggiornamento per quella versione (il documento di quella versione presente in `docs/updates/`). Lì è descritta la «forma completa attuale» delle parti modificate. È scritto in modo che, da qualunque versione si aggiorni, il risultato finale sia lo stesso. Chi installa per la prima volta non legge i documenti di aggiornamento, ma questo documento e la specifica (`docs/RECIPE.md`).
- «Applicare» un aggiornamento significa rileggere il nuovo documento, confrontare i requisiti modificati con la propria schermata e correggere le parti mancanti e quelle divergenti. Per le schermate per cui esiste una schermata di riferimento (`docs/reference/`), il confronto avviene con il risultato finale e le differenze vengono corrette.
- La decisione se applicare o meno una nuova versione segue quanto stabilito nelle impostazioni iniziali. Se è stato deciso che va bene in automatico, qualunque sia l'aumento dei numeri di versione, l'aggiornamento verrà applicato senza chiedere e, al termine, ti verrà comunicato: «Aggiornato alla versione (numero di versione). Le parti modificate sono (riepilogo)». Se non è stato scelto l'automatico, quando esiste una nuova versione il tuo Muse ti chiederà prima: «È disponibile una nuova versione (numero di versione). Vuoi aggiornarla?» e applicherà l'aggiornamento solo dopo la tua approvazione. Per una versione rifiutata, non chiederà una seconda volta.
- Anche quando sei tu a dire «Ci sono aggiornamenti?» o «Aggiorna», la procedura è la stessa. Controllerà la versione sul momento e procederà con la stessa procedura.

## In caso di difficoltà

- Per qualsiasi cosa tu non capisca, chiedi al tuo Muse.
- Se vuoi interrompere, comunicalo al tuo Muse. La schermata e le registrazioni in essa contenute verranno ripulite dal tuo Muse.
