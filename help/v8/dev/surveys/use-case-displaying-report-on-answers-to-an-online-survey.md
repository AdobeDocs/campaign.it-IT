---
product: campaign
title: 'Caso di utilizzo: visualizzazione di un report sulle risposte a un sondaggio online'
description: 'Caso di utilizzo: visualizzazione di un report sulle risposte a un sondaggio online'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 0%
---
# Caso d’uso: visualizzare un rapporto sulle risposte a un sondaggio online{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un flusso di lavoro che raccoglie le risposte ai sondaggi in un elenco, crea un cubo dall&#39;elenco e crea un report con una tabella pivot che ti consenta di visualizzare la suddivisione delle risposte.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>I sondaggi non sono disponibili per [distribuzioni FFDA di Campaign](../../architecture/enterprise-deployment.md).



Le risposte ai sondaggi di Adobe Campaign possono essere raccolte e analizzate utilizzando rapporti dedicati.

Nell’esempio seguente, vogliamo raccogliere le risposte a un sondaggio online e visualizzarle in una tabella pivot.

Applica i seguenti passaggi:

1. Creazione di un flusso di lavoro per recuperare le risposte al sondaggio e memorizzarle in un elenco.
1. Creazione di un cubo utilizzando i dati dell&#39;elenco.
1. Creazione di un rapporto con la tabella pivot e visualizzazione della suddivisione delle risposte.

Prima di iniziare questo caso d’uso, devi avere accesso a un sondaggio e a una serie di risposte da analizzare.

>[!NOTE]
>
>Questo caso d&#39;uso può essere implementato solo se hai acquisito l&#39;opzione **Gestione sondaggi**. Controlla il contratto di licenza.

## Passaggio 1: creazione del flusso di lavoro di raccolta e archiviazione dei dati {#step-1---creating-the-data-collection-and-storage-workflow}

Per raccogliere le risposte al sondaggio, attieniti alla seguente procedura:

1. Crea un flusso di lavoro e inserisci un&#39;attività **[!UICONTROL Answers to a survey]**. Per ulteriori informazioni sull&#39;utilizzo di questa attività, vedere [Utilizzo dei dati raccolti](publish-track-and-use-collected-data.md#using-the-collected-data).
1. Modifica l’attività e seleziona il sondaggio di cui desideri analizzare le risposte.
1. Abilita l&#39;opzione **[!UICONTROL Select all the answer data]** per raccogliere tutte le informazioni.

   ![Attività risposte al sondaggio nel flusso di lavoro Sondaggio online con un sondaggio selezionato e tutti i dati delle risposte Select abilitati.](assets/reporting_usecase_1_01.png)

1. Select le colonne da estrarre (in questo caso, seleziona tutti i campi archiviati). Questi sono i campi che contengono le risposte.

   ![Finestra di dialogo Colonne aggiuntive Select per scegliere i campi archiviati da aggiungere alle colonne di output.](assets/reporting_usecase_1_02.png)

1. Una volta configurata la casella raccolta risposte, posizionare un&#39;attività di tipo **[!UICONTROL List update]** per salvare i dati.

   ![Flusso di lavoro con un&#39;attività di risposte al sondaggio collegata da una transizione dei risultati a un&#39;attività di aggiornamento elenco.](assets/reporting_usecase_1_04.png)

   In questa attività, specificare l&#39;elenco da aggiornare e deselezionare l&#39;opzione **[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]**: le risposte vengono aggiunte alla tabella esistente. Questa opzione consente di fare riferimento all&#39;elenco in un cubo. Lo schema collegato all’elenco non verrà rigenerato per ogni aggiornamento, il che garantisce l’integrità del cubo che utilizza questo elenco.

   ![Finestra di dialogo per l&#39;aggiornamento dell&#39;elenco con l&#39;opzione Rimuovi e riutilizza l&#39;elenco se esiste, deselezionata, in modo che le risposte vengano aggiunte all&#39;elenco.](assets/reporting_usecase_1_03.png)

1. Avvia il flusso di lavoro per confermarne la configurazione.

   ![Diagramma del flusso di lavoro del sondaggio online con le risposte al sondaggio connesse all&#39;aggiornamento dell&#39;elenco, pronto per l&#39;avvio.](assets/reporting_usecase_1_05.png)

   L&#39;elenco specificato viene creato e include lo schema delle risposte al sondaggio.

1. Aggiungi una pianificazione per automatizzare la raccolta giornaliera di risposte e l’aggiornamento dell’elenco.

   Le attività **[!UICONTROL List update]** e **[!UICONTROL Scheduler]** sono descritte in dettaglio in .

## Passaggio 2 - Creazione del cubo, delle relative misure e dei relativi indicatori {#step-2---creating-the-cube--its-measures-and-its-indicators}

Puoi quindi creare il cubo e configurarne le misure, che verranno utilizzate per creare gli indicatori che verranno visualizzati nel rapporto. Per ulteriori informazioni sulla creazione e la configurazione dei cubi, consulta [Introduzione ai cubi](../../reporting/gs-cubes.md).

In questo esempio, il cubo si basa sui dati dell&#39;elenco alimentato dal flusso di lavoro creato in precedenza.

![Finestra di dialogo del cubo Risposte al sondaggio online utilizzando un elenco selezionato e l&#39;elenco WEB REP come elenco dei fatti.](assets/reporting_usecase_2_01.png)

Definire le dimensioni e le misure da visualizzare nel rapporto. In questo caso, si desidera visualizzare la data del contratto e il paese del rispondente.

![Scheda Dimensioni cubo con Paese e Reparto e scheda Misure con Contratto Risposto, 2016 e 2017.](assets/reporting_usecase_2_02.png)

La scheda **[!UICONTROL Preview]** consente di controllare il rendering del report.

## Passaggio 3: creazione del rapporto e configurazione del layout dei dati all’interno della tabella {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

Puoi quindi creare un rapporto basato su questo cubo ed elaborare i dati e le informazioni.

![Creazione di una nuova pagina di report con il modello di cubo Sondaggio online risposte selezionato e il pulsante Crea.](assets/reporting_usecase_3_01.png)

Adatta le informazioni da visualizzare in base alle tue esigenze.

![Tabella report sondaggio online dei conteggi dei contratti 2016 e 2017 per paese, con la dimensione Paese nelle righe.](assets/reporting_usecase_3_02.png)
