---
title: Gestione dei messaggi transazionali
description: Scopri come gestire i messaggi transazionali con le API.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 00d39438-a232-49f1-ae5e-1e98c73397e3
TQID: 'https://experienceleague.adobe.com/0JDPFM3PDI61vx3CPPveqw5Cta5AujFIngrbbD6V-tY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '784'
ht-degree: 0%
---
# Gestione dei messaggi transazionali {#managing-transactional-messages}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come inviare un evento transazionale con l&#39;API dei messaggi transazionali REST, impostare l&#39;intestazione e il corpo della richiesta e controllare lo stato dell&#39;evento in modo da integrare l&#39;attivazione dell&#39;evento nel tuo sito Web.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Per il momento, la messaggistica transazionale tramite API REST è disponibile per i canali e-mail e SMS. È disponibile solo per gli eventi transazionali (i dati di arricchimento sono disponibili solo tramite payload, in modo simile a come funziona Adobe Campaign V8).

Dopo aver creato e pubblicato un evento transazionale, devi integrarne l’attivazione nel sito web.

Ad esempio, desideri che venga attivato un evento di &quot;abbandono del carrello&quot; ogni volta che uno dei tuoi clienti abbandona il sito web prima di acquistare i prodotti nel carrello. A tal fine, in qualità di sviluppatore web, devi utilizzare l’API per messaggi transazionali REST.

1. Invia una richiesta in base al metodo POST, che attiva l&#39;[invio dell&#39;evento transazionale](#sending-a-transactional-event).
1. La risposta alla richiesta POST contiene una chiave primaria, che consente di inviare una o più richieste tramite una richiesta GET. È quindi possibile ottenere lo stato [evento](#transactional-event-status).

## Invio di un evento transazionale {#sending-a-transactional-event}

L’evento transazionale viene inviato tramite una richiesta POST con la seguente struttura URL:

```http
POST https://mc.adobe.io/<ORGANIZATION>/campaign/<transactionalAPI>/<eventID>
```

* **&lt;ORGANIZZAZIONE>**: ID organizzazione personale. Consulta [Da leggere](must-read.md).

* **&lt;transactionalAPI>**: endpoint API per messaggi transazionali.

  Il nome dell’endpoint API per messaggi transazionali dipende dalla configurazione dell’istanza. Corrisponde al valore &quot;mc&quot; seguito dal tuo ID organizzazione personale. Prendiamo l’esempio dell’azienda Geometrixx, con &quot;geometrixx&quot; come ID organizzazione. In tal caso, la richiesta POST sarebbe la seguente:

  `POST https://mc.adobe.io/geometrixx/campaign/mcgeometrixx/<eventID>`

* **&lt;eventID>**: tipo di evento da inviare. Questo ID viene generato durante la creazione della configurazione dell’evento

### Intestazione della richiesta POST

La richiesta deve contenere un’intestazione &quot;Content-Type: application/json&quot;.

Aggiungere un set di caratteri, ad esempio **utf-8**. Questo valore dipende dall’applicazione REST in uso.

```bash
-X POST \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-H 'Content-Type: application/json;charset=utf-8' \
-H 'Content-Length:79' \
```

### Corpo della richiesta POST

I dati dell’evento sono contenuti nel corpo del POST JSON. La struttura dell’evento dipende dalla sua definizione.

Per gestire l’invio di messaggi transazionali collegati all’evento, è possibile aggiungere al contenuto dell’evento i seguenti parametri facoltativi:

* **scadenza** (facoltativo): dopo questa data, l&#39;invio dell&#39;evento transazionale verrà annullato.
* **pianificato** (facoltativo): a partire da questa data, l&#39;evento transazionale verrà elaborato e il messaggio transazionale verrà inviato.

>[!NOTE]
>
>I valori dei parametri &quot;scadenza&quot; e &quot;programmati&quot; seguono il formato ISO 8601. ISO 8601 specifica l&#39;uso della lettera maiuscola &quot;T&quot; per separare la data e l&#39;ora. Tuttavia, può essere rimosso dall’input o dall’output per migliorarne la leggibilità.

### Parametri del canale di comunicazione

A seconda del canale da utilizzare, il payload deve contenere i parametri seguenti:

* Canale e-mail: &quot;mobilePhone&quot;
* Canale SMS: &quot;email&quot;

Se il payload contiene solo &quot;mobilePhone&quot;, verrà attivato il canale di comunicazione SMS. Se il payload contiene solo &quot;e-mail&quot;, viene attivato il canale di comunicazione e-mail.

L’esempio seguente mostra un payload in cui verrà attivata una comunicazione SMS:

```bash
curl --location 'https://mc.adobe.io/<ORGANIZATION>/campaign/mcAdobe/EVTcartAbandonment' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--header 'Cache-Control: no-cache' \
--header 'X-Api-Key: <API_KEY>' \
--header 'Content-Type: application/json;charset=utf-8' \
--header 'Content-Length: 79' \
--data '
{
  "mobilePhone":"+9999999999",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "ctx":
  {
    "cartAmount": "$ 125",
    "lastProduct": "Leather motorbike jacket",
    "firstName": "Jack"
  }
}'
```

Se il payload include sia &quot;e-mail&quot; che &quot;telefono cellulare&quot;, il metodo di comunicazione predefinito sarà e-mail. Per inviare un SMS quando sono presenti entrambi i campi, è necessario specificarlo esplicitamente nel payload utilizzando il parametro &quot;wwishChannel&quot;.

### Risposta alla richiesta POST

La risposta POST restituisce lo stato dell’evento transazionale al momento della creazione. Per recuperare lo stato corrente (dati evento, stato evento...), utilizza la chiave primaria restituita dalla risposta POST in una richiesta GET:

`GET https://mc.adobe.io/<ORGANIZATION>/campaign/<transactionalAPI>/<eventID>/`

<br/>

***Richiesta di esempio***

richiesta POST per inviare l’evento.

```bash
-X POST https://mc.adobe.io/<ORGANIZATION>/campaign/mcAdobe/EVTcartAbandonment \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-H 'Content-Type: application/json;charset=utf-8' \
-H 'Content-Length:79'

{
  "
  
  
  ":"test@example.com",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "ctx":
  {
    "cartAmount": "$ 125",
    "lastProduct": "Leather motorbike jacket",
    "firstName": "Jack"
  }
}
```

Risposta alla richiesta POST.

```json
{
  "PKey":"<PKEY>",
  "ctx":
  {
    "cartAmount": "",
    "lastProduct": "",
    "firstName": ""
  }
  "email":"",
  "scheduled":"2017-12-01 08:00:00.768Z",
  "expiration":"2017-12-31 08:00:00.768Z",
  "href": "mcAdobe/EVTcartAbandonment/<PKEY>",
  "serverUrl":" https://myserver.com ",
  "status":"pending",
  "type":""
}
```

### Stato degli eventi transazionali {#transactional-event-status}

Nella risposta, il campo &quot;status&quot; ti consente di sapere se l’evento è stato elaborato o meno:

* **in sospeso**: l&#39;evento è in sospeso. L&#39;evento assume questo stato quando è appena stato attivato.
* **elaborazione**: l&#39;evento è in attesa di recapito. Verrà trasformato in un messaggio e il messaggio verrà inviato.
* **sospeso**: il processo dell&#39;evento è in pausa. Non viene più elaborato, ma mantenuto in coda nel database di Adobe Campaign.
* **processed**: l&#39;evento è stato elaborato e il messaggio inviato correttamente.
* **ignorato**: evento ignorato dalla consegna, in genere quando un indirizzo è in quarantena.
* **deliveryFailed**: errore di consegna durante l&#39;elaborazione dell&#39;evento.
* **routingFailed**: la fase di routing non è riuscita. Ciò può verificarsi, ad esempio, quando non è possibile trovare il tipo di evento specificato.
* **tooOld**: l&#39;evento è scaduto prima che potesse essere elaborato. Ciò può verificarsi per vari motivi, ad esempio quando un invio non riesce più volte (il che fa sì che l&#39;evento non sia più aggiornato) o quando il server non è più in grado di elaborare gli eventi dopo l&#39;overload.
