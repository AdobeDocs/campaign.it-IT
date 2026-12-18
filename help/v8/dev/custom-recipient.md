---
title: Modificare la tabella dei destinatari predefinita
description: Scopri come utilizzare una tabella dei destinatari personalizzata
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# Utilizzare una tabella dei destinatari personalizzata{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri quando utilizzare una tabella dei destinatari personalizzata in modo da evitare flussi di aggiornamento da e verso il database di Campaign, come configurare la tua istanza e quali consigli e limitazioni applicare.

>[!ENDSHADEBOX]

Adobe Campaign viene fornito con una tabella di profilo integrata: **nmsRecipient**. Questa tabella contiene una serie di campi e tabelle predefiniti che possono essere facilmente estesi. Ulteriori informazioni su questa tabella sono disponibili nella [tabella del profilo incorporata](datamodel.md#ootb-profiles).

L’estensione di tabella incorporata offre flessibilità, ma non consente di rimuovere alcuni campi o collegamenti inutilizzati. Di conseguenza, l’utilizzo di una tabella dei destinatari personalizzata può essere una buona opzione quando il modello di dati è notevolmente diverso dalla struttura della tabella dei destinatari integrata in Campaign o se disponi di un numero elevato di profili.  Tuttavia, questo metodo richiede alcune precauzioni durante la sua applicazione.

L’utilizzo di una tabella dei destinatari personalizzata (o esterna) consente a Campaign di elaborare i dati da un database esterno come un set di profili per le consegne. Consente di:

* Evita qualsiasi flusso di aggiornamento da e verso il database Campaign: i dati di questa tabella possono essere aggiornati direttamente tramite il motore di database che la ospita.
* Lasciare invariati i processi che operano sul database esistente.
* Utilizza un database di profili con una struttura non standard e distribuisci a profili salvati in varie tabelle con varie strutture, utilizzando una singola istanza.
* Evita modifiche o interventi di manutenzione durante l’aggiornamento del database di Campaign.
* Evitare la tabella dei destinatari incorporata quando non è necessaria la maggior parte dei campi o quando il modello di database non è centrato sui destinatari. Con un numero elevato di profili, anche una tabella con pochi campi è più efficiente.

Per comprendere il materiale presentato in questa sezione, è necessaria una buona conoscenza dei principi di progettazione dello schermo e dello schema.

## Configurare l’istanza {#configure-custom-recipient}

Nelle pagine seguenti vengono descritti i punti chiave per la mappatura delle tabelle in Campaign, la configurazione da applicare per eseguire le consegne in base a qualsiasi tabella e come offrire agli utenti che eseguono query sulle interfacce pratiche quanto quelle disponibili con la tabella dei destinatari incorporata:

* [Caratteristiche di uno schema](../configuration/schema-characteristics.md)
* [Mappatura del target](../configuration/target-mapping.md)
* [Configurazione dell’interfaccia](../configuration/configuring-the-interface.md)
* [Indirizzi di seed](../configuration/seed-addresses.md)
* [Creare i filtri](../configuration/creating-filters.md)
* [Creare un elenco di profili con un flusso di lavoro](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Gestire i flussi di lavoro](../configuration/managing-workflows.md)
* [Gestione dei rapporti](../configuration/managing-reports.md)

## Raccomandazioni e limitazioni {#recommendations-and-limitations}

L’utilizzo di una tabella dei destinatari personalizzata presenta le seguenti limitazioni:

* Campaign non supporta più schemi dei destinatari, noti come schemi di targeting, collegati agli stessi schemi broadlog e/o trackinglog. In caso contrario, potrebbero verificarsi anomalie nella riconciliazione dei dati in seguito.

  L’immagine seguente descrive la struttura relazionale richiesta per ciascuno schema destinatario personalizzato:

  ![](assets/custom_recipient_limitation.png)

  Si consiglia di:

  * Dedicando gli schemi **[!UICONTROL nms:BroadLogRcp]** e **[!UICONTROL nms:TrackingLogRcp]** a **[!UICONTROL nms:Recipientschema]** predefiniti. Queste due tabelle di registro non devono essere collegate ad alcuna tabella dei destinatari personalizzata aggiuntiva.
  * Definizione di schemi broadlog e trackinglog personalizzati dedicati per ogni nuovo schema destinatario personalizzato. Questa operazione può essere eseguita automaticamente quando si imposta la mappatura di destinazione. Vedi [Mappatura target](../configuration/target-mapping.md).

* Impossibile utilizzare il **[!UICONTROL Services and Subscriptions]** standard offerto nel prodotto. L&#39;operazione complessiva descritta in [questa sezione](../start/subscriptions.md) non è pertanto applicabile.

* Il collegamento con la tabella **[!UICONTROL visitor]** non funziona. Per utilizzare il modulo **[!UICONTROL Social Marketing]**, è necessario configurare il passaggio di archiviazione in modo che faccia riferimento alla tabella corretta. Analogamente, quando si utilizzano le funzioni di riferimento, è necessario adattare il modello standard di trasferimento iniziale dei messaggi.

* Non è possibile aggiungere manualmente profili in un elenco. La procedura descritta in [questa sezione](../audiences/create-audiences.md) non è pertanto applicabile senza una configurazione aggiuntiva.

  >[!NOTE]
  >
  >Puoi comunque creare gli elenchi dei destinatari utilizzando i flussi di lavoro. Vedi [Creare un elenco di profili con un flusso di lavoro](../configuration/creating-a-profile-list-with-a-workflow.md).

Controlla anche i valori predefiniti utilizzati nelle diverse configurazioni pronte all’uso: a seconda delle funzionalità utilizzate, è necessario eseguire diversi adattamenti. Ad esempio:

* Alcuni rapporti standard, in particolare quelli offerti da **Interaction** e **Mobile Applications**, devono essere risviluppati. Consulta [Gestire i report](../configuration/managing-reports.md).
* Le configurazioni predefinite di alcune attività del flusso di lavoro fanno riferimento alla tabella dei destinatari standard (**[!UICONTROL nms:recipient]**). Modifica queste configurazioni quando utilizzi una tabella dei destinatari esterna. Vedi [Gestione dei flussi di lavoro](../configuration/managing-workflows.md).
* È necessario adattare il blocco di personalizzazione **[!UICONTROL Unsubscription link]** standard.
* È necessario modificare la mappatura di destinazione dei modelli di consegna standard.
* I moduli V4 non sono compatibili con una tabella dei destinatari esterna: è necessario utilizzare le applicazioni web.