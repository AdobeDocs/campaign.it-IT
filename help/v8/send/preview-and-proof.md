---
title: Anteprima e verifica dell’e-mail
description: Scopri come convalidare la consegna prima dell’invio
feature: Personalization
role: User
level: Beginner
exl-id: 5b9fa90c-c23e-47a7-b2ca-de75da4da2ab
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uVVmB-6U7nTrC0ypEHAINNtp5tcE0gr8ambKwDK56ls'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 10%
---
# Anteprima e verifica dell’e-mail {#preview-test}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come visualizzare in anteprima il contenuto delle e-mail, definire i destinatari delle bozze, inviare bozze e impostare le proprietà delle bozze in modo da poter rilevare eventuali errori nel contenuto del messaggio o nelle impostazioni di personalizzazione.

>[!ENDSHADEBOX]

Una volta definito il contenuto del messaggio, puoi utilizzare i profili di test per visualizzarlo in anteprima e testarlo. Se hai inserito [contenuto personalizzato](personalize.md), puoi verificare come viene visualizzato nel messaggio utilizzando i dati del profilo di test. Inoltre, per rilevare eventuali errori nel contenuto del messaggio o nelle impostazioni di personalizzazione, invia bozze ai profili di test. Per convalidare il contenuto più recente, a ogni modifica deve essere inviata una bozza.

## Anteprima contenuti {#preview-content}

Prima di inviare le bozze, una best practice consiste nel controllare il contenuto del messaggio nella sezione di anteprima della finestra di consegna.

Per visualizzare in anteprima il contenuto del messaggio, segui i passaggi seguenti:

1. Passa alla scheda **Anteprima** della consegna.
1. Fai clic sul pulsante **[!UICONTROL Test personalization]** per selezionare un profilo per compilare i dati di personalizzazione. Puoi scegliere un destinatario specifico nel database, un indirizzo di seed o selezionare un profilo dalla popolazione target, se è già stato definito. Puoi anche controllare il contenuto senza personalizzazione.

   ![Test del menu di personalizzazione nella scheda Anteprima: Destinatario, Un indirizzo di seed, Popolazione target della consegna, Nessuna personalizzazione](assets/test-personalization.png)

1. L’anteprima viene generata in modo da poter controllare il rendering del messaggio. Nell’anteprima del messaggio, gli elementi personalizzati vengono sostituiti dai dati del profilo di test selezionati.

   ![Anteprima e-mail con l&#39;oggetto e l&#39;intestazione personalizzati con il nome del profilo di test selezionato](assets/test-personalization-with-a-recipient.png)

1. Select esegue altri profili di test per visualizzare in anteprima il rendering delle e-mail per ogni variante del messaggio.

## Inviare bozze {#send-proofs}

Per le consegne e-mail, puoi inviare bozze per convalidare il contenuto del messaggio. L’invio di bozze ti consente di controllare il collegamento di rinuncia, la pagina speculare e tutti gli altri collegamenti, convalidare il messaggio, verificare che siano visualizzate le immagini, rilevare eventuali errori, ecc. Puoi anche controllare la progettazione e il rendering su dispositivi diversi.

Una bozza è un messaggio specifico che consente di testare un messaggio prima che venga inviato al pubblico principale. I destinatari della bozza hanno il compito di approvare il messaggio: rendering, contenuto, impostazioni di personalizzazione, configurazione.

### Destinatari bozza {#proofs-recipients}

Il target della bozza può essere definito nel modello di consegna o specifico per una consegna. In entrambi i casi, passare alla schermata di definizione di destinazione dal collegamento **[!UICONTROL To]** e selezionare la scheda **[!UICONTROL Target of the proofs]**.

![Finestra di dialogo di destinazione di Select, Destinazione della scheda bozze, con il menu a discesa Modalità di targeting e il pulsante Aggiungi](assets/target-of-proofs.png)

Il tipo di destinazione della bozza è selezionato dall&#39;elenco a discesa **[!UICONTROL Targeting mode]**.

* Utilizzare l&#39;opzione **[!UICONTROL Definition of a specific proof target]** per selezionare i destinatari nel database come destinazione della bozza.
* Utilizzare l&#39;opzione **[!UICONTROL Substitution of the address]** per immettere gli indirizzi di posta elettronica e utilizzare i dati dei destinatari di destinazione per convalidare il contenuto. Gli indirizzi di sostituzione possono essere immessi manualmente o selezionati dall&#39;elenco a discesa. L&#39;[enumerazione](../config/enumerations.md) associata è **Indirizzo di sostituzione (rcpAddress)**.

  Per impostazione predefinita, la sostituzione viene eseguita in modo casuale, ma è possibile selezionare un destinatario specifico dal target principale tramite l&#39;icona **[!UICONTROL Detail]**.

  ![Sostituzione della modalità indirizzo con l&#39;elenco degli indirizzi bozza, con l&#39;icona Dettaglio utilizzata per selezionare un profilo specifico](assets/target-of-proofs-substitution-details.png){width="800"}

  Scegliere l&#39;opzione **[!UICONTROL Select a profile (must be included in the target)]** e selezionare un destinatario.

  ![Finestra di dialogo del destinatario della bozza autonoma con l&#39;opzione di profilo Select a e un destinatario scelto dall&#39;elenco](assets/target-of-proofs-substitution.png){width="800"}


* Utilizza l&#39;opzione **[!UICONTROL Seed addresses]** per utilizzare gli indirizzi di seed come destinazione della bozza. Questi indirizzi possono essere importati da un file o immessi manualmente.

  >[!NOTE]
  >
  >Gli indirizzi seed non appartengono alla tabella dei destinatari predefinita (nms:recipient), ma vengono creati in una tabella separata. Se estendi la tabella dei destinatari con nuovi dati, devi estendere anche la tabella degli indirizzi di seed con gli stessi dati.

  Ulteriori informazioni sugli indirizzi di seed in [Creare profili di test in Campaign](../audiences/test-profiles.md).

* Utilizzare l&#39;opzione **[!UICONTROL Specific target and Seed addresses]** per combinare indirizzi seed e indirizzi e-mail specifici. Le configurazioni correlate vengono quindi definite in due schede secondarie separate.

### Inviare una bozza {#proofs-send}

Per inviare bozze dei messaggi, effettua le seguenti operazioni:

1. Nella schermata di definizione del messaggio, fare clic sul pulsante **[!UICONTROL Send a proof]**.
1. Dalla finestra **[!UICONTROL Send a proof]**, controlla i destinatari della bozza.
1. Fare clic su **[!UICONTROL Analyze]** per avviare la preparazione dei messaggi di bozza.

   ![Dopo aver fatto clic su Analizza, invia una finestra di bozza con gli indirizzi di sostituzione e il registro di analisi della consegna in esecuzione](assets/send-proof-analyze.png){width="800"}

1. Una volta completata la preparazione della consegna, utilizza **[!UICONTROL Confirm delivery]** per iniziare a inviare messaggi di prova.

Passa alla scheda **[!UICONTROL Audit]** della consegna per verificare la consegna delle copie della bozza.

Si consiglia di inviare le bozze dopo ogni modifica al contenuto del messaggio.

>[!NOTE]
>
>Nella bozza inviata, il collegamento alla pagina speculare non è attivo. Viene attivato solo nei messaggi finali.

### Proprietà bozza {#proofs-properties}

Le proprietà della bozza sono impostate nella scheda **[!UICONTROL Advanced]** della finestra delle proprietà di consegna. Passa al collegamento **[!UICONTROL Proof properties...]** per definire i parametri e l&#39;etichetta delle bozze. Puoi scegliere di mantenere:

* Indirizzi duplicati nella bozza
* Indirizzi Inseriti nell&#39;elenco Bloccati nella bozza
* Indirizzi in quarantena nella bozza

Per impostazione predefinita, i messaggi di bozza sono identificati dalla menzione `Proof #N` nell&#39;oggetto, dove `N` è il numero della bozza. Questo numero viene incrementato con ogni analisi della consegna della bozza. È possibile modificare il prefisso `proof` in base alle esigenze.

![Finestra di dialogo Proprietà bozza dalla scheda Avanzate con opzioni bozza e il campo Prefisso etichetta impostato su Bozza](assets/proof-parameters.png){width="800"}


## Video dimostrativo {#video-proof}

Scopri come inviare e convalidare una bozza per una consegna e-mail.

>[!VIDEO](https://video.tv.adobe.com/v/3447007?captions=ita)
