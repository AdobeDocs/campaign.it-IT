---
product: campaign
title: Aggiungere un campo calcolato di tipo enumerazione
description: Scopri come aggiungere un campo calcolato di tipo enumerazione
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 4fe2ae81-faa6-4777-a332-70c451bca75b
TQID: 'https://experienceleague.adobe.com/SC-bh-Ms6cMAg0YV14vjf0wA-Ijw-D4MY-s4kqWXZiQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 0%
---
# Aggiungere un campo calcolato di tipo enumerazione {#adding-an-enumeration-type-calculated-field}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere un campo calcolato di tipo Enumerazioni a una query e gestire i valori di enumerazione mancanti con un avviso o un errore, in modo da semplificare la lettura del risultato della query.

>[!ENDSHADEBOX]

Si desidera creare una query con un campo calcolato di tipo **[!UICONTROL Enumerations]**. Questo campo genera una colonna aggiuntiva nella finestra di anteprima dati. Questa colonna specifica i valori numerici restituiti come risultato per ciascun destinatario (0, 1 e 2). A ciascun valore della nuova colonna verrà assegnato un genere: &quot;Maschio&quot; per &quot;1&quot;, &quot;Femmina&quot; per &quot;2&quot; oppure &quot;Non indicato&quot; se il valore è uguale a &quot;0&quot;.

* Quale tabella deve essere selezionata?

  Tabella dei destinatari (nms:recipient)

* Campi da selezionare nella colonna di output?

  Cognome, Nome, Genere

* Criteri in base ai quali le informazioni verranno filtrate?

  La lingua del destinatario

Applica i seguenti passaggi:

1. Aprire [Generic query editor](../../v8/start/query-editor.md) e selezionare la tabella Destinatario (**[!UICONTROL nms:recipient]**).
1. Nella finestra **[!UICONTROL Data to extract]**, selezionare **[!UICONTROL Last name]**, **[!UICONTROL First name]** e **[!UICONTROL Gender]**.

   ![Dati per estrarre la finestra con Cognome, Nome e Genere nell&#39;elenco delle colonne di output.](assets/query_editor_nveau_73.png)

1. Nella finestra **[!UICONTROL Sorting]**, fare clic su **[!UICONTROL Next]**: per questo esempio non è necessario alcun ordinamento.
1. In **[!UICONTROL Data filtering]**, seleziona **[!UICONTROL Filtering conditions]**.
1. Nella finestra **[!UICONTROL Target element]**, impostare una condizione di filtro per raccogliere i destinatari che parlano inglese.

   ![Finestra dell&#39;elemento di destinazione con la condizione di filtro Lingua (@language) uguale a EN.](assets/query_editor_nveau_74.png)

1. Nella finestra **[!UICONTROL Data formatting]**, fare clic su **[!UICONTROL Add a calculated field]**.

   ![Finestra di formattazione dei dati con il pulsante Aggiungi campo calcolato evidenziato.](assets/query_editor_nveau_75.png)

1. Passare alla finestra **[!UICONTROL Type]** della finestra **[!UICONTROL Export calculated field definition]** e selezionare **[!UICONTROL Enumerations]**.

   Definisci la colonna a cui deve fare riferimento il nuovo campo calcolato. A questo scopo, seleziona la colonna **[!UICONTROL Gender]** nel menu a discesa del campo **[!UICONTROL Source column]**: i valori di destinazione coincidono con la colonna **[!UICONTROL Gender]**.

   ![Definizione del campo calcolato con Tipo impostato su Enumerazioni e colonna Source impostata su Genere.](assets/query_editor_nveau_76.png)

   Definisci i valori **Source** e **Destination**: il valore di destinazione facilita la lettura del risultato della query. Questa query deve restituire il genere del destinatario e il risultato sarà 0, 1 o 2.

   Per ogni riga &quot;origine-destinazione&quot; da immettere, fare clic su **[!UICONTROL Add]** in **[!UICONTROL List of enumeration values]**:

   * Nella colonna **[!UICONTROL Source]** immettere il valore di origine per ogni genere (0,1,2) in una nuova riga.
   * Nella colonna **[!UICONTROL Destination]** immettere i valori: &quot;Non indicato&quot; per la riga &quot;0&quot;, &quot;Maschio&quot; per la riga &quot;1&quot; e &quot;Femmina&quot; per la riga &quot;2&quot;.

   Selezionare la funzione **[!UICONTROL Keep the source value]**.

   Fare clic su **[!UICONTROL OK]** per approvare il campo calcolato.

   ![Enumerazione valori mapping origine 0, 1 e 2 in Non indicato, Maschio e Femmina. Mantenere selezionato il valore di origine.](assets/query_editor_nveau_77.png)

1. Nella finestra **[!UICONTROL Data formatting]**, fare clic su **[!UICONTROL Next]**.
1. Nella finestra di anteprima, **[!UICONTROL start the preview of the data]**.

   La colonna aggiuntiva definisce il genere 0, 1 e 2:

   * 0 per &quot;Non indicato&quot;
   * 1 per &quot;Maschio&quot;
   * 2 per &quot;Femmina&quot;

   ![Anteprima dati con colonne delle specifiche Genere e Genere, ad esempio 1 con Maschio e 0 con Non indicato.](assets/query_editor_nveau_78.png)

   Se ad esempio non si immette il genere &quot;2&quot; in **[!UICONTROL List of enumeration values]** e la funzione **[!UICONTROL Generate a warning and continue]** del campo **[!UICONTROL In other cases]** è selezionata, verrà visualizzato un log di avvisi. Questo registro indica che non è stato immesso il genere &quot;2&quot; (Femmina). Viene visualizzato nel campo **[!UICONTROL Logs generated during export]** della finestra di anteprima dati.

   ![Anteprima dati con una riga di genere 2 contrassegnata e il valore di enumerazione del registro 2 non esiste per la colonna @gender.](assets/query_editor_nveau_79.png)

   Prendiamo un altro esempio e diciamo che il valore di enumerazione &quot;2&quot; non è inserito. Selezionare la funzione **[!UICONTROL Generate an error and reject the line]**: tutti i destinatari di genere &quot;2&quot; genereranno anomalie e le altre informazioni nella riga (nome e cognome, ecc.) non verrà esportato. Un log degli errori viene visualizzato nel campo **[!UICONTROL Logs generated during export]** della finestra di anteprima dati. Questo registro indica che non è stato immesso il valore di enumerazione &quot;2&quot;.

   ![Anteprima dati con icone di errore sulle righe di genere 2 rifiutate e il valore di enumerazione registro 2 non esiste.](assets/query_editor_nveau_80.png)
