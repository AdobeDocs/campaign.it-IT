---
product: campaign
title: Personalizzare i cubi
description: Scopri le best practice per l’implementazione dei cubi in Adobe Campaign
feature: Reporting
role: Developer
level: Beginner
exl-id: 300aedd0-6b5d-4264-bd63-e26a41ab64db
TQID: 'https://experienceleague.adobe.com/-qDOwpBmI9ao2jCcHw4ex8Ft-qyIGnPggcQJuDdUAkQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1820'
ht-degree: 1%
---
# Personalizzare i cubi{#cube-custom}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come raggruppare i valori con il binning dei dati, utilizzare gli aggregati e definire e personalizzare le misure nei cubi in modo da semplificare la visualizzazione dei dati e manipolare grandi volumi di dati.

>[!ENDSHADEBOX]

## Binning dati {#data-binning}

Utilizza il data binning per semplificare la visualizzazione dei dati raggruppando i valori in base ai criteri. A seconda delle informazioni disponibili, puoi definire gruppi di età, raggruppare i domini e-mail, limitare l’enumerazione dei valori, limitare esplicitamente i dati in modo da visualizzare e raggruppare tutti gli altri dati in una riga o colonna dedicata, ecc.

Nel complesso, sono disponibili tre tipi di binning:

1. Utilizzo di intervalli di valori definiti manualmente. Ad esempio, età, carrello medio, numero di consegne aperte, ecc. Per ulteriori informazioni, fare riferimento a [Definizione di ogni contenitore](#defining-each-bin).
1. Dinamicamente, a seconda dei valori di un&#39;enumerazione [&#128279;](../config/enumerations.md): visualizza solo i valori contenuti nell&#39;enumerazione, tutti gli altri valori sono raggruppati in &#39;Altri&#39;. Per ulteriori informazioni, consulta [Gestione dinamica dei contenitori](#dynamically-managing-bins).
1. Utilizzando intervalli di valori, raggruppando tutti gli altri. Ad esempio, i giovani tra i 18 e i 25 anni, tra i 26 e i 59 anni e gli altri. Per ulteriori informazioni, consulta [Creazione di intervalli di valori](#creating-value-ranges).

Per abilitare il binning, selezionate la casella appropriata durante la creazione della quota.

![Finestra di dialogo per la creazione di Dimension con l&#39;opzione Abilita binning selezionata in Configura binning.](assets/cube-class.png)

Puoi creare i raccoglitori manualmente o collegarli a una [enumerazione](../config/enumerations.md) esistente.

Adobe Campaign fornisce anche un assistente per il binning automatico: i valori possono essere suddivisi in N gruppi o raggruppati in base ai valori più frequenti nel database.

### Definisci ogni raccoglitore {#define-each-bin}

Per creare ogni raccoglitore singolarmente, selezionare l&#39;opzione **[!UICONTROL Define each bin]** e utilizzare la tabella per creare i vari raccoglitori.

![Impostazioni binning di Dimension con l&#39;opzione Definisci ogni contenitore selezionata e una tabella Bins vuota.](assets/cube-binning.png)

Fare clic sul pulsante **[!UICONTROL Add]** per creare un nuovo raccoglitore ed elencare i valori che verranno raggruppati nel raccoglitore.

![Finestra di dialogo Nuovo raccoglitore con un elenco di valori, francese e italiano, e il pulsante Aggiungi per elencare altri valori.](assets/cube-add-new-bin.png)

Nell&#39;esempio seguente, le lingue sono raggruppate in tre categorie: inglese/tedesco/olandese, francese/italiano/spagnolo e altri.

![Dimensione lingua con due raccoglitori: francese, italiano, spagnolo e inglese, tedesco, olandese; altri valori etichettati Altri.](assets/cube-add-new-bin-2.png)

È possibile utilizzare una maschera SQL per combinare più valori in un filtro. A tale scopo, selezionare **[!UICONTROL Yes]** nella colonna **[!UICONTROL Use an SQL mask]** e immettere il filtro SQL da applicare nella colonna **[!UICONTROL Value or expression]**.

<!--In the example below, all email domains that start with **yahoo** (yahoo.fr, yahoo.com, yahoo.be, etc.), or with **ymail** (ymail.com, ymail.eu, etc.) will be grouped under the label **YAHOO!**, as well as addresses with the **rocketmail.com** domain.-->

### Gestione dinamica dei raccoglitori {#dynamically-manage-bins}

I valori possono essere gestiti dinamicamente tramite enumerazioni. Ciò significa che verranno visualizzati solo i valori contenuti nell’enumerazione. Quando i valori di enumerazione cambiano, il contenuto del cubo viene adattato automaticamente.

Per creare questo tipo di binning di valore, attieniti alla procedura seguente:

1. Crea una nuova dimensione e abilita il binning.
1. Select l&#39;opzione **[!UICONTROL Dynamically link the values to an enumeration]** e selezionare l&#39;enumerazione corrispondente.

   ![Collegare dinamicamente i valori a un&#39;opzione di enumerazione selezionata, con l&#39;elenco delle enumerazioni disponibili aperto.](assets/cube-link-to-enum.png)

   Ogni volta che i valori di enumerazione vengono aggiornati, i raccoglitori corrispondenti vengono adattati automaticamente.

   Ulteriori informazioni sulle enumerazioni in [Gestisci enumerazioni](../config/enumerations.md).

### Creare intervalli di valori {#create-value-ranges}

Puoi raggruppare i valori in intervalli in base a un intervallo desiderato.

Per definire manualmente gli intervalli, fare clic sul pulsante **[!UICONTROL Add]** e selezionare **[!UICONTROL Define a range]**:

Specificare quindi i limiti inferiore e superiore e fare clic su **[!UICONTROL Ok]** per confermare.

### Genera automaticamente raccoglitori {#generate-bins-automatically}

È inoltre possibile generare automaticamente i raccoglitori. A tale scopo, fare clic sul collegamento **[!UICONTROL Generate bins...]**.

Puoi effettuare le seguenti operazioni:

* **[!UICONTROL Recover the most frequently used values]**

  Se si generano 4 raccoglitori, verranno visualizzati i 4 valori utilizzati più di frequente, mentre gli altri verranno contati e raggruppati nella categoria &quot;Altri&quot;.

* **[!UICONTROL Generate bins in the form of slots]**

  Per lo stesso esempio, Adobe Campaign crea automaticamente 4 slot di valori delle stesse dimensioni per visualizzare i valori nel database.

In questo caso, il filtro selezionato nello schema dei fatti viene ignorato.

### Enumerazioni {#enumerations}

Per migliorare la pertinenza e la leggibilità di un rapporto, Adobe Campaign consente di creare enumerazioni specifiche per raggruppare valori diversi nello stesso raccoglitore. Queste enumerazioni, riservate al binning, sono referenziate nei cubi e quindi visualizzate nei rapporti.

Adobe Campaign offre anche un’enumerazione sui domini che consente di visualizzare un elenco dei domini e-mail di tutti i contatti nel database, raggruppati per ISP, come illustrato nell’esempio seguente:

![Rapporto origine client e dominio e-mail con domini e-mail raggruppati per ISP (AOL, Free, Gmail, Microsoft, Yahoo, Others).](assets/nmx_report_sample.png)

Viene creato utilizzando il seguente modello:

![Enumerazione domini impostata su Riservata al binning, con i relativi valori (AOL, Free, Gmail, Microsoft, Yahoo) e alias di dominio.](assets/nmx_enum_domain.png)

Per creare un report utilizzando questa enumerazione, creare un cubo utilizzando la dimensione **[!UICONTROL Email domain]**. Scegliere l&#39;opzione **[!UICONTROL Enable binning]** e quindi **[!UICONTROL Dynamically link the values to an enumeration]**. Selezionare quindi l&#39;enumerazione **Domains** come illustrato in precedenza. Tutti i valori senza alias specificato verranno raggruppati sotto l&#39;etichetta **Altri**.

Quindi, crea un report basato su questo cubo per visualizzare i valori.

È sufficiente modificare l’enumerazione per aggiornare il rapporto correlato. Ad esempio, crea il valore **Adobe** e aggiungi l&#39;alias **adobe.com**. Il report verrà aggiornato automaticamente con il valore Adobe a livello di enumerazione.

![Aggiunta dell&#39;alias neolane.com all&#39;enumerazione Domains, che aggiunge una riga Neolane al report.](assets/nmx_add_alias.png)

L&#39;enumerazione **[!UICONTROL Domains]** viene utilizzata per generare report incorporati che visualizzano l&#39;elenco dei domini. Per adattare il contenuto di questi rapporti, puoi modificare questo elenco.

È possibile creare altre enumerazioni riservate per il binning e utilizzarle in altri cubi: tutti i valori alias verranno raggruppati nei raccoglitori specificati nella prima scheda di enumerazione.

Ulteriori informazioni sulle enumerazioni in [Impostazioni interfaccia di Campaign](../../v8/config/ui-settings.md).

## Aggregati in cubi {#calculate-and-use-aggregates}

I volumi di dati più grandi possono essere calcolati in aggregati.

Gli aggregati sono utili quando si manipolano grandi volumi di dati. Vengono aggiornati automaticamente in base alle impostazioni definite nella casella del flusso di lavoro dedicato, per integrare negli indicatori i dati raccolti più di recente

Gli aggregati vengono definiti nella scheda relativa di ciascun cubo.

![Scheda Aggregati di un cubo in Esplora risorse, in cui sono elencati gli aggregati del cubo con il pulsante Aggiungi.](assets/cube-agregate.png)

>[!NOTE]
>
>Il flusso di lavoro per l’aggiornamento dei calcoli aggregati può essere configurato nell’aggregato stesso, oppure l’aggregato può essere aggiornato tramite un flusso di lavoro esterno collegato al cubo pertinente.

Per creare un nuovo aggregato, attenersi alla procedura descritta di seguito.

1. Fare clic sulla scheda **[!UICONTROL Aggregates]** del cubo, quindi sul pulsante **[!UICONTROL Add]**.
1. Inserisci un’etichetta per l’aggregato, quindi aggiungi le dimensioni da calcolare.
1. Select una dimensione e un livello. Ripetere questo processo per ogni dimensione e livello.
1. Fare clic sulla scheda **[!UICONTROL Workflow]** per creare il flusso di lavoro di aggregazione.

   * L&#39;attività **[!UICONTROL Scheduler]** consente di definire la frequenza degli aggiornamenti di calcolo. Il modulo di pianificazione è descritto in [Configurazione dell&#39;attività di pianificazione](../../automation/workflow/scheduler.md#configuring-scheduler-activity).
   * L&#39;attività **[!UICONTROL Aggregate update]** consente di selezionare la modalità di aggiornamento da applicare: completo o parziale.

     Per impostazione predefinita, durante ogni calcolo viene eseguito un aggiornamento completo. Per abilitare un aggiornamento parziale, seleziona l’opzione pertinente e definisci le condizioni di aggiornamento.

## Definire le misure {#define-measures}

I tipi di misure sono definiti nella scheda **[!UICONTROL Measures]** del cubo. Puoi calcolare somme, medie, deviazioni, ecc.

È possibile creare tutte le misure necessarie, quindi selezionare la misura da mostrare o nascondere nella tabella. Per ulteriori informazioni al riguardo, consulta [questa sezione](#displaying-measures).

Per definire una nuova misura, attenersi alla seguente procedura:

1. Fare clic sul pulsante **[!UICONTROL Add]** sopra l&#39;elenco delle misure e selezionare il tipo di misura e la formula da calcolare.

   ![Finestra di dialogo per la creazione delle misure con l&#39;elenco Operatori aperto: Count, Sum, Minimum, Maximum, Average e altri.](assets/cube-create-a-measure.png)

1. Se necessario, e a seconda dell’operatore, scegli l’espressione interessata dall’operazione.

   Il pulsante **[!UICONTROL Advanced selection]** consente di creare formule di calcolo complesse. Per ulteriori informazioni, consulta [Query](../../automation/workflow/query.md).

1. Il collegamento **[!UICONTROL Filter the measure data...]** consente di limitare il campo di calcolo e di applicarlo solo a dati specifici nel database.

   ![Filtrare le condizioni di una misura con l&#39;elenco degli operatori aperto nell&#39;espressione BasketMusic.](assets/cube-create-measure-2.png)

1. Immettere l&#39;etichetta della misura e aggiungere una descrizione, quindi fare clic su **[!UICONTROL Finish]** per crearla.

## Personalizzare le misure {#display-measures}

Puoi configurare la visualizzazione delle misure nella tabella in base alle tue esigenze:

* la sequenza di visualizzazione delle misure. [Ulteriori informazioni](#display-sequence)
* le informazioni da mostrare/nascondere nel rapporto. [Ulteriori informazioni](#configuring-the-display)
* quali misure visualizzare: percentuale, totale, numero di decimali, ecc. [Ulteriori informazioni](#changing-the-type-of-measure-displayed)

### Sequenza di visualizzazione {#display-sequence}

Le misure calcolate nel cubo vengono configurate tramite il pulsante **[!UICONTROL Measures]**.

Spostate le linee per modificare la sequenza di visualizzazione. Nell&#39;esempio seguente, i dati francesi vengono spostati in fondo all&#39;elenco, ovvero vengono visualizzati nell&#39;ultima colonna.

![Configura la finestra delle misure in cui trascinando la misura francese fino alla fine si sposta la colonna per ultima nel report.](assets/cube-in-report-settings.png)

### Configurare la visualizzazione {#configuring-the-display}

La configurazione di misure, linee e colonne può essere eseguita singolarmente per ciascuna misura o in generale. Un’icona specifica ti consente di accedere alla finestra di selezione della modalità di visualizzazione.

* Fare clic sull&#39;icona **[!UICONTROL Edit the configuration of the pivot table]** per accedere alla finestra di configurazione.

  È possibile scegliere se visualizzare o meno le etichette delle misure e configurarne il layout (righe o colonne).

![Finestra di dialogo per la configurazione della tabella pivot con l&#39;elenco Orientamento (in righe, in colonne), le opzioni Etichette, Allineamento e Didascalia.](assets/cube-pivot-table-config-details.png)

Le opzioni di colore consentono di evidenziare valori importanti per facilitarne la lettura.

![Configurazione della tabella pivot con la sezione Colorazione: Attiva, Misura utilizzata, Limite inferiore, Limite superiore e Scala colori.](assets/cube-pivot-table-color.png)

### Modificare il tipo di misura visualizzato {#changing-the-type-of-measure-displayed}

All’interno di ogni misura, puoi definire l’unità e la formattazione da applicare.

![Configurare la finestra delle misure con Etichetta, Formattazione, Numero di posizioni decimali, Posizionamento unità e unità per una misura.](assets/cube-pivot-table-config-units.png)

## Condividere il rapporto {#share-a-report}

Una volta configurato il rapporto, puoi salvarlo e condividerlo con altri operatori.

A tale scopo, fare clic sull&#39;icona **[!UICONTROL Show the report properties]** e abilitare l&#39;opzione **[!UICONTROL Share this report]**.

![Finestra di dialogo delle proprietà del report con l&#39;opzione Condividi il report impostata su Sì, più i campi Categoria e Rilevanza.](assets/cube_share_option.png)

Specifica la categoria a cui appartiene il rapporto e la relativa pertinenza. <!--For more on this, refer in [this page](../../reporting/using/configuring-access-to-the-report.md#report-display-context) to the **Display sequence** and **Defining the filtering options** sections.-->

Per confermare queste modifiche, devi salvare il rapporto.

## Creare i filtri {#create-filters}

È possibile creare filtri per la visualizzazione di una sezione dei dati.

Per eseguire questa operazione:

1. Fare clic sull&#39;icona **[!UICONTROL Add a filter]**.

   ![Barra degli strumenti dei report con l&#39;icona Aggiungi filtro evidenziata sopra la tabella pivot Client per società.](assets/cube_add_filter.png)

1. Select la dimensione interessata dal filtro

1. Select il tipo di filtro e il relativo livello di precisione.

   ![Aggiungi una finestra di dialogo di filtro con caselle di controllo per selezionare gli intervalli di valori da mantenere, ad esempio gli intervalli di età.](assets/cube_ceate_filter.png)

1. Una volta creato, il filtro viene visualizzato sopra il rapporto.

   Fai clic sul filtro per modificarlo. Fai clic sulla croce per eliminarla.

   Puoi combinare tutti i filtri necessari: verranno tutti visualizzati in quest’area.

   ![Area filtro sopra il report che mostra tre filtri combinati: Città, Società ed Età.](assets/cube_multiple_filters.png)

Ogni volta che un filtro viene modificato (aggiunto, rimosso, modificato), il rapporto deve essere ricalcolato.

I filtri possono essere creati anche in base a una selezione. A tale scopo, selezionare le celle, le righe e le colonne di origine, quindi fare clic sull&#39;icona **[!UICONTROL Add a filter]**.

Per selezionare una riga, una colonna o una cella, fare clic su di essa con il pulsante sinistro del mouse. Per deselezionare, fai di nuovo clic su.

![I miei CLIENT eseguono il report con la linea LONDRA selezionata e l&#39;icona Filtro sulla selezione evidenziata.](assets/cube_create_filter_from_selection.png)

Il filtro viene applicato automaticamente e aggiunto alla zona del filtro sopra il rapporto.

![Report filtrato su Londra, con il filtro Città = Londra visualizzato nell&#39;area del filtro sopra il report.](assets/cube_create_filter_display.png)
