---
product: campaign
title: Risorse della campagna di marketing, documenti e strutture di consegna
description: Ulteriori informazioni sui documenti della campagna di marketing e sui profili di consegna
feature: Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 352f6cd5-777d-413d-af79-6f53444b336f
TQID: 'https://experienceleague.adobe.com/snshYvtbT3wG1N5-A4VHjl1bylxlXObi-97yVwuKAXk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '917'
ht-degree: 0%
---
# Gestire risorse e documenti {#manage-assets-documents}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come associare documenti a una campagna e creare profili di consegna per direct mailing in modo da poter raggruppare elementi come documenti e coupon promozionali e allegarli a una consegna.

>[!ENDSHADEBOX]

È possibile associare vari documenti a una campagna: rapporti, foto, pagine web, diagrammi, ecc. Questi documenti possono essere in qualsiasi formato.

In una campagna puoi anche fare riferimento ad altri articoli, come coupon promozionali, offerte speciali relative a una marca o a un negozio specifico, ecc. Quando questi elementi sono inclusi in una struttura, possono essere associati a una consegna direct mailing. [Ulteriori informazioni](#associating-and-structuring-resources-linked-via-a-delivery-outline).


>[!CAUTION]
>
>Questa funzionalità è progettata per risorse e documenti di piccole dimensioni.

<!--
>[!NOTE]
>
>If you are using Campaign Marketing Resource Management module, you can also manage a library of marketing resources that are available for several users for collaborative work. [Learn more](../../mrm/using/managing-marketing-resources.md).
-->

## Aggiungi documenti {#add-documents}

I documenti possono essere associati a livello di campagna (documenti contestuali) o di programma (documenti generali).

Per una campagna, la scheda **[!UICONTROL Documents]** contiene:

* L’elenco di tutti i documenti necessari per il contenuto (modello, immagini, ecc.) che possono essere scaricati localmente dagli operatori Adobe Campaign con i diritti appropriati,
* Documenti contenenti informazioni per il router, se presenti.

I documenti sono collegati al programma o alla campagna tramite la scheda **[!UICONTROL Edit > Documents]**.

![Scheda Modifica campagna, scheda secondaria Documenti: elenco dei documenti allegati con i pulsanti Aggiungi, Elimina e Dettagli.](assets/op_add_document.png)

Puoi anche aggiungere un documento a una campagna dal collegamento dedicato nella dashboard.

![Dashboard di Campaign con il collegamento Aggiungi documento e la finestra di dialogo Documento di marketing per il caricamento di un file.](assets/add_a_document_in_op.png)

Fare clic sull&#39;icona **[!UICONTROL Detail...]** per visualizzare il contenuto di un file e aggiungere informazioni:

![Finestra di dialogo del documento aperta da Dettaglio: etichetta, versione, natura, collegamento e descrizione del file caricato.](assets/add_document_details.png)

Nel dashboard, i documenti associati alla campagna sono raggruppati nella sezione **[!UICONTROL Document(s)]**, come nell&#39;esempio seguente:

![Dashboard della campagna con la sezione Documenti che evidenzia i documenti allegati alla campagna.](assets/edit_documents.png)

Da questa vista è possibile modificarli.

## Utilizzare i profili di consegna {#delivery-outlines}

Una struttura di consegna è un set strutturato di elementi (documenti, negozi, coupon promozionali, ecc.) create dall’azienda e per una determinata campagna. Viene utilizzato nel contesto delle consegne di direct mailing.

Questi elementi sono raggruppati nei profili di consegna e ogni profilo di consegna sarà associato a una consegna; vi verrà fatto riferimento nel file di estrazione inviato al **service provider** per essere allegato alla consegna. Ad esempio, puoi creare una struttura di consegna che faccia riferimento a un’unità e alle brochure di marketing utilizzate.

Per una campagna, i profili di consegna ti consentono di strutturare elementi esterni da associare alla consegna in base a determinati criteri: unità correlata, offerta promozionale concessa, invito a un evento locale, ecc.

>[!CAUTION]
>
>I profili di consegna sono limitati alle campagne direct mailing.

### Creare una struttura di consegna {#create-an-outline}

Per creare una struttura di consegna, fare clic sulla scheda secondaria **[!UICONTROL Delivery outlines]** nella scheda **[!UICONTROL Edit > Documents]** della campagna interessata.

![Scheda secondaria Modifica campagna, Documenti, Struttura consegna con il collegamento Aggiungi una struttura di consegna.](assets/add-a-delivery-outline.png)


>[!NOTE]
>
>Se non riesci a visualizzare questa scheda, questa funzionalità non è disponibile per questa campagna o la consegna direct mailing non è abilitata nella tua istanza. Consulta la [configurazione del modello di campagna](marketing-campaign-templates.md#campaign-templates) o il tuo contratto di licenza.

Fare quindi clic su **[!UICONTROL Add a delivery outline]** e creare la gerarchia di strutture per la campagna:

1. Fare clic con il pulsante destro del mouse sulla radice della struttura e selezionare **[!UICONTROL New > Delivery outlines]**.
1. Fare clic con il pulsante destro del mouse sulla struttura appena creata e selezionare **[!UICONTROL New > Item]** o **[!UICONTROL New > Personalization fields]**.

![Struttura dei profili di consegna con il menu di scelta rapida: Nuovo > Elemento, campi di personalizzazione o Offerta.](assets/del-outline-add-new-item.png)

Una struttura può contenere elementi, campi di personalizzazione e offerte:

* Gli elementi possono essere, ad esempio, documenti fisici a cui viene fatto riferimento e che vengono descritti qui e che verranno allegati alla consegna.
* I campi di personalizzazione ti consentono di creare elementi di personalizzazione relativi alle consegne anziché ai destinatari. È quindi possibile creare valori da utilizzare nelle consegne per un target specifico (offerta di benvenuto, uno sconto, ecc.) Vengono creati in Adobe Campaign e importati nella struttura tramite il collegamento **[!UICONTROL Import personalization fields...]**.

  ![Seleziona la finestra di dialogo dei campi di personalizzazione in cui sono elencati Pack, Gold e Premium, aperti dai campi di personalizzazione Importa.](assets/del-outline-perso-field.png)

  È inoltre possibile crearli direttamente nella struttura facendo clic sull&#39;icona **[!UICONTROL Add]** a destra dell&#39;area elenco.

  ![Elenco dei campi di personalizzazione in una struttura di consegna con i valori immessi e l&#39;icona Aggiungi a destra dell&#39;elenco.](assets/add-del-outline-button.png)


### Seleziona una struttura {#select-an-outline}

Per ogni consegna, puoi selezionare la struttura da associare dalla sezione riservata alla struttura di estrazione, come nell’esempio seguente:

![Scheda Direct Mail di una consegna con la finestra di dialogo Seleziona una struttura di consegna che elenca l&#39;unità B, l&#39;unità C e l&#39;unità A.](assets/select-delivery-outline.png)

La struttura selezionata viene quindi visualizzata nella sezione inferiore della finestra. Può essere modificata utilizzando l’icona a destra del campo o modificata utilizzando l’elenco a discesa:

![Scheda Direct Mail di una consegna con il campo Struttura consegna evidenziato e con l&#39;unità C.](assets/delivery-outline-selected.png)

Nella scheda **[!UICONTROL Summary]** della consegna vengono visualizzate anche queste informazioni:

![Scheda Riepilogo consegne con una freccia che punta al valore di struttura della consegna, Unità C.](assets/delivery-outline-in-dashboard.png)

### Risultato estrazione {#extraction-result}

Nel fascicolo estratto e inviato al prestatore di servizi, il nome della struttura e, se del caso, le sue caratteristiche (costo, descrizione, ecc.) vengono aggiunti al contenuto in base alle informazioni contenute nel modello di esportazione associato al provider di servizi.

Nell’esempio seguente, l’etichetta, il costo stimato e la descrizione della struttura associata alla consegna verranno aggiunti al file di estrazione.

![Dati per estrarre il passaggio del modello di esportazione con la colonna di output Etichetta (struttura consegna/consegna) evidenziata.](assets/campaign-export-template.png)

Il modello di esportazione deve essere associato al fornitore di servizi selezionato per la consegna interessata. Vedi [questa sezione](providers-stocks-and-budgets.md#create-service-providers-and-their-cost-structures).
