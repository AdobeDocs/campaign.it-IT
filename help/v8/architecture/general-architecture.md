---
title: Architettura generale
description: Scopri l’architettura e i componenti di Adobe Campaign. Ulteriori informazioni sulla personalizzazione della console client e dell’ambiente.
feature: Architecture, Deployment
role: Admin, Developer
level: Beginner
exl-id: 1d9ff6c5-974d-4a8a-a0d7-641685bbe26e
TQID: 'https://experienceleague.adobe.com/j8EwT2TAYvpavC-CrlayZpNsgBhMc-bUrr1OR1s5bzw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 5b4bbd22-07a0-59e8-ada0-54a763ae2394
    internal-label: Deployment
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1220'
ht-degree: 7%
---
# Architettura generale{#general-architecture}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le operazioni eseguite dall&#39;ambiente client personalizzato, dall&#39;ambiente di sviluppo e dai contenitori di database e quali processi server eseguono Campaign per vedere in che modo l&#39;architettura distribuita fornisce scalabilità lineare del sistema da migliaia a milioni di messaggi.

>[!ENDSHADEBOX]

La tipica distribuzione della soluzione Adobe Campaign è costituita dai seguenti componenti:

* **Ambiente client personalizzato**

  Interfaccia grafica intuitiva che consente agli utenti di comunicare e tenere traccia delle offerte di marketing, creare campagne, rivedere e gestire tutte le attività, i programmi e i piani di marketing, inclusi e-mail, flussi di lavoro e pagine di destinazione, creare e gestire profili cliente e creare tipi di pubblico.

* **Ambiente di sviluppo**

  Software lato server che esegue le campagne di marketing tramite canali di comunicazione scelti, tra cui e-mail, SMS, notifiche push, direct mail, web o social, in base alle regole e ai flussi di lavoro definiti nell’interfaccia utente.

* **Contenitori database**

  Basato sulla tecnologia del database relazionale, Adobe Campaign Cloud Database memorizza tutte le informazioni, i componenti della campagna, le offerte, i flussi di lavoro e i risultati della campagna in contenitori di database.

## Ambiente client personalizzato {#client-env}

È possibile accedere all’applicazione in diversi modi: tramite interfaccia utente web, console client (rich client), accesso web (thin client) o integrazione API.

[Ulteriori informazioni sull&#39;interfaccia utente di Campaign](../start/campaign-ui.md).

## Ambiente di sviluppo {#dev-env}

Adobe Campaign è un&#39;unica piattaforma con diverse applicazioni che consente di creare un&#39;architettura aperta e scalabile. La piattaforma Adobe Campaign è scritta su un livello di applicazione flessibile ed è facilmente configurabile per soddisfare le esigenze aziendali. L&#39;architettura distribuita garantisce scalabilità lineare del sistema, da migliaia di messaggi a milioni di messaggi.

Alcuni moduli di Campaign funzionano in modo continuo, mentre altri vengono avviati occasionalmente per eseguire attività amministrative (ad esempio per configurare la connessione al database) o per eseguire un’attività ricorrente (ad esempio per consolidare le informazioni di tracciamento).

Esistono tre tipi di moduli Adobe Campaign:

* **Moduli a più istanze**: viene eseguito un singolo processo per tutte le istanze. Questo vale per i seguenti moduli: web, syslogd, trackinglogd e watchdog.
* **Moduli monoistanza**: viene eseguito un processo per istanza. Questo vale per i seguenti moduli: mta, wfserver, inMail, sms e stat.
* **Moduli di utilità**: si tratta di moduli eseguiti occasionalmente per eseguire operazioni occasionali o ricorrenti (pulizia, configurazione, download dei registri di tracciamento, ecc.).

I processi principali sono i seguenti:

* **Server applicazioni** (nlserver web): questo processo espone l&#39;intera gamma di funzionalità di Adobe Campaign tramite API di servizi Web (SOAP / HTTP + XML). Inoltre, può generare in modo dinamico le pagine web utilizzate per l’accesso basato su HTML (report, moduli web, ecc.). Per ottenere questo risultato, questo processo include un server Apache Tomcat JSP. Questo è il processo a cui si connette la console.

* **Motore flusso di lavoro** (nlserver wfserver): questo processo esegue i processi del flusso di lavoro definiti nell&#39;applicazione. Gestisce inoltre flussi di lavoro tecnici eseguiti periodicamente, tra cui:

  * **Tracciamento**: recupera e consolida i registri di tracciamento in modo da poterli recuperare dal server di reindirizzamento e creare gli indicatori aggregati utilizzati dal modulo di reporting.
  * **Pulizia**: pulisce il database, elimina i vecchi record ed evita la crescita esponenziale del database.
  * **Fatturazione**: invia un rapporto di attività per la piattaforma (dimensioni del database, numero di azioni di marketing, ecc.).

* **Server di consegna** (mta nlserver) - Adobe Campaign dispone di funzionalità di trasmissione e-mail native. Questo processo funziona come agente di trasferimento di posta SMTP (MTA). Esegue la personalizzazione &quot;uno a uno&quot; dei messaggi e ne gestisce la consegna fisica. Viene eseguito utilizzando processi di consegna e gestisce i tentativi automatici. Inoltre, quando il tracciamento è abilitato, sostituisce automaticamente gli URL in modo che puntino al server di reindirizzamento. Questo processo può gestire la personalizzazione e l’invio automatico a un router di terze parti per SMS, fax e direct mail.

* **Server di reindirizzamento** (nlserver webmdl): per la posta elettronica, Adobe Campaign gestisce automaticamente il tracciamento di aperture e clic (il tracciamento transazionale a livello di sito Web è un&#39;ulteriore possibilità). A questo scopo, gli URL incorporati nei messaggi e-mail vengono riscritti in modo da puntare a questo modulo, che registra il passaggio dell’utente Internet prima di reindirizzarlo all’URL richiesto.

  Per garantire la massima disponibilità, questo processo è completamente indipendente dal database: gli altri processi server comunicano con esso utilizzando solo chiamate SOAP (HTTP, HTTP(S) e XML). Tecnicamente, questa funzionalità viene implementata in un modulo di estensione di un server HTTP (estensione ISAPI in IIS, o un modulo Apache DSO, ecc.) ed è disponibile solo in Windows.

Sono disponibili anche altri processi più tecnici:

* **Gestione delle e-mail non recapitate** (nlserver inMail) - Questo processo consente di raccogliere automaticamente le e-mail dalle cassette postali configurate per ricevere i messaggi non recapitati restituiti in caso di errore di consegna. Questi messaggi vengono quindi sottoposti a elaborazione basata su regole per determinare i motivi della mancata consegna (destinatario sconosciuto, quota superata, ecc.) e per aggiornare lo stato di consegna nel database. Tutte queste operazioni sono completamente automatiche e preconfigurate.

* **Stato consegna SMS** (nlserver sms) - Questo processo esegue il polling del router SMS per raccogliere lo stato di avanzamento e aggiornare il database.

* **Scrittura dei messaggi di log** (nlserver syslogd) - Questo processo tecnico acquisisce i messaggi di log e le tracce generate dagli altri processi e li scrive sul disco rigido. In questo modo è possibile disporre di numerose informazioni per la diagnosi in caso di problemi.

* **Scrittura dei registri di tracciamento** (nlserver trackinglogd) - Questo processo salva su disco i registri di tracciamento generati dal processo di reindirizzamento.

* **Scrittura di eventi in entrata** (nlserver interaction): questo processo garantisce la registrazione sul disco degli eventi in entrata, nel framework di Interaction.

* **Moduli di supervisione** (watchdog nlserver): questo processo tecnico funge da processo primario che genera gli altri. Vengono inoltre monitorati e riavviati automaticamente in caso di problemi, mantenendo così il massimo tempo di attività del sistema.

* **Server delle statistiche** (nlserver stat): questo processo mantiene statistiche sul numero di connessioni, sui messaggi inviati per ogni server di posta a cui vengono inviati i messaggi, nonché sulle relative limitazioni (numero massimo di connessioni simultanee, messaggi all&#39;ora e/o per connessione). Consente inoltre di federare più istanze o computer se condividono gli stessi indirizzi IP pubblici.


## Contenitori database {#db-containers}

Nella distribuzione di [Enterprise (FFDA)](enterprise-deployment.md), il database di Adobe Campaign Cloud si basa su [!DNL Snowflake] che contiene i dati funzionali (profili, abbonamenti, contenuto, ecc.), i dati tecnici (processi e registri di consegna, registri di tracciamento, ecc.) e i dati di lavoro (acquisti, lead) della soluzione e tutti i componenti di Adobe Campaign comunicano con il database per eseguire le attività specifiche.

Puoi distribuire Adobe Campaign utilizzando il database e gli schemi predefiniti e, se necessario, estendere questo ambiente predefinito. Adobe Campaign accede a tutti i dati all’interno del data mart tramite chiamate SQL. Adobe Campaign fornisce inoltre una serie completa di strumenti ETL (Extract Transform and Load) per eseguire l’importazione e l’esportazione dei dati all’interno e all’esterno del sistema.

![Traffico tra computer client, server frontali con rilevamento e MTA, server applicazioni, database, cassetta postale di mancato recapito](assets/data-flow-diagram.png)


>[!CAUTION]
>
>Con **Campaign Managed Cloud Services**, l’ambiente e la configurazione iniziale sono stati impostati da Adobe, in base ai termini del contratto di licenza. Non ti è consentito modificare i pacchetti installati incorporati, gli schemi incorporati o i rapporti.
>
>Se hai la necessità di utilizzare un componente aggiuntivo di Campaign o una funzionalità specifica non fornita, contatta l’**Assistenza clienti di Adobe**.

## Archiviazione del database {#db-storage}

Lo spazio di archiviazione totale è suddiviso tra il database principale e il database secondario (facoltativo) di Snowflake. La posizione in cui vengono memorizzati i dati deve essere determinata al momento dell’implementazione o dell’aggiornamento, in base ai casi d’uso specifici per il cliente.

Scopri come monitorare l’utilizzo del database nella [documentazione del Pannello di controllo Campaign Campaign](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/database-monitoring/database-monitoring.html?lang=it){target="_blank"}.