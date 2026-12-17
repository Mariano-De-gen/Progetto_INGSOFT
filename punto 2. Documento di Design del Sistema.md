**Introduzione**  
Il presente Documento di Design descrive l'architettura software e le scelte progettuali  
adottate per lo sviluppo del sistema SideQuest. La progettazione è stata guidata dai  
requisiti funzionali e non-funzionali specificati nel documento di progetto.

In particolare, il design copre il nucleo di funzionalità comuni (R01-R06) e il **Pacchetto E** (R19-R21) assegnatoci:

* **Account, accesso e profilo**   
* **Creazione e pubblicazione di missioni**   
* **Esplorazione e ricerca**   
* **Accettazione e gestione delle missioni a tempo**   
* **Progressi, prove e completamento**   
* **Area personale e notifiche aggiornate**  
* **Arricchimento tramite una API esterna percorsi di missioni e missioni vicine** 

**Obiettivi di design e attributi di qualità**  
Per orientare le scelte architetturali, sono stati definiti gli obiettivi di qualità del sistema facendo riferimento alle nove caratteristiche dello standard ISO/IEC 25010\. A ciascun attributo è stato assegnato un livello di priorità (alta, media o bassa), evitando di classificare ogni voce al massimo per rendere esplicite le gerarchie di valore che guidano lo sviluppo. Di seguito gli attributi sono organizzati per fasce di priorità decrescente, motivando il punteggio attribuito.

**Priorità Alta**  
In questa fascia sono inseriti gli obiettivi di qualità su cui puntiamo di più per il progetto:

* **Interaction Capability (Capacità di interazione)**  
  La Interaction Capability costituisce la priorità assoluta di SideQuest, poiché dall'analisi delle personas si è notato un pubblico fortemente eterogeneo, che spazia da docenti con poco tempo libero a content creator e studenti universitari con competenze e motivazioni differenti. L'adozione di un account unico che riunisce i ruoli di autore e partecipante impone un'interfaccia immediata e intuitiva, capace di guidare flussi articolati come la creazione di missioni a tappe e la gestione di conferme e avvisi senza indurre errori.

**Priorità Medio-Alta**  
In questa fascia rientrano gli attributi fondamentali per garantire che l'applicazione funzioni bene, protegga i dati e resti ordinata nel tempo:

* **Functional Suitability (Idoneità funzionale)**  
  Il sistema deve implementare in modo completo e corretto tutti i requisiti funzionali del nucleo comune e del Pacchetto E, rispettando fedelmente le regole di dominio (ciclo di vita di pubblicazione e progresso delle missioni, verifica mista delle prove, calcolo dei gradi di sfida, visibilità di missioni segrete e private, percorsi a tappe e integrazione meteo). Pur costituendo un prerequisito imprescindibile del prodotto, è collocata in fascia medio-alta anziché alta poiché il perimetro funzionale è stabile e ben definito, mentre le scelte architetturali più sfidanti sono guidate dall'usabilità dei flussi utente (Interaction Capability) e dalla protezione dei controlli lato server (Security).  
* **Security (Sicurezza)**   
  La sicurezza ha una priorità medio-alta perché l'applicazione conserva dati personali degli utenti (come email, password e data di nascita) che devono essere protetti. Inoltre, il back-end deve impedire che gli utenti possano aggirare i controlli dal proprio dispositivo: deve bloccare i visitatori nella creazione o accettazione delle missioni, nascondere le missioni fuori fascia d'età, proteggere i codici di accesso privati, mantenere nascosti gli obiettivi segreti fino all'accettazione e gestire il timer del Tempo Limite lato server. La priorità non raggiunge la fascia alta poiché il sistema non gestisce transazioni economiche o dati altamente sensibili che richiederebbero misure di sicurezza estreme.  
    
* **Reliability (Affidabilità)**  
  L'affidabilità riveste un ruolo molto importante perché l'utente utilizza SideQuest in movimento e non deve perdere i progressi, le prove inviate o lo stato delle missioni. Il Tempo Limite delle Missioni Segrete deve restare salvato e coerente sul server anche se si chiude e riapre l'app o si cambia dispositivo, mentre un eventuale errore dell'API Meteo non deve mai bloccare la visualizzazione di una missione. La priorità rimane medio-alta perché il contesto d'uso non richiede un'infrastruttura ridondata ad altissima disponibilità  
* **Maintainability (Manutenibilità)**  
  La manutenibilità rientra tra le priorità più rilevanti perché un'applicazione come SideQuest può richiedere facilmente correzioni o aggiustamenti nel tempo, sia per affinare le regole delle missioni sia per adattarsi a eventuali cambiamenti dei servizi esterni, come l'API meteo o le mappe. Strutturare il software in moduli chiari, indipendenti e ben documentati aiuta a individuare subito dove intervenire in caso di problema e facilita l'eventuale aggiunta di funzioni già ipotizzate per il futuro, come le notifiche per gli admin o un sistema di segnalazioni. Non è stata assegnata una priorità alta poiché non serve un sistema progettato per stravolgimenti continui, ma un codice pulito e semplice da gestire.

**Priorità Media**  
In questa fascia ci sono gli obiettivi che vanno rispettati in modo adeguato ai requisiti, senza però dover introdurre soluzioni inutilmente complesse:

* **Performance Efficiency (Efficienza delle prestazioni)**   
  Le prestazioni sono state collocate su una priorità media perché i requisiti di carico del progetto sono chiari ma contenuti: tempi di risposta sotto il secondo in oltre il 95% delle chiamate con 300 client concorrenti e un limite di 1000 utenti o elementi caricati. Mantenere questo attributo su una fascia media evita di complicare inutilmente l'architettura per gestire volumi di traffico molto superiori a quelli previsti.  
* **Compatibility (Compatibilità)**   
  La compatibilità ha una priorità media perché il sistema deve funzionare regolarmente sui dispositivi degli utenti, convivendo senza conflitti con le altre applicazioni e usando in modo corretto risorse condivise come geolocalizzazione, fotocamera e galleria. A questo si aggiunge la necessità di mantenere una comunicazione ordinata tra front-end e back-end e di leggere correttamente i dati provenienti da Open-Meteo API e dal servizio cartografico.  
* **Safety (Sicurezza fisica)**   
  Dato che le missioni si svolgono sul territorio reale, esistono rischi legati a luoghi pericolosi o privati, tempi limite troppo stretti nel traffico o foto che riprendono estranei senza permesso. Il sistema riduce questi rischi tramite il controllo preventivo degli admin, che approvano ogni missione creata o modificata, possono rifiutarla motivando la scelta o eliminarla dopo la pubblicazione. La priorità resta media perché la sicurezza fisica viene gestita a livello procedurale attraverso la moderazione umana, e non tramite sistemi automatizzati di controllo diretto sul territorio.

**Priorità Bassa**   
In questa fascia rientrano gli obiettivi lasciati volontariamente in secondo piano, per mantenere il progetto semplice e centrato sulle funzioni attuali:

* **Flexibility (Flessibilità)**   
  La flessibilità ha la priorità più bassa perché le funzionalità del sistema sono già state definite dal Pacchetto E e dai confini del progetto. Sebbene alcune scelte architetturali facilitino eventuali aggiornamenti futuri, il sistema non deve adattarsi a scenari sempre nuovi o a grandi espansioni. Assegnare una priorità bassa rende esplicita la scelta di mantenere un'architettura semplice, ordinata e rapida da sviluppare, evitando di investire risorse su estensioni non previste.

**Panoramica e stile architetturale**

**Architetture valutate**  
prima di definire l'architettura finale di SideQuest, sono stati confrontati i principali stili architetturali analizzati durante il corso di ingegneria del software, tenendo conto dei vincoli di progetto (Front-end e Back-end separati) e del carico di utenti previsto (300 client concorrenti, fino a 1000 utenti).

* Architettura Client-server 2-Tier **(bocciata):**  
- **PRO:**

  ha solo 2 parti, il sistema dell'utente e il database. Questo stile di architettura lo rende incredibilmente veloce da costruire richiedendo un minor utilizzo di codice iniziale, effettuando pochissimi passaggi di rete poiché il sistema richiede dati direttamente al database di conseguenza le risposte sono rapide e istantanee.

- **CONTRO:**

  il sistema comunica direttamente con il database, creando un grave rischio per la sicurezza della comunicazione tra utente e Database. un Utente esperto potrebbe spiare il codice sul proprio dispositivo. Su SideQuest potrebbe così scoprire Missioni segrete a Tempo, Tempo Limite o leggere Codice di Accesso.

- **CONCLUSIONE:**

  in conclusione l'architettura client-server 2-Tier è stata **bocciata** perché viola il vincolo di avere un back-end separato dal front-end. inoltre mette a rischio la sicurezza del sistema. elementi delicati come Missioni segrete a Tempo, Tempo Limite o leggere Codice di Accesso devono restare sempre nascosti e protetti sul server.

* Architettura Repository **(bocciata):**  
- **PRO:**

  Centralizza tutti i dati in un unico archivio condiviso, facilitando la condivisione delle informazioni tra sottosistemi, la gestione centralizzata di backup e consistenza e l'assenza di repliche da sincronizzare. 

- **CONTRO:**

  I sottosistemi cooperano indirettamente leggendo e scrivendo sullo stesso archivio, generando un forte accoppiamento rispetto allo schema dati: una modifica alla struttura del database si propaga facilmente a tutti i moduli che vi accedono. Inoltre, uno stile Repository puro non definisce uno strato applicativo dedicato all'orchestrazione dei flussi, rendendo più complessa la gestione uniforme di autorizzazioni, notifiche in tempo reale e logiche di dominio come il mascheramento degli obiettivi segreti.

- **CONCLUSIONE**

  in conclusione l'architettura Repository è stata **bocciata** perche sebbene SideQuest utilizzi un database centrale per la persistenza, adottare lo stile Repository come architettura primaria introdurrebbe un accoppiamento eccessivo sullo schema dati e non garantirebbe una separazione netta tra presentazione, logica di controllo e persistenza.


* Architettura a Microservizi **(bocciata):**  
- **PRO:** 

  Il sistema viene diviso in tanti piccoli servizi indipendenti, ognuno con un compito preciso in questo modo è possibile aggiungere una singola funzione (come ad esempio le notifiche) senza fermare il resto dell’applicazione. inoltre e possibile dare più risorse al servizio più usato in quel momento evitando sprechi.

- **CONTRO:**

  Dividere il sistema in tanti servizi rende difficile garantire che tutti i dati siano **aggiornati nello stesso istante**. Su elementi delicati come il Tempo Limite si rischiano ritardi o informazioni non allineate. Servono inoltre strumenti di controllo avanzati per accorgersi subito se una parte del sistema smette di rispondere.  

- **CONCLUSIONE**

  In conclusione l'architettura a Microservizi è stata **bocciata** poiché i microservizi servono a piattaforme enormi, non a un'app di dimensioni contenute come SideQuest. Dividere tutto in tanti moduli toglierebbe tempo prezioso alla creazione delle funzioni principali aumentando il rischio di errori e ritardi senza portare reali benefici. 

* Architettura Serverless **(bocciata)**  
- **PRO:**

  il sistema non richiede di installare, aggiornare o gestire un server fisico, perché l’intera infrastruttura viene gestita in automatico da un servizio cloud esterno. In questo modo è possibile concentrarsi solo sul codice delle singole funzioni del programma. inoltre se arrivano molti utenti nello stesso momento, la potenza del sistema può aumentare da sola senza alcun intervento diretto manuale.

- **CONTRO:** 

  L’applicazione resta legata in modo stretto a un unico fornitore esterno, quindi renderebbe lo spostamento del progetto altrove estremamente difficile e costoso, oltre al problema che testare il sistema e cercare eventuali errori o bug risulta estremamente più scomodo e lento.

- **CONCLUSIONE**

  In conclusione, l'architettura Serverless è stata **bocciata** perché lega troppo il progetto a un singolo fornitore cloud (vendor lock-in) e rende molto più scomodi il testing in locale e la gestione delle notifiche in tempo reale. Inoltre si adatta male al vincolo di containerizzare l'applicazione con Docker per poterla avviare e dimostrare facilmente su qualsiasi macchina


  

* Architettura Client-server 3-tier \+ Monolite Modulare a Strati **(PROMOSSA)**  
- **PRO:**

  il sistema separa in modo netto l’interfaccia utente, la logica del server e il database, cosi il client non tocca mai i dati direttamente il codice interno e diviso in strati ordinati, semplici da testare e da avviare inoltre l’uso di un unico database garantisce che elementi come il Tempo Limite restino sempre precisi e coerenti.

- **CONTRO:**

  Tutti i dati del programma passano da un unico database centrale, che sotto carichi di lavoro enormi potrebbe rallentare e diventare un punto critico. inoltre se il traffico dovesse crescere moltissimo sarebbe necessario replicare l’intero back-end invece di potenziare il solo modulo specifico. Su piattaforme giganti risulta quindi meno flessibile rispetto ai microservizi.  

- **CONCLUSIONE**

  In conclusione l'architettura Client-Server 3-Tier \+ Monolite Modulare a Strati è stata **promossa** perché rispetta tutti i vincoli del progetto: separa Front-end e Back-end, protegge i dati sul server e si avvia facilmente tramite Docker sia in locale sia su un servizio cloud. Per il carico previsto da SideQuest (fino a 1000 utenti), i suoi limiti non rappresentano un problema e offre il miglior equilibrio tra sicurezza, ordine e semplicità.  

​Per lo sviluppo del progetto **SideQuest**, l'architettura del sistema è stata progettata secondo due prospettive complementari: la **struttura globale** del sistema, organizzata secondo un modello **Client-Server a 3-Tier**, e l'**organizzazione interna del Back-end**, strutturata come un **Monolite Modulare a Strati (Layered)**.

**​Architettura Globale: Modello a 3-Tier (Client-Server)**

Il sistema adotta un'architettura 3-Tier, che separa in modo netto la presentazione, la logica applicativa e la persistenza dei dati. Ogni livello è indipendente e comunica solo con il livello adiacente tramite interfacce ben definite:

* ​**Tier 1 \- Presentation (Front-end Android):** coincide con l'applicazione mobile nativa Android usata dagli utenti. Si occupa esclusivamente del rendering delle schermate, dell'interazione touch, della mappa interattiva, dell'accesso a fotocamera/galleria per le prove fotografiche e dei servizi di localizzazione del dispositivo (con selezione manuale su mappa o indirizzo come alternativa). Gestisce solo la logica di presentazione, delega tutta la logica di dominio e i controlli di sicurezza al Tier 2 e non accede mai direttamente al database.  
* ​**Tier 2 \- Application Logic (Back-end):** è il motore centrale di SideQuest e funziona in modo indipendente dal Front-end. Applica tutte le regole di dominio e di sicurezza: gestisce i ruoli (Visitatore, Cliente, Admin), verifica la fascia d'età e i codici di accesso delle missioni private, calcola il timer autorevole delle missioni segrete a tempo, coordina la verifica delle prove (automatica e manuale), invia le notifiche in tempo reale e gestisce la cache delle chiamate verso Meteo API. Agisce inoltre come unico mediatore verso il Tier 3\.  
* ​**Tier 3 \- Data & Storage (Persistenza):** garantisce la conservazione sicura e permanente dei dati. Comprende il database relazionale (per account, missioni, tappe, obiettivi, stati di progresso, timer e notifiche) e lo spazio di archiviazione per le immagini inviate come prove fotografiche. Comunica esclusivamente con il Tier 2 su canali protetti.

### **​Architettura Interna del Back-end (Tier 2 \- Application Logic): Monolite Modulare a Strati**

All'interno del Tier 2, la logica applicativa (Sviluppata in un linguaggio Object-Oriented) e organizzata come un Monolite Modulare a strati di tipo chiuso, in cui ogni strato comunica esclusivamente con quello sottostante:

* ​**Strato API (Controller Layer):** riceve le richieste provenienti dal Tier 1, controlla la validità formale degli input, invoca la logica applicativa e restituisce le risposte formattate.  
* ​**Strato Business Logic (Service Layer):** contiene il cuore funzionale del sistema, suddiviso in moduli coesi e indipendenti tra loro (Account e Sicurezza, Missioni e Percorsi, Esecuzione e Tempo Limite, Verifica Prove, Notifiche  e Meteo)  
* **Strato di Accesso ai Dati (Data Access Layer):** è responsabile della comunicazione con il Tier 3 e con i servizi esterni interrogati lato server, isola la logica di business dai dettagli del DBMS e dei protocolli esterni. Comprende le classi DAO (Data Access Object) per le operazioni sul database (creazione, lettura, aggiornamento, cancellazione) e il componente di gestione file per il salvataggio e il recupero delle prove fotografiche e le chiamate verso Open-Meteo.

### **Architettura dei componenti e responsabilità**
Il sistema è organizzato in quattro macro-aree funzionali: l'applicazione client mobile, il back-end applicativo modulare, lo strato di persistenza e i servizi esterni integrati.

### **Front-end (App Mobile Android)**

L'applicazione nativa Android, eseguita sul dispositivo dell'utente, separa la gestione dell'interfaccia dalla logica di comunicazione e dall'accesso all'hardware tramite un'organizzazione interna.

* **Interfaccia Utente (VIEW):** gestisce il rendering delle schermate e la navigazione condizionata dal ruolo (Ricerca, Area Personale, Notifiche e Profilo per il Cliente; Ricerca ed Area Personale per l'Admin; sola Ricerca per il Visitatore). Mostra la mappa interattiva, i dati meteo con la dicitura obbligatoria "Weather data by Open-Meteo.com" e il conto alla rovescia sincronizzato con il server.  
* **Logica Di Presentazione (ViewModel):** mantiene lo stato delle schermate, applica le validazioni sintattiche preliminari sui campi di input (es. lunghezza massima, campi obbligatori, coerenza della fascia d'età e del timer) e aggiorna reattivamente la UI alla ricezione di risposte o notifiche live.  
* **Client di Rete e Canale Live:** incapsula le chiamate verso gli endpoint del Back-end, gestisce la serializzazione dei dati, intercetta esiti ed errori applicativi e rete o di connettività e mantiene attivo il canale asincrono per ricevere le notifiche in tempo reale.  
* **Gestione di Risorse:** coordina l'accesso a fotocamera e galleria per l'acquisizione delle prove fotografiche e interroga i servizi di localizzazione Android, attivando la selezione manuale su mappa o l'inserimento di un indirizzo in caso di permesso negato.

**Back-end (Applicazione Server Modulare)**                                                                                                 Il Back-end costituisce il nucleo indipendente del sistema, concentra tutta la logica di dominio e opera come unico intermediario autorizzato verso la persistenza. Al suo interno le responsabilità sono ripartite tra un punto di ingresso, sei moduli di dominio coesi e un componente di accesso ai dati.

* **Interfaccia (Controller):** espone gli endpoint di rete verso l'app Android e gestisce il canale per l'inoltro delle notifiche. Riceve le richieste, esegue la validazione formale degli input, verifica autenticazione e permessi di base, instrada ogni operazione al modulo di dominio competente e restituisce risposte strutturate ad errori applicativi o di rete chiari.  
* ​**Modulo Account e Sicurezza:** gestisce registrazione (controllando unicità di email e nome utente senza spazi, password da 8 a 20 caratteri con almeno una maiuscola e un carattere speciale, data di nascita non modificabile), login, logout e modifica del profilo (nome utente, password, biografia). Tutela i dati personali in conformità al GDPR e applica i controlli autorizzativi lato server: blocca le operazioni riservate ai Visitatori, filtra le missioni fuori Fascia d'Età e verifica il Codice di Accesso delle missioni private.  
* **Modulo Missioni e Percorsi:** governa creazione, modifica ed eliminazione completa di missioni, Tappe e Obiettivi. Impedisce la modifica della modalità e di qualsiasi missione già accettata da almeno un partecipante, generando una nuova richiesta di approvazione a ogni modifica consentita. Gestisce lo Stato di Pubblicazione (in attesa, pubblicata, rifiutata), le operazioni di moderazione degli Admin (approvazione con eventuale assegnazione del Grado di Sfida, rifiuto motivato, eliminazione), nonché ricerca, filtri (parole chiave, categoria, modalità, disponibilità) e ordinamento per distanza geografica.  
* **Modulo Esecuzione e Tempo Limite:** gestisce accettazione e abbandono delle missioni, impedendo all'autore di accettare una propria missione e bloccando la riaccettazione di missioni in corso, completate, fallite o di Missioni Segrete a Tempo abbandonate (consentendo la riaccettazione solo per missioni ordinarie abbandonate). Mantiene lo Stato di Progresso soggettivo per ciascun partecipante, calcola in modo autorevole lato server il Tempo Limite (da 1 minuto a 99 ore e 59 minuti, default 1 ora), rileva le scadenze e nasconde i dettagli degli obiettivi e delle tappe successive alla prima nelle Missioni Segrete a Tempo fino al loro effettivo sblocco.  
* **Modulo Verifica Prove:**gestisce l'invio di Prove testuali o fotografiche (anche multiple per lo stesso obiettivo, bloccando nuovi invii dopo la scadenza del timer) e coordina la verifica mista. Per le prove testuali dotate di risposta predefinita esegue il confronto automatico e, in caso di mancata corrispondenza, instrada comunque la prova alla Verifica Manuale dell'autore; per le prove fotografiche impone sempre la Verifica Manuale, consentendo la valutazione delle prove già inviate anche dopo la scadenza della missione. Al superamento di tutti gli obiettivi contrassegna la missione come completata, calcola il Grado di Sfida medio (A–E) e aggiorna le ricompense del Cliente.  
* **Modulo Notifiche:** genera, rende persistenti e inoltra in tempo reale le notifiche per tutti gli eventi rilevanti (esito della richiesta di approvazione, accettazione di una missione, richiesta di verifica prova, variazione di stato della missione, esito della verifica). Mantiene lo storico consultabile nella sezione dedicata.  
* **Modulo Meteo:** coordina il recupero delle condizioni attuali e delle previsioni settimanali per le tappe georeferenziate. gestisce una cache lato server di 30 minuti (indicizzata su coordinate geografiche arrotondate per riutilizzare i dati nella stessa area) e gestisce errori di rete o timeout restituendo un avviso non bloccante ("Dati meteo temporaneamente non disponibili").  
* **Accesso ai Dati e Gestione Media:** isola i moduli di dominio dai dettagli tecnici della persistenza e dai servizi esterni. Le classi DAO incapsulano le operazioni verso il database relazionale; il gestore media si occupa di salvataggio, recupero e cancellazione sicura dei file immagine relativi alle prove fotografiche.

**Persistenza (Database Relazionale e File Storage)**

Assicura la conservazione permanente e consistente (ACID) di account, missioni, categorie, tappe, obiettivi, partecipazioni (con i riferimenti temporali autorevoli del timer), prove e notifiche. Le immagini inviate come prove fotografiche sono memorizzate in uno spazio di archiviazione file separato dalle tabelle relazionali, accessibile esclusivamente dal Back-end.

**Servizi Esterni**  
Comprende i servizi di terze parti esterni al nucleo applicativo: Open-Meteo API (interrogata dal Back-end), il servizio cartografico per il rendering della mappa, i servizi di localizzazione nativi Android (utilizzati dal client con fallback manuale) e un servizio di Geocoding, utilizzato per convertire in coordinate geografiche gli indirizzi inseriti testualmente dall'utente (sia nella creazione di una tappa sia come alternativa manuale nella ricerca per vicinanza).

**Criteri di design adottati**

La decomposizione del sistema nei componenti descritti risponde a quattro criteri progettuali:

* **Alta Coesione e Basso Accoppiamento (Single Responsibility Principle):** ogni modulo del Back-end incapsula una specifica area del dominio (ad esempio Verifica Prove non gestisce autenticazione né interrogazioni meteo). L'adozione del componente DAO disaccoppia inoltre la logica applicativa dal DBMS, confinando in un unico punto eventuali modifiche allo schema o al motore di persistenza.  
* **Autorità e Sicurezza Lato Server (Server-Side Authority):** il client Android è trattato come un ambiente non fidato. Tutti i controlli critici (verifica dei ruoli, filtro per Fascia d'Età, validazione del Codice di Accesso, mascheramento di obiettivi e tappe nelle Missioni Segrete a Tempo, risposta della Verifica Automatica e calcolo del Tempo Limite) sono eseguiti nel Back-end prima che i dati vengano trasmessi al dispositivo.  
* **Isolamento dei Servizi Esterni e Graceful Degradation:** le dipendenze di terze parti sono confinate dietro interfacce dedicate. In caso di indisponibilità di Open-Meteo API o di rifiuto del permesso di geolocalizzazione, il sistema degrada in modo controllato senza interrompere il flusso applicativo, garantendo sempre la continuità nella consultazione e nello svolgimento delle missioni.  
* **Progettazione Orientata all'Evoluzione:** la netta separazione tra client, moduli di dominio e persistenza permette di introdurre in futuro estensioni già individuate in analisi (come le notifiche per gli Admin, un sistema di segnalazioni o il supporto multilingue) intervenendo localmente sui moduli interessati senza stravolgere il nucleo applicativo.

**Comunicazione tra i componenti**

* **Flusso Applicativo interno:** l'app Android interagisce esclusivamente con l'Interfaccia API del Back-end tramite rete, senza mai accedere direttamente al database o al file storage. All'interno del Back-end, il Controller delega sempre l'esecuzione ai moduli di dominio competenti e non interroga direttamente i DAO. Questa distinzione mantiene chiari i confini di responsabilità, previene aggiramenti delle regole e facilita il testing unitario in isolamento.  
* **Integrazione con i servizi esterni:** per bilanciare reattività e controllo dei limiti d'uso, le integrazioni esterne sono ripartite in base alla loro natura. L'app Android dialoga direttamente con i servizi di localizzazione del dispositivo e con il servizio cartografico per garantire fluidità nella consultazione della mappa; al contrario, le richieste verso Open-Meteo API transitano esclusivamente dal Modulo Meteo nel Back-end (che delega materialmente la chiamata HTTPS al client/adapter dello strato inferiore), così da evitare chiamate ridondanti dai singoli dispositivi e proteggere il sistema dai rate limit.

**Analisi Trade-offs**

* **Sicurezza e Autorità Server vs. Semplicità e Latenza:** concentrare tutti i controlli critici nel Back-end (filtri per età, codice privato, Tempo Limite autorevole, svelamento progressivo delle tappe) richiede più scambi di rete rispetto a verifiche locali. Si privilegiano Security e Reliability (entrambe a priorità medio-alta) per impedire che la manipolazione dell'orologio locale o l'ispezione del client possano compromettere le regole di gioco.  
* **Semplicità di Sviluppo e Manutenibilità vs. Scalabilità Estrema:** adottare un Back-end monolitico modulare anziché microservizi rinuncia alla scalabilità indipendente dei singoli moduli sotto carichi molto elevati. Il compromesso è coerente con i requisiti di Performance Efficiency (priorità media), che fissano un carico massimo di 300 client concorrenti e 1000 utenti, pienamente sostenibile senza introdurre complessità distribuita a scapito della Maintainability (priorità medio-alta).  
* ​**Consistenza Forte (ACID) vs. Scalabilità Orizzontale dei Dati:** un database relazionale centralizzato limita la distribuzione orizzontale nativa rispetto a soluzioni NoSQL, ma garantisce transazioni atomiche e integrità referenziale. In SideQuest questo è indispensabile per operazioni composite quali l'approvazione dell'ultima prova con contestuale aggiornamento delle ricompense, oppure l'abbandono o l'eliminazione di una missione con rimozione coordinata di tutte le prove associate.  
* **​Safety (Moderazione Umana) vs. Immediatezza di Pubblicazione:** sottoporre ogni missione creata o modificata all'approvazione preventiva di un Admin introduce un'attesa prima della pubblicazione. Si accetta questo ritardo per tutelare la Safety (priorità media) sul territorio reale, prevenendo obiettivi pericolosi, accessi a proprietà private o tempi limite irrealistici.  
* **​Efficienza e Rispetto dei Limiti API vs. Dato Meteo Istantaneo:** la cache lato server di 30 minuti su Open-Meteo API comporta un possibile scostamento massimo di mezz'ora rispetto al dato in tempo reale, ma abbatte la latenza e protegge l'applicazione dal superamento delle soglie d'uso gratuite in caso di più utenti nella stessa area.

## **​2.b Scelte architetturali, tecnologiche e modalità di comunicazione**

### **Scelte tecnologiche**

​Le tecnologie adottate per ciascuna macro-area del sistema sono state selezionate valutando coerenza con i vincoli del progetto, maturità dell'ecosistema, facilità di testing e allineamento con gli attributi di qualità definiti nella sezione precedente.

* **Back-end \- Java e Spring Boot:** La logica applicativa lato server è implementata in Java mediante il framework Spring Boot. L'adozione dello stesso linguaggio sia sul Back-end sia sull'app Android riduce il carico cognitivo del team, favorisce la condivisione dei modelli dati (DTO e regole di validazione) e soddisfa pienamente il vincolo di sviluppo orientato agli oggetti. Spring Boot offre inoltre un supporto integrato per tutti i meccanismi richiesti da SideQuest: esposizione di endpoint REST, autenticazione e controllo accessi, persistenza relazionale, esecuzione periodica asincrona per il controllo delle scadenze del Tempo Limite, gestione della cache in memoria di 30 minuti per Open-Meteo e piena compatibilità con JUnit 5/Mockito e SonarQube. Come alternative sono stati valutati Node.js (con Express) e Python (con Django): il primo è stato scartato per l'assenza di tipizzazione statica nativa (senza introdurre TypeScript) e per una struttura orientata agli oggetti meno rigorosa rispetto a Java; il secondo avrebbe costretto il team a gestire due linguaggi distinti tra client e server, aumentando la complessità di manutenzione e riducendo l'omogeneità dei modelli e dei test.  
* **Front-end \- App Mobile Nativa Android in Java:** L'interfaccia utente è sviluppata nativamente per Android in Java, organizzata secondo il pattern MVVM (Model-View-ViewModel) tramite i componenti AndroidX Jetpack (ViewModel, LiveData e layout XML con ViewBinding), così da separare la logica di presentazione dal rendering delle schermate e mantenere l'interfaccia semplice e intuitiva. La comunicazione di rete è gestita tramite Retrofit 2 e OkHttp, che eseguono le richieste su thread in background evitando il blocco del Main/UI Thread. Per la mappa interattiva viene impiegata la libreria open-source OSMDroid basata su dati cartografici OpenStreetMap, nel rispetto delle relative attribuzioni e condizioni d'uso; la posizione dell'utente è acquisita tramite i servizi di localizzazione nativi Android, con fallback automatico alla selezione manuale su mappa o indirizzo in caso di rifiuto del permesso. In alternativa sono state valutate una Web Single Page Application (es. React o Angular) e un'app cross-platform (es. Flutter). Poiché il progetto riguarda esclusivamente Ingegneria del Software e SideQuest è pensato per l'uso in mobilità sul territorio, l'app nativa Android garantisce un'integrazione più diretta e affidabile con le risorse del dispositivo (fotocamera, galleria e geolocalizzazione) rispetto al browser; Flutter è stato invece scartato per non introdurre un linguaggio aggiuntivo e mantenere lo stack interamente omogeneo in Java.  
* **Persistenza e Storage Media \- PostgreSQL e Volume File Dedicato: ​**Per la memorizzazione persistente dei dati strutturati è stato scelto PostgreSQL, database relazionale open-source che garantisce transazioni ACID, integrità referenziale rigorosa (chiavi esterne, vincoli CHECK, tipi enumerativi per stati di pubblicazione, stati di progresso e gradi di sfida A-E) e pieno supporto al calcolo delle distanze geografiche necessarie per il filtraggio e l'ordinamento delle missioni vicine alla posizione. Le immagini inviate come prove fotografiche non vengono memorizzate come BLOB all'interno delle tabelle relazionali (per non degradare le prestazioni del database), ma salvate su un volume file dedicato gestito esclusivamente dal Back-end, conservando su PostgreSQL soltanto i metadati e il riferimento al file. Come alternativa sono stati valutati i database NoSQL orientati ai documenti (es. MongoDB), ma sono stati scartati perché il dominio di SideQuest è fortemente relazionale (utenti, missioni, tappe, obiettivi, partecipazioni, prove e notifiche) e richiede atomicità forte su operazioni composite; allo stesso modo, servizi esterni di object storage proprietari (es. Amazon S3) sono stati esclusi per non introdurre dipendenze da account cloud di terze parti durante l'esecuzione locale.  
* **Infrastruttura e Deployment \- Docker e Docker Compose:** L'intero lato server (Back-end e Database) è containerizzato mediante Docker e orchestrato tramite Docker Compose, rispettando il vincolo di containerizzazione e garantendo un avvio riproducibile su qualsiasi macchina in pochi minuti. L'uso di variabili d'ambiente esternalizzate (.env) consente di trasferire la stessa configurazione da un ambiente locale a un'istanza su public cloud (es. una macchina virtuale AWS EC2) senza modificare il codice sorgente.

### **Modalità e protocolli di comunicazione tra i componenti**

La comunicazione tra le parti del sistema utilizza protocolli standard scelti in base alla direzione del flusso, ai vincoli di sicurezza e ai requisiti di aggiornamento in tempo reale.

**Interazione tra App Android e Back-end**  
​La comunicazione per tutte le operazioni applicative tra l'app Android e il Back-end (autenticazione, esplorazione e ricerca delle missioni, creazione e moderazione, accettazione, invio e valutazione delle prove, consultazione dello storico notifiche) si basa su **API REST** esposte su protocollo **HTTPS**.  
​In un'architettura **REST** (Representational State Transfer), ogni concetto principale del sistema (come un account, una missione, una tappa o una prova) è modellato come una **risorsa** raggiungibile attraverso un indirizzo univoco sul server. La comunicazione è di tipo stateless: ogni richiesta inviata dall'app contiene già tutte le informazioni necessarie affinché il server possa identificarla e gestirla, senza dover mantenere in memoria una sessione di rete legata alla singola connessione. Tutte le chiamate viaggiano su **HTTPS** (HTTP cifrato tramite protocollo TLS), così da impedire l'intercettazione o la modifica dei dati personali e delle credenziali lungo la rete. Per lo scambio dei dati strutturati viene adottato il formato **JSON** (JavaScript Object Notation), uno standard testuale leggero basato su coppie chiave-valore. È stato preferito a formati più verbosi come XML perché riduce il traffico dati su rete mobile ed è facilmente convertibile in oggetti Java sia sul dispositivo Android sia sul server.

**Implementazione lato Client (Android)**  
Sul dispositivo mobile la comunicazione di rete non viene gestita scrivendo manualmente connessioni socket o richieste HTTP a basso livello, ma attraverso due librerie Java consolidate e complementari:

* **OkHttp** è il motore di rete vero e proprio: gestisce le connessioni HTTPS, applica i timeout per evitare attese infinite quando la connessione mobile è assente o instabile e riutilizza in modo efficiente le connessioni aperte. Permette inoltre di configurare degli Interceptor, ovvero filtri automatici che allegano in modo trasparente il token di autenticazione a ogni richiesta in uscita senza dover ripetere quel codice in ogni schermata.  
* **Retrofit** è una libreria di livello superiore che lavora sopra OkHttp e traduce la comunicazione di rete in normali chiamate a metodi Java. Gli sviluppatori definiscono un'interfaccia Java in cui ogni metodo rappresenta un'operazione verso il Back-end (ad esempio creare una missione o inviare una prova).

**Implementazione lato Server (Back-end)**  
Sul lato server il punto di accesso delle richieste è costituito dai Controller. Un Controller non contiene la logica di business né interroga direttamente il database, ma svolge il ruolo di mediatore tra la rete e i moduli applicativi interni:

- Riceve la richiesta HTTP in arrivo su uno specifico endpoint e legge i parametri o il corpo JSON.  
- Converte automaticamente il JSON ricevuto in un oggetto Java dedicato allo scambio dati, chiamato **DTO** (Data Transfer Object), verificando subito che i campi obbligatori siano presenti e formalmente corretti.  
- ​Passa i dati al modulo di dominio competente, che applica le regole applicative e i controlli di sicurezza.  
- ​Riceve il risultato dal modulo di dominio, lo incapsula in un DTO di risposta e lo trasforma nuovamente in JSON da inviare all'app Android insieme al relativo codice di stato HTTP.

L'uso dei **DTO** è particolarmente importante per la sicurezza di SideQuest: anziché inviare all'app gli oggetti completi salvati sul database, il Back-end costruisce risposte su misura che escludono a priori qualsiasi dato riservato.

**Semantica delle richieste: metodi HTTP e codici di stato**  
Per rendere le API prevedibili, ordinate e facili da manutenere, ogni azione sull'app viene associata a un metodo HTTP standard che dichiara l'intenzione dell'operazione sulla risorsa:

- ​**GET (Lettura):** recupera dati dal server senza modificarne lo stato, ad esempio per cercare e filtrare le missioni, aprire i dettagli di una tappa o consultare lo storico delle notifiche.  
- **POST (Creazione o azione**): invia nuovi dati al server per creare una risorsa o avviare un'operazione, come registrare un account, effettuare il login, creare una nuova missione, accettare una missione o inviare una prova di completamento.  
- ​**PUT / PATCH (Aggiornamento):** modifica una risorsa esistente, come l'aggiornamento del profilo del Cliente, la modifica di una missione non ancora accettata da partecipanti oppure l'approvazione/rifiuto di una missione da parte di un Admin o di una prova da parte dell'Autore.  
- **DELETE (Rimozione):** elimina una risorsa o interrompe una partecipazione, come la cancellazione definitiva di una missione da parte dell'Autore o dell'Admin.

​In risposta a ogni chiamata, il Controller restituisce un **codice di stato HTTP** accompagnato da un breve oggetto JSON descrittivo. Questo consente all'app Android di distinguere subito l'esito dell'operazione e mostrare all'utente un feedback mirato:

- **200 OK / 201 Created:** l'operazione è andata a buon fine 200 per letture e aggiornamenti, 201 quando è stata creata una nuova risorsa, come un nuovo account o una missione.  
- **400 Bad Request:** i dati inviati non superano la validazione formale ad esempio campi obbligatori vuoti, password che non rispetta i requisiti di complessità.  
- ​**401 Unauthorized:** l'utente non è autenticato.  
- ​**403 Forbidden:** l'utente è autenticato ma non ha i permessi per quell'azione, ad esempio un Visitatore che tenta un'operazione riservata, un Cliente fuori dalla Fascia d'Età consentita, l'inserimento di un Codice di Accesso errato o un Autore che tenta di accettare una propria missione.  
- ​**404 Not Found:** la risorsa richiesta non esiste oppure è stata eliminata.  
- **409 Conflict:** la richiesta è formalmente valida ma viola una regola legata allo stato attuale della risorsa.

**Invio e recupero delle prove fotografiche**  
​Le immagini scattate o selezionate dalla galleria come prova fotografica sono file binari di dimensioni molto maggiori rispetto ai dati testuali; codificarle dentro un normale messaggio JSON appesantirebbe inutilmente il traffico di rete e la memoria dello smartphone. Per questo motivo le prove fotografiche seguono un flusso dedicato:

- **Caricamento tramite multipart/form-data:** è una modalità standard di invio HTTP che permette di suddividere una singola richiesta in più parti distinte. Una parte trasporta i byte originali dell'immagine, mentre un'altra trasporta i metadati testuali collegati (come l'identificativo dell'obiettivo e della partecipazione). Retrofit supporta nativamente questo formato sul client Android; sul Back-end, il Controller di Spring Boot riceve il file, verifica che il formato e la dimensione siano ammessi, delega al Gestore Media il salvataggio fisico sul volume di archiviazione e salva su PostgreSQL soltanto il riferimento al file.  
- **Download autenticato delle immagini:** per tutelare la privacy dei partecipanti, le fotografie delle prove non sono esposte come file pubblici accessibili tramite un semplice link. Quando un Autore apre una prova fotografica per valutarla (o il Partecipante rivede una propria prova), l'app Android invia una richiesta GET autenticata a un endpoint dedicato del Back-end. Il Controller verifica prima i diritti di accesso tramite il modulo di sicurezza e, solo in caso positivo, legge l'immagine dal volume di archiviazione e la restituisce all'app come flusso di byte.

### **Gestione autorevole del Tempo Limite (Missioni Segrete a Tempo)** 
Per impedire che la chiusura dell'app, il cambio di dispositivo o la manipolazione dell'orologio locale dello smartphone possano estendere la durata di una Missione Segreta a Tempo, il ciclo di vita del timer è governato esclusivamente dal Back-end (Modulo Esecuzione e Tempo Limite) e persistito su PostgreSQL attraverso quattro meccanismi coordinati:

* ​**Persistenza dei riferimenti temporali in UTC:** al momento dell'accettazione di una Missione Segreta a Tempo, il Back-end rileva l'istante corrente dall'orologio del server e registra sulla tabella delle partecipazioni di PostgreSQL due timestamp in formato standard **UTC** (TIMESTAMP WITH TIME ZONE): started\_at (istante di avvio) e expires\_at (calcolato sommando a started\_at il Tempo Limite impostato dall'autore, compreso tra 1 minuto e 99 ore e 59 minuti, con default di 1 ora). L'adozione del formato UTC elimina qualsiasi ambiguità legata a fusi orari o cambi di ora legale.  
* **Calcolo del tempo residuo lato server:** a ogni richiesta dei dettagli della missione (anche dopo un riavvio dell'app o l'accesso da un altro smartphone), il Back-end calcola il tempo residuo effettivo sottraendo l'orologio corrente del server da expires\_at e lo restituisce nel DTO di risposta. L'app Android utilizza questo valore esclusivamente per aggiornare il conto alla rovescia grafico nella View, senza avere alcuna autorità sulla scadenza reale.  
* **Controllo sincrono (*on-demand*) all'invio delle prove:** prima di accettare qualsiasi prova testuale o fotografica, il Back-end verifica in modo sincrono che l'istante attuale del server sia strettamente precedente a expires\_at. Se il timer è scaduto (anche di un solo secondo e prima che sia intervenuto il controllo periodico) la richiesta viene respinta immediatamente con codice HTTP 409 Conflict e lo stato della partecipazione viene aggiornato contestualmente a SCADUTA. Coerentemente con i requisiti di dominio, restano invece consentite le valutazioni manuali da parte dell'Autore sulle prove già inviate prima della scadenza.  
* ​**Rilevazione asincrona tramite task schedulato:** per garantire che la scadenza venga registrata e notificata anche se il partecipante non interagisce più con l'app, Spring Boot esegue un task periodico in background (tramite il meccanismo @Scheduled, con cadenza regolare, ad esempio ogni minuto). Il processo interroga PostgreSQL per individuare le partecipazioni ancora in stato IN\_CORSO con expires\_at \<= NOW(), le aggiorna allo stato SCADUTA all'interno di una transazione atomica e invoca il Modulo Notifiche per generare e salvare la relativa notifica per il partecipante.

**Notifiche in tempo reale**  
​Il ​Il requisito delle notifiche di SideQuest stabilisce due condizioni fondamentali: le nuove notifiche devono comparire nell'interfaccia senza che l'utente debba ricaricare manualmente la schermata, e tutte le notifiche devono restare memorizzate per poter essere consultate anche in un momento successivo. Per aggiornare automaticamente l'app Android senza introdurre protocolli aggiuntivi, è stato adottato un meccanismo di polling periodico ottimizzato (incrementale) basato sulle stesse **API REST** su **HTTPS** già usate per il resto dell'applicazione. Con il polling periodico è l'app Android a interrogare automaticamente il Back-end a intervalli brevi e regolari (ad esempio ogni 10–15 secondi) per verificare se sono stati registrati nuovi eventi per l'utente connesso. Per evitare di scaricare ogni volta l'intero storico, ogni richiesta trasmette il riferimento temporale (timestamp) dell'ultima notifica ricevuta, in modo che il server restituisca soltanto le novità. Quando l'applicazione passa in background, il client Android sospende automaticamente il timer di polling e riattiva immediatamente una sincronizzazione al ritorno in primo piano, evitando inutili consumi di batteria e di traffico dati.

​La scelta del polling incrementale deriva dal confronto con le principali alternative architetturali per gli aggiornamenti in tempo reale:

* ​**WebSocket (bocciata):** offre una comunicazione bidirezionale a bassissima latenza, utile per scenari interattivi continui (come chat o aggiornamenti cooperativi live), ma sovradimensionata per le notifiche unidirezionali previste dal nucleo comune e dal Pacchetto E. Mantenere connessioni persistenti *stateful* per ogni dispositivo complicherebbe la gestione delle disconnessioni frequenti su rete mobile, i meccanismi di riconnessione e la semplicità dell'architettura REST stateless.  
* ​**Server-Sent Events – SSE (bocciata):** pur essendo unidirezionale e più leggero rispetto a WebSocket, richiede comunque di mantenere una connessione HTTP aperta a lungo termine per ciascun client attivo, introducendo complessità aggiuntiva nella gestione dei timeout di rete, dei proxy intermedi e dei cambi di connettività dello smartphone (es. passaggio da Wi-Fi a rete cellulare).  
* ​**Firebase Cloud Messaging – FCM (bocciata):** avrebbe introdotto una dipendenza esterna da un servizio cloud proprietario di terze parti, richiedendo chiavi e account dedicati per la configurazione e compromettendo l'obiettivo di mantenere l'intero sistema autocontenuto, facilmente avviabile in locale tramite Docker e dimostrabile senza dipendenze da infrastrutture esterne.

​Dal punto di vista prestazionale, il carico generato dal polling è pienamente compatibile con i requisiti non funzionali del sistema: nel caso peggiore di 300 client concorrenti attivi in primo piano con un intervallo di 10–15 secondi, il Back-end riceve in media tra le 20 e le 30 richieste al secondo. Trattandosi di letture leggere filtrate per utente e timestamp su colonne indicizzate di PostgreSQL (gestite tramite il connection pool HikariCP), il traffico resta facilmente sostenibile senza compromettere la soglia di risposta inferiore al secondo, garantendo al tempo stesso coerenza con la persistenza dello storico e semplicità di manutenzione e testing.

### **Accesso del Back-end alla persistenza** 
Come definito nell'architettura del sistema, l'app Android non comunica mai direttamente con il database né con lo spazio di archiviazione delle immagini. Ogni operazione di lettura, scrittura o cancellazione permanente dei dati passa esclusivamente attraverso il Back-end, tramite il componente Accesso ai Dati e Gestione.

​Per ragioni di efficienza e ordine, la persistenza di SideQuest è gestita attraverso **due canali distinti**:

* ​il **database relazionale PostgreSQL**, che conserva tutti i dati strutturati del sistema (account, missioni, categorie, tappe, obiettivi, partecipazioni con i timestamp autorevoli del Tempo Limite, metadati delle prove e storico delle notifiche).   
* ​un ​**Gestore delle prove fotografiche**, dedicato esclusivamente ai file delle immagini caricate come prove fotografiche.

**Comunicazione con il database relazionale**  
​Il dialogo tra il Back-end Java e PostgreSQL avviene interamente su una rete TCP privata gestita da Docker: la porta del database non è esposta verso l'esterno, quindi nessun dispositivo al di fuori del container del Back-end può raggiungerlo. A livello software, la comunicazione si appoggia a tre componenti standard dell'ecosistema Java e Spring Boot:

- ​**Driver JDBC di PostgreSQL:** **JDBC** (Java DataBase Connectivity) è lo standard Java che permette a un'applicazione di collegarsi a un database relazionale, inviare comandi SQL e leggerne i risultati. Il driver specifico di PostgreSQL traduce le chiamate Java nel protocollo binario di rete compreso dal server PostgreSQL, gestendo l'autenticazione e lo scambio dei dati sulla connessione TCP interna.

- ​**Spring Data JPA e Hibernate (implementazione dello strato DAO):** scrivere manualmente tutte le query SQL dentro la logica di business renderebbe il codice ripetitivo e legato al singolo database. Per questo motivo il Back-end utilizza **Spring Data JPA**, un sistema di tipo **ORM** (Object-Relational Mapping). Un ORM associa automaticamente le classi Java del dominio alle tabelle di PostgreSQL e genera le operazioni standard di lettura, inserimento, aggiornamento ed eliminazione (CRUD). In questo modo realizza concretamente lo strato DAO previsto in fase di design, isolando i moduli applicativi dai dettagli tecnici del DBMS.

- ​**Connection:** aprire e chiudere una nuova connessione di rete verso PostgreSQL a ogni richiesta di un utente è un'operazione lenta e pesante per la CPU. Per rispettare il requisito prestazionale di risposte inferiori a 1 secondo in oltre il 95% delle chiamate con 300 client concorrenti, Spring Boot impiega **HikariCP**, un gestore di connection pool ad alte prestazioni. All'avvio del Back-end, HikariCP apre in anticipo un insieme controllato di connessioni verso PostgreSQL e le mantiene pronte in memoria: quando arriva una richiesta, il Back-end prende in prestito una connessione già attiva, esegue la query in pochi millisecondi e la restituisce subito al pool per la richiesta successiva.

**​Gestione delle prove fotografiche**  
​Le fotografie inviate come prove vengono gestite dal Gestore Media attraverso le API standard di Java per il file system (java.nio.file), leggendo e scrivendo direttamente su un Volume Docker montato nel container del Back-end. Un Volume Docker è uno spazio di archiviazione gestito da Docker all'esterno del ciclo di vita del singolo container: anche se il container del Back-end viene riavviato o aggiornato, tutte le immagini salvate restano integre sul disco. ​Il salvataggio e il collegamento con il database seguono tre accorgimenti tecnici:

1. **Nomi univoci e sicurezza:** quando un'immagine arriva dal client, il Back-end non usa mai il nome file originale scelto dal dispositivo (che potrebbe causare sovrascritture o attacchi di tipo path traversal), ma genera un identificativo casuale univoco (**UUID**).  
2. **Separazione tra file e metadati:** il file binario viene scritto sul volume locale, mentre su PostgreSQL viene salvata solo una riga leggera contenente il percorso relativo del file, il tipo di immagine e il collegamento alla prova e all'obiettivo.  
3. **Coordinamento tra database:** poiché il file system non partecipa nativamente alle transazioni di PostgreSQL, il Back-end coordina esplicitamente i due sistemi. Se il salvataggio della prova su database fallisce dopo la scrittura dell'immagine su disco, una procedura di pulizia elimina immediatamente il file orfano. Allo stesso modo, quando un partecipante **abbandona una missione** (operazione che richiede la rimozione di tutte le prove inviate) oppure quando un Autore o un Admin **elimina definitivamente una missione** per ragioni di privacy, il Back-end rimuove sia i record su PostgreSQL sia i corrispondenti file fisici sul volume.

### **Integrazione con i servizi esterni**  
SideQuest integra tre servizi esterni al proprio nucleo applicativo: il servizio pubblico **Open-Meteo API** per le previsioni meteo, il servizio cartografico **OpenStreetMap** per la mappa interattiva e **API Geolocalizzazione**  per ordinare e filtrare le missioni in base alla distanza. il Back-end funge da intermediario unico verso Open-Meteo API, mentre l'app Android dialoga direttamente con il servizio cartografico e con i sensori di posizione del dispositivo. 

**Arricchimento meteo dal Back-end: Open-Meteo API**   
Per le tappe dotate di coordinate geografiche, il sistema mostra le condizioni meteo attuali e le previsioni settimanali del luogo utilizzando Open-Meteo API, un servizio pubblico gratuito che risponde in formato JSON e non richiede chiavi di accesso proprietarie per usi non commerciali. Le richieste verso questo servizio non partono mai dall'app Android, ma vengono gestite esclusivamente dal Modulo Meteo del Back-end per centralizzare la cache, evitare chiamate duplicate dai diversi smartphone e isolare il resto dell'applicazione da eventuali modifiche del servizio esterno.

**Mappa interattiva sul Client Android: OpenStreetMap**  
​La visualizzazione delle missioni georeferenziate e la scelta del luogo durante la creazione delle tappe avvengono tramite una mappa interattiva basata su OpenStreetMap. Le mappe digitali di questo tipo funzionano tramite tile cartografici, ovvero piccole immagini quadrate della cartina che vengono scaricate progressivamente via HTTPS in base alla zona inquadrata e al livello di zoom.

**Rilevamento della posizione sul Client Android: API Geolocalizzazione**  
​Per realizzare l'API Geolocalizzazione, l'applicazione si appoggia alle API native di geolocalizzazione di Android, in particolare al **Fused Location Provider**. Questo componente del sistema operativo combina automaticamente i segnali GPS, Wi-Fi e di rete cellulare del dispositivo per ottenere le coordinate dell'utente (latitudine e longitudine) in modo rapido e con un consumo ridotto di batteria. ​L'utilizzo dell'API Geolocalizzazione sul client segue tre regole precise per tutelare la privacy dell'utente e garantire sempre la continuità d'uso:

* **Consenso esplicito a runtime:** l'app non rileva mai la posizione in automatico all'avvio né traccia gli spostamenti in background. Le coordinate vengono richieste al dispositivo solo quando l'utente attiva la ricerca per vicinanza e solo dopo aver concesso esplicitamente il permesso di Android.  
* **Invio selettivo al Back-end:** una volta ottenute latitudine e longitudine, il client invia solo questi due valori come parametri della chiamata REST di ricerca. Il Modulo Missioni e Percorsi sul Back-end li utilizza al volo per filtrare e ordinare le missioni pubblicate in base alla distanza, senza salvare la posizione dell'utente nel database.  
* **Alternativa manuale garantita:** se l'utente rifiuta il permesso all'API Geolocalizzazione, se il GPS è disattivato oppure durante una dimostrazione senza spostamenti fisici sul territorio, il sistema non blocca mai la ricerca ma propone l'inserimento testuale di un indirizzo.

### **Hardware-Software Mapping**

L'Hardware-Software Mapping descrive come i diversi componenti software del sistema vengono distribuiti e messi in esecuzione sui dispositivi fisici o virtuali (chiamati **nodi**). Questa distribuzione mantiene una separazione netta tra il dispositivo dell'utente, l'infrastruttura server e i servizi esterni di terze parti.

1. **Nodo Dispositivo Android**  
   Questo nodo coincide con lo smartphone Android utilizzato dal Visitatore, dal Cliente o dall'Admin. Sul dispositivo viene installato l' apk dell'applicazione SideQuest.   
   All'interno dell'app installata girano esclusivamente i componenti lato client:  
* ​l'interfaccia grafica nativa (View) e la logica di presentazione (ViewModel);  
* ​il client di rete (Retrofit e OkHttp), che invia le chiamate REST al Back-end e gestisce il timer in background per il polling periodico delle notifiche;  
* ​la libreria cartografica OSMDroid, per mostrare la mappa interattiva e i segnaposto delle missioni;  
* ​i moduli di accesso alle risorse locali dello smartphone, ovvero l'API Geolocalizzazione nativa di Android, la fotocamera e la galleria.  
2. **Nodo Server**  
   Tutti i componenti lato server vengono eseguiti all'interno di un Host Docker, cioè una macchina su cui è installato il motore Docker.  
* ​**Container:** è un ambiente leggero e isolato che racchiude un componente software insieme a tutto ciò che gli serve per funzionare (runtime, librerie e dipendenze). In questo modo il sistema si comporta allo stesso identico modo su qualsiasi macchina, evitando errori dovuti a versioni diverse di Java o del database.​  
* **Docker Compose:** è lo strumento di orchestrazione che, tramite un singolo file di configurazione, avvia e collega automaticamente tutti i container del progetto con un unico comando.  
* **Rete interna Docker (bridge) e Volumi:** Docker crea una rete virtuale privata tra i container per farli parlare tra loro in sicurezza, e usa dei **volumi** (cartelle persistenti sul disco della macchina host) per evitare che i dati vadano persi quando un container viene spento o riavviato.  
3. **Servizi Esterni**  
   ​Si tratta di server remoti gestiti da terze parti, completamente esterni sia allo smartphone Android sia all'Host Docker di SideQuest:  
* **Server Open-Meteo API:** viene contattato via HTTPS esclusivamente dal container sidequest-backend (tramite il Modulo Meteo) per recuperare le condizioni attuali e le previsioni settimanali delle tappe georeferenziate.  
* **Server cartografici OpenStreetMap:** vengono contattati direttamente via HTTPS dal dispositivo mobile Android (tramite OSMDroid) per scaricare le immagini della mappa (tile) in base alla zona visualizzata dall'utente.

### 

### 
