---
product: campaign
title: Eseguire una query sulla tabella dei destinatari
description: Scopri come eseguire query sulla tabella dei destinatari
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 7f859ce9-7ab8-46e1-8bd6-43aaffe30da2
TQID: 'https://experienceleague.adobe.com/puAVnnwm21KiCWWCR5ZaexXnqysPINAkWAlcnR-gr1g'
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
source-wordcount: '564'
ht-degree: 2%
---
# Eseguire una query sulla tabella dei destinatari {#querying-recipient-table}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come scegliere le colonne di output, ordinare i risultati, combinare le condizioni di filtro e visualizzare in anteprima i risultati della query nell&#39;editor di query generico in modo da poter recuperare i destinatari che soddisfano diverse condizioni.

>[!ENDSHADEBOX]

In questo esempio, vogliamo recuperare i nomi e le e-mail dei destinatari il cui dominio e-mail è &quot;orange.co.uk&quot; e che non vivono a Londra.

* Quale tabella selezionare?

  Tabella dei destinatari (nms:recipient)

* Campi da selezionare come colonne di output

  E-mail, nome, città e numero account

* Quali sono le condizioni di filtro dei destinatari?

  città e dominio e-mail

* È configurato un ordinamento?

  Sì, in base a **[!UICONTROL Account number]** e **[!UICONTROL Last name]**

Per creare questo esempio, attieniti alla seguente procedura:

1. Fai clic su **[!UICONTROL Tools > Generic query editor...]** e scegli la tabella **Destinatari** (**nms:recipient**). Quindi fai clic su **[!UICONTROL Next]**.
1. Scegliere: **[!UICONTROL Last name]**, **[!UICONTROL First name]**, **[!UICONTROL Email]**, **[!UICONTROL City]** e **[!UICONTROL Account number]**. Questi campi vengono aggiunti a **[!UICONTROL Output columns]**. Quindi fai clic su **[!UICONTROL Next]**.

   ![Dati da estrarre con i campi E-mail, Cognome, Nome, Città e N. account nelle colonne di output](assets/query_editor_03.png)

1. Ordinare le colonne per visualizzarle nell&#39;ordine corretto. In questo caso si desidera ordinare i numeri di conto in ordine decrescente e i nomi in ordine alfabetico. Quindi fai clic su **[!UICONTROL Next]**.

   ![Passaggio di ordinamento con numero account ordinato in ordine decrescente e cognome in ordine crescente](assets/query_editor_04.png)

1. Nella finestra **[!UICONTROL Data filtering]**, perfeziona la ricerca: scegli **[!UICONTROL Filtering conditions]** e fai clic su **[!UICONTROL Next]**.
1. La finestra **[!UICONTROL Target element]** consente di immettere le impostazioni del filtro.

   Definisci la seguente condizione di filtro: destinatari con un dominio e-mail uguale a &quot;orange.co.uk&quot;. A tale scopo, scegliere **Dominio e-mail (@email)** nella colonna **[!UICONTROL Expression]**, scegliere **uguale a** nella colonna **[!UICONTROL Operator]** e immettere &quot;orange.co.uk&quot; nella colonna **[!UICONTROL Value]**.

   ![Passaggio elemento di destinazione con il filtro Dominio e-mail (@domain) uguale a orange.co.uk e riepilogo query](assets/query_editor_05.png)

1. Se necessario, fare clic sul pulsante **[!UICONTROL Distribution of values]** per visualizzare una distribuzione basata sul dominio e-mail dei potenziali clienti. È disponibile una percentuale per ogni dominio e-mail nel database. I domini diversi da &quot;orange.co.uk&quot; vengono visualizzati finché non viene applicato il filtro.

   Nella parte inferiore della finestra viene visualizzato un riepilogo della query: **Dominio e-mail uguale a &#39;orange.co.uk&#39;**.

1. Fare clic su **[!UICONTROL Preview]** per avere un&#39;idea del risultato della query: vengono visualizzati solo i domini e-mail &quot;orange.co.uk&quot;.

   ![Scheda Anteprima elemento di destinazione in cui sono elencati solo i destinatari con un indirizzo e-mail orange.co.uk](assets/query_editor_nveau_17.png)

1. Ora modificheremo la query per trovare i contatti che non vivono a Londra.

   Selezionare **[!UICONTROL City (location/@city)]** nella colonna **[!UICONTROL Expression]**, **[!UICONTROL different from]** come operatore e immettere **[!UICONTROL London]** nella colonna **[!UICONTROL Value]**.

   ![Passaggio elemento di destinazione con la condizione Città (posizione/@city) non uguale a Londra aggiunta al filtro](assets/query_editor_08.png)

1. Verrà visualizzata la finestra **[!UICONTROL Data formatting]**. Controlla l’ordine delle colonne. Sposta la colonna &quot;Città&quot; verso l’alto sotto la colonna &quot;Numero account&quot;.

   Deselezionare la colonna &quot;Nome&quot; per rimuoverla dall&#39;elenco.

   ![Passaggio di formattazione dei dati con l&#39;ordine delle colonne e la colonna Nome deselezionata](assets/query_editor_nveau_15.png)

1. Nella finestra **[!UICONTROL Data preview]**, fare clic su **[!UICONTROL Start the preview of the data]**. Questa funzione calcola il risultato della query.

   La scheda **[!UICONTROL Column results]** mostra il risultato della query in colonne.

   Il risultato mostra tutti i destinatari con un dominio e-mail &quot;orange.co.uk&quot; che non vivono a Londra. La colonna &quot;Nome&quot; non viene visualizzata perché è stata deselezionata durante la fase precedente. I numeri di conto sono ordinati in ordine decrescente.

   ![Anteprima dati con la scheda Risultati colonna che mostra il numero di account, la città, l&#39;indirizzo e-mail e il cognome del risultato della query](assets/query_editor_nveau_12.png)

   La scheda **[!UICONTROL XML result]** mostra il risultato in formato XML.

   ![Anteprima dati con scheda Risultato XML che mostra il risultato della query come elementi XML del destinatario](assets/query_editor_nveau_13.png)

   La scheda **[!UICONTROL Generated SQL queries]** mostra il risultato della query in formato SQL.

   ![Anteprima dati con la scheda Query SQL generate che mostra l&#39;istruzione SELECT della query](assets/query_editor_nveau_14.png)
