---
product: campaign
title: Personalizzare l’elenco delle emoticon
description: Scopri come personalizzare l’elenco delle emoticon con Adobe Campaign
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '568'
ht-degree: 1%
---
# Personalizzare l’elenco delle emoticon {#customize-emoticons}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere una nuova emoticon all&#39;enumerazione dell&#39;elenco Emoticon e sceglierne l&#39;ordine di visualizzazione in modo da poter rendere disponibili emoticon aggiuntive nella finestra Inserisci emoticon delle consegne.

>[!ENDSHADEBOX]

L&#39;elenco di emoticon visualizzato nel pop-up è governato da un&#39;enumerazione che consente di visualizzare i valori in un elenco per limitare le scelte dell&#39;utente per un determinato campo.
L’ordine dell’elenco delle emoticon può essere personalizzato, puoi anche aggiungere altre emoticon all’elenco.

Gli emoticon sono disponibili solo per e-mail e push. Per ulteriori informazioni, consulta questa [sezione](defining-the-email-content.md#inserting-emoticons).


## Aggiunta di una nuova emoticon {#add-new-emoticon}

>[!CAUTION]
>
>L’elenco delle emoticon non può visualizzare più di 81 voci.

1. Scegli la nuova emoticon da aggiungere da questa [pagina](https://unicode.org/emoji/charts/full-emoji-list.html). Si noti che deve essere compatibile con le diverse piattaforme come browser e sistema operativo.

1. Da **[!UICONTROL Explorer]**, selezionare **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Enumerations]** e fare clic sull&#39;enumerazione predefinita **[!UICONTROL Emoticon list]**.

   >[!NOTE]
   >
   >Le enumerazioni predefinite possono essere gestite solo da un amministratore della console Adobe Campaign Classic.

   ![Esplora con Amministrazione, Piattaforma ed enumerazioni selezionate ed enumerazione elenco Emoticon evidenziata](assets/emoticon_1.png)

1. Fai clic su **[!UICONTROL Add]**.

1. Compila i campi:

   * **[!UICONTROL U+]**: codice del nuovo emoticon. Puoi trovare l&#39;elenco dei codici degli emoticon in questa [pagina](https://unicode.org/emoji/charts/full-emoji-list.html).
     Per evitare problemi di compatibilità, ti consigliamo di scegliere gli emoticon supportati sui browser e su ogni sistema operativo.

   * **[!UICONTROL Label]**: etichetta della nuova emoticon.

   ![Finestra di dialogo del valore enumerazione con i campi Codice U+ ed Etichetta per una nuova emoticon](assets/emoticon_5.png)

1. Al termine della configurazione, fai clic su **[!UICONTROL Ok]** e quindi su **[!UICONTROL Save]**.
La nuova emoticon verrà automaticamente inserita nel negozio.

1. Per visualizzarlo nella finestra **[!UICONTROL Insert emoticon]** delle consegne, seleziona l&#39;emoticon appena creata facendo doppio clic su di essa.

1. Scegli nell&#39;elenco a discesa **[!UICONTROL Display order]** l&#39;ordine di visualizzazione della nuova emoticon. Tieni presente che selezionando un ordine di visualizzazione già assegnato, l’emoticon esistente verrà automaticamente spostata nello store.

   <br>In questo esempio, è stato scelto il numero di ordine di visualizzazione 61, il che significa che se una voce disponeva già di questo ordine, verrà automaticamente spostata nello store e la nuova voce verrà inserita nell&#39;elenco di enumerazione.

   ![Finestra di dialogo Valore enumerazione con codice U+, Etichetta e il campo Ordine di visualizzazione impostato su 61](assets/emoticon_2.png)

1. La nuova emoticon è stata aggiunta all&#39;enumerazione predefinita **[!UICONTROL Insert emoticon list]**. È possibile modificare **[!UICONTROL Display order]** in qualsiasi momento o spostarlo nello store, se non è più necessario.

1. Affinché le modifiche vengano prese in considerazione, disconnettiti e riconnettiti da Adobe Campaign Classic. Se la nuova emoticon non viene ancora visualizzata nella finestra popup **[!UICONTROL Insert emoticon]**, potrebbe essere necessario cancellare la cache. A tale scopo, utilizzare il menu **[!UICONTROL File > Clear the local cache]**.

1. La nuova emoticon è ora disponibile nelle consegne nella finestra a comparsa **[!UICONTROL Insert emoticon]** nella 61esima posizione, come configurato nei passaggi precedenti. Per ulteriori informazioni su come utilizzare gli emoticon nelle consegne, consulta questa [sezione](defining-the-email-content.md#inserting-emoticons).

   ![Inserisci finestra a comparsa emoticon con la nuova emoticon aggiunta nell&#39;ultima posizione](assets/emoticon_4.png)

1. Se nella finestra popup **[!UICONTROL Insert emoticon]** vengono visualizzati i seguenti emoticon, significa che non sono stati configurati correttamente. Verificare che il codice **[!UICONTROL U+]** o **[!UICONTROL Display order]** sia corretto in **[!UICONTROL Emoticon list]**.

   ![Inserisci finestra a comparsa emoticon con due icone incrociate rosse che contrassegnano emoticon non configurate correttamente](assets/emoticon_6.png)
