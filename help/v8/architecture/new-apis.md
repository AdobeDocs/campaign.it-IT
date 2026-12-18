---
title: Nuove API di Campaign v8
description: Nuove API di Campaign v8
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 3%
---
# API specifiche per campagne FFDA{#gs-new-api}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare le API xtk.session.ingest e xtk.session.ingestExt in un flusso di lavoro o in una chiamata SOAP per inserire, aggiornare o eliminare dati in modo da poter gestire i dati tra il database locale di Campaign e il database Cloud in una distribuzione Enterprise (FFDA).

>[!ENDSHADEBOX]

Nel contesto di una distribuzione [Enterprise (FFDA)](enterprise-deployment.md), Campaign v8 è dotato di due API specifiche per la gestione dei dati tra il database locale di Campaign e il database Cloud. I prerequisiti per utilizzarli sono quelli di abilitare il meccanismo di staging sullo schema. [Ulteriori informazioni](staging.md)

* API di acquisizione: **xtk.session.ingest**

  Questa API è dedicata solo a Data Insert. [Ulteriori informazioni](#data-insert-api)

* API di aggiornamento/eliminazione dati: **xtk.session.ingestExt**

  Questa API viene utilizzata per aggiornare o eliminare i dati. [Ulteriori informazioni](#data-update-api)

Un flusso di lavoro integrato dedicato sincronizzerà i dati nel database cloud.

## Inserisci dati{#data-insert-api}

L&#39;API **xtk.session.ingest** è dedicata solo a Data Insert. Nessun aggiornamento/eliminazione.

### Inserisci senza riconciliazione{#insert-no-reconciliation}

**In un flusso di lavoro**

Utilizza il seguente codice in un&#39;attività **Codice JavaScript** per inserire dati nel database Cloud senza riconciliazione:

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Una volta eseguito il flusso di lavoro, la tabella di staging viene alimentata come previsto.

**Da una chiamata SOAP**

1. Ottieni il token di autenticazione.
1. Attiva l’API. Il payload è:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. L’UUID viene rimandato nella risposta di SOAP:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Di conseguenza, la tabella di staging viene alimentata come previsto.

![Contenuto della tabella di esempio dello schema di gestione temporanea (gestione temporanea) che elenca quattro record con valori Test Col 1 e Test Col 2](assets/no-reconciliation.png)

### Inserisci con riconciliazione

**In un flusso di lavoro**

Utilizza il seguente codice in un&#39;attività **Codice JavaScript** per inserire dati nel database cloud con la riconciliazione:

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Una volta eseguito il flusso di lavoro, la tabella di staging viene alimentata come previsto.

![Contenuto della tabella di esempio dello schema di gestione temporanea (gestione temporanea) che ora elenca sei record, inclusi ABC12345 e ABDCD321](assets/with-reconciliation.png)


**Da una chiamata SOAP**

1. Ottieni il token di autenticazione.
1. Attiva l’API. Il payload è:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. In questo caso, l’UUID non viene fornito nuovamente alla risposta perché è stato fornito nel payload. La risposta è:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Di conseguenza, la tabella di staging viene alimentata come previsto.

## Aggiornare o eliminare dati{#data-update-api}

L&#39;API **xtk.session.IngestExt** è ottimizzata per l&#39;aggiornamento/eliminazione dei dati. Solo per inserimento, preferisci **xtk.session.ingest**. L&#39;inserimento funziona quando la chiave del record non si trova nella tabella di gestione temporanea.

### Inserisci/aggiorna

**In un flusso di lavoro**

Utilizza il seguente codice in un&#39;attività **Codice JavaScript** per aggiornare i dati nel database cloud:

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Una volta eseguito il flusso di lavoro, la tabella di staging viene aggiornata come previsto.

![Contenuto della tabella di gestione temporanea in cui il record ABC12345 ora mostra testValue A (aggiornato) e testValue B (aggiornato)](assets/updated-data.png)

**Da una chiamata SOAP**

1. Ottieni il token di autenticazione.
1. Attiva l’API. Il payload è:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. La risposta di SOAP è:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Di conseguenza, la tabella di staging viene aggiornata come previsto.

## Gestione iscrizione {#sub-apis}

La gestione degli abbonamenti in Campaign è descritta in [Gestire gli abbonamenti e il loro annullamento in Campaign](../start/subscriptions.md).

L&#39;inserimento dei dati di sottoscrizione e annullamento dell&#39;abbonamento si basa sul [meccanismo di gestione temporanea](staging.md) nel database locale di Campaign. Le informazioni del sottoscrittore vengono temporaneamente memorizzate nelle tabelle intermedie nel database locale e il flusso di lavoro di sincronizzazione invia tali dati dal database locale al database cloud. Di conseguenza, i processi di sottoscrizione e annullamento dell&#39;abbonamento sono **asincroni**. Le richieste di consenso e rinuncia vengono elaborate ogni ora tramite un flusso di lavoro tecnico specifico. [Ulteriori informazioni](replication.md#workflows)


**Argomenti correlati**

* [JSAPI campagna](https://experienceleague.adobe.com/it/tools/campaign-api){target="_blank"}
