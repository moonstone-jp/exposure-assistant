# Assistente all'esposizione

È uno strumento di misurazione su smartphone per chi decide da sé le impostazioni della propria fotocamera. Toccando, sull'immagine della fotocamera dello smartphone o su una foto già scattata, il punto che si vuole usare come riferimento per il bianco, vengono mostrati i valori indicativi da impostare sulla propria fotocamera.

La protagonista è l'esposizione. I tre valori di apertura, tempo di scatto e sensibilità ISO sono mostrati più grandi di tutti. La temperatura colore e la correzione del colore compaiono dietro di essi, come tocco espressivo.

- I valori indicati sono presentati con la terminologia del produttore della tua fotocamera. I produttori supportati sono 7: Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica. Quando gli assi di correzione differiscono a seconda del produttore, vengono mostrati anche i valori convertiti.
- Esistono 3 modi per orientare il colore (modalità di espressione): «Bianco come bianco», «Toni caldi» e «Toni freddi».
- Le impostazioni affinate sul campo e che ti piacciono restano come registrazioni e, man mano che le registrazioni si accumulano, lo strumento apprende le tue abitudini e le riflette nelle proposte successive.
- Non controlla da remoto il corpo della fotocamera. Può fornire solo valori indicativi di impostazione. Poiché anche sul lato smartphone è attivo il bilanciamento automatico del bianco, i valori proposti non sono una misurazione assoluta, ma un «punto di partenza per l'affinamento», e il giudizio finale è uno strumento che spetta ai tuoi occhi.

La tua schermata viene creata come spazio di Muse. È come se nel tuo consueto Muse si aggiungesse uno strumento dedicato a te. Non è necessario installare un'altra applicazione. La misurazione si svolge interamente sul dispositivo e le immagini non vengono inviate all'esterno.

Gestione: moonstone (gestione personale)
Licenza: Apache License 2.0 (`LICENSE` incluso)

> Muse è un servizio di Meta. L'Assistente all'esposizione è uno strumento non ufficiale creato personalmente da moonstone e non ha alcun rapporto con Meta.

## Per installarlo

Per prima cosa, leggi la guida rivolta a chi lo installa.

- **Guida all'installazione: [SKILL.md](SKILL.md)**
- I dettagli su come realizzarlo si trovano nella specifica [docs/RECIPE.md](docs/RECIPE.md).

L'installazione inizia quando la persona che lo installa comunica, con parole proprie, al proprio Muse che vuole installarlo. Il tuo Muse creerà la schermata come tuo spazio, procedendo fase per fase e chiedendoti conferma a ogni passaggio.

## Come incorporarlo

Questa posizione viene distribuita nel formato Agent Skills (un insieme di file con `SKILL.md` come punto di ingresso).

Posiziona l'intera cartella contenente `SKILL.md` nella posizione dei skill del tuo agente. Il nome della posizione varia a seconda dell'agente (ad esempio, per Claude Code, una posizione come `~/.claude/skills/exposure-assistant/`). Posiziona insieme anche la cartella `docs/` inclusa, senza modificarne la struttura.

## Contenuto

| Posizione | Contenuto |
|---|---|
| `SKILL.md` | Punto di ingresso. Guida allo strumento e regole |
| `docs/RECIPE.md` | Specifica (requisiti delle schermate, calcoli di misurazione, esposizione e apprendimento, notazioni e conversioni per produttore, procedura di confronto e correzione) |
| `docs/help/` | Testi di aiuto per produttore (per 7 produttori e indice). Testo principale della schermata di aiuto |
| `docs/reference/` | Schermate di riferimento (6 screenshot dal dispositivo reale dell'autore del progetto) |
| `docs/updates/` | Documenti di aggiornamento per versione (forma completa attuale delle parti modificate) |
| `version.json` | Versione attuale |
| `CHANGELOG.md` | Registro delle modifiche |

## Informazioni sulle versioni

La versione viene pubblicata in `version.json` e il registro delle modifiche è posto in `CHANGELOG.md`.

Il trattamento degli aggiornamenti viene deciso una sola volta nelle impostazioni iniziali. Se è stato deciso che va bene in automatico, gli aggiornamenti successivi verranno applicati senza chiedere e comunicati ogni volta al termine. In caso contrario, quando esiste una nuova versione, il Muse che lo ha installato la proporrà all'utente e la applicherà dopo aver ottenuto l'approvazione. In caso di aggiornamento, si legge il documento di aggiornamento per quella versione (`docs/updates/`) e si procede fino a confrontare e correggere la schermata con la specifica e le schermate di riferimento.

## Gestione

Gestione: moonstone (gestione personale)
