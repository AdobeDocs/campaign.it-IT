---
product: campaign
title: Creazione di un elenco di profili con un flusso di lavoro
description: Scopri come creare un elenco di profili in un flusso di lavoro
feature: Workflows, Profiles
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 6b308299-4d07-4c9e-bd2f-a0860c41cf02
TQID: 'https://experienceleague.adobe.com/km2D2qnUAdgDCauLUYcWSC-J567twPEyvaZBsLDAOKA'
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
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '222'
ht-degree: 9%
---
# Creazione di un elenco di profili con un flusso di lavoro{#creating-a-profile-list-with-a-workflow}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un flusso di lavoro di targeting con un&#39;attività Query e un&#39;attività di aggiornamento Elenco, quindi eseguilo in modo da poter creare un elenco di tipi di elenco basato sulla nuova tabella dei destinatari.

>[!ENDSHADEBOX]

Per creare un elenco di tipi **[!UICONTROL List]** basato sulla nuova tabella dei destinatari, è necessario creare un flusso di lavoro di targeting che genererà l&#39;elenco.

Per ulteriori informazioni sugli elenchi in Campaign, consulta [questa sezione](../audiences/create-audiences.md#create-a-list-of-contacts).

![](assets/how-to-video.png) [Guarda un video su questa funzione](../audiences/create-audiences.md#create-a-list-wf)

Per creare un flusso di lavoro di targeting e aggiornare i destinatari in una tabella dei destinatari personalizzata, effettua le seguenti operazioni:

1. Vai al nodo **[!UICONTROL Profiles and Targets > Jobs > Targeting workflows]** dell&#39;Explorer.
1. Crea un nuovo flusso di lavoro di targeting.
1. Inserisci un&#39;attività **Query** seguita da un&#39;attività **List update**.

   ![](assets/mapping_create_list_workflow01.png)

1. Fai doppio clic sull&#39;attività **Query**, quindi fai clic su **[!UICONTROL Edit the query]** per scegliere una dimensione di targeting basata sullo schema della nuova tabella dei destinatari (nel nostro esempio: **Individual**). Fai clic su **[!UICONTROL Finish]** per confermare.

   ![](assets/mapping_create_list_workflow03.png)

1. Fare doppio clic sull&#39;attività **Aggiornamento elenco**, quindi selezionare il pulsante di opzione **[!UICONTROL Create the list if necessary (Computed name)]**.

   ![](assets/mapping_create_list_workflow02.png)

1. Selezionare la cartella di creazione per il nuovo elenco.
1. Esegui il flusso di lavoro per creare l’elenco.
1. Visualizzare il risultato nel nodo della struttura selezionata durante l&#39;attività **[!UICONTROL List update]**.

   Il dashboard specifica lo schema su cui si basa l’elenco, come illustrato di seguito:

   ![](assets/mapping_list_view.png)
