---
title: Catalogo delle offerte di interazione campagna
description: Scopri come creare un catalogo di offerte
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 1%
---
# Creare un catalogo di offerte

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare categorie di offerta con date di idoneità e aggiungere una categoria di fallback in modo che il destinatario riceva almeno un&#39;offerta da questa categoria se non è disponibile alcuna offerta di peso maggiore.

>[!ENDSHADEBOX]

In qualità di **Gestione offerte**, sei responsabile della creazione del catalogo delle offerte.

Un catalogo di offerta è associato a un singolo ambiente preesistente. Le offerte di questo catalogo possono essere associate solo agli spazi specificati nello stesso ambiente.

Prima di creare le offerte, è necessario specificare un [ambiente](interaction-env.md) che contiene tutte le caratteristiche (idoneità, vincoli sulla destinazione, regole di presentazione) di un set di offerte, ordinate in categorie e l&#39;elenco dei relativi spazi.

## Creare categorie di offerta{#creating-offer-categories}

Le offerte sono organizzate in categorie/sottocategorie. Le categorie vengono create nell&#39;ambiente **[!UICONTROL Design]** e distribuite automaticamente nell&#39;ambiente **[!UICONTROL Live]** (ovvero rese disponibili) quando le offerte in esse contenute vengono approvate. L&#39;ambiente **[!UICONTROL Design]** contiene una categoria predefinita per la ricezione di tutte le offerte. È possibile creare sottocategorie per aggiungere una gerarchia alle offerte di catalogo.

Per ogni categoria, puoi definire **date di idoneità**, che è il periodo durante il quale le offerte contenute nella categoria possono essere presentate al relativo target. Puoi anche regolare il peso di una categoria per assegnare la priorità alla presentazione dell’offerta.

Per creare una nuova categoria, effettua le seguenti operazioni:

1. Selezionare la cartella **[!UICONTROL Offer catalog]**.

   ![Struttura di Explorer con la cartella del catalogo offerte selezionata in Offerte - Progettazione e ambiente - Destinatario](assets/offer_cat_create_001.png)

1. Fare clic con il pulsante destro del mouse e selezionare **[!UICONTROL Create a new "Offer category" folder]** dall&#39;elenco a discesa.

   ![Menu di scelta rapida nel catalogo offerte con l&#39;opzione Crea una nuova cartella di categorie offerte evidenziata](assets/offer_cat_create_002.png)

1. Rinomina la categoria. In seguito sarà possibile modificare l&#39;etichetta utilizzando la scheda **[!UICONTROL General]**.

   ![Nuova cartella delle categorie denominata Neobank - Personal banking nella struttura del catalogo delle offerte, pronta per la ridenominazione](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >Ripeti questi passaggi per creare tutte le categorie necessarie.

   In seguito, se necessario, è possibile:

   * Assegnare le date di idoneità dalla scheda **[!UICONTROL Eligibility]**.

     ![Scheda Idoneità con campi Data di inizio e Data di fine, un calendario aperto e il collegamento Modifica query per i filtri di destinazione](assets/offer_cat_create_004.png)

   * **[!UICONTROL Edit query]** per applicare i filtri alla destinazione dell&#39;offerta.

   * Riepilogo delle regole di idoneità. Per visualizzarli, fare clic sul collegamento **[!UICONTROL Schedule and eligibility rules of the offer]**.

## Aggiungere una categoria di fallback

Al fine di garantire che tutti i destinatari ricevano una proposta di offerta, è possibile aggiungere sistematicamente una o più categorie di offerta nelle raccomandazioni.

Queste offerte di fallback devono avere un peso basso (ma non nullo), in modo che vengano prese in considerazione solo se non è idonea alcuna offerta di peso maggiore.

Inoltre, a queste offerte non deve essere applicata alcuna regola di presentazione per garantire che vengano sempre incluse nelle raccomandazioni. Ciò significa che, durante una proposta, se non è disponibile un’offerta di peso superiore, il destinatario riceverà almeno un’offerta da questa categoria.

Per includere una categoria di fallback nelle raccomandazioni, effettua le seguenti operazioni:

1. Accedi al catalogo delle offerte.
1. Fare clic sulla scheda **[!UICONTROL Eligibility]** e selezionare l&#39;opzione **[!UICONTROL Always include this category in the recommendations]**.
1. Fai clic su **[!UICONTROL Save]**.

   ![Scheda Idoneità categoria con Includi sempre questa categoria nei consigli selezionati](assets/offer_cat_default_001.png)
