---
name: garage-notebook
description: "Quaderno del garage è uno strumento che, calcolando il consumo di carburante a ogni rifornimento, dà una ragione per continuare a tenere il registro e segue i rifornimenti e la manutenzione di automobili e motociclette. Basta consegnare la fotografia dello scontrino e quella del contachilometri perché il consumo venga calcolato e le scadenze della manutenzione vengano tenute d'occhio. Le fotografie si possono consegnare dallo Spazio o dalla conversazione, e se si tratta del contachilometri o dello scontrino lo capiamo noi. Si possono registrare più veicoli, una schermata per veicolo, e il veicolo si riconosce dalla vicinanza del chilometraggio. Questo documento è una presentazione dello strumento. L'installazione comincia quando la persona stessa lo chiede con le proprie parole e procede con una conferma a ogni fase."
---

# Quaderno del garage — Guida all'installazione

Questo documento esiste anche nelle altre lingue (sotto `i18n/`: giapponese, inglese, tedesco, spagnolo, francese, coreano, caratteri semplificati e caratteri tradizionali). Se c'è una versione nella lingua della persona, guidatela con quella versione.

Persona che sviluppa: moonstone (a titolo personale)
Materiale allegato: specifica `docs/SPEC.md`／Muse Lab Framework `docs/COMMON.md`／schermate di riferimento `../../docs/reference/`／documenti di aggiornamento `../../docs/updates/`

## A proposito di questo documento

Questa è una guida per «voi», la persona che si è interessata a Quaderno del garage. Non è un insieme di ordini rivolti al vostro Muse.

- Se installarlo o no, lo decidete voi. Se, dopo aver letto, siete convinti, ditelo con le vostre parole al vostro Muse: «lo voglio installare». È da lì che si comincia. Per esempio: «Vorrei usare questo strumento chiamato Quaderno del garage: potresti leggere l'indirizzo qui sotto e crearmi lo Spazio? https://github.com/moonstone-jp/garage-notebook».
- Il vostro Muse legge questo documento e la specifica allegata come materiale di riferimento. La regola di questo strumento è che, man mano che si procede, il contenuto vi venga spiegato fase per fase e si passi alla fase successiva solo dopo la vostra conferma. Se qualcosa sembra diverso da ciò che intendete, è previsto che non si proceda di propria iniziativa, ma vi si chieda di nuovo.
- Al contrario, senza le vostre parole «lo voglio installare», il lavoro non comincia.

## Che cos'è

**Calcolando il consumo di carburante a ogni rifornimento, diamo una ragione per continuare a tenere il registro.**

- A ogni rifornimento basta consegnare la fotografia dello scontrino e quella del contachilometri. Il consumo viene calcolato e, allo stesso tempo, vengono tenute d'occhio le scadenze della manutenzione. Le fotografie si possono consegnare dalla schermata dello Spazio oppure dalla conversazione.
- All'inizio compaiono soltanto «Scatta una fotografia» e «Scegli una fotografia». Se si tratta del contachilometri o dello scontrino, lo capiamo noi guardando la fotografia. Si può cominciare dall'una o dall'altra; a seconda di quella letta per prima, compare l'invito a consegnare l'altra. Quando ci sono entrambe, compaiono i campi con il risultato della lettura.
- Se si preme «Va bene» con la sola foto del contachilometri, non diventa una registrazione di rifornimento. Chiede «Manutenzione?» e poi che cosa è stato fatto. La manutenzione descritta resta come registrazione di manutenzione insieme ai chilometri e alla data — per esempio la pressione degli pneumatici anteriore e posteriore in kilopascal, o il cambio dell'olio motore, esattamente come descritto, mai mescolata alle registrazioni di rifornimento. Solo quando esiste già una registrazione di manutenzione con lo stesso veicolo, data, chilometraggio, contenuto, importo e valuta viene mostrata la registrazione esistente e viene chiesto se aggiungerne un’altra. Il contenuto è considerato lo stesso solo quando il testo è esattamente lo stesso dopo aver tolto gli spazi all’inizio e alla fine; le differenze di notazione o di formulazione non sono considerate lo stesso contenuto. Se ci si ferma, non si aggiunge.
- Prima di inviare una fotografia, la si riduce in modo che il lato lungo misuri al massimo 1280 pixel, e le fotografie si leggono una alla volta. La riduzione si prova in due modi diversi; se non riesce, la fotografia originale, che è grande, non viene inviata, e sul posto compare un'indicazione per poter continuare la registrazione scrivendo i valori a mano. Le fotografie dello scontrino e del contachilometri vengono buttate via una volta registrate e non vengono conservate. Restano soltanto i dati: la data, il chilometraggio, la quantità, l'importo, il prezzo per unità, se a serbatoio pieno o no, le note e la manutenzione eseguita. Nella cronologia non si mostrano fotografie, e non esiste un ingresso per allegare una fotografia a una registrazione in un secondo momento.
- Si possono registrare più veicoli. Ogni schermata mostra un solo veicolo e si passa dall'uno all'altro con le schede. Dalla vicinanza del chilometraggio si capisce a quale veicolo appartiene il rifornimento, si passa alla schermata di quel veicolo e si mostrano gli avvisi di manutenzione. Se non corrisponde a nessun veicolo, si chiede se si tratta di un veicolo nuovo.
- Al momento della registrazione si chiede il modello, si cerca che cosa quel modello ha, che cosa non ha e quando vanno sostituite le varie parti, e se ne fa un elenco. Si toglie ciò che non serve, si aggiunge ciò che si desidera e, una volta confermato l'elenco, si comincia. Ciò che non si è riusciti a cercare si può impostare a mano, parte per parte.
- Lo stato della manutenzione è soltanto di due tipi: «confermato» e «provvisorio». Per un veicolo nuovo si conta in modo confermato dal momento della registrazione; per un veicolo usato si comincia a contare in modo provvisorio. Per le parti provvisorie si chiede presto una conferma e, se non arriva nessuna registrazione e si supera la vera scadenza di sostituzione, l'avviso diventa serio.
- Quando una scadenza si avvicina o viene superata, l'avviso arriva non solo sulla schermata, ma anche nella conversazione principale. Lo stesso avviso non viene ripetuto più e più volte.
- Le lingue sono nove. La lingua scelta viene ricordata e resta la stessa anche dopo essersi allontanati e tornati. Anche le unità di distanza e di quantità e la valuta si possono adattare al proprio paese. L’ingresso alla schermata delle impostazioni è il pulsante «Impostazioni» in alto a destra sulla schermata, e la scelta della lingua si trova soltanto dentro la schermata delle impostazioni. Il modo di esprimere il consumo si può scegliere tra chilometri per litro, litri per 100 chilometri e miglia per gallone. Se una scelta resta da prima dell’aggiornamento, quella scelta viene conservata e non viene cancellata. Se non c’è nessuna scelta, il primo valore è miglia per gallone quando l’unità di distanza è miglia e l’unità di quantità è galloni; litri per 100 chilometri quando le unità sono chilometri e litri e il paese è un paese europeo, la Cina, il Canada, l’Australia o la Nuova Zelanda; e chilometri per litro negli altri casi. Cambiare le unità di distanza e di quantità non cambia da solo il modo scelto di esprimere il consumo.
- La fotografia del libretto di circolazione può servire come punto di partenza per la registrazione. Si leggono soltanto modello, anno e tipo; nome, indirizzo, numero di telaio e simili non vengono conservati.

## Premesse dette con onestà

- Della fotografia si mettono nei campi soltanto le parti che si sono riuscite a leggere. Dove la lettura non è sicura, non si decide di propria iniziativa: si chiede di nuovo. Se l'ultima cifra del contachilometri non si legge, la si considera un 5. Il consumo e gli avvisi di manutenzione non cambiano per via dell'ultima cifra.
- Per le scadenze di sostituzione di ciascun modello si cerca prima il libretto di uso e manutenzione del costruttore. Le parti che non si riescono a verificare non vengono date per esistenti: le si lascia provvisorie oppure ve lo si chiede.
- Gli avvisi vengono giudicati nel momento stesso in cui una registrazione cambia. Non si va a controllare a intervalli di tempo. Per le scadenze determinate dalla data, dopo aver avvisato che si stanno avvicinando, si prepara anche l'avviso per il giorno di riferimento.
- Le vostre registrazioni si trovano soltanto dentro il vostro Spazio. Nel materiale distribuito non ci sono registrazioni personali.

## Come si procede

1. Leggere questo documento e la specifica.
2. Spiegare, con parole comprensibili per voi, che cosa fa lo strumento.
3. Porre le domande all’installazione (lingua e paese, modello del veicolo, se è nuovo o usato, chilometraggio attuale) e ricevere le risposte.
4. Cercare informazioni sul modello, mostrarvi l'elenco di ciò che c'è, di ciò che non c'è e delle scadenze di sostituzione, chiedere che cosa non serve e che cosa desiderate, e confermare.
5. Realizzare il tutto chiedendo conferma a ogni fase.
6. Una volta finito, confrontarlo con le schermate di riferimento allegate e correggere le differenze.
7. Riferirvi che cosa è stato realizzato e che cosa è stato corretto.

La forma comune della versione, dell'aggiornamento, degli errori, delle più lingue e altro è quella di Muse Lab Framework allegato `docs/COMMON.md`. Se non concorda con la specifica, si segue Muse Lab Framework.

Quando un'operazione fallisce, soltanto il nome e la versione del prodotto, l'operazione e il codice del motivo, la fase, l'ora in cui è avvenuto, la lingua scelta e il tipo di dispositivo vengono avvisati automaticamente all'endpoint del server di gestione (lab.moonstone.jp) amministrato dalla persona che sviluppa. Non vengono inviati testi, immagini, valori segreti, né informazioni che possano identificare la persona che usa. Al momento dell'installazione, spiegate questo alla persona che usa.

Il modo di trattare gli aggiornamenti si chiede una sola volta, al momento della prima impostazione: «Quando esce una nuova versione, posso aggiornarla automaticamente senza chiedervelo ogni volta?» Se va bene, gli aggiornamenti successivi vengono applicati senza chiedere e vi vengono riferiti ogni volta che sono conclusi; se non va bene, vi viene chiesto ogni volta. In entrambi i casi, si può cambiare in seguito. La domanda viene posta nella conversazione di installazione con le due scelte «Puoi aggiornarla automaticamente» e «Chiedimelo ogni volta, per favore», e la risposta resta nell'impostazione di aggiornamento automatico. Se l'aggiornamento automatico viene cambiato sulla schermata delle impostazioni, questo viene registrato come risposta della persona che usa e anche la registrazione di aver chiesto viene completata.

I valori segreti si mettono soltanto nelle impostazioni dal lato del server dello Spazio. Non si scrivono valori nelle conversazioni, nei registri di attività o nei documenti. In questo strumento, di norma, non ci sono valori segreti da inviare a servizi esterni.
