---
title: Account esterni di Campaign
description: Configura account esterni per collegare Campaign a sistemi esterni come POP3, database FDA, CRM, archiviazione e soluzioni Adobe.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2333'
ht-degree: 1%
---
# Configurare gli account esterni {#config-external-accounts}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare account esterni specifici di Campaign, account per database esterni e account che trasferiscono dati in modo da poter impostare connessioni con sistemi esterni.

>[!ENDSHADEBOX]

Adobe Campaign viene fornito con un set di account esterni predefiniti. Per impostare connessioni con sistemi esterni, puoi creare nuovi account esterni.

Gli account esterni sono utilizzati da processi tecnici quali flussi di lavoro tecnici o flussi di lavoro per campagne. Ad esempio, quando imposti un trasferimento di file in un flusso di lavoro o uno scambio di dati con un’altra applicazione (Adobe Target, Experience Manager, ecc.), devi selezionare un account esterno.

È possibile accedere ad account esterni da Adobe Campaign **[!UICONTROL Explorer]**: passare a **[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL External accounts]**.

![Elenco account esterni in Amministrazione > Piattaforma, con l&#39;account di routing di Android aperto nella scheda Generale](assets/external-accounts.png)


>[!CAUTION]
>
>* In qualità di utente di Managed Cloud Services, gli account esterni vengono configurati per la tua istanza da Adobe e non devono essere modificati.
>
>* Nel contesto di una distribuzione [Enterprise (FFDA)](../architecture/enterprise-deployment.md), un account esterno **[!UICONTROL Full FDA]** (ffda) specifico gestisce la connessione tra il database locale di Campaign e il database cloud ([!DNL Snowflake]).
>

## Account esterni specifici per la campagna {#ac-external-accounts}

I seguenti account tecnici vengono utilizzati da Adobe Campaign per abilitare ed eseguire processi specifici.

### E-mail non recapitate {#bounce-mails-external-account}

>[!NOTE]
>
>A partire da Campaign v8.3, è disponibile l’autenticazione OAuth 2.0 di Microsoft Exchange Online per la funzionalità POP3. Per verificare la versione, fare riferimento alla [Matrice di compatibilità di Campaign v8](../start/compatibility-matrix.md).
>

L&#39;account esterno **Messaggi non recapitati** specifica l&#39;account POP3 esterno da utilizzare per connettersi al servizio e-mail. Tutti i server configurati per l&#39;accesso POP3 possono essere utilizzati per ricevere la posta di ritorno.

Ulteriori informazioni sulle e-mail in entrata in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=it){target="_blank"}.

![Account esterno POP3 per messaggi non recapitati con campi Server, Porta, Account, Password, Crittografia e Funzione](assets/bounce_external_1.png)

Per configurare l&#39;account esterno **[!UICONTROL Bounce mails (defaultPopAccount)]**:

* **[!UICONTROL Server]** - URL del server POP3.

* **[!UICONTROL Port]** - Numero porta di connessione POP3. La porta predefinita è 110.

* **[!UICONTROL Account]** - Nome dell&#39;utente.

* **[!UICONTROL Password]** - Password account utente.

* **[!UICONTROL Encryption]** - Tipo di crittografia scelta tra **[!UICONTROL By default]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** o **[!UICONTROL POP3S]**.

* **[!UICONTROL Function]** - E-mail in entrata o router SOAP.

![E-mail non recapitate con Microsoft OAuth 2.0 selezionato, che mostra i campi tenant, id client, segreto e URL di Azure](assets/bounce_external_2.png)

>[!CAUTION]
>
>Prima di configurare l’account esterno POP3 utilizzando Microsoft OAuth 2.0, è necessario registrare l’applicazione nel portale Azure. Per ulteriori informazioni, consulta questa [pagina](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app){target="_blank"}.
>

Per configurare un account esterno POP3 utilizzando Microsoft OAuth 2.0, seleziona l’opzione **[!UICONTROL Microsoft OAuth 2.0]** e compila i campi seguenti:

* **[!UICONTROL Azure tenant]** - Azure ID (o ID directory (tenant)) si trova nel menu a discesa **Essentials** della panoramica dell&#39;applicazione nel portale Azure.

* **[!UICONTROL Azure Client ID]** - L&#39;ID client (o l&#39;ID applicazione (client)) si trova nel menu a discesa **Essentials** della panoramica dell&#39;applicazione nel portale Azure.

* **[!UICONTROL Azure Client secret]** - L&#39;ID del segreto client si trova nella colonna **Segreti client** dal menu **Certificati e segreti** dell&#39;applicazione nel portale Azure.

* **[!UICONTROL Azure Redirect URL]** - L&#39;URL di reindirizzamento si trova nel menu **Autenticazione** dell&#39;applicazione nel portale Azure. Deve terminare con la seguente sintassi `nl/jsp/oauth.jsp`, ad esempio `https://redirect.adobe.net/nl/jsp/oauth.jsp`.

Dopo aver immesso le credenziali, fai clic su **[!UICONTROL Setup the connection]** per completare la configurazione dell&#39;account esterno.

### Indirizzamento {#routing}

L&#39;account esterno **[!UICONTROL Routing]** consente di configurare ogni canale disponibile in Adobe Campaign in base ai pacchetti installati.

Ulteriori informazioni sulla gestione degli account esterni e sull&#39;esecuzione della consegna in [Esecuzione della consegna divisa](../architecture/architecture.md#split).

### Istanza di esecuzione {#execution-instance}

Nel contesto dei messaggi transazionali, l’istanza di esecuzione è collegata all’istanza di controllo e le connette. I modelli di messaggi transazionali vengono distribuiti nell’istanza di esecuzione. Ulteriori informazioni sull&#39;architettura del Centro messaggi nell&#39;architettura del [Centro messaggi](../architecture/architecture.md#transac-msg-archi).

## Accesso a account esterni di sistemi esterni {#external-syst-external-accounts}

### Federated Data Access (FDA) {#fda-external-accounts}

L&#39;account esterno di tipo **Database esterno** viene utilizzato per connettersi a un database esterno tramite Federated Data Access (FDA). Ulteriori informazioni sull&#39;opzione Federated Data Access (FDA) in [Utilizzare Campaign e i database esterni (FDA)](../connect/fda.md).

>[!NOTE]
>
>I database esterni compatibili con Adobe Campaign v8 sono elencati nella [Matrice di compatibilità](../start/compatibility-matrix.md). Le connessioni FDA utilizzano driver ODBC; con Adobe Campaign Managed Cloud Services, la configurazione del driver ODBC e dell&#39;account esterno è impostata da Adobe.

Le impostazioni di configurazione dell&#39;account esterno dipendono dal motore del database. Con Adobe Campaign Managed Cloud Services, la configurazione dell’account esterno viene eseguita da Adobe.

Per l’interfaccia utente di Campaign Web (v8), consulta:

* [Creare un account esterno](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [Account di database esterni](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

La pagina dell&#39;interfaccia utente Web di Campaign fornisce un elenco più completo dei tipi di provider **database esterno**, inclusi:

* **[Amazon Redshift](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift (legacy)](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - Connetti Campaign agli ambienti di data warehouse cloud AWS Redshift.
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Connetti Campaign a pool SQL dedicati Microsoft Azure Synapse.
* **[Database](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** - Connetti Campaign ai carichi di lavoro SQL e lacehouse dei database.
* **[Google BigQuery](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Connetti Campaign ai set di dati di analisi BigQuery di Google Cloud.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** - Connetti Campaign a database SQL Server locali o in hosting.
* **[MySQL](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** - Connetti Campaign ai database MySQL per query e flussi di lavoro federati.
* **[Netezza](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - Connetti Campaign ai sistemi IBM Netezza/Performance Server.
* **[ODBC (Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** - Connessione di Campaign tramite ODBC ai motori di database Sybase.
* **[Inoltro HTTP al database remoto](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - Connettersi a un database remoto tramite un endpoint di inoltro HTTP.
* **[Oracle](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** - Connetti Campaign ai database Oracle per casi di utilizzo di accesso federato.
* **[PostgreSQL](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - Connetti Campaign ai database PostgreSQL tramite account esterni FDA.
* **[SAP HANA](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** - Connetti Campaign agli ambienti di database in memoria di SAP HANA.
* **[Snowflake](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Connetti Campaign agli ambienti Snowflake Cloud Data Platform.
* **[Teradata](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** - Connetti Campaign ai sistemi di data warehouse aziendali Teradata.
* **[Vertica Analytics](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** - Connetti Campaign ai database di analisi OpenText Vertica.
* **[Microsoft Fabric](https://experienceleague.adobe.com/it/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Connessione di Campaign a SQL e servizi di archiviazione di Microsoft Fabric.

Per informazioni dettagliate sulla console client legacy e riferimenti aggiuntivi, consulta la [documentazione di Adobe Campaign Classic v7](https://experienceleague.adobe.com/it/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}.

#### Account esterno dei database {#databricks-external-accounts}

La connessione FDA Databricks utilizza il driver ODBC Databricks. A partire da Campaign v8.9.1, gli account esterni Databricks supportano l’autenticazione OAuth2 tramite l’entità principale del servizio (flusso di credenziali client non interattive), fornendo un’autenticazione sicura per l’accesso ai dati federati.

Ulteriori informazioni sulle entità servizio nella [documentazione di Microsoft](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}.

Per configurare l’autenticazione OAuth2 tramite l’entità servizio in Campaign:

1. L&#39;amministratore dell&#39;area di lavoro Database abilita le entità servizio nell&#39;area di lavoro Database e genera le credenziali. Per autorizzare l’accesso alle risorse del database Azure con OAuth, crea un segreto OAuth (utilizzato per generare token di accesso OAuth per l’autenticazione).
2. In Adobe Campaign, crea o modifica un account esterno Databricks e apri la scheda **OAuth**.
3. Incolla le credenziali nei campi della scheda OAuth dell’account esterno Database.
4. Utilizza **[!UICONTROL Test the connection]** per convalidare la configurazione.

#### Account esterno Snowflake {#snowflake-external-accounts}

La connessione FDA di Snowflake utilizza il driver ODBC di Snowflake. A partire dalla versione 8.9.1 di Campaign, gli account esterni di Snowflake supportano l’autenticazione OAuth2, che fornisce un’autenticazione sicura per l’accesso ai dati federati.

Ulteriori informazioni su OAuth in Snowflake sono disponibili nella [documentazione di Snowflake](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}.

Innanzitutto, devi eseguire i seguenti passaggi su Snowflake:

1. Prima di configurare l’account esterno Snowflake utilizzando OAuth 2.0, devi innanzitutto creare un’integrazione di sicurezza OAuth in Snowflake. Per creare l&#39;integrazione di sicurezza è necessario il ruolo **ACCOUNTADMIN**.

   Ulteriori informazioni sulla creazione dell&#39;integrazione della sicurezza OAuth nella [documentazione di Snowflake](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}.

1. Puoi quindi eseguire una query sull’ID client e sul segreto client utilizzando:

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

Per configurare l’autenticazione OAuth2 in Campaign, effettua le seguenti operazioni:

1. In Adobe Campaign, creare o modificare un account esterno Snowflake e selezionare l&#39;opzione **[!UICONTROL Use OAuth 2.0]**.

1. Impostare il server, il database e lo schema e aprire la scheda **[!UICONTROL OAuth]**.

1. Impostare i parametri di integrazione della sicurezza **[!UICONTROL Client ID]**, **[!UICONTROL Client Secret]** e **[!UICONTROL Redirect URL]**. Questi parametri vengono ottenuti dall’integrazione della sicurezza Snowflake OAuth. Consulta la [documentazione di Snowflake](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}.

1. Fare clic su **[!UICONTROL Proceed to Sign in]** per eseguire l&#39;accesso manuale. Verrà aperta una nuova finestra del browser in cui verrà richiesto di immettere le credenziali utente di Snowflake.

1. Dopo aver completato il processo di autenticazione, l&#39;account viene autenticato per il numero di giorni definito nell&#39;integrazione di sicurezza OAuth di Snowflake (utilizzando il parametro `OAUTH_REFRESH_TOKEN_VALIDITY`). Il token di aggiornamento viene archiviato nell’account esterno.

>[!CAUTION]
>
>L&#39;URL di reindirizzamento deve sempre essere indirizzato a `oauth.jsp` nel computer server applicazioni Campaign tramite HTTPS (porta 443). Inoltre, i domini server con sottolineature non sono supportati quando si utilizza OAuth. Se intendi utilizzare OAuth, utilizza i domini server senza caratteri di sottolineatura.

### X (precedentemente noto come Twitter) {#twitter-external-account}

L&#39;account esterno di tipo **Twitter** viene utilizzato per connettere Campaign al tuo account X e per pubblicare messaggi per tuo conto. Ulteriori informazioni sull&#39;integrazione di X in [Utilizzare Campaign e X (Twitter)](../connect/ac-tw.md).

## Account esterni per l’integrazione delle soluzioni Adobe {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - L&#39;account esterno **[!UICONTROL Adobe Experience Cloud]** viene utilizzato per implementare Adobe Identity Management Service (IMS) per connettersi ad Adobe Campaign. Ulteriori informazioni su Adobe Identity Management Service (IMS) in [Accedi ad Adobe Campaign](../start/connect.md#logon-to-ac).

* **Web Analytics** - L&#39;account esterno **[!UICONTROL Web Analytics (Adobe Analytics)]** viene utilizzato per configurare il trasferimento di dati da Adobe Analytics ad Adobe Campaign. Ulteriori informazioni sull&#39;integrazione Adobe Campaign - Adobe Analytics in [Utilizzare Campaign e Adobe Analytics](../connect/ac-aa.md).

* **Adobe Experience Manager** - L&#39;account esterno **[!UICONTROL AEM]** consente di gestire il contenuto delle consegne e-mail e dei moduli direttamente in Adobe Experience Manager. Ulteriori informazioni sull&#39;integrazione Adobe Campaign - Adobe Experience Manager in [Utilizzare Campaign e Adobe Experience Manager](../connect/ac-aem.md).


## Account esterni del connettore CRM {#crm-external-accounts}

* **Microsoft Dynamics CRM** - L&#39;account esterno **[!UICONTROL Microsoft Dynamics CRM]** ti consente di importare ed esportare dati Microsoft Dynamics in Adobe Campaign. Ulteriori informazioni sull&#39;integrazione tra Adobe Campaign e Microsoft Dynamics CRM in [Utilizzare Campaign e Microsoft Dynamics](../connect/ac-ms-dyn.md).

* **Salesforce.com** - L&#39;account esterno **[!UICONTROL Salesforce CRM]** consente di importare ed esportare dati Salesforce in Adobe Campaign. Ulteriori informazioni sull&#39;integrazione di Adobe Campaign - Salesforce.com CRM in [Utilizzare Campaign e SFDC](../connect/ac-sfdc.md).

## Trasferisci dati account esterni {#transfer-data-external-accounts}

Questi account esterni possono essere utilizzati per importare o esportare dati in Adobe Campaign utilizzando un&#39;attività del flusso di lavoro **[!UICONTROL Transfer file]**. Ulteriori informazioni su **Trasferimento file** nei flussi di lavoro in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=it){target="_blank"}.

* **FTP e SFTP** - L&#39;account esterno **FTP** consente di configurare e testare l&#39;accesso a un server esterno a Adobe Campaign. Per impostare le connessioni con i sistemi esterni, ad esempio i server SFTP o FTP utilizzati per i trasferimenti di file, puoi creare account esterni.

  Per farlo, specifica in questo account esterno l’indirizzo e le credenziali utilizzati per stabilire la connessione al server SFTP o FTP.

  >[!NOTE]
  >
  >A partire dalla versione 8.5, ora puoi eseguire l’autenticazione in modo sicuro utilizzando una chiave privata durante la configurazione dell’account esterno SFTP. [Ulteriori informazioni sulla gestione delle chiavi](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=it){target="_blank"}.

* **Servizio Amazon Simple Storage (S3)** - Il connettore **AWS S3** può essere utilizzato per importare o esportare dati in Adobe Campaign utilizzando un&#39;attività del flusso di lavoro **[!UICONTROL Transfer file]**. Quando configuri questo account esterno, devi fornire i seguenti dettagli:

  * **[!UICONTROL AWS S3 Account Server]**: URL del server, nel formato `<S3bucket name>.s3.amazonaws.com/<s3object path>`.

  * **[!UICONTROL AWS access key ID]**: scopri come trovare il tuo ID chiave di accesso AWS nella [documentazione di Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

  * **[!UICONTROL Secret access key to AWS]**: scopri come trovare la tua chiave di accesso segreta ad AWS nella [documentazione di Amazon](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}.

  * **[!UICONTROL AWS Region]**: ulteriori informazioni sulle aree geografiche di AWS sono disponibili nella [documentazione di Amazon](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}.

  * La casella di controllo **[!UICONTROL Use server-side encryption]** consente di archiviare il file in modalità crittografata S3. Scopri come trovare l&#39;ID della chiave di accesso e la chiave di accesso segreta nella [documentazione di Amazon](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

* **Archiviazione BLOB di Azure** - L&#39;account esterno **Azure** può essere utilizzato per importare o esportare dati in Adobe Campaign utilizzando un&#39;attività del flusso di lavoro **[!UICONTROL Transfer file]**. Per configurare l&#39;account esterno **Azure** per l&#39;utilizzo con Adobe Campaign, è necessario fornire i dettagli seguenti:

  * **[!UICONTROL Server]**: URL del server di archiviazione BLOB di Azure.

  * **[!UICONTROL Encryption]**: tipo di crittografia: **[!UICONTROL None]** o **[!UICONTROL SSL]**.

  * **[!UICONTROL Access key]**: scopri come trovare **[!UICONTROL Access key]** nella [documentazione di Microsoft](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}.

  >[!NOTE]
  >
  >L’archiviazione BLOB di Azure filtra i file in base al prefisso del nome e non al pattern. Un asterisco finale (`*`) in una maschera di file viene rimosso, quindi `TEST_EXPORT_AZURE_*` corrisponde a tutti i file che iniziano con `TEST_EXPORT_AZURE_`. I caratteri dopo l&#39;asterisco, ad esempio in `TEST_EXPORT_AZURE_*.csv`, non sono supportati. [Ulteriori informazioni nella documentazione di Microsoft](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft Fabric** - L&#39;account esterno **Microsoft Fabric** consente di importare ed esportare dati tra Microsoft Fabric e Adobe Campaign utilizzando l&#39;attività del flusso di lavoro **[!UICONTROL Transfer file]**. Per configurare questa integrazione, fornisci i seguenti dettagli:

  * **[!UICONTROL Server]**: URL del server di archiviazione Microsoft Fabric.

  * **[!UICONTROL Application ID]**: identificatore univoco dell&#39;applicazione utilizzata per l&#39;autenticazione e l&#39;accesso alle risorse di Microsoft Fabric.

  * **[!UICONTROL Client secret]**: la chiave o la password di autenticazione associata all&#39;applicazione, necessaria per connettersi in modo sicuro a Microsoft Fabric.
