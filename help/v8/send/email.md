---
title: Inviare e-mail con Adobe Campaign
description: Introduzione alle e-mail in Adobe Campaign. Inviare e-mail personalizzate a una popolazione target.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 6%
---
# Progettazione e invio di e-mail

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare una consegna e-mail con dati personalizzati, un collegamento tracciato e una pagina mirror, quindi testarla e convalidarla in modo da poter inviare e-mail personalizzate alla popolazione target.

>[!ENDSHADEBOX]

Con Adobe Campaign, crea consegne e-mail per inviare e-mail personalizzate alla popolazione target. [Ulteriori informazioni](../send/send.md)

>[!NOTE]
>
>Per creare e-mail accattivanti e personalizzate, passa all&#39;[interfaccia utente Web](../start/campaign-ui.md#ac-web-ui). Adobe Campaign viene fornito con E-mail Designer, un’interfaccia di trascinamento intuitiva che consente di progettare e perfezionare tutti i contenuti per ogni e-mail.


Scopri i passaggi chiave per creare e configurare una consegna in [Crea la tua prima consegna](../start/create-message.md).

## Creare una consegna e-mail

Crea e-mail personalizzate e contestualmente pertinenti, coerenti con il resto dell’esperienza del cliente.

![Editor di recapito e-mail con oggetto, contenuto HTML ed elenco degli URL tracciati sotto](assets/new-email-content.png)


Nell’esempio seguente, scoprirai i passaggi per progettare una consegna e-mail in Adobe Campaign che contiene dati personalizzati, collegamenti a un URL esterno e un collegamento alla pagina speculare.

1. **Crea la consegna**

   Per creare una nuova consegna, passa alla scheda **Campagne**, fai clic su **Consegne** e fai clic sul pulsante **Crea** sopra l&#39;elenco delle consegne esistenti.

   ![Elenco delle consegne nella scheda Campagne con il nodo Consegne ed il pulsante Crea evidenziati](assets/delivery_step_1.png)

1. **Select il modello**

   Select un modello di consegna, quindi assegna un nome alla consegna. Questo nome sarà visibile solo agli utenti della console Adobe Campaign e non ai destinatari, tuttavia questa intestazione verrà visualizzata nell’elenco delle consegne. Fai clic su **[!UICONTROL Continue]**.

   ![Finestra di dialogo per la nuova consegna con il modello di consegna e-mail selezionato e un&#39;etichetta inserita, quindi Continua](assets/dce_delivery_model.png)

1. **Importa il contenuto**

   Fai clic sulla scheda **Source** per incollare il contenuto di HTML.

   ![Editor di recapito e-mail con la scheda Source aperta che mostra il codice HTML da incollare](assets/paste-content.png)

   >[!NOTE]
   >
   >Per evitare problemi di prestazioni, le immagini incluse nelle e-mail non possono superare i 100 KB.

1. **Personalizza il messaggio**

   * Aggiungi nome e cognome dei destinatari

     Per inserire il nome e il cognome dei profili di destinazione nel contenuto del messaggio, posizionare il cursore nel punto in cui si desidera inserirli e fare clic sull&#39;ultima icona nella barra degli strumenti, quindi fare clic su **[!UICONTROL Include]** e selezionare **[!UICONTROL Greetings]**.

     ![Menu Personalization con Includi e quindi Saluti selezionati nel contenuto del HTML dell&#39;e-mail](assets/include-greetings.png)

     Passa alla scheda anteprima per verificare la personalizzazione selezionando un destinatario.

     ![Scheda Anteprima con un destinatario selezionato e il saluto personalizzato evidenziato nel testo dell&#39;e-mail](assets/perso-check.png)

     Ulteriori informazioni sulle opzioni di personalizzazione in [Introduzione alla personalizzazione](personalize.md).

   * Inserire un collegamento tracciato

     Per portare i destinatari della consegna a un indirizzo esterno tramite un&#39;immagine o un testo, selezionarlo e fare clic sull&#39;icona **[!UICONTROL Add a link]** nella barra degli strumenti.

     Immetti l&#39;URL per il collegamento nel campo **URL** utilizzando il seguente formato **https://www.myURL.com**, quindi conferma.

     ![Finestra di dialogo Aggiungi collegamento ipertestuale con un URL immesso e il pulsante Aggiungi sopra il testo selezionato](assets/add-a-link.png)

   * Aggiungere una pagina mirror

     Per consentire ai destinatari di visualizzare il contenuto della consegna in un browser Web, aggiungi un collegamento alla [pagina mirror](mirror-page.md) del messaggio.

     Posizionare il cursore nel punto in cui si desidera inserire il collegamento e fare clic sull&#39;ultima icona nella barra degli strumenti, quindi fare clic su **[!UICONTROL Include]** e selezionare **[!UICONTROL link to mirror page]**.

     Ulteriori informazioni sulla gestione della pagina mirror in [Aggiungere un collegamento alla pagina mirror](mirror-page.md#link-to-mirror-page).

1. Puoi definire parametri aggiuntivi per l’e-mail, ad esempio l’invio di una copia dei messaggi a un indirizzo Ccn, la modifica del formato del messaggio, l’impostazione di una codifica specifica e così via. Ulteriori informazioni in [Parametri e-mail in Adobe Campaign](email-parameters.md).

1. Quando il contenuto è pronto, fai clic su **Salva**: verrà ora visualizzato nell&#39;elenco delle consegne, nella scheda **[!UICONTROL Campaigns > Deliveries]**.

La prima consegna e-mail è pronta. Ora devi definire il pubblico, convalidare la consegna e inviarla.

Scopri come creare un flusso di lavoro per importare un contenuto e-mail in questo [caso d&#39;uso](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=it){target="_blank"}.

>[!MORELIKETHIS]
>
>* [Creare una consegna](../start/create-message.md)
>* [Creare e utilizzare un modello di posta elettronica](create-templates.md)
>* [Select il pubblico della tua e-mail](../audiences/gs-audiences.md)
>* [Convalidare una consegna e inviare bozze](preview-and-proof.md)
>* [Configura e invia la consegna](configure-and-send.md)
>* [Best practice per la consegna](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=it){target="_blank"}

## Verifica e convalida le e-mail

Campaign offre diversi modi per testare e convalidare le e-mail prima di inviarle al pubblico. Scopri come visualizzare in anteprima e verificare il contenuto delle e-mail in [Anteprima e verifica dell&#39;e-mail](../send/preview-and-proof.md).

Puoi eseguire le seguenti azioni:

* [Inviare bozze](preview-and-proof.md)
* [Aggiungere indirizzi seed](../audiences/test-profiles.md)
* [Controllare i registri di analisi della consegna](delivery-analysis.md)

