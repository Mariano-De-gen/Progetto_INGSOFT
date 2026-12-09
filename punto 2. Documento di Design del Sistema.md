**Introduzione**  
Il presente Documento di Design descrive l'architettura software e le scelte progettuali  
adottate per lo sviluppo del sistema SideQuest. La progettazione è stata guidata dai  
requisiti funzionali e non-funzionali specificati nel documento di progetto.  
​L'obiettivo di questo capitolo è motivare le scelte architetturali e tecnologiche adottate.

In particolare, il design copre le funzionalità e il **Pacchetto E** assegnatoci:

* **Account, accesso e profilo**  
* **Creazione e pubblicazione di missioni**  
* **Esplorazione e ricerca**  
* **Accettazione e gestione delle missioni a tempo**  
* **Progressi, prove e completamento**  
* **Area personale e notifiche aggiornate**  
* **Arricchimento tramite una API esterna**

**Obiettivi di design e attributi di qualità**  
Per orientare le scelte architetturali, sono stati definiti gli obiettivi di qualità del sistema facendo riferimento alle nove caratteristiche dello standard ISO/IEC 25010\. A ciascun attributo è stato assegnato un livello di priorità su una scala da 1 (Basso) a 5 (Alto), evitando di classificare ogni voce al massimo per rendere esplicite le gerarchie di valore che guidano lo sviluppo. Di seguito gli attributi sono organizzati per fasce di priorità decrescente, motivando il punteggio attribuito.

**Priorita Alta (livello 5\)**  
In questa fascia sono inseriti gli obiettivi di qualità su cui puntiamo di più per il progetto:

* **Interaction Capability (Capacità di interazione) – Livello 5/5**  
  La Interaction Capability costituisce la priorità assoluta di SideQuest, poiché dall'analisi delle personas si e notato un pubblico fortemente eterogeneo, che spazia da docenti con poco tempo libero a content creator e studenti universitari con competenze e motivazioni differenti. L'adozione di un account unico che riunisce i ruoli di autore e partecipante impone un'interfaccia immediata e intuitiva, capace di guidare flussi articolati come la creazione di missioni a tappe e la gestione di conferme e avvisi senza indurre errori.

**Priorita Medio-Alta (livello 4\)**  
In questa fascia rientrano gli attributi fondamentali per garantire che l'applicazione funzioni bene, protegga i dati e resti ordinata nel tempo:

* **Functional Suitability (Idoneità funzionale) – Livello 4/5**   
  Il sistema deve coprire in modo completo e senza errori tutte le funzionalita come la  gestione degli account, creazione e approvazione delle missioni, la ricerca su mappa, missioni segrete a tempo, invio e verifica delle prove, notifiche e dati meteo. Abbiamo percio deciso di assegnare il livello 4 invece di 5 perché il progetto ha limiti didattici precisi e lascia fuori alcune funzioni secondarie non richieste, come un sistema di segnalazioni e ban, le notifiche per gli admin o il supporto multilingue. Questo livello garantisce quindi il pieno rispetto di tutti i requisiti principali senza aggiungere funzioni non richieste.  
* **Security (Sicurezza) – Livello 4/5**  
  La sicurezza ha una priorità medio-alta perché l'applicazione conserva dati personali degli utenti, come email, password e data di nascita, che devono essere protetti. Inoltre, il back-end deve impedire che gli utenti possano aggirare i controlli dal proprio dispositivo ossia deve bloccare i visitatori nel creare o accettare le missioni, nascondere le missioni fuori fascia d'età, proteggere i codici di accesso privati, tenere nascosti gli obiettivi segreti fino all'accettazione e gestire il timer del Tempo Limite sul server. Il punteggio resta a 4 perché il sistema non gestisce pagamenti o dati particolarmente critici che richiederebbero misure di sicurezza estreme.  
* **Reliability (Affidabilità) – Livello 4/5**  
  L'affidabilità è molto importante perché l'utente usa SideQuest in movimento e non deve perdere i progressi, le prove inviate o lo stato delle missioni. Il Tempo Limite delle Missioni Segrete deve restare salvato e coerente sul server anche se si chiude e riapre l'app o si cambia dispositivo, mentre un errore del API Meteo non deve mai bloccare la visualizzazione di una missione. Il livello resta a 4 perché, non serve un'infrastruttura ridondata sempre attiva al 100%  
* **Maintainability (Manutenibilità) – Livello 4/5**  
  La manutenibilità è una tra le priorita piu alte perché un'applicazione come SideQuest può richiedere facilmente correzioni o aggiustamenti nel tempo, sia per affinare le regole delle missioni sia per adattarsi a eventuali cambiamenti dei servizi esterni, come l'API meteo o le mappe. Strutturare il software in moduli chiari, indipendenti e ben documentati aiuta a individuare subito dove intervenire in caso di problema e facilita l'eventuale aggiunta di funzioni già ipotizzate per il futuro, come le notifiche per gli admin o un sistema di segnalazioni. Non abbiamo scelto il livello 5 perché non serve un sistema pensato per cambiare continuamente struttura, ma un codice pulito e semplice da gestire.

**Priorità Media (Livello 3\)**  
In questa fascia ci sono gli obiettivi che vanno rispettati in modo adeguato ai requisiti, senza però dover introdurre soluzioni inutilmente complesse:

* **Performance Efficiency (Efficienza delle prestazioni) \- Livello 3/5**  
  Le prestazioni sono state portate al livello 3 perché i requisiti di carico del progetto sono chiari ma contenuti: tempi di risposta sotto il secondo in oltre il 95% delle chiamate con 300 client concorrenti e un limite di 1000 utenti o elementi caricati. Tenere questo attributo su un livello medio evita di complicare inutilmente l'architettura per gestire volumi di traffico molto più grandi di quelli previsti.  
* **Compatibility (Compatibilità) \- Livello 3/5**  
  La compatibilità è fissata al livello 3 perché il sistema deve funzionare regolarmente sui dispositivi degli utenti, convivendo senza conflitti con le altre applicazioni e usando in modo corretto risorse condivise come geolocalizzazione, fotocamera e galleria. A questo si aggiunge la necessità di mantenere una comunicazione ordinata tra front-end e back-end e di leggere correttamente i dati provenienti da Open-Meteo API e dal servizio cartografico.  
* **Safety (Sicurezza fisica) \- Livello 3/5**  
  Dato che le missioni si svolgono sul territorio reale, esistono rischi legati a luoghi pericolosi o privati, tempi limite troppo stretti nel traffico o foto che riprendono estranei senza permesso. Il sistema riduce questi rischi tramite il controllo preventivo degli admin, che approvano ogni missione creata o modificata, possono rifiutarla motivando la scelta o eliminarla dopo la pubblicazione. Il livello resta a 3 perché la sicurezza fisica viene gestita a livello procedurale attraverso la moderazione umana, e non tramite sistemi di controllo diretto sul territorio.

**Priorita Medio-Bassa (Livello 2\)**  
In questa fascia rientrano gli obiettivi lasciati volontariamente in secondo piano, per mantenere il progetto semplice e centrato sulle funzioni attuali:

* **Flexibility (Flessibilità) – Livello 2/5**  
  La flessibilità ha la priorità più bassa perché le funzionalità del sistema sono già gia state definite dal Pacchetto E e dai confini del progetto. Anche se alcune scelte permettono eventuali aggiornamenti futuri, il sistema non deve adattarsi a scenari sempre nuovi o a grandi espansioni. Assegnare il livello 2 rende chiara la scelta di mantenere un'architettura semplice, ordinata e facile da sviluppare, evitando di perdere tempo su modifiche future.

**Panoramica e stile architetturale**

**Architetture valutate**  
prima di definire l'architettura finale di SideQuest, sono stati confrontati i principali stili architetturali analizzati durante il corso di ingegneria del software, tenendo conto dei vincoli di progetto (Front-end e Back-end separati) e del carico di utenti previsto (300 client concorrenti, fino a 1000 utenti).

* Architettura Client-server 2-Tier **(bocciata):**  
- **PRO:**

  ha solo 2 parti, il sistema dell'utente e il database. Questo stile di architettura lo rende incredibilmente veloce da costruire richiedendo un minor utilizzo di codice iniziale, effettuando pochissimi passaggi di rete poiché il sistema richiede dati direttamente al database di conseguenza le risposta e sono rapide e istantanee.

- **CONTRO:**

  il sistema comunica direttamente con il database, creando un grave rischio per la sicurezza della comunicazione tra utente e Database. un Utente esperto potrebbe spiare il codice sul proprio dispositivo. Su SideQUest potrebbe così scoprire Missioni segrete a Tempo, Tempo Limite o leggere Codice di Accesso.

- **CONCLUSIONE:**

  in conclusione l'architettura client-server è stata **bocciata** perché viola il vincolo di avere un back-end separato dal front-end. inoltre mette a rischio la sicurezza del sistema. elementi delicati come Missioni segrete a Tempo, Tempo Limite o leggere Codice di Accesso devono restare sempre nascosti e protetti sul server.

* Architettura Repository **(bocciata):**  
- **PRO:**

  Tutti i modelli del programma leggono e scrivono su un unico archivio centrale. Questo rende molto semplice condividere le informazioni tra i vari metodi del sistema. anche la manutenzione dei dati e il controllo degli accessi sono incredibilmente facili da gestire in quanto si gestisce il tutto su un solo punto. 

- **CONTRO:**

  ogni parte del codice è legata direttamente alla struttura del database. se si cambia il nome di una tabella o si modifica un dato, si rischia di bloccare tutto il sistema a causa di un singolo errore e quindi difficile aggiornare un solo modulo senza dover rischiare l’intera app,

- **CONCLUSIONE**

  in conclusione l'architettura Repository è stata **bocciata** poiché lega troppo strettamente tutto il codice al database centrale. in questo modo ogni piccola modifica ai dati complica il lavoro sul resto del programma. per SideQuest invece serve uno strato intermedio (i DAO) che facciano da filtro e separi il sistema dal database.


* Architettura a Microservizi **(bocciata):**  
- **PRO:** 

  Il sistema viene diviso in tanti piccoli servizi indipendenti, ognuno con un compito preciso iin questo modo e possibile aggiungere una singola funzione (come ad esempio le notifiche) senza fermare il resto dell’applicazione inoltre e possibile più risorse al servizio più usato in quel momento evitando sprechi.

- **CONTRO:**

  Dividere il sistema in tanti servizi rende difficile garantire che tutti i dati siano **aggiornati nello stesso istante**. Su elementi delicati come il Tempo LImite si rischiano ritardi o informazioni non allineate. Servono inoltre strumenti di controllo avanzati per accorgersi subito se una parte del sistema smette di rispondere.  

- **CONCLUSIONE**

  In conclusione l'architettura a Microservizi è stata **bocciata** poiché i microservizi servono a piattaforme enormi, non a un'app di dimensioni contenute come SideQuest. Dividere tutto in tanti moduli toglierebbe tempo prezioso alla creazione delle funzioni principali aumentando il rischio di errori e ritardi senza portare reali benefici. 

* Architettura Serverless **(bocciata)**  
- **PRO:**

  il sistema non richiede di installare, aggironare o gestire un server fisico, perche l’intera infrastruttura viene gestira in automatico da un servizio cloud esterno esterno. In questo modo e possibile concetrarsi solo sul codice delle singole funzioni del programma. inoltre se arrivano molti utenti nello stesso momento, la potenza del sistema puo aumentare da sola senza alcun intervento diretto manuale.

- **CONTRO:** 

  L’applicazione resta legata in modo stretto a un unico fornitore esterno, quindi renderebbe lo spostamento del progetto altrove estremamente difficile e costoso, oltre al problema che testare il sistema e cercare eventuali errori o bug risulta estremamente più scomodo e lento.

- **CONCLUSIONE**

  In conclusione, l'architettura Serverless è stata **bocciata** perché lega troppo il progetto a un singolo fornitore cloud (*vendor lock-in*) e rende molto più scomodi il testing in locale e la gestione delle notifiche in tempo reale. Inoltre si adatta male al vincolo di containerizzare l'applicazione con Docker per poterla avviare e dimostrare facilmente su qualsiasi macchina


  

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

All'interno del Tier 2, la logica applicativa (Sviluppato in un linguaggio Object-Oriented) e organizzata come un Monolite Modulare a strati di tipo chiuso, in cui ogni strato comunica esclusivamente con quello sottostante:

* ​**Strato API (Controller Layer):** riceve le richieste provenienti dal Tier 1, controlla la validità formale degli input, invoca la logica applicativa e restituisce le risposte formattate.  
* ​**Strato Business Logic (Service Layer):** contiene il cuore funzionale del sistema, suddiviso in moduli coesi e indipendenti tra loro (Account e Sicurezza, Missioni e Percorsi, Esecuzione e Tempo Limite, Verifica prova, Notifiche  e Meteo)  
* **Strato di Accesso ai Dati (Data Access Layer):** è responsabile della comunicazione con il Tier 3 e isola la logica di business dai dettagli del DBMS. Comprende le classi DAO (Data Access Object) per le operazioni sul database (creazione, lettura, aggiornamento, cancellazione) e il componente di gestione file per il salvataggio e il recupero delle prove fotografiche.
