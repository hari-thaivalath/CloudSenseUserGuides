## Page 1

# Data Orchestration - User Guide R36 Maintenance Release 1 R36 MR1

User Guide R36 Maintenance Release 1 R36 MR1

*   June 2023

<table>
<thead>
<tr>
<th>File</th>
<th>Modified</th>
</tr>
</thead>
<tbody>
<tr>
<td>&lt;img&gt;CloudSense logo&lt;/img&gt; CloudSense Data Orchestration R36 MR1 User Guide.pdf</td>
<td>Aug 15, 2023 by Jan Hinkelmann</td>
</tr>
</tbody>
</table>

## Contents

### Introduction

### Summary

Data Orchestration is a package that allows users to define mapping from a commercial product catalogue to a technical product catalogue. One commercial product definition can be associated with one or more Product Specifications, which in turn can be used to drive integrations with downstream systems.

### Package Details

#### Minimum Requirements

Before Data Orchestration can be installed, the following packages must be installed at the following minimum versions (higher versions are acceptable):

*   CS Configurator (v1.545)
*   ObjectGraph (v1.36)
*   CloudSense O&S Object Model (v1.43)
*   CloudSense O&S Codebase (v1.27)
*   CloudSense CRM Extensions (v1.7)
*   CloudSense Pricing Model (v1.9)
*   CS Utilities (v1.56)
*   CS Export/Import (v18.409)

**Important:** Licensing for CS Data Orchestration must be aligned with Configurator. This is required starting with version 1.9. Please raise the request with CSP to accomplish the above.

### Data Orchestration for Media Subscriptions

**Data Orchestration Spring '20 supports both Telco and Media Orders and Subscriptions Options Modules**

&lt;page_number&gt;1&lt;/page_number&gt;

---


## Page 2

Spring '20 - Data Orchestration supports both Orders and Subscriptions Telecoms and media versions. The projects using the old csmedm package can use the migration script below to migrate their existing records to the new csedm package.

Please note that this script should be executed after migrating the csmoe records to csoe. Additionally, please refer to the Order Enrichment user guide or Spring '20 release notes for migrating from csmoe to csoe.

```java
/**
 * Migration Script for CSMEDM to CSEDMD
 */

SObjectType specSObjType = Schema.getGlobalDescribe().get('csmedm__Specification__c');
if (specSObjType != null) {
    // csmedm exists

    List<csoe__Non_Commercial_Schema__c> oeNcsList = [
        Select Id, Name
        from csoe__Non_Commercial_Schema__c
    ];

    Map<String, Id> oeNCSNameToIDMap = new Map<String, Id> ();
    for (csoe__Non_Commercial_Schema__c oeNcs : oeNcsList) {
        oeNCSNameToIDMap.put(oeNcs.Name, oeNcs.Id);
    }

    Map<Id, csmoe__Non_Commercial_Schema__c> moeNCSMap = new Map<Id, csmoe__Non_Commercial_Schema__c> ([
        Select Id, Name
        from csmoe__Non_Commercial_Schema__c
    ]);

    // map of csmoe NCS schema Id -> csoe NCS schema Id . This Map will be used NCS Lookups.
    Map<Id, Id> oeNcsIdByMoeNcsId = new Map<Id, Id> ();
    for (Id moeNcsId : moeNCSMap.keySet()) {
        String moeNCSName = (String) moeNCSMap.get(moeNcsId).get('Name');
        if (oeNCSNameToIDMap.containsKey(moeNCSName)) {
            oeNcsIdByMoeNcsId.put(moeNcsId, oeNCSNameToIDMap.get(moeNCSName));
        }
    }

    //get all fields of Specification Object
    Map<String, Schema.SObjectField> fieldMap = specSObjType.
    getDescribe().fields.getMap();
    Set<String> fieldNames = fieldMap.keySet();

    //Query all Specifications
    String specQuery = 'Select ' + string.join(new List<String> (fieldNames), ',')
```
&lt;page_number&gt;2&lt;/page_number&gt;

---


## Page 3

java
+ ' from csmedm__Specification__c';
List<csmedm__Specification__c> mediaSpecList=
(List<csmedm__Specification__c>) Database.query(specQuery);
List<csedm__Specification__c> edmSpecList = new
List<csedm__Specification__c>();

// create csedm__Specification__c from all csmedm Specifications
for (csmedm__Specification__c mediaSpec : mediaSpecList) {
    csedm__Specification__c spec = new csedm__Specification__c();
    spec.Name = mediaSpec.Name;
    spec.csedm__Active__c = mediaSpec.csedm__Active__c;
    spec.csedm__Change_Request_Pending__c = mediaSpec.
    csedm__Change_Request_Pending__c;
    spec.csedm__Code__c = mediaSpec.csedm__Code__c;
    spec.csedm__Current_Version__c = mediaSpec.
    csedm__Current_Version__c;
    spec.csedm__End_Date__c = mediaSpec.csedm__End_Date__c;
    spec.csedm__identifier__c = mediaSpec.csedm__identifier__c;
    spec.csedm__Previous_Specification_Version__c =
    mediaSpec.csedm__Previous_Specification_Version__c;
    spec.csedm__Start_Date__c = mediaSpec.csedm__Start_Date__c;
    spec.csedm__Value__c = mediaSpec.csedm__Value__c;
    spec.csedm__Version__c = mediaSpec.csedm__Version__c;

    if (mediaSpec.csedm__product_definition__c != null) {
        spec.csedm__Source__c = mediaSpec.
        csedm__product_definition__c;
    } else if (mediaSpec.csedm__Non_Commercial_Schema__c !=
    null) {
        if (oeNcsIdByMoeNcsId.containsKey(mediaSpec.
        csedm__Non_Commercial_Schema__c)) {
            spec.csedm__Source__c =
            oeNcsIdByMoeNcsId.get(mediaSpec.
            csedm__Non_Commercial_Schema__c);
        }
    }
    edmSpecList.add(spec);
}

//insert the csedm Specifications
insert edmSpecList;

//Migrate EDM Settings from csmedm to csedm
csmedm__EDM_Settings__c medmSetting =
csmedm__EDM_Settings__c.getInstance(UserInfo.getUserId());
if (medmSetting != null) {
    csedm__EDM_Settings__c edmSetting = new
    csedm__EDM_Settings__c();
    edmSetting.csedm__Additional_Billing_Fields__c =
    medmSetting.csedm__Additional_Billing_Fields__c;
    edmSetting.csedm__Allow_Editing__c = medmSetting.
    csedm__Allow_Editing__c;
```
&lt;page_number&gt;3&lt;/page_number&gt;

---


## Page 4

java
edmSetting.csedm__Disable_MACD_Observer__c =
    medmSetting.csmedm__Disable_MACD_Observer__c;
edmSetting.csedm__No_Triggers__c = medmSetting.
    csmedm__No_Triggers__c;

insert edmSetting;
}
}
```

# Installation and Setup

Data Orchestration uses the JSON specification editor to define mappings from commercial and non-commercial entities in Salesforce and the external technical product catalogue. It has a dependency on the Order Enrichment package to allow users to reference data from non-commercial entities. Additionally, it implements the mapping part of the Scalable Commercial Product Modelling design principle.

## Tab and Layout setup

After the Data Orchestration package is installed, navigate to Setup - Profiles - Tab permission and add the Specification Editor tab to System Administrators. Also, ensure it is added to the appropriate App to allow Product Specification Mappings editing.

The specification display page can be added to Service, Subscription, and Order page layouts. This will show all Specifications created from Specification mappings. In order to change the layout, go to Setup - Objects - Subscription/Service/Order - edit page layout and add the appropriate VF page to a section on the page.

If Specification versioning is required, please create a new Tab for the Specification object. To do that, navigate to Setup - Tabs - create new Tab. Once you've created it, make sure the Change Version button is visible on the layout.

## Custom Settings

Currently, there is one Custom Setting in the Data Orchestration package: csedm__EDM_Settings__c. Custom settings are optional and can be enabled to cater to a specific use case or to enable features. They will be referred to later in the user guide when a specific use case is described.

<table>
  <thead>
    <tr>
      <th>Field Name</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Additional_Billing_API_Name__c</td>
      <td>Text (255)</td>
      <td>Used for mapping additional billing fields from Product Definition to the service line items. Add the API name of the field that needs to be mapped.</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;4&lt;/page_number&gt;

---


## Page 5

<table>
  <tr>
    <td>ng Fiel ds</td>
    <td>Billin g_Fiel ds__c</td>
    <td>5)</td>
    <td>5)</td>
  </tr>
  <tr>
    <td>Allow Edit ing Archive d PD</td>
    <td>csedm_ _Allow_Editi ng_c</td>
    <td>C heck b o x</td>
    <td>If turned on, it will enable editing of archived product definitions in Specification Editor.</td>
  </tr>
  <tr>
    <td>Disable MA CD Observer</td>
    <td>csedm_ _Disab le_MAC_D_Obse rver_c</td>
    <td>C heck b o x</td>
    <td>If turned on, the AdditionalAttributesCloningObserver will populate all the additional attributes to the Cloned PCs in the MAC Basket.</td>
  </tr>
  <tr>
    <td>Disable Order Observer</td>
    <td>csedm_ _disab le_ord er_obs erver_c</td>
    <td>C heck b o x</td>
    <td>If turned on, Data Orchestration will not create JSON specification Attachments for the Product configurations. When using Data Orchestration with Solution Console, it is recommended to turn on this setting, since callouts are not supported in Triggers and Observer will not create JSON Specificaiton attachments for the PCs in the Solution.</td>
  </tr>
  <tr>
    <td>No Trigger s</td>
    <td>csedm_ _No_Tr iggers __c</td>
    <td>C heck b o x</td>
    <td>If turned on, the ProductDefinitionVersionTrigger will be disabled.</td>
  </tr>
  <tr>
    <td>Order Enrich ment Type</td>
    <td>csedm_ _oe_ty pe_c</td>
    <td>T ext (5 )</td>
    <td>This is a mandatory Custom Setting that needs to be configured for the Data Orchestration to work with standalone CSOE or Solution Console Order Enrichment. This setting will determine which Order Enrichment Package extension to use to get the Non Commercial Order Enrichment data for the product configuration for mapping in the JSON Specification. Any of the following values should be provided: csoe, cssdm, csmoe.</td>
  </tr>
</table>

**Migrating to Data Orchestration v1.29 or higher**

To support creating Specifications for Product definitions, Non Commercial Schemas, and JSON Data, we have introduced a new field in the Specification Object named Source__c that will hold the Id of the Product definition,

&lt;page_number&gt;5&lt;/page_number&gt;

---


## Page 6

the Non commercial schema, or the JSON data to which the Specification is Mapped. Hence the Product definition lookup field and the Non Commercial Schema Lookup field are removed from the Specification SObject and Source__c field will be used internally for linking the Specification.

For Migration purposes, we have created a script that will query all Specifications and populate the Source__c field for all Specification Objects.

Script for remapping existing Specifications to the new Source Field:

```java
try {
    List<csedm__Specification__c> specifications =
        (List<csedm__Specification__c>)
        Database.query('select id, name, csedm__product_definition__c,
                        csedm__Non_Commercial_Schema__c, csedm__Source__c
                        from csedm__Specification__c');
    for (csedm__Specification__c spec : specifications) {
        if (spec.csedm__product_definition__c != null) {
            spec.csedm__Source__c = spec.csedm__product_definition__c;
        } else if (spec.csedm__Non_Commercial_Schema__c != null) {
            spec.csedm__Source__c = spec.
                csedm__Non_Commercial_Schema__c;
        }
    }
    update specifications;
} catch (Exception e) {
    system.debug(e.getMessage());
}
```

When a new Specification is created using the UI, the Source Field will be automatically populated. As a result, the above script is no longer required for new Specifications. It should only be used for existing specifications during the migration to the Data Orchestration package v1.29 (or higher).

**Enable Data Orchestration Editor to allow Basket PSM creation**

Please see the Basket Level Product Specification Mapping section to enable Data Orchestration Editor to create Order Specifications by mapping the Product Basket and Opportunity associated with the Order fields.

**Basket Level Product Specification Mapping**

Data Orchestration supports the creation of Order Specifications by mapping the Product Basket and Opportunity fields associated with the Order. On the Basket Order, it generates the BasketSpecification.json payload attachment.

**Enable Data Orchestration Editor to allow Basket PSM creation**

The following two JSONs should be added to the csutil__JSON_Data__c Object to allow the Data Orchestration Specification Editor to map basket and opportunity fields. If a field is not required to be displayed in the Data Orchestration Editor, it should be removed from the corresponding JSONs.

&lt;page_number&gt;6&lt;/page_number&gt;

---


## Page 7

1. List of Basket Fields with the name 'DO-Editor-BasketFields':

```json
{
  "basketFields": [
    "Name",
    "cscfga__Basket_Status__c",
    "cscfga__Opportunity__c",
    "cscfga__Products_Id_Qty_In_Basket__c",
    "cscfga__Products_In_Basket__c",
    "cscfga__Shared_Context_Configuration__c",
    "cscfga__Total_Price__c",
    "cscfga__User_Session__c",
    "cscfga__total_contract_value__c",
    "csbb__Accessibility_Status__c",
    "csbb__Account__c",
    "csbb__Includes_High_Level_Products__c",
    "csbb__Optionals__c",
    "csbb__Synchronised_With_Opportunity__c",
    "csordtelcoa__Account__c",
    "csordtelcoa__Basket_Stage__c",
    "csordtelcoa__Change_Type__c",
    "csordtelcoa__Order_Generation_Batch_Job_Id__c",
    "csordtelcoa__Order_Under_Change__c",
    "csordtelcoa__Previous_Product_Basket__c",
    "csordtelcoa__Process_Inflight_in_Batch__c",
    "csordtelcoa__Process_Order_Generation_In_Batch__c",
    "csordtelcoa__Product_Configuration_Clone_Batch_Job_Id__c",
    "csordtelcoa__Product_Configuration_Clone_In_Batch__c",
    "csordtelcoa__Subscription_To_Be_Added_To__c",
    "csordtelcoa__Subscription_To_Be_Changed__c",
    "csordtelcoa__Synchronised_with_Opportunity__c",
    "cscfga__pricing_status__c",
    "cscfga__charges__c",
    "cscfga__discounts__c",
    "cscfga__validation_message__c",
    "csordtelcoa__in_flight_change_type__c"
  ]
}
```

2. List of Opportunity Fields with the name 'DO-Editor-OpportunityFields':

```json
{
  "opportunityFields": [
    "Name",
    "Description",
    "StageName",
    "Amount"
  ]
}
```

&lt;page_number&gt;7&lt;/page_number&gt;

---


## Page 8

json
"Probability",
"ExpectedRevenue",
"TotalOpportunityQuantity",
"CloseDate",
"Type",
"NextStep",
"LeadSource",
"IsClosed",
"IsWon",
"ForecastCategory",
"ForecastCategoryName",
"CampaignId",
"Pricebook2Id",
"FiscalQuarter",
"FiscalYear",
"Fiscal",
"SyncedQuoteId",
"ContractId",
"HasOpenActivity",
"HasOverdueTask",
"DeliveryInstallationStatus__c",
"TrackingNumber__c",
"OrderNumber__c",
"CurrentGenerators__c",
"MainCompetitors__c",
"cscfga__TrackingNumber__c",
"csordtelcoa__Change_Type__c",
"csordtelcoa__Order_Generation_Batch_Job_Id__c",
"csordtelcoa__Process_Order_Generation_In_Batch__c",
"csordtelcoa__Product_Configuration_Clone_Batch_Job_Id__c",
"csordtelcoa__Product_Configuration_Clone_In_Batch__c",
"csordtelcoa__Subscription_To_Be_Added_To__c",
"csordtelcoa__Subscription_To_Be_Changed__c"
]
}
```

# API for Generating Basket Specification

```java
API_1.generateBasketSpecifications(List<Order> orderIds)
```

This API can be used to generate Basket Specifications at order level when the ObserverOrderJsonGeneration Observer is disabled.

# Solution Management

Spring '20 - Data Orchestration supports both Solution Management as well as standalone Order Enrichment.

&lt;page_number&gt;8&lt;/page_number&gt;

---


## Page 9

# Solution Management Order Enrichment

Data Orchestration supports Order Enrichment mappings in the context of Solution Management. The Observer approach, on the other hand, will not work unless used in batch mode because it requires a callout to Heroku to retrieve the Order Enrichment data.

## Specification Editor UI

Data Orchestration Specification Editor allows creating specification mapping from Solution Management Order Enrichment.

Setup:

*   In EDM Custom Settings
    *   Setup - custom settings - EDM Settings (Manage)
    *   Disable ObserverOrderJSONGeneration by checking Disable Order Observer
    *   Input cssdm in Order Enrichment Type
*   To support creating Specifications for Product definitions, Non Commercial Schemas and JSON Data, we have introduced a new field in the Specification Object named Source_c that will hold the Id of the Product definition, the Non commercial schema, or the JSON data to which the Specification is Mapped. Hence the Product definition lookup field and the Non Commercial Schema Lookup field will be removed in the next release and source field will be used internally for linking the Specification.
*   For Migration purposes, we have created a script that will query all Specifications and populate the Source_c field for all Specification Objects.
*   Script to remap existing Specifications to the new Source Field:

```java
try {
    List<csedm__Specification__c> specifications =
        (List<csedm__Specification__c>)
        Database.query('select id, name, csedm__product_definition__c,
            csedm__Non_Commercial_Schema__c, csedm__Source__c
            from csedm__Specification__c');
    for (csedm__Specification__c spec : specifications) {
        if (spec.csedm__product_definition__c != null) {
            spec.csedm__Source__c = spec.csedm__product_definition__c;
        } else if (spec.csedm__Non_Commercial_Schema__c != null) {
            spec.csedm__Source__c = spec.
                csedm__Non_Commercial_Schema__c;
        }
    }
    update specifications;
} catch (Exception e) {
    system.debug(e.getMessage());
}
```

When a new Specification is created using the UI, the Source Field will be automatically populated. As a result, the above script is no longer required for new Specifications. During the migration to the v1.29 Data Orchestration package, it should only be used for existing specifications.

&lt;page_number&gt;9&lt;/page_number&gt;

---


## Page 10

NOTE: Because the two fields mentioned above are removed from the managed package, this migration script will not work for projects migrating to 1.31 or higher. Data Orchestration v1.29 needs to be installed first, and all Specifications must be migrated to the csedm__Source__c field before upgrading to v1.31 or higher.

## Generating Specification JSON Attachments

Since Observer approach does not work for Solution management, JSON Specification Attachments can be created by calling the API_1.generateSpecifications method by passing the subscription and deliverables Id. Please visit the Apex Documentation chapter to learn more about the API.

## Billing Details

To include Billing Details in the generated attachment set the 'Include Billing Details' checkbox to checked.

## Additional Billing fields

Additional billing fields can be mapped from the Product definition to the service line items as follows:

1. On the service line item object, create a custom Field to which data should be mapped.
    * Setup - Objects - Service Line Item - New
2. Create an Attribute field definition.
    * The attribute must be a line item
    * The same Attribute Definition Name can be used on multiple attributes enabling field and mappings to be reused
3. Create Attribute field - service line item mapping (described in more detail in the Order and Subscriptions user guide).
    * Setup - Custom Settings - Attribute Field Line Item Map (Manage)
        Attribute Field Line Item Map Edit
        Provide values for the fields you created. This data is cached with the application.
        &lt;img&gt;Screenshot of "Edit Attribute Field Line Item Map" page showing "Attribute Field Line Item Map Information" section with columns "Name" and "Line Item Field API Name". Buttons "Save", "Save & New", "Cancel" are visible.&lt;/img&gt;
4. In EDM Custom Settings, add API Name of Field.
    * Setup - custom settings - EDM Settings (Manage)
        EDM Settings Edit
        Provide values for the fields you created. This data is cached with the application.
        &lt;img&gt;Screenshot of "Edit EDM Settings" page showing "EDM Settings Information" section with "Location" dropdown set to "System Administrator", "Additional Billing Fields" checkbox unchecked, "Allow Editing Archived PO" checkbox unchecked, "Disable MACD Observer" checkbox unchecked, "No_Triggers" checkbox unchecked. Buttons "Save", "Cancel" are visible.&lt;/img&gt;
5. Ensure that "Include Billing details" is checked in specification editor.

Additional billing information will be stored in the JSON against the Service Line Item Record.

## Product Specification Editor

The Product Specification Editor is used to create Specification mappings. It allows administrators to map values from configurations into one or more product specifications. It can use constants (static attributes), values referenced from commercial definition, and values referenced from non-commercial configurations. Additionally, both commercial and non-commercial configurations can be mapped into one or more product specifications.

&lt;img&gt;Screenshot of "Product Specification Configuration Cloudsense" icon.&lt;/img&gt;

&lt;page_number&gt;10&lt;/page_number&gt;

---


## Page 11

Product Definition/JSON Entity
Mobile Tariff

+ Create Update Delete Clear

Product Specification Details &lt;img&gt;Info icon&lt;/img&gt;
Name Spec1
Code CODE00001
Description Test Spec
Start Date DD/MM/YYYY
End Date DD/MM/YYYY
☑ Is Active
☑ Include Billing Details

Static Attributes &lt;img&gt;Info icon&lt;/img&gt;
<table>
  <thead>
    <tr>
      <th>Value</th>
      <th>Type</th>
      <th>Target Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>000357</td>
      <td>Integer</td>
      <td>Reference ID</td>
    </tr>
  </tbody>
</table>

+ Add

Metadata &lt;img&gt;Info icon&lt;/img&gt;
<table>
  <thead>
    <tr>
      <th>Value</th>
      <th>Type</th>
      <th>Target Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>C0DE00001</td>
      <td>String</td>
      <td>Spec Code</td>
    </tr>
  </tbody>
</table>

+ Add

Specification
Spec1

Actions
JSON Preview Change Requests

Commercial Attributes &lt;img&gt;Info icon&lt;/img&gt;
<table>
  <thead>
    <tr>
      <th>Attribute Name</th>
      <th>Attribute Type</th>
      <th>Lookup Field</th>
      <th>Target Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tariff</td>
      <td>Lookup</td>
      <td>id</td>
      <td>Tariff</td>
    </tr>
    <tr>
      <td>RC</td>
      <td>Display Value</td>
      <td>N/A</td>
      <td>Recurring Charge</td>
    </tr>
    <tr>
      <td>NRC</td>
      <td>Display Value</td>
      <td>N/A</td>
      <td>Non Recurring Chi</td>
    </tr>
  </tbody>
</table>

+ Add

Non-Commercial Attributes &lt;img&gt;Info icon&lt;/img&gt;
<table>
  <thead>
    <tr>
      <th>Attribute Name</th>
      <th>Target Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Mobile Tariff</td>
      <td>Tariff</td>
    </tr>
    <tr>
      <td>Type</td>
      <td>Type</td>
    </tr>
  </tbody>
</table>

+ Add

Powered by CloudSense

1. Each Specification mapping needs to be associated to a specific Product Definition or Non-Commercial Schema (JSON Order Enrichment). Selecting a different product definition will reload the editor screen and the list of available Specifications.
2. Once a Product Definition is selected, the Specification dropdown will allow the user to select one of the existing Specifications or to create a new one (None).
3. Control buttons
    * Create - will develop a new specification (save the configuration and associate it with a definition). When used while editing an existing configuration, the new clone is saved.
    * Update - used to update an existing Specification
    * Delete - used to delete an existing Specification
    * Clear - clears all configuration and selects None in specification dropdown (reset editor)
4. General section for all specifications
    * Name - the specification record which holds configuration details in Salesforce will inherit the name defined here
    * Code - a critical parameter in each Specification. Product code defined by an external system should be stored here. It is used in API to allow an external system (for example, EPC) to send new specifications (s).
    * Description - the description of a Specification
    * Start / End date - used to define the date range in which Specification is valid
    * Is Active - Activate / Deactivate Specification
    * Include Billing Details - adds billing details to an attached JSON
5. Static Attributes - Constant values
    * Value - the value which will be stored in Specification JSON against Service
    * Type - defines how the output will be formatted (e.g. String or Integer)
    * Target name - the name of the characteristic to which we are mapping a defined value
6. Commercial Attributes - Allow us to map values from commercial product configurations
    * Attribute Name - name of the attribute on the associated configuration
    * Lookup Field - if the attribute is of type Lookup, it allows us to reference fields from an associated lookup record (instead of taking just the Id). This is used to prevent unnecessary proliferation of calculation attributes.
    * Target Name - name of the characteristic to which we are mapping the defined value
7. Metadata - Allows metadata to be mapped (Behaves similarly to Static attributes)
    * Value - the value which will be stored in Specification JSON against Service
    * Type - defines how the output will be formatted (e.g. String or Integer)
    * Target name - the name of the characteristic to which we are mapping a defined value

&lt;page_number&gt;11&lt;/page_number&gt;

---


## Page 12

8. Non Commercial Attributes - Allows us to map values from non-commercial entities that are associated with the selected Product Definition. This section will be hidden from the UI if a Non Commercial Entity is selected for creating specification or if the selected Product definition does not have any Non commercial Schema associated to it.
*   Non Commercial Entity selection - any non commercial entity associated with the selected product definition can be selected.
*   Target Name - name of the characteristic to which we are mapping a defined value. The value will be an array of objects similar to the commercial attributes section
    *   Attribute Name - name of the attribute on the associated configuration. It does not support Lookup attributes. For non-commercial configurations, we recommend creating Calculation attributes to handle values.
    *   Target Name - name of the characteristic to which we are mapping a defined value

9. Actions
*   JSON Preview - opens a modal window to show an example of the generated JSON output for the current specification mapping
&lt;img&gt;JSON Preview Modal Window showing a JSON object with fields like "code", "name", "description", "attributes", "metadata", "startDate", "endDate", "isActive", "includeBilling", "billingDetails", etc.&lt;/img&gt;
*   Change Requests - opens a modal window to manage change requests

## Change Requests

Change requests can be applied through the Specification Editor UI. In order to apply a new change request, click the Change Requests button in Actions.
&lt;img&gt;Change Request Manager Modal Window showing a list of change requests with details like ID, Type, Status, Created Date, and Details.&lt;/img&gt;

&lt;page_number&gt;12&lt;/page_number&gt;

---


## Page 13

&lt;img&gt;Screenshot showing a list of Change Requests with one selected (FSChangeRequest_15/11/2017) and an Attributes dialog open. The Attributes dialog contains a table with columns: NAME, VALUE, TYPE, DESCRIPTION, SECTION, ATTRIBUTE NAME, and LOOKUP FIELD. A dropdown labeled Static Attributes is visible.&lt;/img&gt;

1. List of all Change Requests for this Specification mapping
2. Attributes requested as part of this Change request
    * The section allows the user to select whether it should be directed to to Static Attributes (Constant), Commercial Attributes (Commercial product configuration), or Non Commercial attributes (Non Commercial product configurations).
    * Attribute Name - name of the attribute used to retrieve the value for the requested attribute. It is available for commercial and non commercial attributes only.
    * Lookup Field - only available for commercial attributes which are of Lookup Type
3. Control buttons
    * Save - saves all attributes, updates specification mapping and marks Change Request as Complete. Completed change requests cannot be edited after they have been completed.
    * Reject - rejects the Change Request and marks it as Rejected. Rejected change requests cannot be edited after they have been rejected.

## Change version

The specification version can be changed on the Specification record. In order to generate a new version of Specification, navigate to the Specification tab - open the appropriate Specification, and click the Change Version button. You will be redirected to a page which will allow you to input the new Specification version and save it. This will mark the old Specification as inactive and copy all associations and configuration to the new Specification version.

## Editing Archived Product Definitions

To enable editing of archived product definitions in Specification Editor, Navigate to Setup - Develop - Custom Settings - EDM Settings - click the 'Manage' button - click the 'Edit' button - set 'Allow Editing Archived PD' field to checked - click the 'Save' button.

## Lifecycle Management

Lifecycle is a new Data Orchestration functionality supported with v1.8 release. It allows users to set a date range in which the specification will be valid, or to inactivate particular PSMs.

&lt;page_number&gt;13&lt;/page_number&gt;

---


## Page 14

To set it up, edit the `csedm__Specification__c` object, and populate the `csedm__Start_Date__c` and `csedm__End_Date__c` fields. Once populated, the order generation will check if the date range is valid. If the current date is out of range, the specification will not be added into attachments generated after order creation.

If you want to invalidate the PSM, you can set the Active flag to false. This will help you maintain versions and only use active versions of your PSMs. Each PSM has a version number and a link to the current version. For now, this should be maintained by an administrator but in the future, we will provide an option from the Specification editor UI.

Once you import a new Product Definition, all associated PSMs will be cloned to the new version.

Lifecycle Management is also supported by the Data Orchestration Editor. It allows you to change start date, end data and Active Flag using the UI.

## Conditional PSM decomposition

Certain PSMs can be excluded from being used in the creation of Product Specifications for a specific service /order. To accomplish this, map configuration output to this field: `csedm__CFS_Mapping_List__c` and save the CSV list of PSM names in it. For example, Data, Voice, and SMS could be stored in one configuration, but only Data could be stored in another. It is critical to store it without any spaces.

## Orchestrator Process Support

Data Orchestration provides APIs that can be used to generate Specifications from an Orchestrator Process. APIs are designed in a way to separate callouts and DMLs so that they can be consumed from Orchestrator custom step handlers.

*   API to perform a callout to get Order Enrichment data
    ```java
    API_1.getNonCommercialData(List<Id> subscriptionIds, List<Id> deliverableIds);
    ```
*   API to utilize the callout results and generate specifications
    ```java
    API_1.generateSpecifications(List<Id> subscriptionIds, List<Id> deliverableIds, Boolean regenerateEDMs, String oeData);
    ```

## Sample Orchestrator custom step handler

This is a sample custom step handler that consumes Data Orchestration Orchestrator APIs to generate specifications.
```java
global class DOHandler implements CSPOFA.ExecutionHandler, CSPOFA.Calloutable {
    private String calloutResults;
    public Boolean performCallouts(List<SObject> data) {
        Boolean calloutsPerformed = false;

---


## Page 15

java
List<CSPOFA__Orchestration_Step__c> stepList =
    (List<CSPOFA__Orchestration_Step__c>) data;
List<Id> processIds = new List<Id>();
List<Id> subscriptionIds = new List<Id>();

for (CSPOFA__Orchestration_Step__c step : stepList) {
    processIds.add(step.CSPOFA__Orchestration_Process__c);
}

//Collect the processes linked to the incoming steps
List<CSPOFA__Orchestration_Process__c> processes = [select id,
    csordtelcoa__subscription__c, CSPOFA__process_type__c
from CSPOFA__Orchestration_Process__c
where id in :processIds
];
for (CSPOFA__Orchestration_Process__c p : processes) {
    subscriptionIds.add(p.csordtelcoa__subscription__c);
}

String nonCommercialEntities =
API_1.getNonCommercialData(subscriptionIds, new List<Id>());

this.calloutResults = nonCommercialEntities;
calloutsPerformed = true;
return calloutsPerformed;
}
```

```java
public List<sObject> process(List<sObject> data) {
    List<sObject> result = new List<sObject>();

    List<CSPOFA__Orchestration_Step__c> stepList =
        (List<CSPOFA__Orchestration_Step__c>) data;

    List<Id> processIds = new List<Id>();
    List<Id> subscriptionIds = new List<Id>();

    for (CSPOFA__Orchestration_Step__c step : stepList) {
        processIds.add(step.CSPOFA__Orchestration_Process__c);
    }

    List<CSPOFA__Orchestration_Process__c> processes = [select id,
        csordtelcoa__subscription__c, CSPOFA__process_type__c
        from CSPOFA__Orchestration_Process__c
        where id in :processIds
    ];
    for (CSPOFA__Orchestration_Process__c p : processes) {
        subscriptionIds.add(p.csordtelcoa__subscription__c);
    }
    API_1.generateSpecifications(subscriptionIds,
        new List<Id>(), false, this.calloutResults);
    for (CSPOFA__Orchestration_Step__c step : stepList) {
        step.CSPOFA__Status__c = 'Complete';
    }

---


## Page 16

java
step.CSPOFA__Completed_Date__c = Date.today();
step.CSPOFA__Message__c = 'Custom step succeeded';
result.add(step);
}

return result;
}
}
```

# MACD

## MACD details

Certain values are preserved when a new order is generated as part of MACD. This occurs in two stages:

1.  **MACD basket**
    *   We allow reverse mapping of additional added characteristics into one attribute on commercial configuration in the MACD basket. If this is required, one attribute should be named Additional Attributes (subject to change). It will include all additional attributes for all service specifications from which a commercial configuration is created.
2.  **MACD Subscription/Service generation**
    *   All Instance Id, Status, Start Date, End Date and all Additional Attribute values will be preserved on MACD.

## MACD Delta Visualization

On Subscription and Service, there are two new pages and custom buttons that can be used to visualize delta on MACD.

<table>
<thead>
<tr>
<th colspan="6">SUBSCRIPTION SPECIFICATION DELTA<br>Explore Specification Delta Changes for Subscription: 'Mobile Tariff'</th>
<th>Return To Subscription</th>
</tr>
<tr>
<th>NAME</th>
<th>ORIGINAL ATTRIBUTE VALUE</th>
<th>NEW ATTRIBUTE VALUE</th>
<th>INSTANCE ID</th>
<th>GUID</th>
<th>DELTA STATUS</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="6"><strong>Mobile Tariff</strong></td>
<td></td>
</tr>
<tr>
<td colspan="6"><strong>Spec1</strong></td>
<td></td>
</tr>
<tr>
<td colspan="6"><strong>Changed Attributes</strong></td>
<td></td>
</tr>
<tr>
<td>Tariff</td>
<td>a2N4J000000fxwUAA</td>
<td>a2N4J000000fxwUAA</td>
<td></td>
<td>990d2c3a-9e42-20f7-f256-dbc97b124ffd</td>
<td>Changed</td>
</tr>
<tr>
<td>NRC</td>
<td>80.00</td>
<td>0.00</td>
<td></td>
<td></td>
<td>Changed</td>
</tr>
<tr>
<td>RC</td>
<td>200.00</td>
<td>300.00</td>
<td></td>
<td></td>
<td>Changed</td>
</tr>
<tr>
<td colspan="6"><strong>Changed Billing Details</strong></td>
<td></td>
</tr>
<tr>
<td>a1I4J000000PRc5</td>
<td></td>
<td>0</td>
<td></td>
<td></td>
<td>Added</td>
</tr>
<tr>
<td>a1I4J000000PRc6</td>
<td></td>
<td>300</td>
<td></td>
<td></td>
<td>Added</td>
</tr>
<tr>
<td>a1I4J000000PRc7</td>
<td></td>
<td>0</td>
<td></td>
<td></td>
<td>Added</td>
</tr>
<tr>
<td>a1I4J000000PRc8</td>
<td></td>
<td>0</td>
<td></td>
<td></td>
<td>Added</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="5">Subscription Specification</th>
<th>Powered by CloudSense</th>
</tr>
<tr>
<th>NAME</th>
<th>DESCRIPTION/VALUE</th>
<th>CODE</th>
<th>STATUS</th>
<th>INSTANCE ID</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="5"><strong>Mobile Tariff</strong></td>
</tr>
<tr>
<td colspan="5"><strong>Spec1</strong></td>
</tr>
<tr>
<td>Tariff</td>
<td>a2N4J000000fxwUAA</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>NRC</td>
<td>0.00</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>RC</td>
<td>300.00</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>Test</td>
<td>404</td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

&lt;page_number&gt;16&lt;/page_number&gt;

---


## Page 17

# Apex API

There are several APIs available for interaction with created Specifications or Specification mappings:

## API methods for generating Specifications

1.  **API_1.generateSpecifications (List&lt;Id&gt; subscriptionIds, List&lt;Id&gt; deliverableIds, Boolean regenerateEDMs)**
    - API used to create a specification for the provided list of subscriptions, services within the subscriptionIds and deliverableIds.
    *   This API supports Quantity Decomposition, MACD, and in-flight change scenarios. It is used by the ObserveOrderGeneration Observer to create specifications after close Won.
    *   subscriptionIds - list of subscription Ids
    *   deliverableIds - list of deliverable Ids
    *   regenerateEDMs - Set this true for MACD scenarios, where it will preserve the GUID and additional properties.

2.  **API_1.createNewProductSpecification (inputMap)**
    - Used to create a Specification associated with a Product Definition or Non commercial Schema.

    Input Map:
    ```java
    Map&lt;String, Object&gt; inputMap = new Map&lt;String, Object&gt;();
    inputMap.put('name', 'API Test 1');
    inputMap.put('code', 'API123');
    inputMap.put('definitionName', 'Dark Fibre Contacts');
    Map&lt;String, Object&gt; attObj = new Map&lt;String, Object&gt;();
    List&lt;Object&gt; attList = new List&lt;Object&gt;();
    attObj.put('type', 'string');
    attObj.put('value', '122');
    attObj.put('name', 'api123');
    attList.add(attObj);
    inputMap.put('attributes', attList);
    inputMap.put('metadata', attList);
    String result = API_1.createNewProductSpecification(inputMap);
    ```

3.  **API_1.generateBasketSpecifications (List&lt;Id&gt; orderIds)**
    - Generates BasketSpecifications.json payload for Order by mapping Basket and Opportunity fields associated with the Order.
    *   This API is used by ObserveOrderGeneration Observer to create BasketSpecifications.json after close Won.

4.  **API_1.generateSpecifications (String oeType, List&lt;Id&gt; subscriptionIds, List&lt;Id&gt; deliverableIds, Boolean regenerateEDMs)**
    *   For customers who use both Solution Management and Order Enrichment packages it is now possible to control how to get OE data for specific Subscriptions.
    *   oeType can be CSSDM or CSOE and Data Orchestration will use correct package to get non commercial data.

## API methods for Retrieving Specifications

1.  **API_1.getServiceSpecifications (List&lt;String&gt; serviceIds)**

&lt;page_number&gt;17&lt;/page_number&gt;

---


## Page 18

*   Returns all specifications for a provided list of Service Ids
*   Returns a Map of ServiceId - serialised List<ServiceSpecification>

2.  API_1.getServiceSpecifications(String serviceAttachment) - Identical to API by service Id but does not consume SOQL queries.
    *   serviceAttachment is the body of the ServiceSpecifications attachment located against Service
    *   Returns a serialised List<ServiceSpecification>

3.  API_1.getServiceSpecifications(Attachment serviceAttachment) - Identical to API by serviceAttachment Body.
    *   Returns a service Specifications for the provided Attachment
    *   Returns a serialised List<ServiceSpecification>

4.  API_1.getServiceSpecificationsById(String serviceId) - Used to transform JSON output into serialised apex class (used internally for retrieving and displaying data internally). It can be used while transforming generated specification into a different JSON output.
    *   Returns a serialised List<ServiceSpecification>

5.  API_1.getServiceSpecificationsByIdAndMetadata(String serviceId, Map<String, String> metadataTags)
    *   Returns a subset of Service Specifications which matches the provided metadata tags (has to contain one of the provided metadata tags)

6.  API_1.getServiceSpecificationsByAttachmentAndMetadata(Attachment att, Map<String, String> metadataTags)
    *   Same as 5, but without a SOQL query, since Attachment is already passed.

7.  API_1.getSubscriptionSpecifications(List<String> subscriptionIds)
    *   Returns all specifications for a provided list of Subscription Ids
    *   Returns a Map of ServiceId - serialised List<SubscriptionSpecification>

8.  API_1.getSubscriptionSpecificationsById(String subscriptionId) - Similar to API for services but returns aggregated data for all services within a subscription.
    *   Returns a serialised List<SubscriptionSpecification>

9.  API_1.getSubscriptionSpecificationsByIdAndMetadata(String subscriptionId, Map<String, String> metadataTags)
    *   Returns a subset of Specifications which match provided metadata tags (has to contain one of the provided tags)

10. API_1.getSubscriptionSpecificationsByAttachmentAndMetadata(Attachment att, Map<String, String> metadataTags)
    *   Same as 13. but without a SOQL query

11. API_1.getOrderSpecificationsById(String orderId) - Similar to API for services but returns aggregated data for all Subscriptions associated with a specific order.
    *   Returns a serialised List<OrderSpecification>

12. API_1.getOrderSpecifications(List<String> orderIds)
    *   Returns a list of all specifications for a provided list of orders
    *   Return is grouped as Map<String, String> where each key will be order Id and the value will be serialised order specifications

13. API_1.getOrderSpecificationsByIdAndMetadata(String orderId, Map<String, String> metadataTags)
    *   Same as 9 but for provided order

**API methods for Updating Specifications**

&lt;page_number&gt;18&lt;/page_number&gt;

---


## Page 19

1. API_1.updateServiceSpecificationPropertyById(String serviceId, String identifier, String property, String value) - Updates certain specification properties.
   Specification is identified either through instance id (external id) or generated guid.
   *   id - can be serviceld or deliverableld or subscriptionId
   *   identifier - instance Id or guid
   *   property - supported properties are Status, Instance Id, Start Date, End Date
   *   value - value of property
2. API_1.updateServiceSpecificationProperty(String serviceAttachment, String identifier, String property, String value) - Same as the one above but does not consume SOQL/DML. The input parameter is the service attachment body.

**API Methods for Updating Additional Properties in Specifications**

1. API_1.addCharacteristic(String serviceId, String identifier, Map<String, String> nameValuePairs) - Used to add additional characteristics. It is added to the additionalAttributes JSON property of Specification.
   *   serviceld - Id of the service that has the attachment
   *   identifier - instance id or guid
   *   nameValuePairs - property key, property value to be added to the Specification
2. API_1.addCharacteristic(String serviceAttachment, String identifier, Map<String, String> nameValuePairs) - Used to add additional characteristics. It is added to the additionalAttributes JSON property of Specification.
   *   serviceAttachment - Body of the attachment on which additional Properties to be populated
   *   Works same as 1 but without SOQL query.
3. API_1.addCharacteristic(Attachment attachment, String identifier, Map<String, String> nameValuePairs) - Used to add additional characteristics. It is added to the additionalAttributes JSON property of Specification.
   *   attachment - Attachment object on which additional properties to be populated.
   *   Works same as 1 but without SOQL query.
4. API_1.removeCharacteristic(String serviceId, String identifier, String attName)
   - Removes additionally added characteristic from the additional attributes section (attribute).
   *   serviceld - Id of the service that has the attachment
   *   identifier is GUID or instance Id
   *   attName - name of the attribute to be removed
5. API_1.updateCharacteristic(String serviceId, String identifier, Map<String, String> nameValuePairs) - Used to update the additional characteristic in the additionalAttributes JSON property of Specification.
   *   serviceld - Id of the service that has the attachment
   *   identifier - instance Id or GUID
   *   nameValuePairs - property key, property value to be updated to the Specification

**API Methods for CFS Change Requests**

1. API_1.createCFSChangeRequest(String requestJson) - Generates a new change request.
   Change requests can be automatically applied (into Static attributes) or have to be manually processed in the change request manager UI.
   *   If the autoAdd property is true, it will automatically apply the change
   *   It will add a change request to all Specifications which have the same code
   *   Attributes list contains the name, value, type, and description. Description is used only in case of manual add to allow an external system to specify the use of some characteristics.

&lt;page_number&gt;19&lt;/page_number&gt;

---


## Page 20

* Example change request (should be serialised into a string for API call):

```json
{
    "code": "A123",
    "attributes": [
        {
            "name": "New Characteristic",
            "value": "value",
            "type": "string",
            "description": "description"
        }
    ],
    "autoAdd": "false"
}
```

**API Methods for Orchestrator Process support**

1.  **API_1.getNonCommercialData(List&lt;Id&gt; subscriptionIds, List&lt;Id&gt; deliverableIds)**
    *   Performs a callout to the configured Order Enrichment package to get the Order Enrichment data. Can be used in the performcallouts method of Orchestrator custom step handler.
2.  **API_1.getNonCommercialData(List&lt;Id&gt; subscriptionIds, List&lt;Id&gt; deliverableIds, String oeType)**
    *   oeType can be CSSDM or CSOE and Data Orchestration will use correct package to get non commercial data.
3.  **API_1.generateSpecifications(List&lt;Id&gt; subscriptionIds, List&lt;Id&gt; deliverableIds, Boolean regenerateEDMs, String oeData)**
    *   Utilized the callout results and performs Data Orchestration logic to generate Specifications. By this way we seperate callouts from DMLs.
    *   oeDate - the serialized callout result obtained from the previous API.

**Other API Methods**

1.  **API_1.createServiceSpecificationsDelta(String newServiceId, String oldServiceId)**
    *   Compares the two services and checks the simple and complex attributes and generates delta
2.  **API_1.cloneSpecification(String specificationId, String versionNumber) - Clones the specification, deactivates it and replaces it with a new one.**
    *   specificationId - Id of the specification to be cloned
    *   versionNumber - new version number of the specification

&lt;page_number&gt;20&lt;/page_number&gt;