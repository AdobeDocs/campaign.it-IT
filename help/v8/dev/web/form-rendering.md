---
product: campaign
title: Rendering di un modulo
description: Rendering di un modulo
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 723a6c47-5323-4914-a014-58be493852cc
TQID: 'https://experienceleague.adobe.com/zLf1lFV9vVIHcEbfO5UrFo92epuVlfMUWrl64SqNfCQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1331'
ht-degree: 1%
---
# Rendering di un modulo{#form-rendering}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come selezionare un modello di rendering, personalizzare il layout, le intestazioni e i piè di pagina, definire le impostazioni di controllo e importare elementi da un modulo esistente per creare una libreria di blocchi riutilizzabili.

>[!ENDSHADEBOX]

## Selezione del modello di rendering del modulo {#selecting-the-form-rendering-template}

Le impostazioni del modulo consentono di selezionare il modello utilizzato per generare le pagine. Per accedervi, fare clic sul pulsante **[!UICONTROL Properties]** nella barra degli strumenti dei dettagli del modulo e selezionare la scheda **[!UICONTROL Rendering]**. Per impostazione predefinita sono disponibili diversi modelli (fogli di stile).

![Scheda Rendering delle proprietà del modulo con l&#39;elenco dei modelli aperto, che mostra il modulo standard e il tema da 1 al tema 7.](assets/s_ncs_admin_survey_rendering_select.png)

La sezione inferiore dell’editor consente di visualizzare un rendering del modello selezionato.

La funzione di zoom consente di modificare il modello selezionato.

![Finestra di dialogo Tema 5 modello generazione moduli con il collegamento Layout di pagina e le impostazioni CSS.](assets/s_ncs_admin_survey_render_edit.png)

Puoi modificare o ignorare questi modelli. A tale scopo, fare clic sul collegamento **[!UICONTROL Page layout...]** e personalizzare le informazioni.

![Finestra di dialogo Layout di pagina, scheda Proprietà, con l&#39;immagine del logo, larghezza e altezza e il percorso dell&#39;immagine di anteprima.](assets/s_ncs_admin_survey_render_edit_param.png)

Puoi eseguire le seguenti azioni:

* Modificare l&#39;immagine utilizzata come logo e adattarne le dimensioni,
* Specificate anche il percorso di accesso all&#39;immagine di anteprima quando gli utenti selezionano questo modello di rendering.

La scheda **[!UICONTROL Headers/Footers]** consente di modificare le informazioni visualizzate nelle intestazioni e nei piè di pagina di ogni pagina del modulo che utilizza questo modello.

![Finestra di dialogo Layout di pagina, scheda Intestazioni/Piè di pagina, con le intestazioni di pagina e le linee dei piè di pagina e i campi Posizione.](assets/s_ncs_admin_survey_render_edit_header.png)

Ogni riga della sezione **[!UICONTROL Page headers]** e **[!UICONTROL Page footers]** corrisponde a una riga nella pagina HTML. Fare clic su **[!UICONTROL Add]** per creare una nuova riga.

Select una riga esistente e fare clic sul pulsante **[!UICONTROL Detail]** per personalizzarla.

![Finestra di dialogo dei dettagli delle intestazioni di pagina con layout di pagina, schede Bordi e Carattere e contenuto delle zone sinistra e destra.](assets/s_ncs_admin_survey_render_edit_header_detail.png)

È possibile modificare il contenuto della linea, aggiungere bordi e modificare gli attributi del carattere tramite le relative schede. Fare clic su **[!UICONTROL OK]** per confermare le modifiche.

I campi **[!UICONTROL Position]** ti consentono di definire la posizione degli elementi nell&#39;intestazione e nel piè di pagina.

![Scheda Intestazioni/Piè di pagina con gli elenchi Posizione per le intestazioni e i piè di pagina, con l&#39;offerta Nascosto, Fuori dalla pagina, Nella pagina.](assets/s_ncs_admin_survey_render_edit_header_position.png)

>[!NOTE]
>
>I modelli di rendering sono archiviati nel nodo **[!UICONTROL Administration > Configuration > Form rendering]**.\
>Per ulteriori informazioni, consulta [Personalizzazione del rendering dei moduli](#customizing-form-rendering)

## Personalizzazione del rendering dei moduli {#customizing-form-rendering}

### Modifica del layout degli elementi {#changing-the-layout-of-elements}

È possibile sovraccaricare il foglio di stile per ogni elemento del modulo (campi di input, immagini, pulsanti di scelta, ecc.).

A tale scopo, utilizzare la scheda **[!UICONTROL Advanced]**.

![Scheda avanzata di un elemento modulo con impostazioni di visualizzazione quali Numero di celle e Allineamento verticale.](assets/s_ncs_admin_survey_advanced_tab.png)

Consente di definire le seguenti proprietà:

* **[!UICONTROL Label position]**: vedere [Definizione della posizione delle etichette](defining-web-forms-layout.md#defining-the-position-of-labels),
* **[!UICONTROL Label format]**: ritorno a capo automatico o nessun ritorno a capo automatico,
* **[!UICONTROL Number of cells]**: vedere [Posizionamento dei campi nella pagina](defining-web-forms-layout.md#positioning-the-fields-on-the-page),
* **[!UICONTROL Horizontal alignment]** (Sinistra, Destra, Centrata) e **[!UICONTROL Vertical alignment]** (Alta, Bassa, Media),
* **[!UICONTROL Width]** della zona: può essere espresso come percentuale o in em, punti o pixel (valore predefinito),
* Massimo **[!UICONTROL Length]**: numero massimo di caratteri consentito (per i controlli Testo, Numero e Tipo di password),
* **[!UICONTROL Lines]**: numero di righe per una zona di tipo **[!UICONTROL Multi-line text]**,
* **[!UICONTROL Style inline]**: consente di sovraccaricare il foglio di stile CSS con impostazioni aggiuntive. Questi sono separati utilizzando **;** caratteri come mostrato nell&#39;esempio seguente:

  ![Scheda Avanzate con il valore Stile in linea impostato su font-size:16pt; sfondo: blu.](assets/s_ncs_admin_survey_advanced_tab_inline.png)

### Definizione di intestazioni e piè di pagina {#defining-headers-and-footers}

I campi sono sequenziati in una struttura ad albero la cui radice ha lo stesso nome della pagina. Per modificare il nome, esegui il Select.

Il titolo della finestra deve essere immesso nella scheda **[!UICONTROL Page]** della finestra delle proprietà della maschera. Puoi anche aggiungere un set di contenuti all’intestazione e al piè di pagina (queste informazioni vengono visualizzate su ogni pagina). Questo contenuto viene immesso nelle sezioni corrispondenti della scheda **[!UICONTROL Texts]**, come illustrato di seguito:

![Scheda Pagina delle proprietà del modulo con il titolo della finestra, l&#39;intestazione e il piè di pagina della pagina.](assets/s_ncs_admin_survey_titles_config.png)

### Aggiunta di elementi all’intestazione HTML {#adding-elements-to-html-header}

È possibile immettere elementi aggiuntivi da inserire nell&#39;intestazione HTML di una pagina del modulo. A tale scopo, immettere gli elementi nella scheda **[!UICONTROL Header]** della pagina corrispondente.

Ciò ti consente di fare riferimento a un’icona che verrà visualizzata, ad esempio, nella barra del titolo della pagina.

![Scheda Intestazione pagina con un elemento di collegamento per un&#39;icona di collegamento aggiunta all&#39;intestazione di HTML.](assets/webform_header_page_tab.png)

## Definizione delle impostazioni di controllo {#defining-control-settings}

Quando l’utente compila il modulo, viene automaticamente eseguito un controllo su alcuni campi, a seconda del formato o della configurazione. Questo ti consente di rendere obbligatori alcuni campi (fai riferimento a [Definizione dei campi obbligatori](#defining-mandatory-fields)) o di controllare il formato dei dati immessi (fai riferimento a [Verifica del formato dei dati](#checking-data-format)). I controlli vengono eseguiti durante l’approvazione della pagina (facendo clic su un collegamento o un pulsante che abilita una transizione di output).

### Definizione dei campi obbligatori {#defining-mandatory-fields}

Per rendere obbligatori alcuni campi, seleziona questa opzione durante la creazione del campo.

![Scheda Generale campo con l&#39;opzione Obbligatorio selezionata per il campo Cognome.](assets/s_ncs_admin_survey_required_field.png)

Se l’utente approva questa pagina senza aver inserito il campo, viene visualizzato il seguente messaggio:

![La pagina del modulo contiene il messaggio di errore predefinito Il campo &#39;Cognome&#39; è obbligatorio e il campo vuoto è evidenziato.](assets/s_ncs_admin_survey_required_default_msg.png)

Per personalizzare il messaggio, fare clic sul collegamento **[!UICONTROL Personalize this message]**.

![Finestra di dialogo Personalizzazione messaggio aperta da Personalizzare il messaggio con testo personalizzato per un campo obbligatorio vuoto.](assets/s_ncs_admin_survey_required_custom_msg.png)

Se l’utente approva questa pagina senza aver inserito il campo, viene visualizzato il seguente messaggio:

![Pagina modulo contenente il messaggio CAMPO OBBLIGATORIO personalizzato sopra il campo vuoto evidenziato.](assets/s_ncs_admin_survey_required_custom_msg2.png)

### Verifica del formato dei dati {#checking-data-format}

Per i controlli dei moduli i cui valori sono memorizzati in un campo esistente del database, vengono applicate le regole per il campo di archiviazione.

Per i controlli dei moduli i cui valori sono memorizzati in una variabile, le regole di approvazione dipendono dal formato della variabile.

Ad esempio, se crei un controllo **[!UICONTROL Number]** per memorizzare il numero client, come mostrato di seguito:

![Campo di tipo numero che memorizza il relativo valore in una variabile client, con le finestre di dialogo Archiviazione e Modifica rami che mostrano il tipo Integer.](assets/s_ncs_admin_survey_choose_format.png)

L’utente deve immettere un numero intero nel campo del modulo.

## Definizione dei campi da visualizzare in modo condizionale {#defining-fields-conditional-display}

Puoi configurare la visualizzazione dei campi sulla pagina da visualizzare in base ai valori scelti dall’utente. Questo può essere applicato a un campo o a un gruppo di campi (quando sono raggruppati in un contenitore).

Per ogni elemento della pagina, la sezione **[!UICONTROL Visibility]** consente di definire le condizioni di visualizzazione.

![Scheda Generale contenitore con il collegamento Modifica visibilità che apre la finestra di dialogo Condizione visibilità.](assets/s_ncs_admin_survey_condition_edit.png)

Le condizioni possono riguardare il valore dei campi o delle variabili del database.

Nella finestra di selezione dei campi è possibile scegliere tra i seguenti dati:

![Select una finestra di dialogo di campo che mostra la struttura del contesto con identificatore, lingua, origine, destinatari e variabili.](assets/s_ncs_admin_survey_condition_select.png)

* La struttura principale contiene i parametri del contesto del modulo. I parametri predefiniti sono Identificatore (che corrisponde all’identificatore crittografato del destinatario), Lingua e Origine.

  Per ulteriori informazioni, consulta questa [pagina](defining-web-forms-properties.md#form-url-parameters).

* La sottostruttura **[!UICONTROL Recipients]** contiene i campi di input inseriti nel modulo e memorizzati nel database.

  Per ulteriori informazioni, vedere [Memorizzazione dei dati nel database](web-forms-answers.md#storing-data-in-the-database).

* La sottostruttura **[!UICONTROL Variables]** contiene le variabili disponibili per questo modulo. Per ulteriori informazioni, vedere [Memorizzazione dei dati in una variabile locale](web-forms-answers.md#storing-data-in-a-local-variable).

Per ulteriori informazioni, consulta il caso d&#39;uso disponibile qui: [Visualizzazione di opzioni diverse a seconda dei valori selezionati](use-cases-web-forms.md#displaying-different-options-depending-on-the-selected-values).

È inoltre possibile condizionare la visualizzazione delle pagine del modulo utilizzando l&#39;oggetto **[!UICONTROL Test]**. Per ulteriori informazioni, consulta questa [pagina](defining-web-forms-page-sequencing.md#conditional-page-display).

## Importazione di elementi da un modulo esistente {#importing-elements-from-an-existing-form}

È possibile importare campi o contenitori da altri moduli Web. Questo consente di creare una libreria di blocchi riutilizzabili che verranno inseriti nei moduli, ad esempio il blocco di indirizzi, l’area di abbonamento alla newsletter e così via.

Per importare un elemento in un modulo, attieniti alla seguente procedura:

1. Modificare la pagina in cui si desidera inserire uno o più elementi, quindi fare clic su **[!UICONTROL Import an existing block]** nella barra degli strumenti.

   ![Barra degli strumenti dell&#39;editor di pagine con il pulsante Importa un blocco esistente evidenziato.](assets/s_ncs_admin_survey_import_block.png)

1. Select il modulo Web contenente i campi da importare e scegliere i contenitori e i campi da importare.

   ![Importa una finestra di dialogo di blocco esistente con un&#39;applicazione Web di origine e i blocchi da importare sono selezionati.](assets/s_ncs_admin_survey_import_block_selection.png)

   >[!NOTE]
   >
   >L&#39;icona **[!UICONTROL Edit link]** a destra del nome del modulo di origine consente di visualizzare il modulo Web selezionato.

1. Fare clic su **[!UICONTROL Ok]** per confermare l&#39;inserimento.

   ![Struttura delle pagine dopo l&#39;importazione, che ora contiene i campi Cognome, Paese, N. account ed E-mail.](assets/s_ncs_admin_survey_import_block_rendering.png)
