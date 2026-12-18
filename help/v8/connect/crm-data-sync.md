---
title: Sincronizzazione dei dati dei connettori CRM
description: Gestire i dati tra Campaign e il CRM
feature: Salesforce Integration, Microsoft CRM Integration
version: Campaign v8, Campaign Classic v7
role: Admin
level: Beginner
exl-id: 2a7ae88e-d47f-416b-84cd-986ab9be6aef
TQID: 'https://experienceleague.adobe.com/VhceB0hYF1J8cXouqmY3wgqYLkmVoBRFBVaIwa1VNr8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1576'
ht-degree: 1%
---
# Sincronizzare i dati tra Campaign e il CRM {#data-synchronization}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come importare oggetti dal tuo CRM con l&#39;indice automatico, esportare dati nel tuo CRM in batch ed elaborare gli errori in modo da poter eseguire esportazioni più veloci e avviare il processo in modo sicuro in caso di errori.

>[!ENDSHADEBOX]

La sincronizzazione dei dati tra Adobe Campaign e il CRM è gestita dall&#39;attività del flusso di lavoro **Connettore CRM**.

Ad esempio, per importare i dati di Microsoft Dynamics in Adobe Campaign, crea il seguente tipo di flusso di lavoro:

![Importa flusso di lavoro MS Dynamics: Connettore CRM, attività di arricchimento, deduplicazione e aggiornamento dati in sequenza](assets/ms-dyn-wf.png)

Questo flusso di lavoro importa i contatti tramite Microsoft Dynamics, li sincronizza con i dati esistenti di Adobe Campaign, li elimina e aggiorna il database di Adobe Campaign.

È necessario configurare l&#39;attività **[!UICONTROL CRM Connector]** per sincronizzare i dati.

![Attività del connettore di gestione delle relazioni con i clienti impostata su Importa da gestione delle relazioni con i clienti con Microsoft Dynamics CRM, oggetto contatto e campi remoti](assets/crm-connector-ms-dyn.png)

Con questa attività è possibile:

* Importa dal CRM - [Ulteriori informazioni](#importing-from-the-crm)
* Esporta in CRM - [Ulteriori informazioni](#exporting-to-the-crm)
* Importa oggetti eliminati nel CRM - [Ulteriori informazioni](#importing-objects-deleted-in-the-crm)
* Elimina oggetti nel CRM - [Ulteriori informazioni](#deleting-objects-in-the-crm)

![Elenco dei tipi di connettore CRM con Importa da CRM, Esporta in CRM, Importa oggetti eliminati in CRM ed Elimina oggetti](assets/crm-remote-op.png)

Select l’account esterno che corrisponde al sistema di gestione delle relazioni con i clienti con cui desideri configurare la sincronizzazione, quindi seleziona l’oggetto da sincronizzare: account, opportunità, lead, contatti, ecc.

![Elenco oggetti remoti del connettore CRM per Salesforce CRM con contatto selezionato](assets/crm-remote-obj.png)

La configurazione di questa attività dipende dal processo da eseguire. Di seguito sono descritte diverse configurazioni.

## Importa dal CRM {#importing-from-the-crm}

Per importare i dati tramite il sistema di gestione delle relazioni con i clienti in Adobe Campaign, devi creare il seguente tipo di flusso di lavoro:

![Importa il flusso di lavoro con un connettore CRM per utenti, una cartella Select, un aggiornamento utente e salva le ultime attività di aggiornamento utente](assets/crm-wf-import.png)

1. Select: operazione **[!UICONTROL Import from the CRM]**.
1. Nell&#39;elenco a discesa **[!UICONTROL Remote object]** selezionare l&#39;oggetto da importare. Questo oggetto corrisponde a una delle tabelle create in Adobe Campaign durante la configurazione del connettore.
1. Nella sezione **[!UICONTROL Remote fields]** immettere i campi da importare.

   Per aggiungere un campo, fare clic sul pulsante **[!UICONTROL Add]** nella barra degli strumenti, quindi fare clic sull&#39;icona **[!UICONTROL Edit expression]**.

   Se necessario, modificare il formato dei dati utilizzando l&#39;elenco a discesa delle colonne **[!UICONTROL Conversion]**. I possibili tipi di conversione sono descritti in dettaglio in [Formato dati](#data-format).

   >[!CAUTION]
   >
   >L’identificatore del record nel CRM è obbligatorio per il collegamento di oggetti nel CRM e in Adobe Campaign. Viene aggiunto automaticamente quando la casella viene approvata.
   >
   >L’ultima data di modifica sul lato del sistema di gestione delle relazioni con i clienti è obbligatoria anche per le importazioni di dati incrementali.

1. Puoi filtrare i dati da importare in base alle tue esigenze. A tale scopo, fare clic sul collegamento **[!UICONTROL Edit the filter...]**.

   Nell’esempio seguente, Adobe Campaign importa solo i contatti per i quali è stata registrata un’attività dal 1° novembre 2021.

   ![Finestra di dialogo Modifica filtro con la condizione Ultima attività dopo il 12/01/2021 per l&#39;importazione del connettore di gestione delle relazioni con i clienti](assets/crm-task-import-filter.png)

   >[!CAUTION]
   >
   >Le limitazioni relative alle modalità di filtro dei dati sono descritte in dettaglio in [Filtra dati](#filtering-data).

1. Select l&#39;opzione **[!UICONTROL Use automatic index...]** per gestire automaticamente la sincronizzazione incrementale degli oggetti tra il CRM e Adobe Campaign, a seconda della data e dell&#39;ultima modifica apportata.

   Per ulteriori informazioni, consulta [Gestione variabili](#variable-management).

### Gestisci variabili {#variable-management}

Attiva l&#39;opzione **[!UICONTROL Automatic index]** per raccogliere solo gli oggetti modificati dall&#39;ultima importazione.

![Utilizza la finestra di dialogo di indicizzazione automatica con l&#39;opzione di indicizzazione automatica, il nome dell&#39;opzione e il campo di indicizzazione LastReferencedDate](assets/use-auto-index.png)

Per impostazione predefinita, la data dell&#39;ultima sincronizzazione è memorizzata in un&#39;opzione specificata nella finestra di configurazione: **LASTIMPORT_&lt;%=instance.internalName%>_&lt;%=activityName%>**.

>[!NOTE]
>
>Questa nota si applica solo all&#39;attività generica **[!UICONTROL CRM Connector]**. Per altre attività CRM, il processo è automatico.
>
>Questa opzione deve essere creata e compilata manualmente in **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**. Deve essere un&#39;opzione di testo e il relativo valore deve corrispondere al seguente formato: **`yyyy/MM/dd hh:mm:ss`**.
> 
>È necessario aggiornare manualmente questa opzione per ulteriori importazioni.

Puoi specificare il campo CRM remoto di cui tenere conto per identificare le modifiche più recenti.

Per impostazione predefinita, vengono utilizzati i campi seguenti (nell’ordine specificato):

* Per Microsoft Dynamics: **modifiedon**,
* Per Salesforce.com: **LastModifiedDate**, **SystemModstamp**.

L&#39;attivazione dell&#39;opzione **[!UICONTROL Automatic index]** genera tre variabili che possono essere utilizzate nel flusso di lavoro di sincronizzazione tramite un&#39;attività di tipo **[!UICONTROL JavaScript code]**. Queste attività sono:

* **vars.crmOptionName**: nome dell&#39;opzione che contiene la data dell&#39;ultima importazione.
* **vars.crmStartImport**: data di inizio (inclusa) dell&#39;ultima importazione di dati.
* **vars.crmEndDate**: data di fine (esclusa) dell&#39;ultima importazione di dati.

  >[!NOTE]
  >
  >Queste date vengono visualizzate nel seguente formato: **`yyyy/MM/dd hh:mm:ss`**.

### Filtrare i dati {#filtering-data}

Per garantire un funzionamento efficiente con i vari CRM, i filtri devono essere creati utilizzando le seguenti regole:

* Ogni livello di filtro può utilizzare un solo tipo di operatore.
* Operatore AND NOT non supportato.
* I confronti possono riguardare solo valori nulli (tipo &quot;è vuoto&quot;/&quot;non è vuoto&quot;) o numeri. Ciò significa che il valore (colonna di destra) viene valutato e il risultato di questa valutazione deve essere un numero. I confronti tra tipi JOIN non sono pertanto supportati.
* Il valore contenuto nella colonna di destra viene valutato in JavaScript.
* I confronti JOIN non sono supportati.
* L&#39;espressione nella colonna di sinistra deve essere un campo. Non può essere una combinazione di diverse espressioni, un numero, ecc.

### Ordina per {#order-by}

In Microsoft Dynamics e Salesforce.com è possibile ordinare i campi remoti da importare in ordine crescente o decrescente.

A tale scopo, fare clic sul collegamento **[!UICONTROL Order by]** e aggiungere le colonne all&#39;elenco.

L’ordine delle colonne nell’elenco è il seguente:

![Ordina per finestra di dialogo, ordinando per Livello__c in ordine decrescente e quindi per CittàMailing](assets/crm-import-order.png)

### Identificazione record {#record-identification}

Invece di importare gli elementi inclusi (e possibilmente filtrati) nel CRM, puoi utilizzare una popolazione calcolata in precedenza nel flusso di lavoro.

A tale scopo, selezionare l&#39;opzione **[!UICONTROL Use the population calculated upstream]** e specificare il campo contenente l&#39;identificatore remoto.

Seleziona quindi i campi del gruppo in entrata da importare, come illustrato di seguito:

![Connettore CRM con utilizzo della popolazione calcolata a monte dei campi selezionati e remoti AccountId e Id](assets/use-population-calc-upstream.png)

## Esporta nel CRM {#exporting-to-the-crm}

Esporta i dati di Adobe Campaign nel tuo CRM per copiarne l’intero contenuto nel tuo database CRM.

Per esportare i dati nel CRM, crea il seguente tipo di flusso di lavoro:

![Flusso di lavoro di esportazione CRM: modulo di pianificazione, query sui lead da esportare, connettore MsCrm lead esportati e lead di aggiornamento](assets/crm-export-diagram.png)

1. Select: operazione **[!UICONTROL Export to CRM]**.
1. Passare all&#39;elenco a discesa **[!UICONTROL Remote object]** e selezionare l&#39;oggetto da esportare. Questo oggetto corrisponde a una delle tabelle create in Adobe Campaign durante la configurazione del connettore.

   >[!CAUTION]
   >
   >La funzione di esportazione dell&#39;attività **[!UICONTROL CRM Connector]** può inserire o aggiornare campi nel CRM. Per abilitare gli aggiornamenti dei campi nel CRM, specifica la chiave primaria della tabella remota. Se la chiave non è presente, i dati verranno inseriti invece di essere aggiornati.

1. Se è necessario eseguire esportazioni più veloci, selezionare l&#39;opzione **[!UICONTROL Export in Batches]**.

   ![Connettore CRM impostato per l&#39;esportazione in CRM con l&#39;opzione Esporta in batch selezionata](assets/crm-export-batch.png)

1. Nella sezione **[!UICONTROL Mapping]**, fare clic su **[!UICONTROL New]** per specificare i campi da esportare e la relativa mappatura nel CRM.

   Per aggiungere un campo, fare clic sul pulsante **[!UICONTROL Add]** nella barra degli strumenti, quindi fare clic sull&#39;icona **[!UICONTROL Edit expression]**.

   >[!NOTE]
   >
   >Se non viene definita alcuna corrispondenza per un campo, i valori non possono essere aggiornati: vengono inseriti direttamente nel CRM.

   Se necessario, modificare il formato dei dati utilizzando l&#39;elenco a discesa delle colonne **[!UICONTROL Conversion]**. I possibili tipi di conversione sono descritti in dettaglio in [Formato dati](#data-format).

   >[!NOTE]
   >
   >L&#39;elenco dei record da esportare e il risultato dell&#39;esportazione vengono salvati in un file temporaneo che rimane accessibile fino al completamento o al riavvio del flusso di lavoro. Questo consente di avviare il processo in modo sicuro in caso di errori.

## Configurazioni aggiuntive {#additional-configurations}

### Formato dei dati {#data-format}

Puoi convertire al volo il formato dei dati quando li importi in o dal CRM.

A questo scopo, seleziona la conversione da applicare nella colonna corrispondente.

![Campo remoto CreatedDate con elenco di conversione: predefinito, solo data, senza scostamento orario, Copia/Incolla](assets/crm-task-import.png)

La modalità **[!UICONTROL Default]** applica la conversione automatica dei dati, che nella maggior parte dei casi è uguale a una copia/incolla dei dati. Tuttavia, viene applicata la gestione del fuso orario.

Altre possibili conversioni sono:

* **[!UICONTROL Date only]**: elimina i campi di tipo Data + Ora.
* **[!UICONTROL Without time offset]**: annulla la gestione del fuso orario applicata in modalità predefinita.
* **[!UICONTROL Copy/Paste]**: utilizza dati non elaborati come stringhe (nessuna conversione).

### Elaborazione degli errori {#error-processing}

Nel quadro delle importazioni o delle esportazioni di dati, puoi applicare un processo specifico agli errori e ai rifiuti. A tale scopo, selezionare le opzioni **[!UICONTROL Keep the rejections in a file]** e **[!UICONTROL Process errors]** nella scheda **[!UICONTROL Behavior]**.

![Scheda Comportamento del connettore CRM con l&#39;opzione Mantieni i rifiuti in un file ed Elabora gli errori selezionata](assets/crm-export-options.png)

Queste opzioni aggiungono le relative transizioni di output.

![Attività del connettore CRM in un flusso di lavoro con le transizioni in uscita Errore, OK, Rifiuta e Continua](assets/crm-export-transitions.png)

Quindi inserisci le attività rilevanti per elaborare i dati. Ad esempio, aggiungi un&#39;attività **Attendi** e pianifica nuovi tentativi per individuare eventuali errori.

La transizione di output **[!UICONTROL Reject]** consente di accedere allo schema di output contenente le colonne specifiche relative ai messaggi di errore e ai codici. Per Salesforce.com, questa colonna è **errorSymbol** (simbolo di errore, diverso dal codice di errore), **errorMessage** (descrizione del contesto di errore).

## Importa oggetti eliminati nel CRM {#importing-objects-deleted-in-the-crm}

Puoi importare in Adobe Campaign gli oggetti eliminati dal CRM.

1. Select: operazione **[!UICONTROL Import objects deleted in the CRM]**.
1. Passare all&#39;elenco a discesa **[!UICONTROL Remote object]** e selezionare l&#39;oggetto interessato dal processo. Questo oggetto corrisponde a una delle tabelle create in Adobe Campaign durante la configurazione del connettore.
1. Specificare il periodo di eliminazione da considerare nei campi **[!UICONTROL Start date]** e **[!UICONTROL End date]** (le date sono incluse).

   >[!CAUTION]
   >
   >Il periodo di eliminazione deve coincidere con le limitazioni specifiche del sistema CRM. Ad esempio, per Salesforce.com, non è possibile recuperare gli elementi eliminati più di 30 giorni fa.

## Elimina oggetti nel CRM {#deleting-objects-in-the-crm}

Per eliminare oggetti nel CRM, specifica la chiave primaria degli elementi remoti da eliminare.

La scheda **[!UICONTROL Behavior]** consente di abilitare l&#39;elaborazione dei rifiuti. Questa opzione genera una seconda transizione di output per l&#39;attività **[!UICONTROL CRM connector]**. Per ulteriori informazioni, consulta [Errore durante l&#39;elaborazione](#error-processing).
