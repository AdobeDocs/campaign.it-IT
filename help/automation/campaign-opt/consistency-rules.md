---
product: campaign
title: Regole di coerenza
description: Regole di coerenza
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: dcb4ffcf-71e5-48a2-b0f7-42915a599652
TQID: 'https://experienceleague.adobe.com/KaybpQFNgtTiMgQOWX0-bNqPEMeWGWR8vb6qjZzr63k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '988'
ht-degree: 2%
---
# Regole di coerenza{#consistency-rules}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare regole di tipologia della capacità, definire il carico massimo ed escludere i messaggi in eccesso in modo da evitare di sovraccaricare la piattaforma interessata dalla consegna dei messaggi.

>[!ENDSHADEBOX]

Adobe Campaign garantisce comunicazioni coerenti grazie a un set di regole contenute nelle tipologie di campagne. Il loro obiettivo è controllare le consegne inviate ai destinatari, ad esempio volume, natura, pertinenza e così via.

**Regole di capacità**, ad esempio, possono evitare di sovraccaricare la piattaforma interessata dalla consegna dei messaggi. Ad esempio, le offerte speciali che contengono un collegamento di download non devono essere inviate a troppe persone contemporaneamente, per evitare di saturare il server; le campagne telefoniche non devono superare la capacità di elaborazione dei call center, ecc.

## Capacità di controllo {#control-capacity}

Prima di consegnare i messaggi, è necessario assicurarsi che l’organizzazione abbia la capacità (infrastruttura fisica) di elaborare la consegna, le risposte che la consegna può generare (messaggi in entrata) e il numero di chiamate da effettuare per contattare gli abbonati (capacità di elaborazione del call center), ad esempio.

Per eseguire questa operazione, creare **[!UICONTROL Capacity]** regole di tipologia.

Nell’esempio seguente, creiamo una regola di tipologia per una campagna fedeltà telefonicamente. Limitiamo il numero di messaggi a 20 al giorno, ovvero la capacità di elaborazione giornaliera di un call center. Una volta applicata la regola a due consegne, possiamo monitorare il consumo tramite i registri.

Per progettare una nuova regola di capacità, effettuare le seguenti operazioni:

1. Nella cartella **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** fare clic su **[!UICONTROL New]**.
1. Selezionare un tipo di regola **[!UICONTROL Capacity]**.

   ![Schermata di creazione della regola di tipologia con l&#39;opzione Capacità selezionata nell&#39;elenco a discesa Tipo di regola.](assets/campaign_opt_create_capacity_01.png)

1. Nella scheda **[!UICONTROL Capacity]**, crea le righe di disponibilità: nel nostro esempio, si tratta di periodi di tempo durante i quali è possibile effettuare chiamate. Selezionare un periodo di 24 ore e immettere 150 nella quantità iniziale, il che significa che il call center è in grado di gestire 150 chiamate al giorno.

   ![Scheda Capacità con la finestra di dialogo Modifica riga di disponibilità per immettere la quantità iniziale, finale e iniziale.](assets/campaign_opt_create_capacity_02.png)

   >[!NOTE]
   >
   >Le linee di disponibilità sono solo a scopo informativo. Se devi escludere i messaggi al raggiungimento del limite di capacità, fai riferimento a [Escludi messaggi al raggiungimento del limite di capacità](#exclude-messages-when-capacity-limit-reached).

1. Associa questa regola a una tipologia e fai riferimento a essa nella consegna per applicare questa regola di capacità. Per ulteriori informazioni, consulta [Applicare una tipologia a una consegna](apply-rules.md#apply-a-typology-to-a-delivery).
1. È possibile monitorare il consumo dalle schede delle regole **[!UICONTROL Consumptions]** e **[!UICONTROL Capacity]**.

   Quando una regola viene utilizzata in una consegna, le colonne **[!UICONTROL Consumed]** e **[!UICONTROL Remaining]** forniscono informazioni sul caricamento, come illustrato di seguito:

   ![Scheda Capacità che mostra una linea di disponibilità con 150 quantità iniziale, 200 consumate e -50 rimanenti.](assets/campaign_opt_create_capacity_03.png)

   Per ulteriori informazioni al riguardo, consulta [questa sezione](#monitor-consumption).

## Definire il carico massimo {#define-the-maximum-load}

Per definire il carico massimo, è necessario definire le linee di disponibilità. A tale scopo, sono disponibili due opzioni: è possibile [creare manualmente una o più righe di disponibilità](#add-availability-lines-one-by-one) o creare intervalli di disponibilità. La frequenza di questi periodi di tempo può essere automatizzata. [Ulteriori informazioni](#add-a-set-of-availability-lines).

### Aggiungere righe di disponibilità una alla volta {#add-availability-lines-one-by-one}

Per creare una riga di disponibilità, fare clic sul pulsante **[!UICONTROL Add]** e selezionare **[!UICONTROL Add an availability line]**. Inserire il periodo di disponibilità e il carico disponibile.

![Finestra di dialogo Modifica riga di disponibilità aperta dal pulsante Aggiungi, con campi di inizio, fine e quantità iniziale.](assets/campaign_opt_create_capacity_02.png)

Aggiungi tutte le righe necessarie per adattarle alla capacità di elaborazione.

### Aggiungere un set di righe di disponibilità {#add-a-set-of-availability-lines}

Per definire i periodi di disponibilità per un determinato periodo di tempo, fare clic sul pulsante **[!UICONTROL Add]** e selezionare l&#39;opzione **[!UICONTROL Add a set of availability lines]**. Indica una durata per ogni periodo di tempo e il numero di periodi da creare.

Per automatizzare la frequenza di creazione delle pagine, fare clic sul pulsante **[!UICONTROL Change]** e definire la pianificazione dei periodi di tempo.

![Finestra di dialogo Modifica riga di disponibilità con Aggiungi un set di righe di disponibilità selezionate e il pulsante Modifica per la pianificazione.](assets/campaign_opt_create_capacity_07.png)

Ad esempio, definiamo una pianificazione per creare periodi di disponibilità per tutti i giorni lavorativi a una velocità di 10 chiamate all’ora tra le 9 e le 17. A questo scopo, esegui i seguenti passaggi:

1. Selezionare il tipo di periodicità e i giorni e le ore di validità:

   ![Pianificazione modifica guidata Pagina Periodo di validità con date di inizio e fine valide selezionate da un calendario.](assets/campaign_opt_create_capacity_08.png)

1. Indicare le date di validità:

   ![Pianifica modifica guidata Pagina Periodo di validità con la data di fine validità selezionata da un calendario.](assets/campaign_opt_create_capacity_09.png)

1. Controlla la pianificazione prima di approvarla:

   ![Pagina di riepilogo della procedura guidata di modifica della pianificazione con la descrizione della pianificazione e l&#39;elenco degli orari di avvio prima della fine.](assets/campaign_opt_create_capacity_10.png)

Il flusso di lavoro **[!UICONTROL Forecasting]** crea automaticamente tutte le righe corrispondenti.

![Scheda Capacità della regola Call Center che elenca le righe di disponibilità create automaticamente dalla pianificazione.](assets/campaign_opt_create_capacity_12.png)

>[!NOTE]
>
>È consigliabile creare righe di disponibilità tramite importazioni di file. Questa scheda consente di visualizzare e controllare le linee di consumo.

## Escludi messaggi al raggiungimento del limite di capacità {#exclude-messages-when-capacity-limit-reached}

Le righe di disponibilità sono solo a scopo informativo. Per escludere i messaggi in eccesso, selezionare l&#39;opzione **[!UICONTROL Exclude from the target messages in excess of capacity]**. Questo impedisce il superamento della capacità. Per la stessa popolazione dell&#39;esempio precedente, il consumo e la capacità rimanente non possono superare la quantità iniziale:

![Scheda Capacità con Escludi dai messaggi di destinazione in eccesso di capacità selezionata: 100 consumati, 50 rimanenti.](assets/campaign_opt_create_capacity_04.png)

Il numero massimo di messaggi che possono essere elaborati viene suddiviso in modo uniforme nell’intervallo di disponibilità definito. Ciò è particolarmente importante per i call center, poiché il loro numero massimo di chiamate al giorno è limitato. Nel caso di consegne di e-mail, l&#39;opzione **[!UICONTROL Do not limit instantaneous delivery capacity]** consente di ignorare questo intervallo di disponibilità e di inviare contemporaneamente le e-mail.

![Scheda Capacità con la casella Non limitare la capacità di consegna istantanea selezionata, che mostra 150 unità consumate e 0 rimanenti.](assets/campaign_opt_create_capacity_05.png)

>[!NOTE]
>
>In caso di sovraccarico, i messaggi salvati vengono selezionati in base alla formula definita nelle proprietà di consegna.

![Scheda Tipologia delle proprietà di consegna con le impostazioni di capacità: formula di importanza e capacità del canale del call center.](assets/campaign_opt_create_capacity_06.png)

## Consumo monitor {#monitoring-consumption}

Per impostazione predefinita, le regole di capacità sono solo a scopo indicativo. Selezionare l&#39;opzione **[!UICONTROL Exclude messages in excess of capacity from the target]** per evitare il superamento del carico definito. In questo caso, i messaggi in eccesso verranno automaticamente esclusi dalle consegne utilizzando questa regola di tipologia.

Per monitorare i consumi, visualizzare i valori visualizzati nella colonna **[!UICONTROL Consumed]** della scheda **[!UICONTROL Capacity]** nella regola di tipologia.

![Scheda Capacità con l&#39;opzione di esclusione selezionata, che mostra 100 consumati e 50 rimanenti di 150 quantità iniziale.](assets/campaign_opt_create_capacity_04.png)

Per visualizzare le righe di consumo, fare clic sulla scheda **[!UICONTROL Consumptions]** nella regola.
