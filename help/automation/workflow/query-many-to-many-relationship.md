---
product: campaign
title: Eseguire una query tramite una relazione molti-a-molti
description: Scopri come eseguire query utilizzando una relazione molti-a-molti
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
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
source-wordcount: '583'
ht-degree: 0%
---
# Eseguire una query tramite una relazione molti-a-molti {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come filtrare un elemento di raccolta con non esiste come operatore, passare ai nomi con lettere maiuscole e aggiungere un campo calcolato in modo da poter estrarre profili senza registro di tracciamento per un periodo definito.

>[!ENDSHADEBOX]

In questo esempio, vogliamo recuperare i destinatari non contattati negli ultimi 7 giorni. Questa query riguarda tutte le consegne.

Questo esempio mostra anche come configurare un filtro correlato alla scelta di un elemento di raccolta (o nodo arancione). Gli elementi della raccolta sono disponibili nella finestra **[!UICONTROL Field to select]**.

* Quale tabella deve essere selezionata?

  Tabella dei destinatari (**nms:recipient**)

* Campi da selezionare per la colonna di output

  Chiave primaria, cognome, nome e indirizzo e-mail

* In base a quali criteri vengono filtrate le informazioni

  In base ai registri di consegna dei destinatari che risalgono a 7 giorni prima di oggi

Applica i seguenti passaggi:

1. Aprire l&#39;editor delle query generiche e selezionare la tabella dei destinatari **[!UICONTROL (nms:recipient)]**.
1. Nella finestra **[!UICONTROL Data to extract]**, selezionare **[!UICONTROL Primary key]**, **[!UICONTROL First name]**, **[!UICONTROL Last name]** e **[!UICONTROL Email]**.

   ![Dati per estrarre la finestra con la chiave primaria, il nome, il cognome e l&#39;indirizzo e-mail elencati come colonne di output](assets/query_editor_nveau_33.png)

1. Nella finestra di ordinamento, ordinare i nomi in ordine alfabetico.

   ![Ordinamento della finestra con l&#39;opzione Ordina impostata su Sì per la colonna Cognome](assets/query_editor_nveau_34.png)

1. Nella finestra **[!UICONTROL Data filtering]**, selezionare **[!UICONTROL Filtering conditions]**.
1. Nella finestra **[!UICONTROL Target element]**, la condizione di filtro per l&#39;estrazione dei profili senza registro di tracciamento per gli ultimi 7 giorni prevede due passaggi. L’elemento da selezionare è un collegamento da molti-a-molti.

   * Per iniziare, selezionare l&#39;elemento della raccolta **[!UICONTROL Recipient delivery logs (broadlog)]** (nodo arancione) per la prima colonna **[!UICONTROL Value]**.

     ![Campo per selezionare la finestra con l&#39;elemento di raccolta dei registri di consegna dei destinatari (broadLog) selezionato](assets/query_editor_nveau_67.png)

     Scegliere l&#39;operatore **[!UICONTROL do not exist as]**. Non è necessario selezionare un secondo valore in questa riga.

   * Il contenuto della seconda condizione di filtro dipende dalla prima. In questo caso, il campo **[!UICONTROL Event date]** viene offerto direttamente nella tabella **[!UICONTROL Recipient delivery logs]** poiché è presente un collegamento a questa tabella.

     ![Campo per selezionare la finestra in cui sono elencati i campi dei log di consegna dei destinatari, con la data evento (@eventDate) evidenziata](assets/query_editor_nveau_36.png)

     Selezionare **[!UICONTROL Event date]** con l&#39;operatore **[!UICONTROL greater than or equal to]**. Selezionare il valore **[!UICONTROL DaysAgo (7)]**. A tale scopo, fare clic su **[!UICONTROL Edit expression]** nel campo **[!UICONTROL Value]**. Nella finestra **[!UICONTROL Formula type]**, selezionare **[!UICONTROL Process on dates]** e **[!UICONTROL Current date minus n days]**, fornendo &quot;7&quot; come valore.

     ![Finestra di tipo Formula con Elabora su date e Data corrente meno n giorni impostata su 7](assets/query_editor_nveau_37.png)

     La condizione del filtro è configurata.

     ![Finestra dell&#39;elemento di destinazione con il filtro: i registri di consegna non esistono, ad esempio la data dell&#39;evento il o dopo 7 giorni prima](assets/query_editor_nveau_38.png)

1. Nella finestra **[!UICONTROL Data formatting]**, impostare i cognomi in maiuscolo. Fare clic sulla riga **[!UICONTROL Last name]** nella colonna **[!UICONTROL Transformation]** e selezionare **[!UICONTROL Switch to upper case]** nel menu a discesa.

   ![Finestra di formattazione dei dati con l&#39;elenco di trasformazione Cognome, opzione Passa a maiuscolo evidenziata](assets/query_editor_nveau_39.png)

1. Utilizzare la funzione **[!UICONTROL Add a calculated field]** per inserire una colonna nella finestra di anteprima dei dati.

   In questo esempio, aggiungi un campo calcolato con il nome e il cognome dei destinatari in una singola colonna. Fare clic sulla funzione **[!UICONTROL Add a calculated field]**. Nella finestra **[!UICONTROL Export calculated field definition]**, immettere un&#39;etichetta e un nome interno e scegliere il tipo **[!UICONTROL JavaScript Expression]**. Quindi immetti la seguente espressione:

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   ![Editor espressioni JavaScript per la colonna Nome - Cognome con lo script che concatena entrambi i campi](assets/query_editor_nveau_40.png)

   Fai clic su **[!UICONTROL OK]**. Finestra **[!UICONTROL Data formatting]** configurata.

   Per ulteriori informazioni sull’aggiunta di campi calcolati, consulta questa sezione.

1. Il risultato viene visualizzato nella finestra **[!UICONTROL Data preview]**. I destinatari che non sono stati contattati negli ultimi 7 giorni vengono visualizzati in ordine alfabetico. I nomi vengono visualizzati in maiuscolo ed è stata creata la colonna con nome e cognome.

   ![Finestra di anteprima dati in cui sono elencati i destinatari con il nome aggiunto - Colonna cognome](assets/query_editor_nveau_41.png)
