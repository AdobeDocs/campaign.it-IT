---
title: Utilizzare i filtri in Adobe Campaign
description: Scopri come filtrare i dati e salvare i filtri in Campaign
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 873578f6-6af9-4d0c-8df3-cce320fc6a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ZhEye69T-u--8tgV8ONBX9nRkdJFUSvx8RIKqq0bFsI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2431'
ht-degree: 0%
---
# Utilizzare i filtri{#create-filters}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare filtri predefiniti, filtri rapidi e filtri avanzati per accedere rapidamente a un sottoinsieme definito, creare filtri personalizzati su campi specifici e salvare e condividere filtri avanzati con altri utenti di Campaign.

>[!ENDSHADEBOX]

Il filtro dei dati consiste nel restringere un set di dati solo ai record che corrispondono a criteri specifici. Questo sottoinsieme può quindi essere utilizzato per azioni mirate (come aggiornamenti o creazione di tipi di pubblico) o per l’analisi.

Durante la navigazione in Campaign, i dati vengono visualizzati negli elenchi. Puoi applicare filtri incorporati per accedere rapidamente a un sottoinsieme definito, ad esempio indirizzi messi in quarantena, destinatari non mirati o record all’interno di un intervallo di età o di una data di creazione specifici.

Inoltre, puoi creare filtri personalizzati, salvarli per utilizzi futuri e condividerli con altri utenti di Campaign.

I filtri vengono applicati **in modo dinamico**: ogni volta che i dati cambiano, i risultati filtrati vengono aggiornati automaticamente.

>[!NOTE]
>
>Le impostazioni di configurazione dell’interfaccia utente sono definite localmente a livello di dispositivo. A volte può essere necessario pulire questi dati, in particolare se si verificano problemi durante l’aggiornamento dei dati. A tale scopo, utilizzare il menu **[!UICONTROL File > Clear the local cache]**.

In Adobe Campaign sono disponibili i seguenti tipi di filtro:

* [Filtri preimpostati](#predefined-filters)
* [Filtri rapidi](#quick-filters)
* [Filtri personalizzati avanzati](#advanced-filters)

## Filtri preimpostati{#predefined-filters}

### Filtri predefiniti nei dashboard

Per impostazione predefinita, Adobe Campaign visualizza tutti i record del database per i quali l’operatore dispone dell’autorizzazione di lettura. Puoi filtrare questi dati utilizzando le opzioni disponibili nella sezione superiore della finestra del browser.

![Dashboard destinatari con l&#39;area del filtro evidenziata: icona cartella, campo di ricerca rapida e elenco di ordinamento](assets/filter_web_zone.png)

Esistono diversi modi per filtrare i dati da visualizzare. Se necessario, questi possono essere utilizzati insieme. Sfoglia le schede seguenti per ulteriori informazioni sulle opzioni di filtro.


>[!BEGINTABS]

>[!TAB Filtra per cartella]

Per filtrare i dati in base alla relativa cartella, fare clic sull&#39;icona **[!UICONTROL Folder]** e selezionare la cartella contenente i dati da visualizzare.

![Menu Cartella espanso da Profili e destinazioni a Destinatari, Client e Nuovi](assets/filter_web_select_folder.png)

Vengono visualizzati solo i profili presenti nella cartella:

![Elenco destinatari filtrato in Profili e destinazioni > Destinatari > Client > Nuova cartella](assets/filter_web_folder_display.png)

Utilizza la croce a destra del campo di selezione della cartella per tornare alla modalità di visualizzazione predefinita.

>[!TAB Filtra per stato]

A seconda del tipo di informazioni visualizzate, è possibile applicare un filtro in base allo stato o allo stato.

Ad esempio, per le consegne, puoi scegliere di visualizzare solo le consegne finite come mostrato di seguito:

![Elenco a discesa dello stato del dashboard delle consegne Tutti, In corso di modifica, Completato e altri stati](assets/filter_delivery.png)

>[!TAB Ordina per]

Puoi selezionare l’ordinamento dei dati offerti sulle pagine tramite l’elenco a discesa a destra del campo di filtro &quot;per cartella&quot;. Il contenuto di questo campo dipende dal tipo di dati nella pagina.

È ad esempio possibile ordinare le attività in base alla priorità, alla data di creazione o all&#39;ordine alfabetico.

![Elenco a discesa di ordinamento del dashboard Attività con etichetta da A a Z, primo più recente, primo meno recente e per priorità](assets/order_data_sample.png)

>[!TAB Ricerca rapida]

Utilizza il campo di ricerca per accedere rapidamente all’elemento che stai cercando: inserisci i caratteri inclusi nell’etichetta o nel nome interno dell’elemento che desideri visualizzare, quindi conferma l’applicazione di un filtro automatico ai dati della pagina.

![Il dashboard delle consegne è filtrato immettendo le notizie nel campo di ricerca](assets/filter_search.png)

Per visualizzare di nuovo tutti gli elementi, fai clic sulla croce per eliminare il contenuto del campo di ricerca.

>[!ENDTABS]

### Filtri predefiniti in Explorer

I filtri predefiniti sono disponibili dal pulsante **Filtri** sopra ogni elenco.

Ad esempio, per i profili, sono disponibili i seguenti filtri incorporati:

![Elenco a discesa dei filtri dell&#39;elenco dei destinatari che mostra i filtri incorporati, ad esempio Aperti ma non selezionati](assets/built-in-filters.png)

È possibile accedere ai dettagli dei filtri nel nodo **[!UICONTROL Profiles and Targets > Pre-defined filters]** di Explorer.

>[!NOTE]
>
>Per tutti gli altri elenchi di dati, i filtri predefiniti sono memorizzati nel nodo **[!UICONTROL Administration > Configuration > Predefined filters]**.

Select un filtro per visualizzarne la definizione.

![Nodo filtri predefinito in Esplora risorse con il filtro Aperto selezionato e le relative condizioni di filtro visualizzate](assets/predefined-filter-list.png)

Utilizza l’ultima scheda per visualizzare in anteprima i dati filtrati.

![Scheda Anteprima del filtro predefinito Per intervallo di età, con età minima 25 anni e età massima 45 anni e destinatari corrispondenti](assets/built-in-filter-preview.png)


+++  Filtri predefiniti incorporati per i profili

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Etichetta</strong><br /> </td> 
   <td> <strong>Query</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Aperto<br /> </td> 
   <td> Seleziona i destinatari che hanno aperto una consegna.<br /> </td> 
  </tr> 
  <tr> 
   <td> Aperto ma non selezionato<br /> </td> 
   <td> Seleziona i destinatari che hanno aperto una consegna ma non hanno fatto clic su un collegamento.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatari inattivi<br /> </td> 
   <td> Seleziona i destinatari che non hanno aperto una consegna in X mesi.<br /> </td> 
  </tr> 
  <tr> 
   <td> Ultima attività per tipo di dispositivo<br /> </td> 
   <td> Seleziona i destinatari che hanno fatto clic o aperto la consegna Y utilizzando il dispositivo X negli ultimi Z giorni.<br /> </td> 
  </tr> 
  <tr> 
   <td> Ultima attività per tipo di dispositivo (tracciamento)<br /> </td> 
   <td> Seleziona i destinatari che hanno fatto clic o aperto la consegna Y utilizzando il dispositivo X negli ultimi Z giorni.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatari non assegnati<br /> </td> 
   <td> Seleziona i destinatari che non sono mai stati oggetto di targeting tramite il canale Y in X mesi.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatari molto attivi<br /> </td> 
   <td> Seleziona i destinatari che hanno fatto clic su una consegna almeno X volte negli ultimi Y mesi.<br /> </td> 
  </tr> 
  <tr> 
 <td> Indirizzo e-mail<br /> </td> 
    <td> Seleziona i destinatari il cui indirizzo e-mail si trova nel inserisco nell'elenco Bloccati di.<br/> </td>
  </tr> 
  <tr> 
   <td> Indirizzo e-mail in quarantena<br /> </td> 
   <td> Seleziona i destinatari il cui indirizzo e-mail è in quarantena.<br /> </td> 
  </tr> 
  <tr> 
   <td> Indirizzi e-mail duplicati nella cartella<br /> </td> 
   <td> Seleziona i destinatari il cui indirizzo e-mail è duplicato nella cartella.<br /> </td> 
  </tr> 
  <tr> 
   <td> Non ha aperto né fatto clic su<br /> </td> 
   <td> Seleziona i destinatari che non hanno aperto o fatto clic su una consegna.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nuovi destinatari (giorni)<br /> </td> 
   <td> Seleziona i destinatari creati negli ultimi X giorni.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nuovi destinatari (minuti)<br /> </td> 
   <td> Seleziona i destinatari creati negli ultimi X minuti.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nuovi destinatari (mesi)<br /> </td> 
   <td> Seleziona i destinatari creati negli ultimi X mesi.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per sottoscrizione<br /> </td> 
   <td> Seleziona i destinatari per sottoscrizione.<br /> </td> 
  </tr> 
  <tr> 
   <td> Facendo clic su un collegamento specifico<br /> </td> 
   <td> Seleziona i destinatari che hanno fatto clic su un URL particolare in una consegna.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per comportamento di recapito post<br /> </td> 
   <td> Seleziona i destinatari in base al loro comportamento dopo la ricezione di una consegna.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per data di creazione<br /> </td> 
   <td> Seleziona i destinatari per data di creazione, in un periodo che va da X mesi (data corrente meno n mesi) a Y mesi (data corrente meno n mesi).<br /> </td> 
  </tr> 
  <tr> 
   <td> Per elenco<br /> </td> 
   <td> Seleziona i destinatari per elenco.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per numero di clic<br /> </td> 
   <td> Seleziona i destinatari che hanno fatto clic su una consegna negli ultimi X mesi.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per numero di messaggi ricevuti<br /> </td> 
   <td> Seleziona i destinatari in base al numero di messaggi ricevuti.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per numero di aperture<br /> </td> 
   <td> Seleziona i destinatari che hanno aperto tra le consegne X e Y nel tempo Z.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per nome o e-mail<br /> </td> 
   <td> Seleziona i destinatari in base al nome o all'indirizzo e-mail.<br /> </td> 
  </tr> 
  <tr> 
   <td> Per fascia di età<br /> </td> 
   <td> Seleziona i destinatari in base alla loro età.<br /> </td> 
  </tr> 
 </tbody> 
</table>

+++

#### Filtri predefiniti{#default-filters}

I campi sopra ogni elenco ti consentono di utilizzare il **filtro predefinito** per questo elenco. Per impostazione predefinita, per l’elenco dei destinatari puoi filtrare in base al nome e all’indirizzo e-mail.

![L&#39;elenco dei destinatari è stato filtrato con Lucas nel campo Cognome predefinito, restituendo due profili](assets/filter-recipient-name.png)


>[!NOTE]
>
>Il carattere **%** sostituisce qualsiasi stringa di caratteri. Ad esempio, immetti `%@gmail.com` nel campo E-mail per visualizzare tutti i profili con un indirizzo Gmail. Immettere `%@L` nel campo Cognome per visualizzare tutti i profili il cui cognome contiene una L.

Per modificare il filtro predefinito per un elenco di destinatari, passare al nodo **[!UICONTROL Profiles and Targets > Predefined filters]**.

Per tutti gli altri tipi di dati, configurare il filtro predefinito tramite il nodo **[!UICONTROL Administration > Configuration > Predefined filters]**.

Applica i seguenti passaggi:

1. Select il filtro che desideri utilizzare per impostazione predefinita.
1. Fare clic sulla scheda **[!UICONTROL Parameters]** e selezionare **[!UICONTROL Default filter for the associated document type]**.

   ![Scheda Parametri di un filtro predefinito con filtro predefinito per il tipo di documento associato selezionato](assets/change-default-filter.png)

1. Deseleziona la stessa opzione per il filtro predefinito corrente.
1. Fare clic su **[!UICONTROL Save]** per applicare il filtro.
1. Individuare la cartella Destinatario e fare clic sull&#39;icona **[!UICONTROL Remove this filter]** a destra del filtro corrente. Il nuovo filtro predefinito è disponibile.
   ![Elenco destinatari con filtro predefinito per sottoscrizione e elenco a discesa del relativo campo Servizio](assets/updated-default-filter.png)


## Filtri rapidi{#quick-filters}

Puoi impostare e combinare **Filtri rapidi** per creare filtri personalizzati su campi specifici.

Una volta aggiunti, i campi filtro rapido vengono visualizzati sopra l’elenco dei dati, uno dopo l’altro. Possono essere cancellati indipendentemente l&#39;uno dall&#39;altro.

I filtri rapidi sono specifici di ciascun operatore e vengono reinizializzati ogni volta che l’operatore cancella la cache della propria console client.

Se devi riutilizzare un filtro, crea un **filtro avanzato** e salvalo. [Ulteriori informazioni](#advanced-filters).

Per creare un **filtro rapido**, eseguire la procedura seguente:

1. Fare clic con il pulsante destro del mouse sul campo da filtrare e selezionare **[!UICONTROL Filter on this field]**.

   ![Menu di scelta rapida nel campo Lingua con filtro evidenziato](assets/quick-filter-on-this-field.png)

   I campi filtro predefiniti vengono visualizzati sopra l’elenco.

   ![Elenco destinatari con un filtro Lingua uguale a Inglese aggiunto sopra l&#39;elenco](assets/quick-filter-above-list.png)

1. Select le opzioni del filtro.
1. Se necessario, utilizza l’icona grigia sul lato destro di un filtro per rimuoverlo.
1. Puoi combinare i filtri per perfezionare il filtro.

   ![Filtri rapidi per lingua ed e-mail combinati sopra l&#39;elenco, con il menu a discesa dell&#39;operatore e-mail aperto](assets/add-filter-above-the-list.png)


Se devi filtrare in base a un campo non disponibile nel modulo ma incluso nelle colonne, applica il filtro in base a tale colonna. Per eseguire questa operazione,

1. Fare clic sull&#39;icona **[!UICONTROL Configure list]**.

   ![Elenco destinatari con l&#39;icona Configura elenco nella parte inferiore destra dell&#39;elenco](assets/configure-list.png)

1. Select la colonna da visualizzare, ad esempio l&#39;età dei destinatari, quindi fare clic su **Ok**.

   ![Finestra di dialogo per la configurazione dell&#39;elenco con il campo Age aggiunto alle colonne Output](assets/add-age-column.png)

1. Fare clic con il pulsante destro del mouse sulla colonna **Età** nell&#39;elenco dei destinatari e selezionare **[!UICONTROL Filter on this column]**.

   ![Menu di scelta rapida nell&#39;elenco dei destinatari con Filtro in questa colonna evidenziato, colonna Età visualizzata](assets/age-filter-on-this-column.png)

   Puoi quindi selezionare le opzioni di filtro della pagina. Aggiungi un altro filtro nella pagina per definire un intervallo.

   ![Due filtri di età, maggiori di 20 e minori di 30, restituendo quattro destinatari](assets/filter-on-age.png)

## Filtri avanzati{#advanced-filters}

Combina criteri complessi in **Filtri avanzati** personalizzati. Utilizzare questi filtri per creare una query complessa o una combinazione di query sui dati. Questi filtri possono essere salvati e condivisi con altri utenti di Campaign.

### Creare un filtro avanzato{#create-adv-filters}

Per creare un **filtro avanzato**, fare clic sul pulsante **[!UICONTROL Filters]** e selezionare **[!UICONTROL Advanced filter...]**.

![Elenco a discesa dei filtri dell&#39;elenco dei destinatari con filtro avanzato... evidenziato in basso](assets/adv-filter.png)

È inoltre possibile fare clic con il pulsante destro del mouse sull&#39;elenco dei dati e selezionare **[!UICONTROL Advanced filter...]**.

Definisci le condizioni di filtro. Nell’esempio seguente, filtrerai in base ai destinatari il cui numero di account non inizia con NL e che vivono a Parigi o Los Angeles.

1. Fare clic sull&#39;icona **[!UICONTROL Edit expression]** della colonna **[!UICONTROL Expression]**.

   ![Finestra di dialogo Filtro avanzato con icona Modifica espressione nella colonna Espressione](assets/edit-exp.png)

1. Select il campo su cui filtrare.
1. Select operatore da applicare dall’elenco a discesa.

   ![Finestra di dialogo Filtro avanzato con l&#39;espressione Account # e il menu a discesa Operatore aperto](assets/select-operator.png)

1. Select: previsto valore dalla colonna **[!UICONTROL Value]**. Puoi combinare diversi filtri per perfezionare la query. Per aggiungere una condizione di filtro, fare clic su **[!UICONTROL Add]**.

   ![La finestra di dialogo del filtro avanzato con N. account inizia con NL e viene aggiunta una nuova riga E](assets/add-an-exp.png)

   >[!NOTE]
   >
   >È possibile assegnare una gerarchia alle espressioni o modificare l’ordine delle espressioni di query utilizzando le frecce della barra degli strumenti.

1. Per combinare le espressioni sono disponibili tre operatori: **And**, **Or**, **Except**. Fare clic sulla freccia per passare a **Or**.

   ![Finestra di dialogo Filtro avanzato con l&#39;elenco di operatori And, Or ed Except aperto nella seconda condizione Città](assets/select-or-operator.png)

1. Fare clic su **[!UICONTROL Ok]** per creare il filtro e applicarlo all&#39;elenco corrente.

Il filtro applicato viene visualizzato sopra l’elenco.

![Elenco destinatari con filtro avanzato applicato visualizzato come collegamento blu sopra l&#39;elenco](assets/adv-filter-link.png)

Per modificare o modificare questo filtro, fai clic sul relativo collegamento di descrizione in blu, sopra l’elenco.


### Salvare un filtro avanzato{#save-adv-filters}

Puoi salvare un filtro avanzato come [filtro predefinito](#predefined-filters), in modo da poterlo riutilizzare e condividerlo con gli altri utenti di Campaign.

Per salvare un filtro avanzato, effettua le seguenti operazioni:

1. Fai clic sulla descrizione del filtro per modificarlo.
1. Fare clic sull&#39;icona **[!UICONTROL Save as filter]** nella parte superiore destra della finestra.

   ![Finestra di dialogo Filtro avanzato con l&#39;icona Salva come filtro in alto a destra](assets/save-as-filter.png)

1. Immettere un nome per il filtro e salvarlo.

   ![Finestra di dialogo Filtro applicazioni con etichetta Paris - LA New Users e condizioni filtro](assets/application-filter-save.png)

Filtro aggiunto ai [filtri predefiniti](#predefined-filters). Può essere aggiornato da questo nodo.

![Filtri predefiniti nodo che elenca il nuovo filtro Parigi - La New Users con la relativa definizione](assets/added-to-predefined-filters.png)

>[!NOTE]
>
>È possibile aggiungere una scelta rapida per il filtro per attivarlo dalla tastiera.



Questo filtro è disponibile anche dai filtri predefiniti dell’elenco dei destinatari.

![Elenco a discesa dei filtri dell&#39;elenco dei destinatari con il nuovo filtro Parigi - La New Users evidenziato](assets/access-to-new-predefined-filter.png)



### Utilizzare un filtro per definire un segmento {#filter-as-segment}

Puoi utilizzare e combinare i filtri per creare un segmento di popolazione target.

Una volta salvati, i filtri avanzati sono disponibili quando si seleziona la popolazione target di un messaggio, nella sezione **[!UICONTROL User filters]**.

![Finestra di dialogo Tipo di destinazione con il filtro salvato Parigi - La New Users selezionato in Filtri utente](assets/adv-filter-target-type.png)


>[!NOTE]
>
>Utilizzare **[!UICONTROL Exclude recipients from this segment]** per eseguire il targeting solo dei contatti che non corrispondono ai criteri di filtro.


### Utilizzare le funzioni per creare filtri avanzati{#use-functions-adv-filters}

Per eseguire funzionalità di filtro avanzate, utilizza le funzioni per definire il contenuto del filtro. L’editor di filtri avanzato sfrutta tutte le funzionalità dell’editor di query di Campaign.

Scopri come creare query avanzate in questi esempi end-to-end:

* Scopri come eseguire il targeting sugli attributi dei destinatari semplici in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=it){target="_blank"}.
* Scopri come filtrare i destinatari non contattati negli ultimi 7 giorni in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/query-many-to-many-relationship.html?lang=it){target="_blank"}.
* Scopri come recuperare l&#39;elenco degli operatori che possono essere filtrati dagli account attivi in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=it){target="_blank"}.
* Scopri come creare un pubblico di e-mail di compleanno in [questa pagina](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/send-a-birthday-email.html?lang=it){target="_blank"}.


### Parametri avanzati per filtri predefiniti {#param-for-data-filters}

Per i filtri predefiniti sono disponibili parametri avanzati. Per accedervi, passare alla scheda **[!UICONTROL Parameters]** del filtro.

* Per visualizzare il filtro predefinito per tutti gli elenchi basati su questo tipo di documento, selezionare l&#39;opzione **[!UICONTROL Default filter for the associated document type]**.

  Ad esempio, il filtro **[!UICONTROL By name or login]** viene applicato agli operatori. Questa opzione è selezionata, in modo che il filtro venga sempre visualizzato in tutti gli elenchi di operatori.

* Per rendere disponibile un filtro per tutti gli operatori di Campaign, selezionare l&#39;opzione **[!UICONTROL Filter shared with other operators]**.

* Per definire un modulo per la selezione dei criteri di filtro, selezionare l&#39;opzione **[!UICONTROL Use parameter entry form]**. Il modulo deve essere immesso in formato XML nella scheda **[!UICONTROL Form]**. Ad esempio, il filtro predefinito incorporato **[!UICONTROL Recipients who have opened]**, disponibile nell&#39;elenco dei destinatari, visualizza un campo filtro che consente di selezionare la consegna a cui si applica il filtro.

![Scheda Parametri di un filtro predefinito e relativa finestra di dialogo Parametri avanzati con Non limitare l&#39;opzione filtro](assets/predefined-filters-parameters.png)


* Il collegamento **[!UICONTROL Advanced parameters]** consente di definire impostazioni aggiuntive.

  * È possibile associare una tabella SQL al filtro per renderla comune a tutti gli editor che la condividono.
  * Per impedire a qualsiasi utente di ignorare il filtro, selezionare l&#39;opzione **[!UICONTROL Do not restrict the filter]**. Ad esempio, questa opzione è attiva per i filtri &quot;Destinatari di una consegna&quot; e &quot;Destinatari delle consegne appartenenti a una cartella&quot;, disponibili nella consegna guidata. Questi filtri non possono essere sovraccaricati.

