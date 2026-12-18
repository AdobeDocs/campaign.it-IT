---
title: Utilizzare i blocchi di personalizzazione
description: Scopri come utilizzare i blocchi di personalizzazione incorporati nel contenuto del messaggio
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 214ad693-d456-47ec-a9c8-199ba23c3d9c
TQID: 'https://experienceleague.adobe.com/741rGWSBuFksbOfXbuszEXq56DOI-Pfg8tEiHQLhQf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '718'
ht-degree: 18%
---
# Utilizzare i blocchi di personalizzazione{#personalization-blocks}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come inserire blocchi di personalizzazione incorporati e crearne di personalizzati in modo da poter aggiungere contenuti dinamici con un rendering specifico alle consegne.

>[!ENDSHADEBOX]

I blocchi di personalizzazione sono contenuti dinamici che contengono un rendering specifico che puoi inserire nelle consegne. Ad esempio, puoi aggiungere un logo, un messaggio di auguri o un collegamento alla pagina mirror.

Per accedere a blocchi di contenuto personalizzati, passa al nodo **[!UICONTROL Resources > Campaign Management > Personalization blocks]** dell&#39;Explorer. I blocchi di personalizzazione incorporati sono elencati in [blocchi di personalizzazione incorporati](#ootb-personalization-blocks).

Puoi anche definire nuovi blocchi per ottimizzare la personalizzazione delle consegne. [Ulteriori informazioni](#create-custom-personalization-blocks).

## Inserire blocchi di personalizzazione {#insert-personalization-blocks}

Per inserire un blocco di personalizzazione in un messaggio, effettua le seguenti operazioni:

1. Nell&#39;editor dei contenuti della consegna guidata, fai clic sull&#39;icona di personalizzazione e seleziona il menu **[!UICONTROL Include]**.
1. Select un blocco di personalizzazione dall&#39;elenco oppure fare clic sul menu **[!UICONTROL Other...]** per accedere all&#39;elenco completo.

   ![Includi sottomenu nel menu di personalizzazione elencando blocchi come Collega a pagina mirror, con Altro... alla fine](assets/perso-content-block.png)

1. Il blocco di personalizzazione viene quindi inserito come script. Viene adattato automaticamente al profilo del destinatario quando viene generata la personalizzazione.
1. Passare alla scheda **[!UICONTROL Preview]** e selezionare un destinatario per visualizzare il contenuto di questo blocco per un destinatario specifico.

Puoi includere il codice sorgente di un blocco di personalizzazione nel contenuto della consegna. Per eseguire questa operazione, selezionare **[!UICONTROL Include the HTML source code of the block]** durante la selezione.

## Blocchi di personalizzazione incorporati {#ootb-personalization-blocks}

I blocchi di personalizzazione incorporati sono:

* **[!UICONTROL Enabled by Adobe Campaign]**: inserisce il logo &quot;Abilitato da Adobe Campaign&quot;.
* **[!UICONTROL Formatting function for proper nouns]**: genera la funzione JavaScript **[!UICONTROL toSmartCase]**, che modifica la prima lettera di ogni parola in maiuscolo.
* **[!UICONTROL Greetings]**: inserisce i saluti con il nome completo del destinatario seguito da una virgola. Esempio: “Ciao John Doe,”
* **[!UICONTROL Insert logo]**: inserisce un logo definito nelle impostazioni dell&#39;istanza.
* **[!UICONTROL Link to mirror page]**: inserisce un collegamento alla [pagina mirror](mirror-page.md). Il formato predefinito è: “Se non riesci a visualizzare correttamente questo messaggio, fai clic qui”.
* **[!UICONTROL Mirror page URL]**: inserisce l&#39;URL della pagina mirror, consentendo ai designer della consegna di controllare il collegamento.
* **[!UICONTROL Offer acceptance URL in unitary mode]**: inserisce un URL che consente di impostare un&#39;offerta su **[!UICONTROL Accepted]**. Questo blocco è disponibile se il modulo di interazione è abilitato
* **[!UICONTROL Registration confirmation]**: inserisce un collegamento che consente di confermare la sottoscrizione.
* **[!UICONTROL Registration link]**: inserisce un collegamento di sottoscrizione. Questo collegamento è definito nelle impostazioni dell’istanza. Il contenuto predefinito è: “Per registrarti, fai clic qui.”
* **[!UICONTROL Registration link (with referrer)]**: inserisce un collegamento di abbonamento che consente di identificare il visitatore e la consegna. Questo collegamento è definito nelle impostazioni dell’istanza.
* **[!UICONTROL Registration page URL]**: inserisce un URL di abbonamento
* **[!UICONTROL Style of content emails]** e **[!UICONTROL Notification style]**: genera codice che formatta un&#39;e-mail con stili HTML predefiniti.
* **[!UICONTROL Unsubscription link]**: inserisce un collegamento che consente di annullare l&#39;abbonamento a tutte le consegne (inserisco nell&#39;elenco Bloccati di). Il contenuto associato predefinito è: “Hai ricevuto questo messaggio perché sei stato in contatto con ***nome organizzazione*** o una sua filiale. Per non ricevere più messaggi da ***nome organizzazione***, fai clic qui.”

## Creare blocchi di personalizzazione personalizzati {#create-custom-personalization-blocks}

>[!IMPORTANT]
>
>La versione 8.9.3 include un aggiornamento dell’elenco consentiti dell’URL esterno. Se un blocco di personalizzazione personalizzato fa riferimento a un URL esterno (ad esempio, un’immagine ospitata esternamente), assicurati che il dominio venga aggiunto all’elenco consentiti approvato della tua istanza in modo che la risorsa continui a caricarsi senza interruzioni. In qualità di amministratore di Campaign, utilizza il Pannello di controllo Campaign per aggiungere e gestire gli URL inseriti nell’elenco Consentiti. Consulta [Aggiungi autorizzazioni URL](https://experienceleague.adobe.com/it/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} per i passaggi.

Puoi definire nuovi blocchi di contenuto personalizzati da inserire dall’icona di personalizzazione.

Per creare un blocco di personalizzazione, effettua le seguenti operazioni:

1. Individua la cartella **[!UICONTROL Resources > Campaign Management > Personalization blocks]** di Campaign Explorer.
1. Sopra l&#39;elenco dei blocchi predefiniti, fare clic su **[!UICONTROL New]**.

   ![Elenco di blocchi di personalizzazione in Esplora campagne con una freccia sul pulsante Nuovo](assets/perso-new-block.png)

1. Compila le impostazioni del blocco di personalizzazione:

   ![Nuovo modulo per blocchi di personalizzazione con etichetta, nome interno, tipo di contenuto e contenuto script per un collegamento di rinuncia](assets/perso-custom-block.png)

   * Inserisci l’etichetta del blocco. Questa etichetta viene visualizzata nella finestra di inserimento del campo di personalizzazione.
   * Select: tipo di contenuto **Delivery**.
   * Abilita l&#39;opzione **[!UICONTROL Visible in the customization menus]** per rendere accessibile questo blocco dall&#39;icona di inserimento del campo di personalizzazione.
   * Se necessario, abilita l&#39;opzione **[!UICONTROL The content of the personalization block depends upon the format]**, per definire due blocchi diversi per le e-mail HTML e Text.
   * Inserisci il contenuto (in HTML, testo, JavaScript, ecc.) del blocco di personalizzazione e fare clic su **[!UICONTROL Save]**.

Una volta salvato, il nuovo blocco di personalizzazione è disponibile nell’editor di consegna.

## Video tutorial {#personalization-blocks-video}

Scopri come creare blocchi di contenuto dinamici e come utilizzarli per personalizzare il contenuto della consegna e-mail nel video seguente.

>[!VIDEO](https://video.tv.adobe.com/v/344595?captions=ita&quality=12)
