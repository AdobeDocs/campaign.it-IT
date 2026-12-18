---
title: SMS - Inviare bozze
description: Scopri come inviare bozze di una consegna SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 1%
---
# Inviare una prova di una consegna SMS {#sms-proof}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come inviare la prova di una consegna SMS con un target di bozza, una sostituzione di indirizzi o indirizzi di seed specifici ed eseguire l&#39;analisi per assicurarsi che il contenuto sia approvato prima di inviarlo al pubblico.

>[!ENDSHADEBOX]

Adobe consiglia vivamente di impostare un ciclo di convalida della consegna. Assicurati che il contenuto sia approvato prima di inviarlo al pubblico.

Puoi inviare una bozza per la consegna SMS per convalidarla:

1. Fare clic sul pulsante **[!UICONTROL Send a proof]**. Verrà aperta una finestra

   ![Invia una finestra di dialogo per la bozza con l&#39;elenco delle modalità di targeting: destinazione bozza specifica, sostituzione indirizzo, indirizzi seed o entrambi](assets/proof_targeting.png){zoomable="yes"}

   Sono disponibili più modalità per inviare una bozza:

   * **[!UICONTROL Definition of a specific proof target]**: consente di eseguire query con filtri sugli indirizzi nel database come destinazione della bozza
   * **[!UICONTROL Substitution of the address]**: consente di immettere gli indirizzi di test e utilizzare i dati dei destinatari di destinazione per convalidare il contenuto. Gli indirizzi di sostituzione possono essere immessi manualmente o selezionati dall&#39;elenco a discesa. L&#39;[enumerazione](../../config/enumerations.md) associata è **[!UICONTROL Substitution address (rcpAddress)]**.
     Per impostazione predefinita, la sostituzione viene eseguita in modo casuale, ma è possibile selezionare un destinatario specifico dal target principale tramite l&#39;icona **[!UICONTROL Detail]**.
   * **[!UICONTROL Seed addresses]**: consente di accedere agli indirizzi di seed come destinazione della bozza. Questi indirizzi possono essere importati da un file o immessi manualmente.
   * **[!UICONTROL Specific target and Seed addresses]**: consente di combinare gli indirizzi di seed e gli indirizzi del destinatario.

1. Dopo aver scelto il tuo **[!UICONTROL Targeting mode]**, aggiungi gli indirizzi della bozza in base a esso

   Nell&#39;esempio seguente, scegliamo **[!UICONTROL Definition of a specific proof target]** e aggiungiamo un destinatario:

   ![Invia una finestra di dialogo di bozza nella definizione di una modalità di destinazione di bozza specifica con un destinatario aggiunto e il pulsante Analizza](assets/proof_recipient.png){zoomable="yes"}

1. Fai clic sul pulsante **[!UICONTROL Analyze]**.
Adobe Campaign eseguirà tutti i controlli prima di convalidare l’invio della bozza. Al termine dell&#39;analisi, sarà possibile fare clic sul pulsante **[!UICONTROL Confirm delivery]**.

   ![Invia una bozza dopo l&#39;analisi: preparazione completata, 1 messaggio da inviare, registro analisi e pulsante Conferma consegna](assets/proof_analyze.png){zoomable="yes"}

1. Per inviare la prova della consegna SMS, fai clic sul pulsante **[!UICONTROL Confirm delivery]**.

Se tutto è a posto in questa fase, puoi andare avanti e [inviare la tua consegna SMS al pubblico](sms-audience.md).
