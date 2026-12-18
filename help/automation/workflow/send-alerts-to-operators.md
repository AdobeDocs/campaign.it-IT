---
product: campaign
title: Inviare avvisi personalizzati agli operatori
description: Scopri come inviare avvisi personalizzati agli operatori
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 1%
---
# Inviare avvisi personalizzati agli operatori{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come salvare il gruppo di query in una variabile di istanza, verificare il conteggio del gruppo e impostare l&#39;attività di avviso in modo da includere campi del gruppo di destinazione in un avviso inviato a un operatore.

>[!ENDSHADEBOX]

In questo esempio, vogliamo inviare un avviso a un operatore che conterrà il nome dei profili che hanno aperto una newsletter ma non hanno fatto clic sul collegamento in essa contenuto.

I campi di nome e cognome dei profili sono collegati alla dimensione di targeting **[!UICONTROL Recipients]**, mentre l&#39;attività **[!UICONTROL Alert]** è collegata alla dimensione di targeting **[!UICONTROL Operator]**. Di conseguenza, non è disponibile alcun campo tra le due dimensioni di targeting per eseguire una riconciliazione, recuperare i campi nome e cognome e visualizzarli nell’attività Avviso.

Il processo consiste nel creare un flusso di lavoro come indicato di seguito:

1. Utilizza un&#39;attività **[!UICONTROL Query]** per eseguire il targeting dei dati.
1. Aggiungi un&#39;attività **[!UICONTROL JavaScript code]** nel flusso di lavoro per salvare il gruppo dalla query alla variabile dell&#39;istanza.
1. Utilizzare un&#39;attività **[!UICONTROL Test]** per verificare il conteggio della popolazione.
1. Utilizzare un&#39;attività **[!UICONTROL Alert]** per inviare un avviso a un operatore, a seconda del risultato dell&#39;attività **[!UICONTROL Test]**.

![Flusso di lavoro con una query, codice JavaScript e attività Test; il ramo True porta a un&#39;attività Alert, da False a End 2.](assets/uc_operator_1.png)

## Salvataggio del gruppo nella variabile di istanza {#saving-the-population-to-the-instance-variable}

Aggiungi il codice seguente all&#39;attività **[!UICONTROL JavaScript code]**.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Assicurati che il codice JavaScript corrisponda alle informazioni del flusso di lavoro:

* Il tag **[!UICONTROL queryDef schema]** deve corrispondere al nome della dimensione di targeting utilizzata nell&#39;attività di query.
* Il tag **[!UICONTROL node expr]** deve corrispondere al nome dei campi che si desidera recuperare.

![Script di codice JavaScript con lo schema queryDef temp:query e i nodi firstName e lastName di destinazione evidenziati.](assets/uc_operator_3.png)

Per recuperare queste informazioni, effettua le seguenti operazioni:

1. Fare clic con il pulsante destro del mouse sulla transizione in uscita dall&#39;attività **[!UICONTROL Query]**, quindi selezionare **[!UICONTROL Display the target]**.

   ![Menu di scelta rapida nella transizione in uscita dell&#39;attività Query con la destinazione selezionata.](assets/uc_operator_4.png)

1. Fare clic con il pulsante destro del mouse sull&#39;elenco, quindi selezionare **[!UICONTROL Configure list]**.

   ![Record dell&#39;elenco di destinazione con il menu di scelta rapida aperto e l&#39;opzione Configura elenco selezionata.](assets/uc_operator_5.png)

1. Nell’elenco vengono visualizzati la dimensione di targeting della query e i nomi dei campi.

   ![Configura la scheda Colonne elenco che mostra l&#39;elemento principale temp:query della query evidenziato e i relativi campi dimensione di targeting.](assets/uc_operator_6.png)

## Verifica del conteggio della popolazione {#testing-the-population-count}

Aggiungi il codice seguente all&#39;attività **[!UICONTROL Test]** per verificare se la popolazione di destinazione contiene almeno 1 profilo.

```
var.recCount>0
```

![Verifica l&#39;attività con un fork condizionale True utilizzando la condizione vars.recCount>0 e un ramo False predefinito.](assets/uc_operator_7.png)

## Configurazione dell’avviso {#setting-up-the-alert}

Ora che il gruppo è stato aggiunto alla variabile dell&#39;istanza con i campi desiderati, è possibile aggiungere queste informazioni nell&#39;attività **[!UICONTROL Alert]**.

A tale scopo, aggiungere nella scheda **[!UICONTROL Source]** il codice seguente:

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>Il comando **[!UICONTROL <%= item.target.recipient.@fieldName %>]** consente di aggiungere uno dei campi salvati nella variabile di istanza tramite l&#39;attività **[!UICONTROL JavaScript code]**.\
>Puoi aggiungere tutti i campi desiderati, purché siano stati inseriti nel codice JavaScript.

![Attività di avviso assegnata a un operatore, con un messaggio che esegue il ciclo degli elementi salvati per elencare nomi e cognomi.](assets/uc_operator_8.png)
