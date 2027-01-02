# Quaderno del garage

Le versioni nelle altre lingue si trovano in `i18n/`: [日本語](../../README.md)／[English](../en/README.md)／[Deutsch](../de/README.md)／[Español](../es/README.md)／[Français](../fr/README.md)／[한국어](../ko/README.md)／[简体字](../zh-Hans/README.md)／[繁體字](../zh-Hant/README.md)

**Calcolando il consumo di carburante a ogni rifornimento, diamo una ragione per continuare a tenere il registro.**

Quaderno del garage è un quaderno che segue i rifornimenti e la manutenzione di automobili e motociclette. A ogni rifornimento basta consegnare la fotografia dello scontrino e quella del contachilometri: il consumo viene calcolato e, allo stesso tempo, vengono tenute d'occhio le scadenze della manutenzione. Le fotografie si possono consegnare dalla schermata dello Spazio oppure dalla conversazione. Se si tratta del contachilometri o dello scontrino, lo capiamo noi guardando la fotografia. Si può cominciare dall'una o dall'altra, senza un ordine obbligato.

Si possono registrare più veicoli. Ogni schermata mostra un solo veicolo e si passa dall'uno all'altro con le schede. Dalla vicinanza del chilometraggio si capisce a quale veicolo appartiene il rifornimento, si passa alla schermata di quel veicolo e si mostrano gli avvisi di manutenzione. Al momento della registrazione si chiede il modello, si cerca che cosa quel modello ha, che cosa non ha e quando vanno sostituite le varie parti, e se ne fa un elenco. Si toglie ciò che non serve, si aggiunge ciò che si desidera e, una volta confermato l'elenco, si comincia.

- Automobili e motociclette si usano nella stessa forma. Anche gli scooter ne fanno parte.
- Lo stato della manutenzione è soltanto di due tipi: «confermato» e «provvisorio». Per un veicolo nuovo si conta in modo confermato dal momento della registrazione; per un veicolo usato si comincia a contare in modo provvisorio. Se, restando provvisorio, si supera la vera scadenza di sostituzione, l'avviso diventa serio.
- Quando una scadenza si avvicina o viene superata, l'avviso arriva non solo sulla schermata, ma anche nella conversazione principale. Lo stesso avviso non viene ripetuto più e più volte.
- Le lingue sono nove: giapponese, inglese, tedesco, spagnolo, francese, italiano, coreano, caratteri semplificati e caratteri tradizionali. La lingua scelta viene ricordata e resta la stessa anche dopo essersi allontanati e tornati. Anche le unità di distanza e di quantità e la valuta si possono adattare al proprio paese. L’ingresso alla schermata delle impostazioni è il pulsante «Impostazioni» in alto a destra sulla schermata, e la scelta della lingua si trova soltanto dentro la schermata delle impostazioni. Il modo di esprimere il consumo si può scegliere tra chilometri per litro, litri per 100 chilometri e miglia per gallone. Se una scelta resta da prima dell’aggiornamento, quella scelta viene conservata e non viene cancellata. Se non c’è nessuna scelta, il primo valore è miglia per gallone quando l’unità di distanza è miglia e l’unità di quantità è galloni; litri per 100 chilometri quando le unità sono chilometri e litri e il paese è un paese europeo, la Cina, il Canada, l’Australia o la Nuova Zelanda; e chilometri per litro negli altri casi. Cambiare le unità di distanza e di quantità non cambia da solo il modo scelto di esprimere il consumo.
- I nomi delle parti sono quelli di uso comune nel proprio paese. In italiano, per esempio: filtro dell'aria, filtro dell'olio, filtro dell'abitacolo, candele di accensione, liquido dei freni, liquido di raffreddamento, batteria, catena, cinghia di trasmissione.
- La fotografia del libretto di circolazione può servire come punto di partenza per la registrazione. Si leggono soltanto modello, anno e tipo; nome, indirizzo, numero di telaio e simili non vengono conservati.
- Le fotografie dello scontrino e del contachilometri vengono lette, registrate e poi buttate via; non vengono conservate. Restano soltanto i dati: la data, il chilometraggio, la quantità, l'importo, il prezzo per unità, se a serbatoio pieno o no, le note e la manutenzione eseguita. Nella cronologia non si mostrano fotografie, e non esiste nemmeno un ingresso per allegare una fotografia a una registrazione in un secondo momento. Prima di inviare una fotografia, la si riduce in modo che il lato lungo misuri al massimo 1280 pixel, e le fotografie si leggono una alla volta. Solo quando esiste già una registrazione di manutenzione con lo stesso veicolo, data, chilometraggio, contenuto, importo e valuta viene mostrata la registrazione esistente e viene chiesto se aggiungerne un’altra. Il contenuto è considerato lo stesso solo quando il testo è esattamente lo stesso dopo aver tolto gli spazi all’inizio e alla fine; le differenze di notazione o di formulazione non sono considerate lo stesso contenuto.

La vostra schermata viene creata come uno Spazio di Muse. È come se nel vostro Muse di sempre si aggiungesse il vostro Quaderno del garage. Non occorre installare un'altra applicazione.

Persona che sviluppa: moonstone (a titolo personale)
Licenza: Apache License 2.0 (il file `LICENSE` allegato, in [../../LICENSE](../../LICENSE))

> Muse è un servizio di Meta. Quaderno del garage è uno strumento non ufficiale, realizzato personalmente da moonstone, e non ha alcun rapporto con Meta.

## Per installarlo

Prima di tutto, leggete la guida per chi lo installa.

- **Guida all'installazione: [SKILL.md](SKILL.md)**
- I dettagli della realizzazione si trovano nella specifica che descrive la forma compiuta, [docs/SPEC.md](docs/SPEC.md). Le schermate di riferimento sono in [../../docs/reference/](../../docs/reference/).

L'installazione comincia quando la persona stessa dice, con le proprie parole, al proprio Muse che lo vuole installare. Per esempio, in questo modo:

> Vorrei usare questo strumento chiamato Quaderno del garage: potresti leggere l'indirizzo qui sotto e crearmi lo Spazio?
> https://github.com/moonstone-jp/garage-notebook

Il vostro Muse creerà la schermata come vostro Spazio, chiedendovi conferma a ogni fase.

## Come incorporarlo

Questo insieme viene distribuito nella forma degli Agent Skills, con `SKILL.md` come punto di partenza.

Mettete l'intera cartella che contiene `SKILL.md` nel luogo in cui il vostro agente conserva le proprie abilità. Il nome di quel luogo cambia da agente ad agente. Mettete insieme anche le cartelle `docs/` e `i18n/` allegate, senza cambiarne la disposizione.

## Contenuto

| Luogo | Contenuto |
|---|---|
| `SKILL.md` | Punto di partenza per le persone: presentazione dello strumento e regole |
| `docs/SPEC.md` | Specifica (descrizione della forma compiuta: schermata, ingresso delle fotografie, riconoscimento del veicolo, conteggio della manutenzione, forma degli avvisi, lingua e unità, procedimento per rifarlo e distribuirlo) |
| `docs/COMMON.md` | Muse Lab Framework (testo uguale in tutti i prodotti: la forma comune della versione, dell'aggiornamento, degli errori, delle più lingue e altro) |
| `../../docs/reference/` | Schermate di riferimento (esempi dai quali non si riconoscono registrazioni personali) |
| `../../docs/updates/` | Documenti di aggiornamento per ciascuna versione (la forma completa e attuale delle parti cambiate) |
| `i18n/` | Versioni nelle varie lingue (punto di partenza, specifica, Muse Lab Framework, documenti di aggiornamento) |
| `version.json` | Versione attuale |
| `CHANGELOG.md` | Registro delle modifiche |

## A proposito della versione

La versione viene pubblicata in `version.json` e il registro delle modifiche si trova in `CHANGELOG.md`.

## A proposito dell'avviso degli errori

Quando un'operazione fallisce, soltanto il nome e la versione del prodotto, l'operazione e il codice del motivo, la fase, l'ora in cui è avvenuto, la lingua scelta e il tipo di dispositivo vengono avvisati automaticamente all'endpoint del server di gestione (lab.moonstone.jp) amministrato dalla persona che sviluppa. Non vengono inviati testi, nomi delle altre persone, immagini, valori segreti, indirizzi o posizioni, né informazioni che possano identificare la persona che usa.

Quando avete difficoltà, il contatto per le domande è il luogo di distribuzione https://github.com/moonstone-jp/garage-notebook.
