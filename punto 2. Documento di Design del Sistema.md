**Introduzione**  
Il presente Documento di Design descrive l'architettura software e le scelte progettuali  
adottate per lo sviluppo del sistema SideQuest. La progettazione è stata guidata dai  
requisiti funzionali e non-funzionali specificati nel documento di progetto.

In particolare, il design copre il nucleo di funzionalità comuni (R01-R06 e il **Pacchetto E** (R19-R21) assegnatoci:

* **Account, accesso e profilo**   
* **Creazione e pubblicazione di missioni**   
* **Esplorazione e ricerca**   
* **Accettazione e gestione delle missioni a tempo**   
* **Progressi, prove e completamento**   
* **Area personale e notifiche aggiornate**  
* **Arricchimento tramite una API esterna**

**Obiettivi di design e attributi di qualità**  
Per orientare le scelte architetturali, sono stati definiti gli obiettivi di qualità del sistema facendo riferimento alle nove caratteristiche dello standard ISO/IEC 25010\. A ciascun attributo è stato assegnato un livello di priorità (alta, media o bassa), evitando di classificare ogni voce al massimo per rendere esplicite le gerarchie di valore che guidano lo sviluppo. Di seguito gli attributi sono organizzati per fasce di priorità decrescente, motivando il punteggio attribuito.

**Priorità Alta**  
In questa fascia sono inseriti gli obiettivi di qualità su cui puntiamo di più per il progetto:

* **Interaction Capability (Capacità di interazione)**  
  La Interaction Capability costituisce la priorità assoluta di SideQuest, poiché dall'analisi delle personas si è notato un pubblico fortemente eterogeneo, che spazia da docenti con poco tempo libero a content creator e studenti universitari con competenze e motivazioni differenti. L'adozione di un account unico che riunisce i ruoli di autore e partecipante impone un'interfaccia immediata e intuitiva, capace di guidare flussi articolati come la creazione di missioni a tappe e la gestione di conferme e avvisi senza indurre errori.

**Priorità Medio-Alta**  
In questa fascia rientrano gli attributi fondamentali per garantire che l'applicazione funzioni bene, protegga i dati e resti ordinata nel tempo:

* **Functional Suitability (Idoneità funzionale)**  
  Il sistema deve implementare in modo completo e corretto tutti i requisiti funzionali del nucleo comune e del Pacchetto E, rispettando fedelmente le regole di dominio (ciclo di vita di pubblicazione e progresso delle missioni, verifica mista delle prove, calcolo dei gradi di sfida, visibilità di missioni segrete e private, percorsi a tappe e integrazione meteo). Pur costituendo un prerequisito imprescindibile del prodotto, è collocata in fascia medio-alta anziché alta poiché il perimetro funzionale è stabile e ben definito, mentre le scelte architetturali più sfidanti sono guidate dall'usabilità dei flussi utente (*Interaction Capability*) e dalla protezione dei controlli lato server (*Security*).  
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
  .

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

  Centralizza tutti i dati in un unico archivio condiviso, facilitando la condivisione delle informazioni tra sottosistemi, la gestione centralizzata di backup e consistenza e l'assenza di repliche da sincronizzare. 

- **CONTRO:**

  I sottosistemi cooperano indirettamente leggendo e scrivendo sullo stesso archivio, generando un forte accoppiamento rispetto allo schema dati: una modifica alla struttura del database si propaga facilmente a tutti i moduli che vi accedono. Inoltre, uno stile Repository puro non definisce uno strato applicativo dedicato all'orchestrazione dei flussi, rendendo più complessa la gestione uniforme di autorizzazioni, notifiche in tempo reale e logiche di dominio come il mascheramento degli obiettivi segreti.

- **CONCLUSIONE**

  in conclusione l'architettura Repository è stata **bocciata** perche sebbene SideQuest utilizzi un database centrale per la persistenza, adottare lo stile Repository come architettura primaria introdurrebbe un accoppiamento eccessivo sullo schema dati e non garantirebbe una separazione netta tra presentazione, logica di controllo e persistenza.


* Architettura a Microservizi **(bocciata):**  
- **PRO:** 

  Il sistema viene diviso in tanti piccoli servizi indipendenti, ognuno con un compito preciso in questo modo è possibile aggiungere una singola funzione (come ad esempio le notifiche) senza fermare il resto dell’applicazione inoltre e possibile più risorse al servizio più usato in quel momento evitando sprechi.

- **CONTRO:**

  Dividere il sistema in tanti servizi rende difficile garantire che tutti i dati siano **aggiornati nello stesso istante**. Su elementi delicati come il Tempo LImite si rischiano ritardi o informazioni non allineate. Servono inoltre strumenti di controllo avanzati per accorgersi subito se una parte del sistema smette di rispondere.  

- **CONCLUSIONE**

  In conclusione l'architettura a Microservizi è stata **bocciata** poiché i microservizi servono a piattaforme enormi, non a un'app di dimensioni contenute come SideQuest. Dividere tutto in tanti moduli toglierebbe tempo prezioso alla creazione delle funzioni principali aumentando il rischio di errori e ritardi senza portare reali benefici. 

* Architettura Serverless **(bocciata)**  
- **PRO:**

  il sistema non richiede di installare, aggiornare o gestire un server fisico, perché l’intera infrastruttura viene gestita in automatico da un servizio cloud esterno esterno. In questo modo è possibile concentrarsi solo sul codice delle singole funzioni del programma. inoltre se arrivano molti utenti nello stesso momento, la potenza del sistema può aumentare da sola senza alcun intervento diretto manuale.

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

### **Architettura dei componenti e responsabilità**
Il sistema è organizzato in quattro macro-aree funzionali: l'applicazione client mobile, il back-end applicativo modulare, lo strato di persistenza e i servizi esterni integrati.

**Front-end (App Mobile Android)**

L'applicazione nativa Android, eseguita sul dispositivo dell'utente, separa la gestione dell'interfaccia dalla logica di comunicazione e dall'accesso all'hardware tramite un'organizzazione interna.

* **Interfaccia Utente (VIEW):** gestisce il rendering delle schermate e la navigazione condizionata dal ruolo (Ricerca, Area Personale, Notifiche e Profilo per il Cliente; Ricerca ed Area Personale per l'Admin; sola Ricerca per il Visitatore). Mostra la mappa interattiva, i dati meteo con la dicitura obbligatoria "Weather data by Open-Meteo.com" e il conto alla rovescia sincronizzato con il server.  
* **Logica Di Presentazione (ViewModel):** mantiene lo stato delle schermate, applica le validazioni sintattiche preliminari sui campi di input (es. lunghezza massima, campi obbligatori, coerenza della fascia d'età e del timer) e aggiorna reattivamente la UI alla ricezione di risposte o notifiche live.  
* **Client di Rete e Canale Live:** incapsula le chiamate verso gli endpoint del Back-end, gestisce la serializzazione dei dati, intercetta esiti ed errori applicativi e rete o di connettività e mantiene attivo il canale asincrono per ricevere le notifiche in tempo reale.  
* **Gestione di Risorse:** coordina l'accesso a fotocamera e galleria per l'acquisizione delle prove fotografiche e interroga i servizi di localizzazione Android, attivando la selezione manuale su mappa o l'inserimento di un indirizzo in caso di permesso negato.

**Back-end (Applicazione Server Modulare)**                                                                                                 Il Back-end costituisce il nucleo indipendente del sistema, concentra tutta la logica di dominio e opera come unico intermediario autorizzato verso la persistenza. Al suo interno le responsabilità sono ripartite tra un punto di ingresso, sei moduli di dominio coesi e un componente di accesso ai dati.

* **Interfaccia (Controller):** espone gli endpoint di rete verso l'app Android e gestisce il canale per l'inoltro delle notifiche. Riceve le richieste, esegue la validazione formale degli input, verifica autenticazione e permessi di base, instrada ogni operazione al modulo di dominio competente e restituisce risposte strutturate ad errori applicativi o di rete chiari.  
* ​**Modulo Account e Sicurezza:** gestisce registrazione (controllando unicità di email e nome utente senza spazi, password da 8 a 20 caratteri con almeno una maiuscola e un carattere speciale, data di nascita non modificabile), login, logout e modifica del profilo (nome utente, password, biografia). Tutela i dati personali in conformità al GDPR e applica i controlli autorizzativi lato server: blocca le operazioni riservate ai Visitatori, filtra le missioni fuori Fascia d'Età e verifica il Codice di Accesso delle missioni private.  
* **Modulo Missioni e Percorsi:** governa creazione, modifica ed eliminazione completa di missioni, Tappe e Obiettivi. Impedisce la modifica della modalità e di qualsiasi missione già accettata da almeno un partecipante, generando una nuova richiesta di approvazione a ogni modifica consentita. Gestisce lo Stato di Pubblicazione (*in attesa*, *pubblicata*, *rifiutata*), le operazioni di moderazione degli Admin (approvazione con eventuale assegnazione del Grado di Sfida, rifiuto motivato, eliminazione), nonché ricerca, filtri (parole chiave, categoria, modalità, disponibilità) e ordinamento per distanza geografica.  
* **Modulo Esecuzione e Tempo Limite:** gestisce accettazione e abbandono delle missioni, impedendo all'autore di accettare una propria missione e bloccando la riaccettazione di missioni in corso, completate, fallite o di Missioni Segrete a Tempo abbandonate (consentendo la riaccettazione solo per missioni ordinarie abbandonate). Mantiene lo Stato di Progresso soggettivo per ciascun partecipante, calcola in modo autorevole lato server il Tempo Limite (da 1 minuto a 99 ore e 59 minuti, default 1 ora), rileva le scadenze e nasconde i dettagli degli obiettivi e delle tappe successive alla prima nelle Missioni Segrete a Tempo fino al loro effettivo sblocco.  
* **Modulo Verifica Prove:**gestisce l'invio di Prove testuali o fotografiche (anche multiple per lo stesso obiettivo, bloccando nuovi invii dopo la scadenza del timer) e coordina la verifica mista. Per le prove testuali dotate di risposta predefinita esegue il confronto automatico e, in caso di mancata corrispondenza, instrada comunque la prova alla Verifica Manuale dell'autore; per le prove fotografiche impone sempre la Verifica Manuale, consentendo la valutazione delle prove già inviate anche dopo la scadenza della missione. Al superamento di tutti gli obiettivi contrassegna la missione come completata, calcola il Grado di Sfida medio (A–E) e aggiorna le ricompense del Cliente.  
* **Modulo Notifiche:** genera, rende persistenti e inoltra in tempo reale le notifiche per tutti gli eventi rilevanti (esito della richiesta di approvazione, accettazione di una missione, richiesta di verifica prova, variazione di stato della missione, esito della verifica). Mantiene lo storico consultabile nella sezione dedicata.  
* **Modulo Meteo:** interroga Open-Meteo API per le tappe georeferenziate, restituendo condizioni attuali e previsioni settimanali e gestisce errori di rete o timeout restituendo un avviso non bloccante (*"Dati meteo temporaneamente non disponibili"*).  
* **Accesso ai Dati e Gestione Media:** isola i moduli di dominio dai dettagli tecnici della persistenza. Le classi DAO incapsulano le operazioni verso il database relazionale; il gestore media si occupa di salvataggio, recupero e cancellazione sicura dei file immagine relativi alle prove fotografiche.

**Persistenza (Database Relazionale e File Storage)**

Assicura la conservazione permanente e consistente (ACID) di account, missioni, categorie, tappe, obiettivi, partecipazioni (con i riferimenti temporali autorevoli del timer), prove e notifiche. Le immagini inviate come prove fotografiche sono memorizzate in uno spazio di archiviazione file separato dalle tabelle relazionali, accessibile esclusivamente dal Back-end.

**Servizi Esterni**

Comprende i servizi di terze parti esterni al nucleo applicativo: **Open-Meteo API** (interrogata dal Back-end), il **servizio cartografico** per il rendering della mappa e i **servizi di localizzazione nativi Android** (utilizzati dal client con fallback manuale).

**Criteri di design adottati**

La decomposizione del sistema nei componenti descritti risponde a quattro criteri progettuali:

* **Alta Coesione e Basso Accoppiamento (Single Responsibility Principle):** ogni modulo del Back-end incapsula una specifica area del dominio (ad esempio *Verifica Prove* non gestisce autenticazione né interrogazioni meteo). L'adozione del componente DAO disaccoppia inoltre la logica applicativa dal DBMS, confinando in un unico punto eventuali modifiche allo schema o al motore di persistenza.  
* **Autorità e Sicurezza Lato Server (Server-Side Authority):** il client Android è trattato come un ambiente non fidato. Tutti i controlli critici (verifica dei ruoli, filtro per Fascia d'Età, validazione del Codice di Accesso, mascheramento di obiettivi e tappe nelle Missioni Segrete a Tempo, risposta della Verifica Automatica e calcolo del Tempo Limite) sono eseguiti nel Back-end prima che i dati vengano trasmessi al dispositivo.  
* **Isolamento dei Servizi Esterni e Graceful Degradation:** le dipendenze di terze parti sono confinate dietro interfacce dedicate. In caso di indisponibilità di Open-Meteo API o di rifiuto del permesso di geolocalizzazione, il sistema non si blocca o smette di funzionare in questo modo le missioni non vengono mai bloccate a causa di un errore.  
* **Progettazione Orientata all'Evoluzione:** la netta separazione tra client, moduli di dominio e persistenza permette di introdurre in futuro estensioni già individuate in analisi (come le notifiche per gli Admin, un sistema di segnalazioni o il supporto multilingue) intervenendo localmente sui moduli interessati senza stravolgere il nucleo applicativo.

**Comunicazione tra i componenti**

* **Flusso Applicativo interno:** l'app Android interagisce esclusivamente con l'Interfaccia API del Back-end tramite rete, senza mai accedere direttamente al database o al file storage. All'interno del Back-end, il Controller delega sempre l'esecuzione ai moduli di dominio competenti e non interroga direttamente i DAO. Questa distinzione mantiene chiari i confini di responsabilità, previene aggiramenti delle regole e facilita il testing unitario in isolamento.  
* **Integrazione con i servizi esterni:** per bilanciare reattività e controllo dei limiti d'uso, le integrazioni esterne sono ripartite in base alla loro natura. L'app Android dialoga direttamente con i servizi di localizzazione del dispositivo e con il servizio cartografico per garantire fluidità nella consultazione della mappa; al contrario, le richieste verso Open-Meteo API transitano esclusivamente dal Modulo Meteo nel Back-end, così da evitare chiamate ridondanti dai singoli dispositivi e proteggere il sistema dai rate limit.

**Analisi Trade-offs**

* **Sicurezza e Autorità Server vs. Semplicità e Latenza:** concentrare tutti i controlli critici nel Back-end (filtri per età, codice privato, Tempo Limite autorevole, svelamento progressivo delle tappe) richiede più scambi di rete rispetto a verifiche locali. Si privilegiano Security e Reliability (entrambe a priorità medio-alta) per impedire che la manipolazione dell'orologio locale o l'ispezione del client possano compromettere le regole di gioco.  
* **Semplicità di Sviluppo e Manutenibilità vs. Scalabilità Estrema:** adottare un Back-end monolitico modulare anziché microservizi rinuncia alla scalabilità indipendente dei singoli moduli sotto carichi molto elevati. Il compromesso è coerente con i requisiti di *Performance Efficiency* (priorità media), che fissano un carico massimo di 300 client concorrenti e 1000 utenti, pienamente sostenibile senza introdurre complessità distribuita a scapito della *Maintainability* (priorità medio-alta).  
* ​**Consistenza Forte (ACID) vs. Scalabilità Orizzontale dei Dati:** un database relazionale centralizzato limita la distribuzione orizzontale nativa rispetto a soluzioni NoSQL, ma garantisce transazioni atomiche e integrità referenziale. In SideQuest questo è indispensabile per operazioni composite quali l'approvazione dell'ultima prova con contestuale aggiornamento delle ricompense, oppure l'abbandono o l'eliminazione di una missione con rimozione coordinata di tutte le prove associate.  
* **​Safety (Moderazione Umana) vs. Immediatezza di Pubblicazione:** sottoporre ogni missione creata o modificata all'approvazione preventiva di un Admin introduce un'attesa prima della pubblicazione. Si accetta questo ritardo per tutelare la *Safety* (priorità media) sul territorio reale, prevenendo obiettivi pericolosi, accessi a proprietà private o tempi limite irrealistici.  
* **​Efficienza e Rispetto dei Limiti API vs. Dato Meteo Istantaneo:** la cache lato server di 30 minuti su Open-Meteo API comporta un possibile scostamento massimo di mezz'ora rispetto al dato in tempo reale, ma abbatte la latenza e protegge l'applicazione dal superamento delle soglie d'uso gratuite in caso di più utenti nella stessa area.

## **​2.b Scelte architetturali, tecnologiche e modalità di comunicazione**

### **Scelte tecnologiche**

​Le tecnologie adottate per ciascuna macro-area del sistema sono state selezionate valutando coerenza con i vincoli del progetto, maturità dell'ecosistema, facilità di testing e allineamento con gli attributi di qualità definiti nella sezione precedente.

* **Back-end \- Java e Spring Boot:** La logica applicativa lato server è implementata in Java mediante il framework Spring Boot. L'adozione dello stesso linguaggio sia sul Back-end sia sull'app Android riduce il carico cognitivo del team, favorisce la condivisione dei modelli dati (DTO e regole di validazione) e soddisfa pienamente il vincolo di sviluppo orientato agli oggetti. Spring Boot offre inoltre un supporto integrato per tutti i meccanismi richiesti da SideQuest: esposizione di endpoint REST, autenticazione e controllo accessi, persistenza relazionale, esecuzione periodica asincrona per il controllo delle scadenze del Tempo Limite, gestione della cache in memoria di 30 minuti per Open-Meteo e piena compatibilità con JUnit 5/Mockito e SonarQube.  
* **Front-end \- App Mobile Nativa Android in Java:** L'interfaccia utente è sviluppata nativamente per Android in Java, organizzata secondo il pattern MVVM (Model-View-ViewModel) tramite i componenti AndroidX Jetpack (ViewModel, LiveData e layout XML con ViewBinding), così da separare la logica di presentazione dal rendering delle schermate e mantenere l'interfaccia semplice e intuitiva. La comunicazione di rete è gestita tramite Retrofit 2 e OkHttp, che eseguono le richieste su thread in background evitando il blocco del Main/UI Thread. Per la mappa interattiva viene impiegata la libreria open-source OSMDroid basata su dati cartografici OpenStreetMap, nel rispetto delle relative attribuzioni e condizioni d'uso; la posizione dell'utente è acquisita tramite i servizi di localizzazione nativi Android, con fallback automatico alla selezione manuale su mappa o indirizzo in caso di rifiuto del permesso.  
* **Persistenza e Storage Media \- PostgreSQL e Volume File Dedicato:** Per la memorizzazione persistente dei dati strutturati è stato scelto PostgreSQL, database relazionale open-source che garantisce transazioni ACID, integrità referenziale rigorosa (chiavi esterne, vincoli CHECK, tipi enumerativi per stati di pubblicazione, stati di progresso e gradi di sfida A–E) e pieno supporto al calcolo delle distanze geografiche necessarie per il filtraggio e l'ordinamento delle missioni vicine alla posizione. Le immagini inviate come prove fotografiche non vengono memorizzate come BLOB all'interno delle tabelle relazionali (per non degradare le prestazioni del database), ma salvate su un volume file dedicato gestito esclusivamente dal Back-end, conservando su PostgreSQL soltanto i metadati e il riferimento al file. ​un alternativa che avevamo considerato era il database **NoSQL** (es. MongoDB) ma sono stati scartati perché il dominio di SideQuest è fortemente relazionale (utenti, missioni, tappe, obiettivi, partecipazioni, prove e notifiche) e richiede atomicità forte su operazioni composite; servizi esterni di object storage proprietari (es. **Amazon S3**) sono stati esclusi per non introdurre dipendenze da account cloud di terze parti durante l'esecuzione locale.  
* **Infrastruttura e Deployment \- Docker e Docker Compose:** L'intero lato server (Back-end e Database) è containerizzato mediante Docker e orchestrato tramite Docker Compose, rispettando il vincolo di containerizzazione e garantendo un avvio riproducibile su qualsiasi macchina in pochi minuti. L'uso di variabili d'ambiente esternalizzate (.env) consente di trasferire la stessa configurazione da un ambiente locale a un'istanza su public cloud (es. una macchina virtuale AWS EC2) senza modificare il codice sorgente.

### **Modalità e protocolli di comunicazione tra i componenti**

La comunicazione tra le parti del sistema utilizza protocolli standard scelti in base alla direzione del flusso, ai vincoli di sicurezza e ai requisiti di aggiornamento in tempo reale.

* **Notifiche in tempo reale:** Per soddisfare il requisito di comparsa automatica delle nuove notifiche senza ricaricamento manuale mantenendole comunque consultabili in seguito, il sistema affianca alla persistenza su PostgreSQL un canale push unidirezionale basato su Server-Sent Events (SSE) su HTTPS (SseEmitter su Spring Boot e client SSE tramite OkHttp su Android). Quando un evento rilevante si verifica (esito approvazione missione o esito verifica prova), il Modulo Notifiche salva la notifica nel database e, se il destinatario ha una connessione attiva, la inoltra immediatamente sullo stream SSE. In caso di disconnessione temporanea della rete mobile, alla riconnessione l'app sincronizza via REST eventuali notifiche non ancora ricevute.
