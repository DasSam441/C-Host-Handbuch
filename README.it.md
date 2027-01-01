# C-Host · Guida all’uso

[Deutsch](README.md) · [English](README.en.md) · [Español](README.es.md) · **Italiano**

**Firmware 0.2.190** · [SilentServer](https://silentserver.eu/chost/)

C-Host apre la lobby di Carrera HYBRID e registra i tempi sul giro. Guidi l’auto con l’app Carrera e gestisci la gara dal browser di uno smartphone, un tablet o un computer.

[Configurazione](#configurazione) · [Prima gara](#prima-gara) · [Formati e classifica](#formati-e-classifica) · [Pista e settori](#pista-e-settori) · [Auto e soste ai box](#auto-e-soste-ai-box) · [Durante la gara](#durante-la-gara) · [Cronometraggio e gare online](#cronometraggio-e-gare-online) · [Risultati e aggiornamenti](#risultati-e-aggiornamenti) · [Assistenza](#assistenza)

## Configurazione

**Hai già configurato C-Host?** Collegati alla stessa rete del dispositivo. Apri nel browser l’indirizzo indicato durante la configurazione e aggiungilo ai preferiti. In alto trovi la versione del firmware installato e il selettore della lingua.

1. Per la prima installazione, collega un ESP32 compatibile (per esempio un ESP32-C5 con 8 MB di memoria flash) al computer con un cavo USB per dati. Apri il [programma di installazione](https://silentserver.eu/chost/) in un browser compatibile con Web Serial, come Chrome o Edge. Accedi a SilentServer e accetta le condizioni d’uso.
2. Per un dispositivo nuovo, scegli la configurazione iniziale (**Neu einrichten** in tedesco). Autorizza l’accesso alla porta USB, controlla il dispositivo rilevato e segui le istruzioni. Lascia collegato C-Host fino alla conferma dell’avvio.
3. Scegli la rete di casa o del club, inserisci la password Wi-Fi e apri l’indirizzo indicato. Collega i telefoni dei piloti alla stessa rete locale.
4. Per proteggere il pannello di controllo, apri **Wi-Fi** e seleziona **Gestisci password dell’host**. In **Dati del club** puoi dare alla lobby locale un nome facile da riconoscere.

Se nessuna rete salvata è disponibile, C-Host crea una rete di configurazione. In un ambiente fidato, collegati a `Carrera-Host-…` e apri `http://192.168.4.1`.

Scegli la tua rete Wi-Fi o inserisci il **Nome della rete** a mano. Se la ricerca fallisce o non trova reti, l’host la ripete automaticamente una volta. Premi **Cerca di nuovo** per aggiornare l’elenco. Se scegli un’altra rete, il campo della password si svuota.

Per una rete protetta, inserisci la **Password Wi-Fi**. Per una rete aperta, seleziona **Rete aperta senza password**. Se scegli una rete aperta dall’elenco, questa opzione si attiva automaticamente. La password dell’host è separata. Tocca **Connetti** e torna alla rete scelta dopo la conferma della connessione.

Durante la configurazione tramite USB o rete di configurazione, l’host salva la rete solo dopo la connessione e la ricezione di un indirizzo IPv4 valido. Se l’indirizzo non arriva entro otto secondi dalla connessione, l’host lo richiede ancora una volta. La verifica dura al massimo 30 secondi in totale. In caso di errore, le reti salvate restano in memoria.

Se l’elenco delle reti Wi-Fi è stato aggiornato da meno di 30 secondi, il C-Host prova prima il canale con il segnale più forte per la rete scelta. Questo aiuta quando più punti di accesso condividono lo stesso nome di rete, come nelle reti mesh. L’host può comunque collegarsi a un altro punto di accesso. Quando la connessione è stabile, non cerca di continuo un segnale più forte.

Se perde l’indirizzo IPv4 ma resta connesso al Wi-Fi, lo richiede una sola volta dopo otto secondi. Se dopo 20 secondi non ha ancora un indirizzo, prova a riconnettersi a una rete salvata.

Se IPv6 era attivo, C-Host lo richiede di nuovo automaticamente quando si riconnette al Wi-Fi. Puoi continuare a usare l’indirizzo IPv4 locale. La disponibilità di un indirizzo IPv6 globale dipende dalla rete. Una volta connessi i due host, consulta **Multigiocatore online → Diagnostica host → Percorso di rete** per vedere se usano IPv4 o IPv6.

## Prima gara

Per una prova di tre giri servono C-Host, l’app e almeno un’auto pronta a correre.

1. Per ora lascia vuota la lobby. In **Modalità operativa**, scegli **Modalità autonoma**. Il cambio di modalità riavvia C-Host.
2. Apri **Pista**, scegli **Pista modulare**, inserisci il codice del circuito e premi **Salva**. Per un solo traguardo su un tappeto, scegli **Pista libera** con un solo riferimento per giro.
3. In **Impostazioni di gara**, scegli **Gara con partenza autorizzata** e **Gara a giri**. Imposta tre giri e salva.
4. Premi **Apri lobby** se la lobby è chiusa. Nell’app Carrera, entra in gara selezionando la lobby o inserendo il **RaceCode** mostrato da C-Host. Ogni pilota sceglie la propria auto e conferma di essere pronto.
5. Controlla piloti e auto in **Direzione gara**. Per modificare la griglia, usa ↑ e ↓ in **Monitor di gara**. Poi premi **Autorizza la partenza** nella direzione gara. Tutte le auto partecipanti devono essere pronte.
6. Segui la gara in **Monitor di gara**. Alla fine, apri **Sessioni** per vedere i risultati.

> **Attenzione** · **Chiudi lobby** scollega i piloti. Termina la sessione prima di svuotare la lobby per modificare le impostazioni.

## Formati e classifica

| Procedura di partenza | Quando usarla |
| --- | --- |
| **Allenamento · partenza libera** | I piloti possono partire in modo indipendente. Conta il giro valido più veloce, inclusa l’eventuale penalità di quel giro. |
| **Gara con partenza autorizzata** | Tutti partono insieme. Scegli un numero di giri o una durata in minuti interi. Puoi aggiungere anche avversari controllati dall’app. |
| **Gara · Partenza automatica quando tutti sono pronti** | Per gare a giri o a tempo con partenza simultanea senza autorizzazione manuale. |
| **Gara · partenze individuali** | Ogni pilota parte dopo aver confermato di essere pronto e collegato la propria auto. Riceve un risultato individuale. |

Con la lobby vuota, scegli la partenza automatica in **Impostazioni di gara → Procedura di partenza** e salva. Aspetta che entrino tutti i piloti previsti prima di confermare che sei pronto. La formazione della griglia inizia quando tutti i presenti sono pronti. Basta un pilota. Chi lascia la lobby non viene più conteggiato. Sia sulla pista modulare sia sulla pista libera, tutte le auto devono confermare di essere pronte. Il cronometro parte al verde oppure, con il semaforo disattivato, alla conferma dell’ultima auto.

In gara conta prima di tutto il numero di giri validi. Il giro più veloce da solo non determina il vincitore. Il primo passaggio sul traguardo può far partire il cronometro. Controlla i giri conteggiati sul monitor.

In una gara a tempo può ancora contare il giro iniziato prima dello scadere del tempo. Attendi che le auto segnalino l’arrivo. Se la direzione gara esterna termina subito la sessione, i giri comunicati in seguito non contano più.

**Esempio di Gran Premio** · Organizza Q1, Q2 e Q3 in sessioni separate. Per ciascuna scegli **Gara a tempo** di uno o due minuti. Usa il cronometraggio esterno per classificare le auto in base al miglior giro valido di ogni sessione e gestire le eliminazioni. Aggiorna i partecipanti prima di ogni partenza. Per la finale rientrano tutti. Ordina la griglia sul monitor prima di autorizzare la partenza. C-Host non gestisce ancora automaticamente le qualifiche a eliminazione né permette di importare la griglia.

## Pista e settori

Inserisci i tratti nel senso di marcia. `3db3da` indica tre curve a destra, un rettilineo, tre curve a destra e il traguardo. Il numero prima di una lettera indica quante volte ripetere il tratto. Puoi anche inserire i numeri dei moduli separati da virgole o scegliere **Aggiungi un tratto di pista**.

| Codice | Numero | Tratto di pista |
| --- | ---: | --- |
| `a` | 1 | Partenza/arrivo |
| `b` | 2 | Rettilineo |
| `c` | 3 | Curva a sinistra di 60° |
| `d` | 4 | Curva a destra di 60° |
| `e` | 5 | Tornante a sinistra (180°) |
| `f` | 6 | Tornante a destra (180°) |
| `g` | 14 | Ingresso box |
| `h` | 8 | Curva lunga a sinistra di 30° |
| `i` | 9 | Curva lunga a destra di 30° |
| `j` | 10 | Chicane |
| `k` | 12 | Curva corta a sinistra di 30° |
| `l` | 13 | Curva corta a destra di 30° |
| `m` | 15 | Uscita box |
| `n` | 17 | Tratto di pulizia |

Per la corsia box usa `gm` oppure `14,15`. Controlla l’anteprima. Per rilevare un tempo intermedio, tocca il tratto sulla mappa e salva la pista con i punti di cronometraggio. Il traguardo è incluso automaticamente.

Sulla pista libera conta tutti i riferimenti, incluso il traguardo. L’uso di più riferimenti e la distanza minima sono sperimentali. Un tempo minimo di zero disattiva il filtro. Se un’auto passa troppo presto, il cronometro continua fino al successivo passaggio valido.

## Auto e soste ai box

- **Guida** · In **Impostazioni di guida**, configura la modalità di guida, gli aiuti e i consumi. Con **Consenti impostazioni di guida individuali**, i piloti possono configurare l’auto nell’app. Un profilo caricato diventa attivo quando premi **Salva**. Se modifichi e salvi le impostazioni di guida, i piloti vengono scollegati. Possono rientrare subito. Per una gara con impostazioni uguali per tutti, disattiva **Consenti impostazioni di guida individuali** e salva gli aiuti richiesti. L’opzione è disattivata per impostazione predefinita. La direzione gara esterna autorizzata può modificarla a lobby vuota o prenotare la modifica per quando l’host sarà libero. L’impostazione resta memorizzata dopo il riavvio.
- **Avversari automatici** · Prima di autorizzare la partenza, apri **NPC** sul C-Host che ha creato la lobby. Seleziona un telefono collegato, un’auto libera e un avversario. Ripeti per ogni altra auto. Il telefono controlla gli avversari e deve restare collegato. [Il numero dipende dal telefono](https://carrera-toys.com/pages/hybrid-overview). Puoi salvare le assegnazioni in un profilo.
- **Box** · Per gli avversari automatici servono la corsia box, un firmware dell’auto compatibile e l’usura degli pneumatici o il consumo di carburante attivi. L’[app Carrera](https://carrera-toys.com/pages/hybrid-app) gestisce le soste e le blocca in regime di bandiera gialla. La direzione gara esterna può impostare i consumi, ma non ordinare una singola sosta.

Se sei l’unico pilota umano e vieni eliminato, lascia il telefono collegato. Un’auto partita con un identificativo valido può comparire nel risultato di una gara a tempo con zero giri. Se l’app non segnala che l’auto ha terminato la gara, C-Host rimane in attesa. Prova questa situazione con il tuo telefono prima dell’evento.

## Durante la gara

Premi **Bandiera gialla** in **Monitor di gara**. Il cronometro di gara continua a scorrere. Con **Revoca la bandiera gialla** la gara riprende subito oppure dopo il semaforo di ripartenza. Configura il semaforo in **Impostazioni di gara** prima della gara.

Tocca la riga di un pilota in **Monitor di gara** per aprire l’**Abitacolo** sotto la tabella. Mostra posizione, differenza tra l’ultimo giro e il miglior giro del pilota, tempo di gara, giro e distacchi da chi precede e chi segue. In allenamento si confrontano i migliori giri. Un trattino indica un dato mancante. Cambia dimensione con **Compatto** o **Espandi**. Tocca un altro pilota per cambiare o la stessa riga, × o Esc per chiudere.

In **Audio** puoi provare la voce, gli annunci e i segnali acustici. Premi **Attiva l’audio** sul dispositivo che deve riprodurli. Se il browser blocca l’audio, premi **Consenti l’audio**. Una prova audio da sola non attiva gli annunci in diretta.

Apri una delle sei sezioni di **Audio**. In **Profili audio**, scegli **Predefinito**, **Allenamento** o **Gara con NPC**. Puoi passare da un profilo all’altro e modificarli singolarmente. **Salva** memorizza le modifiche a tutti i profili e la selezione in questo browser. Le impostazioni precedenti si trovano in **Predefinito**.

- In **Voce e volume**, regola la velocità della voce con il cursore o con − e + da 0,50× a 1,50× a passi di 0,01. Le voci disponibili dipendono dal browser.
- In **Annunci di gara e semaforo di partenza**, attiva separatamente partenza, metà gara, ultimo giro o minuto, arrivo, podio e bandiere gialla e verde. La bandiera verde viene annunciata alla ripresa effettiva. Il podio annuncia una volta i primi tre classificati ufficiali. Regola il suono di partenza separatamente.
- In **Tempi sul giro e migliori giri**, scegli ogni giro, migliori tempi personali, migliori tempi in gara o i tuoi migliori tempi insieme ai migliori in gara di tutti i piloti. Anche gli NPC contano per il giro più veloce.
- In **Posizioni e distacchi**, imposta separatamente posizione, distacco dall’auto davanti e vantaggio sull’auto dietro. Disattiva ogni annuncio oppure scegli ogni giro o ogni 5, 10, 15, 20, 25 o 30 giri. Nelle gare a giri o a tempo con partenza simultanea si confrontano i tempi allo stesso passaggio sul traguardo. Il vantaggio può quindi essere annunciato più tardi. I cambi di posizione e i doppiaggi confermati hanno interruttori separati.
- Per tempi sul giro, cambi di posizione, doppiaggi ed eventi in **Penalità e avvisi in pista**, regola suono e voce separatamente per le tue auto e quelle degli altri. Le tue auto sono quelle dei piloti umani di questo host. Gli NPC contano sempre come altre auto. Con la voce attiva, apri il testo dell’annuncio per scegliere il nome del pilota o del veicolo.

### Semaforo Wi-Fi

Con **WLAN-Startampel** puoi collegare un semaforo C5 con conferma di ricezione. I tempi indicati misurano la risposta via Wi-Fi. Non indicano quando il cambio di colore diventa visibile.

**Costruire un semaforo** · [Comandi e risposte UDP](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.it.md) · [Esempio per ESP32](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/ChostAmpel/ChostAmpel.ino)

Collega il C-Host e il C5 Ampel alla stessa rete domestica fidata. Apri `/track-light` sul C-Host. Inserisci l’indirizzo del C-Host indicato nella pagina in **WLAN → C-Host · Startampel** sul C5 Ampel. Salva l’indirizzo IPv4 del C5 Ampel sul C-Host. Entrambi i dispositivi conservano le impostazioni. Se il router cambia un indirizzo, aggiornalo sull’altro dispositivo. Per disattivare il collegamento salva il campo vuoto.

Con la lobby vuota, apri **Cronometraggio → WLAN-Startampel** e seleziona **Rot → Gelb → Grün testen** per provare rosso, giallo e verde. Il test termina sul verde. Premi **Aus** per spegnere la luce. Le luci assegnate seguono il profilo del semaforo C5. Se ci sono più luci, la conferma riguarda la prima destinazione accettata. Il C-Host dà il via.

Dopo la connessione, **Schnelltest · 100 ms** invia una sola sequenza di rosso, giallo e verde a intervalli di 100 ms senza attendere la conferma del colore precedente. Un trattino indica che al cambio di colore la conferma era ancora in attesa. I tempi di gara restano invariati.

### Unicast Wi-Fi per più ricevitori

Con la lobby vuota, apri **Cronometraggio → Unicast Wi-Fi** (`/unicast`) per salvare fino a quattro destinazioni. Per ogni riga inserisci un indirizzo IPv4 della stessa sottorete Wi-Fi privata, la porta UDP del ricevitore (predefinita `5017`) e un profilo. Cancella l’indirizzo IP e salva per disattivare la riga.

- **Solo semaforo** invia il colore, la fase di partenza e lo stato della bandiera gialla. Puoi distinguere la luce gialla alla partenza dalla bandiera gialla.
- **Display con semaforo e dati gara** invia anche lo stato della gara, i nomi dei piloti, i veicoli, i tempi sul giro e gli eventi in diretta. Usa una rete fidata. I dati non sono cifrati.

Ogni combinazione di indirizzo e porta deve essere unica, anche per il semaforo di partenza dedicato. Per la prova dei colori e le conferme continua a usare `/track-light`. Le nuove destinazioni ricevono le variazioni e lo stato aggiornato a intervalli regolari anche con il browser chiuso. I contatori indicano i pacchetti accettati dal sistema di rete e gli errori di invio. Non confermano la ricezione.

## Cronometraggio e gare online

- **Cronometraggio locale** · In **Modalità autonoma**, C-Host registra i giri e calcola i risultati.
- **Bluetooth** · La modalità **Spira di cronometraggio Bluetooth** invia i passaggi sul traguardo e ai settori a un sistema compatibile. Per impostazione predefinita l’app Carrera funziona in modalità allenamento con 999 giri. In **Bluetooth** trovi il nome del dispositivo.
- **Cronometraggio esterno** · Scegli **Cronometraggio esterno** e collega il sistema autorizzato tramite l’indirizzo indicato. Per avviare e gestire le gare serve il permesso di direzione gara. [Guida per sviluppatori](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.it.md)
- **Più sedi** · In **Multigiocatore online** premi **Crea stanza** e poi **Copia invito**. Invia in privato l’invito completo al responsabile dell’altra sede, che lo incolla nel proprio C-Host e preme **Connetti**. Ogni telefono rimane collegato al proprio host locale. Il RaceCode vale solo sulla rete locale. L’host che ha creato la stanza dirige e registra la gara.

Prima di cambiare modalità, termina la sessione, svuota la lobby, scollega gli host online e attendi la fine del salvataggio.

### SmartRace sulla rete Wi-Fi locale

Sperimentale. Resta da verificare se l’app SmartRace invia il formato di gara in tempo per la lobby automatica. Controlla la ricezione prima della prima gara.

1. Seleziona **Spira di cronometraggio Bluetooth** e apri **Cronometraggio → SmartRace**. Attiva SmartRace con la lobby vuota. In Connessione di SmartRace scegli Mini Race Challenge e riavvia l’app. Se necessario, cambia il nome Bluetooth dell’host in “MRC chost”. Assegna le auto ai comandi.
2. Mostra l’indirizzo privato dell’host e copialo nell’[interfaccia dati di SmartRace](https://www.smartrace.de/anleitung/datenschnittstelle/). Attiva Evento. Servono SmartRace Champions Club e la stessa rete Wi-Fi locale. Condividi l’indirizzo solo con il dispositivo SmartRace. Copialo nuovamente se cambia l’IP dell’host.
3. Apri una volta la lobby vuota sull’host. Scegli **Lobby automatica da SmartRace** e **Attiva lobby automatica**. Conferma il formato in SmartRace. Aspetta prima di premere START. I piloti troveranno la lobby corrispondente in Carrera HYBRID appena arriva il formato.
4. Controlla il numero dei piloti. Altri piloti possono entrare anche quando il primo è pronto. Premi START in SmartRace quando sono entrati tutti i piloti previsti e l’host conferma la disponibilità e la connessione Bluetooth. All’inizio del conto alla rovescia si chiudono gli ingressi. L’host dà il via al verde. SmartRace può avviare il semaforo indipendentemente dall’host.
5. La sospensione attiva la bandiera gialla. Il cronometro Carrera continua a scorrere. Una bandiera gialla già attiva localmente resta attiva alla ripresa. Al termine dell’evento, quando i piloti escono, l’host attende automaticamente il prossimo formato. Per le prove libere scegli **Disattiva lobby automatica**. La conferma disconnette tutti i piloti. Il riavvio, la chiusura della lobby o la perdita del Wi-Fi interrompono la modalità automatica. **Disattiva SmartRace** revoca l’indirizzo.

**Se il formato arriva troppo tardi**, termina il tentativo in SmartRace. Un conto alla rovescia anticipato blocca la partenza anche se i piloti sono pronti durante il semaforo. Disattiva la lobby automatica, seleziona i giri, la durata in secondi o le qualifiche e scegli **Prepara evento**. La selezione manuale vale 15 minuti per un solo evento. SmartRace deve inviare il formato corrispondente prima del verde.

**Verifica ricezione SmartRace** mostra gli ultimi otto messaggi dall’attivazione o dal riavvio. Esegui la prova con la lobby aperta e vuota e la modalità automatica disattivata. Avvia e termina una gara solo in SmartRace. Verifica che il formato (event.start) arrivi alla conferma, prima del conto alla rovescia (starting). “Solo ricevuto” è corretto per questa prova. Controlla il Bluetooth separatamente con un passaggio sul traguardo durante l’allenamento.

Se compare un avviso Bluetooth, verifica la connessione al lettore di cronometraggio. Se perdi la partenza o il segnale di via arriva con più di cinque secondi di ritardo, chiudi l’evento e preparalo di nuovo. Controlla l’ora su entrambi i dispositivi.

Nelle prove e in qualifica conta il miglior giro valido con la relativa penalità. Il primo passaggio stabilisce il riferimento. Le posizioni cambiano dal primo giro conteggiato. SmartRace calcola i risultati dai passaggi Bluetooth. Ritardi, penalità e interruzioni possono produrre risultati diversi. Non sono configurati ulteriori checkpoint SmartRace.

## Risultati e aggiornamenti

Apri una sessione conclusa in **Sessioni** per consultare giri, tempi migliori e penalità. Scegli **Scarica CSV** per analizzare i dati. **Salva come PDF** apre la finestra di stampa del browser. Scegli PDF come destinazione. Dopo la conferma, **Elimina copia locale** elimina il file da C-Host. Una copia già archiviata su NanoTimer rimane disponibile.

Potrebbe essere disponibile un aggiornamento anche se in alto vedi già **0.2.190**. La versione rivista 0.2.190 (sequenza interna 392) include la correzione per IPv6. Se aggiorni dalla prima 0.2.190, il numero di versione visualizzato rimane invariato. Per verificare la correzione, apri il percorso `/firmware` sul tuo C-Host. Nella versione rivista 0.2.190, il campo `sequence` riporta il valore `392`.

Premi **Aggiornamento** quando l’host è libero. Lascialo acceso durante l’installazione e il riavvio. Controlla poi la versione del firmware in alto. Per la manutenzione tramite USB, apri il [programma di installazione](https://silentserver.eu/chost/).

## Assistenza

| Problema | Cosa controllare |
| --- | --- |
| La pagina dell’host non si apre | Leggi l’indirizzo IP attuale nella gestione tramite USB. Dalla stessa rete, digita `http://` seguito dall’indirizzo nel browser. Se non funziona solo il nome con `.local`, puoi usare direttamente l’indirizzo IP. In una rete mesh verifica che i dispositivi collegati a punti di accesso diversi possano comunicare. |
| L’app non trova la lobby | La lobby è aperta? I dispositivi della rete Wi-Fi possono comunicare fra loro? Controlla il permesso dell’app per la rete locale e prova il RaceCode. |
| La partenza è in attesa | Verifica che tutti i piloti siano pronti e tutte le auto siano collegate. In «Gara con partenza autorizzata» la direzione di gara deve anche autorizzare la partenza. |
| NPC è disattivato | Scegli una gara con partenza autorizzata prima di entrare nella lobby. Collega un telefono con un’auto libera. |
| L’host sta ancora salvando | Quando il pulsante torna disponibile, premi di nuovo Avvia. I comandi bloccati non vengono eseguiti in seguito. |
| Hai dimenticato la password dell’host | Collega C-Host tramite USB e conferma la reimpostazione della password nella gestione del dispositivo. |
