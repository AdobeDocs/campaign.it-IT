---
product: campaign
title: Consegne di campagne di marketing
description: Ulteriori informazioni sulle consegne delle campagne di marketing
feature: Campaigns, Resource Management, Cross Channel Orchestration
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d9638cb-0fc9-4d04-a9c5-bcab8f4ebe95
TQID: 'https://experienceleague.adobe.com/2qo8UUeTbMxMJse13-8HOB0dJXoSk0AKpNJamGTaqxs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '894'
ht-degree: 0%
---
# Consegne di campagne di marketing {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come aggiungere consegne a una campagna, avviare consegne e-mail o mobili e avviare consegne di direct mailing in modo da poterle inviare una volta concesse le approvazioni.

>[!ENDSHADEBOX]

Orchestrazione delle consegne cross-channel nelle campagne: semplifica le comunicazioni con Adobe Campaign tramite e-mail, SMS, notifiche push e messaggi in-app personalizzati. Puoi utilizzare contenuti multimediali avanzati come video, emoji o GIF e integrarli direttamente.

Le consegne possono essere create tramite il dashboard della campagna, un flusso di lavoro della campagna o direttamente tramite la panoramica delle consegne. Quando vengono create da una campagna, le consegne verranno collegate a questa campagna e consolidate a livello di campagna.

## Creare consegne {#create-deliveries}

Puoi aggiungere consegne alle campagne di marketing in due modi:

* Dal collegamento **[!UICONTROL Add a delivery]** nel dashboard della campagna.

  ![Dashboard della campagna con il collegamento Aggiungi una consegna e la nuova finestra di consegna per selezionare un modello e un&#39;etichetta.](assets/campaign_op_add_delivery.png)

  Una volta salvata, la consegna viene aggiunta al dashboard della campagna.

* Da un flusso di lavoro della campagna, nella scheda **[!UICONTROL Targeting and workflows]**, aggiungendo la consegna.

  ![Scheda Targeting e flussi di lavoro con la palette Consegne e un flusso di lavoro che termina con un&#39;attività di consegna.](assets/campaign-wf-delivery.png)

  Una volta avviato il flusso di lavoro, la consegna viene aggiunta al dashboard della campagna.

Scopri come impostare ed eseguire il flusso di approvazione della consegna [in questa pagina](marketing-campaign-approval.md).

## Avviare una consegna {#start-a-delivery}

Una consegna può essere inviata una volta che tutte le approvazioni sono state concesse. Il processo di esecuzione della consegna dipende dal canale.

* Per le consegne tramite e-mail o canale mobile, consulta [Avviare una consegna tramite e-mail o dispositivo mobile](#start-an-online-delivery)

* Per le consegne di direct mailing, fare riferimento a [Avviare una consegna di direct mailing](#start-an-offline-delivery)

### Avviare un’e-mail o una consegna mobile {#start-an-online-delivery}

Dopo aver concesso tutte le richieste di approvazione, lo stato di consegna cambia in **[!UICONTROL Pending confirmation]** e può essere avviato. I revisori che possono avviare la consegna ricevono una notifica che indica che la consegna è pronta per essere avviata.

![Riepilogo delle consegne con il pulsante Conferma consegna, visualizzato dopo che tutte le approvazioni sono state concesse e lo stato è In sospeso.](assets/confirm-delivery.png)

Le informazioni vengono visualizzate anche nel dashboard della campagna. Il collegamento **[!UICONTROL Confirm delivery]** ti consente di avviare la consegna.

![Dashboard di Campaign con il collegamento Conferma consegna in una consegna in attesa di conferma.](assets/confirm-delivery-from-dashboard.png)

La conferma della consegna è riservata agli amministratori e all’operatore o al gruppo di operatori esplicitamente menzionati nelle proprietà della consegna o della campagna. Se non è stato progettato alcun operatore, gli amministratori e il proprietario della campagna possono approvare.

![Scheda Approvazioni delle proprietà di consegna che mostra i revisori per ogni approvazione e per l&#39;inizio della consegna.](assets/select-delivery-reviewers.png)

Tuttavia, puoi anche consentire al proprietario della campagna di confermare l’invio, anche se nelle proprietà della consegna o della campagna sono stati definiti revisori specifici. Per eseguire questa operazione, come amministratore, crea l&#39;opzione **NmsCampaign_Activate_OwnerConfirmation** e impostala su **1**. Le opzioni sono gestite dalla cartella **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]** di Campaign Explorer.


### Avviare una consegna direct mailing {#start-an-offline-delivery}

Dopo aver concesso tutte le approvazioni, lo stato di consegna cambia in **[!UICONTROL Pending extraction]**. I file di estrazione vengono creati tramite un [flusso di lavoro tecnico](../workflow/technical-workflows.md) dedicato che, in una configurazione predefinita, viene avviato automaticamente quando una consegna direct mailing è in attesa di estrazione. Quando un processo è in corso, viene visualizzato nel dashboard e può essere modificato tramite il relativo collegamento.

Una volta eseguito correttamente il flusso di lavoro di estrazione, il file di estrazione deve essere approvato (a condizione che l’approvazione del file di estrazione sia stata selezionata nelle impostazioni di consegna). [Ulteriori informazioni](marketing-campaign-approval.md#approve-an-extraction-file).

Per convalidare i contenuti e inviare il file al provider, segui la procedura riportata di seguito:

1. Una volta approvato il file di estrazione, puoi generare la bozza dell’e-mail di notifica del router. Questo messaggio e-mail è costruito in base a un modello di consegna. Deve essere approvato.

   Questo passaggio è disponibile solo se l&#39;opzione **[!UICONTROL Enable the sending and validation of proofs (Direct mail)]** è stata abilitata nella scheda **[!UICONTROL Approvals]** dei parametri della campagna avanzata.

   ![Finestra di convalida della bozza con l&#39;opzione Abilita invio e convalida delle bozze (direct mailing) selezionata e un gruppo di bozze.](assets/enable-proof-validation.png)

1. Fare clic sul pulsante **[!UICONTROL Send a proof]** per creare le bozze.

   Il target della bozza deve essere definito in anticipo.

   Puoi creare tutte le bozze necessarie. Sono accessibili tramite il collegamento **[!UICONTROL Direct mail...]** dei dettagli di consegna.

1. Lo stato della consegna cambia in **[!UICONTROL To submit]**. Fare clic sul pulsante **[!UICONTROL Submit proofs]** per avviare il processo di approvazione.

1. Lo stato della consegna cambia in **[!UICONTROL Proof to validate]** e un pulsante consente di accettare o rifiutare l&#39;approvazione.

   Puoi accettare o rifiutare questa approvazione oppure tornare al passaggio di estrazione.

1. Una volta approvata la bozza, il file di estrazione viene inviato al router e la consegna è terminata.

### Calcolo del budget e dei costi {#compute-costs-and-stocks}

L’estrazione del file avvia due processi: il calcolo del budget e il calcolo delle scorte. Le voci di budget vengono aggiornate.

* La scheda **[!UICONTROL Budget]** consente di gestire i budget per la campagna. Il totale delle voci di costo è visualizzato nel campo **[!UICONTROL Calculated cost]** della scheda principale della campagna e nel programma a cui appartiene. Gli importi sono riportati anche nel bilancio della campagna.

  ![Scheda Budget campagna con il budget correlato, il costo calcolato e l&#39;elenco delle righe di costo per ogni consegna.](assets/campaign-budget-tab.png)

  Il costo reale verrà calcolato in base alle informazioni fornite dal router. Solo i messaggi effettivamente inviati vengono fatturati.

* Le scorte sono definite nel nodo **[!UICONTROL Administration > Campaign management > Stocks]** della struttura.

  ![Nodo Stock in Esplora campagne con il dashboard azionario dei volantini di vendita e le relative linee di magazzino.](assets/campaign-stocks.png)

  Strutture di costo nel nodo **[!UICONTROL Administration > Campaign management > Service providers]**.

  ![Nodo provider di servizi in Esplora campagne con il provider Blue Print e il relativo elenco di servizi.](assets/campaign-service-providers.png)

  Le linee del grezzo sono visibili nella sezione del grezzo. Per definire il materiale iniziale, aprire una linea del materiale. Le scorte vengono diminuite ogni volta che si verifica una consegna. Puoi definire un livello di avviso e le notifiche.


  >[!NOTE]
  >
  >Ulteriori informazioni sui budget [in questa sezione](providers-stocks-and-budgets.md).
