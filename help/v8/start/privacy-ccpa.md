---
title: Rinuncia alla vendita di informazioni personali (CCPA)
description: Scopri come memorizzare e tenere traccia della rinuncia alla vendita di dati personali in Adobe Campaign
feature: Privacy
role: Admin
level: Beginner
exl-id: 8e308a9f-14a4-4a25-9fd0-8d4bdbcf74ce
version: Campaign v8, Campaign Classic v7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
subfeature_v2:
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 328a684d48416caff692ff4348b3fda82a7a3e4a
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 71%
---
# Rinuncia alla vendita di informazioni personali (CCPA) {#sale-of-personal-information-ccpa}



Il **California Consumer Privacy Act** (CCPA) fornisce ai residenti della California nuovi diritti in merito alle loro informazioni personali e impone responsabilità in materia di protezione dei dati a determinate entità che conducono attività commerciali in California.

La configurazione e l’utilizzo delle richieste di accesso ed eliminazione sono comuni sia al GDPR che al CCPA. Questa sezione presenta la rinuncia alla vendita di dati personali, specifica del CCPA.

Oltre a utilizzare gli strumenti di [gestione del consenso](../config/security.md#consent) forniti da Adobe Campaign, puoi verificare se un consumatore ha negato il consenso alla vendita dei suoi dati personali.

I contatti possono decidere, attraverso il sistema, di non consentire la vendita dei propri dati personali a terzi. In Adobe Campaign, potrai archiviare e tenere traccia di questo tipo di informazioni.

Affinché ciò funzioni, devi estendere la tabella dei profili e aggiungere un campo **[!UICONTROL Opt-Out for CCPA]**.

>[!IMPORTANT]
>
>In qualità di titolare del trattamento è tua responsabilità ricevere la richiesta dell’interessato e tenere traccia delle date della richiesta in conformità con il CCPA. In qualità di fornitore di tecnologia, ci limitiamo a offrire un modo per esprimere la rinuncia. Per ulteriori informazioni sul tuo ruolo di titolare del trattamento, consulta [Dati personali e utenti tipo](../config/security.md#personal-data).

## Prerequisito {#ccpa-prerequisite}

Per sfruttare queste informazioni, devi creare questo campo in Adobe Campaign. A questo scopo, aggiungi un campo booleano alla tabella **[!UICONTROL Recipient]**. Quando viene creato un nuovo campo, questo viene automaticamente supportato dall’API di Campaign.

Devi eseguire questa operazione anche se utilizzi una tabella dei destinatari personalizzata.

Per informazioni più dettagliate su come creare un nuovo campo, consulta la [documentazione sull’edizione dello schema](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/schemas){target="_blank"}.

>[!IMPORTANT]
>
>La modifica degli schemi è un’operazione delicata e deve essere eseguita solo da utenti esperti.

1. Passa a **[!UICONTROL Tools]** > **[!UICONTROL Advanced]** > **[!UICONTROL Add new fields]**, seleziona **[!UICONTROL Recipients]** come **[!UICONTROL Document type]** e fai clic su **[!UICONTROL Next]**. Per ulteriori informazioni sull&#39;aggiunta di campi a una tabella, vedere [Personalizzare l&#39;istanza](../dev/customize.md).

   ![Aggiunta guidata nuovi campi con destinatari selezionati come tipo di documento.](assets/privacy-ccpa-1.png)

1. Per **[!UICONTROL Field type]**, seleziona **[!UICONTROL SQL field]**. Per l’etichetta, utilizza **[!UICONTROL Opt-Out for CCPA]**. Seleziona il tipo **[!UICONTROL 8-bit integer (boolean)]** e definisci il seguente **[!UICONTROL Relative path]** univoco: @OPTOUTCCPA. Fai clic su **[!UICONTROL Finish]**.

   ![Schermata di creazione del campo con l&#39;etichetta di rinuncia per CCPA e il percorso relativo @OPTOUTCCPA.](assets/privacy-ccpa-2.png)

   Questo estenderà o creerà lo schema **[!UICONTROL Recipient (cus)]**. Fai clic su di esso per verificare che il campo sia stato aggiunto correttamente.

   ![Schema destinatario (cus) che mostra il nuovo campo Opt-Out per CCPA.](assets/privacy-ccpa-3.png)

1. Fai clic sul nodo **[!UICONTROL Configuration]** > **[!UICONTROL Input forms]** dell’Explorer. In **[!UICONTROL Recipient (nms)]**, in “General Package” (Pacchetto generale), aggiungi un elemento `<input>` e per il valore xpath utilizz, il percorso relativo definito nel passaggio 2. Per ulteriori informazioni sulla pubblicazione di una risorsa, consulta [questa sezione](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/forms){target="_blank"}.

   ```
   <input  colspan="2" type="checkbox" xpath="@OPTOUTCCPA"/>
   ```

   ![Modulo di input del destinatario con l&#39;elemento di input aggiunto per il campo Opt-out per CCPA.](assets/privacy-ccpa-4.png)

1. Disconnettiti e riconnettiti. Segui i passaggi descritti nella sezione successiva per verificare che il campo sia disponibile nei dettagli di un destinatario.

## Utilizzo {#usage}

Compilare il valore del campo e seguire le linee guida e le regole del CCPA relative alla vendita dei dati è responsabilità del titolare del trattamento.

Sono disponibili diversi metodi per compilare i valori:

* Utilizzare l’interfaccia di Campaign modificando i dettagli del destinatario
* Mediante l’API
* Mediante un flusso di lavoro di importazione dati

Accertati di non vendere mai a terzi le informazioni personali dei profili che hanno espresso la rinuncia.

1. Per modificare lo stato di rinuncia, passa a **[!UICONTROL Profiles and Target]** > **[!UICONTROL Recipients]** e seleziona un destinatario. Nella scheda **[!UICONTROL General]** viene visualizzato il campo configurato nella sezione precedente.

   ![Scheda Generale dei dettagli del destinatario con il campo Rinuncia per CCPA.](assets/privacy-ccpa-5.png)

1. Configura l’elenco dei destinatari affinché venga visualizzata la colonna della rinuncia. Per informazioni su come configurare gli elenchi, consulta la [documentazione dettagliata](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/config/settings/ui-settings#customize-lists){target="_blank"}.

   ![Configurazione dell&#39;elenco dei destinatari con la colonna di rinuncia visualizzata.](assets/privacy-ccpa-6.png)

1. Fai clic sulla colonna per ordinare i destinatari in base alle informazioni di rinuncia. Puoi anche creare un filtro per visualizzare solo i destinatari che hanno rinunciato. Per ulteriori informazioni sui filtri, consulta la [documentazione di Campaign v8 (console)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-filters){target=_blank}.


   ![Elenco destinatari ordinato in base alla colonna di rinuncia.](assets/privacy-ccpa-7.png)
