---
title: Creazione di un cubo in Adobe Campaign
description: Scopri come creare i cubi
feature: Reporting
role: Developer
level: Beginner
exl-id: 03a6816b-e51a-4eaf-ab76-02d24f97ba46
TQID: 'https://experienceleague.adobe.com/XLxFJOA5J9hP-CxI3JmYBHyvCBZyerwJYBrX1IkvrMY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1037'
ht-degree: 1%
---
# Creare un cubo{#create-a-cube}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come selezionare la tabella di lavoro, definire dimensioni e creare indicatori per un cubo in modo da poter esportare i dati direttamente in un report o inserire una tabella pivot basata su un cubo.

>[!ENDSHADEBOX]

## Area di lavoro del cubo {#cube-workspace}

Per accedere ai cubi, passa a **[!UICONTROL Administration > Configuration > Cubes]** da Esplora campagne.

![Nodo cubi in Amministrazione > Configurazione in Esplora risorse, con l&#39;elenco dei cubi e i dettagli del cubo selezionati](assets/cube-node.png)

Con i cubi è possibile:

* Esporta i dati direttamente in un report, progettato nella scheda **[!UICONTROL Reports]** della piattaforma Adobe Campaign.

  A questo scopo, crea un nuovo rapporto e seleziona il cubo da utilizzare.

  ![Creazione di un nuovo report dai modelli di cubo disponibili, con Destinatari selezionati e un&#39;etichetta inserita prima della creazione](assets/create-new-cube.png)

  I cubi vengono visualizzati come modelli in base ai rapporti creati. Dopo aver scelto un modello, fare clic su **[!UICONTROL Create]** per configurare e visualizzare il nuovo report.

  Puoi adattare le misure, modificare la modalità di visualizzazione o configurare la tabella, quindi visualizzare il rapporto utilizzando il pulsante principale.

  ![Nuovo report basato su un cubo, con campi Misure, Età e Paese/Area e il pulsante per visualizzare la tabella pivot](assets/display-cube-table.png)

* Fare riferimento a un cubo nella casella **[!UICONTROL Query]** di un report per utilizzare i relativi indicatori, come illustrato di seguito:

  ![Attività Query di un report con l&#39;opzione Usa un cubo selezionata e un cubo scelto nel campo Cubo](assets/cube-report-query.png)

* Inserire una tabella pivot basata su un cubo in una pagina qualsiasi di un report. A tale scopo, fare riferimento al cubo da utilizzare nella scheda **[!UICONTROL Data]** della tabella pivot sulla pagina interessata.

  ![Scheda dati di una tabella pivot in una pagina di un report, con un cubo selezionato nel campo Cubo e nelle dimensioni Età e Città](assets/cube-in-a-report.png)

  Per ulteriori informazioni, consulta [Esplorare i dati in un report](cube-tables.md#explore-the-data-in-a-report).


>[!CAUTION]
>
>Per creare i cubi sono necessarie le autorizzazioni di amministratore.
>

## Creare un cubo{#cube-create}

Prima di creare un report cubo, identificare le dimensioni e le misure rilevanti e crearle nel cubo.

Per creare un cubo, attenersi alla procedura descritta di seguito.

1. Select il tavolo di lavoro. [Ulteriori informazioni](#select-the-work-table).
1. Definite le quote. [Ulteriori informazioni](#define-dimensions).
1. Definire le misure. [Ulteriori informazioni](#build-indicators).
1. Creare aggregati (facoltativo). [Ulteriori informazioni](customize-cubes.md#calculate-and-use-aggregates).

Nell’esempio seguente, scopri come creare rapidamente un cubo semplice in un rapporto per esportare le relative misure.

### Select il tavolo di lavoro {#select-the-work-table}

Per creare un cubo, effettuare le seguenti operazioni:

1. Fare clic sul pulsante **[!UICONTROL New]** sopra l&#39;elenco dei cubi.

   ![Finestra di dialogo Nuovo cubo con le opzioni relative all&#39;origine dei fatti, il campo Schema dei fatti, un&#39;etichetta e il pulsante Salva](assets/create-a-cube.png)

1. Select lo schema che contiene gli elementi che desideri esplorare (noto anche come &quot;schema dei fatti&quot;). In questo esempio, selezionare la tabella predefinita **Destinatario**.
1. Fare clic su **[!UICONTROL Save]** per creare il cubo, che verrà aggiunto all&#39;elenco dei cubi. Ora puoi utilizzare le schede per configurarlo.

1. Fare clic sul collegamento **[!UICONTROL Filter the source data...]** per applicare i calcoli del cubo ai dati del database.

   ![Scheda Generale del cubo con il collegamento Filtra i dati di origine che apre la finestra di dialogo Modifica filtro con la condizione Età superiore a 18](assets/cube-filter-source.png)

### Definire le dimensioni {#define-dimensions}

Una volta creato il cubo, definirne le dimensioni. Le dimensioni sono gli assi di analisi definiti per ciascun cubo in base al relativo schema fact. Queste sono le dimensioni analizzate nell’analisi, come il tempo (anno, mese, data), una classificazione di prodotti o contratti (famiglia, riferimento, ecc.), un segmento di popolazione (per città, fascia di età, stato, ecc.).

Per creare le quote, effettuate le seguenti operazioni:

1. Passare alla scheda **[!UICONTROL Dimension]** del cubo e fare clic sul pulsante **[!UICONTROL Add]** per creare una nuova dimensione.
1. In **[!UICONTROL Expression field]**, fare clic sull&#39;icona **[!UICONTROL Edit expression]** per selezionare il campo che contiene i dati interessati.

   ![Scheda Dimensioni con il pulsante Aggiungi e la finestra di dialogo della nuova dimensione; l&#39;icona Modifica espressione seleziona il campo](assets/cube-add-dimension.png)

1. In questo esempio, stiamo selezionando il destinatario **Età**. Per questo campo, puoi definire il binning per raggruppare le pagine e semplificare la lettura delle informazioni. È consigliabile utilizzare il binning quando è probabile che siano presenti più valori separati.

Per eseguire questa operazione, selezionare l&#39;opzione **[!UICONTROL Enable binning]**. [Ulteriori informazioni](customize-cubes.md#data-binning).

1. Aggiungi una dimensione di tipo **Date**. In questo caso, vogliamo visualizzare le date di creazione del profilo del destinatario. A tale scopo, fare clic su **[!UICONTROL Add]** e selezionare il campo **[!UICONTROL Creation date]** nella tabella dei destinatari.
Puoi personalizzare la modalità di visualizzazione della data. A questo scopo, seleziona la gerarchia da utilizzare e i livelli da generare:

![Finestra di dialogo della dimensione Data di creazione con i livelli per creare opzioni: Anni, Trimestri, Mesi, Giorni e Ore](assets/cube-date-dimension.png)

Nel nostro esempio, vogliamo visualizzare solo anni, mesi e giorni. Tieni presente che non è possibile lavorare contemporaneamente con settimane e semestri/mesi: questi livelli non sono compatibili.

1. Crea un’altra dimensione per analizzare i dati relativi alla città del destinatario. A questo scopo, aggiungi una nuova dimensione e seleziona la città nel nodo **[!UICONTROL Location]** dello schema del destinatario.

È possibile abilitare il binning per semplificare la lettura delle informazioni e collegare i valori a una [enumerazione](../config/enumerations.md).

Select l’enumerazione dall’elenco a discesa. Questa enumerazione deve essere definita come **[!UICONTROL Reserved for binning]**.

![Dimensione città con abilitazione binning, collega dinamicamente i valori a un&#39;enumerazione e Label degli altri valori](assets/cube-dimension-with-enum.png)

Verranno visualizzati solo i valori nell’enumerazione. Gli altri saranno raggruppati sotto l&#39;etichetta definita nel campo **[!UICONTROL Label of the other values]**.

Per ulteriori informazioni, consulta [Gestione dinamica dei raccoglitori](customize-cubes.md#dynamically-manage-bins).

### Creare indicatori {#build-indicators}

Una volta definite le dimensioni, specificate una modalità di calcolo per i valori da visualizzare nelle celle.

A tale scopo, creare gli indicatori nella scheda **[!UICONTROL Measures]**. Crea tutte le misure presenti nelle colonne da visualizzare nei rapporti basati su questo cubo.

Per creare gli indicatori, effettua le seguenti operazioni:

1. Passare alla scheda **[!UICONTROL Measures]** e fare clic sul pulsante **[!UICONTROL Add]**.
1. Select tipo di misura e formula da applicare. In questo esempio, stiamo contando il numero di donne tra i destinatari. La misura si basa sullo schema dei fatti e utilizza l&#39;operatore **[!UICONTROL Count]**.

   ![Finestra di dialogo Nuova misura con la misura definita utilizzando lo schema dei fatti, l&#39;operatore Count e il collegamento Filtra dati misura](assets/cube-new-measure.png)

   Utilizza il collegamento **[!UICONTROL Filter the measure data...]** per selezionare solo donne. [Ulteriori informazioni](customize-cubes.md#define-measures).

   ![Finestra di dialogo Modifica filtro con la condizione Genere uguale a e il valore Femmina selezionati nell&#39;elenco Valore](assets/cube-filter-measure-data.png)

1. Immettere l&#39;etichetta della misura e salvarla.

   ![Le donne completate misurano con l&#39;operatore Count, il genere del filtro è uguale a Femmina e il campo Label prima del salvataggio](assets/cube-save-measure.png)

1. Salvare il cubo.


È ora possibile creare un report basato su questo cubo. [Ulteriori informazioni](cube-tables.md).
