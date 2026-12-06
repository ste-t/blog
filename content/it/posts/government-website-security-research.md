+++
date = '2026-12-06T20:20:00+01:00'
draft = false
title = 'Un sito governativo ha rifiutato la mia email .dev. Ho scoperto un problema ben più grave'

translationKey = 'government-website-security-research'
+++

*Un'indagine sulla validazione degli indirizzi email, sull'assenza di controlli OTP e su quattro mesi di tentativi infruttuosi di responsible disclosure.*

## Introduzione

Questa indagine è iniziata con un piccolo inconveniente durante l'utilizzo del servizio Carte Giovani del Ministero della Cultura italiano. Volevo modificare l'indirizzo email associato al mio account, ma l'applicazione rifiutava il nuovo indirizzo perché utilizzava il dominio di primo livello `.dev`.

Il rifiuto mi è sembrato insolito. `.dev` è un dominio di primo livello legittimo e non sembrava esserci alcun motivo per impedirne l'utilizzo. Alcune prove con altri domini hanno rivelato un comportamento incoerente: venivano accettati alcuni domini di primo livello meno convenzionali, mentre `.dev` veniva rifiutato.

La curiosità mi ha spinto ad approfondire il funzionamento della procedura di modifica dell'indirizzo email. Quello che inizialmente sembrava un semplice problema di validazione ha portato alla luce una vulnerabilità di sicurezza più significativa: il backend consentiva a un utente autenticato di modificare il proprio indirizzo email senza completare la procedura di verifica tramite password monouso (OTP) prevista.

Ho segnalato quanto scoperto al contatto istituzionale competente. Quattro mesi dopo, nonostante diversi tentativi di ottenere una risposta concreta, non avevo ancora ricevuto alcuna conferma che il problema fosse stato analizzato o risolto.

Questo articolo documenta l'indagine, il comportamento tecnico osservato e i tentativi effettuati per segnalare le vulnerabilità.

## Il problema iniziale: validazione incoerente degli indirizzi email

Quando ho provato a modificare l'indirizzo email del mio account, il servizio ha rifiutato gli indirizzi terminanti in `.dev`.

Ho provato diversi altri domini di primo livello. I risultati sono stati incoerenti: indirizzi con suffissi come `.museum`, `.technology`, `.invalid` e `.xyz` venivano accettati, mentre `.dev` veniva rifiutato.

Questo comportamento suggeriva che il frontend utilizzasse un meccanismo di validazione degli indirizzi email eccessivamente restrittivo o comunque incoerente. Un'espressione regolare o un elenco predefinito di suffissi consentiti può portare al rifiuto di indirizzi legittimi, soprattutto con l'evoluzione delle convenzioni relative ai domini.

In questa fase, il problema sembrava avere un impatto limitato. Ho quindi deciso di esaminare il traffico di rete generato durante la procedura di modifica dell'indirizzo email, per capire come l'applicazione gestisse l'operazione.

## Analisi del flusso di modifica dell'indirizzo email

Ho aperto gli strumenti per sviluppatori del browser e analizzato le richieste di rete generate dall'applicazione.

La procedura di modifica dell'indirizzo email prevedeva tre operazioni distinte lato backend:

1. **Richiesta dell'OTP:** richiesta di invio di una password monouso all'indirizzo email di destinazione.
2. **Verifica dell'OTP:** invio del codice ricevuto per verificarne la validità.
3. **Modifica dell'indirizzo email:** aggiornamento dell'indirizzo email associato all'account.

Il frontend coordina queste operazioni in un unico flusso, ma ogni richiesta viene gestita separatamente dal backend. Questo mi ha portato a chiedermi se l'operazione finale verificasse autonomamente l'avvenuto completamento della verifica OTP.

Un'implementazione sicura dovrebbe mantenere lato server uno stato di verifica associato all'utente autenticato e allo specifico indirizzo di destinazione. Prima di modificare l'account, il backend dovrebbe verificare che la procedura richiesta sia stata completata correttamente e che lo stato di verifica sia ancora valido.

La sequenza di navigazione del frontend, da sola, non può garantire questo comportamento. Un client può inviare richieste indipendentemente dall'ordine in cui l'interfaccia normalmente le genera.

A questo punto ho anche scoperto che il backend effettuava una propria validazione del nuovo indirizzo email. Accettava gli indirizzi `.dev`, anche quando l'interfaccia li rifiutava, ma continuava a respingere stringhe completamente malformate. Di conseguenza, la restrizione del frontend poteva essere aggirata attraverso l'operazione di modifica dell'indirizzo email, sebbene il backend mantenesse un controllo di validità di base.

Idealmente, entrambi i livelli dovrebbero applicare una politica di validazione coerente e conforme agli standard. La validazione lato client migliora l'esperienza d'uso, mentre quella lato server deve rimanere autorevole. Nessuno dei due livelli dovrebbe imporre restrizioni arbitrarie a domini di primo livello legittimi.

## Analisi del requisito di verifica

Dopo aver individuato le singole operazioni, ho iniziato ad analizzarne il comportamento individualmente.

La mia ipotesi era che l'operazione finale di modifica dell'indirizzo email non imponesse effettivamente il requisito della verifica OTP. In tal caso, l'applicazione avrebbe potuto fare affidamento sul frontend per impedire agli utenti di raggiungere prematuramente l'operazione finale.

Ho verificato questa ipotesi utilizzando il mio account. Inaspettatamente, il backend ha accettato una richiesta autenticata di modifica dell'indirizzo email, nonostante non avessi completato correttamente la procedura di verifica OTP prevista.

Ho ripetuto l'osservazione e verificato che la modifica fosse stata effettivamente salvata. Dopo essermi disconnesso e aver effettuato nuovamente l'accesso, l'account mostrava il nuovo indirizzo email. La modifica era stata quindi applicata lato server.

Questo ha evidenziato l'assenza di un controllo di sicurezza lato server in un'operazione sensibile di gestione dell'account. L'applicazione presentava la verifica OTP come un requisito preliminare, ma l'operazione finale non lo applicava in modo affidabile.

### Autenticazione e gestione delle sessioni

Ulteriori verifiche mi hanno permesso di chiarire le condizioni necessarie per eseguire l'operazione.

La modifica dell'indirizzo email richiedeva comunque una sessione autenticata. Le richieste prive delle necessarie credenziali di autenticazione venivano rifiutate, quindi il problema non consentiva di modificare account arbitrari senza autenticazione.

Durante i test ho esaminato anche la gestione della scadenza delle sessioni. Il token di sessione rimaneva valido per circa 30 minuti. Ancora più significativo, la disconnessione manuale dall'applicazione non lo invalidava immediatamente: il token continuava a essere utilizzabile fino alla sua scadenza.

La scadenza temporale del token limita la finestra di tempo in cui una credenziale sottratta può essere sfruttata. Tuttavia, l'assenza del controllo OTP rimane rilevante: chiunque entri in possesso di una sessione autenticata valida potrebbe riuscire a modificare l'indirizzo email senza soddisfare il requisito di verifica aggiuntivo.

I due meccanismi hanno finalità differenti. L'autenticazione tramite sessione stabilisce l'identità di chi effettua la richiesta, mentre la verifica OTP dimostra il controllo dell'indirizzo email di destinazione. Una sessione valida non dovrebbe sostituire automaticamente quest'ultimo requisito.

## La vulnerabilità alla base del problema

Il comportamento osservato è riconducibile a una vulnerabilità di tipo business-logic nel flusso di modifica dell'indirizzo email. La procedura prevista può essere rappresentata così:

**Richiesta OTP → Verifica OTP → Modifica dell'indirizzo email**

Si tratta di una categoria comune di vulnerabilità nelle applicazioni: il frontend implementa una sequenza di operazioni, ma il backend non applica autonomamente le condizioni di sicurezza che regolano tale sequenza.

Le operazioni sensibili devono rimanere sicure anche quando le richieste vengono inviate al di fuori del normale flusso dell'interfaccia. Ogni operazione backend che modifica le informazioni di un account deve applicare autonomamente i propri requisiti di autorizzazione e validazione.

## Impatto sulla sicurezza

La vulnerabilità deve essere valutata tenendo conto del requisito di autenticazione.

Un attaccante non può sfruttare questo comportamento semplicemente visitando il servizio. Deve prima ottenere l'accesso a una sessione autenticata valida appartenente alla vittima.

Se un attaccante riuscisse a ottenere una sessione di questo tipo attraverso un'altra compromissione, l'assenza del controllo OTP potrebbe consentirgli di modificare l'indirizzo email registrato della vittima senza dimostrare di avere accesso alla nuova casella di posta.

A seconda dei meccanismi di recupero dell'account e delle notifiche dell'applicazione, una modifica non autorizzata dell'indirizzo email potrebbe inoltre compromettere la capacità della vittima di ricevere comunicazioni relative all'account o di recuperarne l'accesso.

La durata limitata del token riduce il periodo durante il quale una credenziale sottratta rimane utilizzabile. Tuttavia, il fatto che la disconnessione manuale non invalidasse immediatamente il token indebolisce la protezione che gli utenti potrebbero ragionevolmente aspettarsi quando effettuano il logout. Un utente che termina esplicitamente una sessione può presumere che le relative credenziali non siano più utilizzabili, mentre il comportamento osservato suggerisce che rimangano valide fino alla scadenza.

Definirei questa vulnerabilità come un **problema di business-logic autenticata che interessa la procedura di modifica dell'indirizzo email**, piuttosto che come una vulnerabilità di account-takeover senza autenticazione.

## Responsible disclosure

Dopo aver confermato il comportamento utilizzando il mio account, ho interrotto i test e preparato una segnalazione.

La segnalazione descriveva entrambi i problemi:

- Validazione incoerente degli indirizzi email, incluso il rifiuto degli indirizzi `.dev`.
- Assenza di un requisito di verifica OTP lato server nella procedura di modifica dell'indirizzo email.

La segnalazione documentava il comportamento osservato e la sequenza delle operazioni. Mi sono offerto di fornire ulteriori evidenze tecniche e ho chiesto una conferma di ricezione, un contatto appropriato per le segnalazioni di sicurezza e una possibile tempistica per la divulgazione.

Il mio obiettivo era dare al gestore del servizio la possibilità di analizzare e risolvere i problemi prima di pubblicare qualsiasi dettaglio tecnico.

### I tentativi di follow-up

Dopo la prima segnalazione, ho atteso una risposta. Non avendone ricevuta alcuna, ho inviato un sollecito chiedendo conferma che la comunicazione fosse arrivata al team competente.

Alla fine ho ricevuto una risposta dal servizio di assistenza generale del Ministero, che mi chiedeva se utilizzassi SPID o CIE per autenticarmi.

Questa domanda sarebbe stata pertinente per una normale richiesta di assistenza relativa all'accesso. La mia comunicazione riguardava invece un problema di sicurezza applicativa relativo al flusso backend di modifica dell'indirizzo email.

Ho chiarito la natura della segnalazione e spiegato che avrebbe dovuto essere inoltrata a qualcuno responsabile della sicurezza tecnica del servizio. Ho inoltre ribadito i problemi descritti nella comunicazione originale.

Nonostante questi tentativi, non ho ricevuto alcuna risposta tecnica concreta.

A quattro mesi dalla segnalazione iniziale, non avevo ancora ricevuto conferma che la vulnerabilità fosse stata analizzata, assegnata a un team tecnico o risolta.

Non posso sapere se la segnalazione sia stata inoltrata internamente o se sia stata avviata un'indagine. Dal punto di vista di chi ha effettuato la segnalazione, il processo non ha fornito alcuna visibilità significativa sul suo stato.

## Interventi correttivi consigliati

Gli interventi correttivi dovrebbero riguardare tre aree: applicazione della verifica OTP, gestione delle sessioni e validazione degli indirizzi email. Un'implementazione robusta dovrebbe:

1. Mantenere lo stato della verifica lato server, senza fare affidamento sulla navigazione del frontend.
2. Associare la verifica completata all'utente autenticato e allo specifico indirizzo email di destinazione.
3. Richiedere all'operazione finale di modifica di controllare tale stato di verifica.
4. Far scadere lo stato di verifica dopo un intervallo di tempo appropriato.
5. Consumare lo stato di verifica dopo una modifica completata con successo, impedendone il riutilizzo.
6. Garantire che richieste concorrenti o modifiche all'indirizzo di destinazione non possano aggirare il requisito di verifica.
7. Revocare immediatamente le credenziali delle sessioni attive quando un utente effettua il logout, anziché fare affidamento esclusivamente sulla loro scadenza naturale.

Anche il problema della validazione degli indirizzi email dovrebbe essere risolto in modo indipendente. L'applicazione dovrebbe adottare una strategia di validazione coerente e conforme agli standard, evitando di rifiutare indirizzi legittimi sulla base di restrizioni arbitrarie relative ai domini di primo livello.

## Considerazioni finali

Quello che era iniziato come un tentativo di utilizzare un indirizzo email `.dev` si è trasformato in un'indagine sul flusso di gestione degli account dell'applicazione.

La vulnerabilità tecnica è stata relativamente semplice da dimostrare utilizzando il mio account. Segnalarla e ottenere conferma che fosse arrivata alle persone competenti si è rivelato decisamente più difficile.

Avrei apprezzato anche solo una breve conferma di ricezione, l'indicazione di un referente tecnico o una comunicazione che attestasse l'avvio di un'indagine. Anche quando un'organizzazione non può divulgare dettagli sull'implementazione, un processo di segnalazione delle vulnerabilità funzionante dovrebbe fornire almeno qualche indicazione del fatto che una segnalazione sia stata ricevuta e inoltrata alle persone competenti.

Mi auguro che i problemi descritti siano stati risolti e resto disponibile a ricevere conferme o ulteriori informazioni dal team responsabile.

Tutti i test descritti in questo articolo sono stati effettuati utilizzando esclusivamente il mio account. Non ho tentato di accedere agli account o ai dati di altri utenti.

---

*Nota sulla divulgazione: questo articolo descrive il comportamento osservato e le relative implicazioni per la sicurezza a livello concettuale. Sono stati volutamente omessi i dati delle sessioni, le informazioni sensibili contenute nelle richieste e una procedura completa per riprodurre la vulnerabilità.*
