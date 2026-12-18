---
title: Invia una copia dei messaggi a un indirizzo Ccn
description: Scopri come attivare il campo CCN dell’e-mail in Adobe Campaign
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 1%
---
# Invia una copia dei messaggi a un indirizzo Ccn {#bcc}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come abilitare il campo CCN e-mail in un modello di consegna e segui i guardrail in modo da poter conservare una copia delle e-mail inviate in un indirizzo CCN, dove un sistema esterno può elaborarle e archiviarle.

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## Informazioni su CCN e-mail {#gs-bcc}

Puoi configurare Adobe Campaign per conservare una copia delle e-mail inviate dalla tua piattaforma. Questa opzione consente di inviare messaggi a un indirizzo e-mail Ccn (Blind Carbon Copy) dedicato, da cui è possibile elaborarli e archiviarli utilizzando un sistema esterno.

>[!CAUTION]
>
>Per motivi di privacy, le e-mail in formato Ccn devono essere elaborate da un sistema di archiviazione in grado di memorizzare informazioni personali (PII) protette.

Adobe Campaign stessa non gestisce i file archiviati. I file .eml corrispondenti alle e-mail inviate possono quindi essere trasferiti su un server remoto, ad esempio un server e-mail SMTP.

La destinazione di archiviazione è l’indirizzo e-mail Ccn scelto, che rimarrà invisibile ai destinatari della consegna. Una volta definito l&#39;indirizzo e-mail Ccn, devi abilitare l&#39;opzione dedicata al livello [modello di consegna](create-templates.md).

>[!NOTE]
>
>In qualità di utente Managed Cloud Services, [contatta Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"} per comunicare l&#39;indirizzo e-mail Ccn da utilizzare per l&#39;archiviazione.

## Abilita CCN e-mail {#enable-bcc}

Per abilitare Ccn per uno specifico [modello di consegna](create-templates.md), eseguire la procedura seguente:

1. Da Esplora campagne, passa alla cartella dei modelli di consegna. Per impostazione predefinita, i modelli di consegna sono archiviati nella cartella **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**.
1. Modifica il modello di consegna da aggiornare con Ccn.
1. Fai clic sul pulsante **[!UICONTROL Properties]**.
1. Dalla scheda **[!UICONTROL Delivery]**, seleziona l&#39;opzione **[!UICONTROL Email BCC with Enhanced MTA]**.

   ![Scheda Consegna proprietà con opzione Invia e-mail in Ccn e Momentum migliorata evidenziata](assets/email-bcc.png)

1. Fai clic su **[!UICONTROL Ok]** per confermare.

Una copia di tutti i messaggi inviati per ogni consegna basata su questo modello verrà inviata all’indirizzo e-mail Ccn configurato per la piattaforma.

## Guardrail e raccomandazioni {#recommendations-bcc}

Quando utilizzi CCN e-mail con Adobe Campaign, si applicano i seguenti guardrail e consigli:

* È possibile utilizzare un solo indirizzo e-mail Ccn.

* Assicurati che l’indirizzo Ccn disponga di una capacità di ricezione sufficiente per archiviare tutte le e-mail inviate.

* L&#39;indirizzo e-mail Ccn <!--with Enhanced MTA--> viene recapitato all&#39;indirizzo e-mail Ccn prima di essere recapitato ai destinatari. Ciò può comportare l&#39;invio di messaggi Ccn anche se le consegne originali potrebbero essere state recapitate. Per ulteriori informazioni sui mancati recapiti, vedi [Informazioni sugli errori di consegna](delivery-failures.md).

* Le e-mail inviate all&#39;indirizzo Ccn non devono essere aperte e cliccate tramite, poiché queste attività vengono prese in considerazione in **[!UICONTROL Total opens]** e **[!UICONTROL Clicks]** dall&#39;analisi di invio, possono causare errori di calcolo.

<!--Only successfully sent emails are taken in account, bounces are not.-->
