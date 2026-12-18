---
title: Configurare collegamenti tracciati
description: Scopri come configurare collegamenti tracciati nelle consegne
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '654'
ht-degree: 5%
---
# Configurare collegamenti tracciati {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come visualizzare gli URL, impostare la modalità e la categoria di tracciamento di ciascun collegamento e racchiudere gli URL tra delimitatori in modo da poter tenere traccia del comportamento dei destinatari ed evitare collegamenti interrotti.

>[!ENDSHADEBOX]

Per ogni consegna, puoi tracciare la ricezione dei messaggi e l’attivazione dei collegamenti inseriti nel contenuto del messaggio. In questo modo puoi tracciare il comportamento dei destinatari in seguito alle azioni di consegna per le quali sono stati oggetto di targeting.

>[!NOTE]
>
>I collegamenti nel contenuto delle e-mail che contengono la personalizzazione devono essere tracciati con una sintassi specifica. Scopri come aggiungere nelle e-mail collegamenti che possono essere personalizzati e che supportano il tracciamento in [Tracciare collegamenti personalizzati](personalized-links.md).

Il tracciamento dei messaggi è abilitato per impostazione predefinita. Per personalizzare il tracciamento degli URL, effettua le seguenti operazioni:

1. Select l&#39;opzione **[!UICONTROL Display URLs]** nella sezione inferiore dell&#39;assistente alla consegna, sotto il contenuto del messaggio.

   ![Contenuto HTML di consegna con l&#39;opzione URL di visualizzazione sotto il contenuto, non ancora selezionato](assets/s_ncs_user_email_del_display_urls.png)

   Quando selezioni un URL dall’elenco degli URL tracciati, questo viene evidenziato nel contenuto della consegna, ad eccezione del collegamento nella pagina speculare e del collegamento di annullamento dell’abbonamento forniti per impostazione predefinita.

   ![Elenco di URL tracciati con un URL selezionato e il relativo collegamento corrispondente evidenziato nel contenuto della consegna](assets/s_ncs_user_email_del_show_urls.png)

1. Per ogni URL del messaggio, seleziona se attivare o meno il tracciamento.

   >[!IMPORTANT]
   >
   >Quando l’URL del collegamento viene utilizzato come etichetta, si consiglia di disattivare il tracciamento per evitare rischi di rifiuto a causa del phishing.
   >
   >Ad esempio, se l’URL www.adobe.com è inserito nel messaggio e il tracciamento è attivato, il contenuto del collegamento ipertestuale verrà modificato in https://nlt.adobe.net/r/?id=xxxxxx. Ciò significa che potrebbe essere considerato come fraudolento dai clienti dei messaggi dei destinatari.

1. Se necessario, modifica l’etichetta di tracciamento, fai doppio clic sull’etichetta e immettine una nuova.

   >[!NOTE]
   >
   >È possibile modificare le etichette degli URL tracciati e delle etichette per semplificare la lettura delle informazioni durante il tracciamento delle consegne. Due URL o due etichette con lo stesso nome verranno sommati durante il calcolo del conteggio dei clic.

1. Se necessario, modificare la modalità di tracciamento, selezionare una nuova modalità nella colonna **[!UICONTROL Tracking]** che corrisponda al collegamento di destinazione, come illustrato di seguito:

   ![Elenco a discesa delle colonne di tracciamento che elenca le modalità di tracciamento per un URL, da Abilitato a Pagina mirror](assets/s_ncs_user_select_tracking_mode.png)

   Per ogni singolo URL, puoi impostare la modalità di tracciamento su uno dei seguenti valori:

   * **[!UICONTROL Enabled]**: attiva il tracciamento su questo URL.
   * **[!UICONTROL Not tracked]**: disattiva il tracciamento su questo URL.
   * **[!UICONTROL Always enabled]**: attiva sempre il tracciamento di questo URL. Queste informazioni vengono salvate in modo che, se l’URL viene nuovamente visualizzato in un messaggio futuro, il suo tracciamento viene attivato automaticamente.
   * **[!UICONTROL Never tracked]**: non attiva mai il tracciamento di questo URL. Queste informazioni vengono salvate in modo che, se l’URL viene nuovamente visualizzato in un messaggio futuro, il suo tracciamento viene disattivato automaticamente.
   * **[!UICONTROL Opt-out]**: considera questo URL come URL di rinuncia o di annullamento dell&#39;abbonamento.
   * **[!UICONTROL Mirror page]**: considera questo URL come un URL della pagina mirror.

1. È inoltre possibile selezionare una categoria per ogni URL tracciato nell&#39;elenco a discesa della colonna **[!UICONTROL Category]**. Queste categorie possono essere visualizzate nei report, ad esempio nel report **[!UICONTROL URLs and click streams]** (vedi [URL e flussi di clic](../reporting/delivery-reports.md#urls-and-click-streams)). Le categorie sono definite in un&#39;enumerazione specifica: **[!UICONTROL urlCategory]**. Ulteriori informazioni su come utilizzare le enumerazioni in [Gestione enumerazioni](../config/enumerations.md).

## Best practice per i delimitatori URL {#url-delimiters}

Si consiglia vivamente di includere gli URL nei delimitatori nella scheda **[!UICONTROL Text content]** prima di applicare la formula di tracciamento. I delimitatori URL immessi in questa scheda vengono utilizzati da Adobe Campaign per identificare gli URL all’interno delle stringhe di caratteri. Puoi utilizzare queste coppie di delimitatori:

* Parentesi ( )
* Parentesi [ ]
* Parentesi graffe { }

In questo esempio, l&#39;URL https://www.adobe.com/it è seguito da un punto e virgola. Il punto e virgola può essere interpretato dai client e-mail dei destinatari come parte dell’URL. Di conseguenza, il collegamento potrebbe essere interrotto. Per evitare questo problema, puoi racchiudere l’URL nei delimitatori in uno dei seguenti modi:

* (https://www.adobe.com/it)
* [https://www.adobe.com/it];
* {https://www.adobe.com/it};
