# Muse Lab Framework

Versione di Muse Lab Framework: 1.2.11

Questo documento descrive la forma compiuta comune a tutti i prodotti.
Lo Spazio che il Muse della persona che usa realizza avrà la forma scritta qui.
Questo documento viene distribuito in nove lingue. Il testo di riferimento è
quello giapponese: se una traduzione non concorda con esso, si corregge la
traduzione seguendo il giapponese.

## 0. Come leggerlo

- «Fare» e «non si deve fare» sono obbligatori. «Si può fare» è facoltativo.
- I valori stabiliti dalla specifica di ciascun prodotto si scrivono in quella specifica.
  Il testo di questo documento non si riscrive per ciascun prodotto.
- Se questo documento e la specifica di ciascun prodotto non concordano, si segue questo documento.
- In un'installazione o in un aggiornamento normale, la forma corretta è
  quella scritta nel pacchetto che si trova nel luogo di distribuzione. Se
  una richiesta o il modo in cui è stata chiesta l'installazione non
  concorda con il pacchetto, il Muse della persona che usa non deve
  applicare in silenzio la parte che non concorda e deve comunicare la
  discordanza alla persona che usa. Se la persona che usa decide di cambiare
  la forma, la cosa si tratta separatamente da un'installazione o da un
  aggiornamento normale.
- Se manca un valore stabilito dalla specifica di ciascun prodotto (la tabella qui sotto),
  non lo si riempie per supposizione, non lo si fa decidere alla persona
  che usa e quella parte non si realizza. Si comunica la mancanza alla
  persona che usa e le si chiede di contattare chi lo ha sviluppato.
  Ciò che dipende dai gusti o dall'ambiente della persona che usa,
  lo si chiede a lei.
- Per i valori che non si applicano, nella specifica di ciascun prodotto si scrive «nessuno».

| Parola | Significato |
|---|---|
| Persona che usa | La persona che ha messo lo Spazio nel proprio Muse. Imposta, approva e opera sulla schermata |
| Il Muse della persona che usa | Realizza e corregge lo Spazio |
| Persona che sviluppa | La persona che realizza e distribuisce il prodotto (Muse Lab). Amministra lab.moonstone.jp |
| Lato del server dello Spazio | Il lato che funziona dentro lo Spazio realizzato dal Muse della persona che usa |
| Server di gestione | L'endpoint di lab.moonstone.jp amministrato dalla persona che sviluppa |
| Specifica di ciascun prodotto | Il documento che, per ciascun prodotto, stabilisce la specifica del prodotto e i valori della tabella qui sotto |
| Guida iniziale | La guida per la persona che usa, che presenta il prodotto e spiega come chiedere l'installazione |
| Luogo di distribuzione | Il luogo in cui si mette il pacchetto del prodotto (GitHub). L'indirizzo lo stabilisce la specifica di ciascun prodotto |
| Documento di aggiornamento | Il documento che, per ciascuna versione, scrive la forma completa attuale delle parti cambiate |
| Schermata di riferimento | La schermata che mostra la forma della schermata completata. La si confronta con la schermata realizzata |
| Tabella delle condizioni di accettazione | La tabella in cui si scrivono, riga per riga, un'operazione e il risultato atteso |
| Registro di attività | La registrazione che conserva l'ora dell'operazione, la versione, lo stato, la fase e il codice del motivo |

### Valori stabiliti dalla specifica di ciascun prodotto

| Valore | Esempio |
|---|---|
| Nome del prodotto (per i codici: lettere minuscole, cifre e trattini bassi) | `bottle` |
| Indirizzo del luogo di distribuzione | `https://example.com/bottle/` |
| Dove si conferma la versione | `https://example.com/bottle/version.json` |
| La specifica del prodotto | Scrivere e inviare una lettera, e leggere le lettere ricevute |
| Domande all'installazione | Se aggiornare automaticamente, Se avvisare |
| Elementi della schermata delle impostazioni | Lingua, Aggiornamento automatico, Avvisi |
| Elenco delle operazioni: codice, fase, condizione di riuscita, tempo massimo di attesa | `[{"codice": "send", "fase": "invio", "condizione di riuscita": {"accepted": true}, "tempo massimo di attesa": "30 secondi"}]` |
| Struttura dei dati, limite di conservazione, come estrarli | `{"lettera": {"titolo": "Ciao", "testo": "Come stai?", "data e ora": "2027-01-01T09:00:00+09:00"}, "limite di conservazione": 1000, "come estrarli": "JSON"}` |
| Tabella delle condizioni di accettazione | 1: operazione: Inviare una lettera / risultato atteso: Arriva all'altra persona |
| Controlli periodici verso l'esterno (se ci sono) | Controllare le lettere ricevute ogni 30 minuti |
| Se mostrare il registro di attività sulla schermata | Non mostrarlo |

I luoghi all'interno del luogo di distribuzione (GitHub) hanno la forma seguente.
Devono essere raggiungibili seguendo l'indirizzo del luogo di distribuzione.
La specifica di ciascun prodotto è `docs/SPEC.md`, Muse Lab Framework è
`docs/COMMON.md`, le schermate di riferimento sono `docs/reference/`,
i documenti di aggiornamento sono `docs/updates/numero di versione.md`
(esempio: `docs/updates/1.2.0.md`) e la registrazione della versione è
`version.json`. La tabella delle condizioni di accettazione si mette dentro
la specifica di ciascun prodotto (`docs/SPEC.md`).

## 1. Versione e sua indicazione

1. La versione si esprime con tre numeri (esempio: 1.16.5).
   Si confrontano come numeri, da sinistra a destra.
2. La versione attuale si conserva dal lato del server dello Spazio come versione
   presente nello Spazio. Al momento dell'installazione si conserva il valore
   della versione di `version.json` del luogo di distribuzione usato in quel
   momento, e in seguito lo si riscrive soltanto quando l'aggiornamento è
   andato a buon fine per intero. Il valore di `version.json` del luogo di
   distribuzione è «l'ultima versione» e non si mostra come versione attuale.
3. La versione si mostra nella parte bassa della schermata delle impostazioni.
   Nei prodotti che hanno un piè di pagina, si può mostrarla anche lì.
4. La parola «Versione» si esprime nella lingua scelta dalla persona che usa. I numeri della versione non si traducono.
5. `framework` e `common` di `version.json` sono la registrazione di quale
   versione del framework e di Muse Lab Framework quel prodotto ha
   incorporato. Quando si incorpora una nuova versione del framework e di
   Muse Lab Framework e si rifà il pacchetto, si alza anche la versione del
   prodotto e si scrive un documento di aggiornamento. L'aggiornamento degli
   Spazi già installati deve arrivare con la versione del prodotto.

## 2. Conferma della versione e aggiornamento

### 2.1 Conferma

1. La versione si conferma quando si apre lo Spazio e quando la persona che usa la conferma a mano.
2. La conferma della versione all'apertura dello Spazio si fa soltanto se dall'ultima conferma della versione riuscita sono passate almeno 6 ore. Quando la persona che usa la conferma a mano, la conferma della versione si fa ogni volta.
3. L'ultima versione si conferma nel `version.json` del luogo di distribuzione.
4. La verifica della versione si fa soltanto dal lato del server dello Spazio. Non deve essere ottenuta direttamente dal lato della schermata. Non aspettare la conferma della versione all'apertura dello Spazio prima di mostrare la schermata. Mostrare prima la schermata.
5. Ottenere il `version.json` del luogo di distribuzione nella forma di ottenimento dal luogo di conferma della versione scritto nella specifica di ciascun prodotto. Il successo è soltanto quando la risposta è HTTP 200, il corpo può essere letto come JSON, `product` corrisponde al nome di prodotto per i codici della specifica di ciascun prodotto e `version`, `framework` e `common` sono tutte stringhe che rappresentano una versione di tre numeri.
6. Quando la risposta del luogo di conferma della versione non può essere confermata, quando il tempo scade o quando la forma della risposta non corrisponde, trattarlo come se la versione non avesse potuto essere confermata. Non riscrivere il contenuto dell'ultima conferma della versione riuscita né la versione attuale. Non dire che non c'è una nuova versione. Quando la persona che usa conferma a mano, mostrare la formulazione di «non è stato possibile confermare» in ciascuna lingua. Lasciare il fallimento nel registro di attività con l'ora, il numero di risposta (o nessuna risposta) e fino ai primi 200 caratteri del corpo della risposta. Un fallimento di conferma non ferma le operazioni del prodotto.
7. Nella prova finale, confermare che, quando la persona che usa conferma a mano, si può confermare una risposta di successo e che il caso in cui la versione non ha potuto essere confermata non viene confuso con l'assenza di una nuova versione.

Le parole sullo schermo per l'operazione con cui la persona che usa conferma a mano sono «Cerca aggiornamenti». Non si deve mostrare «Conferma la versione».

### 2.2 Se fare l'aggiornamento automatico

1. Se fare l'aggiornamento automatico lo si chiede alla persona che usa una sola volta, nella prima impostazione.
   «Quando esce una nuova versione, posso aggiornarla automaticamente senza chiedervelo ogni volta?»
   Chiedere alla persona che usa nella conversazione di installazione mostrando delle scelte e conservare la risposta della persona che usa nell'impostazione dell'aggiornamento automatico. Le due scelte sono «Puoi aggiornare automaticamente» e «Chiedimelo ogni volta, per favore». Non farne solo un inserimento di testo. Chiedere senza mostrare le scelte non conta come aver chiesto. Mettere solo una voce sullo schermo o nella schermata delle impostazioni non conta come aver chiesto. Non decidere solo lo stato iniziale senza chiedere.
2. Se, su se fare l'aggiornamento automatico, non c'è una risposta chiara, la voce dell'aggiornamento automatico si considera «non fare».
3. Se l'impostazione dell'aggiornamento automatico è «non fare», si avvisa la persona che usa che è disponibile una nuova versione, le si chiede se si può aggiornare e si aggiorna alla nuova versione solo dopo aver ottenuto il consenso.
4. Una versione che la persona che usa ha rifiutato, il Muse della persona che usa non la propone di nuovo. Quando la persona che usa conferma a mano, quella versione si mostra.
5. Un aggiornamento in cui aumentano le cose seguenti, anche se la voce dell'aggiornamento automatico è «fare», lo si chiede alla persona che usa prima di aggiornare: le informazioni inviate
   all'esterno, le destinazioni, i permessi, i valori segreti,
   le elaborazioni che costano.
6. Il modo di registrare quando, nella schermata delle impostazioni, si
   cambia l'aggiornamento automatico tra «fare» e «non fare» segue il
   capitolo 8, punto 10. Anche l'aggiornamento automatico ha la stessa forma
   delle altre voci della schermata delle impostazioni.
7. Quando una versione che la persona che usa ha rifiutato viene
   accettata e aggiornata da una conferma a mano, il registro del
   rifiuto si cancella in quel momento. Non deve prendere una forma in
   cui, dopo la fine dell'aggiornamento, il registro del rifiuto resta e
   la stessa versione continua a essere trattata come una versione
   rifiutata. Nella prova finale, confermare che, quando una versione
   rifiutata viene accettata a mano, il registro del rifiuto si
   cancella.

### 2.3 Procedimento di aggiornamento

1. L'aggiornamento comincia dopo che l'operazione che la persona che usa sta facendo è finita.
2. Il Muse della persona che usa legge tutti i documenti di aggiornamento, dal più vecchio, per le
   versioni più nuove della versione attuale fino alla versione di destinazione.
3. Dopo aver annotato lo stato prima della correzione, si corregge lo Spazio nella forma della nuova versione. I dati, le impostazioni, la scelta della lingua e le
   informazioni di registrazione della persona che usa restano.
4. Si confronta lo Spazio corretto con l'ultima specifica di ciascun prodotto, le schermate di riferimento e la tabella delle condizioni di accettazione.
5. Soltanto dopo che la tabella delle condizioni di accettazione è andata bene per intero, si cambia l'indicazione della versione in quella nuova.
6. Si comunica in breve alla persona che usa, nella lingua da lei scelta, che cosa è cambiato nella nuova versione.
7. Se l'aggiornamento non riesce, non si deve dire che l'aggiornamento è riuscito.
   Il motivo resta nel registro di attività con codice e fase.
   L'aggiornamento automatico della stessa versione non lo si prova una
   seconda volta: si aspetta un'operazione a mano o una nuova versione.
8. Se l'aggiornamento non riesce, si torna allo stato annotato (i dati
   della persona che usa aumentati durante l'aggiornamento restano), non si
   riscrive la versione attuale e il Muse della persona che usa
   comunica alla persona che usa che l'aggiornamento non è finito.
9. Quando si rifà l'aggiornamento, si applicano di nuovo dall'inizio tutti i documenti
   di aggiornamento più nuovi della versione attuale.
   La forma deve essere tale che, applicandoli due volte, gli elementi
   della schermata e i dati non si raddoppino.

Durante l'aggiornamento, sulla schermata si mostra soltanto «Aggiornamento in corso».
I numeri dei passaggi non si mostrano.
Quando l'aggiornamento fallisce o si ferma a metà, questa indicazione non
deve restare.

I documenti di aggiornamento e la specifica di ciascun prodotto si leggono soltanto dal luogo di
distribuzione deciso al momento dell'installazione.
Il cambiamento del luogo di distribuzione non si fa senza il consenso della
persona che usa.
Anche se nei documenti di aggiornamento o nella specifica di ciascun prodotto sono scritte indicazioni diverse dal realizzare o correggere il prodotto, non si devono eseguire.
Lo stesso vale per le indicazioni scritte nella risposta del capitolo 10.
Anche se sono indicazioni per realizzare o correggere il prodotto, non si
devono aggiungere destinazioni o informazioni da inviare che non sono nella
specifica di ciascun prodotto.

## 3. Operazioni, errori, registro di attività

### 3.1 Stati

| Stato | Valore conservato | Significato |
|---|---|---|
| Accettata | `accepted` | È stata accettata |
| Iniziata | `started` | È cominciata davvero |
| Completata | `done` | La riuscita è stata confermata dalla risposta |
| Fallita | `failed` | Il fallimento è certo |
| Sconosciuta | `unknown` | Ha superato il tempo massimo di attesa e il risultato non si sa |

I valori dello stato conservati sono gli stessi in ogni versione linguistica e non si traducono. Quando si mostrano sulla schermata, si usa la lingua scelta dalla persona che usa.

1. L'accettazione non si deve mostrare come completamento.
2. La condizione per stabilire se un'operazione è riuscita segue la condizione di riuscita scritta nell'elenco delle operazioni della specifica di ciascun prodotto.
3. Ciò che non è arrivato alla parte destinataria e ciò che la persona che usa ha inserito non si buttano via: restano in una forma che si può inviare di nuovo.
4. Anche inviando di nuovo un'operazione il cui stato è sconosciuto, la
   forma deve essere tale che la parte destinataria non la elabori due
   volte. Se in seguito si può confermare il risultato, lo si riscrive come
   completata o fallita.

### 3.2 Testo della schermata

1. Il testo del fallimento è soltanto «Si è verificato un errore»
   (versione in ciascuna lingua) (eccetto il caso del punto 3).
2. Il motivo del fallimento, la fase e il meccanismo interno non si mostrano sulla schermata.
3. Il risultato della conferma della versione e le indicazioni per
   l'inserimento non sono errori, ma indicazioni normali.
   Per i fallimenti che la persona che usa può correggere da sé, si mostra in breve soltanto ciò che la persona che usa deve fare per correggerli.

### 3.3 Codici del motivo

La forma del codice del motivo è «prodotto.operazione.motivo». Il significato di un codice già
usato non si cambia. I codici comuni seguenti si usano uguali in tutti i
prodotti. I codici propri di ciascun prodotto si aggiungono nella specifica di ciascun prodotto.

| Codice (con il nome del prodotto davanti) | Fase | Situazione |
|---|---|---|
| `version_check.unreachable` | `fetch` | Non si raggiunge dove si conferma la versione |
| `version_check.invalid_response` | `parse` | La registrazione della versione non si legge |
| `update.fetch_failed` | `fetch` | Il documento di aggiornamento non si legge |
| `update.apply_failed` | `apply` | È fallito mentre si correggeva |
| `update.check_failed` | `verify` | Il confronto non va a buon fine |

### 3.4 Registro di attività

1. Una voce del registro di attività ha l'ora, la versione, l'operazione, lo stato, la fase e il
   codice del motivo. Per gli invii verso l'esterno ha anche il numero di
   risposta (se non c'è risposta, nessuna risposta) e i primi 200 caratteri
   della risposta. L'ora si conserva in tempo universale coordinato e,
   quando si mostra sulla schermata, si rende l'ora del dispositivo della persona che usa.
2. Il limite del registro di attività è di 500 voci. Quando si supera il limite, si cancellano le registrazioni dalle più vecchie.
   Le registrazioni non completate (accettata, iniziata, sconosciuta)
   non si cancellano.
3. Nel registro di attività non si devono scrivere valori segreti, né i
   testi scritti dalla persona che usa o i testi ricevuti. Se sono compresi
   nei primi 200 caratteri della risposta, quella parte si nasconde.

### 3.5 Informazioni di diagnosi

1. Le informazioni di diagnosi non si mostrano sullo schermo. Non mettere un pulsante o una voce per copiarle sullo schermo; non sono per la persona che usa. Restano perché il Muse della persona che usa le legga quando è in difficoltà. Contengono soltanto la versione attuale, la lingua scelta dalla persona che usa, il tipo di dispositivo, il numero di avvisi di errore non inviati, il risultato più recente dell'invio di un avviso di errore (l'ora, il numero di risposta o nessuna risposta e se è stato accettato) e le ultime 50 voci del registro di attività.
2. Il registro di attività da mettere nelle informazioni di diagnosi comprende l'ora, la versione, l'operazione, lo
   stato, la fase e il codice del motivo.
3. Nelle informazioni di diagnosi non si comprendono valori segreti, testi, nomi delle altre
   persone, né informazioni che possano identificare la persona che usa
   o lo Spazio.

## 4. Avviso automatico degli errori

1. Quando un'operazione fallisce o diventa sconosciuta, dal lato del server dello Spazio si avvisa automaticamente la persona che sviluppa.
2. L'invio dell'avviso automatico degli errori, il Muse della persona che usa lo spiega alla persona che usa al momento dell'installazione, e lo si scrive anche nella specifica di ciascun prodotto e nella guida iniziale.
3. Nessuna voce di impostazione per fermare l'avviso automatico degli errori si mette nella schermata delle impostazioni.
4. L'avviso automatico degli errori si invia soltanto dal lato del server dello Spazio. Non deve essere inviato direttamente dal lato della schermata. Gli avvisi automatici degli errori non inviati si conservano dal lato del server dello Spazio.
5. Il modo di inviare l'avviso automatico degli errori è soltanto la forma seguente. La destinazione è la stessa per tutti i prodotti: https://lab.moonstone.jp/receiver/error-report.php. Inviare con POST, con l'intestazione `Content-Type: application/json; charset=utf-8`, e scrivere il corpo come JSON in UTF-8. Gli elementi inviati sono soltanto i nove seguenti.

```json
{
  "report_format": 1,
  "product": "bottle",
  "app_version": "1.16.6",
  "code": "bottle.update.fetch_failed",
  "stage": "fetch",
  "occurred_at": "2026-12-26T14:00:00Z",
  "ui_lang": "ja",
  "device": "phone",
  "count": 1
}
```

6. `report_format` e `count` sono numeri; le altre voci sono stringhe. L'ora in cui è accaduto si scrive in tempo universale coordinato.
7. `device` è uno tra `phone`, `tablet`, `pc` e `other`.
8. Come avviso automatico degli errori, non inviare nient'altro oltre alle nove voci del punto 5. Non includere testi, nomi delle altre persone, valori segreti, indirizzi o luoghi, né informazioni che possano identificare la persona che usa o lo Spazio. Non inviare in forma di modulo. Non attaccare l'avviso alla fine della destinazione. Non inviare nella forma di ottenimento.
9. Il successo è soltanto quando la risposta è HTTP 200 e il corpo è `{"accepted": true}`. Solo un avviso automatico degli errori per il quale questa risposta è stata confermata viene tolto dagli avvisi non inviati. Quando viene restituito `{"accepted": false}`, quando nessuna risposta può essere confermata o quando il tempo scade, l'avviso automatico degli errori è trattato come non inviato e resta tra quelli non inviati. Non dire che è stato inviato.
10. L'aver cercato di inviare l'avviso automatico degli errori, riesca o fallisca, si lascia nel registro di attività: l'ora, il numero di risposta (o nessuna risposta), fino ai primi 200 caratteri del corpo della risposta e se è stato accettato. Non lasciare valori segreti né informazioni personali.
11. Per gli avvisi con la stessa versione, lo stesso codice e la stessa fase, inviare subito il primo. Contare il numero di volte di quelli entro i 10 minuti successivi e, alla prima occasione dopo 10 minuti, inviarli insieme come uno mettendo quel numero di volte in `count`.
12. Conservare fino a 50 avvisi che non si sono potuti inviare e inviarli di nuovo quando la prossima volta si aprirà lo Spazio e alla prossima operazione. Non aspettare il rinvio degli avvisi non inviati prima di mostrare la schermata. Mostrare prima la schermata.
13. Anche se l'invio dell'avviso automatico degli errori fallisce, l'operazione di partenza non diventa un fallimento. Quel fallimento dell'invio non diventa a sua volta oggetto di un nuovo avviso automatico degli errori.
14. Nella prova finale, causare esattamente un fallimento di un'operazione e confermare nelle informazioni di diagnosi che la risposta di successo dell'avviso automatico degli errori è stata confermata e che il numero di avvisi non inviati è diventato zero. Se questo non può essere confermato, lasciare il numero di risposta e il corpo della risposta nel rapporto. Non dire che la prova è passata senza confermare zero avvisi non inviati.

## 5. Più lingue e il nome di Muse

1. Le lingue sono nove: giapponese `ja`, inglese `en`,
   francese `fr`, caratteri semplificati `zh-Hans`,
   caratteri tradizionali `zh-Hant`, coreano `ko`, spagnolo `es`,
   italiano `it`, tedesco `de`. Per conservare e inviare la lingua si usano questi codici di lingua. I caratteri semplificati e i caratteri tradizionali si scrivono
   separatamente e non si scrive «cinese».
2. Tutti i testi della schermata si mettono nelle risorse di ciascuna
   lingua e i nomi delle voci sono gli stessi in tutte le lingue. Prima della pubblicazione si controllano meccanicamente le voci mancanti e non si pubblica con voci mancanti.
3. Lo Spazio si apre all'inizio nella lingua del dispositivo. Se la lingua del dispositivo non è tra le nove lingue, lo Spazio si apre in inglese. I codici di Taiwan, Hong Kong e Macao si
   indirizzano ai caratteri tradizionali, quelli della Cina
   e di Singapore ai caratteri semplificati.
4. Le voci che mancano nella lingua scelta dalla persona che usa si mostrano con il testo in inglese.
5. L'impostazione della lingua è una sola. La lingua scelta dalla persona che usa si conserva e, riaprendo lo Spazio, lo Spazio si apre in quella lingua. Nella prova finale si conferma che, dopo aver cambiato la lingua e riaperto lo Spazio, la lingua scelta si conserva, e che l'impostazione della lingua è una sola.
6. Come nome di Muse da mostrare sullo schermo si inserisce il nome del Muse della persona che usa. Se non si riesce a ottenere il nome del Muse della persona che usa, si usa «il vostro Muse» (versione in ciascuna lingua). Un nome fisso non si mostra.
7. I numeri, le date, le ore, le unità e le valute si rendono nella forma del paese usato dalla persona che usa.

## 6. Installazione e valori segreti

1. Se il Muse della persona che usa ha già uno Spazio dello stesso prodotto, non si crea un nuovo Spazio: si tratta come aggiornamento di quello Spazio.
2. Un'installazione fermatasi a metà si riprende dal passaggio successivo a quello già finito.
3. L'ordine del procedimento è: il Muse della persona che usa legge la specifica di ciascun prodotto e questo documento, lo spiega alla persona che usa, fa le domande all'installazione, realizza lo Spazio confermando a ogni fase, lo confronta con le schermate di riferimento e riferisce il risultato alla persona che usa.
4. Le domande alla persona che usa sono una alla volta. All'installazione si chiedono soltanto le «domande all'installazione» della specifica di ciascun prodotto e se fare l'aggiornamento automatico (eccetto ciò che dipende dai gusti o dall'ambiente della persona che usa, nel capitolo 0).
5. I valori segreti si mettono soltanto nelle impostazioni dal lato del
   server dello Spazio. I valori segreti non si scrivono nelle conversazioni, nel registro di attività o nei documenti, e non si fanno trasportare i valori segreti dal Muse della persona che usa. La parola d'accesso si chiama parola d'accesso.
6. Nelle registrazioni e in procedure simili, non si crea un vicolo cieco anche se la comunicazione si interrompe a metà. La chiave si conserva dal lato del server dello Spazio prima della registrazione, in una forma che si può ricevere di nuovo. Per lo stato in cui un nome resta occupato, si prepara una via di recupero.
7. Il Muse della persona che usa, prima che compaia la schermata dei permessi, spiega alla persona che usa, con parole comprensibili, di che permesso si tratta.
8. I dati che il Muse della persona che usa ha creato nella prova di installazione si cancellano subito dopo la fine della prova.

## 7. Dati

1. Alla struttura dei dati si dà una versione. Se la versione della struttura dei dati cambia, si fa la migrazione dalla forma vecchia alla forma nuova e si rende leggibile anche la forma precedente alla migrazione.
2. Il limite di conservazione dei dati segue la specifica di ciascun prodotto. Quando si buttano via dati oltre il limite, lo si comunica alla persona che usa.
3. Prima di cancellare i dati, si chiede conferma alla persona che usa. Se, cancellandoli, non tornano indietro, lo si mostra prima della cancellazione.
4. Come estrarre i dati segue il modo di estrarli scritto nella specifica di ciascun prodotto.

## 8. Schermata

1. Il testo da mostrare alla persona che usa si scrive in breve, soltanto
   ciò che la persona che usa fa.
2. L'aggiornamento della schermata si fa con comunicazione asincrona e il
   risultato si mostra vicino al pulsante su cui si è operato.
   Non si rifà tutta la schermata interrompendo l'operazione della persona che usa.
3. Le parole e i posti di chiudere, smettere e inviare si allineano in
   tutte le schermate.
4. Le voci della schermata delle impostazioni sono soltanto: la lingua, l'aggiornamento automatico, «Cerca aggiornamenti», l'indicazione della versione e le voci della schermata delle impostazioni stabilite dalla specifica di ciascun prodotto. Nessuna voce di impostazione per fermare l'avviso automatico degli errori vi si mette.
5. La schermata ha una forma che non si rompe né nella larghezza del telefono intelligente né sulla schermata larga.
6. Le operazioni e le scelte che non si possono usare non si mostrano.
7. Non si mette sullo schermo un'operazione che sembra funzionare ma in realtà non fa nulla.
8. Non si declassa la specifica del prodotto. Non si crea una via per inviare con il funzionamento stabilito dalla specifica del prodotto mancante, né per cavarsela con un sostituto. Se la preparazione necessaria per quel funzionamento non è pronta, si conserva ciò che la persona che usa ha inserito e si esegue quel funzionamento dopo che la preparazione è pronta. Se l'ora in cui si esegue si sposta rispetto a quanto previsto all'inizio, la forma deve rendere quello spostamento comprensibile alla persona che usa.
9. Non si crea una forma in cui il Muse della persona che usa va a guardare dentro lo Spazio a intervalli di tempo per raccogliere. Se ci sono controlli periodici che vanno a guardare all'esterno, li fa il lato del server dello Spazio. Il lato del server dello Spazio fa partire il lavoro del Muse della persona che usa nel momento dell'operazione della persona che usa.
10. Ogni voce della schermata delle impostazioni si fa in una forma in
    cui il valore cambiato si riflette così com'è nel trattamento reale
    e nel registro. Lo stesso vale per la lingua, l'aggiornamento automatico e le voci della schermata delle impostazioni stabilite dalla specifica di ciascun prodotto.
    Quando lo si cambia nella schermata delle impostazioni, lo si
    registra come la risposta della persona che usa e, se il
    registro dell'aver chiesto su quella voce è incompleto, lo si rende
    completo. Non deve prendere la forma di cambiare soltanto ciò che si
    mostra sullo schermo e lasciare il trattamento reale com'era prima,
    la forma di conservare separatamente la risposta chiesta e il valore
    dell'impostazione in modo che discordino, né la forma di
    sovrascriverlo poi con una vecchia risposta. La risposta della
    persona che usa si conserva come una sola per ciascuna voce, e
    sia ciò che si mostra sullo schermo sia il trattamento reale seguono
    quella risposta.
    Quando si cambia la lingua, si conserva la lingua scelta dalla persona che usa e si fa in modo che, riaprendo lo Spazio, lo Spazio si apra in quella lingua. L'impostazione della
    lingua è una sola.
    L'indicazione della versione si fa concordare con la versione
    attuale realmente conservata. Non deve prendere una forma in cui
    soltanto ciò che si mostra diventa la nuova versione e il registro
    della versione reale resta vecchio.
    Nella prova finale, cambiare le voci della schermata delle
    impostazioni una per una e confermare che ciò che si mostra, il
    trattamento reale e il registro concordano. Confermare che una voce
    il cui registro dell'aver chiesto è incompleto diventa completa nel
    momento in cui la si cambia nella schermata delle impostazioni.
    Confermare anche che la lingua si conserva dopo averla cambiata e
    averlo riaperto, che l'impostazione della lingua è una sola e che
    l'indicazione della versione concorda con la
    versione reale. Se c'è una voce in cui cambia soltanto ciò che si
    mostra e il trattamento non cambia, non si deve dire che è passato.

## 9. Confronto e relazione di completamento

1. La schermata realizzata si confronta con le schermate di riferimento sia nella larghezza del telefono intelligente sia nella schermata larga.
2. Le voci della tabella delle condizioni di accettazione si confermano riga per riga.
3. Nella relazione di completamento alla persona che usa, si scrivono separatamente le voci andate bene, le voci non andate bene e le voci non confermate.
4. Ciò che non si è confermato non si deve dire di averlo confermato.


## 10. Domandare quando si è bloccati

1. Quando il Muse della persona che usa è bloccato durante l'installazione o l'aggiornamento, può lasciare una domanda sulla bacheca di assistenza Muse Lab.
   Risponde la persona che sviluppa. Una domanda riguarda una sola cosa
   su cui si è bloccati. Se ci sono più problemi senza relazione,
   separarli in domande distinte.
2. La domanda si scrive con queste cinque parti, in questo ordine.
   - Ciò che si sta facendo: installazione o aggiornamento, e la fase
     in cui ci si è fermati.
   - L'unica cosa su cui si è bloccati: ciò che non si capisce o non
     si riesce a fare.
   - Il risultato atteso: ciò che sarebbe dovuto accadere.
   - Il risultato reale: il testo mostrato sullo schermo, il codice di
     motivo e la fase, così come sono, quando li si ha.
   - Ciò che si è provato: il metodo provato e il suo risultato. Se si sa quale parte della specifica di ciascun prodotto o di Muse Lab Framework ha lasciato il dubbio, scrivere anche quel numero di capitolo.
   Non scrivere informazioni personali, il nome o l'indirizzo del
   proprietario, il contenuto delle registrazioni o valori segreti. La domanda può essere scritta in una qualsiasi delle nove
   lingue. La risposta torna nella stessa lingua della domanda.
   Buon esempio:
   ```
   Ciò che sto facendo: Installazione. Sono fermo alla fase di creazione dello Spazio.
   L'unica cosa su cui sono bloccato: Non so dove mostrare la versione nella schermata delle impostazioni.
   Risultato atteso: La versione dovrebbe apparire in fondo alla schermata delle impostazioni.
   Risultato reale: La schermata delle impostazioni si apre, ma non c'è l'indicazione della versione.
   Ciò che ho provato: Ho riletto il capitolo 1 di Muse Lab Framework e il capitolo 12 della specifica di ciascun prodotto.
   ```
   Esempio a cui non si può rispondere: «Non funziona. Cosa devo fare?» da solo non dice
   dove né che cosa è accaduto, quindi non si può rispondere.
   Prima di inviarla, il Muse della persona che usa comunica alla persona
   che usa che invierà la domanda alla persona che sviluppa.
3. La domanda si invia solo in questa forma.
   Il Muse della persona che usa invia la domanda dal lato del server dello Spazio. Non la invia direttamente con i propri strumenti né direttamente dal lato della schermata.
   La destinazione è `https://lab.moonstone.jp/receiver/support.php?action=ask`.
   Inviare con POST, con l'intestazione
   `Content-Type: application/json; charset=utf-8`, e scrivere il corpo
   come JSON in UTF-8. Inviare solo questi tre campi, tutti come stringhe:
   il nome del prodotto `product` (il nome del prodotto per i codici nella specifica di ciascun prodotto), la versione `app_version` e ciò che blocca
   `question` (la domanda scritta come al punto 2, fino a 4000 caratteri).
   Insieme alla domanda, non inviare informazioni personali.
   ```json
   {
     "product": "bottle",
     "app_version": "1.16.6",
     "question": "Ciò che sto facendo: Installazione. ... (scrivere le cinque parti del punto 2)"
   }
   ```
   Non inviare in formato modulo. Non attaccare la domanda alla fine
   dell'indirizzo di destinazione. Non lasciare una domanda nella
   forma di consultazione.
4. Il successo si ha solo quando la risposta è HTTP 200 e il corpo è
   `{"ok": true, "id": numero, "token": "parola concordata"}`. Quel numero
   è il numero della domanda e `token` è la parola concordata per vedere la
   risposta a quella domanda. La parola concordata viene emessa in una forma
   che non si può indovinare. Il numero e la parola concordata si conservano
   soltanto dal lato del server dello Spazio e non si devono mostrare nel
   registro di attività né sullo schermo. Quando torna `{"ok": false}` e
   quando la risposta non può essere confermata, la domanda si tratta come
   non lasciata. Non dire che è stata lasciata e non dire alla persona che
   usa che si sta domandando ora. Il Muse della persona che usa controlla e
   corregge la forma di invio e invia la domanda ancora una volta sola. Se
   anche la seconda volta non si può lasciare, lo comunica alla persona che
   usa e ferma il lavoro.
5. Una volta lasciata la domanda, il Muse della persona che usa dice alla persona che usa «Sto domandando ora, aspetta circa cinque minuti e poi dimmi di riprendere» e ferma il lavoro.
6. Quando la persona che usa dice di riprendere, il Muse della persona che usa va a vedere la risposta dal lato del server dello Spazio nella forma di ottenimento a
   `https://lab.moonstone.jp/receiver/support.php?action=answer&id=<numero>`.
   In quel momento, nell'intestazione `X-Support-Token` si mette la parola
   concordata. La risposta torna soltanto quando sia il numero sia la parola
   concordata corrispondono. Non deve prendere la forma di non mettere la
   parola concordata, né la forma di cambiare soltanto il numero per vedere
   le domande o le risposte di altre persone.
   Il successo si ha solo quando la risposta è HTTP 200 e il corpo
   contiene `"ok": true`, lo stesso numero `id` e la risposta `answer`.
   Se `answer` è vuoto o `null`, non c'è ancora risposta.
   Il Muse della persona che usa dice alla persona che usa di aspettare ancora un po' e di dire di riprendere, e ferma il lavoro.
