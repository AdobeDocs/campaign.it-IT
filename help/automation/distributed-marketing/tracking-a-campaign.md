---
product: campaign
title: Tracciare una campagna
description: Scopri come tracciare una campagna con Campaign Distributed Marketing
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 9904c1c6-c233-4aa2-a237-338ebde15661
TQID: https://experienceleague.adobe.com/v-ZkfPAMBCbVOb0FheuwmYILdV4uFjbGu6cv2uoKccc
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '610'
ht-degree: 0%
---
# Tracciare una campagna{#tracking-a-campaign}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come filtrare i pacchetti, modificarli, annullarli e reinizializzare un pacchetto in modo da poter tenere traccia degli ordini delle campagne in base all&#39;entità e allo stato locali.

>[!ENDSHADEBOX]

Gli operatori di entità centrali possono tenere traccia degli ordini delle campagne nell’elenco dei pacchetti di campagne.

Ciò consente loro di:

* [Filtra pacchetti](#filter-packages),
* [Modifica pacchetti](#edit-packages),
* [Annulla pacchetto](#cancel-a-package),
* [Reinizializzare un pacchetto](#reinitializing-a-package).

## Filtrare i pacchetti {#filter-packages}

Dalla scheda **[!UICONTROL Campaigns]**, puoi visualizzare l&#39;elenco di **[!UICONTROL Campaign packages]** che raggruppa tutte le campagne Distributed Marketing esistenti. Puoi filtrare questo elenco in modo da visualizzare solo le campagne pubblicate, in ritardo, in attesa di approvazione, ecc. A questo scopo, fai clic sui collegamenti nella sezione superiore di questa visualizzazione, oppure utilizza il collegamento **[!UICONTROL Filter list]** e seleziona lo stato del pacchetto della campagna da visualizzare.

![Elenco dei pacchetti della campagna con il filtro di stato aperto: in corso di modifica, in attesa di approvazione, approvato, rifiutato e altro ancora.](assets/mkg_dist_catalog_filter.png)

## Modifica pacchetti {#edit-packages}

La pagina **[!UICONTROL Campaign packages]** consente di visualizzare il riepilogo di ciascun pacchetto.

Questo riepilogo mostra le seguenti informazioni: etichetta, tipo di campagna, nonché il nome della campagna da cui è stata creata e la cartella.

Fai clic sul nome del pacchetto per modificarlo. È inoltre possibile visualizzare gli ordini in base alle entità locali e allo stato.

Queste informazioni sono disponibili anche nella visualizzazione **[!UICONTROL Campaign orders]** che elenca tutti gli ordini.

![Elenco ordini campagna che mostra ogni ordine con la relativa entità locale, campagna e stato (Disponibile o Annullato).](assets/mkg_dist_catalog_op_command_details.png)

L’operatore centrale può modificare l’ordine. Esistono due modi per farlo:

1. L’operatore può fare clic sul nome dell’ordine per modificarlo: vengono visualizzati i dettagli dell’ordine.

   ![Facendo clic su un ordine nell&#39;elenco degli ordini di Campaign, viene aperto il dashboard con stato, pacchetto, entità locale e approvazioni.](assets/mkg_dist_catalog_op_command_edit1.png)

   La scheda **[!UICONTROL Edit > General]** consente di visualizzare le informazioni immesse dall&#39;entità locale quando ha ordinato la campagna.

   ![Scheda Modifica ordine, Generale: etichetta, entità organizzativa, operatore assegnato, stato e commento dall&#39;entità locale.](assets/mkg_dist_catalog_op_command_edit1a.png)

1. L’operatore può fare clic sull’etichetta del pacchetto della campagna per modificarla e modificare alcune impostazioni.

   ![Apertura di un pacchetto dall&#39;elenco, quindi di uno degli ordini della campagna, ognuno dei quali visualizza il dashboard.](assets/mkg_dist_catalog_op_command_edit2.png)

## Annullare un pacchetto {#cancel-a-package}

L’entità centrale può annullare un pacchetto della campagna in qualsiasi momento.

Fare clic su **[!UICONTROL Cancel]** nel pacchetto della campagna **[!UICONTROL Dashboard]**.

![Annulla il pulsante del pacchetto nel dashboard del pacchetto apre la finestra di dialogo Azione sul pacchetto con un campo Commento.](assets/mkg_dist_cancel_op_from_dashboard.png)

Il campo **[!UICONTROL Comment]** consente di giustificare l&#39;annullamento.

Per **campagne locali**, l&#39;annullamento di un pacchetto ne comporta la rimozione dall&#39;elenco delle campagne di marketing disponibili.

Per **campagne collaborative**, l&#39;annullamento di un pacchetto attiva numerose azioni:

1. Tutti gli ordini relativi a questo pacchetto vengono annullati,

   ![Dashboard dei pacchetti annullato in cui sono elencati gli ordini delle campagne, ciascuno con lo stato Annullato.](assets/mkg_dist_mutual_op_cancelled.png)

1. La campagna di riferimento viene annullata e tutti i processi attivi (flussi di lavoro, consegne) vengono interrotti,

   ![Annullamento del dashboard delle campagne di riferimento con le consegne e-mail e SMS visualizzate come Interrotte.](assets/mkg_dist_mutual_op_cancelled1.png)

1. Viene inviata una notifica a tutti gli enti locali interessati.

   ![Annullamento dell&#39;e-mail del pacchetto con la notifica a un&#39;entità locale dell&#39;annullamento centralizzato della campagna.](assets/mkg_dist_mutual_op_cancelled2.png)

Se necessario, i pacchetti annullati possono essere comunque accessibili e reinizializzati dall’entità centrale (vedi sotto). Saranno offerti di nuovo agli enti locali solo dopo che saranno stati approvati e avviati. Il processo di reinizializzazione del pacchetto è illustrato di seguito.

## Reinizializzare un pacchetto {#reinitializing-a-package}

I pacchetti di campagne già pubblicati possono essere reinizializzati, modificati e resi disponibili alle entità locali.

1. Seleziona il pacchetto interessato.
1. Fare clic sul collegamento **[!UICONTROL Reinitialize the package to reuse it]** e quindi su **[!UICONTROL OK]**.

   ![Reinizializza la finestra di dialogo di conferma del pacchetto: lo stato viene modificato con il pulsante OK.](assets/mkg_dist_mutual_op_reinit.png)

1. Fare clic sul pulsante **[!UICONTROL Save]** per approvare la reinizializzazione del pacchetto.

   ![Dashboard dei pacchetti annullato con il pulsante Salva evidenziato per approvare la reinizializzazione.](assets/mkg_dist_mutual_op_reinit2.png)

1. Lo stato del pacchetto cambia in **[!UICONTROL Being edited]**. Modificalo, approvalo e pubblicalo nuovamente per ripristinarlo nell’elenco del pacchetto della campagna.

>[!NOTE]
>
>Puoi anche reinizializzare i pacchetti di campagne annullati.
