---
product: campaign
title: Creare una campagna collaborativa
description: Scopri come creare una campagna collaborativa
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: edf887fb-c391-405c-b3cf-dc34aed69c53
TQID: https://experienceleague.adobe.com/UrdZY0sxtcDwZZd5sfgOcsyCKn1lQ8tIs8UlS8rHV4Y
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1189'
ht-degree: 2%
---
# Creare una campagna collaborativa{#creating-a-collaborative-campaign-intro}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare una campagna collaborativa per modulo, per campagna, per approvazione target o come campagna semplice e come creare un pacchetto di campagna in modo da rendere disponibile una campagna per le entità locali.

>[!ENDSHADEBOX]

L&#39;entità centrale crea campagne collaborative dai **modelli di campagne Marketing distribuito**. Consulta [Introduzione al marketing distribuito](about-distributed-marketing.md).

## Creare una campagna collaborativa {#creating-a-collaborative-campaign}

Per configurare una campagna collaborativa, fare clic sulla cartella **[!UICONTROL Campaign management > Campaigns]**, quindi sull&#39;icona **[!UICONTROL New]**.

>[!NOTE]
>
>Oltre a **[!UICONTROL collaborative campaigns (by campaign)]**, queste campagne possono essere configurate ed eseguite tramite un&#39;interfaccia web.

Il processo di configurazione per un database di campagne collaborative è simile a quello di un modello di campagna locale. Le specifiche dei diversi tipi di campagne di collaborazione sono descritte di seguito.

### Per modulo {#by-form}

Per creare una campagna collaborativa (per modulo), è necessario selezionare il modello **[!UICONTROL Collaborative campaign (by form)]**.

![Finestra di dialogo per una nuova campagna di marketing con il modello di campagna collaborativa (per modulo) selezionato.](assets/mkg_dist_mutual_op_form2.png)

Nella scheda **[!UICONTROL Edit]**, fai clic sul collegamento **[!UICONTROL Advanced campaign parameters...]** per accedere alla scheda **Marketing distribuito**.

Selezionare l&#39;interfaccia Web **Per modulo**. Questo tipo di interfaccia consente di creare campi di personalizzazione che verranno utilizzati dalle entità locali durante l’ordine di una campagna. Consulta [Creazione di una campagna locale (per modulo)](examples.md#creating-a-local-campaign--by-form-).

Salva la campagna. È ora possibile utilizzarlo dalla visualizzazione **Pacchetti campagna** nella scheda **Campaign** facendo clic sul pulsante **[!UICONTROL Create]**.

La visualizzazione **[!UICONTROL Campaign Package]** consente di utilizzare modelli di campagna locali (preconfigurati o duplicati), nonché campagne di riferimento per campagne collaborative, allo scopo di creare campagne per le diverse entità organizzative.

![Elenco dei pacchetti della campagna con la finestra di dialogo per la creazione del pacchetto e l&#39;elenco a discesa della campagna di riferimento aperti.](assets/mkg_dist_mutual_op_form1b.png)

### Per campagna {#by-campaign}

Per creare una campagna collaborativa (per campagna), è necessario selezionare il modello **[!UICONTROL Collaborative campaign (by campaign) (opCollaborativeByCampaign)]**.

![Finestra di dialogo per una nuova campagna di marketing con il modello per campagna collaborativa selezionato.](assets/mkg_dist_mutual_op_by_op2.png)

Quando ordina la campagna, l’entità locale può completare i criteri predefiniti dall’entità centrale e valutare la campagna prima di ordinarla.

Quando un ordine per una **campagna collaborativa (per campagna)** viene approvato dall&#39;entità centrale, viene creata una campagna figlio per l&#39;entità locale. Una volta disponibile, l’entità locale può quindi modificare:

* il flusso di lavoro della campagna,
* regole di tipologia,
* e di personalizzazione.

L’entità locale esegue la campagna figlio. L’entità centrale esegue la campagna principale.

L&#39;entità centrale può visualizzare tutte le campagne secondarie collegate a una **campagna collaborativa (per campagna)** da questo dashboard (tramite il collegamento **[!UICONTROL List of associated campaigns]**).

![Dashboard collaborativo delle campagne con il collegamento Elenco delle campagne collegate che apre l&#39;elenco delle campagne collegate.](assets/mkg_dist_mutual_op_by_op.png)

### Per approvazione target {#by-target-approval}

Per creare una campagna collaborativa (per approvazione target), è necessario selezionare il modello **[!UICONTROL Collaborative campaign (by target approval)]**.

![Finestra di dialogo per una nuova campagna di marketing con il modello Campagna collaborativa (per approvazione target) selezionato.](assets/mkg_dist_mutual_op_by_valid.png)

>[!NOTE]
>
>In questa modalità, l’entità centrale non deve specificare le entità locali.

Il flusso di lavoro della campagna deve integrare l&#39;attività di tipo **Approvazione locale**. I parametri di attività sono i seguenti:

* **[!UICONTROL Action to perform]**: notifica di approvazione di Target.
* **[!UICONTROL Distribution context]**: Esplicito.
* **[!UICONTROL Data distribution]**: distribuzione entità locale.

**È necessario creare la distribuzione dei dati di tipo di entità locale**. Il modello di distribuzione dati consente di limitare il numero di record da un elenco di valori di raggruppamento. In **[!UICONTROL Resources > Campaign management > Data distribution]**, fare clic sull&#39;icona **[!UICONTROL New]** per creare un nuovo **[!UICONTROL Data distribution]**. Per ulteriori informazioni sulla distribuzione dei dati,

![Modulo di distribuzione dati con dimensione di targeting, campo di distribuzione e tipo di assegnazione entità locale.](assets/mkg_dist_data_distribution.png)

Selezionare la **dimensione di targeting** e la **[!UICONTROL Distribution field]**. Per **[!UICONTROL Assignment type]**, selezionare **Entità locale**.

Nella scheda **[!UICONTROL Distribution]**, aggiungi un campo per ogni entità locale e specifica il valore.

![Scheda Dettaglio di una distribuzione di dati che elenca il valore di ogni campo di distribuzione, il conteggio fisso e l&#39;entità locale.](assets/mkg_dist_data_distribution2.png)

Puoi aggiungere una seconda **approvazione Target** dopo l&#39;attività di tipo **Consegna** per configurare un report su di essa.

Nel messaggio di notifica per la creazione della campagna, l’entità locale riceve un elenco di contatti predefinito dai parametri dell’entità centrale.

![Collegamento tramite e-mail di approvazione di Target a una pagina Web in cui l&#39;entità locale rivede il proprio elenco di contatti.](assets/mkg_dist_mutual_op_by_valid1.png)

L’entità locale può eliminare alcuni contatti in base al contenuto della campagna.

![Pagina di approvazione di Target con alcuni contatti cancellati, un commento e il pulsante Approva targeting.](assets/mkg_dist_mutual_op_by_valid2.png)

### Semplice {#simple}

Per creare una semplice campagna collaborativa, è necessario selezionare il modello **[!UICONTROL Collaborative campaign (simple)]**.

## Creazione di un pacchetto di campagne collaborative {#creating-a-collaborative-campaign-package}

Per rendere una campagna disponibile alle entità locali, l’entità centrale deve creare un pacchetto di campagna.

Applica i seguenti passaggi:

1. Nella sezione **[!UICONTROL Navigation]** della pagina **Campagne**, fai clic sul collegamento **[!UICONTROL Campaign packages]**.
1. Fai clic sul pulsante **[!UICONTROL Create]**.
1. La sezione nella parte superiore della finestra consente di selezionare il modello **[!UICONTROL New collaborative package (mutualizedEmpty)]**.
1. Seleziona la campagna di riferimento.
1. Specifica l’etichetta, la cartella e la pianificazione di esecuzione per il pacchetto della campagna.

### Date {#dates}

Le date di inizio e di fine definiscono il periodo di visibilità della campagna nell’elenco dei pacchetti della campagna.

Per **campagne collaborative**, l&#39;entità centrale deve specificare la scadenza per la registrazione e la personalizzazione.

>[!NOTE]
>
>**[!UICONTROL Personalization deadline]** consente all&#39;entità centrale di scegliere una scadenza entro la quale le entità locali devono aver consegnato i documenti (fogli di calcolo, immagini) da utilizzare per configurare la campagna. Questa non è un’opzione obbligatoria. Il passaggio secondario di questa data non influirà sull’implementazione della campagna.

![Finestra di dialogo del pacchetto Campaign con la sezione Pianificazione di esecuzione, incluse le scadenze di personalizzazione e registrazione.](assets/s_advuser_mkg_dist_create_mutual_entry.png)

### Pubblico {#audience}

L’entità centrale deve specificare le entità locali coinvolte per campagna non appena viene creata la campagna collaborativa.

![Finestra di dialogo del pacchetto della campagna con il pulsante Aggiungi che apre la selezione di entità locali per il pubblico.](assets/s_advuser_mkg_dist_create_mutual_entry2.png)

>[!CAUTION]
>
>Impossibile approvare **[!UICONTROL Simple, by form and by campaign collaborative campaign kits]** a meno che non siano state specificate le entità locali rilevanti.

### Modalità di approvazione {#approval-modes}

Per **campagne collaborative**, puoi specificare la modalità di approvazione dell&#39;ordine.

![Scheda Modifica pacchetto Campaign con l&#39;elenco a discesa Modalità di approvazione che offre le opzioni Manuale e Automatica.](assets/mkg_dist_edit_kit1.png)

In modalità manuale, l’entità locale deve abbonarsi alla campagna per poter partecipare.

In modalità automatica, l’entità locale è preabbonata alla campagna. Può annullare l’abbonamento alla campagna o modificarne i parametri senza aver bisogno dell’approvazione dell’entità centrale.

![E-mail di iscrizione alla campagna con i collegamenti Rifiuta l&#39;iscrizione e Modifica i parametri dell&#39;ordine.](assets/mkg_dist_edit_kit2.png)

### Notifiche {#notifications}

La configurazione per le notifiche è identica alle notifiche per un’entità locale. Consulta [Notifiche](creating-a-local-campaign.md#notifications).

## Ordinare una campagna {#ordering-a-campaign}

Quando una campagna collaborativa viene aggiunta all&#39;elenco dei pacchetti della campagna, le entità locali appartenenti al pubblico definito dall&#39;entità centrale ricevono una notifica (le **campagne collaborative (per approvazione target)** non hanno un pubblico predefinito). Il messaggio inviato contiene un collegamento che consente di registrarsi alla campagna, come illustrato di seguito:

![E-mail di iscrizione alla campagna con il collegamento Registra per la campagna e i dettagli del pacchetto.](assets/mkg_dist_mutual_op_notification.png)

Questo messaggio consente inoltre alle entità locali di visualizzare la descrizione immessa dall’operatore centrale che ha creato il pacchetto, nonché i documenti collegati alla campagna. Questi non appartengono alla campagna stessa, anche se forniscono informazioni aggiuntive su di essa.

Dopo aver effettuato l’accesso tramite un’interfaccia web, gli operatori locali possono immettere informazioni personalizzate per la campagna collaborativa che desiderano ordinare:

![Pagina Web ordine campagna in cui l&#39;entità locale immette un&#39;etichetta ordine e un commento ordine.](assets/mkg_dist_mutual_op_command.png)

Dopo che un ente locale ha completato la registrazione, gli enti centrali ricevono una notifica via e-mail per approvare l’ordine.

![Approvazione dell&#39;e-mail dell&#39;ordine della campagna e della pagina di approvazione dell&#39;ordine con le opzioni Accetta e Rifiuta e un commento.](assets/mkg_dist_mutual_op_valid_command.png)

Per ulteriori informazioni, consulta la sezione [Processo di approvazione](creating-a-local-campaign.md#approval-process).

## Approvare un ordine {#approving-an-order}

Il processo di approvazione di un ordine di pacchetti di campagne collaborative è lo stesso utilizzato per una campagna locale. Consulta [Approvazione di un ordine](creating-a-local-campaign.md#approving-an-order).
