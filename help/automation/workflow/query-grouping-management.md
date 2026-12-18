---
product: campaign
title: Eseguire query tramite gestione dei raggruppamenti
description: Scopri come eseguire query utilizzando la gestione dei raggruppamenti
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 6fc4ef67-5d75-4c8c-8bcc-41e3ed155ca2
TQID: 'https://experienceleague.adobe.com/-OBJg0XeJowHsyunWoCdl6K434cs-p08xMFRKJmz--4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 2%
---
# Eseguire query tramite gestione dei raggruppamenti {#querying-using-grouping-management}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come aprire l&#39;editor di query generico, selezionare le colonne di output con un conteggio di chiave primaria e applicare Raggruppa per + Avere in modo da poter raggruppare i dati e selezionare gli elementi raggruppati.

>[!ENDSHADEBOX]

In questo esempio, desideri eseguire una query per trovare tutti i domini e-mail target oltre 30 volte durante le consegne precedenti.

* Quale tabella deve essere selezionata?

  Tabella dei destinatari (nms:recipient)

* Campi da selezionare nelle colonne di output?

  Dominio e-mail e chiave primaria (con conteggio)

* Raggruppamento dati?

  In base al dominio e-mail con un numero di chiavi primarie superiore a 30. Questa operazione viene eseguita con l&#39;opzione **[!UICONTROL Group by + Having]**. **[!UICONTROL Group by + Having]** consente di raggruppare i dati (&quot;raggruppare per&quot;) e di selezionare ciò che è stato raggruppato (&quot;avere&quot;).

Per creare questo esempio, attieniti alla seguente procedura:

1. Apri **[!UICONTROL Generic query editor]** e scegli la tabella Destinatario (**nms:recipient**).

   ![Schermata del tipo di documento dell&#39;editor di query generico con destinatari (nms) selezionati.](assets/query_editor_02.png)

1. Nella finestra **[!UICONTROL Data to extract]**, selezionare i campi **[!UICONTROL Email domain]** e **[!UICONTROL Primary key]**. Eseguire un conteggio nel campo **[!UICONTROL Primary key]**.

1. Selezionare la casella **[!UICONTROL Handle groupings (GROUP BY + HAVING)]**.

   ![Dati da estrarre nella schermata con le colonne Dominio e-mail e Conteggio (chiave primaria), Gestisci raggruppamenti (GROUP BY + HAVING) selezionate.](assets/query_editor_nveau_29.png)

1. Nella finestra **[!UICONTROL Sorting]**, ordina i domini e-mail in ordine decrescente. Per eseguire questa operazione, selezionare **[!UICONTROL Yes]** nella colonna **[!UICONTROL Descending sort]**. Fai clic su **[!UICONTROL Next]**.

   ![Schermata di ordinamento con dominio e-mail ordinato, con le colonne Ordinamento e Ordinamento decrescente.](assets/query_editor_nveau_70.png)

1. In **[!UICONTROL Data filtering]**, seleziona **[!UICONTROL Filtering conditions]**. Passare alla finestra **[!UICONTROL Target elements]** e fare clic su **[!UICONTROL Next]**.
1. Nella finestra **[!UICONTROL Data grouping]**, selezionare **[!UICONTROL Email domain]** facendo clic su **[!UICONTROL Add]**.

   Questa finestra di raggruppamento dati viene visualizzata solo se è stata selezionata la casella **[!UICONTROL Handle groupings (GROUP BY + HAVING]**).

   ![Schermata di raggruppamento dati che elenca il dominio e-mail (@domain) come colonna del gruppo per la clausola GROUP BY.](assets/query_editor_blocklist_04.png)

1. Nella finestra **[!UICONTROL Grouping condition]**, indica un conteggio di chiavi primarie maggiore di 30 poiché si desidera che vengano restituiti come risultati solo i domini e-mail con destinazione superiore a 30 volte.

   Questa finestra viene visualizzata quando è stata selezionata la casella **[!UICONTROL Manage groupings (GROUP BY + HAVING)]**: è qui che il risultato del raggruppamento viene filtrato (HAVING).

   ![Schermata delle condizioni di raggruppamento con conteggio (chiave primaria) maggiore di 30 per la clausola HAVING.](assets/query_editor_blocklist_05.png)

1. Nella finestra **[!UICONTROL Data formatting]**, fare clic su **[!UICONTROL Next]**: non è necessaria alcuna formattazione.
1. Nella finestra di anteprima dei dati, fai clic su **[!UICONTROL Launch data preview]**: qui vengono restituiti tre diversi domini e-mail con destinazione superiore a 30 volte.

   ![La schermata di anteprima dei dati restituisce due domini e-mail dopo l&#39;avvio dell&#39;anteprima.](assets/query_editor_blocklist_06.png)
