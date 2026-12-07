# Assistente all'esposizione — Specifica di implementazione (versione 1.0.2)

Questa è una specifica che descrive, nella loro forma finale, i requisiti che lo strumento chiamato Assistente all'esposizione deve soddisfare. Non è un manuale di procedura su come realizzarlo. Il metodo di implementazione viene deciso dal Muse che lo realizza, con la propria modalità, consultandosi con il proprio utente. Se si desidera una forma diversa dai requisiti, occorre prima consultarsi con l'utente.

La guida di ingresso è `SKILL.md` incluso, il testo principale dell'aiuto per produttore è in `docs/help/`, e la risposta corretta per l'aspetto delle schermate è in `docs/reference/`.

(Nota: il nome di distribuzione di questo strumento è «Assistente all'esposizione». Il nome dell'applicazione personale dell'autore del progetto non compare né sulle schermate né nei testi. Il proprietario può in seguito assegnare alla propria schermata il nome che preferisce.)

## Posizionamento di questo strumento

- **In primo piano c'è l'«esposizione».** Il ruolo principale è fornire valori indicativi di apertura / tempo di scatto / sensibilità ISO, e tra i valori proposti i 3 valori dell'esposizione sono i più grandi e compaiono per primi.
- **La regolazione del colore è un «tocco».** La temperatura colore e la correzione del colore compaiono dietro l'esposizione, come tocco espressivo. Nel nome dello strumento e nelle intestazioni delle schermate non viene messo in evidenza il nome della funzione di regolazione del colore.
- L'oggetto è tutto ciò che si vuole «riprodurre in bianco» (abiti da sposa, paesaggi innevati, prodotti bianchi, pareti ed edifici bianchi, ecc.). Non viene realizzato in funzione di un soggetto specifico, di una persona specifica o di un modello specifico.
- La schermata è un'applicazione Web che si apre nel browser dello smartphone del proprietario e viene creata come spazio di Muse. Non assume la forma di installazione di un'altra applicazione.
- Non esiste una funzione di controllo remoto del corpo della fotocamera. Ciò che questo strumento fornisce arriva fino ai «valori indicativi di impostazione», e le impostazioni effettive vengono effettuate dal proprietario sulla propria fotocamera.
- La misurazione si svolge interamente sul dispositivo e le immagini non vengono inviate all'esterno.

## Presupposti onesti (idea da mostrare anche sulla schermata)

- Sull'immagine della fotocamera dello smartphone è già applicato il bilanciamento automatico del bianco del lato smartphone. Per questo motivo, non è possibile misurare direttamente dall'immagine la temperatura colore assoluta della sorgente luminosa.
- La misurazione di questo strumento è un metodo di correzione relativa. Misura quanto il «punto che dovrebbe essere bianco» all'interno della schermata appare attualmente spostato verso il giallo / blu e il verde / magenta, e propone, come valore da impostare sulla fotocamera, un valore nella direzione che annulla tale deviazione.
- I valori proposti non sono una misurazione assoluta, ma un «punto di partenza per l'affinamento». Questo presupposto viene comunicato all'utente nella sezione «Avvertenza onesta» dell'aiuto operativo e in 1 riga alla fine del pannello dei valori proposti.

## Struttura delle schermate

### Forma complessiva

- Nella parte superiore della schermata non compaiono né titolo né testo esplicativo (il nome compare sul lato della struttura della schermata). Il primo elemento è la fila delle schede.
- Le schede sono 5: **Misurazione dal vivo / Misurazione da foto / Registrazioni e apprendimento / Impostazioni / Aiuto operativo**.
- I pulsanti delle 5 schede sono uniformati in giallo. La scheda selezionata è in giallo intenso + grassetto + contorno interno scuro, le schede non selezionate sono in una tonalità più chiara dello stesso giallo.
- Nella parte inferiore della schermata viene garantito un margine che non si sovrappone alla navigazione di sistema dello smartphone (il maggiore tra il margine inferiore dell'area sicura e 2.5rem).
- **Sulle schermate di misurazione (Misurazione dal vivo / Misurazione da foto) non compaiono testi esplicativi.** Le indicazioni sono affidate ai nomi dei pulsanti e alle etichette di lettura associate ai pulsanti. I testi esplicativi sono raccolti in «Aiuto operativo». Le uniche eccezioni sono gli avvisi necessari per invitare a un'azione (avvertenza quando l'affidabilità della lettura è bassa) e le brevi note associate ai valori proposti.
- Le registrazioni e le impostazioni vengono salvate in una posizione lato server della schermata (spazio) stessa. Non è una realizzazione che si affida solo all'archiviazione locale del browser, e chiudendo e riaprendo restano registrazioni, impostazioni e apprendimento.

### Domanda sulla fotocamera al primo avvio

- Al primo avvio, quando le impostazioni non sono ancora state salvate, prima della schermata principale compare una schermata che chiede informazioni sulla fotocamera. Non compare per chi ha già salvato le impostazioni. Anche quando viene scelto «Altro / Generico», viene trattato come già risposto.
- Struttura: intestazione «Dicci quale fotocamera usi» / 1 riga di spiegazione (in base al produttore scelto, cambiano il modo di mostrare i valori proposti e la terminologia dell'aiuto. Può essere modificato in seguito dalla schermata delle impostazioni) / pulsanti dei produttori (8 disposti in 2 colonne) / campo di inserimento del nome del modello (facoltativo) / pulsante «Inizia con questa fotocamera».
- Questa schermata compare prima dell'impostazione della lingua, pertanto viene visualizzata in giapponese.
- La schermata di riferimento è `docs/reference/onboarding.jpg`.

### Misurazione dal vivo

- Prima dell'avvio: l'area dell'immagine ha uno sfondo scuro e compaiono solo 1 frase «Tocca il punto che vuoi usare come riferimento per il bianco.» e il pulsante «Avvia la fotocamera». L'elemento video resta nascosto finché il video non inizia a scorrere (perché, se si mostra un elemento video vuoto, si verifica l'incidente per cui il simbolo di riproduzione standard del browser viene visualizzato allungato).
- Durante il funzionamento: toccando l'immagine, quel punto viene misurato. Sul punto toccato compare un indicatore circolare. Durante il funzionamento, la misurazione viene ripetuta circa ogni 350 millisecondi e i valori proposti vengono aggiornati ogni volta. La posizione iniziale del punto di misurazione è al centro della schermata, leggermente in alto.
- **Il pulsante di arresto compare sovrapposto in alto a destra sull'immagine.** Se compare all'estremità inferiore della schermata, si sovrappone alla navigazione di sistema di Android (pulsante di visualizzazione delle attività) e non può essere premuto.
- Fila di anteprima e scatto simultaneo: sotto l'immagine, il pulsante «Tieni premuto per l'anteprima» e, alla sua destra, un pulsante di scatto rotondo (diametro 48 pixel) sono allineati nella stessa fila.
  - Anteprima con pressione prolungata: solo mentre viene premuto, l'aspetto dopo la correzione viene visualizzato sovrapposto all'immagine e viene aggiunto il badge del valore in kelvin attualmente proposto. L'orientamento del colore dell'anteprima si orienta anche nella direzione della modalità di espressione selezionata (se toni caldi, più caldo; se toni freddi, più freddo). Non assume una forma che ignora la modalità e orienta sempre verso il bianco. Il calcolo dettagliato si trova in «Calcolo dell'anteprima».
  - Scatto simultaneo: premendo il pulsante di scatto, l'immagine di quell'istante viene acquisita in 2 versioni. Una così com'è, senza correzione, e una a cui è stata applicata la stessa correzione dell'anteprima. Quando non è ancora stata effettuata alcuna misurazione, il pulsante non può essere premuto e il motivo viene mostrato sotto il pulsante. Le 2 immagini acquisite vengono visualizzate affiancate orizzontalmente, ciascuna può essere salvata sul dispositivo ed esiste anche un pulsante per eliminarle insieme. Le intestazioni sono «Senza correzione» e «Con correzione (valore in kelvin)». L'elaborazione di acquisizione ha come limiti una larghezza massima di 1280 pixel e una qualità JPEG di 0.85. I dettagli si trovano in «Scatto simultaneo».
- La schermata di riferimento è `docs/reference/live.jpg` (stato prima dell'avvio).

### Misurazione da foto

- Il testo dell'area di selezione del file è «Scegli una foto».
- La foto viene visualizzata e il punto toccato viene misurato con lo stesso metodo della misurazione dal vivo. I valori proposti compaiono nel pannello comune con la misurazione dal vivo (descritto di seguito). Anche l'anteprima con pressione prolungata funziona allo stesso modo sulla foto. Lo scatto simultaneo è una funzione solo della misurazione dal vivo.
- La schermata di riferimento è `docs/reference/photo.jpg`.

### Pannello dei valori proposti (comune a misurazione dal vivo e misurazione da foto)

Già prima della misurazione viene visualizzato solo il selettore della modalità di espressione (quando non c'è alcuna misurazione, viene aggiunta una scheda «Nessuna misurazione ancora»). Dopo la misurazione, i valori compaiono nel seguente ordine.

1. **Orientamento del colore (modalità di espressione)**: intestazione «Orientamento del colore (modalità di espressione)» e 3 pulsanti «Bianco come bianco / Toni caldi / Toni freddi». Cambiando, i valori proposti vengono ricalcolati dalla stessa misurazione.
2. **Indicazione dell'esposizione (per la ripresa manuale)**: i 3 valori di apertura (valore F) / tempo di scatto / sensibilità ISO compaiono in caratteri grandi. Viene aggiunta una nota sulla composizione. Anche la luminosità della scena (valore di misurazione EV) compare in piccolo.
3. **Grado di sfocato dello sfondo**: selettore a 5 livelli (Mostra fino allo sfondo / Chiudi leggermente / Standard / Rendi efficace lo sfocato / Sfoca al massimo). Il valore iniziale viene determinato dalla preferenza per lo sfocato nelle impostazioni. Modificandolo, l'apertura dell'esposizione si adegua di conseguenza.
4. **Indicazione del colore**: il valore in kelvin compare in caratteri grandi (l'etichetta è la denominazione della temperatura colore del produttore). Viene aggiunta un'indicazione a parole dell'ambito luminoso (ad esempio: vicino alla luce diurna, ambito da cielo coperto a ombra). Compaiono una barra della deviazione blu ⇔ giallo e 1 frase che esprime a parole la deviazione del punto di misurazione. Quando esiste una tendenza al verde o al magenta, anche tale circostanza è inclusa in 1 frase. Quando l'affidabilità della lettura è bassa (affidabilità inferiore a 0.35, descritta di seguito), compare un avviso che invita a toccare di nuovo una parte bianca di luminosità tranquilla. Quando è attiva una correzione dovuta all'apprendimento, compare 1 riga in tal senso.
5. **Correzione del colore e resa dell'immagine**: la correzione su 2 assi compare con la denominazione e la notazione del produttore (ad esempio: B4 / G6). Accanto alla correzione c'è un pulsante «Vedi come impostarla sulla fotocamera», che permette di spostarsi all'aiuto operativo. L'indicazione per la resa dell'immagine compare con il nome della funzione di resa dell'immagine del produttore. Viene aggiunta anche 1 frase con il motivo della resa dell'immagine. Quando è necessaria una conversione per produttore, la nota di conversione compare vicino a questo punto (vedi «Notazioni e conversioni per produttore»).
6. **Pulsante di registrazione**: «Quando hai affinato e ti piace, inserisci le impostazioni». Premendolo, si apre l'area di inserimento della registrazione (descritta di seguito).
7. Sotto il pannello compare, in 1 sola riga, l'avvertenza onesta: «I valori proposti sono indicativi. Alla fine, rifinisci con il display posteriore e con i tuoi occhi.»

## Calcolo della misurazione

La misurazione è un calcolo deterministico che si svolge interamente sul dispositivo. Gli ingressi sono i pixel di un'area circolare centrata sul punto toccato (il raggio è il 9% del lato corto dell'immagine) e la luminosità media dell'intera schermata. Nella misurazione dal vivo, l'immagine viene ridotta a una larghezza massima di 480 pixel per la misurazione. Nella misurazione da foto, la foto viene ridotta a una larghezza massima di 1280 pixel per la misurazione.

### Deviazione del colore

- I valori sRGB dei pixel vengono convertiti in RGB lineare: `lineare = s/12.92 (quando s ≦ 0.04045)`, altrimenti `lineare = ((s + 0.055) / 1.055) ^ 2.4`. Qui `s` è un valore normalizzato tra 0 e 1.
- Siano lr / lg / lb il colore medio (RGB lineare) dell'area di misurazione (ciascuna componente viene limitata a un minimo di 0.0008).
- Deviazione in direzione del giallo: `warmBias = clamp(log2(lr / lb) × 0.55, -1, 1)`. Il + è il giallo.
- Deviazione in direzione del verde: `greenBias = clamp(log2(lg / √(lr × lb)) × 0.9, -1, 1)`. Il + è il verde, il − è il magenta.
- Luminosità del punto di misurazione: `pointLuma = clamp((0.2126×lr + 0.7152×lg + 0.0722×lb) ^ 0.45, 0, 1)`. Viene usata per determinare l'indicazione per la resa dell'immagine.

### Valore in kelvin

- Il riferimento è 5200K (equivalente al preset luce diurna). Più il punto di misurazione tende al giallo, più il valore in kelvin proposto scende; più tende al blu, più sale.
- Valore in kelvin della misurazione stessa (senza apprendimento né modalità): `rawKelvin = clamp(arrotondato a unità di 100 (5200 − warmBias × 4200), 2500, 10000)`.
- Valore in kelvin proposto: `kelvin = clamp(arrotondato a unità di 100 (5200 − warmBias × 4200 + correzione in kelvin dell'apprendimento + ampiezza di orientamento della modalità di espressione), 2500, 10000)`.
- L'indicazione a parole del valore in kelvin viene mostrata nelle seguenti fasce.
  - Fino a 2800: ambito di luce calda profonda di candela e lampada a incandescenza
  - Fino a 3300: luce calda vicino al tungsteno (3200K)
  - Fino a 4200: ambito di luce interna di lampada fluorescente e LED
  - Fino a 4900: luce vicina al mattino e alla sera con cielo nuvoloso
  - Fino a 5600: vicino alla luce diurna (5200K) e alla luce solare (5500K)
  - Fino a 6800: ambito da cielo coperto (6000K) a ombra (7000K)
  - Oltre: ambito di luce fredda tendente all'ombra e al cielo azzurro

### Correzione del colore (2 assi)

- Primo asse (blu ⇔ ambra, il + è il lato B): `shiftBA = clamp(arrotondato (warmBias × 4) + correzione del primo asse dell'apprendimento, -9, 9)`.
- Secondo asse (verde ⇔ magenta, il + è il lato G): `shiftMG = clamp(arrotondato (−greenBias × 26 × 0.35) + correzione del secondo asse dell'apprendimento, -9, 9)`. In una misurazione tendente al verde compare verso il lato M, in una misurazione tendente al magenta compare verso il lato G.
- Distinzione delle frasi sulla deviazione: quando `|warmBias| < 0.08` è 1 frase di assenza di deviazione, quando `warmBias > 0` è 1 frase sul giallo, quando `warmBias < 0` è 1 frase sul blu. Quando `|greenBias| ≧ 0.12`, alla stessa 1 frase si aggiunge l'indicazione della tendenza al verde / al magenta.

### Luminosità (EV) e affidabilità

- La luminosità media dell'intera schermata viene ottenuta campionando grossolanamente l'intera immagine (passo = lato corto ÷ 60) e facendo la media della luminanza dell'RGB lineare `0.2126×lr + 0.7152×lg + 0.0722×lb`.
- `EV100 = clamp(9 + log2(max(luminosità media, 0.004) / 0.35), 1, 16)`. È una conversione in cui una luminosità media intorno a 0.35 corrisponde a EV 9 e, poiché l'immagine dello smartphone ha un'esposizione normalizzata, non è un EV assoluto ma un valore indicativo.
- L'affidabilità è la proporzione di «pixel utilizzabili» all'interno dell'area di misurazione. Un pixel utilizzabile è un pixel il cui canale massimo è inferiore a 254 e il cui canale minimo è superiore a 6 (scende quando ci sono molte alte luci bruciate e ombre chiuse). Quando l'affidabilità è inferiore a 0.35, nel pannello dei valori proposti compare un avviso che invita a toccare di nuovo.

## Composizione dell'esposizione

L'apertura viene determinata dal grado di sfocato, il tempo di scatto e la sensibilità ISO vengono determinati dalla luminosità della scena (EV100) e dall'approccio al rumore.

### Apertura (corrispondenza con il grado di sfocato)

| Grado di sfocato | Apertura obiettivo |
|---|---|
| Mostra fino allo sfondo | F11 |
| Chiudi leggermente | F8 |
| Standard | F5.6 |
| Rendi efficace lo sfocato | F2.8 |
| Sfoca al massimo | F1.8 |

I passi di apertura selezionabili nell'inserimento di una registrazione sono F1.4 / 1.8 / 2.0 / 2.8 / 3.5 / 4.0 / 5.6 / 8 / 11 / 16 / 22.

### Tempo di scatto e ISO

- Quando l'approccio al rumore è «Aumentare attivamente la ISO presupponendo una riduzione del rumore in fase di sviluppo»: il tempo di scatto di riferimento è 1/125 e il limite superiore della ISO è 32000.
- Quando è «Contenimento del rumore (ISO contenuta)»: il tempo di scatto di riferimento è 1/60 e il limite superiore della ISO è 6400.
- La composizione avviene nel seguente ordine. Siano `EV necessario = log2(apertura² / tempo di scatto di riferimento)` e `numero di stop di aumento della sensibilità = EV necessario − EV100`.
  1. Quando il numero di stop di aumento della sensibilità è 0 o inferiore (la luce è sufficiente): la ISO resta a 100 e il tempo di scatto è il passo standard più vicino a `apertura² / 2^EV100`. La nota ha il senso di: «La luce è sufficiente. Con la ISO al minimo di 100, le gradazioni del bianco restano conservate nel modo più pulito.»
  2. Quando la ISO necessaria (`100 × 2^numero di stop di aumento della sensibilità`) è pari o inferiore al limite superiore: il tempo di scatto viene fissato al tempo di scatto di riferimento e la ISO viene arrotondata per eccesso al primo passo standard che supera il valore necessario. La nota, in modalità attiva, ha il senso di: «Il tempo di scatto è fissato al limite del mosso e la luce mancante è stata ottenuta con la ISO. È una composizione che presuppone che il rumore possa essere elaborato in fase di sviluppo.»; in modalità contenuta, ha il senso di: «Il tempo di scatto è stato abbassato fino al (riferimento) per contenere la ISO. Abbassandolo ulteriormente si rischia facilmente il mosso, quindi la ISO è stata aumentata solo della parte mancante.»
  3. Quando anche con il limite superiore della ISO non basta: la ISO viene posta al limite superiore e il tempo di scatto viene abbassato fino al passo standard più vicino a `apertura² / (2^EV100 × (limite superiore / 100))`. La nota ha il senso di: «La ISO è stata aumentata fino al limite superiore. Il tempo di scatto è stato abbassato solo della parte ancora mancante. Attenzione al mosso; con un treppiede si è più tranquilli.»
- I passi standard della ISO sono 100 / 125 / 160 / 200 / 250 / 320 / 400 / 500 / 640 / 800 / 1000 / 1250 / 1600 / 2000 / 2500 / 3200 / 4000 / 5000 / 6400 / 8000 / 10000 / 12800 / 16000 / 20000 / 25600 / 32000.
- I passi standard del tempo di scatto sono i passi comuni da 1/8000 a 30 secondi (notazione frazionaria come 1/125, 1/60, e notazione in secondi per 1 secondo e oltre). «Più vicino» è il passo con la differenza logaritmica (log2) minima.

### Indicazione per la resa dell'immagine (concetto)

La resa dell'immagine proposta viene prima determinata come concetto e poi convertita nel nome del produttore tramite la corrispondenza in «Notazioni e conversioni per produttore».

- Quando la luminosità del punto di misurazione (pointLuma) è superiore a 0.82: tipo fedele. Il motivo ha il senso di: «È una scena in cui il punto di misurazione è molto luminoso. Per contenere le alte luci bruciate e conservare la texture del bianco, il tipo fedele è sicuro.»
- Quando EV100 è inferiore a 6.5: tipo neutro. Il motivo ha il senso di: «In una scena scura, aumentando troppo il contrasto il bianco si chiude. Con il tipo neutro si conservano le gradazioni e la rifinitura avviene in fase di sviluppo.»
- Altrimenti: tipo standard. Il motivo ha il senso di: «In caso di dubbio, il tipo standard. Si ottiene un equilibrio tra la brillantezza del bianco e la compattezza complessiva.»

## Calcolo dell'anteprima

- L'anteprima è una visualizzazione che applica all'intera immagine i guadagni di canale che fanno apparire il punto di misurazione come bianco / grigio neutro. I guadagni vengono fissati con la misurazione al momento dell'inizio dell'anteprima e, mentre si tiene premuto, l'immagine non oscilla con gli aggiornamenti della misurazione. Il ridisegno viene contenuto a circa 11 fotogrammi al secondo e l'elaborazione avviene fino a una larghezza di 480 pixel.
- Calcolo dei guadagni (siano lr / lg / lb il colore medio lineare RGB del punto di misurazione e avg la loro media):
  - Guadagni grezzi: `rawR = avg / lr`, `rawG = avg / lg`, `rawB = avg / lb`. Vengono normalizzati sul verde (ciascun guadagno viene diviso per rawG).
  - Aggiunta della correzione del colore: `ba = shiftBA × 0.022`, `mg = shiftMG × 0.02`. Orientamento della modalità di espressione: `tint = ampiezza di orientamento della modalità × 0.00012`.
  - `r = clamp(rawR × (1 − ba × 0.6) × (1 + tint), 0.55, 1.9)`
  - `g = clamp(rawG × (1 + mg), 0.55, 1.9)`
  - `b = clamp(rawB × (1 + ba) × (1 − tint), 0.55, 1.9)`
- Guadagni estremi causano clipping e rottura del colore, pertanto vengono contenuti tra 0.55 e 1.9.

## Scatto simultaneo

- Lo scatto simultaneo è una funzione della misurazione dal vivo. Dal fotogramma video di quell'istante vengono acquisite 2 immagini: una senza correzione e una corretta con gli stessi guadagni dell'anteprima (fino a una larghezza di 1280 pixel, qualità JPEG 0.85).
- Le 2 immagini vengono visualizzate affiancate orizzontalmente sul posto e ciascuna può essere salvata sul dispositivo. La coppia resta solo all'interno della schermata finché non viene allegata e salvata in una registrazione; quando viene allegata e salvata, viene consumata (scompare dalla schermata).
- Le 2 immagini allegate a una registrazione vengono salvate lato server insieme alla registrazione e vengono visualizzate affiancate anche nell'elenco delle registrazioni. All'immagine con correzione viene aggiunta, a ogni visualizzazione, l'avvertenza «Approssimazione del lato smartphone». Quando una registrazione viene eliminata, anche le immagini allegate vengono eliminate insieme.

## Modalità di espressione (orientamento del colore)

- Tutte e 3 le modalità di espressione sono sempre attive e all'inizio è «Bianco come bianco». Il selettore della modalità viene visualizzato già prima della misurazione.
- Le ampiezze di orientamento standard sono: Bianco come bianco = 0K, Toni caldi = +400K, Toni freddi = −400K. L'ampiezza di orientamento si aggiunge al valore in kelvin proposto e viene riflessa nella stessa direzione anche nell'orientamento del colore dell'anteprima.
- L'ampiezza di orientamento viene regolata dall'apprendimento (vedi «Calcolo dell'apprendimento»). Quando l'apprendimento è attivo, viene usata l'ampiezza di orientamento regolata.

## Notazioni e conversioni per produttore

I valori proposti stessi (kelvin, correzione su 2 assi, esposizione) sono comuni a tutti i produttori. Ciò che differisce è solo «come quel valore viene chiamato sul lato fotocamera e dove viene impostato». Finché non è selezionato un produttore (Altro / Generico), i valori compaiono con termini generici (temperatura colore, correzione della tonalità) e le denominazioni di un produttore specifico non vengono affermate.

| Produttore | Denominazione della temperatura colore | Denominazione della correzione | Denominazione della resa dell'immagine | Nomi della resa dell'immagine (tipo fedele / tipo neutro / tipo standard) |
|---|---|---|---|---|
| Canon | Bilanciamento del bianco (specifica K) | Spostamento WB | Stile foto | Impostazione fedele / Neutra / Standard |
| Nikon | Bilanciamento del bianco (specifica della temperatura colore) | Regolazione fine del bilanciamento del bianco | Picture Control | Flat / Neutro / Standard |
| Sony | Bilanciamento del bianco (specifica della temperatura colore) | Correzione della tonalità | Aspetto creativo | FL (simile a pellicola) / NT (neutro) / ST (standard) |
| Fujifilm | Bilanciamento del bianco (impostazione della temperatura colore) | Spostamento WB | Simulazione pellicola | ETERNA / Cinema (oppure PRO Neg. Std) / PRO Neg. Std / PROVIA / Standard |
| OM System | Bilanciamento del bianco (CWB) | Correzione del bilanciamento del bianco | Modalità foto | Muted / Natural (finitura debole) / Natural |
| Panasonic | Bilanciamento del bianco (specifica della temperatura colore) | Regolazione fine del bilanciamento del bianco | Stile foto | Flat / Naturale / Standard |
| Leica | Impostazione della temperatura colore | Correzione del colore (nessun inserimento numerico) | Modalità pellicola | Naturale / Naturale / Standard |
| Altro / Generico | Temperatura colore | Correzione della tonalità | Impostazione della resa dell'immagine | Tipo fedele / Tipo neutro (basso contrasto) / Tipo standard |

La visualizzazione della correzione è: per il primo asse, il lato B è positivo (ad esempio: B4), il lato A è negativo (ad esempio: A2); per il secondo asse, il lato G è positivo (ad esempio: G6), il lato M è negativo (ad esempio: M1); quando entrambi sono 0, è «±0».

### Produttori convertibili direttamente

- Canon, Nikon e Panasonic hanno nomi e direzioni degli assi uguali a quelli dei valori proposti dallo strumento e possono essere convertiti direttamente. La temperatura colore di Canon va da 2500 a 10000K, con passi di 100K.
- Le schermate di correzione di Nikon e Panasonic hanno una visualizzazione con G in alto e M in basso, e viene segnalato nell'aiuto che è invertita rispetto alla visualizzazione M/G dello strumento.

### OM System (arrotondamento al limite superiore)

- La denominazione della specifica della temperatura colore è CWB e l'intervallo di impostazione va da 2000 a 14000K. I valori proposti dallo strumento rientrano in questo intervallo.
- La correzione arriva fino a ±7 per ciascun asse. Quando il valore proposto supera ±7, il valore arrotondato (valore contenuto entro ±7) viene indicato accanto al valore proposto nella schermata di misurazione.

### Sony (limite superiore della temperatura colore)

- L'intervallo di impostazione della temperatura colore va da 2500 a 9900K. Quando il valore proposto dallo strumento supera 9900K, nella schermata di misurazione compare un'avvertenza che invita ad adeguarsi a 9900K.
- I passi del valore numerico della correzione (filtro colore) sono più fini del numero di passi dello strumento e, come indicazione, si inserisce innanzitutto lo stesso numero. Il massimo per ciascun asse è 7. Non è confermato se il numero di passi dello strumento e il valore numerico di Sony coincidano completamente quanto a effetto, e tale circostanza è esplicitamente indicata nell'aiuto.

### Fujifilm (conversione in R/B)

- La schermata di correzione ha 2 assi, R (rosso ⇔ ciano) e B (blu ⇔ giallo), diversi dagli assi dei valori proposti dallo strumento (blu ⇔ ambra, magenta ⇔ verde). I valori R / B convertiti vengono indicati accanto ai valori proposti nella schermata di misurazione.
- La conversione è l'idea di ruotare i 2 assi di 45 gradi e trasferirli nelle coordinate R/B. Ponendo quantità B = quantità sul lato B del primo asse, quantità A = quantità sul lato A, quantità G = quantità sul lato G del secondo asse, quantità M = quantità sul lato M:
  - `R = (quantità A − quantità B) + (quantità M − quantità G)`
  - `B = (quantità B − quantità A) + (quantità M − quantità G)`
  - R e B vengono contenuti ciascuno tra −9 e +9.
- Esempi di calcolo:
  - Valore proposto «B4» → R −4, B +4
  - Valore proposto «G6» → R −6, B −6
  - Valore proposto «B4, G6» → R −9 (il calcolo darebbe −10, ma viene contenuto al limite inferiore di −9), B −2
  - Valore proposto «A2, M1» → R +3, B −1
- Per questa conversione, una tabella di conversione ufficiale di Fujifilm non è confermata; viene trattata come indicazione e nell'aiuto è esplicitamente indicato di regolarla osservando il risultato.

### Leica (avvicinamento alla temperatura colore)

- Nei modelli principali non esiste una voce per inserire numericamente la quantità di correzione. La direzione blu ⇔ ambra è la direzione stessa della temperatura colore, quindi ci si avvicina spostando il valore dell'impostazione della temperatura colore. La temperatura colore dopo l'avvicinamento viene indicata accanto al valore proposto nella schermata di misurazione.
- Il calcolo dell'avvicinamento regola in mired, considerando 1 passo = circa 5 mired: `temperatura colore avvicinata = arrotondata a unità di 100 (1,000,000 / (1,000,000 / kelvin proposto + passi del primo asse × 5))`, contenuta nell'intervallo da 2000 a 11500K.
  - Esempio: 5100K, B4 → circa 4600K.
- La direzione magenta ⇔ verde non può essere avvicinata con la temperatura colore. Nella schermata di misurazione e nell'aiuto viene indicato di avvicinare solo la parte avvicinabile con la temperatura colore e di adeguare il resto con regolazioni dopo lo scatto.
- L'intervallo dell'impostazione della temperatura colore va da 2000 a 11500K e i valori proposti dallo strumento rientrano in questo intervallo.

### Gestione dei modelli che non possono specificare direttamente il valore in kelvin

- Non si tracciano distinzioni per singolo modello. La procedura alternativa è uniformata con la formulazione: «Se nel menu è presente [temperatura colore], usala. Se non è presente, segui la procedura preset + correzione». È una forma in cui chi usa lo strumento guarda il menu della propria fotocamera e giudica da sé.
- Lo schema della procedura alternativa è scegliere come base il preset più vicino al valore proposto e avvicinare la differenza restante con la correzione. Le indicazioni sulla temperatura colore dei preset per ciascun produttore si trovano nei testi di aiuto (`docs/help/`).

## Registrazioni e apprendimento

### Inserimento di una registrazione

- L'area di inserimento della registrazione si apre con i valori proposti già inseriti. È una forma in cui il proprietario li modifica con i valori che ha effettivamente adeguato e che gli piacciono, e poi li salva.
- Voci: scena (stringa obbligatoria, ad esempio: edificio bianco di sera) / temperatura colore (valore in kelvin) / sensibilità ISO / primo asse e secondo asse della correzione del colore (con la notazione del produttore, da −9 a +9) / apertura (da scegliere tra i passi dei valori F standard) / tempo di scatto (da scegliere tra i passi standard) / impostazione della resa dell'immagine (da scegliere tra i nomi della resa dell'immagine di quel produttore) / nota (facoltativa).
- Quando esistono le 2 immagini dello scatto simultaneo, compare una casella di controllo «Allega le 2 immagini dello scatto simultaneo a questa registrazione» (lo stato iniziale è sul lato allega). Se si allegano, le 2 immagini vengono salvate insieme alla registrazione.
- Nella registrazione vengono salvati insieme anche valori che non compaiono in superficie: la modalità di espressione di quel momento, il valore in kelvin proposto (inclusi apprendimento e modalità), il valore in kelvin della misurazione stessa (senza apprendimento né modalità). Diventano il materiale per l'apprendimento.

### Elenco delle registrazioni

- Sono ordinate dalla più recente. Per ciascuna registrazione compaiono: nome della scena / data / modalità di espressione / 1 riga dei valori di impostazione (apertura, tempo di scatto, sensibilità ISO, valore in kelvin, correzione su 2 assi, nome della resa dell'immagine) / differenza tra valore proposto e valore adottato (quando esiste un valore in kelvin proposto) / le 2 immagini allegate (affiancate orizzontalmente) / nota / pulsante di eliminazione. Eliminando, anche le immagini allegate vengono eliminate insieme.

### Stato dell'apprendimento

- All'inizio della schermata Registrazioni e apprendimento compare una scheda sullo stato dell'apprendimento. I contenuti sono: numero di registrazioni / numero di registrazioni confrontabili con i valori proposti / abitudine in kelvin (di quanti kelvin rispetto al valore proposto tendi a spostarti per essere soddisfatto) / abitudine della correzione del colore (mediana su 2 assi) / ampiezza di orientamento delle modalità di espressione (toni caldi e toni freddi, con indicazione se regolata dall'apprendimento) / impostazione della resa dell'immagine usata spesso.
- Quando l'apprendimento è disattivato nelle impostazioni, viene esplicitamente indicato che le registrazioni restano, ma le correzioni non vengono riflesse.

### Calcolo dell'apprendimento (lato server, aggregato da tutte le registrazioni salvate)

- Abitudine in kelvin: per le registrazioni «Bianco come bianco», è la mediana di «valore in kelvin adottato − valore in kelvin proposto». Quando non esistono registrazioni «Bianco come bianco», si usa in sostituzione, per tutte le registrazioni, la mediana di «valore in kelvin adottato − (valore in kelvin della misurazione stessa + ampiezza di orientamento standard di quella modalità)». Viene arrotondata a unità di 50 kelvin.
- Abitudine della correzione del colore: è la mediana, così com'è, dei valori di correzione adottati in tutte le registrazioni (separatamente per i 2 assi). Viene aggiunta alla correzione proposta arrotondata a numero intero.
- Ampiezza di orientamento delle modalità di espressione: per ciascuna modalità, la mediana di «valore in kelvin adottato − (valore in kelvin della misurazione stessa + abitudine in kelvin + ampiezza di orientamento standard)» viene aggiunta all'ampiezza di orientamento standard. Viene arrotondata a unità di 50 kelvin e l'ampiezza di orientamento stessa viene contenuta nell'intervallo di ±800 kelvin rispetto al neutro. L'ampiezza di orientamento di «Bianco come bianco» resta 0.
- Resa dell'immagine usata spesso: è l'impostazione della resa dell'immagine scelta più frequentemente nelle registrazioni.
- Solo quando l'apprendimento è attivo, queste correzioni vengono riflesse automaticamente nei valori proposti. Quando l'apprendimento è disattivato, le correzioni sono 0 e per l'ampiezza di orientamento delle modalità vengono usati i valori standard (l'ampiezza di orientamento stessa è efficace anche quando è disattivata).

### Forma dei dati

- Registrazione (per 1 elemento): scena / modalità di espressione / valore in kelvin adottato / 2 assi della correzione / apertura / tempo di scatto / sensibilità ISO / nome della resa dell'immagine / valore in kelvin proposto (può non esserci) / valore in kelvin della misurazione stessa (può non esserci) / posizione delle 2 immagini dello scatto simultaneo (solo per le registrazioni con allegato) / nota / data e ora di registrazione.
- Impostazioni (ne viene conservata 1 sola): produttore / nome del modello / approccio al rumore / preferenza per lo sfocato / presenza o assenza di apprendimento / lingua di visualizzazione / data e ora di aggiornamento. Il fatto che le impostazioni siano salvate o meno diventa il criterio per stabilire se mostrare la domanda al primo avvio.

## Impostazioni

Le voci sono le seguenti 6. Salvando, vengono registrate lato server e restano anche riaprendo.

- Produttore (8 opzioni)
- Nome del modello (facoltativo)
- Approccio al rumore (2 opzioni: aumentare attivamente la ISO presupponendo una riduzione del rumore in fase di sviluppo / contenimento del rumore (ISO contenuta))
- Preferenza per lo sfocato (sfoca intensamente / normale / messa a fuoco su tutto)
- Apprendimento (selettore usa / non usa)
- Lingua di visualizzazione (giapponese / inglese)

Valori iniziali (quando non è ancora stato salvato nulla): il produttore è Altro / Generico, il nome del modello è vuoto, l'approccio al rumore è «Aumentare attivamente la ISO», la preferenza per lo sfocato è «Normale», l'apprendimento è usa, la lingua di visualizzazione è giapponese.

Cambiando produttore, la notazione dei valori proposti e le indicazioni dell'aiuto seguiranno le denominazioni e i menu di quel produttore. Finché è Altro / Generico, vengono scritti con termini generici. La preferenza per lo sfocato corrisponde al valore iniziale del grado di sfocato nel pannello di misurazione (sfoca intensamente → Rendi efficace lo sfocato, normale → Standard, messa a fuoco su tutto → Mostra fino allo sfondo).

## Aiuto operativo

Tutti i testi esplicativi sono raccolti qui. La struttura è la seguente.

- All'inizio compare la descrizione di questo strumento (stesso contenuto della descrizione che era sopra la schermata).
- Seguono le indicazioni sul produttore e sul nome del modello selezionati.
- Scheda «Ordine di inserimento»: 1. Adeguare apertura, tempo di scatto e sensibilità ISO (modalità M) / 2. Adeguare la temperatura colore (denominazione del produttore) / 3. Regolare finemente con la correzione (denominazione del produttore) / 4. Scegliere la resa dell'immagine (denominazione del produttore) / 5. Fare uno scatto di prova, controllare il bianco sul display posteriore e, se piace, registrarlo in questo strumento.
- Testo principale per produttore: come adeguare la temperatura colore / come adeguare la correzione del colore / impostazione della resa dell'immagine / come adeguare l'esposizione / procedura alternativa quando non è possibile la specifica diretta. Il testo principale fa fede ai testi in `docs/help/` e il testo del produttore selezionato viene inserito così com'è (la sezione «Fonti» del testo è una registrazione di verifica e non compare sulla schermata). Quando è Altro / Generico, compare una procedura scritta con terminologia comune a tutti i produttori (esposizione / temperatura colore / con illustrazione dei 2 assi della correzione / resa dell'immagine / procedura alternativa).
- Alla fine compaiono la sezione di spiegazione dell'EV e la sezione dell'avvertenza onesta (presupposto del bilanciamento automatico del bianco del lato smartphone, il fatto che i valori proposti sono un punto di partenza, il fatto che il giudizio finale spetta agli occhi del proprietario).
- Infine, appare una sezione intitolata «Se la fotocamera non si avvia». Il suo testo è il seguente. «Se premi “Avvia fotocamera” e la fotocamera non si avvia, controlla nelle Impostazioni del telefono → App → Muse che la fotocamera sia attivata. Una volta che l'accesso è stato negato, la schermata non può chiedertelo di nuovo, quindi va ripristinato nelle impostazioni. Dopo averla attivata, riapri l'app Muse e riprova. Su Android, seleziona “Consenti solo mentre usi l'app” per il permesso fotocamera.»
- La schermata di riferimento è `docs/reference/help-canon.jpg` (nel caso di Canon).

## Lingua

- La lingua delle schermate è giapponese e inglese. Viene cambiata con la lingua di visualizzazione nelle impostazioni, viene salvata e resta anche riaprendo. Solo la schermata della domanda sulla fotocamera al primo avvio è in giapponese, perché compare prima dell'impostazione della lingua.
- Anche in inglese, le denominazioni dei produttori e i nomi della resa dell'immagine cambiano nelle denominazioni di ciascun produttore. Il testo principale dell'aiuto ha come master il giapponese e, nelle schermate in inglese, per Canon e per il generico compaiono testi di procedura in inglese (la traduzione dei testi degli altri produttori rientra nell'ambito di cui si occupa il Muse che lo realizza, in base alla lingua dell'utente).

## Confronto con le schermate di riferimento

I dettagli dell'aspetto che non possono essere espressi completamente a parole hanno come risposta corretta le schermate di riferimento incluse. Dopo la realizzazione e dopo aver applicato un aggiornamento, esiste come rifinitura una procedura che confronta ciascuna schermata con la schermata di riferimento e corregge eventuali differenze.

| Schermata di riferimento | Schermata |
|---|---|
| reference/onboarding.jpg | Domanda sulla fotocamera al primo avvio |
| reference/live.jpg | Misurazione dal vivo (prima dell'avvio) |
| reference/photo.jpg | Misurazione da foto |
| reference/records.jpg | Registrazioni e apprendimento |
| reference/settings.jpg | Impostazioni |
| reference/help-canon.jpg | Aiuto operativo (Canon) |
