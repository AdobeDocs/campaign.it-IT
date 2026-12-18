---
product: campaign
title: Coupon personalizzati
description: Scopri come creare e inserire coupon personalizzati
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d5af1f98-42e8-4909-b2e6-be65c50c9874
TQID: 'https://experienceleague.adobe.com/RTn-nTK3YjtekmBU9BcSIK05n0eJX2EImRsJlHAUG48'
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
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1194'
ht-degree: 1%
---
# Coupon personalizzati{#personalized-coupons}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare coupon anonimi e individuali, inserire un coupon in una consegna e-mail e gestire coupon insufficienti in modo da offrire ai destinatari un valore aggiunto per prodotti e servizi.

>[!ENDSHADEBOX]

L’aggiunta di coupon alle consegne può fornire ai destinatari un valore aggiunto per prodotti e servizi. Puoi utilizzare il modulo coupon di Campaign per creare un set di coupon da aggiungere alle prossime offerte di marketing. Quando sei pronto a creare una consegna, assegna i coupon applicabili. Poiché i coupon sono validi per un periodo selezionato, un coupon assegnato è collegato in modo univoco al relativo messaggio di consegna. Inoltre, Campaign conferma che sono presenti coupon sufficienti per il numero di messaggi prima dell’invio della consegna.

>[!AVAILABILITY]
>
>La gestione dei coupon non è disponibile in Campaign v8 nel contesto di una distribuzione Enterprise (FFDA). Ulteriori informazioni sono disponibili nella [documentazione di Campaign v8](../architecture/enterprise-deployment.md).

La gestione dei coupon si basa su un pacchetto che deve essere installato. Per confermare che hai la gestione del coupon, seleziona **[!UICONTROL Administration > Configuration > Package management > Installed packages.]**

I dati del coupon possono essere importati ed esportati utilizzando i formati CSV e XML. [Ulteriori informazioni](../start/import.md).

## Crea un coupon {#creating-a-coupon}

Il modulo Gestione coupon offre due opzioni per la creazione di coupon:

* **Anonimo**: coupon generico per destinatari selezionati o elenchi di destinatari.
* **Singolo**: un coupon personalizzato per alcuni destinatari.

Prima di seguire i passaggi seguenti, assicurati di conoscere il tipo di coupon che desideri creare.

1. Nella struttura Campaign, vai a **[!UICONTROL Resources > Campaign management > Coupons]**.

   ![Struttura della campagna con risorse, Gestione campagne espansa e nodo Coupon selezionato](assets/deliv_coup_01.png)

1. Fai clic sul pulsante **[!UICONTROL New]**.
1. Immettere il nome del coupon nel campo **[!UICONTROL Label]**. Un codice univoco è stato immesso automaticamente in **[!UICONTROL Coupon code]**. Puoi conservare il codice o immetterne uno nuovo.

   ![Elenco coupon e scheda Generale di un coupon con campi Etichetta, Codice coupon, Tipo coupon, Data inizio e Data fine](assets/deliv_coup_02.png)

1. Scegliere **[!UICONTROL Start date]** e **[!UICONTROL End date]** per impostare il periodo di validità del coupon.
1. In **[!UICONTROL Coupon type]**, scegliere Anonimo o Individuale.

   **[!UICONTROL Anonymous coupons]**: un coupon anonimo è identico per tutti i destinatari. Conferma che Anonimo è selezionato nel menu **Tipo coupon** e fai clic su **Salva** per generare il coupon.

   **[!UICONTROL Individual coupons]** : un singolo coupon può essere ulteriormente personalizzato con codici coupon aggiuntivi. Ad esempio, viene creato un singolo coupon per la vendita in un negozio di attrezzatura sportiva. Tuttavia, la lista dei destinatari è lunga e non condividono lo stesso entusiasmo per un singolo sport. Puoi aggiungere nomi in codice per il singolo coupon in base a uno sport (ad esempio, calcio, calcio, baseball, ecc.) e invia ciascun codice ai destinatari applicabili.

   1. Quando si sceglie Individuale, in basso a sinistra viene visualizzata una nuova scheda, Coupon. Passare alla scheda **[!UICONTROL Coupons]** e fare clic su **[!UICONTROL Add]**.
   1. Inserire un codice univoco per il singolo coupon quando richiesto dalla finestra popup.
   1. Fare clic su **[!UICONTROL Save]** per generare il coupon.

   Per ulteriori dettagli sulla scheda Coupon, consulta [Configurare i singoli coupon](#configuring-individual-coupons).

   >[!NOTE]
   >
   >I singoli coupon possono essere importati in blocco. Per informazioni dettagliate sull&#39;importazione e l&#39;esportazione, vedere [Introduzione ai profili](../start/import.md).

### Configurare singoli coupon {#configuring-individual-coupons}

![Scheda Coupon di un coupon che elenca i singoli codici coupon, ciascuno con stato Disponibile](assets/deliv_coup_03.png)

La scheda Coupon è disponibile solo con i singoli coupon. Dopo aver associato un coupon a una consegna, la scheda Coupon fornisce i seguenti dettagli:

* **[!UICONTROL Status]**: disponibilità coupon.
* **[!UICONTROL Redeemed on]**: data di riscatto del coupon.
* **[!UICONTROL Channel]** : canale utilizzato per inviare il coupon.
* **[!UICONTROL Address]** : indirizzi e-mail dei destinatari.

I valori per **[!UICONTROL status]**, **[!UICONTROL channel]** e **[!UICONTROL address]** vengono completati automaticamente. Tuttavia, i valori per **[!UICONTROL redeemed on]** non vengono recuperati da Campaign. Possono essere completati importando un file con i dettagli per il rimborso del coupon.

## Inserire un coupon in una consegna e-mail {#inserting-a-coupon-into-an-email-delivery}

Nell’esempio seguente, la consegna viene creata dalla pagina Home. Per istruzioni dettagliate su come creare una consegna, consulta [Inviare e-mail con Adobe Campaign](email.md).
1. Vai a **[!UICONTROL Campaigns]** e scegli **[!UICONTROL Deliveries]**.
1. Fai clic su **[!UICONTROL Create]**.

   ![Elenco consegne nella scheda Campagne con il pulsante Crea evidenziato](assets/deliv_coup_04.png)

1. Immettere un nome in **[!UICONTROL Label]** e fare clic su **[!UICONTROL Continue]**.
1. Fare clic su **[!UICONTROL To]** per aggiungere i destinatari.
1. Fare clic su **[!UICONTROL Add]** per scegliere i destinatari per la consegna. Dopo aver selezionato i destinatari, fare clic su **[!UICONTROL Ok]** per tornare alla consegna.

   ![Finestra di dialogo Destinazione Select nella scheda Destinazione principale con il pulsante Aggiungi evidenziato](assets/deliv_coup_05.png)

1. Inserisci un oggetto e aggiungi il contenuto al messaggio.

   ![Editor consegne con oggetto e contenuto HTML per l&#39;e-mail del coupon](assets/deliv_coup_06.png)

1. Nella barra degli strumenti fare clic su **[!UICONTROL Properties]** e scegliere la scheda **[!UICONTROL Advanced]**.
1. Fare clic sull&#39;icona della cartella per **[!UICONTROL Coupon management]**.

   ![Scheda Avanzate delle proprietà di consegna con l&#39;icona della cartella accanto al campo Coupon in Gestione coupon evidenziata](assets/deliv_coup_07.png)

1. Scegliere il coupon e fare clic su **[!UICONTROL Ok]**. Fare di nuovo clic su **[!UICONTROL Ok]**.

   ![Finestra di dialogo per selezione coupon in cui sono elencati i documenti coupon con coupon di calcio selezionati](assets/deliv_coup_08.png)

1. Fai clic sul messaggio per scegliere dove posizionare il coupon.

   ![Editor di contenuti HTML con cursore posizionato nel punto in cui deve essere inserito il codice del coupon](assets/deliv_coup_09.png)

1. Fai clic sull’icona di personalizzazione per scegliere una delle seguenti opzioni in base al tipo di coupon:

   * Coupon anonimo: **[!UICONTROL Coupon > Coupon code]**

     ![Menu Personalization con Coupon e quindi codice coupon selezionato, per un coupon anonimo](assets/deliv_coup_10.png)

   * Singolo coupon: **[!UICONTROL Coupon value > Coupon code]**

     ![Menu Personalization con valore coupon e codice coupon selezionato, per un singolo coupon](assets/deliv_coup_11.png)

     Il coupon viene inserito nel messaggio come codice anziché come nome assegnato. Il codice viene utilizzato all’interno del modello dati di Campaign ootb.

   ![Contenuto e-mail con lo script di codice coupon inserito, couponValue.couponCode, evidenziato](assets/deliv_coup_12.png)

1. Esegui un test per confermare il nome assegnato al coupon. Passare alla scheda **[!UICONTROL Preview]** e fare clic su **[!UICONTROL Test personalization]**. Scegli un destinatario per il test.

   ![Scheda Anteprima con il menu Test personalization aperto e l&#39;opzione Destinatario evidenziata](assets/deliv_coup_13.png)

   Dopo il test, il coupon deve essere visualizzato come nome assegnato anziché come codice.

   ![Anteprima dell&#39;e-mail con codice coupon Trynow visualizzato nel corpo del messaggio](assets/deliv_coup_14.png)

1. Nella barra degli strumenti, fai clic su **[!UICONTROL Send]** (in alto a sinistra) e scegli come desideri inviare la consegna.

   ![Invia alla finestra di dialogo del target di consegna principale con l&#39;opzione Consegna il prima possibile e il pulsante Analizza](assets/deliv_coup_15.png)

1. Fai clic su **[!UICONTROL Analyze]**. Se il log di analisi conferma che sono presenti coupon sufficienti per tutti i destinatari, fare clic su **[!UICONTROL Confirm delivery]** per inviarlo.

   ![Registro di analisi della consegna con 2 coupon riciclati e pulsante Conferma consegna disponibile](assets/deliv_coup_16.png)

>[!NOTE]
>
>Per istruzioni su come gestire coupon insufficienti per una consegna, vedere [Gestire coupon insufficienti](#managing-insufficient-coupons).

Per confermare che la consegna è avvenuta correttamente:

1. Vai a **[!UICONTROL Explorer > Resources > Campaign management > Coupons]**.
1. Fare clic sulla scheda **[!UICONTROL Deliveries]**.

   ![Scheda Consegne di un coupon che elenca le consegne che lo utilizzano con il relativo stato e conteggi dei messaggi](assets/deliv_coup_17.png)

   Lo stato è **[!UICONTROL Finished]** per una consegna riuscita.

>[!NOTE]
>
>Per impostazione predefinita, il modulo di gestione dei coupon utilizza una tabella **nms:recipient**. [Ulteriori informazioni](../dev/datamodel.md#ootb-profiles).
>
>Scopri come utilizzare una tabella dei destinatari personalizzata [in questa pagina](../dev/custom-recipient.md).

## Gestisci coupon insufficienti {#managing-insufficient-coupons}

L’analisi della consegna si interrompe se il numero di coupon è inferiore a quello dei messaggi. In questo caso, puoi importare più coupon o limitare il numero di messaggi. Per limitare il numero di messaggi, segui le istruzioni riportate di seguito.

1. Vai alla finestra di consegna e-mail.
1. Fai clic su **[!UICONTROL To]**.
1. In **[!UICONTROL Select target]**, passare alla scheda **[!UICONTROL Exclusions]**.

   ![Finestra di dialogo di destinazione di Select con la scheda Esclusioni evidenziata e il collegamento Modifica per le impostazioni di esclusione](assets/deliv_coup_18.png)

1. Nella sezione delle impostazioni di esclusione, fare clic su **[!UICONTROL Edit]**.
1. Immettere il numero di messaggi da inviare in **[!UICONTROL Limit delivery to...messages]** e fare clic su **[!UICONTROL Ok]**. Puoi inviare la consegna.

   ![Finestra di dialogo delle impostazioni di esclusione con il campo Limita consegna a impostato su 20 messaggi evidenziati](assets/deliv_coup_19.png)

>[!NOTE]
>
>Quando gestisci un numero limitato di coupon, un flusso di lavoro di consegna ti consente di suddividere la consegna in base ai criteri. È una buona opzione se desideri inviare coupon a una popolazione selezionata senza limitare il target.
