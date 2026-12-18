---
product: campaign
title: Modificare i contenuti
description: Modificare i contenuti
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: 968430d6-b1dd-47f8-8b31-39aaa18bc05c
TQID: 'https://experienceleague.adobe.com/vk9ll3YorktZfTylENZ1dgtDU3lfJeT2WHx991jY4dw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1612'
ht-degree: 0%
---
# Modificare i contenuti{#editing-content}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come definire le condizioni di visibilità, collegare i campi del modulo ai campi del database e aggiungere azioni e collegamenti in modo da poter visualizzare gli elementi della pagina in base a una condizione.

>[!ENDSHADEBOX]

## Definizione di una condizione di visibilità {#defining-a-visibility-condition}

Puoi specificare una condizione di visibilità in un elemento della pagina web: questo elemento sarà visibile solo se la condizione viene rispettata.

Per aggiungere una condizione di visibilità, selezionare un blocco e immetterla nel campo **[!UICONTROL Visibility condition]** utilizzando l&#39;editor di espressioni.

![Editor di contenuti con il campo Condizione di visibilità e l&#39;icona di modifica evidenziati nel pannello delle opzioni di blocco a destra](assets/dce_add_condition.png)

>[!NOTE]
>
>La modifica avanzata delle espressioni è presentata in [questa pagina](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/data/query/query-editor){target="_blank"} (documentazione di Campaign v8).

![Finestra di dialogo dell&#39;editor di espressioni con l&#39;elenco Campi disponibili, l&#39;elenco delle funzioni e il pulsante Inserisci](assets/dce_popup_visibilitycondition.png)

Queste condizioni adottano la sintassi dell&#39;espressione XTK (ad esempio **ctx.recipient.@email != &quot;&quot;** o **ctx.recipient.@status==&quot;0&quot;**). Per impostazione predefinita, tutti i campi sono visibili.

>[!NOTE]
>
>Non è possibile modificare i blocchi dinamici non visibili, ad esempio i menu a discesa.

## Aggiunta di un bordo e uno sfondo {#adding-a-border-and-background}

Puoi aggiungere un **bordo** a un blocco selezionato. I bordi vengono definiti utilizzando tre opzioni: stile, dimensione e colore.

![Finestra di dialogo Bordi con stile, dimensione, selettore colore e anteprima con sfondi trasparenti, chiari e scuri](assets/dce_popup_border.png)

È inoltre possibile definire un **colore di sfondo** selezionando un colore dal grafico a colori.

![Finestra di dialogo Indietro con selettore colore, cursore opacità e Anteprima con opzioni Trasparente, Chiaro e Scuro](assets/dce_popup_background.png)

## Modifica dei moduli {#editing-forms}

### Modifica delle proprietà dei dati per un modulo {#changing-the-data-properties-for-a-form}

Puoi collegare i campi del database con zone di input, pulsanti di scelta o blocchi di tipo casella di controllo.

![Opzioni della zona di input (testo) con la sezione Dati modulo, Campo impostato su No data e l&#39;opzione obbligatoria Sì/No](assets/dce_sidebar_field.png)

>[!NOTE]
>
>I campi predefiniti sono quelli dello schema di archiviazione dell&#39;applicazione Web.

L&#39;area di input **field** consente di selezionare un campo di database da collegare al campo modulo.

Per impostazione predefinita, i campi offerti sono quelli della tabella **nms:recipient**.

![Campo della finestra di dialogo Destinatario in cui sono elencati i campi nms:recipient quali E-mail, Nome e Cognome](assets/dce_field_selection.png)

L&#39;opzione **Campo obbligatorio** consente di autorizzare l&#39;approvazione della pagina solo se l&#39;utente ha compilato il campo. Se non viene compilato un campo obbligatorio, viene visualizzato un messaggio di errore.

Per i pulsanti di scelta e le caselle di controllo, **è richiesta una configurazione aggiuntiva**.

In effetti, se il modello utilizzato non contiene un valore per impostazione predefinita, devi completarlo nell’editor.

Per eseguire questa operazione:

* Fare clic sull&#39;icona **[!UICONTROL Edit]**.

  ![Opzioni casella di controllo con la sezione Dati modulo e l&#39;icona Modifica evidenziate sopra le impostazioni Tipo, Campo e Obbligatorio](assets/dce_sidebar_options.png)

* Immettere il valore dell&#39;elenco dettagliato (definito dal campo selezionato) nel campo **[!UICONTROL Value]**.

  ![Finestra di dialogo Dati modulo con il valore se selezionato e il valore se non selezionato campi evidenziati](assets/dce_sidebar_completeoptionradio.png)

### Modifica dei campi modulo {#modifying-form-fields}

I campi modulo, ad esempio i pulsanti di scelta, le zone di input, gli elenchi a discesa e così via, possono essere modificati dalle barre degli strumenti.

Ciò significa che è possibile:

* Eliminare il blocco contenente i campi modulo utilizzando l&#39;icona **[!UICONTROL Delete]**.
* Duplica il campo selezionato creando un nuovo blocco utilizzando l&#39;icona **[!UICONTROL Duplicate]**.
* Modificare la finestra **[!UICONTROL Form data]** per collegare un campo del database alla zona del modulo utilizzando l&#39;icona **[!UICONTROL Edit]**.

  ![Finestra di dialogo Dati modulo con il selettore Campo impostato su No data e l&#39;interruttore obbligatorio Sì/No](assets/dce_toolbar_formblock_edition.png)

## Aggiunta di un&#39;azione a un pulsante {#adding-an-action-to-a-button}

Quando l’utente fa clic su un pulsante, puoi definire un’azione associata. A questo scopo, seleziona l’azione da eseguire dall’elenco a discesa.

![Opzioni collegamento ipertestuale con elenco a discesa Azione Per definire, Nessuno, Aggiorna, Pagina successiva e Passaggio precedente](assets/dce_sidebar_button.png)

Le azioni disponibili sono le seguenti:

* **[!UICONTROL Refresh]** : aggiorna la pagina corrente.
* **[!UICONTROL Next page]** : crea un collegamento alla pagina successiva nell&#39;applicazione Web.
* **[!UICONTROL Previous page]** : crea un collegamento alla pagina precedente nell&#39;applicazione Web.

>[!NOTE]
>
>Il valore **[!UICONTROL None]** ti consente di non attivare il pulsante.

Puoi modificare l’etichetta collegata al pulsante nel campo corrispondente.

## Aggiunta di un collegamento {#adding-a-link}

Puoi inserire un collegamento in qualsiasi elemento della pagina: immagine, parola, gruppo di parole, blocco di testo, ecc.

A questo scopo, seleziona l’elemento e utilizza la prima icona dal menu a comparsa.

![Barra degli strumenti di blocco con l&#39;icona Inserisci evidenziata, utilizzata per aprire il menu dei collegamenti](assets/dce_insertlink_icon.png)

Questa icona ti consente di accedere a tutti i tipi di collegamenti disponibili.

![Menu di inserimento con campi Personalization, blocchi Personalization e tipi di collegamento: URL esterno, azione, applicazione Web](assets/dce_insertlink_menu.png)

I blocchi e i campi di personalizzazione possono essere inseriti solo in blocchi di tipo Testo.

>[!NOTE]
>
>Per ogni tipo di collegamento, puoi configurare la modalità di apertura: seleziona la finestra di destinazione nell&#39;elenco a discesa **Target**. Questo valore corrisponde al tag HTML **`<target>`**.
>
>L&#39;elenco delle **destinazioni** disponibili è il seguente:
>
>* Altro (IFrame)
>* Finestra superiore (_top)
>* Finestra padre (_parent)
>* Nuova finestra (_blank)
>* Finestra corrente (_self)
>* Comportamento predefinito del browser
>

### Collegamento a un URL {#link-to-a-url}

L&#39;opzione **Collega a un URL esterno** consente di aprire qualsiasi URL dal contenuto di origine.

![Inserisci una finestra di dialogo di collegamento per un URL esterno con i campi URL e Target](assets/dce_toolbar_imgblock_externallink.png)

Immetti l&#39;indirizzo del collegamento in questione nel campo **URL**. Il campo URL deve essere immesso come: **https://www.myURL.com**.

### Collegamento a un’applicazione web {#link-to-a-web-application}

L&#39;opzione **Collega a un&#39;applicazione Web** consente di accedere a un&#39;applicazione Web Adobe Campaign.

![Inserisci una finestra di dialogo di collegamento per un&#39;applicazione Web con l&#39;applicazione Web e i campi di destinazione](assets/dce_toolbar_imgblock_appweb.png)

Select l&#39;applicazione Web dal campo corrispondente.

L&#39;elenco delle applicazioni Web suggerite corrisponde alle applicazioni disponibili nel nodo **[!UICONTROL Resources > Online > Web Applications]**.

### Collegamento a un’azione {#link-to-an-action}

Il **collegamento che definisce un&#39;azione** consente di configurare un&#39;azione quando si fa clic su un elemento di origine.

![Inserisci una finestra di dialogo di collegamento per un&#39;azione con i campi Azione e Destinazione](assets/dce_toolbar_imgblock_action.png)

>[!NOTE]
>
>Le azioni disponibili sono descritte in dettaglio nella sezione [Aggiunta di un&#39;azione a un pulsante](#adding-an-action-to-a-button).

### Eliminare un collegamento {#delete-a-link}

Dopo aver inserito un collegamento, la barra degli strumenti offre due nuove icone: **Modifica collegamento** e **Interrompi collegamento** che consentono di interagire con il collegamento creato.

* **[!UICONTROL Edit link]** consente di visualizzare una finestra con tutti i parametri del collegamento.
* **[!UICONTROL Break the link]** ti consente di eliminare, dopo la conferma, il collegamento e tutti i parametri correlati.

>[!NOTE]
>
>Se il collegamento viene eliminato, il contenuto viene comunque mantenuto.

## Modifica degli attributi dei caratteri {#changing-font-attributes}

Quando selezionate un elemento di testo, potete modificare gli attributi del carattere (stile, formato).

![Pulsanti della barra degli strumenti Testo: ingrandire o ridurre il carattere, il grassetto, il corsivo, la sottolineatura, l&#39;allineamento, il colore di sfondo e il colore del carattere](assets/dce_toolbar_txt.png)

Le opzioni disponibili sono le seguenti:

* Icona **Ingrandisci carattere**: aumenta le dimensioni del testo selezionato (aggiungere `<span style="font size:">`)
* **Icona Riduci font**: riduce le dimensioni del testo selezionato (aggiungi `<span style="font size:">`)
* Icona **Bold**: applica il grassetto al testo selezionato (applica il tag `<strong> </strong>` al testo a capo)
* Icona **Corsivo**: rende il testo selezionato corsivo (testo a capo con il tag `<em> </em>`)
* Icona **Sottolineato**: rende il testo selezionato sottolineato (testo a capo con il tag `<span style="text-decoration: underline;">`)
* **Icona Allinea a sinistra**: allinea il testo a sinistra del blocco selezionato (aggiungere style=&quot;text-align: left;&quot;)
* Icona **Centra**: centra il testo per il blocco selezionato (aggiungi style=&quot;text-align: center;&quot;)
* **Icona Allinea a destra**: allinea il testo a destra del blocco selezionato (aggiungere style=&quot;text-align: right;&quot;)
* **Cambia il colore di sfondo** icona: consente di modificare il colore di sfondo per il blocco selezionato (aggiungere style=&quot;background-color: rgba(170, 86, 255, 0.87))
* Icona **Cambia colore del testo**: consente di modificare il colore del testo del blocco selezionato o solo del testo selezionato (`<span style="color: #CODE">`)

>[!NOTE]
>
>* Icona **Elimina**: elimina il blocco e tutto il relativo contenuto.
>
>* Icona **Duplica**: duplica il blocco e tutti gli stili ad esso correlati.

## Gestione di immagini e animazioni {#managing-images-and-animations}

Digital Content Editor consente di lavorare su **qualsiasi tipo di immagine** compatibile con i browser.

>[!CAUTION]
>
>Non devi richiamare file esterni in un tag **script** della pagina HTML. Questi file non verranno importati sul server Adobe Campaign.

### Aggiunta/eliminazione/duplicazione di un’immagine {#adding---deleting---duplicating-an-image}

Per inserire un&#39;immagine, seleziona un blocco di tipo Immagine e fai clic sull&#39;icona **Immagine**.

![Barra degli strumenti per blocchi di immagini con l&#39;icona Immagine evidenziata per l&#39;inserimento di un&#39;immagine](assets/dce_insert_image.png)

Select un file di immagine salvato localmente.

![Finestra di dialogo per la selezione delle immagini con il pulsante Sfoglia per scegliere un file di immagine locale](assets/dce_popup_imgupload.png)

L&#39;icona **Elimina** elimina il tag contenente l&#39;immagine.

L&#39;icona **Duplica** duplica il tag e il relativo contenuto.

>[!CAUTION]
>
>Quando si duplica un&#39;immagine, gli identificatori relativi alla nuova immagine vengono eliminati.

### Modifica delle proprietà dell’immagine {#editing-image-properties}

Quando selezioni un blocco contenente un’immagine, puoi accedere alle seguenti proprietà:

* **Didascalia** consente di definire la didascalia collegata all&#39;immagine (corrisponde all&#39;attributo HTML **alt**).
* **Dimensioni** consente di specificare la dimensione dell&#39;immagine, in pixel.

  ![Finestra di dialogo Dimensioni con campi Larghezza e Altezza in pixel, entrambi impostati su 96](assets/dce_popup_imgsize.png)

## Aggiunta di contenuti di personalizzazione {#adding-personalization-content}

### Inserimento di un campo di personalizzazione {#inserting-a-personalization-field}

L&#39;opzione **Campo Personalization** per l&#39;icona Inserisci consente di aggiungere un campo di database al contenuto, ad esempio il nome del destinatario. Questa opzione è disponibile solo per i blocchi di testo.

![Inserisci una finestra di dialogo di elemento in cui sono elencati i campi Destinatario, ad esempio E-mail, Nome e Cognome](assets/dce_toolbar_textblock_persofield.png)

Per impostazione predefinita, i campi offerti provengono dalla tabella **[!UICONTROL Recipient]**. Se necessario, modificare le proprietà dell&#39;applicazione Web per selezionare un&#39;altra tabella.

Il nome del campo viene visualizzato nell’editor ed evidenziato in giallo. Verrà sostituito dal profilo del destinatario di destinazione al momento della generazione della personalizzazione (ad esempio, quando si visualizza l’anteprima di una pagina di destinazione).

Un esempio è presentato nella sezione [Inserimento di un campo di personalizzazione](creating-a-landing-page.md#inserting-a-personalization-field).

### Inserimento di un blocco di personalizzazione {#inserting-a-personalization-block}

L&#39;opzione **Blocco Personalization** consente di inserire blocchi dinamici e personalizzati nel contenuto. Ad esempio, puoi aggiungere un logo o un messaggio di saluto. Non è disponibile per i blocchi di tipo Testo.

![Inserisce una finestra di dialogo di elemento in cui sono elencati blocchi di personalizzazione quali Saluti, Inserisci logo e Collegamento per annullare l&#39;abbonamento](assets/dce_toolbar_textblock_persoblock.png)

Una volta inserito, il nome del blocco di personalizzazione viene visualizzato nell’editor ed evidenziato in giallo. Viene adattato automaticamente al profilo del destinatario quando viene generata la personalizzazione.

Per ulteriori informazioni sui blocchi di personalizzazione incorporati e su come definire blocchi di personalizzazione personalizzati, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalization-blocks.html?lang=it){target="_blank"}.
