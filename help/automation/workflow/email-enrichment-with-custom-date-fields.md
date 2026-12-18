---
product: campaign
title: Arricchimento delle e-mail con campi data personalizzati
description: Scopri come arricchire le e-mail con campi data personalizzati
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 2bb3443c-37d8-4d49-9be1-81217f56823c
TQID: 'https://experienceleague.adobe.com/Mgo8JMtAXLW86GgkEsoVTtMSfUUKPsp-G9lL0p9JBg8'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 2%
---
# Arricchimento delle e-mail con campi data personalizzati{#email-enrichment-with-custom-date-fields}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire il targeting dei destinatari con un&#39;attività di suddivisione, aggiungere campi data personalizzati con l&#39;attività di arricchimento e progettare una consegna e-mail in modo da poterli utilizzare come date di validità nell&#39;e-mail per un&#39;offerta speciale.

>[!ENDSHADEBOX]

In questo esempio, vogliamo inviare un’e-mail con campi dati personalizzati ai destinatari che festeggeranno il loro compleanno questo mese. L’e-mail includerà un coupon valido una settimana prima e dopo il loro compleanno.

È necessario eseguire il targeting dei destinatari di un elenco che celebreranno il loro compleanno questo mese con un&#39;attività **[!UICONTROL Split]**. Quindi, utilizzando l&#39;attività **[!UICONTROL Enrichment]**, il campo dati personalizzato fungerà da date di validità nell&#39;e-mail per l&#39;offerta speciale del cliente.

![Flusso di lavoro: elenco letto, suddivisione con sottoinsieme in arricchimento, consegna e-mail e complemento in fine.](assets/uc_enrichment.png)

Per creare questo esempio, attieniti alla seguente procedura:

1. Nella scheda **[!UICONTROL Targeting and workflows]** della campagna, trascina e rilascia un&#39;attività **[!UICONTROL Read list]** per eseguire il targeting dell&#39;elenco di destinatari.
1. L’elenco da elaborare può essere specificato in modo esplicito, calcolato da uno script o localizzato in modo dinamico, in base alle opzioni selezionate e ai parametri definiti qui.

   ![Attività di lettura elenco con l&#39;elenco specificato in modo esplicito e la sezione filtro di Source.](assets/uc_enrichment_1.png)

1. Aggiungi un&#39;attività **[!UICONTROL Split]** per differenziare i destinatari che questo mese festeggeranno il loro compleanno da altri destinatari.
1. Per dividere l&#39;elenco, nella categoria **[!UICONTROL Filtering of selected records]**, selezionare **[!UICONTROL Add a filtering condition on the inbound population]**. Quindi fare clic su **[!UICONTROL Edit]**.

   ![Scheda Dividi sottoinsiemi con Aggiungi una condizione di filtro per il gruppo in entrata ed evidenziato il collegamento Modifica.](assets/uc_enrichment_2.png)

1. Seleziona **[!UICONTROL Filtering conditions]**, quindi fai clic sul pulsante **[!UICONTROL Edit expression]** per filtrare il mese del compleanno del destinatario.

   ![Finestra dell&#39;elemento di destinazione con il pulsante Modifica espressione evidenziato accanto al campo Espressione.](assets/uc_enrichment_3.png)

1. Fare clic su **[!UICONTROL Advanced Selection]**, quindi su **[!UICONTROL Edit the formula using an expression]** e aggiungere la seguente espressione: Month(@birthDate).
1. Nella colonna **[!UICONTROL Operator]** selezionare **[!UICONTROL equal to]**.
1. Filtra ulteriormente la condizione aggiungendo **[!UICONTROL Value]** mese della data corrente: Month(GetDate()).

   Questa operazione eseguirà una query sui destinatari il cui mese di compleanno corrisponde al mese corrente.

   ![Condizione dell&#39;elemento di destinazione: mese di nascita uguale al mese della data corrente più 14 giorni.](assets/uc_enrichment_4.png)

1. Fai clic su **[!UICONTROL Finish]**. Nella scheda **[!UICONTROL General]** dell&#39;attività **[!UICONTROL Split]**, fare clic su **[!UICONTROL Generate complement]** nella categoria **[!UICONTROL Results]**.

   Con il risultato **[!UICONTROL Complement]**, puoi aggiungere un&#39;attività di consegna o aggiornare un elenco. In questo caso, è stata aggiunta un&#39;attività **[!UICONTROL End]**.

   ![Dividi scheda Generale con l&#39;opzione Genera complemento selezionata nella sezione Risultati.](assets/uc_enrichment_6.png)

È ora necessario configurare l&#39;attività **[!UICONTROL Enrichment]**:

1. Aggiungi un&#39;attività **[!UICONTROL Enrichment]** dopo il tuo sottoinsieme per aggiungere i tuoi campi data personalizzati.

   ![Flusso di lavoro con un&#39;attività di arricchimento aggiunta alla transizione Subset dell&#39;attività di suddivisione.](assets/uc_enrichment_7.png)

1. Apri l&#39;attività **[!UICONTROL Enrichment]**. Nella categoria **[!UICONTROL Complementary information]**, fare clic su **[!UICONTROL Add data]**.

   ![Attività di arricchimento con il collegamento Aggiungi dati evidenziato nella sezione Informazioni complementari.](assets/uc_enrichment_8.png)

1. Selezionare **[!UICONTROL Data linked to the filtering dimension]** e quindi **[!UICONTROL Data of the filtering dimension]**.
1. Fai clic sul pulsante **[!UICONTROL Add]**.

   ![Dati da aggiungere nella finestra con il pulsante Aggiungi evidenziato accanto all&#39;elenco Colonne di output.](assets/uc_enrichment_9.png)

1. Aggiungi **[!UICONTROL Label]**. Nella colonna **[!UICONTROL Expression]** fare clic su **[!UICONTROL Edit expression]**.

   ![Colonne di output con l&#39;etichetta Birthdate e il pulsante Modifica espressione evidenziato nella colonna Espressione.](assets/uc_enrichment_10.png)

1. Innanzitutto, la settimana precedente la data di nascita deve essere impostata come **Data di inizio validità** con **[!UICONTROL Expression]** seguente: `SubDays([target/@birthDate], 7)`.

   ![Colonne di output con l&#39;etichetta Data di nascita e l&#39;espressione Data di nascita (target/@birthDate).](assets/uc_enrichment_11.png)

1. Quindi, per creare il campo data personalizzato **Data di fine validità** che avrà come destinazione la settimana successiva alla data di nascita, devi aggiungere **[!UICONTROL Expression]**: `AddDays([target/@birthDate], 7)`.

   È possibile aggiungere un&#39;etichetta all&#39;espressione.

   ![Colonne di output che elencano la data di nascita e la colonna della data di inizio validità con la relativa espressione e alias.](assets/uc_enrichment_12.png)

1. Fai clic su **[!UICONTROL Ok]**. Il tuo arricchimento è ora pronto.

Dopo l&#39;attività **[!UICONTROL Enrichment]**, puoi aggiungere una consegna. In questo caso, abbiamo aggiunto una consegna e-mail per inviare ai destinatari un’offerta speciale con date di validità ai clienti che festeggiano il loro compleanno questo mese.

1. Trascina un&#39;attività **[!UICONTROL Email delivery]** dopo l&#39;attività **[!UICONTROL Enrichment]**.

   ![Flusso di lavoro con un&#39;attività di consegna e-mail aggiunta dopo l&#39;attività di arricchimento.](assets/uc_enrichment_15.png)

1. Fai doppio clic sull&#39;attività **[!UICONTROL Email delivery]** per iniziare a personalizzare la consegna.
1. Aggiungi **[!UICONTROL Label]** alla consegna e fai clic su **[!UICONTROL Continue]**.
1. Fai clic su **[!UICONTROL Save]** per creare la consegna e-mail.
1. Verificare nella scheda **[!UICONTROL Approval]** della consegna e-mail **[!UICONTROL Properties]** che **[!UICONTROL Confirm delivery before sending option]** sia selezionato.

   Quindi, avvia il flusso di lavoro per arricchire la transizione in uscita con le informazioni di destinazione.

   ![Scheda Approvazioni delle proprietà di consegna con Conferma la consegna prima dell&#39;invio selezionata.](assets/uc_enrichment_18.png)

Ora puoi iniziare a progettare la consegna e-mail con i campi data personalizzati creati nell&#39;attività **[!UICONTROL Enrichment]**.

1. Fare doppio clic sull&#39;attività **[!UICONTROL Email delivery]**.
1. Aggiungi le estensioni target all’e-mail. Per configurare il formato delle date di validità, deve trovarsi all’interno della seguente espressione:

   ```
   <%=
           formatDate(targetData.alias of your expression,"%2D.%2M")  %>
   ```

1. Fare clic sul pulsante della barra degli strumenti di ![Personalization con una freccia a discesa.](assets/uc_enrichment_16.png). Seleziona **[!UICONTROL Target extension]** e quindi le date di validità personalizzate create in precedenza con l&#39;attività **[!UICONTROL Enrichment]** per aggiungere l&#39;estensione all&#39;espressione formatDate.

   ![Menu Personalization: sottomenu dell&#39;estensione Target in cui sono elencate la data di inizio e la data di fine validità.](assets/uc_enrichment_19.png)

1. Configura il contenuto dell’e-mail in base alle esigenze.

   ![Invia contenuto HTML tramite e-mail con espressioni formatDate utilizzando i campi targetData per le date di validità.](assets/uc_enrichment_17.png)

1. Visualizza l’anteprima del messaggio e-mail per verificare se i campi data personalizzati sono stati configurati correttamente

   ![Scheda Anteprima e-mail che mostra il messaggio di compleanno con le date di validità da 20/12 a 01/03 compilate.](assets/uc_enrichment_20.png)

L’e-mail è ora pronta. Puoi iniziare a inviare le bozze e confermare la consegna per inviare le e-mail di compleanno.
