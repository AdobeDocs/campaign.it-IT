---
title: Creare un nuovo schema in Campaign
description: Scopri come creare un nuovo schema in Campaign
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '557'
ht-degree: 0%
---
# Crea un nuovo schema {#create-new-schema}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aprire il nodo Schemi dati, esaminare uno schema nelle schede Modifica, Anteprima e Documentazione e creare uno schema per una nuova tabella in modo da poter generare la tabella corrispondente aggiornando la struttura del database.

>[!ENDSHADEBOX]

Per modificare, creare e configurare gli schemi, fare clic sul nodo **[!UICONTROL Administration > Configuration > Data schemas]** della console client di Adobe Campaign.

>[!NOTE]
>
>Gli schemi di dati incorporati possono essere eliminati solo da un amministratore della console Adobe Campaign.

![Struttura di Explorer con amministrazione, configurazione e nodo Schemi dati evidenziato.](assets/schema_navtree.png)

La scheda **[!UICONTROL Edit]** mostra il contenuto XML di uno schema:

![Editor schema di Source, scheda Modifica, con i campi Nome ed Etichetta e il contenuto XML dello schema.](assets/schema_edition.png)

>[!NOTE]
>
>Il controllo di modifica &quot;Nome&quot; consente di immettere la chiave dello schema composta dal nome e dallo spazio dei nomi. Gli attributi &quot;name&quot; e &quot;namespace&quot; dell&#39;elemento principale dello schema vengono aggiornati automaticamente nell&#39;area di modifica XML dello schema. Alcuni spazi dei nomi sono solo interni. [Ulteriori informazioni](schemas.md#reserved-namespaces)

La scheda **[!UICONTROL Preview]** genera automaticamente lo schema esteso:

![Editor schema di Source, scheda Anteprima, che mostra l&#39;XML dello schema esteso generato.](assets/schema_edition2.png)

>[!NOTE]
>
>Quando lo schema di origine viene salvato, viene avviata automaticamente la generazione dello schema esteso.

Per controllare la struttura completa di uno schema, è possibile utilizzare la scheda **[!UICONTROL Preview]**. Se lo schema è stato esteso, potrai visualizzarne tutte le estensioni. Come complemento, nella scheda **[!UICONTROL Documentation]** vengono visualizzati tutti gli attributi e gli elementi dello schema e le relative proprietà (Campo SQL, tipo/lunghezza, etichetta, descrizione). La scheda **[!UICONTROL Documentation]** si applica solo agli schemi generati.

## Caso d’uso: creare una tabella di contratti {#example--creating-a-contract-table}

Nell&#39;esempio seguente viene creata una nuova tabella per **contratti** nel database. Questa tabella consente di memorizzare i nomi e i cognomi e gli indirizzi e-mail dei titolari e dei co-titolari per ogni contratto.

A questo scopo, devi creare lo schema della tabella e aggiornare la struttura del database per generare la tabella corrispondente. Di seguito sono elencati i passaggi dettagliati.

1. Modificare il nodo **[!UICONTROL Administration > Configuration > Data schemas]** della struttura Adobe Campaign e fare clic su **[!UICONTROL New]**.
1. Scegliere l&#39;opzione **[!UICONTROL Create a new table in the data template]** e fare clic su **[!UICONTROL Next]**.

   ![Pagina del tipo di schema della procedura guidata dello schema dati con Crea una nuova tabella nel modello dati selezionato.](assets/create_new_schema.png)

1. Specificare un nome per la tabella e uno spazio dei nomi.

   ![Pagina dei parametri dello schema in cui sono stati inseriti il nodo dello spazio dei nomi, i contratti dei nomi, l&#39;etichetta, l&#39;etichetta (singolare) e la descrizione.](assets/create_new_param.png)

   >[!NOTE]
   >
   >Per impostazione predefinita, gli schemi creati dagli utenti vengono memorizzati nello spazio dei nomi &quot;cus&quot;. Per ulteriori informazioni, consulta [Identificazione di uno schema](extend-schema.md).

1. Crea il contenuto della tabella. È consigliabile utilizzare l’assistente dedicato per verificare che non manchino impostazioni. A tale scopo, fare clic sul pulsante **[!UICONTROL Insert]** e scegliere il tipo di impostazione da aggiungere.

   ![Pagina Modifica schema con il menu Inserisci aperto, che mostra i tipi di attributo, ad esempio Stringa e Numero intero.](assets/create_new_content.png)

1. Definire le impostazioni per la tabella dei contratti.

   È consigliabile creare la tabella nel database Cloud aggiungendo l&#39;attributo `dataSource="nms:extAccount:ffda"`. Questo attributo viene aggiunto per impostazione predefinita durante la creazione di una nuova tabella.

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   Aggiungere il tipo di enumerazione dei contratti.

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. Salvare lo schema e fare clic sulla scheda **[!UICONTROL Structure]** per generare la struttura:

   ![Scheda Struttura degli attributi del titolare dell&#39;elenco di schemi dei contratti, del cotitolare, del numero di contratto e della data di sottoscrizione.](assets/configuration_structure.png)

1. Aggiorna la struttura del database per creare la tabella a cui verrà collegato lo schema. Per ulteriori informazioni, consulta [Aggiornare la struttura del database](update-database-structure.md).
