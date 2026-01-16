## Page 1

# Solution Management - User Guide R36 Maintenance Release 1
## R36 MR1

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
<td>&lt;img&gt;CloudSense logo&lt;/img&gt; CloudSense Solution Management R36 MR1 User Guide.pdf</td>
<td>Aug 15, 2023 by Jan Hinkelman</td>
</tr>
</tbody>
</table>

## Contents

### Introduction

CloudSense Solution Management is a package which offers users the ability to sell Solutions. A simple example of this could be a Point-to-Point network product where the user would configure each site independently and potentially offer some Mobile or Fixed services at each location. In a typical Sales Console driven journey, you would have to add each component into the Basket, configure it and then define relationships within them. In Solution Management, the user can configure all components of a Solution on the same screen without explicitly defining relationships in the product models. All components will be wrapped in one CloudSense Solution and all further changes will ensure that the integrity of the Solution is preserved. This helps us to create a user journey which is fast and consistent, reduce number of clicks and screen changes, allow the reuse of components, and still have the ability to define complex rules between various components of a Solution.

### Installation and Setup

#### Before Installing the CSSM package

#### Prerequisites

The Solution Management package requires the installation of the following packages:

*   Solution Management Object Model
*   Advanced Pricing Integration
*   Utilities
*   Add-On Manager
*   Product and Pricing Data Model
*   Messaging
*   Configurator
*   Orders and Subscriptions Object Model

#### After Installing CSSM

#### Tab setup

&lt;page_number&gt;1&lt;/page_number&gt;

---


## Page 2

* "Solution Definition" and "JSON Data" are the two objects required for defining Solutions. It is recommended that you create tabs in Salesforce for these objects to make the setup process easier.
* To use Solution Designer to create and edit a Solution template, create a new tab that should open the cssmgnt__SolutionDefinitionEditor VF Page.

**NOTE:** After upgrading the Solution Management package from an older version type, component type fields will lack all of the required picklist entries. Please add manually a Custom Component picklist entry to the type field, as well as Custom and Overview picklist entries to the component type field.

## Configurator Service authentication

The CloudSense "Configurator Service" needs to be authenticated for this application to work. Please follow the instructions in the Configurator Service User Guide.

## Custom Settings

The "SM Options" custom setting is used to configure the application's behavior as well as to specify the type of security model used to connect to the Solution Management Service.

<table>
  <thead>
    <tr>
      <th>Field Label</th>
      <th>API Name</th>
      <th>Data Type</th>
      <th>Description</th>
      <th>Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Endpoint</td>
      <td>endpoint_c</td>
      <td>Text</td>
      <td>Configuration Service endpoint</td>
      <td>Provided by Configuration Service setup</td>
    </tr>
    <tr>
      <td>Certificate Name</td>
      <td>certificate_name_c</td>
      <td>Text</td>
      <td>Name of self-signed certificate</td>
      <td>Created during Setup (e.g. ConfigurationService)</td>
    </tr>
    <tr>
      <td>Create Mac Baskets</td>
      <td>create_mac_baskets_c</td>
      <td>Checkbox</td>
      <td>If set to true, it will create a MAC Basket instead of a MAC Opportunity</td>
      <td>false</td>
    </tr>
    <tr>
      <td>Enable logging to Documents</td>
      <td>enable_logging_to_documents_c</td>
      <td>Checkbox</td>
      <td>If enabled, Configurator Service logs will be stored in the Documents tab</td>
      <td>false</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;2&lt;/page_number&gt;

---


## Page 3

<table>
  <tr>
    <td>Save Interval</td>
    <td>save_interval__c</td>
    <td>Number</td>
    <td>It controls how frequently auto-save is performed. The value is in milliseconds.</td>
    <td>60000</td>
  </tr>
  <tr>
    <td>Toaster Interval</td>
    <td>toaster_interval__c</td>
    <td>Number</td>
    <td>Controls how long the alert messages are displayed in the solution console. The value is in milliseconds.</td>
    <td>5000</td>
  </tr>
  <tr>
    <td>Login-Host</td>
    <td>login_host__c</td>
    <td>Text</td>
    <td>Salesforce URL which is used by Configurator Service to authenticate with a particular user</td>
    <td>login.salesforce.com</td>
  </tr>
  <tr>
    <td>Basket Stage API field</td>
    <td>basket_stage_api_field__c</td>
    <td>Text</td>
    <td>Field used to track basket stages</td>
    <td>csordtelcoa__basket_stage__c</td>
  </tr>
  <tr>
    <td>Run change process async</td>
    <td>run_change_process_async__c</td>
    <td>Checkbox</td>
    <td>Set to true if Orders and Subscriptions async processing is used</td>
    <td>false</td>
  </tr>
  <tr>
    <td>Stages Not Allowing Comm Negotiation</td>
    <td>Stages_Not_Allowing_Comm_Negotiation__c</td>
    <td>Text</td>
    <td>Basket stages in which commercial negotiation is not possible</td>
    <td>Closed Won</td>
  </tr>
  <tr>
    <td>Stages Not Allowing Order Enrichment</td>
    <td>Stages_Not_Allowing_Order_Enrichment__c</td>
    <td>Text</td>
    <td>Basket stages in which non-commercial configuration is not possible</td>
    <td>Draft</td>
  </tr>
  <tr>
    <td>Disable Observers</td>
    <td>disable_observers__c</td>
    <td>Checkbox</td>
    <td>Set to true if Solution Console observers should be disabled</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Configs per save</td>
    <td>no_of_configuration_per_save__c</td>
    <td>Number</td>
    <td>Number of configurations Per Save/Submit Solution Call to Solution Management Service</td>
    <td>5</td>
  </tr>
</table>

&lt;page_number&gt;3&lt;/page_number&gt;

---


## Page 4

<table>
  <tr>
    <td>Solutions per save</td>
    <td>no_of_solutions_per_save_call__c</td>
    <td>Number</td>
    <td>Number of solutions Per Save/Submit Solution Call to Solution Management Service</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Dispatcher Service Endpoint</td>
    <td>dispatcher_service_endpoint_c</td>
    <td>Text</td>
    <td>Dispatcher Service Endpoint</td>
    <td>https://cs-messaging-dispatcher-eu-dev.herokuapp.com</td>
  </tr>
  <tr>
    <td>Security Service Authentication Version</td>
    <td>security_service_authentication_version_c</td>
    <td>Number</td>
    <td>Version of Security Service Authentication</td>
    <td>2</td>
  </tr>
  <tr>
    <td>Configurations per delete</td>
    <td>no_of_configuration_per_delete_c</td>
    <td>Number</td>
    <td>Number of configurations Per Delete Call to Solution Management Service</td>
    <td>50</td>
  </tr>
  <tr>
    <td>MACD Configs per Batch</td>
    <td>macd_config_batch_size_c</td>
    <td>Number</td>
    <td>Number of Configuration per Add to MAC/Inflight Basket Call</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Upgrade Solution on MACD</td>
    <td>upgrade_solution_on_MACD_c</td>
    <td>Checkbox</td>
    <td>If set to true, MACD Solution will be upgraded to the latest active solution</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Solution Definitions Last Update</td>
    <td>solution_def_last_update_c</td>
    <td>Text</td>
    <td>This field is automatically updated by the Solution Designer when the templates are updated, causing the cache to expire and Solution Templates to be refreshed from the org.</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Cache expiry limit</td>
    <td>cache_expiry_limit_c</td>
    <td>Number</td>
    <td>Time To Live interval (in milliseconds) after which the UI cached data will be expired and a re-fetch from the remote server will be required to update the cache. Default is 1 week.</td>
    <td>604,800,000</td>
  </tr>
</table>

&lt;page_number&gt;4&lt;/page_number&gt;

---


## Page 5

<table>
  <tr>
    <td>Lock Configurations in Change Basket</td>
    <td>lock_configurations_in_macd_basket_c</td>
    <td>Check box</td>
    <td>When checked, the configurations in the MACD/inflight Basket will remain locked and must be added to the basket using the Add to MAC basket button</td>
    <td>false</td>
  </tr>
  <tr>
    <td>Use Legacy QBS</td>
    <td>use_legacy_qsbs_c</td>
    <td>Check box</td>
    <td>If set to true, legacy QBS functionalities will be enabled, allowing individual subscriptions to be changed from the group.</td>
    <td>false</td>
  </tr>
  <tr>
    <td>Config Pricing Batch Size</td>
    <td>config_pricing_batch_size_c</td>
    <td>Number</td>
    <td>Configures how many configuration IDs will be sent in a batch to fetch their pricing or external charges</td>
    <td>100</td>
  </tr>
  <tr>
    <td>PRE Page Size</td>
    <td>pre_page_size_c</td>
    <td>Number</td>
    <td>Configures the Number of records fetched via Pricing Service GraphQL Endpoint</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Product Catalogue Last Updated</td>
    <td>product_catalogue_last_updated_c</td>
    <td>Text</td>
    <td>Timestamp of the PPDM Data last update. Update this field with a newer timestamp to expire the PPDM cache entries, and fetch new data from Pricing Service.</td>
    <td>1677488660819</td>
  </tr>
  <tr>
    <td>Lock Concurrent Solutions Save</td>
    <td>lock_concurrent_solution_save_c</td>
    <td>Check box</td>
    <td>Setting to lock the basket when same solution is used in two different browsers/tabs</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Disable Triggers</td>
    <td>disable_triggers_c</td>
    <td>Check box</td>
    <td>Setting to disable triggers</td>
    <td>true</td>
  </tr>
</table>

&lt;page_number&gt;5&lt;/page_number&gt;

---


## Page 6

<table>
  <tr>
    <td>Run Upgrade Solution API in Async</td>
    <td>run_upgrade_solution_api_in_async_c</td>
    <td>Checkbox</td>
    <td>Setting to run upgrade solution api in async mode</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Run Oe Delta Generation in Async</td>
    <td>run_oe_delta_generation_in_async_c</td>
    <td>Checkbox</td>
    <td>Setting to run oe delta generation in async mode</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Pricing Service API Version</td>
    <td>pricing_service_api_version_c</td>
    <td>Number</td>
    <td>Pricing Service API Version</td>
    <td>7</td>
  </tr>
</table>

CSSM also makes use of Configurator UX plugins for some actions. To the JSON settings (csutil Json Settings c), add the following:

1. Execute Script for Processing Add-Ons and Related Products.
   a. name = CustomResource/ConfigurationPage/1
   b. value =
      Error rendering macro 'code': Invalid value specified for parameter 'lang'
      {
        "type": "js",
        "path": "cssmngnt__executeScriptDS",
        "timestamp": "72",
        "modelOnly": true
      }

## UI Settings

These are optional UI settings that can be used to specify how the UI should respond to specific actions:

1. On Selecting a Solution on the UI and making it active, the Solution Side Bar collapses by default. This can now be controlled by configuring the below csutil__JSON_Data__c. To do that, create a JSON Data record with the name SM-UI-Options in the JSON Data tab with the below JSON value. If the value is not present, navigate to Object Manager and click JSON data. In the page layouts, add the value to the JSON Data Detail list.
   a. name = SM-UI-Options
   b. value =
      Error rendering macro 'code': Invalid value specified for parameter 'lang'
      {
        "collapseSideBarOnSolutionSetActive" : false
      }
&lt;page_number&gt;6&lt;/page_number&gt;

---


## Page 7

The default value is true if the above setting is not configured.

2. To hide the Save All button, create a JSON Data record with the name SM-UI-Options in the JSON Data tab with the below JSON value.
    a. name = SM-UI-Options
    b. value =
        Error rendering macro 'code': Invalid value specified for parameter 'lang'
        ```
        {
          "showSaveAllButton" : false
        }
        ```

If this JSON data is already created, it is sufficient to add the showSaveAllButton key to the existing record. The default value is true if the above setting is not configured.

3. On selecting a Solution on the UI and making it active, the Deal Management button is visible to the user. The value is false by default. This can be configured in the below csutil__JSON_Data_c.
    a. name= SM-UI-Options
    b. value =
        Error rendering macro 'code': Invalid value specified for parameter 'lang'
        ```
        {
          "showDealManagementButton" : true
        }
        ```

4. On selecting a Solution on the UI and making it active, a set of custom button can be created for the user to perform certain solution specific operations. The custom buttons can be kept in groups(drop down buttons) or as standalone buttons. These custom buttons can be configured in the below csutil__JSON_Data_c.
    a. name= SM-UI-Options
    b. value =
        Error rendering macro 'code': Invalid value specified for parameter 'lang'
        ```
        {
          "basketCustomButtons": [
            {
              "id": "1",
              "label": "custombutton1",
              "type": "redirect"
            },
            {
              "id": "2",
              "label": "custombutton2",
              "type": "action",
              "groupName": "buttongroup1"
            },
            {
              "id": "3",
              "label": "custombutton3",
              "type": "iframe",
              "groupName": "buttongroup2"
            }
          ]
        }
        ```

The group name denotes the button group name. The ones without groupname is considered as stand alone buttons.

&lt;page_number&gt;7&lt;/page_number&gt;

---


## Page 8

5. The user can control whether to render or hide the loading wheel/spinner in the UI for certain operations that happen in the background. The following JSON setting should be added to `csutil__JSON_Data__c`. This setting is applicable only for Angular UI.
    a. name = SM-loadingOverlayOptions
    b. value =
        Error rendering macro 'code': Invalid value specified for parameter 'lang'
        {
        "updateAttribute" : true,
        "updateQuantity" : true,
        "cloneConfiguration" : true,
        "cloneSolution" : true,
        "deleteSolution" : true,
        "saveSolution": true,
        "addConfigsToMACBasket" : true,
        "splitQBSOrderEnrichment" : true
        }

If false, the loading overlay will not be displayed in the UI for that operation. If the above setting is not configured, the default value is true for all operations.

## Dispatcher Service Setup

For various functionalities, Solution Management makes use of the following Heroku Services:

*   Solution Management Service
*   Configurator Service (For processing Configurations and Saving them to SFDC)
*   Orders and Subscriptions Service (For In-memory Change Processes and Migrating legacy Subscriptions)

**NOTE:** Please refer to the Configurator Service user guide for setup.

To authorize an org to use the the above Heroku services, send an org provisioning request email to the CloudSense Security email address. As part of this process, CloudSense Solution Management requires the creation of a self-signed Certificate. To do that please go to Setup -> Certificate and Key Management -> Create Self-Signed Certificate.

Once the certificate has been generated, download it and extract the public key from it. When sending the Authorization email to the CloudSense Security email address, please include this public key. This certificate must be added to the "SM Options" custom setting before it can be used in the CSSM package.

Go to Setup -> Custom Settings -> SM Options -> Manage

*   Certificate Name: Name of the Self-Signed certificate created when provisioning
*   Endpoint: Configurator Service Endpoint
*   Dispatcher Service Endpoint: Dispatcher Service Endpoint to which the above Services is connected

## Pre-Authorizing users

Please install the CS Service Connected App to pre-authorize users (authorized via a link when setting up Configurator Service). Once installed, you can specify which profiles or permission sets are used to pre-authorize Configuration Service.

&lt;page_number&gt;8&lt;/page_number&gt;

---


## Page 9

# Configurator Service Logs

Configurator Service is used by Solution Management Service to execute rules and persist Configurations in the Basket. Because this service is held on Heroku, it is difficult to obtain runtime logs and debug issues. To make things easier, we've enabled storing debug logs in the Documents tab. To enable logging, follow these steps:

*   Go to Setup -> Custom Settings -> SM Options -> Manage, and set Enable logging to documents to true
*   Go to Setup -> Custom Metadata Types -> Click Manage Records in Rest Route. Change the Method Field in Solution_Default Rest Route from 'GET' to '*'

Logs will be stored in the Configurator Assets Folder with the following naming convention: Log_CfgSvc_ConfigurationGUID_SubmitJobID_JobQueueItemID.

&lt;img&gt;Screenshot of Salesforce Documents view showing "Configurator Assets" folder with list of log files.&lt;/img&gt;

**NOTE:** Please note that CFG Service logs should not be enabled on Production orgs.

# Solution Console Overview

The Solution Management UI consists of several components that are outlined below. Additionally, the UI is split into three panes:

*   The left Pane lists all Saved Solutions in the Basket. If no Solution exists, then this section will not be rendered. Clicking on any of the Solutions will make it active and allow editing.
*   The middle Pane or Solution Details Pane list all Solution Components. Each Component of a Solution can be either a single-configuration or multi-configuration Component. The user can also use the previous or next buttons to navigate to all components in a Solution. In addition, the middle Pane provides a card or grid view for displaying Solutions.
*   Once a Solution is submitted and rules are executed in Configurator Service, the Pricing Summary pane on the right will display Configuration prices.

&lt;img&gt;Screenshot of Salesforce Solution Console interface showing "SAVED SOLUTIONS" pane, "Mobile Solution 1" details, and "Pricing Summary" pane.&lt;/img&gt;

1.  The "Back to basket" button can be used to return the user back to the Sales Console (starting point of the journey).
2.  Clicking the "Add New Solution" button will open a modal window and prompt the user to select one of the Solution Templates.
3.  The "Delete Solution Button", shown when hovering over it, deletes the Solutions from Salesforce as well as from the Solution Management Heroku database.

&lt;page_number&gt;9&lt;/page_number&gt;

---


## Page 10

4. The "Copy Solution Button", shown when hovering over it, clones the Solution and its configurations into a new Solution.
5. Selects all configurations for the particular Component.
6. Clicking on the "Clone Configuration" Button will open a modal window where you can enter the number of quantities to clone.
7. The "Delete Configuration Button" deletes the component's configurations.
8. The "Add Configuration Button" adds an empty configuration to the component.
9. Clicking on the "Import Configuration Button" it will prompt the user to upload a CSV file with Configuration details to import.
10. Clicking on the "Order Enrichment Console" it will open a modal window to add/delete/edit Order Enrichment Configurations.
11. "Filter Configurations" allows the user to filter configurations by name.
12. Clicking on "Calculate Totals" it will initiate the submit solution process on Heroku, and submit the configurations to Configurator Service for processing.
13. Clicking on the "Save All" button it will save all configurations.
14. The "Add-Ons" section will show the Add-On Manager for the Configuration and allow to configure Add-Ons.
15. The "Related Products" section allows to Add/Edit/Remove Related Products for the Configurations.
16. "Configuration Kebab Menu" displays a list of action buttons in a dropdown menu.
17. The "Pricing Summary" pane will show Configuration prices once a Solution is submitted and rules are executed in Configurator Service.
18. The "Details pane" for each Configuration which shows all the Attributes that can be configured.

**Add New Solution Modal**

Clicking on Add New Solution (2) will open the following Modal window and present the following options:

&lt;page_number&gt;10&lt;/page_number&gt;

---


## Page 11

# Add New Solution

Select the solution template:

&lt;img&gt;Search solutions box with magnifying glass icon&lt;/img&gt;

1.  Mobile
    Mobile solution enables you to configure multiple mobile services, handsets, add ons and any key professional services you would like to offer.
    &lt;img&gt;Smartphone icon&lt;/img&gt;

2.  Point to Point
    Dedicated, secure connectivity between two locations with fast and flexible performance. Choose from a range of solutions including International Private Line (IPL), Ethernet Private Line (EPL), and EPL Express Solution
    &lt;img&gt;Two location icons connected by a line with a cloud in the middle&lt;/img&gt;

3.  Office 365
    Will allow you to order and configure Office 365 licences for your customers. You can combine the licences with O365 calling and add professional services to have it professionally installed.
    &lt;img&gt;Document icon&lt;/img&gt;

4.  IPVPN
    Allows you to to build and design the customers MPLS network across all sites. You can also configure internet into the IPVPN cloud and manage any professional services you would like to add to each site.
    &lt;img&gt;Antenna icon&lt;/img&gt;

&lt;img&gt;Cancel button&lt;/img&gt; &lt;img&gt;Add button&lt;/img&gt;

1.  Lists all configured Solution Templates. If a Solution Template has a description and image provided those will be presented to the user as shown in the image above.
2.  Search box as a means of finding Solutions.
3.  Once a Solution Template is selected, clicking on the Add button will create a new Solution in the Basket using the selected Solution Template.

## Related Products Section

Related Products are configured in the similar way that root Configurations are defined. Once the "Related Products" Tab (15) is clicked, the following is presented to the user:

&lt;img&gt;Screenshot showing the Related Products section within a solution console interface. The screen displays a list of saved solutions, with "Mobile Solution" highlighted. Underneath, there's a section titled "Mobile Subscription 1" with options to add related products, delete them, and filter configurations. The "Related Products" tab is active, showing a dropdown for Contract Term set to 12 months, and a search bar for Hardware with "Cisco ISR 1101" entered.&lt;/img&gt;

All Related Components linked to the Parent component are displayed, and the user can add/edit/delete Configurations for the related component based on the cardinality configured.

## Add-On Manager

&lt;page_number&gt;11&lt;/page_number&gt;

---


## Page 12

The Add-Ons Tab, as shown in the first image (14) will open the Add-On Manager section. Add-Ons that have already been added will be listed in a pill view.

&lt;img&gt;Screenshot showing the Solution Console with the Add-Ons tab selected, displaying "Mobile Subscription 1" with options to add new, delete, and configure accessories.&lt;/img&gt;

New Add-Ons can be added by clicking the Add New button which opens the full Add-On Manager view.

&lt;img&gt;Screenshot showing the Add-On Manager dialog with a list of accessories and their charges, and buttons to cancel or add to configuration.&lt;/img&gt;

## Configuration Kebab Menu

On clicking, the three-dot menu (16) will display a list of action buttons in a dropdown menu.

&lt;img&gt;Screenshot showing the Related Products section with a kebab menu displaying Clone, Save, Order Enrichment, and Delete options.&lt;/img&gt;

## Configuration Multi-Edit

It is also possible to bulk update an attribute across all configurations. To do that, select the configurations to bulk edit, and click on the attribute input field. The multi-edit modal appears as below, allowing the user to edit it. Toggling apply to all selected configurations will bulk update the attribute on all selected configurations.

&lt;page_number&gt;12&lt;/page_number&gt;

---


## Page 13

&lt;img&gt;Screenshot showing a configurator interface with product definitions and configuration errors.&lt;/img&gt;

# Product Definition setup

Only a few changes to Product Definitions are required for Solution Management. Product Definitions can be used without major changes as long as the Configurator Service can properly evaluate the rules.

For any limitations or additional requirements, please consult the Configurator Service user guide.

## Attribute Setup

Product Definitions should include the following Attributes:

1.  GUID
    *   a. Type = Display Value
    *   b. Data Type = String
    *   c. Name = GUID
2.  SolutionId (only for root product definitions)
    *   a. Type = Display Value
    *   b. Data Type = String
    *   c. Name = SolutionId
3.  isMainComponent (only Main Component Product Definition)
    *   NOTE: This attribute is optional if you are using MACD without a Main Configuration which is supported from 1.190 or higher. For MACD with a Main Configuration, this attribute is mandatory.
    *   a. Type = Checkbox
    *   b. Data Type = Boolean
    *   c. Name = isMainComponent
4.  createPCRs (any definition which requires Product Configuration Request creation)
    *   a. type = Checkbox
    *   b. Data Type = Boolean
    *   c. Name = createPCRs

These attributes are critical for keeping the relationships between Solution Management JSON configurations and actual Product Configurations intact.

&lt;page_number&gt;13&lt;/page_number&gt;

---


## Page 14

NOTE: GUID, SolutionId, createPCRs and isMainComponent Attribute Definitions must be created as Attributes, and not stored as JSON. Please ensure that the store as JSON checkbox is not set for those Attribute Definitions. Additionally, SolutionId should only be on Root Product Definitions.

## Rules and Actions

One execute JSON action should be added to a Rule without any predicates. The code which needs to be evaluated is:

```java
registerHandlers();
```

Please ensure that this Action is set to execute only in UI not in Model as explained in section "Selecting a modification target area" of the Configurator User Guide. Unless the standard configurator UI is used, this action is optional.

## Solution Setup

### Solution Definition Fields

<table>
  <thead>
    <tr>
      <th>Field Label</th>
      <th>API Name</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Solution Definition Name</td>
      <td>name</td>
      <td>Text</td>
      <td>Name of the Solution Definition used in the application when presenting various options to the user</td>
    </tr>
    <tr>
      <td>Label</td>
      <td>label__c</td>
      <td>Text</td>
      <td>Text</td>
    </tr>
    <tr>
      <td>Type</td>
      <td>type__c</td>
      <td>Picklist</td>
      <td>Used for selecting one of the five different types of Solution Definitions</td>
    </tr>
    <tr>
      <td>Component Type</td>
      <td>component_type__c</td>
      <td>Picklist</td>
      <td>Not used in the application. Can be used in rules to define business logic based on component type.</td>
    </tr>
    <tr>
      <td>Product Definition</td>
      <td>product_definition__c</td>
      <td>Lookup (Product Definition)</td>
      <td>Required if a Component needs to have a CPQ Configuration created</td>
    </tr>
    <tr>
      <td>Min</td>
      <td>min__c</td>
      <td>Number</td>
      <td>Defines the minimum number of configurations required for a particular Component</td>
    </tr>
    <tr>
      <td>Max</td>
      <td>max__c</td>
      <td>Number</td>
      <td>Defines the maximum number of configurations required for a particular Component</td>
    </tr>
    <tr>
      <td>Main Component</td>
      <td>main_component__c</td>
      <td>Lookup (Solution Definition)</td>
      <td>Used to associate other Components with the Main Component to define one Solution Template</td>
    </tr>
    <tr>
      <td>Parent Component</td>
      <td>parent_component__c</td>
      <td>Lookup (Solution Definition)</td>
      <td>Used to associate Related or Add-On Components with a Main or a Component Definition.</td>
    </tr>
    <tr>
      <td>Show Add-Ons</td>
      <td>show_add_ons__c</td>
      <td>Checkbox</td>
      <td>If turned on, it will allow the addition of Add-Ons to the Configurations of a Component.</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td>Text</td>
      <td></td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;14&lt;/page_number&gt;

---


## Page 15

<table>
  <tr>
    <td>Related Product Name</td>
    <td>related_product_name__c</td>
    <td></td>
    <td>Required for Add-On and Related Product Definitions to state the CPQ Attribute name (Related Product)</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>description__c</td>
    <td>Text (255)</td>
    <td>Used to add a short description of what this Definition represents. This is presented to the user when making selections.</td>
  </tr>
  <tr>
    <td>Schema</td>
    <td>schema__c</td>
    <td>Lookup (JSON Schema)</td>
    <td>Required for all Definitions. The Schema will be used to build the edit screen of each Configuration.</td>
  </tr>
  <tr>
    <td>Image Url</td>
    <td>image_url__c</td>
    <td>Text</td>
    <td>Used to store the URL of the image which is associated with a particular Definition</td>
  </tr>
  <tr>
    <td>Create PCR</td>
    <td>create_pcr__c</td>
    <td>Checkbox</td>
    <td>Deprecated. Please see the Product Definition setup.</td>
  </tr>
  <tr>
    <td>Sequence</td>
    <td>sequence__c</td>
    <td>Number</td>
    <td>Used for sorting Components and other options in the UI</td>
  </tr>
  <tr>
    <td>Effective Start Date</td>
    <td>effective_start_date__c</td>
    <td>Date</td>
    <td>Date from which the Solution Definition will be active</td>
  </tr>
  <tr>
    <td>Effective End Date</td>
    <td>effective_end_date__c</td>
    <td>Date</td>
    <td>Date till which the Solution Definition will be active</td>
  </tr>
  <tr>
    <td>Current Version</td>
    <td>current_version__c</td>
    <td>Lookup (Solution Definition)</td>
    <td>Current Active version Solution Definition</td>
  </tr>
  <tr>
    <td>Version Number</td>
    <td>version_number__c</td>
    <td>Number</td>
    <td>Indicates the version number</td>
  </tr>
  <tr>
    <td>GUID</td>
    <td>guid__c</td>
    <td>Text (External ID)</td>
    <td>GUID of the Solution Definition, used during export and import.</td>
  </tr>
  <tr>
    <td>Use Pricing Service</td>
    <td>use_pricing_service__c</td>
    <td>Checkbox</td>
    <td>Indicates whether the Solution Definition uses pricing Service to fetch prices for its configurations</td>
  </tr>
  <tr>
    <td>Show offers</td>
    <td>show_offers__c</td>
    <td>Checkbox</td>
    <td>Option that will show pre-made configurations for easier Product Basket creation</td>
  </tr>
</table>

## Main Solution Definition

The Solution Definition which is used to define one Solution Template. It will be presented as one of the Solution options when adding a new Solution to the Basket.

Required fields are:

*   Name - Name of the Solution Template
*   Type - Main
*   Product Definition - Required because the Solution name will be derived from this component and it will be placed into the Basket on any Change Request
*   Min - 1
*   Max - 1
*   Schema - Required to create initial screen
*   Main Component - Needs to be blank
*   Parent Component - Needs to be blank

&lt;page_number&gt;15&lt;/page_number&gt;

---


## Page 16

Optional fields:

*   Sequence - To define the sequence in which Solution Templates will be presented on the screen
*   Image URL - Optional image
*   Description - Optional description
*   Show Add-Ons - If Main Definition has reference to Commercial Product it can be used to present Add-On options
*   Create PCR - Deprecated. Please see the Product Definition setup
*   Component Type - Optional type

&lt;img&gt;Screenshot showing "Solution Definition" with "Mobile Solution" selected. The interface displays sections like "Solution Definition Name", "Type", "Main Component", "Parent Component", "Related Product Name", "Description", "Image Url", "Show Site Products", "Show Offers", "Categories", "Create PCR", "Max", "Min", and "Sequence".&lt;/img&gt;

## Component Solution Definition

A Solution Definition which is used to define an additional Component of a Solution Template. It will be presented as one of the tabs on the Solution Console UI when editing Solution.

Required fields are:

*   Name - Name of the Component
*   Type - Component
*   Schema - Component Schema
*   Main Component - Needs to have the Main Solution Definition selected
*   Parent Component - Needs to be blank

Optional fields:

*   Sequence - To define the sequence of tabs displayed in the UI
*   Show Add-Ons - If the Main Definition has a reference to the Commercial Product, it can be used to present Add-On options
*   Create PCR - Deprecated. Please see the Product Definition setup

&lt;page_number&gt;16&lt;/page_number&gt;

---


## Page 17

*   Component Type - Optional type
*   Min - Any
*   Max - Any number higher than min
*   Product Definition - Required only if Add-Ons or Related Products are associated with this Component Definition.

&lt;img&gt;Screenshot showing Solution Definition "Mobile Subscription" with fields like Solution Definition Name, Type, Main Component, Parent Component, Related Product Name, Description, Image Url, Show Site Products, Show Offers, Categories, Create PCR, Max, Min, Sequence, and Show Add Ons.&lt;/img&gt;

## Related Product Solution Definition

A Solution Definition which is used to define Related Products for any Component of a Solution Template. It will be presented as one of the options in the Add Related Product UI.

Required fields are:

*   Name - Name of the Related Product Component
*   Type - Related Component
*   Schema - Related Product Schema
*   Main Component - Needs to have the Main Solution Definition selected
*   Parent Component - Needs to be linked to a Component (either Main or any Component associated with the Main Component)
*   Product Definition - Product Definition for that Related Product
*   Related Product Name - Name of the Attribute Definition on Root Product Definition (type = Related Product)

Optional fields:

*   Image URL - Optional image
*   Description - Optional description
*   Component Type - Optional type
*   Min - Any
*   Max - Any number higher than min

&lt;page_number&gt;17&lt;/page_number&gt;

---


## Page 18

* Sequence - To define the sequence of Related Product options

&lt;img&gt;Screenshot showing "Solution Definition" with "Related Product" selected under "Details". Fields include:
- Solution Definition Name: Related Product
- Type: Related Component
- Main Component: Mobile Solution
- Parent Component: Mobile Subscription
- Related Product Name: Related Product
- Description (empty)
- Image Url (empty)
- Show Site Products: ☐
- Show Offers: ☐
- Categories (empty)
- Create PCR: ☐
- Max: 10
- Min: 0
On the right side, under "Product Definition", "Hardware" is selected under "Component Type".
&lt;/img&gt;

**Add-On Product Solution Definition**

A Solution Definition which is used to define Add-On Products for any Component of a Solution Template. It will be used in the Add-On Manager part in the background as an association between Add-On choices and Related Products to which those will be added.

(For Add-On setup follow the AOM - Product Definition setup)

Required fields are:

* Name - Name of the Add-On Component
* Type - Add-On Component
* Schema - Add-On Schema (needs only 3 attributes)
* Main Component - Needs to have the Main Solution Definition selected.
* Parent Component - Needs to be linked to a Component (either Main or any Component associated with Main Component)
* Product Definition - Product Definition for that Related Product
* Related Product Name - Name of the Attribute Definition on Root Product Definition (type = Related Product)

&lt;page_number&gt;18&lt;/page_number&gt;

---


## Page 19

&lt;img&gt;castle icon&lt;/img&gt; Solution Definition
# Mobile Subscription Add-On

Solution Definition Name
Mobile Subscription Add-On

Type
Add On Component

Main Component
Mobile Solution

Parent Component
Mobile Subscription

Related Product Name
Mobile Subscription Add-On

Description

ImageUrl

Show Site Products
☐

Show Offers
☐

Categories

Create PCR
☐

Max
9,999

Min
0

Sequence

Show Add Ons

Product Definition
Mobile Subscription Add-On

Component Type

---

## Custom Component Definition

**NOTE:** After the Solution Management package is upgraded from an older version type, component type fields will not have all the required picklist entries. Please add Custom Component picklist entries to the type field and Custom and Overview to component type manually.

A Solution Definition which is used to define additional custom steps of a Component of a Solution Template. It will be presented as one of the tabs in the Solution Console UI when editing a Solution. The Custom Component Tab would be empty by default. The user can build the content for the tab using plugins.

Required fields are:

*   Name - Name of the Component
*   Type - Custom Component
*   Component Type - Custom
*   Schema - Component Schema
*   Main Component - Needs to have Main Solution Definition selected.
*   Parent Component - Needs to be blank

Optional fields:

*   Sequence - to define the sequence of tabs displayed in the UI

Custom Component does not have any other properties. The Solution Designer is used to configure the Component's other settings. Moreover, changes to JSON Data can have a significant impact on the Solution Designer UI. For more information, please see the Solution Designer section.

&lt;page_number&gt;19&lt;/page_number&gt;

---


## Page 20

&lt;img&gt;Icon of a house/building with a red square background&lt;/img&gt;
Solution Definition
**Check Availability**

Solution Definition Name
Check Availability

Type
Custom Component

Main Component

Parent Component

Related Product Name

Description

ImageUrl

Show Site Products
☐

Show Offers
☐

Categories

Create PCR
☐

Max

Min

Sequence
3

Show Add Ons

Product Definition

Component Type
Custom

Order Enrichment Custom Component Definition

Order Enrichment can also be rendered as a component tab.

Required fields are:

*   Name - Name of the Component
*   Type - Custom Component
*   Component Type - Order Enrichment
*   Schema - Component Schema
*   Main Component - Needs to have Main Solution Definition selected.
*   Parent Component - Needs to be blank

Optional fields:

*   Sequence - to define the sequence of tabs displayed in the UI

All other properties do not apply to Order Enrichment Custom Component. Other settings for the Component are set via the JSON schema. Please refer to the JSON schema setup section for more details.

&lt;page_number&gt;20&lt;/page_number&gt;

---


## Page 21

&lt;img&gt;Icon of a house/building with a red square&lt;/img&gt; Solution Definition
# OE Component Tab

Solution Definition Name
OE Component Tab

Type
Custom Component

Main Component
Mobile Solution

Parent Component

Related Product Name

Description

Image Url

Show Site Products
☐

Show Offers
☐

Categories

Create PCR
☐

Max

Min

Sequence

Show Add Ons

Product Definition

Component Type
Order Enrichment

&lt;page_number&gt;21&lt;/page_number&gt;

---


## Page 22

&lt;img&gt;castle icon&lt;/img&gt; Solution Definition
# Overview

Related Details

Solution Definition Name
Overview

Type
Custom Component

Main Component
Mobile Solution

Parent Component

Related Product Name

Description

ImageUrl

Show Site Products
☐

Show Offers
☐

Categories

Create PCR
☐

Max

Min

Sequence

## Multi Product Component Definition

A Solution Definition which is used to define a parent component that has linked other Components which are marked to participate in the Multi Product Component through Solution Definition Associations object. It will be presented as one of the tabs in the Solution Console React UI when editing a Solution.

It will present all Configurations from the other Components in the Active Solution that are marked to participate in the Multi-Product Component.

Required fields are:

*   Name - Name of the Component
*   Type - Multi Product Component
*   Component Type - Optional type
*   Schema - Component Schema
*   Main Component - Needs to have Main Solution Definition selected.
*   Parent Component - Needs to be blank

All other properties do not apply to the Multi Product Component. Other settings for the Component are set via the JSON schema. Please refer to the JSON schema section for more details.

&lt;page_number&gt;22&lt;/page_number&gt;

---


## Page 23

&lt;img&gt;Icon of a house/building&lt;/img&gt;
Solution Definition
# Multi Product Component

Related Details

Solution Definition Name
Multi Product Component

Type
Multi Product Component

Main Component
Mobile Solution

Parent Component

Related Product Name

Description

ImageUrl

Show Site Products
☐

Show Offers
☐

Categories

Create PCR
☐

Max

Min

Sequence

Product Definition

Component Type


# Solution Console Journey

With the addition of Custom Component, the user can now control which Components are shown in which order. Also, the Components can be hidden from the user’s view by setting the visibility to false in the schema.

Apart from controlling the view and sequence of Components, they can also be set as disabled which will render the component but will not allow the user to navigate to the component. All these properties can be controlled using APIs.

## Setting Step/Component Dependency

Each Step/Component can have a dependency on others. A dependency is defined in the schema as a CSV value. This restricts navigation to the Component until all the other Components mentioned in the dependency list are set as valid/complete.
A component is considered complete or valid if it has fulfilled its min/max criteria and has no errors that need to be resolved.

## Solution Summary/Overview

The last step is always set as the summary step. This is a special Custom Component of the Component Type 'Overview'. Even though this is a Custom Component, it cannot be changed. It is used to show the summary of all the Configurations added to Components.

## Step/Component Sequence

The Components sequence can be controlled using the Sequence attribute on the Solutions Definition. The value defined in the JSON schema has a higher priority. The Components are arranged in ascending order from left to right.

&lt;page_number&gt;23&lt;/page_number&gt;

---


## Page 24

# Component navigation and visibility

There are 3 ways to navigate to a Component:

1. Using the next/prev buttons
2. Directly clicking on the Component name in the navigation menu
3. Using APIs.

When navigating using buttons or APIs, it will always navigate to the next Component which is not disabled and is valid. Being disabled and not valid are 2 different states. Being valid depends on the dependent Components and enabled/disabled is set via the Schema and APIs. Being invalid does not set the Component as disabled, however, it will restrict navigation to that Component. Components that are not visible cannot be navigated to.

# JSON Schema Setup

A Schema is required for each Solution Definition. Each Configuration’s attributes and button labels are defined using the Schema.

Schema configuration is separated from CS Configurator to allow the creation of components used to capture entities that do not have commercials against them, such as Connections in a Point-to-Multi-point Network.

NOTE: Solution Management supports indexeddb caching of Solution Templates. The cache invalidation, and therefore refetch from the org, is controlled via Solution Designer. Because of this, it is not recommended to change the JSON schema directly in the csutil__JSON_Data__c record. All the schema and attribute properties mentioned in this section are available in Solution Designer and should be changed only via Solution Designer. Only the Basket Level API Changes are handled through SM-UI-Options, and you can use UI Plugins to extend the UI Capabilities.

# Schema Properties

*   name - Schema name for a particular component. It is returned in API results and can be used to register plugins. This allows the reuse of logic for components sharing the same schema.
*   description - Description for a particular schema. Can be used as additional metadata information returned to the Solution Console
*   buttonLabel - If a Component supports multiple configurations it can be used to override the standard Add Configuration button label
*   buttonOrder - Defines the Order in which the action buttons (Standard & Custom) and Dividers are displayed in the Solution Console UI
*   Attributes - Defines the attribute fields for the configuration
*   buttons - Defines the custom buttons to be displayed in the UI
*   visible (Boolean) - Will hide the component in the Solutions Console UI
*   disabled (Boolean) - Will disable the ability to navigate to the component in the Solutions Console UI
*   sequence (number) - Decides the order in which the step/components are displayed in the Solution Console UI
*   dependency (CSV of other component names) - A component/step can have a dependency on another step /component. If the component has a dependency, and if those steps are not in a valid state, the user will not be allowed to navigate to the step until all the dependent steps have the status complete.
*   hideAdded (Boolean) - Set to true if already added Add-Ons should be hidden from the Add-On Manager Add New Add-On Modal
*   oeTabstoLoad - Comma-delimited Order Enrichment Tab Names to be displayed on the Order Enrichment Custom Component Tab
*   defaultView** ('card' | 'grid') - Defines if the Default View of the Solution Template is Card View or Grid View

&lt;page_number&gt;24&lt;/page_number&gt;

---


## Page 25

*   disableViewSwitching** (Boolean) - Disables the View Switching button on the UI to toggle between Card View or Grid View
*   overrideExtrasView** (Boolean) - This property should be used in Related/Add-On Components to override the Extras Table in the Grid View
*   extraAttributes** - This property should be used in Related/Add-On Components. When overrideExtrasView is true, it will be used to display comma-delimited attributes in the Extras Table.
*   other (Object) - This property should be used for Custom Components and have one property - "templateEntryId" which will be the Id of the div where custom HTML can be inserted.

e.g.
Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "other": {
    "templateEntryId": "custom-component-div"
  }
}
```

** - Applicable only for the React Version of Solution Console UI.

## Custom Button Properties

There are two kinds of buttons: Component buttons and Solution buttons. If a button is added to the Main Component's JSON schema, it will be visible on all Solution Components. If JSON Data is added to a specific component, it will be visible only on that component.

*   type - Defines the type of action that the button will perform. Is defined by choosing one of three supported button types (Action, iFrame and Redirect).
*   label - Button label text defines the label text for the custom button
*   method name - The method that is used for the custom buttons (for more information please see chapter 20.1.3 UI Plugin)
*   id - Id is used to identify the button in the hooks so custom actions can be defined accordingly
*   context (aka displaytype) - Defines which level button logic is executed on - Component - Default Context, if left empty or undefined. The button will be rendered on the component level - Configuration - configuration handler receives the configuration GUID for which logic is executed. It can be of type action and iFrame. This button will be shown in the tooltip for each configuration. - OrderEnrichment - The button will be shown in the Order Enrichment Console for the Component Configurations
*   action - Use this to perform an action on click. The action must be defined in the hook "buttonClickHandler(buttonSettings)" in the UI plugin - iframe - Use this button to open an iFrame inside a modal dialog. The URL for the iFrame must be returned in the "buttonClickHandler" hook. This button exposes an additional hook - "buttonIframeClosed", which is executed after the modal dialog is dismissed. - redirect - Use this to redirect the page. The URL to which the button redirects must be returned in the "buttonClickHandler"

## Ordering Standard and Custom Buttons

The Standard and Custom buttons in the Solution Console UI should be configured in Solution Designer's Schema Editor Form. They can also be reordered and sorted using the schema's buttonOrder Property. The property accepts a comma-separated list of all Buttons in the order they should appear in the user interface. Multiple dividers can be used to group the buttons as needed. Here's an example schema with button placement:

```json
{
  "attributes": [

---


## Page 26

json
],
  "visible": true,
  "sequence": 4,
  "disabled": false,
  "name": "Schema Name",
  "buttonOrder": "ViewSwitching,Copy,Divider,Add,AddToMac,Divider,OE,Import,UpdateQuantity,Divider,Delete,Undelete,Divider,Filter,Divider,3,2,1",
  "buttons": [
    {
      "type": "iframe",
      "displayType": "component",
      "label": "Custom1",
      "id": "1",
      "methodName": "1",
      "context": "Component"
    },
    {
      "type": "redirect",
      "displayType": "component",
      "label": "Custom2",
      "methodName": "2",
      "id": "2",
      "context": "Component"
    },
    {
      "type": "action",
      "displayType": "component",
      "label": "Custom3",
      "methodName": "3",
      "id": "3",
      "context": "Component"
    }
  ]
}
```

# Attribute properties

**NOTE:** Most Solution Template Design properties should be customized in the Solution Designer. It is not recommended to change the JSON schema directly in the `csutil__JSON_Data__c` record.

*   showInUI - defines if the Attribute should be shown in the UI or not
*   required - defines if the Attribute is required or not
*   readOnly - defines if the Attribute is read-only or editable
*   type - defines the Attribute type. Supported types:
    *   String
    *   Decimal
    *   Boolean
    *   Lookup
    *   LookupCalculation
    *   Picklist
    *   Calculation
    *   Date

&lt;page_number&gt;26&lt;/page_number&gt;

---


## Page 27

*   DateTime
*   ComponentLookup
*   CustomAttribute
*   value - default value for an Attribute
*   name - The name of the Attribute API. If the name is the same, it will be mapped to the Configurator Attribute.
*   label - label displayed in the UI
*   lookup - For calculation attributes. It defines which attribute it should reference.
*   displayColumn - Lookup Attributes: defines which field will be used as the display value. / Calculation Attributes: defines which field to store a value in.
*   other - Used to store additional metadata. The intended use case is to hold a CSV list of values there.
*   options - defines a list of picklist values
*   columns- defines which fields to show in the lookup dialog
*   validation - can be used to define a custom Regular Expression to validate user input
*   lookupClass - Used for Lookup attributes. It's the Configurator lookup config.
*   expression - used for Calculation attributes
*   helpText - used to provide more information to the end-user
*   validationErrorMessage - can be used to define custom validation Error messages
*   referencedAttributes - Used with Priceitem attributes to define a comma-delimited list of attributes for Add-On Filtering.
*   solutionOutputMapping - defines the API name of the Solution object field to which the attribute value will be mapped
*   scale** - used by Decimal Attributes to define the Number of Decimal Places
*   timeInterval** - used by DateTime Attributes to define the time interval for time Selection
*   customCSSClasses** - Custom CSS Classes that can be used to Style the attribute in Grid View
*   width** - Width of the attribute column in Grid view
*   minWidth** - minimum Width of the attribute column in Grid View
*   maxWidth** - maximum Width of the attribute column in Grid View
*   impactsPrice (Boolean) - signifies the attribute value is the charge key and should be used in charge key activation scenarios and recalculate prices via pricing service
*   externalCharge (Boolean) - signifies that this attribute is a third-party external charge and needs to be used as such in pricing calculations

** - Applicable only for the React Version of Solution Console UI.

* - Applicable only for attributes in Main Component Schema.

## Attribute Types

### User Input Attributes

*   String
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```
    {
      "showInUI": true,
      "required": false,
      "type": "String",
      "name": "Type",
      "value": "Site"
    }
    ```
*   Number
    Error rendering macro 'code': Invalid value specified for parameter 'lang'

---


## Page 28

json
{
  "required": false,
  "showInUI": true,
  "readOnly": false,
  "name": "Basic One OOC",
  "value": "10",
  "type": "Decimal",
  "scale": "2"
}
```
*   Boolean
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```json
    {
      "showInUI": true,
      "required": false,
      "type": "Boolean",
      "name": "Checkbox"
    }
    ```
*   Lookup
    Lookup attributes will use the Configurator AlookupSearch class to perform a doLookupSearch action and return data provided by that class. Not all parameters will be sent. Only the input map should be used in custom code to constrain the list of available values. Solution Id and Basket Id will be provided in the map to allow easier business logic implementation. When using custom lookups using the customization lookup class, Search filtering in Lookup should be handled in custom code, using the searchTerm value provided along with the input map.
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```json
    {
      "required": false,
      "showInUI": true,
      "readOnly": false,
      "name": "Bandwidth",
      "lookupClass": "BOBandwidthLkpCfg",
      "displayColumn": "Name",
      "listColumns": "Name",
      "type": "Lookup",
      "other": "__PriceltemReference__",
      "referencedAttributes": "BandwidthGroup"
    }
    ```
*   Picklist
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```json
    {
      "showInUI": true,
      "required": true,
      "type": "Picklist",
      "name": "BandwidthGroup",
      "options": [
        {
          "value": "Bronze",
          "label": "Bronze"
        },
        {
          "value": "Silver",
          "label": "Silver"
        },
        {
          "value": "Gold",
          "label": "Gold"
        },
        {
          "value": "Platinum",
          "label": "Platinum"
        }
      ]
    }
    ```

&lt;page_number&gt;28&lt;/page_number&gt;

---


## Page 29

json
{
  "value": "Silver"
},
[
  {
    "value": "Gold",
    "label": "Gold"
  }
]
}
```

*   Date
    Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "showInUI": true,
  "readOnly": false,
  "required": false,
  "type": "Date",
  "name": "Date"
}
```

*   DateTime
    Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "required": false,
  "showInUI": true,
  "readOnly": false,
  "name": "Test Date Time",
  "label": "Test Date Time",
  "type": "DateTime"
}
```

*   Component Lookup
    Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "showInUI": true,
  "required": true,
  "type": "ComponentLookup",
  "name": "sites",
  "lookup": "Site"
}
```

*   Commercial Product Lookup
    Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "required": false,
  "showInUi": true,
  "readOnly": false,
  "name": "CP Lookup",
  "other": "__PriceItemReference__",
  "label": "CP Lookup",
  "displayColumn": "Name",
  "listColumns": "Name, cspmb__price_item_code__c, cspmb__product_definition_name__c",
  "type": "CommercialProductLookup"
}

---


## Page 30

json
{
  "type": "CommercialProductLookup",
  "categoryName": "CS_INT_TEST Apple"
}
```

## Calculation Attributes

*   Lookup Reference Calculation
    Calculation attributes only support references to Lookup attribute values.
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```
    {
      "required": false,
      "showInUI": true,
      "readOnly": true,
      "name": "Bandwidth Account Name",
      "label": "Lookup Reference",
      "displayColumn": "cspmb__Account__r.Name",
      "lookup": "Bandwidth",
      "type": "Calculation",
      "columns": "cspmb__Account__r.Name"
    }
    ```
*   Main component reference Calculation
    Allows referencing Main Component attributes. The notation is {Main Component Schema Name}.{Name of attribute}
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```
    {
      "required": false,
      "showInUI": true,
      "readOnly": true,
      "name": "Main PC Calculation",
      "label": "Main PC Calculation",
      "type": "Calculation",
      "expression": "{Basic One Schema.Contract Term}"
    }
    ```
*   Simple Calculation
    Allows a simple transformation based on other attribute values.
    The "columns" property must contain all the other attribute names which are intended to be used in the expression. The "expression": Attributes names (case sensitive) should be enclosed within '{ }'. These will be replaced with the corresponding values.
    Possible calculations are:
    *   addition - "{Contract Term} + 2 + {No Of Users}"
    *   subtraction - "100 - {Contract Term} + {No Of Users}"
    *   division - "100 / {No Of Users}"
    *   multiplication - "100 * {No Of Users}"
    *   concatenate String- "{Name} {Contact Term}"

    *NOTE*: String expressions cannot contain +-* / characters

&lt;page_number&gt;30&lt;/page_number&gt;

---


## Page 31

json
{
  "showInUI": true,
  "required": false,
  "type": "Calculation",
  "name": "Simple Cal",
  "columns": "Contract Term",
  "expression": "{Contract Term} * 2"
}
```

*   **Dynamic Lookup Calculation**
    This calculation type performs a lookup and sets the value when any dependent attribute is changed.
    "columns" - CSV of attribute names which will trigger the Dynamic lookup
    "displayColumn" - CSV of the property to read the value from in the result object. If more than one property is listed, the calculation value will also be a CSV of the values extracted.

    **NOTE:** The lookup must return only one value. In the case of multiple values, only the first one will be picked.

Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "required": false,
  "showInUI": true,
  "readOnly": false,
  "name": "Bandwidth Description",
  "lookupClass": "BOBandwidthDescrLkpQry",
  "displayColumn": "cspmb__Price_Item_Description_c",
  "type": "LookupCalculation",
  "helpText": "Lookup Calculation Example",
  "columns": "Bandwidth"
}
```

**Custom Attribute**

An attribute with a custom view can be created by adding an attribute with the 'CustomAttribute' type to the schema.

Attribute example:
Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "showInUI": true,
  "type": "CustomAttribute",
  "name": "Custom Attribute",
  "label": "Custom Attribute"
}
```

An attribute will display the 'Edit' button on the screen, and clicking on it will open the modal window with a custom UI.

To create a custom UI and a custom behaviour for the attribute, the plugin mechanism is provided.

&lt;page_number&gt;31&lt;/page_number&gt;

---


## Page 32

The user can provide the following plugins:

*   onCustomAttributeFormat - will be executed when the custom attribute is rendered. Custom HTML should be returned so that the attribute can be formatted. If an empty value is returned, an Edit button will be displayed without any custom formatting by default.

```javascript
Plugin.onCustomAttributeFormat = function() {
    return Promise.resolve('<button class="red-button">Custom formatter</button>');
}
```

*   onCustomAttributeEdit - will be executed after opening the modal window so the user can draw the UI using JS. Custom UI should be returned, otherwise, the modal window will be empty.

```javascript
Plugin.onCustomAttributeEdit = function(componentName, configurationGuid, attributeName) {

    if (attributeName === 'calendar') {
        return '<div id="calendar"></div>';
    }

    return Promise.resolve(false);
}
```

*   onCustomAttributeClose - will be executed before closing the modal window. To close the UI, the plugin needs to return Promise.resolve(true) or any other data. Returning Promise.resolve(false) will cause the UI to stay open.

```javascript
Plugin.onCustomAttributeClose = function(componentName, configurationGuid, attributeName) {

    return Promise.resolve(true);
};
```

It is expected that a custom UI will handle calling Solution Management APIs on any input changes or other logic.

**Required Attributes**

Each Schema requires the following attributes:

1.  GUID - will store the technical Id generated by the Solution Management code.
    *   name = GUID
    *   type = String
2.  SolutionId - will be populated in code
    *   name = SolutionId
    *   type = String

&lt;page_number&gt;32&lt;/page_number&gt;

---


## Page 33

# Special attributes

Additionally, several keywords are used in the "other" property.

1.  **__PriceItemReference__** - Reference to Commercial Product. Used in all functionalities related to Add-On Manager.
2.  **__ProductCode__** - Stores the selected Commercial product code. Used in pricing calculations using pricing service.
3.  **__AddOnReference__** - Reference to Add-On record. It is required to have one attribute in the Add-On schema which has this in other properties.
4.  **__AddOnGenerator__** - Reference to Add-On Association record. It is required to have one attribute in the Add-On schema which has this in the other property.
5.  **__AOM_Quantity__** - Used to define the Quantity of Add-Ons. If the quantity of Add-Ons should be modified in the UI, it is required to have one attribute in the Add-On schema which has this in the other property.
6.  **__ConfigName__** - The value of an attribute with this keyword will be used to set the Configuration Name in the UI.
7.  **__SOFT_DELETE__** - Used to Soft Delete configurations on MACD/Inflight Baskets. All soft deletion functionalities in the UI work using this attribute.

**NOTE:** If you are using Solution Management, the attribute within the Product Definition must contain both **__SoftDelete__** and **__SOFT_DELETE__**. Furthermore, the Add-On Component within Solution Management must contain a Soft Delete Component within the Schema; this must be Type: User Input, Name: Soft Delete, Data type: Boolean and Other: **__SOFT_DELETE__**

1.  **__ContractTerm__** - The value of an attribute with this keyword will be used to set the contract term for the Configuration.

# Custom Component Schema

Custom Component Schema does not need attributes. Even if one was provided they would not be rendered. The component must be set up using plugins and custom scripts. The entry into the HTML dom is defined in the other attribute which has a property "templateEntryId". This value is set as the DIV's Id which can be used to access the HTML dom and build the tab.

```json
{
    "name": "Custom Component Name",
    "description": "A custom step example",
    "sequence": "4",
    "visible": "true",
    "disabled": "true",
    "dependency": "",
    "other": {
        "templateEntryId": "custom-component-div"
    }
}
```

# Order Enrichment Component Schema

Order Enrichment can also be rendered as a component tab. The schema does not require any attributes. Optionally, the Order Enrichment Tabs displayed in the component tab can also be customized by configuring the

&lt;page_number&gt;33&lt;/page_number&gt;

---


## Page 34

comma-delimited list of Order Enrichment Tabs in the oeTabsToLoad property of the schema. If left empty, it will display all the valid Order Enrichment Tabs, similar to the Order Enrichment Console Modal.

**NOTE:** This oeTabsToLoad property on Order Enrichment Component is different from the oeTabsToLoad property on the configuration object, as the latter is used the control the tab visibility per configuration.

Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "visible": true,
  "disabled": false,
  "name": "OE Component",
  "oeTabstoLoad": "OETab1, OETab2, OETab3"
}
```

# Solution Designer

Solution Designer will be used to manage Solution Templates and their associated UI Schema. It will inherit information from Product Definitions where possible. To use Solution Designer, create a new tab which should open the cssmgnt__SolutionDefinitionEditor VF Page.

On opening Designer, it will display the following landing page where the user can create Solution Templates and Order Enrichment templates.

&lt;img&gt;Solution Designer Interface with Main Solutions Components and Order Enrichments panes, showing buttons like Clear SM Cache, Clear PS Cache, Import from JSON, and CloudSense logo.&lt;/img&gt;

1. The Left pane lists all Solution Templates available in the Org. The sequence of templates can be changed by dragging and dropping them inside a table.
2. The Right Pane lists all the Product Definitions available in the Org. It is used to Create Order Enrichment associations to the Product Definitions.
3. Clicking on the actions Dropdown for Solution Components presents the following options:

&lt;page_number&gt;34&lt;/page_number&gt;

---


## Page 35

&lt;img&gt;Screenshot showing a dropdown menu with options: Edit, Delete, Create New Version, Export to JSON.&lt;/img&gt;

*   **Edit:** Clicking on it will open the Template Editing Page described in the below sections
*   **Delete:** Deletes the Solution Definitions and their associated schema from the SFDC Org
*   **Create New Version:** Will create a new version of the Solution Template and archive the old template
*   **Export to JSON:** This can be used to export the whole Template information as a JSON

1.  Clicking on the actions Dropdown for the Order Enrichment Pane presents the following options

&lt;img&gt;Screenshot showing a dropdown menu with options: Edit Order Enrichments, Export to JSON.&lt;/img&gt;

*   **Edit Order Enrichments:** Clicking on it will open the Order Enrichment Association Editing Page
*   **Export to JSON:** Can be used to export all order Enrichment associated to the Product Definition as a JSON

1.  The Create New Solution Template Button can be used to create a new Solution Template from scratch
2.  Clear Solution Management Cache
3.  Clear Pricing Service Cache
4.  The Import from JSON button can be used to import new Solution Templates or Order Enrichments from a JSON file

## Exporting and Importing Solution Templates

The Solution Template can be exported as a JSON file by clicking the action menu on the Solution template and selecting 'Export To JSON'. The name of the downloaded JSON file will be the Main Solution Definition's Name.

The Import from JSON button (6) can be used to import Solution Templates. Clicking on it will prompt the user to select the exported JSON file. After selecting a file, the user will be able to see all Solution Definitions and select the option to replace duplicates. Checking the replace duplicate option will archive the old template and import the template as a new version. Importing without replacing the duplicate will create a new Solution Template without touching the existing ones.

&lt;page_number&gt;35&lt;/page_number&gt;

---


## Page 36

# Import Template/OE

[Upload Files] Basic (15).json

Replace Duplicate [Switch]

Solution Name

Basic [⚠️ Product Definition not found]

Basic Two

Basic Three

Overview Basic [⚠️ Product Definition not found]

Basic Four

Basic One

Basic Three RP

Basic Five

OE Component Tab [⚠️ Product Definition not found]

OE 2 [⚠️ Product Definition not found]

Generic

[Close] [Import]

## Exporting and Importing Order Enrichments

Order Enrichments can also be exported as a JSON file by clicking the action menu on the Product definition and selecting 'Export To JSON'. The name of the downloaded JSON file will be ProductDefinitionName_OE.json.

Importing Order Enrichments is similar to importing Templates. The same Import from JSON button (6) will be used. After selecting the file, it will display all the Order Enrichment associations that will be imported to the Org.

&lt;page_number&gt;36&lt;/page_number&gt;

---


## Page 37

&lt;img&gt;Screenshot showing the "Import Template/OE" dialog box with options to upload files, toggle "Replace Duplicate", and select OE Basic Two or OE Basic One. Buttons for "Close" and "Import" are visible at the bottom.&lt;/img&gt;

**Solution Template Editor**

Clicking the Edit option on a Solution template's actions menu (3) will display the following edit screen. The top bar shows components that are marked as visible by the right sequence. They represent tabs that will be shown in Solution Console. Initially, Edit Components View is open but it can be switched by clicking on Edit Journey View. The left side of the panel lists all the components in this solution, their type, and schema.

&lt;page_number&gt;37&lt;/page_number&gt;

---


## Page 38

&lt;img&gt;Left arrow icon&lt;/img&gt; Edit Solution Template for - Main Component

Export to JSON Create New Version Save Template

Main Component Multi Product Component 1

Edit Components View Edit Journey View

&lt;img&gt;Blue circle with plus sign icon&lt;/img&gt; Add Component

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Schema</th>
</tr>
</thead>
<tbody>
<tr>
<td>Main Component</td>
<td>Main</td>
<td>Basic Main Schema</td>
</tr>
<tr>
<td>Component 1</td>
<td>Component</td>
<td>Basic Two Schema</td>
</tr>
<tr>
<td>Generic</td>
<td>Add On Component</td>
<td>Generic</td>
</tr>
<tr>
<td>Multi Product Component 1</td>
<td>Multi Product Component</td>
<td>MPC Schema</td>
</tr>
<tr>
<td>Component 2</td>
<td>Component</td>
<td>Basic Three Schema</td>
</tr>
</tbody>
</table>

* Main Solution Component Name
Main Component &lt;img&gt;Info icon&lt;/img&gt;

Label
Address

Component Type
Select Component Type

Product Definition
QBS Basic Main &lt;img&gt;Dropdown arrow icon&lt;/img&gt;

* Schema
Basic Main Schema &lt;img&gt;Close icon&lt;/img&gt; &lt;img&gt;Dropdown arrow icon&lt;/img&gt; Edit schema

Image URL
Paste URL

Description
Enter Description

Show Add-ons ☑
Hide added Add-ons ☐
Show Related Products ☐
Show Offers ☐
Use Pricing Service ☐

Start Date
dd / mm / yyyy --:--

End Date
dd / mm / yyyy --:-- &lt;img&gt;Calendar icon&lt;/img&gt;

From this screen it is possible to add new components, edit particular components, export a template to a JSON file, create a new template version, select a UI Schema, create a new UI Schema, and/or delete items. All the fields in a component are mapped to the Solution Definition Fields. Please check the Solution Definition Setup section to learn more about each field.

Clicking on Add-On Component will open a view for editing Add-Ons. Clicking on the Show Related Component button or exact Related Component will open a view for editing and adding Related Components.

&lt;page_number&gt;38&lt;/page_number&gt;

---


## Page 39

&lt;img&gt;Screenshot showing the "Edit Solution Template for - Main Component" interface with navigation, component list, schema editor, and related product section.&lt;/img&gt;

# Schema Editor

Clicking on Edit schema for a component will open the Schema editor which allows to:

*   Add/Edit/Delete attributes. It also displays Attributes linked to the Product Definition. Users can drag and drop the required attributes to the right pane and configure their properties
*   Add/Edit/Delete Custom buttons. Users can drag and drop the required custom button type to the right pane and configure their properties
*   Define Standard Button visibility
*   Order Standard and Custom Buttons in the UI
*   Configure other schema properties

Please refer to the JSON Schema Setup section in this document to learn more about all schema properties and their uses.

&lt;page_number&gt;39&lt;/page_number&gt;

---


## Page 40

X Edit Schema for - Component 2 Save Schema

**General**
Disabled
Standard buttons visibility
Custom CSS Classes
Enter Custom CSS Classes
Schema name
Basic Three Schema
Add New Product Button Label
Enter Custom Label
Default View
card
Disable View Switching

**Buttons**
Custom Action Button

**Attributes**
<table>
<thead>
<tr>
<th>Attribute Type</th>
<th>Label</th>
<th>Required</th>
<th>Show In UI</th>
</tr>
</thead>
<tbody>
<tr>
<td>&lt;img&gt;arrow icon with 1&lt;/img&gt; User Input</td>
<td>Basic Three RC</td>
<td>☑</td>
<td>☑</td>
</tr>
<tr>
<td>&lt;img&gt;arrow icon with 2&lt;/img&gt; User Input</td>
<td>Basic Three OOC</td>
<td>☑</td>
<td>☑</td>
</tr>
<tr>
<td>&lt;img&gt;arrow icon with 5&lt;/img&gt; Date</td>
<td>Date</td>
<td>☑</td>
<td>☑</td>
</tr>
<tr>
<td>&lt;img&gt;arrow icon with 6&lt;/img&gt; Calculation</td>
<td>BMS Contract Term</td>
<td>☑</td>
<td>☑</td>
</tr>
<tr>
<td>&lt;img&gt;arrow icon with 7&lt;/img&gt; Calculation</td>
<td>BMS Contract Term Period</td>
<td>☑</td>
<td>☑</td>
</tr>
<tr>
<td>&lt;img&gt;arrow icon with 8&lt;/img&gt; User Input</td>
<td>isSoftDeleted</td>
<td>☑</td>
<td>☑</td>
</tr>
</tbody>
</table>

# Adding Custom Buttons to Schema

Expanding the Buttons section in the left pane will display all the supported custom button types in Solution Management. Users can drag and drop the required button type to the right pane under Button sections. Once a button is dropped to the right pane, a modal window appears allowing the user to configure all properties for the custom button. Please refer to the custom button properties section under JSON Schema Setup to learn more about each property.

&lt;img&gt;Screenshot showing a modal window titled "Adding Button To Schema" with fields for "Button label text", "Method name", "Id", and "Context". There are "Close" and "Add to schema" buttons at the bottom.&lt;/img&gt;

&lt;page_number&gt;40&lt;/page_number&gt;

---


## Page 41

# Adding Attributes to Schema

Expanding the Components section in the left pane will display all attributes from Product Definition and the available attribute types. Users can drag and drop attributes to the right pane under the Attributes section. Once the attribute is dropped onto the right pane, a modal window appears allowing the user to configure all properties for the attributes. Please refer to the attribute properties section under JSON Schema Setup to learn more about each property.

&lt;page_number&gt;41&lt;/page_number&gt;

---


## Page 42

# Adding User Input Attribute To Schema

Required
Show In UI
Read Only

\* Name
This value cannot be empty! Name has to be unique.

Label
Value
Data type
String
Regular Expression
Validation Error Message
Width
Min Width
Max Width

Close Add to schema

Journey View Editor
&lt;page_number&gt;42&lt;/page_number&gt;

---


## Page 43

This view allows setting up the visibility and sequence of the components using the drag and drop functionality. A list of all components is located on the left side panel. To change the visibility of a Component, the Component should either be dragged to the Visible Components area or removed from that area by clicking on the Remove button.

&lt;img&gt;Screenshot showing the Edit Solution Template interface with two panels: "Components" on the left listing Main Component, Component 1, Multi Product Component 1, and Component 2 with their types and schemas, and "Visible Components" on the right listing Main Component and Multi Product Component 1 with their sequences (1 and 2) and types.&lt;/img&gt;

Changing the sequence can be either done by drag and drop, or by clicking on the sequence number and entering a custom number.

&lt;img&gt;Screenshot showing the "Visible Components" section with a dropdown menu for changing the sequence of Component 1 from 15 to 2.&lt;/img&gt;

## Order Enrichment Template Editor

Clicking the Edit Order Enrichments option on a Product Definition actions menu (4) will display the Order Enrichment Editor. It allows the user to create Non commercial associations (cssdm__Non_Commercial_Schema__c) and associate Order Enrichment schemas (csutil__JSON_Data__c) to them. Clicking on Edit schema will open the Schema Editor similar to the one described above. All attributes and custom buttons can be dragged and dropped similar to Solution Component Schema Editor.

&lt;page_number&gt;43&lt;/page_number&gt;

---


## Page 44

Creating Non Commercial Product Associations
Save Template

Test second Tab OE OE Basic One Assoc + Add Component

* Association Name
OE Basic One Assoc

Match Configuration Quantity
☑

* Schema
OE Basic One
X ▼ Edit schema

Min
1

Max
2000

Sequence

Delete


# Translations

Solution Management now uses the Salesforce Translation workbench / Custom Label override feature to translate elements in the UI.

The following Solution template components can now use custom labels and their overrides/translations:

*   Component name - put the label reference in the label field of the Solution Definition record
*   Order Enrichment Tab Name - put the label reference in the label field of the Non Commercial Association record
*   Add new Product Button label - put the label reference in the buttonLabel property in the schema
*   Custom Button name - put the label reference in the label property in the custom button object in the schema
*   Attribute name - put the label reference in the label property in the attribute object in the schema
*   Attribute helpText - put the label reference in the helpText property in the attribute object in the schema
*   Picklist Labels - put the label reference in the label property in the picklist options in the schema

NOTE: The above label references can also be configured using Solution Designer

To use a label on any of these components, use the following syntax: `<# label_api_name #>`. The label API name is case sensitive. If a label belongs to a package, prepend the package prefix to the label API name.

In order for the labels to be used, they must first be compiled. Solution Management leverages the capabilities introduced into Configurator to compile all custom labels into a translation file based on the user locale. Solution Management will automatically load the compiled labels in the UI if there is a compiled translation file available for the user locale.

All other static texts in the UI are loaded via custom labels from the package and can be translated using the Translation workbench and overriding the custom label value with a translated value.

&lt;page_number&gt;44&lt;/page_number&gt;

---


## Page 45

# Order Enrichment

Solution Console supports editing and adding Order Enrichment rows for each Configuration that supports it. On Calculate totals, all Order Enrichment Configurations are persisted to Solution Management Heroku Database.

## Setup

CloudSense Solution Management uses csutil__JSON_Data__c as Order Enrichment Schema and cssdm__Non_Commercial_Product_Association__c (available with 1.7 version of CloudSense Solution Management Object Model) as an association object between Product Definition and Order Enrichment Schemas. This means all projects migrating to Solution Management should migrate all associations from csoe__Non_Commercial_Product_Association__c to cssdm__Non_Commercial_Product_Association__c and Order Enrichment schemas from csoe__Non_Commercial_Schema__c to csutil__JSON_Data__c.

Solution Designer can also be used to create new Order Enrichment Associations and schema.

Also, following observers in a standalone Order Enrichment package should also be disabled. Go to Setup -> Custom Settings -> Order Enrichment Settings. Click Manage.

1. Disable Clone Observer to be set as true
2. Disable MACD Observer to be set as true
3. Disable Order Observer to be set as true

## Order Enrichment Editor

The Order Enrichment Editor can be opened in several ways:

1. Using the Order Enrichment Console Button on the Configuration ToolBar. The Order Enrichment Console displays all commercial configurations in the left pane, and on clicking each configuration, their respective Order Enrichment tabs and Order Enrichment configurations are displayed in the editor.

&lt;img&gt;Order Enrichment Console screenshot showing a list of configurations on the left, with "User Subscription" selected. The right side shows columns for Actions, User Name, Phone Number, and Device. Buttons for Import and Export are visible at the top right.&lt;/img&gt;

1. Using the Order Enrichment button in the configuration kebab Menu.

&lt;page_number&gt;45&lt;/page_number&gt;

---


## Page 46

Details Add-ons

Plan
🔍 La

☑ Clone
☑ Save
☑ Order Enrichment
☑ Delete

Once Order Enrichment is clicked, a modal window with all Order Enrichment tabs for the configuration will be displayed.

Order Enrichment Editor

☑ Allowances

☐ + Add 🔍 Filter configurations

[ Import ] [ Export ]

<table>
  <thead>
    <tr>
      <th>Actions</th>
      <th>User Name</th>
      <th>Phone Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>☐</td>
      <td>James Peterson</td>
      <td>+1-445-687-4567</td>
    </tr>
    <tr>
      <td>☐</td>
      <td>Ken Adams</td>
      <td>+1-446-456-9867</td>
    </tr>
  </tbody>
</table>

[1-2]/2 < | 1 > | 10 / page ▼

Done

1. Order Enrichment Custom component can be set up, and Order Enrichment can be configured as a custom step in the Solution Console journey. It also provides ways to filter which tabs can be displayed in the Order Enrichment Custom Component. Please refer to the JSON Schema Setup section to learn more about the Order Enrichment custom component.

&lt;img&gt;Solution Console&lt;/img&gt;
← Back to basket

Deal Management [ Save All ] [ Calculate Totals ]

☑ Basic with OE Tab ☑ Basic One ☑ Basic Two ☑ Basic Three ☑ Basic Four ☐ Basic Overview ☑ Basic Four OE ☑ Multi Product Component < > |

🔍 Search configurations

BASIC TWO
☐ BasicTwoSchema 1

BASIC THREE
☐ Basic Three Schema 1

☐ Basic RP Schema 1

BASIC FOUR
☐ Basic Four 1

☐ Generic AO A
☐ Generic AO B
☐ Generic AO C
☐ Generic AO D
☐ Generic AO E
☐ Generic AO F

OE Basic Four Extra

☐ + Add 🔺 Delete 🔍 Filter configurations

<table>
  <thead>
    <tr>
      <th>Actions</th>
      <th>A Boolean</th>
      <th>Customer Account Contact</th>
      <th>Picklist</th>
      <th>Picklist with Labels</th>
      <th>Start Date</th>
      <th>GUID</th>
      <th>SolutionId</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>☐</td>
      <td>☑</td>
      <td>yes</td>
      <td>Noo</td>
      <td>08/03/2023</td>
      <td>7828d3da-d33b-4b3c-bf4...</td>
      <td>a238d0c0000c45PV/AO</td>
    </tr>
  </tbody>
</table>

[1-1]/1 < | 1 > | 10 / page ▼

&lt;page_number&gt;46&lt;/page_number&gt;

---


## Page 47

# Filtering Order Enrichment Tabs

The Order Enrichment tabs that are displayed for a configuration in the Order Enrichment Editor can be controlled by configuring the array of Order Enrichment Tab names in the `oeTabsToLoad` property on the configuration object. Please note that this property is different from the `oeTabstoLoad` property on the Order Enrichment custom component schema.

CS.SM.setOEtabsToLoad API can be used to set the Order Enrichment Tab Names to be loaded for the configuration. Please refer to the JS API Documentation section in this document to learn more about the signature and examples for this API.

# Order Enrichment Multi-Edit

Multi-Edit Order Enrichment Configurations are supported in two ways

*   **Multi-Edit Order Enrichment Rows Within Same Configuration**
    To accomplish this, select all Order Enrichment configurations and click on an attribute. A multi-edit attribute modal will be displayed to update the attribute, and toggling apply to all will bulk update all Order Enrichment configurations.
    &lt;img&gt;Order Enrichment Console showing a modal titled "Phone Number" with fields for "Phone Number" (+1-345-675-8945) and options "Apply to all selected configurations" (checked), "Cancel", and "Apply". The background shows a list of configurations under "User Subscription" with checkboxes next to "ken.adams" and "mike.ross".&lt;/img&gt;

*   **Multi-Edit Order Enrichment Rows Across Multiple Configurations of a Component**
    To accomplish this, select all the Commercial Configurations from the left pane in the Order Enrichment Console, and click on an attribute. The multi-edit attribute modal will be display just like above.
    &lt;img&gt;Order Enrichment Console showing a modal titled "A Boolean" with a checkbox labeled "A Boolean" (checked). Below the checkbox are options "Apply to all selected configurations" (checked), "Cancel", and "Apply". The background shows a list of configurations under "OE Basic Four Extra" with checkboxes next to "Generic AO A" and "Generic AO B".&lt;/img&gt;

&lt;page_number&gt;47&lt;/page_number&gt;

---


## Page 48

# Importing Configurations

Import of configurations via the UI is supported. Each component tab, except for the root component, will have an "Import" button available. Only Excel files are supported.

Import can be triggered by clicking the import button and selecting an Excel file, or by dragging and dropping the file on the button.

The Excel file must follow the following rules:

1. The file can contain 4 sheets (The order of the sheets is not important but the names are)
    * Configurations (This is the only sheet which is not optional)
    * Related Products
    * Addons
2. The first row for each sheet must contain the header values. Headers should be the names of the attributes.
    In case we need to set multiple attribute values, e.g. value and displayValue property, then use the naming convention AttributeName:AttributePropertyName e.g. Priceltem:value, Priceltem:displayValue (In case of lookup, value and display value must be provided)
    If only the value needs to be updated, just the Attribute Name is enough.
3. Configuration reference ("ConfigurationRef") is required to add child configurations. The configuration reference is the row no. from the Configuration Sheet
4. For Related Products and Add-Ons sheets, the first column should be "ConfigurationRef"
5. The Add-Ons sheet must have only these headers - "ConfigurationRef", "AddonRelatedProductName", "AddonId", "AddonName", "AssociationId", "priceitemid"

Import via API is not supported yet.

# Locking Solution

Editing of Commercial Configurations and Order Enrichment configurations can be controlled in several ways. This sections outlines various ways to implement Commercial Lock and Order Enrichment Lock.

## Commercial Negotiation Lock

The Commercial Negotiation Lock sets all configurations in read-only mode, and removes the option to add new configurations.

Commercial Lock can be implemented in several ways:

1. Using the Stages Not Allowing Comm Negotiation Custom setting on SM Options. If the Basket stage reaches the stage configured on this setting, the whole Basket is locked for commercial Negotiation. All Solutions and their commercial configurations will be commercially locked.
2. The CS.SM.setBasketLockOnComponent API can be used to dynamically implement Commercial Lock for a particular component or for the whole solution.
3. Lock API on the solution Object can also be used to dynamically implement Commercial Lock.

## Order Enrichment Lock

The Order Enrichment Lock on a component sets all Order Enrichment configurations in read-only mode, and removes the option to add new Order EnrichmentS.

Order Enrichment Lock can be implemented in several ways:

&lt;page_number&gt;48&lt;/page_number&gt;

---


## Page 49

1. Using the Stages Not Allowing Order Enrichment Custom setting on SM Options. If the Basket stage reaches the stage configured on this setting, the whole Basket is locked for Order Enrichment. All Solutions and their Order Enrichment configurations will be locked.
2. CS.SM.setOELockOnComponent API can be used to dynamically implement Order Enrichment lock for a particular component or for the whole solution. Please refer to the JS API Documentation section for API signature and examples.
3. Lock API on the Solution Object can also be used to dynamically implement Order Enrichment Lock. Please refer to the SM Module JS API Documentation section for lock API signature and examples.

## Solution Output Mapping setup

For mapping values from the Main configuration to a Solution record, the following setup is needed. This mapping is available only from the Main component.

## Solution Designer

When editing Main components' schema attributes through Solution Designer, the Solution Output Mapping property should be populated. This property represents the Solution object field API name to which attribute value will be mapped.

## Solution Console

In Solution Console, Main Component attributes need to be populated. When clicking on the button 'Save all' or 'Calculate Totals' button, the value of the attributes that have solutionOutputMapping property defined, will be mapped to the corresponding Solution field.

## Using Pricing Service

Solution Management is fully integrated with Pricing Service, allowing end users to view prices and their individual charges as they configure solutions. Once enabled, together with the and Pricing Model fully set up and synchronized with Pricing Service, Solution Console will fetch pricing from Pricing Service for all price-affected scenarios, compute the prices, aggregate the discounts/charges, and display them in the UI.

## Setup

1. Use Pricing Service must be enabled on the main component so that prices are calculated via Pricing Service and not by using Configurator rule-based pricing.
2. Price Books must be selected and set up properly so that Solution Management uses them to fetch the correct prices. Refer to the Advanced Pricing Integration User Guide for Price Book setup.
3. A custom field ps_contributions__c must be created on the Product Configuration object to store the discounts received from Pricing Service. This is not a field from any managed package and it needs to be created as a custom field. Create the custom field with the following information:
    * Field Type: Long Text Area
    * Field Label: PS Contributions
    * Field Name: ps_contributions
    * Profile: End User
4. Make sure the Product Configuration object has the cssdm_sm_contributions__c field from the Solution Management Object Model package. This field is used by SM to store run time discounts added via Solution Console during the sales journey.

&lt;page_number&gt;49&lt;/page_number&gt;

---


## Page 50

5. Third Party Pricing fields (ps_contributions_c and cssdm_sm_contributions_c) must be registered as Pricing Aggregators in csutil__Json_setting_c so that Solution Console fetches the discount JSON from those fields and aggregates them while calculating prices.
6. The Schema must have a Contract term attribute with its other property (__ContractTerm__). Pricing Service requires contract terms to be passed to compute pricing. If the Contract term attribute is empty, Solution Management will not perform the pricing call, and prices will still be zero. This attribute is required only on the root component schema, while Add-On or related product configurations will inherit their parent’s contract term. While the contract term is immaterial for Deliverable type root components or child components, it is mandatory to assign a default value (e.g. 1) to the Contract term attribute, so pricing calculations are not impacted.
7. A Product Code attribute has to be added with its other property (__ProductCode__), and the selected commercial product code has to be populated in this attribute to trigger pricing calculations. This can be populated via custom code or as a lookup calculation to the __PriceItemReference__ Attribute. This attribute must be added to both the Add-On Component schema and Related Product Component schema so that they are included as child items in the cart. Solution Management will auto-populate the Add-On code on the product code attribute if it is present in its schema. For Related Products, implementations should populate it either via custom code or as lookup calculations.

## External Charges via Attribute

Solution Management supports adding runtime one-off charges to a configuration. This can be used by enabling a decimal attribute as an external charge attribute. Any changes to this attribute will trigger pricing calculations and the corresponding charges will be added.

By default, external charge attributes are treated as one-off charges.

## External Charges via APIs

Attributes flagged as external charges are by default one-off charges. However, external recurring charges can also be added to a configuration by using the external discounting APIs that accept the Discount object.

```java
configuration.addExternalDiscounts(discounts : Discount[]);
configuration.deleteExternalDiscount(source: string);
```

Multiple external charges with a unique source can be added. If two discounts have the same source, then the latter one will overwrite the first discount added with the same source. These external discounting APIs can be used to add both one-off and recurring charges with different sources.

## Price Impacting Attributes

Attributes can be flagged as price-impacting and can be used for charge key activations as well as expression-based predicate evaluations in CPPRA. This can be used by setting **impacts price** to true on an attribute via Solution Designer. Any changes to this attribute’s value will trigger pricing calculations. The price-impacting attributes will be added to the customData of the cart item. The JSON patch expression should be configured accordingly for different use cases.

## Charge Key Activation Example

*   Attribute
&lt;page_number&gt;50&lt;/page_number&gt;

---


## Page 51

*   Name: key
*   Pricing Element Type
    *   Key Definition : ["$.customData.key"]
*   Pricing Element
    *   Key: Value of the key attribute for which the charge should be activated

## CPPRA Expression-Based Predicate Example

*   Attribute
    *   Name: key
*   Commercial Product Pricing Rule Association
    *   Predicate Evaluation Target: Expression
    *   Predicated Field : ["$.customData.key"]
    *   Predicated Field Value: Value of the key attribute for which the Predicate should return true

## Qualified Beneficiary Pattern

Solution Management also supports Association based contextual pricing, when a cart item needs to be explicitly associated with an existing cart item in the basket. Attributes can be flagged as association points, which will be used by SM to internally set the associations during cart creation.

An Attribute can be flagged as an association point in two ways:

1.  Component Lookup Attribute - By default, component lookup attributes are treated as association points. Please note that this approach does not enable associations between configurations of different solutions.
2.  Contextual Association - Attributes can be flagged as Association points via Solution Designer and their value should hold the GUID of the configuration they are associating with. This can be used to associate configurations from different solutions within the same basket.

Please note that the Context Association Name field on the Pricing Rule should hold the name of the association point attribute and the value of the attribute should be the GUID of the configuration with which it is associated.

## Add-Ons using Pricing Service

Solution Management now supports utilizing Add-Ons via Pricing Service. The Use Pricing Service flag on the main component is leveraged to decide if Add-Ons should be fetched via legacy Add-On Manager via Apex remote actions or using Pricing Service GraphQL queries. When Pricing Service-based pricing is used, Add-Ons are fetched via Pricing Service.

Please note that the org should be provisioned and synchronized with Pricing Service to use Add-Ons, and each Add-On should have the Product Definition Name field populated with the Add-On product definition linked to the Add-On solution definition. All features related to Add-On Management in Solution Management remain the same.

## Pricing Recalculations

Prices are recalculated through Pricing Service on the following user actions:

1.  Configuration Added/Deleted/Undeleted/Cloned
2.  Add-On/Related Product Added/Deleted/Undeleted/Cloned
3.  Update of External Charge attributes
4.  Update of Price Impacting attributes

&lt;page_number&gt;51&lt;/page_number&gt;

---


## Page 52

5. Update of Component Lookup attribute or Contextual Association attribute
6. Update of PriceItem, ProductCode, and Contract term attributes
7. Addition/Deletion of External Charges via APIs

Price recalculation can also be triggered via custom code using the API basket.recalculatePrices(skipHooks). Please refer to the JS API documentation for details.

## Integrated Discounting via DLM

Solution Management allows discounting using DLM during configuration time so that users don’t have to wait for product configuration records to be persisted in the database before applying discounts.

## Setting up DLM in the Solution Console UI

1. Create the Apex class in the org:

```apex
global class DLMComponentProvider implements cssmgnt.IDynamicComponentProvider {
    global ApexPages.Component loadComponent() {
        return new Component.csdiscounts.DLMSettings();
    }
}
```

2. Go to Custom Settings -> SM Options and set the field DLM Component Provider Class Name value to the above Apex class name - DLMComponentProvider.
3. Create a JSON Data record with the name SM-UI-Options in the JSON Data tab with the below JSON value. This will show the Deal Management button in Solution Console UI. If this JSON data is already created, it is sufficient to add the showDealManagementButton key to the existing record.

*   JSON Data name
*   SM-UI-Options
*   Value
    Error rendering macro 'code': Invalid value specified for parameter 'lang'
    ```
    {
        "showDealManagementButton": true
    }
    ```

2. After completing the steps above, navigate to the Solution Console UI, Configure Products and click the Deal Management button. This opens the Deal Management App in a modal to support integrated discounting.

**NOTE:** The OOTB integration will only work if Pricing Service Integration is enabled.

## Quantity-Based Selling

Quantity-based selling (QBS) is a process in which one configuration is sold with a quantity greater than one. Once an order is decomposed, that many Subscriptions will be generated equal to the quantity set on the Configuration. To differentiate Subscriptions generated from quantity configuration, Order Enrichment is used. For each quantity, there is one Order Enrichment configuration that is generated. Subscriptions and Order Enrichment

&lt;page_number&gt;52&lt;/page_number&gt;

---


## Page 53

configurations are matched by index. Solution Management supports QBS by allowing the user to update the quantity of the configuration and then using Order Enrichment to collect non-commercial entities equal to the quantity entered. In addition to that, in the MACD/Inflight journey, SM also supports changing all the quantity subscriptions at the same time or individual subscriptions by performing a quantity split to split the quantity of Product Configurations into two groups or a new PC with quantity = 1 along with their Order Enrichment data.

## Setup

1. The Update Quantity button should be enabled on the Component to allow users to update the quantity for the Configurations. This can be done using the Solution Designer in the Schema Editor Section.
2. To match the Non-Commercial Entities with the quantity of the Configuration, the Configuration Quantity flag (cssdm__match_configuration_quantity__c) should be set as true on the Non-Commercial Association record for the Order Enrichment. Solution Management will mark the Configuration as invalid unless the number of Order Enrichment records matches the quantity defined on the Configuration.

## User Journey

This section outlines the user journey for updating the quantity for a configuration and performing an Order Enrichment split during the Change process.

### Updating Quantity

On selecting a Configuration and clicking the update quantity button, the user is presented with the following modal to update the quantity for the configuration:

&lt;img&gt;Screenshot showing a modal titled "Update Quantity" with fields for "Quantity" (set to 3), a minus button, a plus button, and buttons for "Cancel" and "Apply". The background shows a list of configurations including "1GB - Access - Fibre - Silver - Diverse Pathway", "100MB - Access - Fibre - Silver - Secondary Link", and "20MB - Access - DSL - Gold - Diverse Pathway - Managed".&lt;/img&gt;

1. Increasing the quantity on the Configuration will generate an equivalent number of Order Enrichment records for the Configuration.
2. Decreasing the quantity on the Configuration will not delete the excess Order Enrichment records, but it will mark the Configuration as invalid with a message Order Enrichments are already larger than the quantity requested for configuration: ConfigurationName. The user should navigate to the Order Enrichment editor and manually delete the excess Order Enrichment records to make the quantity configuration valid.

### Order Enrichment Split

&lt;page_number&gt;53&lt;/page_number&gt;

---


## Page 54

Order Enrichment splitting is necessary when there is a need to change a subset of subscriptions from a quantity group, while making no changes to the remaining records. Solution Management supports two ways of QBS Split:

1. Implicit QBS Split - Adding into a MAC basket only those items which are to be changed. In this use case, the split needs to happen via Order Enrichment editor or via API.
2. Explicit QBS Split - Adding the whole quantity group to a MAC/in-flight basket first, and then performing a split.

If the `use_legacy_qbs_c` custom setting on SM Options is set to true, the split will result in individual configurations each of quantity = 1.

The Split Order Enrichment button (1) is added to the Order Enrichment editor to perform QBS Split via UI. To accomplish that, the user should open the Order Enrichment editor for the quantity configuration by clicking the Order Enrichment button on the kebab menu. After selecting the Order Enrichment rows to be split, the user can select the Split Order Enrichment button to split the quantity configuration into two groups with their respective Order Enrichment records.

&lt;img&gt;Screenshot showing the Order Enrichment Editor with various buttons like QBS Basic, QBS Basic One, QBS Basic Two, QBS Basic Three, QBS Basic Four, QBS Basic Five, QBS Basic Six, Add Configuration, Import, Add to MAC Basket, Order Enrichment Console, Update Quantity, Filter configurations, Details, and a table listing configurations with columns for Actions, Enter Text, Enter Integer, GUID, SolutionId, and checkboxes.&lt;/img&gt;

Please note that this functionality is available only on the Order Enrichment Editor opened via the configuration kebab menu. It is not supported on the Order Enrichment Console or the Order Enrichment custom component tab.

Alternatively, the user can also perform QBS Split via JS APIs. Please refer to the Solution Management Javascript API documentation for more details.

## Change Requests

Solution Management supports the following types of change processes:

1. Change Solution / MACD - Creates a new instance of a Solution and allows adding any configuration which has product type = Subscription into the MAC Basket
2. Selective In-flight Change - A special type of In-flight order change which does not clone the whole Basket but allows selectively adding only a subset of configurations belonging to a previous order
3. Parallel MACD - Ability to change different configurations belonging to the same Solution in parallel open MACD Baskets
4. In-Memory MACD - Ability to use Orders and Subscriptions Service instead of Apex APIs to perform MACD

Change Processes can be configured to work in two ways:

&lt;page_number&gt;54&lt;/page_number&gt;

---


## Page 55

*   **Dependent on Main Component Configuration**
    1. Requires the isMainComponent attribute to be added to the Solution Template Schema as well as the product definition linked to the Solution Definition. This attribute should be marked as true.
    2. The main Component Configuration will be treated as the starting point, but will not be added to the change basket automatically
    3. For MACD scenarios, the main configuration is not added automatically to the MAC Basket and is deferred to the in-memory MACD that happens on submitting the MAC Solution.
    4. For In-flight scenarios, the main configuration is not added automatically at the time of basket creation and it can be added to the MAC Basket, similar to other configurations.
*   **Independent of Main Component Configuration (SM v1.190 or higher)**
    1. The isMainComponent attribute is no longer required.
    2. The Main Component Configuration can be treated the same as all other configurations and the Main Solution Definition can be chosen to be linked with a product definition or not.
    3. Empty MAC Baskets will be created, and the main configuration can be added to the MAC Basket similar to other configurations.

**NOTE:** An Orders and Subscriptions TM package 1.261 or higher is required for the new way of the Change Process to work.

## Setup

If you want to use the Orders and Subscriptions change request feature, the following will need to be configured:

1. When using MACD with Opportunity
    * SM Options should have Create MAC Basket set to FALSE
    * Orders & Subscriptions Options should have Create MAC Opportunities set to TRUE, Create Mac Baskets set to FALSE, and Basket Linked To Opportunity set to TRUE
2. When using MACD without Opportunity
    * SM options should have Create MAC Basket set to TRUE
    * Orders & Subscriptions Options should have Create MAC Baskets set to TRUE, Create MAC Opportunities set to FALSE, and Basket Linked To Opportunity set to FALSE
3. The Run Change Process asynchronous setting in SM options should be configured to either use synchronous or asynchronous Orders and Subscriptions processing.
4. One change type called Change Solution should be created (same as any other change type which creates MAC configurations)

## Custom Observer Setup for MACD

The following Orders and Subscriptions observer implementation is required to ensure all data is linked correctly on MACD (this is not done in the package for now):

```mermaid
classDiagram
    class OrderGenerationObserver {
        global with sharing
        implements csordcb.ObserverApi.IObserver {
            global void execute(csordcb.ObserverApi.Observable o, Object arg) {
                cssmgnt.API_1.linkSubscriptions(
                    ((csordtelcoa.OrderGenerationObservable) o).getSubscriptionIds()
                );
            }
        }
    }
```

&lt;page_number&gt;55&lt;/page_number&gt;

---


## Page 56

This observer class should be registered on AfterOrderGenerated to ensure that data is linked correctly after MACD.

*   For high volumes, the same logic of linking subscriptions and services is also exposed via the following Batch job:
    *   on the above MACD observer, the call to cssmgnt.API_1.linkSubscriptions should be replaced with the following:

```java
cssmgnt.LinkSubscriptionsBatch macdBatch = new cssmgnt.LinkSubscriptionsBatch(((csordtelcoa.OrderGenerationObservable) o).getSubscriptionIds());
Database.executeBatch(macdBatch);
```

**Custom Observer Setup for In-flight**

The following Orders and Subscriptions observer implementation is required to ensure all data is linked correctly after In-flight (this is not done in the package for now):

```java
global with sharing class InFlightChangeCompletedObserver
    implements csordcb.ObserverApi.IObserver {

    global void execute(csordcb.ObserverApi.Observable o, Object arg) {
        csordtelcoa.InflightObservable observable = (csordtelcoa.InflightObservable)o;
        Map<Id, Id> ordIdByBasketId = observable.getOrderIdByBasketIdMap();

        cssmgnt.API_1.mergeInflightSolutions(ordIdByBasketId);
    }
}
```

This observer class should be registered on AfterInflightApplied to ensure that data is linked correctly after In-flight.

**MACD**

Solution Management offers out-of-the-box change request support for Solutions. However, it will not perform MACD on all Subscriptions but will add them to a Basket if and when necessary. If you are creating a multi-site product solution you may be interested in only making a change on a subset of Configurations. Only changed Configurations will be added to a Basket. This will improve the performance and processing time necessary for completing this change. All processes around Subscriptions (Delta, custom observers, etc) will work as they work currently. This process also checks for eligibility of the subscription status against the Orders and Subscriptions setting `csordtelcoa__Statuses_Not_Allowing_Change__c`.

**Important:** Change requests should NOT be performed on individual Subscriptions using the Orders and Subscriptions custom buttons. This functionality should be hidden / disabled for Subscriptions generated through Solution Management. Changes should be invoked using the new button that has been added to the CSSMGNTPackage.

**MACD Custom Buttons**

&lt;page_number&gt;56&lt;/page_number&gt;

---


## Page 57

The following custom buttons are available for Subscription and Solution objects. You can add them to the layout to allow users to invoke Change Requests for Solutions.

*   Change Solution on Solution (csord__Solution__c) Object
*   Change Solution on Subscription (csord__Subscription__c) Object

**User Journey**

Once the user selects a Change Solution for a Solution, a new Empty MAC Basket (and Opportunity if indicated in SM settings) is created. Even if the Solution has a main configuration with isMainComponent set to true, an empty MAC Basket will be created and the main configuration can be added to the MAC Basket by editing it, similarly to other configurations.

In the Solution Console UI, if lock_configurations_in_macd_basket__c on SM Options is set to true, all configurations will be disabled by default. Clicking the Add to MAC Basket button will fire before **before** /afterConfigurationAddedToMacBasket hooks and enable the configuration for editing. If lock_configurations_in_macd_basket__c on SM Options is set to false, all configurations except QBS configurations are editable by default.

QBS configurations do not obey the lock_configurations_in_macd_basket__c custom setting value and are always disabled in MAC Baskets. They should be selected and the Add to MAC button needs to be selected to add them manually to MAC Solutions. On submitting the MAC Solution, in-memory MACD is performed on all edited configurations and then submitted to Configurator Service for rules execution and creation of Product Configurations on the SFDC MAC Basket.

Configurations on a MACD Basket that have not been edited and have not been added to the MACD Basket will be flagged as **Unchanged**. These configurations are now clearly distinguished from **Changed** configurations.

**NOTE:** Solution Management uses In-memory MACD by default for adding subscriptions to the MAC Basket.

**Selective In-flight**

In-flight Change is supported similarly to the Change request.

Solution Management offers out-of-the-box in-flight support for Solutions. It uses Orders and Subscriptions settings and APIs to invoke In-flight on the order linked with the solution. However, it will not perform an In-flight change on all Subscriptions but will add them to a Basket if and when necessary. If you are creating a multi-site product you may be interested in only making an In-flight change on a subset of Configurations. Only changed Configurations will be added to a Basket and this will improve the performance and processing time necessary for completing this change. All processes around Subscriptions (Delta, custom observers, etc) will work as they work currently. This process also checks for eligibility of a subscription status against the Orders and Subscriptions setting csordtelcoa__Statuses_Not_Allowing_Change__c.

**Important:** In-flight change should NOT be performed on individual Subscriptions using the Orders and Subscriptions custom buttons. This functionality should be hidden / disabled for Subscriptions generated through Solution Management. In-flight should be invoked using the new button that has been added in the CSSMGNT package.

**In-flight Custom Buttons**

The following custom buttons are available for Subscription, Solution, and Order objects. You can add them to the layout to allow users to invoke Change Requests for Solutions.

&lt;page_number&gt;57&lt;/page_number&gt;

---


## Page 58

* In-flight Solution on Solution (csord__Solution__c) Object
* In-flight Change on Subscription (csord__Subscription__c) Object
* Solution In-flight Change on Order (csord__Order__c) Object.

In-flight Button on Solution and Subscription objects will no longer initiate in-flight, but rather redirect to its Order object. It is recommended to use the Solution In-flight Change button on the Order object to initiate in-flight for the Order.

The Solution In-flight Change button on an Order object will create an empty In-flight Basket and add all the solutions which were part of the Order to the In-flight Basket.

**User Journey**

Once the user selects an In-flight Solution for an Order, a new empty In-flight Basket is created, and all Solutions belonging to the Order are added to the In-flight Basket.

It is important to note that, since the main configuration is not added to the In-flight Basket by default during In-flight creation, the Order does not participate in an In-flight change unless at least one of its Order Products is added to the In-flight basket. In other words, the **Participating in In-flight Change** flag on Order is not set until the user adds any one configuration from the solutions to the In-flight Basket as explained below.

In the Solution Console UI, if `lock_configurations_in_macd_basket__c` on SM Options is set to true, all configurations will be disabled by default. Clicking the Add to In-flight Basket button will fire before **before** `/afterConfigurationAddedToMacBasket` hooks and enable the configuration for editing. If `lock_configurations_in_macd_basket__c` on SM Options is set to false, all configurations except QBS configurations are editable by default.

QBS configurations do not obey the `lock_configurations_in_macd_basket__c` custom setting value and are always disabled in In-flight Baskets. They should be selected and the Add to In-flight button needs to be selected to add them manually to In-flight Solutions. On submitting the MAC Solution, in-memory In-flight is performed on all edited configurations and then submitted to Configurator Service for rules execution and creation of Product Configurations on the SFDC In-flight Basket.

Configurations on an In-flight Basket that have not been edited and have not been added to the MACD Basket will be flagged as **Unchanged**. These configurations are now clearly distinguished from **Changed** configurations.

**NOTE:** Solution Management uses In-memory MACD by default for adding subscriptions to the In-flight Basket.

**Parallel MACD**

A MACD is generated from a Subscription of a Closed Won Solution. This MACD is not yet a Closed Opportunity, and a new MACD on the same Solution, known as Parallel MACD, is created. Parallel MACDs can be invoked on any Solution. This is only supported if parallel MACDs change different Subscriptions. To validate if a certain basket can be progressed into Subscriptions/Services, the following API should be invoked:

```java
cssmgnt.API_1.validateBasket(basketId)
```

If this API returns a validation message, the user should be stopped from progressing and a new MACD should be initiated from the latest active Solution. When a parallel MACD is Closed Won, the custom observer for MACD will re-link the changed subscriptions, services, and product configurations to the latest active Solution, and call out to Heroku to merge the parallel MAC Solution and the latest active solution.

**Ignoring attributes**

&lt;page_number&gt;58&lt;/page_number&gt;

---


## Page 59

Since every parallel MACD will include a Main Component Configuration it must be treated as ignored - if the Main Component changes all other parallel MACDs will need to be re-executed. Solution Management leverages ignore the For Decomposition flag to prevent creating a replacement subscription for this component. To prevent changes to attributes like SolutionId, BasketId, and any other Basket-specific calculations from triggering a change request (setting ignore for decomposition flag to false) the following needs to be added:

*   JSON data record with name = IgnoredAttributes
*   Value = CSV list of attribute names to ignore

**NOTE:** This setup is not required when MACD is independent of Main Component Configuration (without the isMainComponent attribute as true).

## In-Memory Change Process

In-Memory Change Process allows changing configurations in MACD/In-flight by using remote Solution Management Service instead of SFDC-based code, to run Orders and Subscriptions MACD actions. This is now enabled by default for MACD/In-flight and QBS Configurations, and the custom setting configuration is no longer needed.

Orders and Subscriptions MACD observers are **not** triggered. It is advised to use a plugin mechanism for any additional processing.

*   Quantity Based Selling (QBS) ignores the In-Memory MACD flag and works the same way as before In-Memory MACD was introduced
*   Order and Subscriptions MACD observers are **not** triggered. It is advised to use a plugin mechanism for any additional processing.

**Important:** The Org needs to be provisioned for Order and Subscriptions Service; the minimum required version of the Orders and Subscriptions Telecoms Module package package is 1.255

## Execution of In-Memory MACD during Submit Solution

Previously, when a MACD was initiated, all configurations were disabled for editing and they needed to be added manually to the MAC Basket using the UI buttons or APIs. Now, this process is simplified and all configurations are immediately editable. Adding the configurations to a MAC Basket is done automatically when submitting the solution. On a MAC Basket, on clicking Calculate Totals, the edited dirty configurations first go through the in-memory MACD process and are then submitted to Configurator Service for the execution of business rules and creation of Product Configuration records in the SFDC basket.

This is applicable only for non-QBS configurations on MACD Baskets. QBS configurations and in-flight solutions will still continue to work using Apex-based APIs, and it is, therefore, necessary to add them to the basket manually to enable editing.

## Custom Implementation

The following Solution Management APIs can be used to implement custom MACD/In-flight logic instead of using the OOTB custom buttons to initiate a MACD/In-flight. Please refer to the API Documentation section to learn more about the API return type, parameters, and functionality.

*   To Initiate MACD:
    *   cssmgnt.API_1.createChangeRequest(String solutionId)
    *   cssmgnt.API_1.createMacBasketForSolution(String solutionId)
    *   cssmgnt.API_1.createMacOpportunityForSolution(String solutionId)
    *   cssmgnt.API_1.addSolutionToChange(String targetBasketId, String solutionId)

&lt;page_number&gt;59&lt;/page_number&gt;

---


## Page 60

*   To Initiate In-flight:
    *   cssmgnt.API_1.createInflightRequest(String solutionId)
*   Post Processing APIs:
    *   cssmgnt.API_1.postSelectiveMACDProcessing(String basketId, String solutionId)
    *   cssmgnt.API_1.createHerokuMACDSolution(Map<String, String> inputMap)

**Sync Mode (MACD & In-flight)**

In sync mode (the Run Change process asynchronous in SM Option set to false), it is sufficient to just use any of the Change Request APIs to initiate MACD/In-flight. After that, call the createHerokuMACDSolution API to create the MAC Solution on Heroku.

**API flow for sync mode:**

1.  Initiate Change Request by calling Solution Management MACD/In-flight APIs. Deserialize the response JSON Map to get replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.
2.  With the response from (1), construct the map and execute cssmgnt.API_1.createHerokuMACDSolution to do a callout to Heroku to create a MACD/In-flight Solution. Please note that passing targetMainConfigurationId is optional as the mainconfigurationId check will be skipped on Heroku since main configurations are not added to the change basket in either MACD or In-flight scenarios.

**Async Mode (MACD & In-flight)**

API flow for async and sync modes are similar for both MACD and In-flight as there is no need to poll Orders and Subscriptions APIs and perform post-processing since we are just creating empty change baskets.

**Custom Redirection From Change Request Pages**

SM now supports custom redirection from OOTB ChangeSolution/InflightSolution VFPages. To implement custom redirection using JS plugins

1.  Create a .js file and implement the following function:

```javascript
function redirectTo(macBasketId, orginalSolutionId, isError) {
  if (isError) {
    // custom redirection logic on error
  } else {
    // custom redirection logic on success
  }
}
```

2.  Upload the above JavaScript file as a static resource to the SFDC org and register the plugin in csutil__JS ON_Settings__c Custom Settings as follows :

*   name = CustomResource/ChangeSolution/1
*   value =
Error rendering macro 'code': Invalid value specified for parameter 'lang'

{
"type":"js",

---


## Page 61

json
"path": "StaticResourceName"
}
```

## Cancelling Subscriptions by Change Process

To cancel a subscription, Solution Console follows the Soft Delete Orders and Subscriptions functionality. In the Solution Console UI, the user has to add a configuration to the MAC/In-flight Basket and then select and delete the configuration. This configuration becomes disabled again and is marked to be Cancelled once the Change Request process is finished. To implement this functionality, it is required to:

1. Create a new Attribute Definition (Type = Checkbox, Data Type = Boolean) in Product Definition which has to have Configuration Output Mapping = csordtelcoa__cancelled_by_change_process__c (as described in Orders and Subscriptions instructions)
2. Add a new property in the JSON schema
   a. Name = same as the above attribute definition
   b. other = _SOFT_DELETE_
   c. readOnly = true

Soft deleting Related products and Add-Ons is also supported in the same way as the parent configurations. The SoftDelete attribute should be configured as above in the Related product definition and Add-On/Related Component Schema.

## Preventing Subscriptions from being changed

Solution Management interprets Orders and Subscriptions custom settings to see if any Subscription can be changed or not. This is done at the time when the Add to Mac Basket button is clicked if legacy settings are used or at the time any change is done on a configuration. When deferred MACD/In-flight is used, changing the configuration will fire a remote action that will try and fetch a Subscription id. If that fails (either due to some other reason or this setting), changes will be reverted and the change of that configuration will be prevented.

Additionally, if any Subscription is marked as cancelled by the change process, that Subscription will be excluded from the change basket.

## Reverse Mappings

Because we allow editing of all configurations on MACD baskets and In-memory MACD gets deferred to a time when the solution is submitted, SM had to implement its own reverse mapping process.

This can be done in two ways:

* For older versions, it will need to be implemented as a custom process using updateConfigurations API as soon as any service field is updated (updates original configurations)
* From R35 MR1, there is an OOTB process that allows this to be applied and there the changes are not done on existing data and only applied to change basket

This can be processed in to ways:

* With triggers, disable_triggers_c is set as false. The ServiceMacdReverseMappingTriggers will not work for batch mode, as it has future callout.
* Without triggers, disable_triggers_c is set as true. The processReverseMapping API should be called before MACD creation.
* Configuring Service Fields MACD Mapping for:

&lt;page_number&gt;61&lt;/page_number&gt;

---


## Page 62

*   **Commercial Configuration:** | Field Name | Description | Format | Name | Name of mapping | name | Product Definition Attribute Name | Name of product definition attribute | attribute name | Product Definition Name | Name of product definition | product definition name | Service Field Name | Field of Service to be mapped | cord__field__c
*   **Non Commercial Configuration:** | Field Name | Description | Format | Name | Name of mapping | OE_name | Product Definition Attribute Name | Name of product definition attribute | attribute name | Product Definition Name | Name of product definition | product definition name | Service Field Name | Field of Service to be mapped | cord__field__c

# Solution Migration

This section outlines the various Migration strategies supported by Solution Management.

## Migrate Solution created Before Spring'20

Before Spring'20, all Solution related data and Order Enrichment data were stored as JSON attachments in SFDC. The Create Solution endpoint in Solution Management Service (SMS) is leveraged to migrate existing Solutions stored in Salesforce as attachments to SMS. It also migrates all the Order Enrichment Data that was stored as attachments on the Basket configurations to SMS. The following Apex API should be used:

*   cssmgnt.API_1.addSolutionToDatabase(String basketId, Id solutionId)
    *   **Parameters:**
        *   basketId (String) - 15 Character SFDC Id of the Basket
        *   solutionId (Id) - 18 Character SFDC Id of the Solution to be migrated
    *   **Response:** (String) JSON response of the migration result.

## Legacy Migration

Legacy Migration strategies supported by Solution Management are:

1.  Subscription Based Migration using Orders and Subscriptions Service
2.  Configuration Based Migration using Configurator Service
3.  Attachment-Based Migration

The following table lists the different migration use cases and which strategy to use:

<table>
<thead>
<tr>
<th>Migration Usecase</th>
<th>Orders and Subscriptions Service</th>
<th>Configurator Service</th>
<th>Attachment Based</th>
</tr>
</thead>
<tbody>
<tr>
<td>New Provide Baskets with Subscriptions and Services</td>
<td>Supported</td>
<td>Supported</td>
<td>Supported</td>
</tr>
<tr>
<td>New Provide Baskets without Subscriptions and Services</td>
<td>Not Supported</td>
<td>Supported</td>
<td>Supported</td>
</tr>
<tr>
<td>Basket with Legacy Order Enrichments</td>
<td>Supported</td>
<td>Supported</td>
<td>Supported</td>
</tr>
<tr>
<td>MACD Basket</td>
<td></td>
<td>Supported</td>
<td>Supported</td>
</tr>
</tbody>
</table>

&lt;page_number&gt;62&lt;/page_number&gt;

---


## Page 63

<table>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Not Supported. The basket will be migrated as a new provide basket, and replaced Product configurations linkages will be lost</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Inflight Basket</td>
    <td></td>
    <td>Not Supported. The basket will be migrated as a new provide basket, and replaced Product configurations linkages will be lost</td>
    <td>Supported</td>
    <td>Supported</td>
  </tr>
  <tr>
    <td>Basket with QBS subscriptions</td>
    <td></td>
    <td>Not Supported. Each Subscription within the quantity group will be migrated to a Configuration with quantity = 1</td>
    <td>Supported</td>
    <td>Supported</td>
  </tr>
</table>

## Migrating Solutions with Subscriptions and Services

Solution Management also supports migrating legacy Solutions with Subscriptions and Services to SMS. It uses Orders and Subscriptions Service to get the subscription data and creates Configurations and Solution Components on Heroku.

The following provides a list of operations that need to be performed to migrate legacy subscriptions to SMS.

*   Import Subscriptions, Services, and Configurations (linked to archived PD).
*   Import Order Enrichment attachment data against Configurations.
*   Create a Solution record (csord__Solution__c) and link the Subscription, Services, and Configurations to it.
*   Initiate migration using the below API with the latest Active Solution definition. The API will perform In-memory MACD with Orders and Subscriptions Service and upgrade PCs to the latest active Product Definition.

*   csmgnt.API_1.migrateSubscriptions(Id solutionId, Id solutionDefinitionId)
    *   Parameters:
        *   solutionId (Id) - 18 Character Id of the Solution to be migrated
        *   solutionDefinitionId (Id) - Id of the Main Solution Definition of the Solution.
    *   Response: (String) JSON response of the migration result. - JSON string

Error rendering macro 'code': Invalid value specified for parameter 'lang'

```json
{
  "data": {
    "jobId": "1",
    "subscriptionCount": "<no of subscriptions being migrated>",
    "status": "finished",
    "message": "Solution migration finished"
  }
}
```

**NOTE:** The Org needs to be provisioned for Orders and Subscriptions Service and the minimum required version of the Orders and Subscriptions TM package is 1.255.

The above migration can also be accomplished using csmgnt.API_1.migrateSolution API. An example would be:

```java
Map<String, String> migrationParameters = new Map<String, String>{
  'solutionId' => 'a1w4K000000gkwoQAA',
  'solutionDefinitionId' => 'a334K000000werQAA',
  'hasSubscriptions' => 'true'
};

csmgnt.API_1.migrateSolution(Map<String, String> migrationParameters);

---


## Page 64

# Migrating Solutions without Subscriptions and Services

Solutions that are created using Sales Console or another sales app, but are not yet Closed Won, can also be migrated using the following API.

```java
Map<String, String> migrationParameters = new Map<String, String>{
    'solutionId' => 'a1w4K000000gkwoQAA',
    'solutionDefinitionId' => 'a334K0000000werQAA',
    'hasSubscriptions' => 'false',
    'basketId' => 'a0e4K00000014oB'
};

cssmgnnt.API_1.migrateSolution(Map<String, String> migrationParameters);
```

*   solutionId should be the 18-character SFDC Id.
*   solutionDefinitionId should also be the 18-character SFDC Id
*   hasSubscriptions should be 'true' when migrating solutions with subscriptions and 'false' when migrating solutions without subscriptions
*   basketId should be the 15-character SFDC Id, and it is not needed when migrating solutions with subscriptions

# Migrating Solutions with Configuration and Solution Definition map

In certain cases, the same Product Definition can be mapped to multiple Solution Definitions. In such setups, to determine which Product Configuration should be migrated under which solution component, the migrateSolution API also accepts a map which keys are configuration IDs and values Solution Definition IDs, which will be used by Heroku to map those migrated configurations under their respective solution definition Ids.

```java
Map<String, String > configurationDefinitionMap = new Map<String, String > {
    'a0h4K0000001fnVQAQ' => 'a334K0000000wetQAA',
    'a0h4K0000001fnkQAA' => 'a334K000000ETgpQAG'
};

Map<String, String> migrationParameters = new Map<String, String>{
    'solutionId' => 'a1w4K000000gkwoQAA',
    'solutionDefinitionId' => 'a334K0000000werQAA',
    'hasSubscriptions' => 'false',
    'basketId' => 'a0e4K00000014oB',
    'configurationSolutionDefinitionMap' => JSON.serialize(configurationDefinitionMap)
};

cssmgnnt.API_1.migrateSolution(Map<String, String> migrationParameters);
```

# Migrating MACD Baskets

Solution Management supports the migration of MACD baskets. When a change type is provided as part of a migration request, the migration will be treated as a MACD basket migration and will use the Configurator Service approach to migrate configurations.

Change type is an optional parameter **changeType** accepted by the SM migration API. The value of this parameter must be either "Inflight" or "Change Request".

&lt;page_number&gt;64&lt;/page_number&gt;

---


## Page 65

Please note that, when the change type is set, **hasSubscriptions** should be set to **false** to ensure that Configurator Service is used for migration.

```java
Map<String, String> migrationParameters = new Map<String, String>{
    'solutionId' => 'a1w4K000000gkwoQAA',
    'solutionDefinitionId' => 'a334K0000000werQAA',
    'hasSubscriptions' => 'false', // optional, will be set to false if changeType is provided
    'changeType' => cssmgnt.Constants.MACD, // or cssmgnt.Constants.INFLIGHT
    'basketId' => 'a0e4K00000014oB',
};
cssmgnt.API_1.migrateSolution(Map<String, String> migrationParameters);
```

## Migrating QBS configurations

With Configurator Service-based migration, QBS configurations are migrated with quantity. It is expected that the request will have the hasSubscription parameter set to false.

In the case of a MACD basket, it is sufficient to send the "changeType" parameter as either "Change Request" or "Inflight". The order enrichments for the configurations are available on the configurations in the form of attachments, the same as it would be for other legacy migrations.

## Migrating Legacy QBS Subscriptions

Solution Management also supports migrating legacy QBS Subscriptions and Services to SMS. The process is similar to the migration of legacy subscriptions, but the quantity configuration should not have a GUID attribute. Migration will assume each subscription as an individual root configuration on the component, with the quantity set to 1 and with Order Enrichment configuration added based on the subscription index if the Order Enrichment component is configured with Match Configuration Quantity set to true.

## Migration via Attachments

Solution Management supports the migration of solutions to Heroku via attachments. It provides the ability to split the main solution attachment (solutionDetails.json) into multiple component attachments to cater to large volumes of configurations.

The component's configurations can be split into multiple component attachments linked to the csord__Solution__c record.

The naming convention for the component attachment is {Component Name}_{Index}. For example, if a component called Mobility has 500 configurations, a good idea might be to split it into three or four attachments:

*   Mobility_0.json
*   Mobility_1.json
*   Mobility_2.json ...

Please note:

1.  The structure of the component attachment is an array of configurations belonging to that component.
2.  Order Enrichment attachments still follow the same standalone Order Enrichment attachment structure and are linked to their Product Configuration record.
3.  When migrating related product Order Enrichments, the corresponding Related Product Configuration Id should be added to the attachment.

&lt;page_number&gt;65&lt;/page_number&gt;

---


## Page 66

Attachment-based migration uses the existing migration API with different parameters, as below.

```java
Map<String, String> migrationParameters = new Map<String, String>();
migrationParameters.put('useAttachments', 'true');
migrationParameters.put('basketId', 'a0e3z000017EO7b');
migrationParameters.put('solutionId', 'a1w3z000001JBqeAAG');

system.debug(API_1.migrateSolution(migrationParameters));
```

Component attachments containing an array of configurations belonging to that component should follow the below attachment structure.

**Attachment Structure:**

```json
[
  {
    "id": "a2s5E000000QV4DQAW",
    "name": "Dedicated Internet Access Solution",
    "replacedConfigurationId": "a2s5E000000QUxTQAW",
    "guid": "16109578-2f7d-3f79-71cb-7358a9751ae9",
    "componentId": "a224L00000V9UUQA0",
    "relatedProductConfigurations": [Configuration, Configuration, ..]
    "quantity": 1,
    "status": "Valid",
    "sequence": 0,
    "attributes": [
      {
        "name": "Change Type",
        "value": "",
        "displayValue": null,
      }
    ]
  }
]
```

**Configuration data:**

*   String id - Commercial Configuration Id
*   String guid - Configuration GUID
*   String name - Name of Configuration
*   String status - Status of configuration (Configurator) - e.g. in Error or Valid
*   String componentId - Product Option Id
*   String replacedConfigurationId - Replaced Configuration Id, in case this Configuration is already a change Configuration
*   List<Attribute> attributes - List of Attributes
*   List<Configuration> relatedProductConfigurations - List of Related Product Configurations
*   Integer quantity - configuration quantity
*   Integer sequence - sequence

**Attribute data:**

&lt;page_number&gt;66&lt;/page_number&gt;

---


## Page 67

*   String name - Name of the attribute
*   String value - Attribute value
*   String displayValue - Display value of an attribute

Wrapper classes can be found in the cssmgnt.ComponentAttachment Apex class.

## Solution Upgrade

Just like with Product Definitions, Solution Definitions can be upgraded over time. A Solution consists of multiple connected Solution Definitions. Each Solution Definition typically has links to a particular Product Definition and UI Schema (JSON Data).

There are a few possible scenarios of what can happen:

1.  The Solution template is completely archived and replaced (consists of all scenarios listed below)
2.  The Solution Definition is added (e.g. a new component is added to one Solution)
3.  The Solution Definition is removed (e.g. one component is removed)
4.  The Solution Definition details are changed (min/max/description/product definition etc.)
5.  The Solution Definition JSON Schema is changed (new attributes are added, some attributes are changed or deleted etc.)
6.  The Order Enrichment changed (a new Order Enrichment Association is created or an existing Order Enrichment association record is edited etc.)
7.  The Order Enrichment schema changed (new Order Enrichment Attributes are added, existing attributes are deleted or changed etc.)

In all these possible scenarios, the existing solutions which are created from the old version of a solution template should be upgraded to the current active version of the solution template.

## Upgrade using API

Solution Management exposes an API cssmgnt.API_1.upgradeSolution(Id solutionId, Id basketId), which does a callout to the upgrade endpoint on Solution Management Service to upgrade the Solution and its configurations to the current version of the solution template. Please refer to the Apex API Documentation section, to learn more about the API, its parameters and return type.

## UI Based Upgrade

When loading the Solution Console UI for a basket with archived Solutions, the UI will no longer crash with a console error message, but rather will present a prompt for the user to perform an upgrade of archived Solutions on the basket to load it completely. On clicking upgrade, the UI will perform a Solution Upgrade OOTB for those archived Solutions and reload the basket successfully.

## T-52387 : Upgrade on MACD

Solution Management now supports the upgrade of MACD Solutions. This is controlled by a custom setting upgrade_solution_on_MACD__c on SM options. When this setting is true, the MACD Solution will be automatically upgraded to the latest active solution template when MACD is initiated from the OOTB Change Solution buttons on Solution or Subscription.

## Defining Business Logic

&lt;page_number&gt;67&lt;/page_number&gt;

---


## Page 68

The Solution Console offers several ways of validating each Solution:

1. Required Attributes
2. Min / Max rules on each Component
3. Custom Regular Expression validation against each Attribute
4. Executing CPQ rules using the Configurator Service on Save
5. Custom JS Rules invoked via a Custom Plugin

Attribute and Component validations can be found in JSON Schema Setup and Solution Setup of this User Guide, CPQ rule execution will create Product Configurations in the Product Basket and any validations will be displayed in the Solution Console as well. This part of the rules will not be covered here but it is recommended to try and use those as much as possible for single configuration validations.

For cross-product rules, a custom JS plugin can be written.

## Custom Plugins

For modelling business rules, Solution Management supports a UI Plugin and Solution Component Plugins. Only one UI Plugin should be registered for a whole Basket and there can be any number of Business Plugins registered for a Solution Template.

### Loading custom plugins

To register a plugin, the plugin JS file should be stored as a static resource and referenced in CS Util JSON settings. To do that, navigate to Setup -> Custom Settings -> JSON settings (csutils) -> create new

*   name - CustomResource/SCEditor/{custom name}
*   value - {"type":"js","path":"{name of static resource}"}

### Business Plugins

To know more about registering Business plugins and implementing various hooks supported, please refer to the SM Module JS Documentation.

### UI Plugin

This section contains information on Registering UI plugins and their supported hooks.

### How to register a UI Plugin

A UI plugin should be registered only once. If multiple plugin files with a registration code are loaded the last loaded file will be used.

When the Solution console is ready it will fire the "SolutionConsoleReady" event which can be used to add /register plugins. The Plugin is registered by overwriting the hooks in the CS.SM.UIplugin property and then calling the CS.SM.registerUIPlugin() function.

```javascript
if (!CS || !CS.SM) {
    throw Error('Solution Console Api not loaded?');
}

window.document.addEventListener('SolutionConsoleReady', function () {
```
&lt;page_number&gt;68&lt;/page_number&gt;

---


## Page 69

javascript
if (CS.SM.registerUIPlugin) {
    CS.SM.UIPlugin.alterAlertMessage = async function (message, type) { return { message, type }; };

    // Override all the UI hooks from the section below
    CS.SM.registerUIPlugin();
}
```

## UI Plugin Hooks

*   **buttonClickHandler** - To define what happens when a custom button is clicked. The button settings are provided in the hook so, based on the id of the button, different actions can be defined. It's important to return a promise which resolves with URL string for iFrame and redirect type buttons. For action buttons, return an empty promise.
    *   `function(buttonSetting)`
        *   `buttonSetting (Object): Settings object with the following properties: id, type, label, configurationGuid, selectedGuids`
*   **buttonIframeClosed** - Allows doing something once the iFrame modal dialog is dismissed
    *   `function(dialogResult, buttonSetting)` - Note that for now the dialog result is always null/undefined
*   **beforeImport**
    *   `function(component, fileData)`
        *   `component (Solution) where the configurations are being imported`
        *   `fileData (Object) The result of the parsed Excel file`
*   **afterImport**
    *   `function(component)`
        *   `component (Solution) where the configurations are being imported`
*   **beforeNavigate** - This allows doing something before navigating to a new Component.
    *   `function(currentComponent, previousComponent)` - The function should resolve with an object which has properties 'allow' and 'message'. If allow is set to false then the navigation will be rejected and if messages are set then a toaster message will be displayed. e.g. Promise.resolve({allow: false, message: 'Reason for not navigating'})}
*   **afterNavigate** - This allows performing some actions after the navigation is completed.
    *   `function(currentComponent, previousComponent)` - Should return a resolved promise once the actions have been performed.
*   **beforeAOMUiInitialized** - This allows performing some actions before the AOM UI is initialized.
    *   `function(component, configuration, aomData)` - Should return modified aomData.

### Sample Addon payload

```javascript
const aomData = {
    addonList: [
        {
            id: 'a114L000000qKhJQAU',
            name: 'Generic AO A',
            recurringPrice: 9,

---


## Page 70

json
quantity: 1,
productDefinitionName: '',
relatedProductName: 'Generic',
association: {
    id: 'a1K4L000000VOarUAG',
    groupName: 'Default',
    max: 9999,
    min: 1
},
showInUi: true
},
{
id: 'a114L000000qKhJQAY',
name: 'Generic AO B',
recurringPrice: 9,
quantity: 1,
productDefinitionName: '',
relatedProductName: 'Generic',
association: {
    id: 'a1K4L000000VOLIUAW',
    groupName: 'Default',
    max: 9999,
    min: 1
},
showInUi: true
}
],
processedAOMData: {
    Generic: {
        defaultAddons: [],
        allAddons: [
            {
                id: 'a114L000000qKhJQAU',
                name: 'Generic AO A',
                recurringPrice: 9,
                quantity: 1,
                productDefinitionName: '',
                relatedProductName: 'Generic',
                association: {
                    id: 'a1K4L000000VOarUAG',
                    groupName: 'Default',
                    max: 9999,
                    min: 1
                },
                showInUi: true
            },
            {
                id: 'a114L000000qKhJQAY',
                name: 'Generic AO B',
                recurringPrice: 9,
                quantity: 1,
                productDefinitionName: ''
            }
        ]
    }
}
```
&lt;page_number&gt;70&lt;/page_number&gt;

---


## Page 71

json
relatedProductName: 'Generic',
association: {
    id: 'a1K4L000000VOLIUAW',
    groupName: 'Default',
    max: 9999,
    min: 1
},
showInUi: true
},
addonsByGroup: {
    Default: {
        name: 'Default',
        min: 1,
        max: 9999,
        addons: [
            {
                id: 'a114L000000qKhJQAU',
                name: 'Generic AO A',
                recurringPrice: 9,
                quantity: 1,
                productDefinitionName: '',
                relatedProductName: 'Generic',
                association: {
                    id: 'a1K4L000000VOarUAG',
                    groupName: 'Default',
                    max: 9999,
                    min: 1
                },
                showInUi: true
            },
            {
                id: 'a114L000000qKhJQAY',
                name: 'Generic AO B',
                recurringPrice: 9,
                quantity: 1,
                productDefinitionName: '',
                relatedProductName: 'Generic',
                association: {
                    id: 'a1K4L000000VOLIUAW',
                    groupName: 'Default',
                    max: 9999,
                    min: 1
                },
                showInUi: true
            }
        ]
    }
}
};
```
&lt;page_number&gt;71&lt;/page_number&gt;

---


## Page 72

javascript
e.g. {{javascript CS.SM.UIPlugin.beforeAOMUiInitialized = function(component, configuration, aomData) {
const firstAddon = aomData.addonList[0]; firstAddon.showInUi = false; // To hide the addon return aomData; }}}
```

* alterAlertMessage - Allows all alert messages to be intercepted and changed or cancelled.
    * function alterAlertMessage(message, type) - the message is the string which will be displayed in the toaster and the type decides the template of the toaster message. The function must return a promise which resolves as false if the alert must be muted or an object with properties message and type. e.g. Promise.resolve({ message, type });
* It is important to note that you should either override this hook in the default plugin or define this hook only in one plugin (other than default). If there are multiple plugins then the first instance of the plugin with the implementation of this hook will be executed. Others will be ignored.
* onCustomAttributeFormat - Invoked when a custom attribute is rendering in the Details pane. Allows drawing the custom attribute formatter. If an empty value is returned, by default an Edit button will be displayed without any custom formatting.
    * function()
* onCustomAttributeEdit - Invoked after the custom attribute modal window is open. Allows drawing custom attribute UI and behavior.
    * function(solutionName, componentName, configurationGuid, attributeName)
* onCustomAttributeClose - Invoked before the custom attribute modal window is closed. Needs to return Promise.resolve(true) or any other data to close the custom attribute modal. Returning Promise.resolve(false) will cause the UI to stay open.
    * function(solutionName, componentName, configurationGuid, attributeName)

## Custom Events

There are several custom events dispatched from the Solution Console UI which can be used to listen to the scripts.

1.  SolutionConsoleUiReady - Fired when the Angular app is loaded but the Solution Manager is not yet registered
2.  SolutionConsoleApiReady - Fired when the Solution Console API service is initialized
3.  SolutionConsoleReady - Fired after the remote services have been registered and the Solution Manager is initialized. The event detail will contain the Solution Manager object
4.  SolutionConsoleAppReady - Fired when the Solution Console App is Ready and the Basket is loaded with the templates and solutions if any
5.  CustomComponentReady - Fired When a custom component is initialized and available in the HTML Domain. The event details contain the component and solution details. (The component is initialized when its first navigated to, not when the Solution is loaded)
6.  SolutionSetActive - Fired When a Solution is set active. The event details contain the active Solution object
7.  OrderEnrichmentTabLoaded - Fired when the Order Enrichment tab is loaded. The event data provides: solutionId, schemaName, configurationGuid and orderEnrichments
8.  BasketSetActive - Fired after basket is loaded and before selecting a solution.

```javascript
window.document.addEventListener('SolutionConsoleAppReady', function(event) {

---


## Page 73

javascript
console.log(event.detail);
}, false);
```

## Custom Remote Action

Solution Management provides an Apex interface to allow JS Plugins to execute custom remote actions from the UI to fetch SFDC data via Apex.

An example of how to set up a class with custom remote action:

```apex
global with sharing class CustomRemoteActionExample implements cssmgnt.RemoteActionDataProvider {

    @RemoteAction
    global static Map<String, Object> getData(Map<String, Object> inputMap) {
        System.debug('Input parameters received ' + inputMap);
        Map<String, Object> result = new Map<String, Object>();
        // Perform logic and put relevant data to result
        return result;
    }
}
```

To execute the above remote action from the JS Plugin:

```javascript
basket.performRemoteAction( 'CustomRemoteActionExample' , { 'key': value } )
    .then( data => console.log( data ) );
```

## Custom Observers

Solution Management exposes a few Observable interfaces that can be used to implement custom observers and execute custom code on certain actions. To register an observer class to be executed, create one entry in cssmgnt Observer metadata (Observer__mdt) with the allowed Observable Name and className.

Observers implementing AsyncSMJobObserverHandler interface have to implement its execute method. Execute method has a map as an input parameter with the following keys:

*   response: JSON type required argument which is stringified. Its data depends on an observable name
*   status: String type required argument whose value is success or failed depending on an outcome of an executed task
*   basketId: String type optional argument whose value is ID of a basket
*   solutionId: String type optional argument whose value is ID of a solution
*   jobId: String type optional argument
*   jobType: String type optional argument.

Optional key-value pairs of this map are populated (or are not) depending on an observable name.

### Product Catalogue Filter Observer

&lt;page_number&gt;73&lt;/page_number&gt;

---


## Page 74

**Observable Name : filterCatalogue**

It is possible to filter available Solution Templates by implementing a product catalogue filter observer. The observer class should implement ProductCatalogueFilter interface and override its filter. The filter function gets the list of solution templates to filter. Please note that the params is optional and will be passed only if API is called in the context of some Basket.

```java
global with sharing class CustomProductCataogFilter
    implements cssmgnt.ProductCatalogueFilter {

    public List<cssmgnt.SolutionComponent> filter(
        List<cssmgnt.SolutionComponent> definitions,
        String params
    ) {
        // Perform Filtering Logic
        return definitions; // Filtered
    }
}
```

Only one filterCatalogue observer with the least execution order will be executed, even if multiple filterCatalogue observers are registered.

**Submit Solution Observer**

**Observable Name : afterSubmitSolution**

It is possible to execute custom business logic after the Solution Submit process is completed. The observer class should implement the AfterSubmitSolutionHandler interface and override its execute function. The execute method gets the Basket Id and Solution Id of the current submitted Solution Job.

An example of how to set up a custom Submit Solution Observer:

```java
global with sharing class CustomProductCataogFilter
    implements cssmgnt.AfterSubmitSolutionHandler {

    public String execute(String basketId, String solutionId) {
        // Custom Implementation
        return 'success';
    }
}
```

More than one afterSubmitSolution observer can be registered and they will be executed based on the execution order configured in the observer metadata.

**After Change Basket Created Observer**

**Observable Name : afterChangeBasketCreated**

It is possible to execute custom business logic after the MACD change basket is created. The observer class should implement the AfterChangeBasketCreated interface and override its execute function. The execute method gets the Basket Id, Replaced Solution Id, and Solution Id.

An example of how to set up a custom Submit Solution Observer:

&lt;page_number&gt;74&lt;/page_number&gt;

---


## Page 75

java
global with sharing class AfterChangeBasketTestObserver
    implements cssmgnt.AfterChangeBasketCreated {

        public String execute(String basketId, String oldSolutionId, String newSolutionId) {
            // Custom Implementation
            return 'success';
        }
    }
```

**Generate Order Enrichment Delta Observer**

**Observable Name :** `afterGenerateOeDelta`

This observer should be used when using async API to generate order enrichment delta for the MACD basket. The `cssmgnt.API_1.generateOEDelta()` returns a job Id when using async mode and when this job finishes processing the request it will trigger the observer with the delta payload.

An example of how to set up a custom Generate Order Enrichment Delta Observer:

```java
global with sharing class TestAsyncSMJobObserver implements cssmgnt.AsyncSMJobObserverHandler {
    public String execute(Map<String, Object> inputMap) {
        // response contains stringified Order Enrichment delta object.
        String response = (String) inputMap.get('response');
        // Job id which processed the request
        String jobId = (String) inputMap.get('jobId');
        // jobType == 'order enrichment delta'
        String jobId = (String) inputMap.get('jobId');
        // status will be either 'success' or 'failed'
        String status = (String) inputMap.get('status');
        // the MACD basket id
        String status = (String) inputMap.get('basketId');
        return 'all good';
    }
}
```

**After MACD Solution Created Observer**

**Observable Name :** `afterMacdSolutionCreated`

It is possible to execute custom business logic after a MACD solution is created. The observer class should implement AsyncSMJobObserverHandler interface and implement its execute function. The execute function gets the Map object as an input parameter in which there are response, status, basketId, and solutionId. The response is a JSON object with the following keys:

*   originalBasketId: ID of the original basket
*   originalSolutionId: ID of original solution
*   error: error message (sent only if the status is failed)

```java
global with sharing class AfterMacdSolutionCreatedObserver
    implements cssmgnt.AsyncSMJobObserverHandler {

---


## Page 76

java
String execute(Map<String, Object> params) {
    // Custom Implementation
    return 'success';
}
```

**After Migrate Solution Finished Observer**

**Observable Name :** afterMigrateSolutionFinished

It is possible to execute custom business logic after a solution migration is finished. The observer class should implement AsyncSMJobObserverHandler interface and implement its execute function. The execute function gets the Map object as an input parameter in which there are response, status, basketId, solutionId, jobId, and jobType. The response is a stringified instance of SolutionMigrationJobStatus class.

```java
global with sharing class AfterMigrateSolutionFinishedObserver implements cssmgnt.AsyncSMJobObserverHandler {

    global String execute(Map<String, Object> params) {
        // Custom Implementation
        return 'success';
    }
}
```

**After Submit Solution Observer**

**Observable Name :** runSubmitSolutionObservers

It is possible to execute custom business logic after a solution is submitted. The observer class should implement AsyncSMJobObserverHandler interface and implement its execute function. The execute function gets the Map object as an input parameter in which there are response, status, basketId, solutionId, jobId, and jobType. The response is a stringified instance of SubmitSolutionJobStatus class.

**NOTE:** This observable already exists and if it is implemented the other way (with other interfaces) it should still work the same as it did.

```java
global with sharing class AfterSubmitSolutionObserver implements cssmgnt.AsyncSMJobObserverHandler {

    global String execute(Map<String, Object> params) {
        // Custom Implementation
        return 'success';
    }
}
```

**After Upgrade Solution Finished Observer**

**Observable Name :** afterUpgradeSolutionFinished

&lt;page_number&gt;76&lt;/page_number&gt;

---


## Page 77

It is possible to execute custom business logic after upgrade solution is finished asynchronously. The observer class should implement AsyncSMJobObserverHandler interface and implement its execute function. The execute function gets the Map object as an input parameter in which there are status, correlationId, basketId, solutionId and response which contains jobId, jobType, items, failedItems

```apex
global with sharing class AfterUpgradeSolutionFinishedObserver implements cssmgnt.AsyncSMJobObserverHandler {

    global String execute(Map<String, Object> params) {
        // Custom Implementation
        return 'success';
    }
}
```

## Creating Custom UI

It is possible to build a custom UI on top of the CSSMGNT APIs. In order to do this, a new VisualForce page is required which will load the CSSM API Component.

An example of one such page:

```html
<apex:page>
    <cssmgnt:SolutionConsoleAPI appMode="true" />
</apex:page>
```

This will load all CS.SM APIs and enable you to work with the Solution Management codebase.

**Important:** This page will not load custom static resources with business logic in it. There are two ways of achieving the same:

1.  Using CS Utils package
    *   you can add the following `<csutil:CustomResources resources="{ ! commonContainerPageResources }" />` to the page in order to load custom plugins registered for it
    *   This requires double entries in CS Util JSON settings (one for SCEditor and one for custom page)
2.  Adding static resources directly to the page

## User Journey API Flow

The following diagram shows the APIs calls required to implement one simple user journey. For details on each of the API calls, please refer to the API Documentation section in this user guide, and also to the SM Module JS API Documentation.

&lt;page_number&gt;77&lt;/page_number&gt;

---


## Page 78

mermaid
flowchart TD
    A(( )) --> B{Basket exists?}
    B -- No --> C[loadBasket]
    C -- Loads basket contents, all solutions and generates Solution Templates and Site product templates --> D[createSolution]
    B -- Yes --> D
    D -- API accepts Solution Template id and creates a new Solution in the basket which is created at this point. Basket creation should be handled by the hosting implementation. Components with min = 1 and max = 1 are by default configurations created, otherwise select components to have configuration that something is required or not --> E[addConfigurations]
    E -- Creates new configuration for same Component. It is possible to set default attribute values for the new Configurations in one API call. It can be called from manual interaction or driven by some other business logic --> F[getActiveSolution]
    F -- Returns all details of currently active solution which is used to get all details around Components and configurations which are required. All Site and Related Products + All Solutions related to this solution + L8 --> G{Requires new Configuration?}
    G -- Yes --> H[updateConfigurationAttributes]
    H -- The API is called when UI interactions happens which requires setting values. It can be called from manual interaction or other APIs e.g. getting product from other components and/or getting L8 config values before saving update --> I{Requires attribute updates?}
    I -- Yes --> J{Add Related Products?}
    J -- Yes --> K[addRelatedProducts]
    K -- This will add particular related configuration. After its added it can be used to interact with those configs e.g. update attributes --> F
    J -- No --> F
    I -- No --> F
    G -- No --> F
    F --> L[updateSolution]
    L -- The API is called when UI interactions happens which requires setting values. It can be called from manual interaction or other APIs e.g. getting product from other components and/or getting L8 config values before saving update --> M[saveSolution]
    M -- Once the journey is finished this API can be called to save all related configurations in Hosting Rule engine. It can also be called at any time during the journey in the middle of the journey --> N((( )))
```

# JS API Documentation

This section outlines available APIs in CS.SM namespace. Please refer to the Solution Management Module JS API documentation for all the other APIs related to the solution, configuration, relatedProducts, and attribute objects.

## Basket and Solution APIs

1.  **API: CS.SM.getSolutionManager()**
    *   Description: Returns the Solution Manager object which hosts all the Baskets and Solutions.
    *   Parameters: None
    *   Response: `solutionManager (SolutionManager)`: Solution Manager which was initialized when the page was loaded along with the basket.
    *   Example: `const solutionManager = CS.SM.getSolutionManager();`
    *   Is Async: No
2.  **API: CS.SM.getActiveSolution()**
    *   Description: Returns the Solution which is set as active using the UI or setActiveSolution() API
    *   Parameters: None
    *   Response: `solution (Solution)`: Solution which has been set as active.
    *   Example: `const activeSolution = await CS.SM.getActiveSolution(); console.log(activeSolution.components);`
    *   Is Async: Yes
3.  **API: CS.SM.getActiveComponentId()**
    *   Description: Returns the Id of the component/tab which was set as active in the UI.
    *   Parameters: None
    *   Response: `componentId (string)`: Id of the component which has been set as active in the UI
    *   Example: `const activeSolution = await CS.SM.getActiveSolution(); const activeComponentId = await CS.SM.getActiveComponentId(); console.log(activeSolution.components[activeComponentId]);`
    *   Is Async: Yes
4.  **API: CS.SM.getCurrentSolutionId()**
    *   Description: Returns the Id of the Solution which has been set as active.
    *   Parameters: None
    *   Response: `solutionId (string)`: Id of the active Solution
    *   Example: `const solutionManager = CS.SM.getSolutionManager(); const basketId = await CS.SM.getActiveBasketId(); console.log(solutionManager.baskets[basketId]);`
    *   Is Async: Yes
5.  **API: CS.SM.getActiveBasketId()**
    *   Description: Returns the Id of the currently active Basket.
    *   Parameters: None
    *   Response: `basketId (string)`: Id of the active Basket

&lt;page_number&gt;78&lt;/page_number&gt;

---


## Page 79

* Example: const solutionManager = CS.SM.getSolutionManager(); const basketId = await CS.SM.getActiveBasketId(); console.log(basketId);
* Is Async: Yes

6. API: CS.SM.getActiveBasket()
* Description: Returns the currently active Basket.
* Parameters: None
* Response: basket (Basket): Active Basket
* Example: const basket = await CS.SM.getActiveBasket(); console.log(basket);
* Is Async: Yes

7. API: CS.SM.setActiveSolution(solutionId)
* Description: Set the Solution as active
* Parameters: solutionId (string): Id of the Solution which needs to be set as active
* Response: solution (Solution): Solution which has been set as active.
* Example: const activeSolution = await CS.SM.setActiveSolution('a1l1t0000002UvU'); console.log(activeSolution.components);
* Is Async: Yes

8. API: CS.SM.loadBasket(basketId)
* Description: Load/Reload the Basket. If the currently active Basket Id is provided then it should refresh the Basket.
* Parameters: basketId: Id of the Basket which needs to be loaded
* Response: basket (Basket): Basket which was loaded or refreshed
* Example: const basket = await CS.SM.loadBasket('a1l1t0000001MuU'); console.log(basket);
* Is Async: Yes

9. API: CS.SM.setBasketLockOnComponent()
* Description: Sets a commercial lock on a given component (commercial configurations cannot be edited, new commercial configurations cannot be added)
* Parameters: componentName (string) - name of the component value (boolean) - true/false
* Response: component (Solution): Returns the component
* Example: await CS.SM.setBasketLockOnComponent('Site', true);
* Is Async: Yes

10. API: CS.SM.getBasketLockOnComponent
* Description: Gets the value of the commercial lock on a given component
* Parameters: componentName (string)- name of the component
* Response: lock (Boolean): Returns the value of the lock
* Example: CS.SM.setBasketLockOnComponent('Site')
* Is Async: Yes

## Order Enrichment APIs

1. API: CS.SM.getOELockOnComponent()
* Description: Get the value of the order enrichment lock on a given component
* Parameters: oeName (string): Name of the Order Enrichment component
* Response: Returns the value of the lock
* Example: CS.SM.getOELockOnComponent('OE Tab Name').then( result => console.log(result ));
* Is Async: Yes

2. API: CS.SM.setOELockOnComponent()

&lt;page_number&gt;79&lt;/page_number&gt;

---


## Page 80

*   Description: Sets an order enrichment lock on a given component (Order Enrichment configurations cannot be edited, new Order Enrichment configurations cannot be added)
*   Parameters: oeName (string): Name of the Order Enrichment component or the commercial component. If commercial component, then all Order Enrichment tabs for commercial configurations are locked/unlocked. If Order Enrichment component, all Order Enrichment tabs are locked/unlocked across the solution. value (boolean): true/false
*   Response: Returns the Order Enrichment component
*   Example: CS.SM.setOELockOnComponent('OE Tab Name', true).then(result => console.log(result));
*   Is Async: Yes

3. API: CS.SM.setOEtabsToLoad()
*   Description: Sets a list of visible Order Enrichment tabs for a specific commercial configuration
*   Parameters: mainComponent (string): name of the commercial component mainConfigGuid (string): GUID of the commercial configuration tabNames (string): List of order enrichment names that should be visible for a given configuration. An empty list won't show any tabs. An undefined value will show all available tabs.
*   Response: Returns the main configuration
*   Example: CS.SM.setOEtabsToLoad('Site', '075b6aab-3f7b-3b53-a35b-40cdb10d402c', ['OE tab name']).then(result => console.log(result));
*   Is Async: Yes

4. API: CS.SM.getOEtabsToLoad()
*   Description: Gets a list of visible Order Enrichment tabs for a specific commercial configuration
*   Parameters: mainComponent (string): Name of the commercial component mainConfigGuid (string): GUID of the commercial configuration
*   Response: Returns a list of visible Order Enrichment tabs
*   Example: CS.SM.getOEtabsToLoad('Site', '075b6aab-3f7b-3b53-a35b-40cdb10d402c').then(result => console.log(result));
*   Is Async: Yes

## Solution Console Journey APIs

1. API: CS.SM.navigateToComponent
*   Description: Allows to navigate to a step/component in the journey if the component is valid and not disabled.
*   Parameters: skipHooks: Navigation fires beforeNavigate and afterNavigate hooks. If set to false it will skip its execution. The default value is false i.e execute hooks
*   Response: The result of the navigation
*   Example: CS.SM.navigateToComponent(true);
*   Is Async: Yes

2. API: CS.SM.navigateToNextComponent
*   Description: Will navigate to the next valid step/component
*   Parameters: skipHooks: Navigation fires beforeNavigate and afterNavigate hooks. If set to false it will skip its execution. The default value is false i.e execute hooks
*   Response: The result of the navigation
*   Example: CS.SM.navigateToNextComponent(true);
*   Is Async: Yes

3. API: CS.SM.navigateToPreviousComponent
*   Description: Will navigate to the previous valid step/component
*   Parameters: skipHooks: Navigation fires beforeNavigate and afterNavigate hooks. If set to false it will skip its execution. The default value is false i.e execute hooks

&lt;page_number&gt;80&lt;/page_number&gt;

---


## Page 81

*   Response: The result of the navigation
*   Example: CS.SM.navigateToPreviousComponent(true);
*   Is Async: Yes

4. API: CS.SM.performRemoteAction
    *   Description: Used to target a custom remote action defined on Salesforce Org. For a provided class name and a map of key values, we can fetch data from SF.
    *   Parameters:
        *   lookupClassName: string - The name of the class which will return the lookup data
        *   inputMap: Object - Simple key-value dictionary object.
    *   Response: Promise which is resolved with the response from the implement remote action in the class.
    *   Example: CS.SM.performRemoteAction('BandwidthLookup', { 'speed': 200 })
    *   Is Async: Yes

## Setting APIs

1. API: CS.SM.getLabels
    *   Description: Returns the list of labels available
    *   Parameters:
    *   Response: List of labels
    *   Example: CS.SM.getLabels();
    *   Is Async: Yes

2. API: CS.SM.getAppModeSetting()
    *   Description: Returns if the app is running in API-only mode or UI mode
    *   Parameters:
    *   Response: 'ui' or 'api'
    *   Example: CS.SM.getAppModeSetting();
    *   Is Async: Yes

3. API: CS.SM.getResourceUrl()
    *   Description: Returns the path to the Solution console app resource on Salesforce
    *   Response: Path to Solution console app on Salesforce
    *   Example: CS.SM.getResourceUrl();
    *   Is Async: Yes

4. API: CS.SM.displayMessage()
    *   Description: UI-only API to display a toaster message
        *   message (string): message to be displayed
        *   type (string): 'error', 'info', 'warn'
    *   Response: None
    *   Example: CS.SM.displayMessage('Action was successful', 'info');
    *   Is Async: Yes

5. API: CS.SM.getRegisteredPlugins()
    *   Description: Returns the plugins which are registered with this basket
    *   Response: plugins (Map): Returns an object which is keyed by the name of the plugin.
    *   Example: CS.SM.getResourceUrl().then(plugins => console.log(plugins));
    *   Is Async: Yes

## UI Delegate APIs

NOTE: These UI-only APIs are applicable only for React Version of Solution Console UI

&lt;page_number&gt;81&lt;/page_number&gt;

---


## Page 82

1. API: CS.SM.uiDelegate.displayMessage
    * Description: API to display a toaster message
    * Parameters: - message (string): message to be displayed - type (string): 'error', 'info', 'warn'
    * Response: None
    * Example: CS.SM.uiDelegate.displayMessage('Test Message', 'info');
    * Is Async: Yes
2. API: CS.SM.uiDelegate.rerender
    * Description: API to trigger re-rendering the UI
    * Response: None
    * Example: CS.SM.getAppModeSetting();
    * Is Async: Yes
3. API: CS.SM.uiDelegate.showSpinner
    * Description: API to show/hide spinner in UI
    * Parameter:
        * spinnerState (object):
            * show (Boolean): If set to true, a spinner will be shown in UI. If set to false, a spinner will not be shown in UI.
            * text (string): Text to be displayed under the spinner (optional)
    * Response: None
    * Example: CS.SM.showSpinner({show: true/false, text: 'spinnerText'});
    * Is Async: No

# Apex API Documentation

This section outlines available Apex APIs in the Solution Management package.

## Change Request APIs

1. `cssmgnt.API_1.createChangeRequest(String solutionId)`
    * **Description:**
        * Initiates MACD on the Solution, and creates a MAC Basket (and MAC opportunity if configured in SM Options).
        * Creates a MAC Solution and links it to the MAC Basket
        * If MACD is dependent on Main Component Configuration it clones it and adds it to the MAC Basket. If not, it just creates an empty MAC Basket.
    * **Parameters:**
        * solutionId - Id of the original Solution
    * **Response:** (String) Stringified JSON Map of replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.
2. `cssmgnt.API_1.createMacBasketForSolution(String solutionId)`
    * **Description:**
        * Initiates MACD on the Solution, and creates a MAC Basket.
        * Creates a MAC Solution and links it to the MAC Basket
        * If MACD is dependent on Main Component Configuration it clones it and adds it to the MAC Basket. If not it just creates an empty MAC Basket.
    * **Parameters:**
        * solutionId - Id of the original Solution

&lt;page_number&gt;82&lt;/page_number&gt;

---


## Page 83

*   **Response:** (String) Stringified JSON Map of replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.

3.  **cssmgnt.API_1.createMacOpportunityForSolution(String solutionId)**

    *   **Description:**
        *   Initiates MACD on the Solution, creates a MAC Basket and a MAC Opportunity.
        *   Creates a MAC Solution and links it to the MAC Basket
        *   If MACD is dependent on Main Component Configuration it clones it and adds it to the MAC Basket. If not, it just creates an empty MAC Basket.
    *   **Parameters:**
        *   solutionId - Id of the original Solution
    *   **Response:** (String) Stringified JSON Map of replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.

4.  **cssmgnt.API_1.addSolutionToChange(String targetBasketId, String solutionId)**

    *   **Description:**
        *   An additional Solution can be added to an already created MAC/In-flight Basket using this API.
        *   Creates a MAC Solution and links it to the MAC/In-flight Basket passed to the API
        *   If MACD/In-flight is dependent on Main Component Configuration it clones it and adds it to the MAC Basket. If not, it just creates an empty MAC/In-flight Basket.
    *   **Parameters:**
        *   targetBasketId - Id of the Basket to which the Solution should be added
        *   solutionId - Id of the original Solution
    *   **Response:** (String) Stringified JSON Map of replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.

5.  **cssmgnt.API_1.createInflightRequest(String solutionId)**

    *   **Description:**
        *   Initiates In-flight Change on the Solution, and creates an In-flight Basket.
        *   Creates an In-flight Solution and links it to the MAC Basket
        *   If In-flight Change is dependent on Main Component Configuration it clones it and adds it to the MAC Basket. If not it just creates an empty In-flight Basket.
    *   **Parameters:**
        *   solutionId - Id of the original Solution
    *   **Response:** (String) Stringified JSON Map of replacedSolutionId, targetBasketId, replacedMainConfigurationId, changeType, targetMainConfigurationId.

6.  **cssmgnt.API_1.postSelectiveMACDProcessing(String basketId, String solutionId)**

    *   **Description:**
        *   Executes postProcessing steps after initiating an in-flight or MAC change. To be used in async mode, to connect a configuration with the new MAC Solution and get the main configuration Id.
    *   **Parameters:**
        *   basketId - Id of the MAC/In-flight Basket
        *   solutionId - Id of the new MAC Solution
    *   **Response:** (String) Stringified JSON with message and idMap of old mainConfiguration -> new Main Configuration

7.  **cssmgnt.API_1.createHerokuMACDSolution(Map<String, String> inputMap)**

    *   **Description:**
        *   Does a callout to Solution Management Service, to create a MACD/In-flight Solution synchronously or asynchronously on Heroku based on isAsync input param.
    *   **Parameters:**
        *   Map<String, String> - InputMap should contain the following keys

&lt;page_number&gt;83&lt;/page_number&gt;

---


## Page 84

*   replacedSolutionId -> OldSolutionId
*   targetSolutionId -> newSolutionId
*   targetBasketId -> MAC/in-flight basketId
*   targetMainConfigurationId -> mainConfiguration Id
*   changeType -> Change request or In-flight
*   isAsync (optional) -> Default - false, param to indicate if the change solution has to be created synchronously or asynchronously on Heroku.
*   **Response:** Sync Response: (String) Stringified JSON with true Async Response: (String) Stringified JSON with jobType, jobld, and status. If API failed, stringified JSON contains the error as true and errorMessage

8.  cssmgnt.SolutionMACDController.createHerokuMACDSolution(Map<String, String> inputMap)
    *   **Description:**
        *   Does a callout to Solution Management Service, to create a MACD/In-flight Solution on Heroku. This is by default a synchronous endpoint
    *   **Parameters:**
        *   Map<String, String> - InputMap should contain the following keys
            *   replacedSolutionId -> OldSolutionId
            *   targetSolutionId -> newSolutionId
            *   targetBasketId -> MAC/in-flight basketId
            *   targetMainConfigurationId -> mainConfiguration Id
            *   changeType -> Change request or In-flight
    *   **Response:** (void)

9.  cssmgnt.API_1.validateBasket(String basketId)
    *   **Description:**
        *   Validates if the Basket can be progressed and decomposed to Subscriptions/Services. Used during parallel MACD processes.
    *   **Parameters:**
        *   basketId - Id of the Basket to validate
    *   **Response:** (String) Validation message. If empty, the Basket is valid. If it returns a validation message, then the Basket should be stopped from decomposition, and a new MACD should be initiated from the latest active Solution.

## Solution APIs

1.  cssmgnt.API_1.deleteSolution(String solutionId)
    *   **Description:**
        *   Deletes the Solution components and their configurations from Heroku. Also deletes the csord__Solution__c record from SFDC.
    *   **Parameters:**
        *   solutionId - Id of the Solution to be deleted.
    *   **Response:** (void)

2.  cssmgnt.API_1.deleteSolution(String solutionId, Boolean onlyOnHeroku)
    *   **Description:**
        *   Deletes the Solution components and their configurations from Heroku. Accepts a second parameter to skip deleting the csord__Solution__c record from SFDC.
    *   **Parameters:**
        *   solutionId - Id of the Solution to be deleted.

&lt;page_number&gt;84&lt;/page_number&gt;

---


## Page 85

*   onlyOnHeroku - (Boolean) If true, deletes the Solution only on the Heroku Postgres DB.
*   **Response:** (void)

3.  cssmgnt.API_1.cloneSolution(Id solutionId)
    *   **Description:**
        *   Clones the Solution and its configurations on Heroku, and also clones the csord__Solution__c record on SFDC.
    *   **Parameters:**
        *   solutionId - Id of the Solution to be cloned.
    *   **Response:** (String) Id of the new Cloned Solution.

4.  cssmgnt.API_1.cloneSolution(Id solutionId, Id targetBasketId)
    *   **Description:**
        *   Clones the Solution and its configurations on Heroku, and also clones the csord__Solution__c record on SFDC. The cloned Solution will be linked to the Basket passed as the second parameter.
    *   **Parameters:**
        *   solutionId - 18 Character Id of the Solution to be cloned.
        *   targetBasketId - Id of the Basket to which the cloned Solution should be linked.
    *   **Response:** (String) Id of the new Cloned Solution.

5.  cssmgnt.API_1.upgradeSolution(Id solutionId, Id basketId)
    *   **Description:**
        *   Does a callout to Solution Management Service upgrade functionality, to upgrade the Solution components and their configurations to their current version of the Solution Definition.
    *   **Setup:**
        *   To upgrade solution asynchronously, set run_upgrade_solution_api_in_async_c on SM Options to true.
    *   **Parameters:**
        *   solutionId - 18 Character Id of the Solution to be upgraded.
        *   basketId - 15 Character Id of the Basket, that is linked with the above Solution.
    *   **Sync Response:** (String) JSON response of the upgrade status.
    *   **Async Response:** returns job id of the job created for Upgrading Solution.

6.  cssmgnt.API_1.createSolution(String basketId, String solutionDefinitionId)
    *   **Description:**
        *   Creates a new Solution record to Salesforce and future callout to Solution Management Service to insert Solution to DB, links it with Basket, and attaches solution JSON.
    *   **Parameters:**
        *   basketId - Id of the Basket in which the Solution needs to be created.
        *   solutionDefinitionId - Id of the Solution template, to attach the Solution JSON.
    *   **Response:** (String) Id of the Solution created.

**Configuration APIs**

1.  cssmgnt.API_1.getConfigurations(Id solutionId)
    *   **Description:**
        *   Does a callout to Solution Management Service to get all the configurations for the Solution.
    *   **Parameters:**
        *   solutionId - Id of the Solution.
    *   **Response:** (String) JSON response of Solution configurations.

2.  cssmgnt.API_1.getConfigurations(Id solutionId, List<String> GUIDs)
&lt;page_number&gt;85&lt;/page_number&gt;

---


## Page 86

*   **Description:**
    *   Does a callout to Solution Management Service to get those configurations with GUIDs passed in the second parameter.
*   **Parameters:**
    *   solutionId - Id of the Solution.
    *   guid (List<String>) - List of configuration GUIDs to fetch from Heroku.
*   **Response:** (String) JSON response of Solution configurations.

3.  **updateConfigurations(String SolutionId, List<cssmgnt.ProductProcessingUtility.Configuration> configurations)**

```java
cssmgnt.API_1 api = new cssmgnt.API_1();
api.updateConfigurations(solutionId, configurations);
```

*   **Description:**
    *   Updates configuration attributes on Heroku. As it does not run rules, this API should be used in a safe context. If related product configurations are updated, please ensure that the parent configuration is added to the payload with an empty attribute list.
*   **Parameters:**
    *   solutionId - Id of the Solution.
    *   configurations (List<cssmgnt.ProductProcessingUtility.Configuration>) - List of configurations with attributes to be updated.
*   **Response:** (String) JSON response of configurations updated.

4.  **updateSolutionConfigurations(String SolutionId, List<cssmgnt.ProductProcessingUtility.Configuration> configurations)**

```java
cssmgnt.API_1 api = new cssmgnt.API_1();
api.updateSolutionConfigurations(solutionId, configurations);
```

*   **Description:**
    *   Updates configuration attributes on Heroku. This API does not run plugins or validation rules so the values must be validated by the user before updating configs using this API. If related product configurations are to be updated, please ensure it is in the configuration, in ProductProcessingUtility. The configuration list contains a map with related products which contains the attributes to be updated.
*   **Parameters:**
    *   solutionId - Id of the Solution.
    *   configurations (List<cssmgnt.ProductProcessingUtility.Configuration>) - List of configurations with attributes to be updated.
*   **Response:** (String) JSON Map of success/failed configuration GUIDs
Example:

```java
cssmgnt.API_1 api = new cssmgnt.API_1();

//only root config
String configGuid = '939e616b-dddb-467f-9c01-f28ce5f7b696'; // enter here some
&lt;page_number&gt;86&lt;/page_number&gt;

---


## Page 87

java
config guid
String attributeValue = 'New'; // enter here some attribute value
String displayValue = 'New'; // enter here some attribute display value
String attributeName = 'Status'; // enter here attribute name
String solutionId = 'a1y4L0000012Fd0QAE'; // enter Solution Id 18 characters

List<ProductProcessingUtility.Configuration> configs = new List<ProductProcessingUtility.Configuration>();
ProductProcessingUtility.Configuration config = new ProductProcessingUtility.Configuration();
ProductProcessingUtility.Attribute att1 = new ProductProcessingUtility.Attribute();
config.attributes = new List<ProductProcessingUtility.Attribute>();

config.guid = configGuid;
att1.name = attributeName;
att1.value = attributeValue;
att1.displayValue = displayValue;
config.attributes.add(att1);
configs.add(config);

//relatedProduct with root config
String newConfigGuid = 'f13fdffa-2bcf-4df1-aa1e-87003614501d'; // enter here config guid for root
String attributeValue2 = 'No'; // enter here attribute value for root
String displayValue2 = 'No'; // enter here attribute display value for root
String attributeName2 = 'isSoftDeleted'; // enter here attribute name for root

ProductProcessingUtility.Configuration config2 = new ProductProcessingUtility.Configuration();
config2.guid = newConfigGuid;
config2.attributes = new List<ProductProcessingUtility.Attribute>();
ProductProcessingUtility.Attribute att2 = new ProductProcessingUtility.Attribute();
att2.name = attributeName2;
att2.value = attributeValue2;
att2.displayValue = displayValue2;
config2.attributes.add(att2);

config2.relatedProducts = new Map<String, ProductProcessingUtility.RelatedProduct>();
ProductProcessingUtility.RelatedProduct relatedProduct = new ProductProcessingUtility.RelatedProduct();
String rpConfigGuid = '8a7b126a-6e3a-45c1-ad95-26a9f1dc6cce'; // enter here config guid for relatedProduct
String rpAttributeValue = 'No'; // enter here attribute value for relatedProduct
String rpDisplayValue = 'No'; // enter here attribute display value for relatedProduct
String rpAttributeName = 'Check'; // enter here attribute name for relatedProduct
ProductProcessingUtility.Configuration rpConfig = new ProductProcessingUtility.Configuration();
rpConfig.guid = rpConfigGuid;
rpConfig.attributes = new List<ProductProcessingUtility.Attribute>();
ProductProcessingUtility.Attribute rpAtt = new ProductProcessingUtility.Attribute();
rpAtt.name = rpAttributeName;
rpAtt.value = rpAttributeValue;
```
&lt;page_number&gt;87&lt;/page_number&gt;

---


## Page 88

java
rpatt.displayValue = rpdisplayValue;
rpConfig.attributes.add(rpatt);
relatedProduct.guid = rpConfigGuid;
relatedProduct.configuration = rpConfig;
config2.relatedProducts.put(rpConfigGuid, relatedProduct);
configs.add(config2);

String response = api.updateSolutionConfigurations(
    solutionId,
    configs
);

system.debug(response);
```

5. **cssmgnt.API_1.moveConfigurations (Map&lt;string, Object&gt; moveConfigurationData)**

```java
cssmgnt.API_1.moveConfigurations(moveConfigurationData);
```

*   **Description:**
    *   This API can be used to move configurations into any form of an existing or a new solution with a different solution definition construct as well.
*   **Parameters:**
    *   The argument (**moveConfigurationData**) can have the following properties:
        *   targetBasketId is SFDC record id of the basket which is required and there can be only one running move configurations job for a basket at the time. Duplicate Job creation requests will be rejected.
        *   targetSolutionId is SFDC record id of the solution, on which you want to move the configurations to. It could be a pre-created MACD solution from the latest solution. But the api will not create a MACD solution. It is optional, and if not provided, then api requires targetSolutionDefinitionId of the Main component to create the solution internally, and then move the configurations.
        *   configurations is an array that requires a list of objects that contains information for each configuration to be moved
            *   guid: Guid of the configuration to be moved
            *   solutionId: Source SolutionId of the configuration to be moved
            *   targetComponent Id: This is optional, and can be used in cases where a configuration is moved to a different solution template construct. If this is not provided, the API would try to resolve the solution definitionId by comparing the product definitionId of the configuration.
*   **Response:** (String) Stringified JSON with jobType, jobld and status.

Example:

```java
Map<String, Object> moveConfigurationsData = new Map<String, Object> ();
moveConfigurationsData.put('targetBasketId', 'a0g4L000000vAg0QAE');
moveConfigurationsData.put('targetSolutionId', 'a1y4L000002XwCmQAK');
moveConfigurationsData.put('targetSolutionDefinitionId', 'a224L000000V9UFQA0');

List<Object> configurations = new List<Object> ();
Map<String, Object> configuration = new Map<String, Object> ();

---


## Page 89

java
configuration.put('guid', '2f7f1a17-af55-4bcb-80ab-f1e4e4aa50af');
configuration.put('solutionId', 'a1y4L000002XevVQAS');
configuration.put('targetComponentId', 'a224L000000ss5MQAQ');
configurations.add(configuration);

moveConfigurationsData.put('configurations', configurations);
cssmgnt.API_1.moveConfigurations(moveConfigurationsData);
```

# Order Enrichment APIs

1.  **cssmgnt.API_1.getOEData(List<Id> configIds)**
    *   **Description:**
        *   Does a callout to Solution Management Service to fetch Order Enrichment data for the commercial configuration Ids passed.
    *   **Parameters:**
        *   configIds (List<Id>) - List of commercial configuration Ids
    *   **Response:** (Map<Id, List<ProductProcessingUtility.Component>>) Map of configuration Id - > List of Order Enrichment Component Wrapper class, each with a list of Order Enrichment Configurations.

Solution Management also supports a callable interface for getOEData API.

**Example:**

```java
Callable extension = (Callable) Type.forName('cssmgnt.API_1').newInstance();
String oeData = (String) extension.call('getOEData', new Map<String, Object>{
    'configIds' => new List<Id>(configurationIds)
});
```

1.  **cssmgnt.API_1.createOEData(Map<Id, List<ProductProcessingUtility.Component>> oeMap)**
    *   **Description:**
        *   Does a callout to Solution Management Service to create Order Enrichment data linked to the commercial configuration Ids passed.
    *   **Parameters:**
        *   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
    *   **Response:** (void)

2.  **cssmgnt.API_1.createOEConfigurations(Map<Id, List<ProductProcessingUtility.Component>> oeMap)**
    *   **Description:**
        *   Does a callout to Solution Management Service to create Order Enrichment data linked to the commercial configuration and even to its related products.
    *   **Parameters:**

&lt;page_number&gt;89&lt;/page_number&gt;

---


## Page 90

*   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
*   **Response:** (Map<String, List<String>>) Map of configurationId -> created/updated OEGuids

3.  cssmgnt.API_1.updateOEData (Map<Id, List<ProductProcessingUtility.Component>> oeMap)
    *   **Description:**
        *   Does a callout to Solution Management Service to update Order Enrichment data linked to the commercial configuration Ids passed.
    *   **Parameters:**
        *   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
    *   **Response:** (void)

4.  cssmgnt.API_1.updateOEConfigurations (Map<Id, List<ProductProcessingUtility.Component>> oeMap)
    *   **Description:**
        *   Does a callout to Solution Management Service to update Order Enrichment data linked to the commercial configuration and even to its related products.
    *   **Parameters:**
        *   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
    *   **Response:** (Map<String, List<String>>) Map of configurationId -> created/updated OEGuids

5.  cssmgnt.API_1.deleteOEData (Map<Id, List<ProductProcessingUtility.Component>> oeMap)
    *   **Description:**
        *   Does a callout to Solution Management Service to delete Order Enrichment data linked to the commercial configuration Ids passed.
    *   **Parameters:**
        *   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
    *   **Response:** (void)

6.  cssmgnt.API_1.deleteOEConfigurations (Map<Id, List<ProductProcessingUtility.Component>> oeMap)
    *   **Description:**
        *   Does a callout to Solution Management Service to delete Order Enrichment data linked to the commercial configuration and even to its related products.
    *   **Parameters:**
        *   oeMap (List<ProductProcessingUtility.Component>) - Input map with commercial configuration as key and a list of Order Enrichment components with Order Enrichment configurations as value.
    *   **Response:** (Map<String, List<String>>) Map of configurationId -> deleted OEGuids

7.  cssmgnt.API_1.generateOEDelta (Id newProductBasketId)
    *   **Description:**

&lt;page_number&gt;90&lt;/page_number&gt;

---


## Page 91

* Used to generate Order Enrichment delta report when changes to Order Enrichment are done in the MACD Basket. It compares Order Enrichment data from MAC Basket configuration and their replaced configurations and generates the delta report.
* **Setup:**
    * To generate oe delta asynchronously, set `run_oe_delta_generation_in_async_c` on SM Options to true.
* **Parameters:**
    * newProductBasketId (Id) - Id of the MAC Basket
* **Sync Response:** (Map&lt;Id, String&gt;) Map of basketId -> JSON of Order Enrichment Delta Report
* **Async Response:** (Map&lt;Id, String&gt;) Map of basketId -> String job id for the job on Solution Management service

8. **cssmgnt.generateOEDeltaWithConfigIds(List configIds)**

* **Description:**
    * Used to generate Order Enrichment delta report when changes to Order Enrichment are done in MACD Basket. It compares Order Enrichment data from MAC Basket configurations and their replaced configurations and generates the delta report.
    * Ids of root configuration will generate Order Enrichment delta for the related product too.
* **Parameters:**
    * configIds (List&lt;Id&gt;) - Ids of the configurations in MAC Basket
* **Response:** String job id for the job on Solution Management service

1. **cssmgnt.API_1.fetchOrderEnrichments (List&lt;Id&gt; configurationIds, Map&lt;String, Object&gt; filters)**

* **Description:**
    * Does a callout to Solution Management Service to fetch only non-QBS order enrichments for the passed configurationIds. In addition to a list of configuration Ids, these methods expect an additional map of filters which can be used to reduce the number of records the method is expected to return, allowing the caller to retrieve all expected Order Enrichment configurations in a series of subsequent calls to the same method, varying only the "page" counter.
* **Parameters:**
    * configurationIds (List&lt;Id&gt;) - List of configurationIds
    * filters (Map&lt;String, Object&gt;)
        * Currently supported properties for the filters map are:

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>pageSize</td>
<td>Integer</td>
<td>Maximum number of records returned as a result of a call</td>
</tr>
<tr>
<td>pageNumber</td>
<td>Integer</td>
<td>A required "page" of results (min = 1)</td>
</tr>
</tbody>
</table>

```
- **Response:**
```
```apex
cssmgnt.OEProcessingUtility.FetchOrderEnrichmentResponse = {
    Map&lt;Id, List&lt;cssmgnt.ProductProcessingUtility.Component&gt;&gt; orderEnrichments;
    Map&lt;String, Object&gt; filters;
    Integer totalRecords; // Total number of records found for given filters
}
```

&lt;page_number&gt;91&lt;/page_number&gt;

---


## Page 92

java
cssmgnt.API_1.fetchQbsOrderEnrichments(List<Id> configurationIds, Map<String, Object> filters)
```

*   **Description:**
    *   Does a callout to Solution Management Service to fetch **only** QBS order enrichments for the passed configurationIds. In addition to a list of configuration Ids, these methods expect an additional map of filters which can be used to reduce the number of records the method is expected to return, allowing the caller to retrieve all expected Order Enrichment configurations in a series of subsequent calls to the same method, varying only the "page" counter.
*   **Parameters:**
    *   configurationIds (List<Id>) - List of configurationIds
    *   filters (Map<String, Object>)
        *   Currently supported properties for the filters map are:

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>pageSize</td>
    <td>Integer</td>
    <td>Maximum number of records returned as a result of a call</td>
  </tr>
  <tr>
    <td>pageNumber</td>
    <td>Integer</td>
    <td>A required "page" of results (min = 1)</td>
  </tr>
  <tr>
    <td>qbsIndexFrom</td>
    <td>Integer</td>
    <td>Minimum QBS index for returned QBS Order Enrichments (min = 0)</td>
  </tr>
  <tr>
    <td>qbsIndexTo</td>
    <td>Integer</td>
    <td>Maximum QBS index for returned QBS Order Enrichments</td>
  </tr>
</table>

*   **Response:**

```java
cssmgnt.OEProcessingUtility.FetchOrderEnrichmentResponse = {
  Map<Id, List<cssmgnt.ProductProcessingUtility.Component>> orderEnrichments;
  Map<String, Object> filters;
  Integer totalRecords; // Total number of records found for given filters
}
```

## Solution Migration APIs

1.  **cssmgnt.API_1.addSolutionToDatabase(String basketId, Id solutionId)**

    *   **Description:**
        *   Used to Migrate Solutions that were created before Spring'20 as JSON attachments to Solution Management Service in Heroku.
        *   It also migrates all the Order Enrichment Data that is stored as attachments on the Basket configurations to Heroku.
    *   **Parameters:**
        *   basketId (String) - 15 Character Id of the Basket
        *   solutionId (Id) - 18 Character Id of the Solution to be migrated
    *   **Response:** (String) JSON response of the migration result.

2.  **cssmgnt.API_1.migrateSubscriptions(Id solutionId, Id solutionDefinitionId)**

    *   **Description:**
&lt;page_number&gt;92&lt;/page_number&gt;

---


## Page 93

* Used for legacy migrations, to migrate subscriptions that were not created using Solution Management to Heroku.
* This API leverages Orders and Subscriptions Module Package and Orders and Subscriptions Service to get the subscription-related data and create Solution Configurations on Solution Management Service.

**Parameters:**
* solutionId (Id) - 18 Character Id of the Solution to be migrated
* solutionDefinitionId (Id) - Id of the Main Solution Definition of the Solution.

**Response:** (String) JSON response of the migration result.

3. `cssmgnt.API_1.getSubscriptionMigrationStatus(Id solutionId)`
    * **Description:**
        * Used to get the status of the Migration Job on the Solution
    * **Parameters:**
        * solutionId (Id) - 18 Character Id of the Solution to be migrated
    * **Response:** (cssmgnt.ProductProcessingUtility.SubscriptionMigrationStatusResult)
        Migration status wrapper class that contains status, message, and subscriptionCount.

4. `cssmgnt.API_1.migrateSolution(Map<String, String> migrationParameters)`
    * **Description:**
        * Can be used to migrate solutions (not created via SM) that are not yet Closed Won and do not have subscriptions
        * Can also be used as a replacement for migrateSubscriptions API, to migrate solutions that have subscriptions generated
        * For certain use cases, where the same Product Definition is being reused across multiple Solution Definitions, an additional parameter can be passed while migrating to allow mapping migrated configurations to a particular Solution Definition Id.
    * **Parameters:**
        * migrationParameters (Map<String, String>) - The migration parameters should have the following keys:
            * solutionId - Id of the Solution which needs to be migrated. It needs to be an 18-character SFDC Id.
            * basketId - Id of the Basket the Solution belongs to. It needs to be a 15-character SFDC Id. If migrating with subscriptions, basketId is not required.
            * solutionDefinitionId - Id of the Solution definition the Solution belongs to. It needs to be an 18-character SFDC Id.
            * hasSubscriptions - If 'true' then the Solution will be migrated using Subscriptions. For Solutions in a Basket for which subscriptions are not yet generated, use 'false'. This will migrate the Solution to the target Basket.
            * configurationSolutionDefinitionMap - Map of configurationId - Solution Definition Id. This is optional and to be used if multiple identical Product Definitions are used across multiple Solution Definitions.
    * **Response:** (String) JSON response of the migration result.

## Solution Definition APIs

1. `cssmgnt.API_1.createNewTemplateVersion(Id templateId)`
    * **Description:**
        * Creates a new version of Solution Definition and archives the old version.
    * **Parameters:**
        * templateId (Id) - Id of the main Solution Definition

&lt;page_number&gt;93&lt;/page_number&gt;

---


## Page 94

*   **Response:** (String) Id of the new version of the Solution Definition.

2.  `cssmgnt.SolutionDefinitionEditorController.exportTemplate(Id templateId)`
    *   **Description:**
        *   Exports the Solution Definition and its related Solution Definitions as a JSON
    *   **Parameters:**
        *   templateId (Id) - Id of the main Solution Definition to be exported
    *   **Response:** (String) JSON output of all Solution definitions exported.

3.  `cssmgnt.SolutionDefinitionEditorController.importTemplate(String templateSolutions, Boolean replaceDuplicate)`
    *   **Description:**
        *   Imports the Solution Definitions from JSON, as a new template or by replacing the existing Solution definition.
    *   **Parameters:**
        *   templateSolutions (String) - Exported JSON String of all Solution definitions to be imported
        *   replaceDuplicate (Boolean) - If true, it will replace the existing Solution Definitions and archive the old ones. If false, it will import as a new Solution Definition.
    *   **Response:** (String) JSON output of all Solution definitions imported.

## Heroku Asynchronous Job APIs

1.  `cssmgnt.API_1.getJobStatus(Integer jobId)`
    *   **Description:**
        *   Returns the current status of the job: whether it is completed, running, aborted, etc.,
    *   **Parameters:**
        *   jobId (Integer) - Heroku async-job Id returned in the Heroku callout response.
    *   **Response:** (String) Stringified JSON response of the Job status

2.  `cssmgnt.API_1.getJobResults(Integer jobId)`
    *   **Description:**
        *   Returns the job status and failure information including any error messages for failed jobs.
    *   **Parameters:**
        *   jobId (Integer) - Heroku async-job Id returned in the Heroku callout response.
    *   **Response:** (String) Stringified JSON response of Job Results

3.  `cssmgnt.API_1.abortJob(Integer jobId)`
    *   **Description:**
        *   Aborts the asynchronous job running on Heroku.
    *   **Parameters:**
        *   jobId (Integer) - Heroku async-job Id returned in the Heroku callout response.
    *   **Response:** (String) Stringified JSON response of Job Results

## Miscellaneous APIs

1.  `cssmgnt.API_1.getSolutionManagementUrl()`
    *   **Description:**
        *   Returns the URL for the Solution Management page. This can be used on custom implementations for redirecting to Solution Management UI
    *   **Response:** (String) URL String

&lt;page_number&gt;94&lt;/page_number&gt;

---


## Page 95

*Error processing this page: cannot access local variable 'e' where it is not associated with a value*


## Page 96

# SM Lint Plugins

The Configurator Lint package is used to run validations in Solution Management, where the following plugins are provided to validate setup:

1.  SM Options Plugin
2.  Dispatcher Service Token Plugin
3.  Solution Definition Validation
4.  CFG Compatibility Plugin
5.  JSON Settings Plugin

In order to register a plugin, create a Salesforce Tab for Lint Plugin object (cscfglint__Lint_Plugin__c) and create records as defined in the sections below.

In order to run only Solution Management plugins, other plugins can be temporarily disabled and/or manually deselected in the Lint User Interface. Please refer to Lint documentation for more information on how to interpret errors and warnings.

## SM Options Plugin

This plugin will validate that SM Options custom settings have correctly populated information relevant to SM Service. Specifically, it will check if all custom settings have:

1.  Salesforce Certificate
2.  DS Endpoint
3.  Endpoint

In order to register it, please create a new Lint Plugin record with the following details:

*   Is Active -> true
*   Class Name -> SMSvcieSetupPlugin
*   Name -> SM Options Plugin
*   Invocation Order -> Personal preference, a number to use for list sorting

NOTE: Prefix cssmgt. must be prepended to the Class Name, for example, Class Name -> SMSvcieSetupPlugin must be cssmgt.SMSvcieSetupPlugin

## Dispatcher Service Token Plugin

This plugin will validate that a Dispatcher Service connection is provisioned. It is useful for confirming that the Org in question is successfully connected to Security and Dispatcher Services.

In order to register it, please create a new Lint Plugin record with the following details:

*   Is Active -> true
*   Class Name -> DispatcherServiceGetTokenPlugin
*   Name -> Dispatcher Service Token Plugin
*   Invocation Order -> Personal preference, a number to use for list sorting

## Solution Definition Validation

This plugin will validate that configured Solution Definitions have a valid setup. Usually, errors can happen if data on the org is edited manually instead of by using Solution Designer. The plugin will validate the following:

&lt;page_number&gt;96&lt;/page_number&gt;

---


## Page 97

1. All Solution Definitions have their schema populated
2. Every standard component has GUID and solution Id attributes
3. Every custom component is correctly set up

In order to register it, please create a new Lint Plugin record with the following details:

*   Is Active -> true
*   Class Name -> SolutionDefinitionPlugin
*   Name -> Solution Definition Validation
*   Invocation Order -> Personal preference, a number to use for list sorting

## CFG Compatibility Plugin

This plugin will check if all records of the Configurator Compatibility Options custom setting have the Suppress basket content summary update field set to true. This is important for high volume processing as it can otherwise cause database locks when storing configurations in parallel.

In order to register it, please create a new Lint Plugin record with the following details:

*   Is Active -> true
*   Class Name -> CFGACompatibilityOptionsPlugin
*   Name -> CFG Compatibility Plugin
*   Invocation Order -> Personal preference, a number to use for list sorting

## JSON Settings Plugin

This plugin will validate that the users defined ConcurrencySettings. This is important for high volume processing as it can otherwise cause database locks when storing configurations in parallel.

In order to register it, please create a new Lint Plugin record with the following details:

*   Is Active -> true
*   Class Name -> JSONSettingsPlugin
*   Name -> JSON Settings Plugin
*   Invocation Order -> Personal preference, a number to use for list sorting

&lt;page_number&gt;97&lt;/page_number&gt;