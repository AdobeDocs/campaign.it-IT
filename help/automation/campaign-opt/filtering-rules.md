---
product: campaign
title: Configurare le regole di filtro
description: Scopri come configurare le regole di filtro
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aac46a68179f8261bd6a985beee8eb9853e5ebca
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 0%
---
# Regole di filtro{#filtering-rules}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare una regola di filtro per escludere i messaggi in base ai criteri definiti in una query, come condizionarli nella consegna o nella struttura della consegna collegata e come utilizzare una tipologia di filtro.

>[!ENDSHADEBOX]

Utilizza le regole di filtro per selezionare i messaggi da escludere in base ai criteri definiti in una query. Queste regole sono collegate a una dimensione di targeting.

Le regole di filtro possono essere collegate ad altri tipi di regole (controllo, pressione, ecc.) nelle tipologie o raggruppate in una tipologia **Filtro** dedicata. [Ulteriori informazioni](#create-and-use-a-filtering-typology).

## Creare una regola di filtro {#create-a-filtering-rule}

Ad esempio, puoi filtrare gli abbonati alle newsletter per evitare che le comunicazioni vengano inviate a destinatari minorenni.

Per definire questo filtro, effettua le seguenti operazioni:

1. Individua la cartella **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** di Campaign Exporer e fai clic sull&#39;icona **Nuovo** per creare una regola di tipologia.
1. Creare una regola di tipologia **[!UICONTROL Filtering]** applicabile a tutti i canali.

   ![Nuova regola di tipologia con Filtro come tipo di regola e l&#39;opzione Tutti i canali selezionati nell&#39;elenco Canali.](assets/campaign_opt_create_filter_01.png)

1. Dalla scheda **Filtro**, modifica la dimensione di targeting predefinita in **Sottoscrizioni** (**nms:subscription**).

   ![Scheda Filtro con lo schema Sottoscrizioni (nms) selezionato come dimensione di targeting.](assets/campaign_opt_create_filter_02.png)

1. Creare il filtro utilizzando il collegamento **[!UICONTROL Edit the query from the targeting dimension...]**.

   ![Finestra di dialogo Modifica query di filtro, passaggio del tipo di destinazione, con condizioni di filtro selezionate.](assets/campaign_opt_create_filter_03.png)

1. Filtra in base all’età del destinatario e salva la condizione di filtro.

   ![Finestra di dialogo Modifica query di filtro con la condizione Età (destinatario/@age) maggiore di 18.](assets/campaign_opt_create_filter_03b.png)

1. Dalla scheda **Tipologie**, collega questa regola a una tipologia di campagna e salvala.

   ![Scheda Tipologie della regola di filtro con la finestra di dialogo Aggiungi tipologie e la tipologia Newsletter selezionate.](assets/campaign_opt_create_filter_04.png)

Quando questa regola viene utilizzata in una consegna, gli abbonati minorenni vengono esclusi automaticamente. Un messaggio specifico indica quando viene applicata la regola:

![Registro di analisi delle consegne con una freccia sulle righe che applicano le regole Escludi indirizzi e Escludi domini.](assets/campaign_opt_create_filter_05.png)

## Condizione di una regola di filtro {#condition-a-filtering-rule}

Puoi limitare il campo dell’applicazione della regola di filtro in base alla consegna o alla struttura della consegna collegata.

A questo scopo, vai alla scheda **[!UICONTROL General]** della regola di tipologia, seleziona il tipo di restrizione da applicare e crea il filtro.
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


In questo caso, anche se la regola è collegata a tutte le consegne, verrà applicata solo a quelle che corrispondono ai criteri del filtro definito.

>[!NOTE]
>
>Le tipologie e le regole di filtro possono essere utilizzate in un flusso di lavoro, nell&#39;attività **[!UICONTROL Delivery outline]**. [Ulteriori informazioni](../workflow/delivery-outline.md).

## Creare e utilizzare una tipologia di filtro {#create-and-use-a-filtering-typology}

È possibile creare **[!UICONTROL Filtering]** tipologie: contengono solo regole di filtro.

![Tipologia con l&#39;elenco Tipo impostato su Filtro e la relativa scheda Regole che elenca le regole di filtro da applicare.](assets/campaign_opt_create_typo_filtering.png)

Queste tipologie specifiche possono essere collegate a una consegna quando la destinazione è selezionata: nella procedura guidata di consegna, fai clic sul collegamento **[!UICONTROL To]**, quindi sulla scheda **[!UICONTROL Exclusions]**.

![Finestra di dialogo Seleziona destinazione, scheda Esclusioni, con il collegamento Aggiungi una regola di filtro in Regole di filtro.](assets/campaign_opt_apply_typo_filtering.png)

Quindi seleziona la tipologia di filtro da applicare alla consegna. A tale scopo, fare clic sul pulsante **[!UICONTROL Add]** e selezionare le tipologie da applicare.

Puoi anche collegare le regole di filtro direttamente tramite questa scheda, senza raggrupparle in una tipologia. A tale scopo, utilizzare la sezione inferiore della finestra.

![Scheda Esclusioni con una tipologia di filtro e una regola di filtro aggiunte tramite i due pulsanti Aggiungi.](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>Nella finestra di selezione sono disponibili solo le tipologie e le regole di filtro.
>
>Queste configurazioni possono essere definite nel modello di consegna e applicate automaticamente a tutte le nuove consegne create utilizzando il modello.
>

## Regole di esclusione del recapito messaggi predefinite {#default-deliverability-exclusion-rules}

Per impostazione predefinita sono disponibili due regole di filtro: **[!UICONTROL Exclude addresses]** ( **[!UICONTROL addressExclusions]** ) e **[!UICONTROL Exclude domains]** ( **[!UICONTROL domainExclusions]** ). Durante l’analisi e-mail, queste regole confrontano gli indirizzi e-mail dei destinatari con gli indirizzi o i nomi di dominio non consentiti contenuti in un elenco di soppressione globale crittografato gestito nell’istanza di recapito messaggi. In caso di corrispondenza, il messaggio non viene inviato al destinatario.

Questo per evitare di essere aggiunti al inserisco nell&#39;elenco Bloccati di a causa di attività dannose, in particolare l’utilizzo di uno Spamtrap. Ad esempio, se utilizzi uno Spamtrap per abbonarti tramite uno dei tuoi moduli web, un’e-mail di conferma viene inviata automaticamente a quello Spamtrap, e il tuo indirizzo viene aggiunto automaticamente al inserisco nell&#39;elenco Bloccati di.

>[!NOTE]
>
>Gli indirizzi e i nomi di dominio contenuti nell’elenco di soppressione globale sono nascosti. Nei registri di analisi della consegna è indicato solo il numero di destinatari esclusi.
