Documento di Design del Sistema  
a. Descrizione dell’architettura proposta, con esplicita definizione dei principali componenti, delle rispettive responsabilità, dei criteri di design adottati e delle motivazioni alla base delle scelte effettuate.

Giorno 1:  
**2.a Panoramica e stile architetturale**

​Per lo sviluppo del progetto **SideQuest**, l'architettura del sistema è stata progettata secondo due prospettive complementari: la **struttura globale** del sistema, organizzata secondo un modello **Client-Server a 3-Tier**, e l'**organizzazione interna del Back-end**, strutturata come un **Monolite Modulare a Strati (Layered)**.

**​1. Architettura Globale: Modello a 3-Tier (Client-Server)**

​Il sistema adotta un'architettura **3-Tier (Three-Tier)**, evoluzione del modello Client-Server che separa in modo netto la presentazione, la logica applicativa e la persistenza dei dati. Ogni livello è indipendente e comunica solo con il livello adiacente tramite interfacce ben definite:

* ​**Tier 1 – Presentation (Front-end):** coincide con la *Single Page Application (SPA)* responsive usata dagli utenti. Si occupa esclusivamente del rendering delle schermate, dell'interazione utente, della mappa interattiva e dell'uso dell'API di geolocalizzazione del browser (con scelta manuale come alternativa). gestisce solo la logica di presentazione, delegando tutta la logica di dominio e i controlli di sicurezza al Tier 2 e non si collega mai direttamente al database, comunicando solo con il Tier 2\.  
* ​**Tier 2 – Application Logic (Back-end):** rappresenta il motore centrale di SideQuest e funziona in modo indipendente dal Front-end. Applica tutte le regole di dominio e di sicurezza: distingue i ruoli (**Visitatore**, **Cliente**, **Admin**), verifica la fascia d'età e i codici di accesso delle missioni private, gestisce il timer autorevole delle missioni segrete a tempo, coordina la verifica delle **Prove** (automatica e manuale), invia le notifiche in tempo reale e gestisce la cache delle chiamate verso **Open-Meteo API**. Agisce inoltre come unico mediatore verso il Tier 3\.  
* ​**Tier 3 – Data & Storage (Persistenza):** garantisce la conservazione sicura e permanente dei dati. Comprende il database (per account, missioni, tappe, obiettivi, stati di progresso, timer e notifiche) e lo spazio di archiviazione per le immagini inviate come prove fotografiche. Comunica esclusivamente con il Tier 2 su canali protetti, impedendo al client qualsiasi accesso diretto ai dati.

​**Motivazione della scelta (3-Tier vs 2-Tier):** si è scelto il modello 3-Tier scartando soluzioni 2-Tier (in cui il client accede direttamente al database). Questa scelta rispetta il vincolo di avere un Back-end autonomo, tutela la riservatezza dei dati e garantisce che i controlli critici (permessi, obiettivi nascosti, risposte automatiche e scadenza del timer) restino interamente sotto il controllo del server.

### **​2. Architettura Interna del Back-end (Tier 2): Monolite Modulare a Strati**

all'interno del Tier 2, la logica applicativa (sviluppata in un linguaggio Object-Oriented) è organizzata come un **Monolite Modulare a 3 strati (Layered Architecture)**, in cui ogni strato delega solo a quello sottostante:

* ​**Strato API (Controller Layer):** riceve le richieste provenienti dal Tier 1, controlla la validità formale degli input, invoca la logica applicativa e restituisce le risposte formattate.  
* ​**Strato Logica di Dominio (Service Layer):** contiene il cuore funzionale del sistema, suddiviso in moduli coesi e indipendenti tra loro (*Account e Sicurezza*, *Missioni e Percorsi*, *Esecuzione ecc…*)  
* **DAO (Data Access Object):** Responsabile dell’accesso ai dati nel database. Contiene metodi per l’interazione con il database, inclusi inserimenti, aggiornamenti, cancellazioni e letture. 

**Motivazione della scelta (Monolite Modulare vs Microservizi):** per il Back-end si è preferito un Monolite Modulare rispetto a un'architettura a microservizi. La divisione interna in strati e moduli garantisce già alta coesione, basso accoppiamento, facilità di manutenzione e testabilità unitaria, evitando però l'elevata complessità operativa, la latenza di rete e la gestione di transazioni distribuite tipiche dei microservizi, che risulterebbero sproporzionate rispetto al carico previsto per SideQuest (fino a 1000 utenti concorrenti).