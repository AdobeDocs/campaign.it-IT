---
product: campaign
title: Gestione dei contenuti
description: Gestione dei contenuti
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9b225f78-1959-4e4f-aa4e-ff8a63051154
TQID: 'https://experienceleague.adobe.com/7owt-TM494cZq-Knz55qMpCAAtGhlpaKOlf2iXXeqo4'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 1%
---
# Gestione dei contenuti{#content-management}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come selezionare il contenuto, aggiornarne l&#39;oggetto o il contenuto XML e salvarlo o generarlo in modo da poter creare e modificare il contenuto e generare file basati su di esso.

>[!ENDSHADEBOX]

Un&#39;attività di **gestione dei contenuti** consente di creare e manipolare un contenuto e generare file basati su tale contenuto. Questi contenuti possono quindi essere consegnati tramite un’attività &quot;Delivery&quot;.

>[!CAUTION]
>
>La gestione dei contenuti è un modulo Adobe Campaign opzionale. Controlla il contratto di licenza.

>[!NOTE]
>
>L’interfaccia utente di Adobe Campaign Web consente di utilizzare frammenti di contenuto per i contenuti. Consente agli utenti marketing di precreare più blocchi di contenuto personalizzati, grazie a componenti riutilizzabili a cui è possibile fare riferimento in uno o più messaggi, che consentono di assemblare rapidamente il contenuto dei messaggi in un processo di progettazione migliorato. Per ulteriori informazioni sui frammenti di contenuto, consulta la [documentazione dell&#39;interfaccia utente Web di Adobe Campaign.](https://experienceleague.adobe.com/en/docs/campaign-web/v8/content/manage-reusable-content/fragments/fragments){target=_blank}

Le proprietà dell’attività sono suddivise in tre passaggi:

* **Selezione contenuto**: il contenuto può essere stato creato in precedenza o può essere creato tramite l&#39;attività.
* **Aggiornamento contenuto**: l&#39;attività può modificare l&#39;oggetto del contenuto o importare tutto il contenuto XML.
* **Azione**: il contenuto risultante può essere salvato o generato.

  ![Attività di gestione dei contenuti con contenuto, Aggiorna contenuto e azione per eseguire sezioni e una transizione in uscita](assets/content_mgmt_edit.png)

1. **Contenuto**

   * **[!UICONTROL Specified in the transition]**

     Questa opzione consente di utilizzare il contenuto specificato nella transizione, ovvero l&#39;evento che attiva content management deve contenere una variabile **[!UICONTROL contentId]**. Questa variabile può essere stata impostata da una gestione del contenuto precedente o da qualsiasi script.

   * **[!UICONTROL Explicit]**

     Questa opzione consente di selezionare un contenuto già creato tramite il campo **[!UICONTROL Content]**. Questo campo è visibile solo quando è selezionata l&#39;opzione **[!UICONTROL Explicit]**.

     ![Sezione contenuto con opzione Esplicito selezionata e campo Contenuto impostato su un contenuto esistente](assets/content_mgmt_explicit.png)

   * **[!UICONTROL Calculated by a script]**

     L’identificatore del contenuto viene calcolato da uno script. Il campo **[!UICONTROL Script]** consente di definire un modello JavaScript che valuta l&#39;identificatore (chiave primaria) del contenuto. Questo campo è visibile solo quando è selezionata l&#39;opzione **[!UICONTROL Calculated by a script]**.

     ![Sezione contenuto con calcolo eseguito da uno script selezionato e campo Script visualizzato](assets/content_mgmt_script.png)

   * **[!UICONTROL New, created from a publication template]**

     Crea un nuovo contenuto da un modello di pubblicazione. Il nuovo contenuto verrà salvato nel file specificato nel campo **[!UICONTROL String]**. Il campo **[!UICONTROL Template]** specifica il modello di pubblicazione da utilizzare per creare il contenuto.

     ![Sezione contenuto con nuovo, creata da un modello di pubblicazione selezionato e dai campi Modello e Canale](assets/content_mgmt_new.png)

1. **Aggiorna contenuto**

   * **[!UICONTROL Subject]**

     Questo campo consente di modificare l’oggetto del contenuto.

   * **[!UICONTROL Access to data from an XML feed]**

     Questa opzione consente di creare il contenuto da un documento XML scaricato tramite un foglio di stile XSL. Quando questa opzione è selezionata, il campo **[!UICONTROL URL]** specifica l&#39;URL di download del contenuto XML. **[!UICONTROL XSL stylesheet]** consente di specificare il foglio di stile da utilizzare per trasformare il documento XML scaricato. Questa proprietà è facoltativa.

     ![Aggiorna sezione contenuto con accesso ai dati da un feed XML selezionato, con i campi del foglio di stile URL e XSL](assets/content_mgmt_xmlcontent.png)

1. **Azione da eseguire**

   * **[!UICONTROL Save]**

     Questa opzione salva il contenuto creato o modificato.

     La transizione in uscita viene attivata una sola volta, con il contenuto salvato nella variabile **[!UICONTROL contentId]** come parametro.

   * **[!UICONTROL Generate]**

     Questa opzione consente di salvare il contenuto e quindi di generare i file di output per ciascun modello di trasformazione con una pubblicazione di tipo &quot;File&quot;.

     ![Azione da eseguire nella sezione con Genera selezionata e il campo Cartella di pubblicazione visualizzato](assets/content_mgmt_generate.png)

     La transizione in uscita viene attivata per ogni file generato con l&#39;identificatore del contenuto salvato nella variabile **[!UICONTROL contentId]** come parametro e il nome file nella variabile **[!UICONTROL filename]**.

## Parametri di input {#input-parameters}

* contentId

Identificatore del contenuto da utilizzare se l&#39;opzione **[!UICONTROL Specified in the transition]** è abilitata.

## Parametri di output {#output-parameters}

* contentId

  Identificatore del contenuto.

* nome file

  Nome completo del file generato se l&#39;azione selezionata è **[!UICONTROL Generate]**.
