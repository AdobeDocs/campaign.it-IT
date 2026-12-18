---
product: campaign
title: Tracciare l’ipotesi
description: Scopri come tracciare le ipotesi in Campaign Response Manager
feature: Campaigns, Monitoring, Reporting
version: Campaign v8, Campaign Classic v7
audience: campaign
content-type: reference
topic-tags: response-manager
exl-id: 1dc6d03b-698c-4750-9563-0676fcd185df
TQID: 'https://experienceleague.adobe.com/MKJg0M0gWR9XvgsRkXvZqAkNx2IzLg24l9c4nG26r20'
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
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: d72afaa0-c842-48c8-9a3c-51b7911edc1b
    internal-label: Response Management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '569'
ht-degree: 0%
---
# Tracciamento delle ipotesi{#hypothesis-tracking}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come leggere gli indicatori di un&#39;ipotesi, visualizzare le reazioni dei destinatari e aprire il rapporto Ipotesi in modo da visualizzare i risultati delle ipotesi eseguite sulle campagne e sulle consegne.

>[!ENDSHADEBOX]

Il risultato dei calcoli delle ipotesi è disponibile a vari livelli della piattaforma Adobe Campaign: gli indicatori calcolati dalle ipotesi e le reazioni delle popolazioni target sono visibili tramite l’ipotesi effettiva, nonché nei rapporti sulle ipotesi disponibili tramite campagne e consegne.

## Risultati ipotesi {#hypothesis-results}

### Indicatori {#indicators}

Una volta calcolata l’ipotesi, diversi indicatori di misurazione vengono aggiornati automaticamente. Sono disponibili nella scheda **[!UICONTROL General]** dell’ipotesi.

![Scheda Generale di un&#39;ipotesi completata con gli indicatori calcolati dall&#39;ipotesi evidenziata.](assets/response_hypothesis_delivery_example_010.png)

Tali indicatori sono:

* **Numero di contatti dei partecipanti**: numero di persone contattate che corrispondono all&#39;ipotesi.
* **Percentuale di risposte contattate**: numero di contatti dei partecipanti/numero totale di persone contattate durante la consegna.
* **Numero di contatti del gruppo di controllo dei partecipanti**: numero di gruppi di controllo corrispondenti all&#39;ipotesi.
* **Percentuale di risposte del gruppo di controllo**: numero di gruppi di controllo partecipanti/numero totale di gruppi di controllo di consegna.
* **Numero di reazioni**: numero di record nella tabella che contiene la relazione tra i singoli utenti, l&#39;ipotesi e la tabella delle transazioni.

Per l&#39;elenco completo degli indicatori, fare clic sul collegamento **[!UICONTROL Display the list]**:

![Finestra di sola lettura degli indicatori aperta da Visualizza l&#39;elenco, con l&#39;elenco completo degli indicatori e i relativi valori.](assets/response_hypothesis_indicators_002.png)

Gli indicatori forniscono le seguenti informazioni:

* **Ricavi totali della popolazione contattata**: importi totali superiori al numero di individui contattati.
* **Ricavi totali del gruppo di controllo**: importi totali rispetto al numero di gruppi di controllo.
* **Ricavi medi per contatto**: importi totali / contattati.
* **Ricavi medi del gruppo di controllo**: importi totali/gruppo di controllo.
* **Margine totale per contatto**: margine totale su contattato.
* **Margine totale del gruppo di controllo**: margine totale sul gruppo di controllo.
* **Margine medio per contatto**: margine totale / contattato.
* **Margine medio dei gruppi di controllo**: margini totali/gruppo di controllo.
* **Ricavi aggiuntivi**: (Ricavi medi dei contatti-Ricavi medi del gruppo di controllo)&#42;Numero di contatti
* **Margine aggiuntivo**: (Margine medio dei contatti-Margine medio del gruppo di controllo) / numero di contatti
* **Costo medio per contatto**: costo di consegna calcolato / Numero di contatti.
* **ROI**: costo calcolato della consegna / Margine totale per contatto
* **ROI effettivo**: costo di consegna calcolato/margine aggiuntivo.
* **Significatività**: contiene i valori da 0 a 3 a seconda della significatività della campagna.

### Reazioni {#reactions}

Puoi visualizzare le reazioni dei destinatari alle ipotesi tramite la scheda **[!UICONTROL Reactions]**.

1. Una volta completato il calcolo dell’ipotesi, passa al nodo **[!UICONTROL Campaign management > Measurement hypotheses]** della struttura Adobe Campaign.
1. Select l&#39;ipotesi desiderata e fare clic sulla scheda **[!UICONTROL Reactions]** per visualizzare l&#39;elenco dei destinatari che probabilmente acquisteranno qualcosa dopo la campagna di marketing.

   ![Scheda Reazioni di un&#39;ipotesi che elenca i partecipanti e se ciascuno di essi appartiene al gruppo di controllo.](assets/response_hypothesis_reactions_001.png)

## Rapporti {#reports}

**[!UICONTROL Hypothesis report]** consente di visualizzare i risultati delle ipotesi eseguite sulle campagne e sulle consegne. Questo report contiene gli indicatori calcolati dall&#39;ipotesi (per ulteriori informazioni, consulta [Indicatori](#indicators)).

* **A livello di campagna**: fai clic sul collegamento **[!UICONTROL Reports]** della campagna pertinente e seleziona **[!UICONTROL Hypothesis report]**. Questo rapporto contiene l’elenco delle consegne delle campagne e le ipotesi calcolate per ciascuna consegna.

  ![Rapporto di ipotesi a livello di campagna che elenca le ipotesi calcolate per ogni consegna con i relativi indicatori.](assets/response_hypothesis_campaign_report_001.png)

* **Al livello di consegna**: per accedere al report, aprire la consegna interessata, fare clic su **[!UICONTROL Reports]** nella scheda **[!UICONTROL Summary]** e selezionare **[!UICONTROL Hypothesis report]**. Se sono state calcolate più ipotesi per la stessa consegna, il rapporto conterrà tutte le ipotesi.

  ![Rapporto di ipotesi a livello di consegna che mostra i dettagli, lo stato e gli indicatori calcolati dell&#39;ipotesi.](assets/response_hypothesis_delivery_report_001.png)
