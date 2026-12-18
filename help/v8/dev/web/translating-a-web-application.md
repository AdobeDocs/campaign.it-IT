---
product: campaign
title: Progettare un’applicazione web
description: Progettare un’applicazione web
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: 82c5c610-8161-4686-aa79-1b690e763765
TQID: 'https://experienceleague.adobe.com/AVV-TybR3s6d68N7DS0TSKBN46-etor1Ezhlaah-MJs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 2%
---
# Progettare un’applicazione web{#translating-a-web-application}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come contrassegnare i blocchi HTML in DCE, raccogliere le stringhe da tradurre, tradurre e approvare in modo da poter visualizzare in anteprima le traduzioni selezionando la lingua desiderata.

>[!ENDSHADEBOX]

Puoi tradurre le pagine di applicazioni web create con l’editor di contenuti digitali (DCE) di Adobe Campaign.

Se si seleziona almeno una lingua aggiuntiva tramite la scheda **[!UICONTROL Localization]** in **[!UICONTROL Properties]** di un&#39;applicazione Web, diventa disponibile una nuova opzione quando si aggiunge un blocco di contenuto HTML in una pagina modificata con DCE.

Questa opzione ti consente di indicare se il contenuto del blocco deve essere tradotto o meno.

Le stringhe da tradurre vengono raccolte nello stesso modo delle altre stringhe dell&#39;applicazione Web tramite la scheda **[!UICONTROL Translations]** dell&#39;applicazione. Per ulteriori informazioni, consulta [Tradurre un modulo Web](translating-a-web-form.md).

Per contrassegnare le stringhe da tradurre:

1. Aprire una pagina di contenuto modificata con DCE in un&#39;applicazione Web.

   ![Editor applicazioni Web con l&#39;attività Page evidenziata in Preloading, Page, Storage, End flow](assets/dce_translation_3.png)

1. Blocco Select e HTML.
1. Nel blocco dei parametri a destra, l&#39;opzione **[!UICONTROL Localization]** consente di contrassegnare il contenuto del blocco selezionato. Per impostazione predefinita, deve essere tradotto solo il titolo della pagina.

   ![Opzione di blocco con la sezione Localizzazione e l&#39;opzione Traduci sì/no evidenziata](assets/dce_translation_1.png)

   >[!NOTE]
   >
   >Le stringhe non devono superare i 1023 caratteri.

   Esistono tre casi specifici:

   * Quando il blocco selezionato contiene più stringhe/blocchi, viene contrassegnato come una singola stringa da tradurre. La stringa contiene quindi il codice HTML degli elementi all’interno di questo blocco.
   * Se si desidera contrassegnare un blocco contenente più stringhe e almeno una di esse è già contrassegnata, viene visualizzato un avviso. Puoi quindi rimuovere il flag dalla stringa isolata e aggiungere l’intero blocco.

     ![Avviso della finestra di dialogo di conferma del raggruppamento che indica che il blocco contiene già 2 elementi da tradurre](assets/dce_translation_4.png)

   * Quando desideri rimuovere il flag da una stringa contenuta in un blocco già contrassegnato, non puoi modificare direttamente l’opzione di traduzione della stringa. Tuttavia, puoi accedere al blocco contenente la stringa per modificarlo.

     ![Avviso della sezione di localizzazione che l&#39;elemento si trova già in un blocco da tradurre, con un pulsante di blocco di Select](assets/dce_translation_2.png)

1. Dopo aver completato il contrassegno delle stringhe, tornare all&#39;applicazione Web e selezionare la scheda **[!UICONTROL Translations]**.
1. Seleziona **[!UICONTROL Collect the strings to translate]**. Le stringhe contrassegnate in DCE vengono aggiunte alle stringhe dell&#39;applicazione Web.

   >[!NOTE]
   >
   >Una volta raccolte le stringhe, non verranno rimosse dall&#39;elenco se rimuovi il flag di traduzione in DCE. Questo ti consente di mantenerli nella memoria di traduzione.

1. Traduci e approva le stringhe.

   È quindi possibile visualizzare in anteprima le traduzioni selezionando la lingua desiderata dalla scheda **[!UICONTROL Preview]** nell&#39;applicazione Web.
