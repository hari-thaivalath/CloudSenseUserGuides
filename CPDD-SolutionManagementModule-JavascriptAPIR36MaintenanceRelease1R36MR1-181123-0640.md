## Page 1

# Solution Management Module - Javascript API R36 Maintenance Release 1 R36 MR1

Javascript API R36 Maintenance Release 1 R36 MR1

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
<td>&lt;img&gt;CloudSense logo&lt;/img&gt; CloudSense Solution Management Module R36 MR1 Javascript API.pdf</td>
<td>Aug 15, 2023 by Jan Hinkelman</td>
</tr>
</tbody>
</table>

## Contents

## Introduction

The CloudSense Solution Management JavaScript API presents a set of operations for Solution Management and abstracts the various Solution Management back-end communication methods available.

Back-end communication options are currently either via Salesforce JavaScript Remoting or a Salesforce Apex REST webservice. In a future release, an alternative back-end service will be provided with enhanced non-functional characteristics and a set of RESTful APIs delivered from Heroku.

By abstracting these back-end services, the JavaScript API enables an application developed using it to be portable, deployed as a Visualforce/Lightning app on Salesforce, an externally hosted app using Apex REST webservices or, in future, an externally hosted app using the Heroku based services.

&lt;page_number&gt;1&lt;/page_number&gt;

---


## Page 2

mermaid
graph TD
    subgraph Browser
        A[UI]
        B[Solution Management JS lib<br>&lt;complex stuff going on here&gt;]
        C[Simple operations talking to the database]
    end

    subgraph Salesforce
        D["REST" API<br>(just loading and saving pre-digested stuff)]
    end

    subgraph Backend
        E["REST" API<br>(just loading and saving pre-digested stuff)]
        F[public OKAPI -> BFF<br>-> private OKAPI]
    end

    A -->|JS API| B
    B --> C
    C --> D
    D -->|Load basket| E
    D -->|Save solution| E
    D -->|Load sol template| E
    E -->|RPC| F
```

# Getting Started

## Installation and usage

Include the cloudsense.cssmgnt.min.js file in a project to be able to use Solution Manager.

On including the library in the project, CS.SM would be available in the global scope.

```html
<script type="application/javascript" src="cloudsense.cssmgnt.min.js"></script>
```

If the library is installed using NPM, then import the SolutionManager from the CSSolutionManagement library.

```javascript
import { SolutionManager } from '@cloudsense/cs-solution-management';
```

Once loaded, Solution Manager can be instantiated and used to load and manage Solutions in the Basket.

&lt;page_number&gt;2&lt;/page_number&gt;

---


## Page 3

javascript
const settings = {};
// Browser
const solutionManager = new CS.SM(restCallback, settings);

// NodeJs
const solutionManager = new SolutionManager(restCallback, {});
```

Multiple solution managers can be instantiated within the same environment.

## Setting up the Rest API Callback

The Solution Manager is agnostic of how it connects to the Salesforce REST endpoint. This is achieved by the user implementing a REST callback which is passed to the Solution Manager. The REST callback accepts a single parameter and returns a promise which resolves into the response which was returned by the REST endpoint. The endpoint would be provided to the user.

Example callback implementation using JSForce library:

&lt;page_number&gt;3&lt;/page_number&gt;

---


## Page 4

javascript
const connectionParams = {
  instanceUrl: 'https://eu99.salesforce.com',
  proxyUrl: 'http://example.com/proxy/'
};

// For Nodejs, either use accessToken or sessionId
// check https://jsforce.github.io/document/#connection
const connectionParams = {
  instanceUrl : 'https://eu99.salesforce.com',
  accessToken : '<your Salesforce OAuth2 access token is here>',
  sessionId : '<your Salesforce session ID is here>'
};

const restManager = new jsforce.Connection(connectionParams);

// Browser
const restCallback = function (payload) {
  // this is just an example. The exact endpoint would be provided.
  const endpoint = '/cssmgnt/api/v1/console/process';

  // For browser
  return new Promise( function (res, rej) {
    const responseHandler = function ( err, result ) {
      if (err) {
        alert('Error while performing the remote action call!');
        console.error('Exception: ', err, endpoint);
        return rej(err);
      }

      if (typeof result === 'string') {
        try {
          result = JSON.parse(result);
        } catch (e) {}
      }

      return res(result);
    };

    this.restManager.apex.post(endpoint, payload, responseHandler);
  });
}

const solutionManager = new CS.SM(restCallback, {});

// NodeJs
const solutionManager = new SolutionManager(restCallback, {});
```

&lt;page_number&gt;4&lt;/page_number&gt;

---


## Page 5

Above is an example of how the restCallback can be implemented using the JSForce library. Any other method or library can be used to connect to the REST endpoint.

# API's

## Solution Manager

Solution Manager is created by instantiating the CS.SM class.

```javascript
const connectionSettings: ConnectionSetting = {
  connectionType: 'callback',
  logging: true
}; // See definition below

// For browser
const solutionManager = new CS.SM(restCallback, connectionSettings);

// For Nodejs
const solutionManager = new CSSolutionManager(restCallback, connectionSettings);
```

## Available interfaces

### ConnectionSetting

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>actions</td>
<td>Record&lt;string, string&gt;</td>
<td></td>
<td>-</td>
</tr>
<tr>
<td>basketId</td>
<td>string</td>
<td></td>
<td>-</td>
</tr>
<tr>
<td>basketStageValue</td>
<td>string</td>
<td></td>
<td>-</td>
</tr>
<tr>
<td>basketChangeType</td>
<td>string</td>
<td></td>
<td>Change type of the Basket</td>
</tr>
<tr>
<td>cacheExpiryLimit</td>
<td>number</td>
<td></td>
<td>TTL value in ms for cached items</td>
</tr>
<tr>
<td>cacheStrategy</td>
<td>CachingStrategy</td>
<td></td>
<td>An instance of the class implementing the @cloudsense/cs-caching-manager/CachingStrategy interface</td>
</tr>
<tr>
<td>connectionType</td>
<td>SFDCConnectionType</td>
<td>Yes</td>
<td>Available values: 'callback', 'visualForceRemoting'</td>
</tr>
<tr>
<td>dispatcherServiceRestEndpoint</td>
<td>string</td>
<td></td>
<td>-</td>
</tr>
<tr>
<td>endpoint</td>
<td>string</td>
<td></td>
<td>-</td>
</tr>
<tr>
<td>includeLogs</td>
<td>Boolean</td>
<td></td>
<td>-</td>
</tr>
</tbody>
</table>

&lt;page_number&gt;5&lt;/page_number&gt;

---


## Page 6

<table>
  <tr>
    <td>labels</td>
    <td>Record&lt;string, string&gt;</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>logging</td>
    <td>Boolean</td>
    <td>Yes</td>
    <td>-</td>
  </tr>
  <tr>
    <td>loginHost</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>macdConfigBatchSize</td>
    <td>number</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>noOfConfigsPerDelete</td>
    <td>number</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>orgId</td>
    <td>string</td>
    <td>Yes</td>
    <td>SFDC ID of the organization the Solution Management is running on</td>
  </tr>
  <tr>
    <td>pricingAggregators</td>
    <td>string[]</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>configsPerSave</td>
    <td>number</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>solutionsPerSave</td>
    <td>number</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>saveInterval</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>sessionId</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>showEditButton</td>
    <td>Boolean</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>solutionTemplatesLastUpdated</td>
    <td>number</td>
    <td></td>
    <td>Timestamp of the Solution Definitions' last update</td>
  </tr>
  <tr>
    <td>productCatalogueLastUpdated</td>
    <td>number</td>
    <td></td>
    <td>Timestamp of the PPDM Data last update</td>
  </tr>
  <tr>
    <td>stagesNotAllowingNegotiation</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>stagesNotAllowingOE</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>useLegacyQbs</td>
    <td>Boolean</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>osNamespace</td>
    <td>string</td>
    <td></td>
    <td>-</td>
  </tr>
  <tr>
    <td>lockConfigurationsInChangeBasket</td>
    <td>Boolean</td>
    <td></td>
    <td>Option to keep configurations in change basket locked</td>
  </tr>
  <tr>
    <td>configPricingBatchSize</td>
    <td>number</td>
    <td></td>
    <td>Number of configurations sent in a single VF remoting call to fetch prices</td>
  </tr>
  <tr>
    <td>catalogueId</td>
    <td>string</td>
    <td></td>
    <td>Default Product Catalogue</td>
  </tr>
  <tr>
    <td>lockConcurrentSolutionSave</td>
    <td>string</td>
    <td></td>
    <td>Setting to lock the basket when same solution is used in two different browsers/tabs</td>
  </tr>
</table>

&lt;page_number&gt;6&lt;/page_number&gt;

---


## Page 7

<table>
  <tr>
    <td>prePageSize</td>
    <td>number</td>
    <td>Number of records fetched via Pricing Service GraphQL Endpoint</td>
  </tr>
  <tr>
    <td>loadTimeStamp</td>
    <td>number</td>
    <td>Time Stamp at which the basket was loaded</td>
  </tr>
  <tr>
    <td>pricingServiceApiVersion</td>
    <td>number</td>
    <td>Pricing Service API version</td>
  </tr>
</table>

## Load Basket

Solution manager can load baskets using the basket Id. All the baskets loaded are saved in memory for editing. On load, the basket is initialized with Solution Templates and Solutions, if any were added.

*   **Function** - loadBasket( basketId, setActive, skipPricingUpdate )
*   **Parameters**
    *   basketId: string - The Salesforce Id of the basket to be loaded
    *   setActive: Boolean (Optional) - Default is true. It sets the basket as active.
    *   skipPricingUpdate: Boolean (Optional) - Default is false. It loads the basket without updating the price.
*   **Return** - Promise which will resolve into a basket

```javascript
solutionManager.loadBasket( "a0c1t000000BpuF", false )
  .then( basket => console.log( basket ) );
```

## Get Active Basket Id

Returns the Id of the basket which was set as active.

*   **Function** - getActiveBasketId()
*   **Return** - Id (string) of the active basket, else an empty string

```javascript
const basketId = solutionManager.getActiveBasketId();
console.log(basketId);
```

## Get Baskets

Returns the list of baskets which have been loaded into the Solution Manager using loadBasket ().

*   **Function** - getBaskets ()
*   **Return** - Dictionary of baskets keyed by the basket id, e.g. {{{ 'a0c1t000000BpuF': { basketId:'a0c1t000000BpuF', ... } }}}

```javascript
const baskets = solutionManager.getBaskets();
```

## Get Basket

&lt;page_number&gt;7&lt;/page_number&gt;

---


## Page 8

Returns the basket requested if it has been loaded already.

*   **Function** - getBasket ( basketId )
*   **Parameters**
    *   basketId : string - The Salesforce Id of the basket
*   **Return** - Basket requested

```javascript
const basket = solutionManager.getBasket('a0c1t000000BpuF');
```

### Create Basket

Creates an empty basket. The basket has no solutions and can be used to either add new solutions or load solutions using loadBasketFromAttachments API.

*   **Function** - createBasket ( basketId )
*   **Parameters**
    *   basketId : string - The Salesforce Id of the basket
*   **Return** - new empty Basket

```javascript
const basket = solutionManager.createBasket('a0c1t000000BpuF');
```

### Get Solution Templates

Returns the list of solution templates available without the basket Id.

*   **Function** - getSolutionTemplates ()
*   **Return** - Dictionary of Product Options/Solution Templates keyed by the SF Ids

```javascript
solutionManager.getSolutionTemplates()
  .then( templates => console.log(templates));
```

### Register Plugin

Returns a Plugin object whose hook function should be overridden. This plugin is registered with the Solution Manager and is used to execute a hook when the corresponding event occurs.

Multiple Plugins can be registered for a Solution Template by passing a secondary optional settings parameter with a unique name and Solution Template Schema Name. A Basket plugin can also be registered which can be used to execute basket-level hooks. Please refer to the Plugin section to learn more about basket plugin hooks.

*   **Function** - registerPlugin ( pluginName, settings )
*   **Parameters**
    *   pluginName : string - The plugin name should be the same as the Solution Template's name
    *   settings : PluginSetting (Optional) - Enables multiple plugins to be registered for a Solution Template

---


## Page 9

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>Yes</td>
    <td>Unique Name of the Plugin</td>
  </tr>
  <tr>
    <td>type</td>
    <td>PluginType</td>
    <td>Yes</td>
    <td>Available values: 'schema', 'basket'</td>
  </tr>
  <tr>
    <td>serviceOnly</td>
    <td>Boolean</td>
    <td>Yes</td>
    <td>If true, runs in the Node.js environment only. Otherwise, the plugin is supported in-browser only.</td>
  </tr>
  <tr>
    <td>weight</td>
    <td>number</td>
    <td></td>
    <td>Priority of the Plugin</td>
  </tr>
  <tr>
    <td>schemaName</td>
    <td>string</td>
    <td></td>
    <td>Should be same as the Solution Template's name (Solution Definition Schema Name)</td>
  </tr>
  <tr>
    <td>isDefault</td>
    <td>Boolean</td>
    <td></td>
    <td>Determines if the plugin is the default plugin</td>
  </tr>
  <tr>
    <td>enabled</td>
    <td>Boolean</td>
    <td></td>
    <td>Enables or disables the plugin</td>
  </tr>
</table>

**NOTE:** A Generic Plugin can also be registered, common for all Solution Templates, by setting isDefault as true, and schemaName as empty in the settings.

*   **Return** - Registered plugin

```javascript
const plugin = solutionManager.registerPlugin( "Ring Network" );
or
const settings = {
  serviceOnly: false,
  type: 'schema',
  name: 'plugin 1', // Unique Plugin Name
  schemaName: 'Ring Network Schema Name', // should be same as the Solution Template Name
  weight: -1,
  isDefault: false,
  enabled: true
};
const plugin = solutionManager.registerPlugin('', settings);
```

## Get Registered Plugin

Returns a registered Plugin.

*   **Function** - getRegisteredPlugin( pluginName )
*   **Parameters**
    *   pluginName : string - Registered plugin name; usually the name of the main component.
*   **Return** - Registered plugin

&lt;page_number&gt;9&lt;/page_number&gt;

---


## Page 10

javascript
const plugin = solutionManager.getRegisteredPlugin( "Ring Network" );
```

## Get Registered Plugins

Returns a dictionary keyed by the plugin names.

*   **Function** - getRegisteredPlugins ()
*   **Return** - Dictionary of registered plugins

```javascript
const plugins = solutionManager.getRegisteredPlugins();
```

## Perform Remote Action

Used to target a custom remote action defined on a Salesforce Org. For a provided class name and a map of key values, we can fetch data from Salesforce.

*   **Function** - performRemoteAction( className, inputMap )
*   **Parameters**
    *   lookupClassName: string - The name of the class which will return the lookup data
    *   inputMap: Object - Simple key-value dictionary object
*   **Return** - Promise which is resolved with the response from the implement remote action in the class.

```javascript
solutionManager.performRemoteAction( 'BandwidthLookup' , {
  'speed': 200 }
)
.then( data => console.log( data ) );
```

## Basket

Solution Manager lets clients work with multiple Baskets. Once a Basket has been loaded, it can be edited /updated using APIs.

### Properties

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>basketId</td>
<td>string</td>
<td></td>
<td>Basket's Salesforce Id</td>
</tr>
<tr>
<td>saveLock</td>
<td>Boolean</td>
<td>false</td>
<td>Flag stating whether the Basket is locked for saving, in case another save process is already running</td>
</tr>
</tbody>
</table>

&lt;page_number&gt;10&lt;/page_number&gt;

---


## Page 11

<table>
  <tr>
    <td>configsPerSave</td>
    <td>number</td>
    <td>100</td>
    <td>Maximum number of configurations to be sent for saving at once</td>
  </tr>
  <tr>
    <td>solutionsPerSave</td>
    <td>number</td>
    <td>50</td>
    <td>Maximum number of solutions to be sent for saving at once</td>
  </tr>
  <tr>
    <td>noOfConfigsPerDelete</td>
    <td>number</td>
    <td>100</td>
    <td>Maximum number of configurations to be sent for deleting at once</td>
  </tr>
  <tr>
    <td>templates</td>
    <td>Record&lt;string, SolutionTemplate&gt;</td>
    <td>{}</td>
    <td>Part of the BasketDetails property</td>
  </tr>
  <tr>
    <td>solutions</td>
    <td>SolutionMap</td>
    <td>{}</td>
    <td>A map of Basket's solutions, indexed by their lds</td>
  </tr>
  <tr>
    <td>stagesNotAllowing Negotiation</td>
    <td>string[] /undefined</td>
    <td></td>
    <td>List of Basket stages for which the Basket is considered locked (lock type: Commercial)</td>
  </tr>
  <tr>
    <td>stagesNotAllowing OE</td>
    <td>string[] /undefined</td>
    <td></td>
    <td>List of Basket stages for which the Basket is considered locked (lock type: Order Enrichment)</td>
  </tr>
  <tr>
    <td>basketStageValue</td>
    <td>string/undefined</td>
    <td></td>
    <td>Current Basket stage</td>
  </tr>
  <tr>
    <td>basketChangeType</td>
    <td>string/undefined</td>
    <td></td>
    <td>Change Type of the Basket ('In-flight' or 'Change Request' or empty)</td>
  </tr>
  <tr>
    <td>macdConfigBatchSize</td>
    <td>number</td>
    <td>10</td>
    <td>Maximum number of configurations to be added to the MACD Basket at once</td>
  </tr>
  <tr>
    <td>osNamespace</td>
    <td>string</td>
    <td>"</td>
    <td>Order & Subscriptions Package Namespace installed on the SFDC org</td>
  </tr>
  <tr>
    <td>pricingRuleGroups</td>
    <td>string[]</td>
    <td>"</td>
    <td>PRGs to be used to fetch prices from Pricing Service</td>
  </tr>
  <tr>
    <td>pricingAggregators</td>
    <td>string[]</td>
    <td>"</td>
    <td>An array of all cart item fields registered as pricing aggregation plugins</td>
  </tr>
  <tr>
    <td>useLegacyQbs</td>
    <td>Boolean</td>
    <td>false</td>
    <td>Flag stating whether the Legacy QBS functionality should be used</td>
  </tr>
  <tr>
    <td>lockConfigurationsInChangeBasket</td>
    <td>Boolean</td>
    <td>false</td>
    <td>Option to keep configurations in change basket locked</td>
  </tr>
  <tr>
    <td>catalogueId</td>
    <td>string</td>
    <td>"</td>
    <td>Default Product Catalogue</td>
  </tr>
  <tr>
    <td>configPricingBatchSize</td>
    <td>number</td>
    <td>50</td>
    <td>Number of configurations sent in a single VF remoting call to fetch prices</td>
  </tr>
  <tr>
    <td>lockConcurrentSolutionSave</td>
    <td>string</td>
    <td>"</td>
    <td>Option to lock the basket when the same solution is used in two different browsers/tabs</td>
  </tr>
  <tr>
    <td>categories</td>
    <td>CatalogueCategory[]</td>
    <td>[]</td>
    <td>Product Categories for the default Product Catalogue</td>
  </tr>
  <tr>
    <td>pricingServiceApi Version</td>
    <td>number</td>
    <td>7</td>
    <td>Pricing Service API version</td>
  </tr>
</table>

Get Basket Details

&lt;page_number&gt;11&lt;/page_number&gt;

---


## Page 12

This gets the solution attachment saved on the Basket and updates the Basket.

*   **Function** - getBasketDetails( connectionName = 'default' )
*   **Parameters**
    *   connectionName: string (Optional) - Name of connection type
*   **Return** - Promise resolved with a BasketDetails object:

```javascript
{
  solutions: <Map of Solutions, indexed by their Ids>,
  templates: <Map of Solution Templates which can be used to create new Solutions>,
}
```

```javascript
Basket.getBasketDetails()
  .then( details => {
    console.log(details.solutions, details.templates);
  });
```

## Create Solution

Creates a copy of the Solution from the template and adds it to the Basket.

*   **Function** - createSolution( templateId: string, skipHooks = false )
*   **Parameters**
    *   templateId: string - The Solution Template Id from which we want to create a new solution.
    *   skipHooks: Boolean (Optional) - If true then hooks will be ignored. Default is false.
*   **Return** - Promise that resolves with the Id of the new Solution
*   **Hooks Fired**: afterSolutionLoaded

```javascript
basket.createSolution( "a1c1e000000CouR" )
  .then( solutionId => console.log( solutionId ) );
```

## Update Solution

Updates the Solution from the SF attachment. This will get the updated attachment (getBasketDetails()) and update the solution in memory. Don’t confuse this with Save Solution which will save and update Salesforce. Useful for refreshing the Basket without having to refresh all solutions.

*   **Function** - updateSolution( solutionId: string, newSolution = null, skipHooks = false )
*   **Parameters**
    *   solutionId: string - The Solution we want to update.
    *   newSolution: Solution (Optional) - In case we are fetching a Solution which is not in the Solutions list, then passing the Solution object. Used when creating new Solutions.

&lt;page_number&gt;12&lt;/page_number&gt;

---


## Page 13

*   skipHooks: Boolean (Optional) - If true2, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves into an updated Solution
*   **Hooks Fired**: afterSolutionLoaded, beforeFetchingPrices, afterFetchingPrices

```javascript
basket.updateSolution( "a1c1t000000BouG" )
    .then( solution => console.log( solution ) );
```

## Delete solution

Deletes the Solution and all the configurations related to the Solution from the Basket.

*   **Function** - deleteSolution ( solutionId, skipHooks = false )
*   **Parameters**
    *   solutionId: string - Id of the solution to delete
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves as a Boolean, indicating if the deletion was a success
*   **Hooks Fired**: beforeSolutionDelete, afterSolutionDelete

```javascript
basket.deleteSolution( "a1c1t000000BouG" )
    .then( result => console.log( result ) );
```

## Get Solution

Finds the solution on the Basket if it has been created.

*   **Function** - getSolutioin( solutionId )
*   **Parameters**
    *   solutionId: string - Id of the Solution to find
*   **Return** - The Solution requested

```javascript
const solution = Basket.getSolutioin( "a1b1s000000AouG" );
```

## Get Solutions

Provides the dictionary of all the Solutions added to the Basket.

*   **Function** - getSolutions()
*   **Return** - Dictionary of Solutions with Solution Id as key

```javascript
const solutions = Basket.getSolutions();
```

## Get Solution Template

&lt;page_number&gt;13&lt;/page_number&gt;

---


## Page 14

Finds the Solution Template from the list of templates

*   **Function** - getSolutionTemplate( templateId )
*   **Parameters**
    *   templateId: string - Id of the Solution Template
*   **Return** - The Solution Template requested

```javascript
const template = Basket.getSolutionTemplate( "a1b1s000000AouG" );
```

**Get Solution Templates**

Returns all Solution Templates which could be used to create Solutions.

*   **Function** - getSolutionTemplates()
*   **Return** - Dictionary of Solution Templates keyed by Solution Template Id.

```javascript
const solutionTemplates = Basket.getSolutionTemplates();
```

**Get All Configurations**

Returns all configurations across all solutions

*   **Function** - getAllConfigurations()
*   **Return** - Dictionary of configurations keyed by configuration guid.

```javascript
const allConfigurations = Basket.getAllConfigurations();
```

**Get Filtered Solution Templates**

Returns all the Solutions and all the product options for the provided Basket Id.

*   **Function** - getFilteredSolutionTemplates ( BasketId )
*   **Parameters**
    *   BasketId: string - Id of the Basket
*   **Return** - Dictionary of Solution Templates keyed by Solution Template Id.

```javascript
const solutionTemplates = Basket.getFilteredSolutionTemplates(
  "aab1s03g400AouG"
);
```

**Submit Solution (Process and update prices)**

The Solution is submitted to be processed. This must be the complete solution and not individual components.

&lt;page_number&gt;14&lt;/page_number&gt;

---


## Page 15

*   **Function** - submitSolution( solution, configurationGuids, skipHooks )
*   **Parameters**
    *   solution: Object - The Solution which needs to be saved
    *   configurationGuids: Array&lt;string&gt; (Optional) - List of Configurations to be saved. If none is provided then all dirty configurations will be saved.
    *   skipHooks: Boolean (Optional) - If true then hooks will be ignored. Default is false.
*   **Return** - Object (BasketSubmitResult) - Object with properties completed (true if no error), error with error message, solutions which were saved and list of configuration GUIDs which failed to save.
*   **Hooks Fired**: beforeBasketSubmit, afterBasketSubmit on Basket Plugin

```javascript
const solution = Basket.getSolution( "a1b1s000000AouG" );
Basket.submitSolution( solution )
  .then( result => console.log( result.solution ) );
```

## Basket Submit

All dirty solutions in the basket are submitted. Initiates the Basket Submit Asynchronous job on Solution Management Service, polls the basket submit job Id until its completion, and runs the post-processing basket submit steps to update each solution and recalculate prices for each solution, submitted as part of the basket submit job.

*   **Function** - submitBasket( solutionIds, skipHooks )
*   **Parameters**
    *   solutionIds: string[] - List of solution Ids to be submitted
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Object (SaveSolutionResult) - Object with properties completed (true if no error), error with error message, solution which was saved, and list of configuration GUIDs which failed to save
*   **Hooks Fired**: beforeSave, afterSave (configurationGuids param will be empty if all configs are to be saved), afterSolutionLoaded

```javascript
const solutionIds = Object.values(basket.solutions).map(solution =>
  solution.solutionId.trim());
Basket.submitBasket( solutionIds )
  .then( result => console.log( result.solutions ) );
```

## Get Active Submit Id

Retrieves the Id of the currently running "Submit Solution" asynchronous job from the remote server

*   **Function** - getActiveSubmitId ( solutionId )
*   **Parameters**
    *   solutionId: string (Optional) - Id of the solution submitted for save; if omitted, only current Basket's Id will be used
*   **Return** - The Promise resolved with the HerokuJobDetails object

&lt;page_number&gt;15&lt;/page_number&gt;

---


## Page 16

javascript
Basket.getActiveSubmitId( 'a1b1s000000AouG' )
  .then( jobDetails => console.log(`Running job with Id ${jobDetails.jobId}`) );
```

## Stop Submit Solution

Stops and aborts the currently running "Submit Solution" asynchronous job.

*   **Function** - stopSubmitSolution ( submitId )
*   **Parameters**
    *   submitId: string - Id of the currently running "Submit Solution" asynchronous job
*   **Return** - Promise resolving with undefined value

```javascript
// Promise chains
Basket.getActiveSubmitId( 'a1b1s000000AouG' )
  .then( jobDetails => Basket.stopSubmitSolution(jobDetails.jobId) );

// Async/Await
const jobDetails = await Basket.getActiveSubmitId('a1b1s000000AouG');
const submitId = jobDetails.jobId;
await Basket.stopSubmitSolution(submitId);
```

## Save New Solution

Creates a new Solution record and saves the solution configurations and order enrichments, and does not submit the configurations to Configurator Service.

*   **Function** - saveNewSolution ( solution )
*   **Parameters**
    *   solution : Object - The new solution which needs to be saved
*   **Return** - The saved Solution Id
*   **Hooks Fired**: (No before after save hooks fired)

```javascript
Basket.saveNewSolution( solution )
  .then( savedSolutionId => console.log( savedSolutionId ) );
```

## Save Solution

This is a quick-save method which only saves solution configurations and order enrichments to Heroku Postgres and does not submit the configurations to Configurator Service.

*   **Function** - saveSolution( solutionId )

&lt;page_number&gt;16&lt;/page_number&gt;

---


## Page 17

*   **Parameters**
    *   `solution` : Object - The solution which needs to be saved
*   **Return** - The saved solution
*   **Hooks Fired:** (No before/after save hooks fired)

```javascript
const solution = Basket.getSolution( "a1b1s000000AouG" );
Basket.saveSolution( solution )
  .then( updatedSolution => console.log( updatedSolution ) );
```

## Save Solution OE data

Saves the OE data on the solution.

*   **Function** - `saveOEData( solutionId )`
*   **Parameters**
    *   `solution` : Object - The solution whose OE data needs to be saved
*   **Return** - The saved solution

```javascript
Basket.saveOEData( "a1b1s000000AouG" )
  .then( updatedSolution => console.log( updatedSolution ) );
```

## Add Configuration(s) to MACD Basket

Add one or more configurations to a MACD/In-Flight Basket

*   **Function** - `addConfigurationsToMACBasket( solutionId, configurationGuids )`
*   **Parameters**
    *   `solutionId`: string - Id of the MAC solution.
    *   `configurationGuids`: Array - Array of configuration GUIDS to be added to the Basket.
*   **Return** - Promise resolved with the AddToMacBasketResult object

```javascript
{
  error: Boolean;
  addedConfigurations: Configuration[];
}

---


## Page 18

javascript
// Promise chains
Basket.addConfigurationsToMACBasket("a1b1s000000AouG", ["2581f0f6-4841-34c1-c9e7-94a371d7e0c7"])
    .then(addToBasketResponse => console.log(addToBasketResponse));

// Async / Await
const response = await Basket.addConfigurationsToMACBasket(
    "a1b1s000000AouG",
    ["2581f0f6-4841-34c1-c9e7-94a371d7e0c7"]
);
console.log(response);
```

## Clone Solution

Clones the solution.

*   **Function** - cloneSolution( solutionId, skipHooks )
*   **Parameters**
    *   solutionId: string - The solutions Id
    *   skipHooks: Boolean (Optional) - If true then hooks will be ignored. Default is false.
*   **Return** - Promise which is resolved with the cloned solution Id
*   **Hooks Fired**: beforeSolutionCloned, afterSolutionCloned

```javascript
basket.cloneSolution( "a1b1s000000AouG" )
    .then( solutionId => console.log( solutionId ) );
```

## Get Labels

Fetches the Compiled Labels for the Basket. Labels are compiled to a translation file based on the user locale, using the Compile label Apex page exposed by the Configurator package.

*   **Function** - getLabels()
*   **Return** - Promise which is resolved with the dictionary of all compiled labels defined in the org with the label name as the key.

```javascript
basket.getLabels()
    .then( labels => console.log( labels ) );
```

## Compile Text

Compiles the provided text by replacing the custom label reference tag with its corresponding translated label value.

&lt;page_number&gt;18&lt;/page_number&gt;

---


## Page 19

*   **Function** - compileText( text )
*   **Parameters**
    *   text: string - Text to be compiled
*   **Return** - Compiled Translated Text

```javascript
basket.compileText('This is a translation <# custom_label_api_name #> test')
  .then( text => console.log( text ) );
```

## Perform Remote Action

Used to target a custom remote action defined on Salesforce Org. For a provided class name and a map of key values, we can fetch data from Salesforce.

*   **Function** - performRemoteAction( lookupClassName, inputMap )
*   **Parameters**
    *   lookupClassName: string - The name of the class which will return the lookup data
    *   inputMap: Object - Simple key-value dictionary object
*   **Return** - Promise which is resolved with the response from the implement remote action in the class.

```javascript
basket.performRemoteAction( 'BandwidthLookup' , { 'speed': 200 } )
  .then( data => console.log( data ) );
```

## Get lookup values

Based on the custom Lookup class name; fetches a list of SF objects.

*   **Function** - getLookupValues (solutionId: string, lookupClassName: string, inputMap: any)
*   **Parameters**
    *   solutionId: string - The solution Id for which we want to search for lookup values
    *   lookupClassName: string - The name of the class which will return the lookup data
    *   inputMap: Object - Simple key-value dictionary object.
*   **Return** - Promise which is resolved with the response from the implement remote action in the class.

```javascript
basket.getLookupValues( 'a1b1s000000AouG' , 'BandwidthLookup' , {
  'speed': 200 }
)
  .then( data => console.log( data ) );
```

## Get Basket Settings

Fetches custom settings which can be set via Salesforce.

*   **Function** - getSettings()

&lt;page_number&gt;19&lt;/page_number&gt;

---


## Page 20

*   **Return** - Promise which is resolved with the dictionary of all settings defined in the CSSM package with custom option names as the key.

```javascript
basket.getSettings()
  .then( settings => console.log( settings ) );
```

## Delete Solution Configurations

Deletes from persistent storage all configurations which have been deleted from the in-memory representation of the Solution.

Throws an error if the Basket is locked.

*   **Function** - deleteSolutionConfigurations( solution )
*   **Parameters**
    *   `solution`: Solution - The Solution object containing the configurations to delete
*   **Return** - Promise resolving with undefined value

```javascript
const solution = Basket.getSolution('a1b1s000000AouG');

// Promise chains
Basket.deleteSolutionConfigurations(solution)
  .then(ignored => console.log('Done'));

// async/await
await Basket.deleteSolutionConfigurations(solution)
```

## Delete All Solution Configurations

Deletes all configurations of the target Solution from persistent storage.

Throws an error if the Basket is locked.

*   **Function** - deleteAllSolutionConfigurations( solution )
*   **Parameters**
    *   `solution`: Solution - The Solution object containing the configurations to delete
*   **Return** - Promise resolving with undefined value

```javascript
const solution = Basket.getSolution('a1b1s000000AouG');

// Promise chains
Basket.deleteAllSolutionConfigurations(solution)
  .then(ignored => console.log('Done'));

// async/await
await Basket.deleteAllSolutionConfigurations(solution)
```

&lt;page_number&gt;20&lt;/page_number&gt;

---


## Page 21

# Initiate Submit Solution

Saves the solution configurations and order enrichments, and initiates the Submit Solution Asynchronous job on Solution Management Service.

*   **Function** - initiateSubmitSolution( solution, configurationGuids, skipHooks )
*   **Parameters**
    *   solution: Object - The Solution which needs to be saved
    *   configurationGuids: Array<string> (Optional) - List of Configurations to be saved. If none is provided, then all dirty configurations will be saved.
    *   skipHooks: Boolean (Boolean) - If true, then hooks will be ignored. Default is false.
*   **Return** - Object (InitiateSubmitSolutionResponse) - Object with properties submitId (Asynchronous Job Id), list of commercial configuration GUIDs and list of OE configuration GUIDs
*   **Hooks Fired**: beforeSave

```javascript
const solution = Basket.getSolution('a1b1s000000AouG');
Basket.initiateSubmitSolution(solution)
  .then( response => console.log(response));

// async/await
const response = await Basket.initiateSubmitSolution(solution);
```

# Check for Solution Submit Status

Polls the Heroku Solution Management Service to check if the Submit Solution Job is running or completed. Returns the SolutionSaveResult after the job is completed.

*   **Function** - checkSubmitSolutionStatus( submitJobId )
*   **Parameters**
    *   submitJobId: number - Id of the submit job returned as response from basket.initiateSubmitSolution API.
*   **Return** - Object (SaveSolutionResult) - Object with properties completed (true if no error), error with error message, solution which was saved and list of configuration GUIDs which failed to save

```javascript
Basket.checkSubmitSolutionStatus( 1111 )
  .then( result => console.log(result));

// async/await
const response = await Basket.checkSubmitSolutionStatus( 1111 );
```

# Solution Submit Post Processing

Runs the post Processing steps after the Solution is submitted. Retrieves prices, recalculates totals, and updates the Solution and configurations.

&lt;page_number&gt;21&lt;/page_number&gt;

---


## Page 22

*   **Function** - solutionSubmitPostProcessing( solution, result, configurationGuids, oeConfigurationGuids )
*   **Parameters**
    *   solution: Object - The Solution which was saved
    *   result: SaveSolutionResult - Result of SubmitSolution. Available from the checkSubmitSolution API response.
    *   configurationGuids : Array&lt;string&gt; - List of Configurations GUIDs saved Available from the initiateSubmitSolution API response.
    *   oeConfigurationGuids : Array&lt;string&gt; - List of OE Configurations GUIDs saved. Available from the initiateSubmitSolution API response.
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Object (SaveSolutionResult) - Object with properties completed (true if no error), error with error message, solution which was saved, and a list of configuration GUIDs which failed to save and updated solution.
*   **Hooks Fired**: afterSave

```javascript
// async/await
const solution = Basket.getSolution('a1b1s000000AouG');
const initiateSubmitSolutionResponse = await Basket.initiateSubmitSolution(solution);

const saveResult = await Basket.checkSubmitSolutionStatus(
    Number(initiateSubmitSolutionResponse.submitId)
);

await Basket.solutionSubmitPostProcessing(
    solution,
    saveResult,
    initiateSubmitSolutionResponse.configurationGuids,
    initiateSubmitSolutionResponse.oeConfigurationGuids
);
```

## Initiate Basket Submit

Saves all dirty Solutions in the basket, and initiates the Basket Submit Asynchronous job on Solution Management Service.

*   **Function** - initiateBasketSubmit( solutionIds, skipHooks )
*   **Parameters**
    *   solutionIds: string[] - List of solution Ids to be submitted
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Object (InitiateBasketSubmitResponse) - Object with properties jobId (Asynchronous Job Id), list of dirty solutionIds, map of solutionId to list-of dirty configuration GUIDs, and map of solutionId to list-of dirty OE configuration GUIDs
*   **Hooks Fired**: beforeBasketSubmit on Basket Plugin

&lt;page_number&gt;22&lt;/page_number&gt;

---


## Page 23

javascript
const solutionIds = Object.values(basket.solutions).map(solution => solution.solutionId.trim());
Basket.initiateBasketSubmit( solutionIds )
    .then( response => console.log( response ));

// async/await
const response = await Basket.initiateBasketSubmit( solutionIds );
```

## Check for Basket Submit Status

Polls the Heroku Solution Management Service to check if the Basket Submit Job is running or completed. Returns the BasketSubmitResult after the job is completed.

*   **Function** - `checkBasketSubmitStatus( basketSubmitJobId )`
*   **Parameters**
    *   `basketSubmitJobId`: number - Id of the basket submit job returned as response from basket. initiateBasketSubmit API.
*   **Return** - Object (SaveSolutionResult) - Object with properties completed (true if no error), error with error message, solution which was saved and list of configuration GUIDs which failed to save

```javascript
Basket.checkBasketSubmitStatus( 1111 )
    .then( result => console.log( result ));

// async/await
const response = await Basket.checkBasketSubmitStatus( 1111 );
```

## Basket Submit Post Processing

Runs the post-processing steps after the Basket is submitted. Retrieves prices, recalculates totals, and updates the configurations for each solution, submitted as part of the basket submit job.

*   **Function** - `basketSubmitPostProcessing( solutionIds, result, solutionConfigurationMap, solutionOeConfigMap, skipHooks )`
*   **Parameters**
    *   `solutionIds`: Object - List of solution Ids which were submitted. Available from the initiateSubmit Solution API response
    *   `result`: SaveSolutionResult - Result of BasketSubmit. Available from the checkBasketSubmitS tatus API response.
    *   `solutionConfigurationMap`: Record<string, string[]> - Map of SolutionId to List of Configurations GUIDs saved. Available from the initiateSubmitSolution API response
    *   `solutionOeConfigMap` : Record<string, string[]> - Map of SolutionId to List of OE Configurations GUIDs saved. Available from the initiateSubmitSolution API response
    *   `skipHooks`: Boolean (Optional) - If true, then hooks will be ignored. Default is false
*   **Return** - Object (BasketSubmitResult) - Object with properties completed (true if no error), error with error message, solutions which were saved and list of configuration GUIDs which failed to save

&lt;page_number&gt;23&lt;/page_number&gt;

---


## Page 24

*   **Hooks Fired:** `afterBasketSubmit` on Basket Plugin

```javascript
// async/await
const solutionIds = Object.values(basket.solutions).map(solution => solution.solutionId.trim());
const initiateSubmitSolutionResponse = await Basket.initiateBasketSubmit( solutionIds )

const saveResult = await Basket.checkBasketSubmitStatus(Number(initiateBasketSubmitResponse.jobId));

await Basket.basketSubmitPostProcessing(
    initiateBasketSubmitResponse.dirtySolutionIds,
    saveResult,
    initiateSubmitSolutionResponse.solutionConfigGuidMap,
    initiateSubmitSolutionResponse.solutionOeConfigGuidMap
);
```

## Split QBS Configurations

Performs an Order Enrichment split on a QBS Configuration and splits the quantity configuration into two groups along with its non-commercial entities.

If Legacy QBS is enabled for the basket, it will perform a legacy QBS split and result in as many root configurations as passed in oeConfigGuids.

*   **Function** - `splitQBSConfigurations(component, configurationGuid, oeConfigGuids)`
*   **Parameters**
    *   component: Solution - Component Object that holds the QBS configuration
    *   configurationGuid: String - GUID of the QBS Configuration
    *   oeConfigGuids : Array<String> - List of GUIDs of OE Configurations to be split into a new group
*   **Return** - Object (SplitQBSResponse) - Object with primaryQBSConfiguration and the clonedQBSConfiguration

```javascript
// async/await

const splitQBSResponse = await Basket.splitQBSConfigurations(
    component,
    'eebeb9d5-c8d1-43c7-b0c8-c0864a006ae6',
    ['0ecedf35-76f6-4f54-9954-f1da9bf0e7eb', 'a31fd1b8-1781-4d63-9437-9f3011f4e91c', 'f180b594-ac9f-11eb-8529-0242ac130003']
);

console.log(splitQBSResponse.primaryQBSConfiguration);
console.log(splitQBSResponse.clonedQBSCConfigurations);
```

## Recalculate Prices via Pricing Service

&lt;page_number&gt;24&lt;/page_number&gt;

---


## Page 25

Triggers pricing recalculations for all configurations in the basket via pricing service.

*   **Function** - `recalculatePrices(skipHooks)`
*   **Parameters**
    *   `skipHooks` - Used to skip execution of plugin hooks
*   **Hooks Fired**: `beforeFetchingPrices`, `afterFetchingPrices`, `beforePriceAggregation`, `afterPriceAggregation` on Basket Plugin

```typescript
await Basket.recalculatePrices();
```

**Interfaces**

**BasketDetails**

```typescript
{
  solutions: SolutionMap;
  templates: Record<string, SolutionTemplate>;
}
```

**SaveSolutionResult**

```typescript
{
  apiVersion?: number;
  isRetry?: boolean;
  failedConfigurations?: string[];
  completed?: boolean;
  error?: string | boolean;
  solution?: Solution;
}
```

**AddToMacBasketResult**

```typescript
{
  error: Boolean;
  addedConfigurations: Configuration[];
}
```

**ConfigurationPriceDetail**

```typescript
{
  // No properties defined
}
```

&lt;page_number&gt;25&lt;/page_number&gt;

---


## Page 26

typescript
{
  name: string;
  configurationId: string;
  totalContractValue?: string | number;
  currency?: string;
  oneOffCharge?: string | number;
  recurringCharge?: string | number;
  contractTerm?: string | number;
  validationMessage?: string;
  valid?: boolean;
  guid?: string;
}
```

**BasketSettings**

```typescript
{
  useDatabaseStorage: Boolean;
  stagesNotAllowingNegotiation: string[];
  stagesNotAllowingOE: string[];
  basketStageValue: string;
  configsPerSave: number;
  pricingServiceApiVersion: number;
  solutionsPerSave: number;
  noOfConfigsPerDelete: number;
  macdConfigBatchSize: number;
  osNamespace: string;
}
```

**InitiateSubmitSolutionResponse**

```typescript
{
  submitId?: string;
  configurationGuids?: string[];
  oeConfigurationGuids?: string[];
}
```

**InitiateBasketSubmitResponse**

```typescript
{
  dirtySolutionIds?: string[];
  solutionConfigGuidMap?: Record<string, string[]>;
  solutionOeConfigGuidMap?: Record<string, string[]>;
}

---


## Page 27

typescript
jobId?: string;
}
```

## SplitQBSResponse

```typescript
{
    primaryQBSConfiguration: Configuration;
    clonedQBSConfigurations: Configuration[];
}
```

## Solution

A Solution can be added using the solution template and the createSolution() API function on the Basket.

The Solution is the main object which holds components and configurations.

**NOTE:** A Component is also an instance of the Solution class.

### Properties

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
      <td>basketId</td>
      <td>string</td>
      <td>Basket which the Solution belongs to</td>
    </tr>
    <tr>
      <td>componentType</td>
      <td>string</td>
      <td>This can be "Component", "Site Component", "Related Component" or "Custom Component". This value translates to "Type" on the Solution definition.</td>
    </tr>
    <tr>
      <td>componentTypeName</td>
      <td>string</td>
      <td>This value translates from "Component Type" on the Solution definition.</td>
    </tr>
    <tr>
      <td>componentAssociation</td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>components</td>
      <td>Dictionary</td>
      <td>List of components keyed by their lds</td>
    </tr>
    <tr>
      <td>description</td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>disabled</td>
      <td>Boolean</td>
      <td>Indicates whether the Component is disabled</td>
    </tr>
    <tr>
      <td>dirty</td>
      <td>Boolean</td>
      <td>Indicates if any of the configurations have been updated</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;27&lt;/page_number&gt;

---


## Page 28

<table>
  <tr>
    <td>errorMessage</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>errorMessages</td>
    <td>Array</td>
    <td></td>
  </tr>
  <tr>
    <td>error</td>
    <td>Boolean</td>
    <td>Indicates if any of the configurations are in error state</td>
  </tr>
  <tr>
    <td>id</td>
    <td>string</td>
    <td>The Id of the solution</td>
  </tr>
  <tr>
    <td>imageUrl</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>label</td>
    <td>string</td>
    <td>Label of the Solution Definition. Can also hold custom label reference tags for language translation</td>
  </tr>
  <tr>
    <td>min</td>
    <td>number</td>
    <td>Minimum number of configurations to be added to the component</td>
  </tr>
  <tr>
    <td>max</td>
    <td>number</td>
    <td>Maximum number of configurations allowed to be added to the component</td>
  </tr>
  <tr>
    <td>macSolution</td>
    <td>Boolean</td>
    <td></td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>The name of the solution</td>
  </tr>
  <tr>
    <td>orderEnrichments</td>
    <td>Dictionary</td>
    <td>List of order enrichment components</td>
  </tr>
  <tr>
    <td>relatedComponents</td>
    <td>Dictionary</td>
    <td>List of order-related products components. Add-On Related Products components are included</td>
  </tr>
  <tr>
    <td>productId</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>parentComponent</td>
    <td>string</td>
    <td>This is undefined for the Solution. On the Components it would point to the Solution (for Custom, Site and Component type) or the parent component (Related Product and Site Product).</td>
  </tr>
  <tr>
    <td>productDefinitionId</td>
    <td>string</td>
    <td>The Product Definition associated with the Solution definition.</td>
  </tr>
  <tr>
    <td>productOptionType</td>
    <td>string</td>
    <td></td>
  </tr>
</table>

&lt;page_number&gt;28&lt;/page_number&gt;

---


## Page 29

<table>
  <tr>
    <td>productOptionId</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>relatedProductName</td>
    <td>string</td>
    <td>Related product name, relevant only for the Related Product Component</td>
  </tr>
  <tr>
    <td>schema</td>
    <td>Schema</td>
    <td>Solution Schema</td>
  </tr>
  <tr>
    <td>solutionId</td>
    <td>string</td>
    <td>Solution Id</td>
  </tr>
  <tr>
    <td>solutionName</td>
    <td>string</td>
    <td>On the solution it's the schema name but on the Components it's the Solution's schema name</td>
  </tr>
  <tr>
    <td>sequence</td>
    <td>number</td>
    <td>The sequence in which the components should be displayed in the Solution console journey</td>
  </tr>
  <tr>
    <td>showAddOns</td>
    <td>Boolean</td>
    <td>Indicates whether Configurations have Add-Ons</td>
  </tr>
  <tr>
    <td>stepValid</td>
    <td>Boolean</td>
    <td>Indicates if the Step aka Component is valid. Step is valid if it has met all its dependencies i.e. if all the dependent components are set as valid.</td>
  </tr>
  <tr>
    <td>status</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>totalContractValue</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>totalRecurringCharge</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>totalOneOffCharge</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>usePricingService</td>
    <td>Boolean</td>
    <td>Indicates if pricing service should be used to calculate prices for the component</td>
  </tr>
  <tr>
    <td>visible</td>
    <td>Boolean</td>
    <td>Indicates whether the component should be visible in Solution Console</td>
  </tr>
  <tr>
    <td>valid</td>
    <td>Boolean</td>
    <td>Indicates whether the Component is in a valid state. The Component is set to valid if it has met all the min-max requirements and all Configurations are valid</td>
  </tr>
</table>

Find Component by Name

&lt;page_number&gt;29&lt;/page_number&gt;

---


## Page 30

Finds the component by its name (component.schema.name).

*   **Function** - getComponentByName( componentName )
*   **Parameters**
    *   componentName: string - This is the Component's name property (not the solutionName property)
*   **Return** - Component (Solution object) which was requested if it was found

```javascript
const component = solution.getComponentByName( "Ring Network" );
```

## Get Component

Finds the component by the Id provided.

*   **Function** - getComponent( componentId )
*   **Parameters**
    *   componentId: string - The Id of the desired component
*   **Return** - Component (Solution object) which was requested if it was found

```javascript
const component = solution.getComponent( "a1c1f000000CpuF" );
```

## Get All Components

Returns all components grouped by componentType (Component, Site Component, Related Component, Custom Component, OE Component).

*   **Function** - getComponents()
*   **Return** - All components (Solution object) from the solution

```javascript
const components = solution.getComponents();
```

## Update quantity

Change the min-max value for the component.

*   **Function** - updateComponentQuantity(componentName, min, max)
*   **Return** - The Component which was updated

```javascript
const component = solution.updateComponentQuantity('Internet', 0, 100);
```

## Find components by Configuration

Finds the Component which contains the Configuration specified by its GUID.

&lt;page_number&gt;30&lt;/page_number&gt;

---


## Page 31

*   **Function** - findComponentsByConfiguration(configurationGuid)
*   **Parameters**
    *   configurationGuid: string - The GUID of a configuration contained within the required component
*   **Return** - Component (Solution object) which was requested if it was found

```javascript
const components = solution.findComponentsByConfiguration("2581f0f6-4841-34c1-c9e7-94a371d7e0c7");
```

## Get Configurations

Gets the Configuration only for the Component on which the function was called.

Calling it on the Solution will only return the Configuration on the main component.

*   **Function** - getConfigurations()
*   **Parameters**
    *   componentId: string - The Id of the desired component
*   **Return** - Dictionary of configurations keyed by GUIDs

```javascript
const configurations = solution.getConfigurations();
```

## Get Configuration

Finds the Configuration in the given Component. Will also try to find the configuration in the child configs i.e Related product, Site products etc.

*   **Function** - getConfiguration( configurationGuid )
*   **Parameters**
    *   configurationGuid: string - Configurations GUID
*   **Return** - The Configuration requested if found

```javascript
const configuration = solution.getConfiguration("2581f0f6-4841-34c1-c9e7-94a371d7e0c7");
```

## Create Configuration

Creates a new Configuration instance with provided attribute values, but doesn't add it to the Component.

To add a Configuration to the component use addConfiguration().

*   **Function** - createConfiguration( attributeList, additionalValues )
*   **Parameters**

&lt;page_number&gt;31&lt;/page_number&gt;

---


## Page 32

*   attributeList: Array (Optional)- List of attributes with name and value, e.g. [{name: "speed", value: { value: "200", displayValue: "200 mbps" }}] If no list is provided, then default values from the schema will be used.
*   additionalValues: Record&lt;string, any&gt; (Optional) - configuration property values which should be assigned to a newly created configuration
*   Return - New configuration

```javascript
const configuration = solution.createConfiguration(
attributeList, { isDirty: true }
);
```

## Add Configuration to Solution

Configuration is added to the Component and the hooks from the plugin are fired.

Adding a Configuration would fire beforeConfigurationAdd and afterConfigurationAdd hooks.

*   **Function** - addConfiguration( configuration, skipHooks = false, skipValidation = false )
*   **Parameters**
    *   configuration: Object - The Configuration to be added to the Component
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
    *   skipValidation: Boolean (Optional) - If true, then validations will be ignored
*   **Return** - Promise which resolves into the Configuration added
*   **Hooks fire**: beforeConfigurationAdd, afterConfigurationAdd

```javascript
const configuration = solution.createConfiguration();
solution.addConfiguration( configuration )
  .then( addedConfiguration => console.log( addedConfiguration ) );
```

## Delete Configuration from solution

Configuration is deleted from the Component and the hooks from the plugin are fired.

*   **Function** - deleteConfiguration( configurationGuid, skipHooks = false )
*   **Parameters**
    *   configurationGuid: Object - GUID of the Configuration to be deleted
    *   skipHooks: Boolean (Optional) - If true then hooks will be ignored. Default is false
*   **Return** - Promise which resolves into the Component from which the Configuration was deleted
*   **Hooks fire**: beforeConfigurationDelete, afterConfigurationDelete

```javascript
solution.deleteConfiguration( "2581f0f6-4841-34c1-c9e7-94a371d7e0c7" )
  .then( parentComponent => console.log( parentComponent ) );
```

&lt;page_number&gt;32&lt;/page_number&gt;

---


## Page 33

# Clone Configuration

Clones the Configuration and fires the before/afterConfigurationClone hooks.

*   **Function** - cloneConfiguration( configurationGuid, copies = 1, skipHooks = false, skipValidation = true )
*   **Parameters**
    *   configurationGuid: string - The GUID of the Configuration to be cloned
    *   copies: number (Optional) - The number of copies to clone. Defaults to 1.
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false
    *   skipValidation: Boolean (Optional) - If true, then validation will be ignored. Default is true
*   **Return** - Promise which resolves into cloned Configurations
*   **Hooks fire**: beforeConfigurationClone, afterConfigurationClone (both hooks fired once before and after all Configurations are cloned when copies > 1)

```javascript
solution.cloneConfiguration( configurationGuid, 2 )
    .then( configuration => console.log( configuration ) );
```

# Undelete configuration

Configuration is undeleted.

*   **Function** - undeleteConfiguration( componentId, configurationGuid, skipHooks = false )
*   **Parameters**
    *   componentId: string - The Id of the desired component
    *   configurationGuid: string - The GUID of the Configuration to be undeleted
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves into the Component (Solution object) which was requested or resolves into undefined if undeletion is canceled from within beforeConfigurationUndelete hook
*   **Hooks fire**: beforeConfigurationUndelete, afterConfigurationUndelete

```javascript
const component = await undeleteConfiguration( "a1c1f000000CpuF",
"2581f0f6-4841-34c1-c9e7-94a371d7e0c7" );
```

# Soft delete configuration

Configuration is soft deleted.

*   **Function** - softDeleteMACConfiguration( configuration )
*   **Parameters**
    *   configuration: Object - The configuration to be soft deleted
*   **Return** - Object - Soft deleted configuration

```javascript
// No code block provided in the original document

---


## Page 34

javascript
const configuration = solution.createConfiguration();
const deletedConfiguration = solution.softDeleteMACConfiguration(
  configuration);
```

## Update Configuration Attribute

Updates the attributes for a given configuration.

In case of updating the Calculation attribute, a lookup data object must be provided so all the dependent calculation attributes can be updated.

**NOTE:** Calculations no longer make Remote action calls to get the values automatically.

*   **Function** - `updateConfigurationAttribute( configurationGuid, attributes, skipHooks = false )`
*   **Parameters**
    *   `configurationGuid`: string - The GUID of the Configuration whose attributes are to be updated
    *   `attributes`: Array - Array of attributes which need to be updated, e.g. `[ { name: 'Speed', value: '200', readOnly: false, lookup: { calculation_field_name: value, ... } } ]`
    *   `skipHooks`: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Returns a promise which is resolved with the updated Configuration
*   **Hooks fired**: `beforeAttributeUpdated`, `beforeAttributeValidation`, `afterAttributeValidation`, `afterAttributeUpdated`

```javascript
solution.updateConfigurationAttribute(
  "2581f0f6-4841-34c1-c9e7-94a371d7e0c7",
  [{ name: 'Speed', value: '200' }]
).then( configuration => console.log( configuration ) );
```

## Add Order Enrichment Configuration to Commercial Configuration

Adds Order Enrichment to Commercial Configuration.

*   **Function** - `addOrderEnrichmentConfiguration( configurationGuid, orderEnrichmentConfiguration, skipHooks = false )`
*   **Parameters**
    *   `configurationGuid`: string - The GUID of the Configuration whose attributes are to be updated
    *   `orderEnrichmentConfiguration`: Object - The Order Enrichment configuration to be added
    *   `skipHooks`: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves into the Configuration added
*   **Hooks Fired**: `beforeOrderEnrichmentConfigurationAdd`, `afterOrderEnrichmentConfigurationAdd`

```javascript
const orderEnrichmentConfiguration = oeComponent.
createConfiguration();
solution.addOrderEnrichmentConfiguration(
  "2581f0f6-4841-34c1-c9e7-94a371d7e0c7" ,

---


## Page 35

javascript
orderEnrichmentConfiguration
).then( addedConfiguration => console.log( addedConfiguration ) );
```

## Delete Order Enrichment

Deletes Order Enrichment on the Commercial Configuration.

*   **Function** - deleteOrderEnrichmentConfiguration( configurationGuid, orderEnrichmentConfigurationGuid, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - The Configuration on which we want to delete Order Enrichment
    *   orderEnrichmentConfigurationGuid: string - The Order Enrichment configuration GUID
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves with the Configuration after Order Enrichment has been deleted
*   **Hooks fired**: beforeOrderEnrichmentConfigurationDelete, afterOrderEnrichmentConfigurationDelete

```javascript
solution.deleteOrderEnrichmentConfiguration(
  "1341f0f6-4841-44c1-c9e7-84a371d7e0c7",
  "2581f0f6-4841-34c1-d9e7-82a371d7e0b7"
).then( configuration => console.log( configuration ) );
```

## Update Order Enrichment Configuration Attribute

Updates the attributes for a given Order Enrichment configuration.

*   **Function** - updateOrderEnrichmentConfigurationAttribute( configurationGuid, orderEnrichmentConfigurationGuid, attributes, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - The GUID of the Configuration whose attributes are to be updated
    *   orderEnrichmentConfigurationGuid: string - The Order Enrichment configuration GUID
    *   attributes: Array - Array of attributes which need to be updated, e.g. [{name: 'Speed', value:'200', readOnly: false}]
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false
*   **Return** - Returns a promise which resolved with the updated configuration
*   **Hooks fired**: beforeAttributeUpdated, beforeAttributeValidation, afterAttributeValidation, afterAttributeUpdated

```javascript
solution.updateOrderEnrichmentConfigurationAttribute(
  "2581f0f6-4841-34c1-c9e7-94a371d7e0c7",
  "1481f0f6-5841-34a1-b9e7-94a371d7e0c7",
  [{name: 'Speed', value: '200'}]
).then( configuration => console.log( configuration ) );
```

## Create Related Product

&lt;page_number&gt;35&lt;/page_number&gt;

---


## Page 36

A Related Product is created but it is not added to the Configuration yet.

To add it to a Configuration see addRelatedProduct().

*   **Function** - createRelatedProduct ( relatedProductName, attributeList )
*   **Parameters**
    *   relatedProductName: string - Name of the Related Product to be created
    *   attributeList: Array (Optional) - List of attributes with name and value, e.g. javascript [{name: "speed", value: { value: "200", displayValue: "200 mbps" }}]. If no list is provided, then default values from the schema would be used.
*   **Return** - New Related Product

```javascript
const relatedProduct = solution.createRelatedProduct( 'Mobile Subscription', attributeList );
```

## Add Related Product

Adds Related Product to the Configuration. This function must be used to add a Related Product over adding it directly on the Configuration, as this function fires hooks and updates the Solution structure.

*   **Function** - addRelatedProduct ( configurationGuid, relatedProduct, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - The GUID of the Configuration to add the Related Product to
    *   relatedProduct: Object - The Related Product object to be added (This is not the Related Product configuration)
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise that resolves with the Configuration to which the related product was added
*   **Hooks fired**: beforeRelatedProductAdd, afterRelatedProductAdd

```javascript
solution.addRelatedProduct( configurationGuid, relatedProduct )
  .then( configuration => console.log( configuration ) );
```

## Delete Related Product

Deletes the Related Product on the Configuration.

*   **Function** - deleteRelatedProduct ( configurationGuid, relatedProductGuid, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - The GUID of the Configuration from which to delete the Related Product
    *   relatedProductGuid: string - The Related Product's GUID
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise that resolves into the Configuration, after the Related Product is deleted.
*   **Hooks fired**: beforeRelatedProductDelete, afterRelatedProductDelete

&lt;page_number&gt;36&lt;/page_number&gt;

---


## Page 37

javascript
solution.deleteRelatedProduct(
    "2581f0f6-4841-34c1-c9e7-94a371d7e0c7",
    "1481f0f6-4841-34b1-c9e7-54a371d7e0c7"
).then( configuration => console.log( configuration ) );
```

## Get Add-Ons for Configuration

Returns all available Add-Ons for a particular Configuration. If the Configuration does not have a commercial product selected, it returns an empty list. If the solution uses pricing service, then Add-Ons will be fetched via PS GraphQL queries instead of using Add-On Manager Salesforce package.

*   **Function** - getAddonsForConfiguration( configurationGuid , skipHooks )
*   **Parameters**
    *   configurationGuid: string - Configuration's GUID
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise which resolves Add-On data (Record<string, IAddonDetailsMap>)
*   **Hooks fired**: beforeAddonDataInitialized, afterAddonDataInitialized

```javascript
// use the solution in case add-ons are on the main component
const component = solution.getComponent( "Sites" );
const addons = component.getAddonsForConfiguration(
    "1341f0f6-4841-44c1-c9e7-84a371d7e0c7", false
).then(addonData => console.log(addonData));
```

## Add Add-On

Adds an Add-On to the Configuration. This function must be used to add Add-Ons instead of adding it directly on the Configuration, as this function fires hooks, and updates the Solution structure.

*   **Function** - addAddOn ( configurationGuid, addOn, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - Configuration's GUID
    *   addOn: Add-on - The Add-On details obtained from a list of Add-Ons returned by getAddonsForConfiguration()
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise that resolves with the Configuration to which the Add-On was added
*   **Hooks fired**: beforeRelatedProductAdd, afterRelatedProductAdd

```javascript
const addOn = {
    "id": "a0z3z00000KX1siAAD",
    "name": "Generic AO A",
    "recurringPrice": 9,
    "quantity": 1,
    "productDefinitionName": "",
    "relatedProductName": "Generic",
    "association": {
        "id": "a1I3z00000GqMPQEA3",

---


## Page 38

json
"groupName": "Grp 1",
"max": 9999,
"min": 1,
"defaultQuantity": 1
}
}
// use the solution in case add-ons are on the main component
const component = solution.getComponent( "Sites" );
component.addAddOn( "1341f0f6-4841-44c1-c9e7-84a371d7e0c7", addOn )
.then( configuration => console.log( configuration ) );
```

## Delete Add-On

Deletes the Add-On on the Configuration.

*   **Function** - deleteAddon( configurationGuid, addonConfigurationGuid, skipHooks = false )
*   **Parameters**
    *   configurationGuid: string - Configuration's GUID
    *   addonConfigurationGuid: string - Add-On's configuration GUID
    *   skipHooks: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
*   **Return** - Promise that resolves with the Configuration, from which the Add-On was deleted
*   **Hooks fired**: beforeRelatedProductDelete, afterRelatedProductDelete

```javascript
// use the solution in case add-ons are on the main component
const component = solution.getComponent( "Sites" );
component.deleteAddon(
    "1341f0f6-4841-44c1-c9e7-84a371d7e0c7",
    "2581f0f6-4841-34c1-c9e7-94a371d7e0c7"
).then( configuration => console.log( configuration ) );
```

## Validate

Validates the Solution for errors. It will recursively try to validate all child Components and the Configurations within them.

*   **Function** - validate()
*   **Return** - Boolean indicating if the Solution/Component is valid
*   **Hooks fired** - No hooks fired

```javascript
const result = solution.validate();
```

## validateWithHooks

&lt;page_number&gt;38&lt;/page_number&gt;

---


## Page 39

Validates the Solution using validate() but also wraps it with before and after validate hooks. These hooks will only be fired if it is explicitly called with this function. To abort validation, the before hook should return false. The final result is returned from the after hook. In case the hook afterSolutionValidate returns false, it should also set the appropriate solution/configurations error states and messages.

*   **Function** - validateWithHooks()
*   **Return** - Promise<\*\*boolean\*\*> indicating if the Solution/Component is valid
*   **Hooks fired** - beforeSolutionValidate, afterSolutionValidate

```javascript
const result = await solution.validateWithHooks();
```

## Update Status

Based on the Solution values of disabled, error, and step flags, the status of the Solution is set to.

*   **Function** - updateStatus()
*   **Return** - Status of the Solution

```javascript
const configuration = solution.updateStatus( param );
```

## Lock Component

Locks the Component for editing of specific usecases.

*   **Function** - lock( lockType, value = true )
*   **Parameters**
    *   lockType: string - Type of lock "Commercial" or "OrderEnrichment"
    *   value: Boolean (Optional) - By default this will lock the Component. Pass false to unlock.
*   **Return** - The lock status

```javascript
component.lock( 'Commercial', true ); // to lock
component.lock( 'Commercial', false ); // to unlock
```

## Validate Configuration Attribute

Validates the Configuration attribute.

*   **Function** - validateConfigurationAttribute( configuration, attribute, updateMap )
*   **Parameters**
    *   configuration - Configuration whose Attribute is updated
    *   attribute - Attribute object to be updated
    *   updateMap - Object - Dictionary of property and values to be updated
*   **Return** - Boolean indicating if the Attribute is valid

&lt;page_number&gt;39&lt;/page_number&gt;

---


## Page 40

*Error processing this page: cannot access local variable 'e' where it is not associated with a value*


## Page 41

*   **Function** - getConfigurationsIds ()
*   **Return** - Map<string, string> - Map having Configuration GUIDS as keys and configuration database Ids as values

```javascript
const configurationsByIds = solution.getConfigurationsIds();
```

## Get All Configurations

Returns all current Solution's Configurations (including those in child components), mapped by their GUIDs.

*   **Function** - getAllConfigurations ()
*   **Return** - Map<string, Configuration> - Map having Configuration GUIDS as keys and Configuration objects as values

```javascript
const configurationsByGuids = solution.getAllConfigurations();
```

## Get Configuration By database Id

Returns a configuration having a database Id as specified in the parameter. The check order is:

*   current component
*   related components
*   child components
*   **Function** - getConfigurationById ( configurationId )
*   **Parameters**
    *   configurationId: string - database Id of the required configuration
*   **Return** - Configuration - object representing the DB record with the specified Id, or undefined

```javascript
const configuration = solution.getConfigurationById('2581f0f6-4841-34c1-c9e7-94a371d7e0c7');
```

## Get Configuration By Replaced Id

Returns a configuration which replaced a Configuration with a specified Id. The check order is:

*   current component
*   related components
*   child components
*   **Function** - getConfigurationByReplacedId ( replacedConfigId )
*   **Parameters**
    *   replacedConfigId: string - SFDC Id of the replaced Configuration
*   **Return** - Configuration, or undefined if no relevant configuration was found

```javascript
const replacedConfiguration = solution.getConfigurationByReplacedId('00D180000000000');
```

&lt;page_number&gt;41&lt;/page_number&gt;

---


## Page 42

javascript
const configuration = solution.getConfigurationByReplacedId('a1c1f000000CpuF');
```

## Mark Order Enrichment Configurations as Read-Only

Marks Order Enrichment Configurations specified by their GUIDs as either Read-Only or Editable, depending on the value of the flag.

*   **Function** - `markOEConfigurationsReadOnly ( oeConfigurationFlags )`
*   **Parameters**
    *   `oeConfigurationFlags`: `Record<string, boolean>` - Map containing "isReadOnly" Boolean flag value for each Order Enrichment Configuration specified by its GUID as a key
*   **Return** - `string[]` - List of GUIDs of OE Configurations with updated "isReadOnly" information

```javascript
const updatedOEConfigurationGuids = solution.
  markOEConfigurationsReadOnly({
    "2581f0f6-4841-34c1-c9e7-94a371d7e0c7": true,
    "34c1f0f6-4841-2581-c9e7-94a371d7e0c7": false
  });
```

## Update Quantity for a QBS configuration

Validates if the quantity can be updated for the QBS configuration by checking the min and max for its Order Enrichments, that are configured with match quantity as true. It runs the quantity update hooks, updates the configuration quantity, and adds the default OE configurations to all its associated Order Enrichments that have match configuration quantity set to true. Should be called from the context of the component to which the QBS configuration belongs.

*   **Function** - `updateConfigurationQuantity(configurationGuid , quantity , skipHooks, matchOe)`
*   **Parameters**
    *   `configurationGuid`: string - GUID of the QBS Configuration
    *   `quantity`: Number - Quantity value to be updated
    *   `skipHooks`: Boolean (Optional) - If true, then hooks will be ignored. Default is false.
    *   `matchOe`: Boolean (Optional) - If false, then QBS OEs will not be added to match the new quantity. Default is true.
*   **Return** - Object (UpdateConfigurationQuantityResponse) - Object containing the updated configuration and an optional warning message, if there was any warning as part of the quantity update
*   **Hooks fired**: `beforeQuantityUpdated`, `afterQuantityUpdated`

```javascript
solution.updateConfigurationQuantity('eebeb9d5-c8d1-43c7-b0c8-c0864a006ae6', 10);
```

## Configuration

&lt;page_number&gt;42&lt;/page_number&gt;

---


## Page 43

# Properties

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
      <td>addonErrorMessages</td>
      <td>Array</td>
      <td>Result of min-max validations for Add-Ons if the configuration has Add-Ons</td>
    </tr>
    <tr>
      <td>attributes</td>
      <td>Object</td>
      <td>Dictionary of attributes keyed by attribute names (lowercase)</td>
    </tr>
    <tr>
      <td>cloneOriginalGuid</td>
      <td>number</td>
      <td>GUID of the original configuration from which the configuration is cloned</td>
    </tr>
    <tr>
      <td>configCurrency</td>
      <td>string</td>
      <td>Configuration currency</td>
    </tr>
    <tr>
      <td>configurationMessage</td>
      <td>string</td>
      <td>Error message from Configurator</td>
    </tr>
    <tr>
      <td>configurationName</td>
      <td>string</td>
      <td>Configuration's names which is by default the component name plus its index</td>
    </tr>
    <tr>
      <td>configurationStatus</td>
      <td>string</td>
      <td>Status set by Configurator</td>
    </tr>
    <tr>
      <td>contractTerm</td>
      <td>number</td>
      <td></td>
    </tr>
    <tr>
      <td>dirty</td>
      <td>Boolean</td>
      <td>Indicates the Id of any of the configuration attributes which were updated</td>
    </tr>
    <tr>
      <td>disabled</td>
      <td>Boolean</td>
      <td>If disabled, the configuration should not be edited</td>
    </tr>
    <tr>
      <td>errorMessage</td>
      <td>string</td>
      <td>Any validation errors on the configuration</td>
    </tr>
    <tr>
      <td>errorMessages</td>
      <td>Array</td>
      <td>Array of all error messages by attributes</td>
    </tr>
    <tr>
      <td>error</td>
      <td>Boolean</td>
      <td>Indicates if any of the attributes are in error</td>
    </tr>
    <tr>
      <td>externalDiscounts</td>
      <td>Discount Array</td>
      <td>Array of external discounts of configuration</td>
    </tr>
    <tr>
      <td>guid</td>
      <td>string</td>
      <td>Globally unique Id which is generated when the configuration is created</td>
    </tr>
    <tr>
      <td>id</td>
      <td>string</td>
      <td>Salseforce Id assigned to the configuration</td>
    </tr>
    <tr>
      <td>index</td>
      <td>number /undefined</td>
      <td>QBS index of the order enrichment after split</td>
    </tr>
    <tr>
      <td>oldQbsIndex</td>
      <td>number /undefined</td>
      <td>QBS index of the order enrichment before split</td>
    </tr>
    <tr>
      <td>isFromMacBasket</td>
      <td>Boolean</td>
      <td>Indicates if the configuration is a MAC configuration and has replaced configuration Id</td>
    </tr>
    <tr>
      <td>ignoreForSubmit</td>
      <td>Boolean</td>
      <td>Indicates if the configuration will be ignored in the Submit Solution Job</td>
    </tr>
    <tr>
      <td>isOffer</td>
      <td>Boolean</td>
      <td>Indicates if the configuration was created from an offer</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;43&lt;/page_number&gt;

---


## Page 44

<table>
  <tr>
    <td>oeErrorMessages</td>
    <td>Array</td>
    <td>Array of all the error messages from the order enrichment configurations</td>
  </tr>
  <tr>
    <td>oneOffPrice</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>orderEnrichmentReadonly</td>
    <td>Boolean</td>
    <td>Flag stating whether modifications to the current Order Enrichment configuration are prevented. Defaults to false</td>
  </tr>
  <tr>
    <td>orderEnrichmentSave</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>originalMacQuantity</td>
    <td>number</td>
    <td>Defaults to 1</td>
  </tr>
  <tr>
    <td>other</td>
    <td>Object</td>
    <td>Place to hold any additional information. This property is serialized before saving</td>
  </tr>
  <tr>
    <td>parent</td>
    <td>string</td>
    <td>The Id of the parent component of the configuration</td>
  </tr>
  <tr>
    <td>pcAttributesReverseMappings</td>
    <td>ReverseMappedAttribute[]</td>
    <td>To store reverse mappings for attributes which are not in the schema</td>
  </tr>
  <tr>
    <td>productDefinitionId</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>quantity</td>
    <td>string</td>
    <td>Configuration's quantity</td>
  </tr>
  <tr>
    <td>recurringPrice</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>relatedProductErrorMessages</td>
    <td>Array</td>
    <td>Array of error messages from the related product configurations</td>
  </tr>
  <tr>
    <td>reverted</td>
    <td>Boolean</td>
    <td>Indicates if the configuration was reverted as part of the previous save</td>
  </tr>
  <tr>
    <td>reverseMappings</td>
    <td>ReverseMappedAttribute[]</td>
    <td>To store reverse mappings</td>
  </tr>
  <tr>
    <td>configuratorErrorMessages</td>
    <td>Array</td>
    <td>Array of validation error messages from the Configurator Service</td>
  </tr>
  <tr>
    <td>replacedConfigId</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>softDeleted</td>
    <td>Boolean</td>
    <td>Indicates if the Configuration is softDeleted or not</td>
  </tr>
  <tr>
    <td>solutionId</td>
    <td>string</td>
    <td>The solution to which the configuration belongs to</td>
  </tr>
  <tr>
    <td>statusMessage</td>
    <td>string</td>
    <td>This is the message which can be set by using APIs</td>
  </tr>
  <tr>
    <td>status</td>
    <td>Boolean</td>
    <td>This can be set by the user using APIs</td>
  </tr>
  <tr>
    <td>totalContractValue</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>totalOneOffCharge</td>
    <td>number</td>
    <td></td>
  </tr>
  <tr>
    <td>totalRecurringCharge</td>
    <td>number</td>
    <td></td>
  </tr>
</table>

&lt;page_number&gt;44&lt;/page_number&gt;

---


## Page 45

## Update Attribute

Updates the simple configurations attributes and will not run any business rules or side effects like marking configuration's dirty flag.

*   **Function** - `updateAttribute( name, data )`
*   **Parameters**
    *   `name`: string - Name of the attribute to be updated.
    *   `data`: Object - A dictionary of property - value e.g `{value: 'test', displayValue: 'test', readOnly: false}`
*   **Return** - The updated configuration

```javascript
const updateData = { value: '200', displayValue: '200 mbps', readOnly: false };
const configuration = configuration.updateAttribute( 'Speed', updateData );
```

## Get Attribute

Finds the attribute on the configuration.

*   **Function** - `getAttribute( name )`
*   **Parameters**
    *   `name`: string - Name of the attribute to be fetched.
*   **Return** - Returns the attribute

```javascript
const attribute = configuration.getAttribute( 'Speed' );
```

## Get Attributes by other

Returns the attributes by other field value

*   **Function** - `getAttributeByOther( otherValue )`
*   **Parameters**
    *   `otherValue`: string - Value of 'other' field
*   **Return** - Returns the array of attributes

```javascript
const attributes = configuration.getAttributeByOther( '_SOFT_DELETE_' );

---


## Page 46

## Get Attributes

Returns all the attributes on the configuration.

*   **Function** - getAttributes ()
*   **Return** - Returns a dictionary of attributes with attribute names as keys

```javascript
const attributes = configuration.getAttributes();
```

## Get Calculation Type

Returns the type of calculation attribute.

*   **Function** - getCalculationType ( attribute )
*   **Return** - Returns a type of calculation attribute

```javascript
const attribute = configuration.getAttribute( 'TestCalculation' );
const type = configuration.getCalculationType(attribute);
```

## Validate

Validates all child products and attributes for errors.

*   **Function** - validate ()
*   **Return** - Returns the Boolean indicating if the configuration is valid

```javascript
const result = configuration.validate();
```

## Clone

Clones the configuration along with any child configurations (Related/Site product, Add-Ons, etc.).

*   **Function** - clone ( skipValidation = false )
*   **Parameters**
    *   skipValidation: Boolean (Optional) - If true validation will be skipped
*   **Return** - New cloned configuration

```javascript
const configuration = configuration.clone();

---


## Page 47

## Get Min-Max for Add-Ons

If the configuration has Add-Ons, then the other property should be updated with the min-max rules grouped by group name. This function will return the min-max rules if defined.

*   **Function** - getMinMaxByGroup ()
*   **Return** - Returns an object with group names as keys and min/max as value, e.g. `{{'RP 1': { min: 0, max: 5 }}}`

```javascript
const minMaxRules = configuration.getMinMaxByGroup();
```

## Get added Add-On

Returns a dictionary of Add-Ons added to the configuration.

*   **Function** - getAddons ()
*   **Return** - Dictionary of Add-Ons added

```javascript
const listOfAddons = configuration.getAddons();
```

## Get added Related Products

Returns a dictionary of Related Products added to the configuration.

*   **Function** - getRelatedProducts ()
*   **Return** - Dictionary of Related Products added

```javascript
const listOfRelatedProducts = configuration.getRelatedProducts();
```

## Get added Order Enrichment Configurations

Returns a dictionary of Order Enrichment configurations added to the configuration.

*   **Function** - getOrderEnrichments ()
*   **Return** - Dictionary of Order Enrichments added keyed by their GUID's

```javascript
const listOfOE = configuration.getOrderEnrichments();
```

## Get valid Related Products or Add-Ons

Returns a dictionary of valid Related Products or Add-Ons that are not softDeleted.

&lt;page_number&gt;47&lt;/page_number&gt;

---


## Page 48

*   **Function** - getValidRelatedProductsByType( type )
*   **Parameters**
    *   type: ProductOptionType - Either 'Add-On Component' or 'Related Component';
*   **Return** - Dictionary of valid Related Products or Add-Ons

```javascript
const validRelatedProducts = configuration.
    getValidRelatedProductsByType('Related Component');
const validAddons = configuration.getValidRelatedProductsByType
    ('Add-On Component');
```

## Check if Configuration is in MACD Basket

Checks if the current configuration is from a MAC Basket and has a replaced Configuration Id to it.

*   **Function** - isMacBasketConfiguration ()
*   **Return** - Boolean indicating whether the Configuration is from a MACD basket

```javascript
const isInMacd = configuration.isMacBasketConfiguration();
```

## Check if Configuration in a MACD Basket is editable

Checks if the configuration is added to the MAC basket or if the In-Memory MACD process has been completed.

*   **Function** - isMacBasketEditable ()
*   **Return** - Boolean indicating whether the Configuration in MACD basket is editable

```javascript
const canEditConfiguration = configuration.isMacBasketEditable();
```

## Set Quantity

Sets the quantity for the current configuration and also marks the configuration as QBS if quantity is greater than 1

*   **Function** - setQuantity ( quantity, osNamespace )
*   **Parameters**
    *   quantity: number - The quantity to be set for the current configuration
    *   osNamespace: string (Optional) - Orders & Subscriptions Package Namespace
*   **Return** - Undefined value

```javascript
configuration.setQuantity(1);
or
configuration.setQuantity(5, 'csordtelcoa');
or

---


## Page 49

java
configuration.setQuantity(5, 'csordmedia');
```

# Related Product

## Properties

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
      <td>configurationId</td>
      <td>string</td>
      <td>The Configuration Id</td>
    </tr>
    <tr>
      <td>componentId</td>
      <td>string</td>
      <td>The related component from which the Configuration was created</td>
    </tr>
    <tr>
      <td>configuration</td>
      <td>Object</td>
      <td>The related Product Configuration</td>
    </tr>
    <tr>
      <td>error</td>
      <td>Boolean</td>
      <td>Indicates if the Configuration attributes have errors</td>
    </tr>
    <tr>
      <td>errorMessage</td>
      <td>string</td>
      <td>Error message from the Configuration</td>
    </tr>
    <tr>
      <td>groupName</td>
      <td>string</td>
      <td>The Related Product group name</td>
    </tr>
    <tr>
      <td>guid</td>
      <td>string</td>
      <td>GUID of the Configuration</td>
    </tr>
    <tr>
      <td>imageUrl</td>
      <td>string</td>
      <td>Same value as on the Related Product component</td>
    </tr>
    <tr>
      <td>isFromMacBasket</td>
      <td>Boolean</td>
      <td>Indicates if the Related Product is from a MAC basket</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>Same as the Configuration name</td>
    </tr>
    <tr>
      <td>oneOffCharge</td>
      <td>number</td>
      <td>The one-off charge value for the Configuration calculated after processing the Solution</td>
    </tr>
    <tr>
      <td>productDefinitionId</td>
      <td>string</td>
      <td>The Product Definition related to the Solution definition of the Related Proudct component</td>
    </tr>
    <tr>
      <td>parentComponent</td>
      <td>string</td>
      <td>The is the component where the parent Configuration is, not the Related Product component</td>
    </tr>
    <tr>
      <td>relatedProductName</td>
      <td>string</td>
      <td>Name of the Related Product component</td>
    </tr>
    <tr>
      <td>recurringCharge</td>
      <td>number</td>
      <td>The recurring charge value for the Configuration calculated after processing the Solution</td>
    </tr>
    <tr>
      <td>type</td>
      <td>string</td>
      <td>Related ProductComponent type. Either "Related Component" or "Add On Component"</td>
    </tr>
  </tbody>
</table>

## Validate

Validates the product's configuration for errors.

*   **Function** - validate()
*   **Return** - Returns a Boolean indicating if the product is valid

&lt;page_number&gt;49&lt;/page_number&gt;

---


## Page 50

typescript
const result = relatedProduct.validate();
```

## Clone

Clones the related product

*   **Function** - clone ()
*   **Return** - New cloned related product

```typescript
const clonedRelatedProduct = relatedProduct.clone();
```

## Attribute

### Properties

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
      <td>columns</td>
      <td>string</td>
      <td>Defines which fields to show in the lookup dialog</td>
    </tr>
    <tr>
      <td>customCSSClasses</td>
      <td>string[]</td>
      <td>Custom CSS classes used to style the attribute in GridView</td>
    </tr>
    <tr>
      <td>displayColumn</td>
      <td>string</td>
      <td>Lookup Attributes: defines which field will be used as the display value.<br>Calculation Attributes: defines which field to store the value in.</td>
    </tr>
    <tr>
      <td>displayValue</td>
      <td>string</td>
      <td>For fields like Options and Lookups that have different values to be displayed rather than the value property</td>
    </tr>
    <tr>
      <td>expression</td>
      <td>string</td>
      <td>Used for Calculation attributes. Please refer to the description of the Simple Calculation attribute type for more information</td>
    </tr>
    <tr>
      <td>errorMessage</td>
      <td>string</td>
      <td>Error message explaining the attribute error after validations</td>
    </tr>
    <tr>
      <td>error</td>
      <td>Boolean</td>
      <td>Flag indicating if the attribute has errors</td>
    </tr>
    <tr>
      <td>helpText</td>
      <td>string</td>
      <td>Help text to be shown next to the attribute field in the UI</td>
    </tr>
    <tr>
      <td>impactsPrice</td>
      <td>Boolean</td>
      <td>Indicates if the attribute's value will impact the price of the product</td>
    </tr>
    <tr>
      <td>externalCharge</td>
      <td>Boolean</td>
      <td>Defines the attribute as an external charge, which means it takes part in pricing calculations and contributes to the final price of the product</td>
    </tr>
    <tr>
      <td>label</td>
      <td>string</td>
      <td>Label text for attributes fields</td>
    </tr>
    <tr>
      <td>lookup</td>
      <td>string</td>
      <td>Name of the lookup attribute in the configurations attribute list which the calculation should be dependent on</td>
    </tr>
    <tr>
      <td>lookupClass</td>
      <td>string</td>
      <td>For lookup attributes. Defines which class is used</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;50&lt;/page_number&gt;

---


## Page 51

<table>
  <tr>
    <td><b>name:</b></td>
    <td>string</td>
    <td>Name of the attribute</td>
  </tr>
  <tr>
    <td><b>options</b></td>
    <td>Array of Objects</td>
    <td>List of options for the picklist [{value: '', label: ''}]. (Label is optional, will display the value in absence of label)</td>
  </tr>
  <tr>
    <td><b>parent</b></td>
    <td>string</td>
    <td>The configuration Id which the attribute belongs to</td>
  </tr>
  <tr>
    <td><b>readOnly</b></td>
    <td>Boolean</td>
    <td>Flag indicating if the attribute is read-only</td>
  </tr>
  <tr>
    <td><b>referencedAttributes</b></td>
    <td>string[]</td>
    <td>referenced Attributes for the Price Item attribute. Used in fetching Add-Ons</td>
  </tr>
  <tr>
    <td><b>required</b></td>
    <td>Boolean</td>
    <td>Flag indicating that the Id of this attribute can be empty</td>
  </tr>
  <tr>
    <td><b>scale</b></td>
    <td>number</td>
    <td>Used by decimal type attributes to calculate the number of decimal places</td>
  </tr>
  <tr>
    <td><b>showInUi</b></td>
    <td>Boolean</td>
    <td>Flag indicating if the field should be displayed in the UI</td>
  </tr>
  <tr>
    <td><b>status</b></td>
    <td>Boolean</td>
    <td>Status of the attribute to be set by APIs or other sources</td>
  </tr>
  <tr>
    <td><b>type</b></td>
    <td>string</td>
    <td>Type of the attribute. Please refer to Attribute documentation to know the supported types</td>
  </tr>
  <tr>
    <td><b>validation</b></td>
    <td>string</td>
    <td>Used to define a custom Regular Expression to validate user input</td>
  </tr>
  <tr>
    <td><b>validationErrorMessage</b></td>
    <td>string</td>
    <td>Custom validation error to be set by the user via APIs or other sources</td>
  </tr>
  <tr>
    <td><b>value</b></td>
    <td>string</td>
    <td>The actual value of the attribute</td>
  </tr>
  <tr>
    <td><b>width</b></td>
    <td>string</td>
    <td>Width of the Attribute column in GridView</td>
  </tr>
  <tr>
    <td><b>solutionOutputMapping</b></td>
    <td>string</td>
    <td>The API name of the Solution object field to which the attribute value will be mapped</td>
  </tr>
</table>

## Validate

Validates the attribute

*   **Function** - validate()
*   **Return** - Returns the Boolean indicating if the attribute is valid

```javascript
const result = attribute.validate();
```

## Update Attribute

Updates the attribute

*   **Function** - update( data )
*   **Parameters**
    *   **data**: Object - Dictionary of property and values to be updated

---


## Page 52

*   **Return** - Updated attribute

```javascript
const attribute = attribute.update( { value: '200', displayValue: '200 mbps' } );
```

## Plugins

Solution Management Console allows clients to hook into predefined events and react to them. Plugins are defined per Solution Template or Basket. All Solutions for a given Template use the same Plugin.

### Plugin Types

*   **Schema Plugin** - Schema Plugins are defined per Solution Template. All Solutions for that solution template use the same plugin. Multiple Schema plugins can be registered for a Solution Template and all plugins are shared across Baskets. Please refer to the Schema Plugin Hooks section to learn more about the hooks exposed by it.
*   **Basket Plugin** - Basket Plugin is defined per Basket and is shared across all Baskets. There can be only one Basket Plugin registered for the whole Basket. Please refer to the Basket Plugin Hooks section to learn more about the hooks exposed by it.

### Registering Plugins

Once the Solution Manager has been created we can use the `registerPlugin` method to register and get the Plugin to extend custom logic. Multiple Plugins can be registered for a Solution Template, by passing a secondary optional settings parameter with a unique name and Solution Template Schema Name. Please note that plugins are shared across Baskets.

All plugin functions are async. When overriding them please make sure they all return a promise. Even then, hooks which don't expect a return value must be resolved as an empty promise.

*   **Function** - `registerPlugin( pluginName, settings )`
*   **Parameters**
    *   `pluginName`: string - Plugin name should be the same as the Solution Template's name
    *   `settings`: PluginSetting (Optional) - Enables multiple plugins to be registered for a Solution Template

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Required</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>Yes</td>
      <td>Unique Name of the Plugin</td>
    </tr>
    <tr>
      <td>type</td>
      <td>PluginType</td>
      <td>Yes</td>
      <td>Available values: 'schema'</td>
    </tr>
    <tr>
      <td>serviceOnly</td>
      <td>Boolean</td>
      <td>Yes</td>
      <td>If true, runs in nodejs env only. Otherwise, the plugin is supported in browser only</td>
    </tr>
    <tr>
      <td>weight</td>
      <td>number</td>
      <td></td>
      <td>Priority of the Plugin</td>
    </tr>
    <tr>
      <td>schemaName</td>
      <td>string</td>
      <td></td>
      <td>Should be same as the Solution Template's name (Solution Definition Schema Name)</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;52&lt;/page_number&gt;

---


## Page 53

<table>
  <tr>
    <td>isDefault</td>
    <td>Boolean</td>
    <td>Determines if the plugin is the default plugin</td>
  </tr>
  <tr>
    <td>enabled</td>
    <td>Boolean</td>
    <td>Enables or disables the plugin</td>
  </tr>
</table>

**NOTE:** A Generic Plugin can also be registered common for all Solution Templates by setting isDefault as true, and schemaName as empty in the settings.

*   **Return** - Registered plugin object.

## Registering and writing Plugins in Nodejs env

*   Require/import the plugin in the file:

```javascript
const RingNetworkPlugin = require("./path-to-plugin-1.js");
```

*   Once the Solution Manager is created, register a plugin. The schemaName property on the plugin settings should match the schema name of the Solution Definition (solution.schema.name). On the components, it's solution.schema.solutionSchemaName which will always point to the main Solution schema name.

```javascript
const solutionManager = new SolutionManager(restCallback,
{connectionType: ConnectionType.Callback});
const ringPluginSettings = {
  serviceOnly: true,
  type: 'schema',
  name: 'ring plugin',
  schemaName: 'Ring Network Schema Name',
  weight: -1,
  isDefault: false,
  enabled: true
};
const ringNetworkPluginFromSolutionManager = solutionManager.registerPlugin(' ', ringPluginSettings);
```

*   The register plugin function will return a plugin object which should be passed to the plugin to override.

```javascript
RingNetworkPlugin(ipvpnPluginFromSolutionManager);
```

*   This process should be done before loading a Basket, else the Solution will not have the plugins registered.

```javascript
// Example plugin file
// Plugin is the object passed to this module which is overridden

---


## Page 54

javascript
(ipvpnPluginFromSolutionManager, ringNetworkPluginFromSolutionManager)
module.exports = (Plugin) => {

if(!Plugin){
    throw Error('Unable to create plugin');
}

// using async/await
Plugin.beforeSave = async (solution) => {
    console.log('Plugin beforeSave', complexProduct);
    return false;
};

// using promise
Plugin.afterSave = function(solution) {

    console.log('Plugin afterSave', complexProduct);
    return Promise.resolve(true);
};

// ... other hooks to override
return Plugin;
}
```

## Writing Plugins for the Salesforce UI

Solution Management UI on Salesforce plugins is included via JSON utils custom setting. The registration of a plugin is done in the plugin script file by listening to the custom DOM event SolutionConsoleReady.

```javascript
// Example plugin file

if(!CS || !CS.SM) {
    throw Error('Solution Console Api not loaded?');
}

if (CS.SM.registerPlugin) {
    window.document.addEventListener('SolutionConsoleReady', function ()
    {
        const ringPluginSettings = {
            serviceOnly: false,
            type: 'schema',
            name: 'ring plugin',
            schemaName: 'Ring Network',
            weight: -1,
            isDefault: false,
            enabled: true
        };
        CS.SM.registerPlugin('', ringPluginSettings) // register the plugin in the Solution Manager
    });
}

---


## Page 55

javascript
.then(plugin => updatePlugin(plugin)); // pass it to custom function to override the hooks
});
}

function updatePlugin (Plugin) {
console.log('Loaded ring network plugin');

// using async/await
Plugin.beforeSave = async (solution) => {

console.log('Plugin beforeSave', complexProduct);
return false;
};

// using promise
Plugin.afterSave = function(solution) {

console.log('Plugin afterSave', complexProduct);
return Promise.resolve(true);
};

// ... other hooks to override
}
```

## Schema Plugin Hooks

Each Schema Plugin can implement one of the following hooks:

*   **beforeSave** - invoked before the save. It can be used to prevent a save in case of a failed business validation.
    *   `function(solution, configurationsProcessed, saveOnlyAttachment, configurationGuids)`
        *   **solution**: The Solution being saved
        *   **configurationsProcessed**: (Boolean) If configurations need to be processed
        *   **saveOnlyAttachment**: (Boolean) True if auto save. Will only save Solution as attachment.
        *   **configurationGuids**: (Array) list of GUIDs if this save is used to save a subset of configs
*   **afterSave** - invoked after the save is completed
    *   `function(saveResult, configurationsProcessed, saveOnlyAttachment, configurationGuids)`
        *   **saveResult**: (SaveSolutionResult) SaveSolutionResult Object containing the save result details and the updated Solution

```json
{
failedConfigurations: Array<string>;
completed: boolean;
error?: string;
solution: Solution;
}
```

&lt;page_number&gt;55&lt;/page_number&gt;

---


## Page 56

*   **configurationsProcessed**: (Boolean) If configurations need to be processed
*   **saveOnlyAttachment**: (Boolean) True if autosave. Will only save Solution as an attachment
*   **configurationGuids**: (Array) list of GUIDs if this save is used to save a subset of configs
*   **beforeSolutionDelete** - invoked before a Solution is deleted. It can be used to prevent delete in case of a failed business validation.
    *   function( solution )
        *   solution: The Solution being deleted.
*   **afterSolutionDelete** - invoked after the delete is completed
    *   function( solution )
        *   solution: The Solution deleted.
*   **afterSolutionLoaded** - invoked after a Solution is updated using the updateSolution() API function and/or after submitSolution()
    *   function( solutionBeforeUpdate, solutionAfterUpdate )
        *   solutionBeforeUpdate: The Solution before update.
        *   solutionAfterUpdate: The Solution after update.
*   **beforeConfigurationAdd** - invoked before a new Configuration is added. To prevent the Add action, resolve the hook with false.
    *   function ( component, configuration )
        *   component: Component where the Configuration needs to be added
        *   configuration: Configuration being added
*   **afterConfigurationAdd** - invoked after a Configuration is added
    *   function ( component, configuration)
        *   component: Component object where the Configuration was added
        *   configuration: Configuration which was added
*   **beforeConfigurationDelete** - invoked before a Configuration is deleted. To prevent the Delete action, resolve the hook with Boolean false.
    *   function ( component, configuration )
        *   component: Component object where the Configuration resides
        *   configuration: Configuration being deleted
*   **afterConfigurationDelete** - invoked after a Configuration is deleted.
    *   function ( component, configuration )
        *   component: Component object where the configuration resides
        *   configuration: Configuration which was deleted
*   **beforeConfigurationClone** - invoked before a Configuration is cloned. To prevent the Clone action, resolve the hook with false.
    *   function ( component, configuration, copies )
        *   component: Component where the configuration needs to be cloned
        *   configuration: Configuration being cloned
        *   copies: Number of times the source Configuration should be cloned
*   **afterConfigurationClone** - invoked after a Configuration is cloned
    *   function ( component, configurations, copies )
        *   component: Component object where the Configuration was cloned
        *   configurations: Array of cloned Configurations

&lt;page_number&gt;56&lt;/page_number&gt;

---


## Page 57

*   **copies**: Number of times the source configuration was cloned
*   **beforeSolutionValidate** - invoked before a Solution is validated but only when using validateWithHooks. To prevent the validation action, resolve the hook with Boolean false.
    *   function (solution)
        *   solution: Solution object on which a validation is called
*   **afterSolutionValidate** - invoked before an Attribute is updated. To prevent the Update action, resolve the hook with Boolean false.
    *   function (component)
        *   solution: Solution object on which validation is called
        *   validationResult: The result of solution.validate() is passed to the hook, so it can either be returned as is or be changed
*   **beforeOrderEnrichmentConfigurationAdd** - invoked before a new Order Enrichment Configuration is added. To prevent the Add action, resolve the hook with Boolean false.
    *   function (component, configuration, orderEnrichmentConfiguration)
        *   component: Component object where the configuration resides
        *   configuration: Configuration to which the Order Enrichment needs to be added
        *   orderEnrichmentConfiguration: Order Enrichment Configuration which is being added
*   **afterOrderEnrichmentConfigurationAdd** - invoked after an Order Enrichment Configuration is added
    *   function (component, configuration, orderEnrichmentConfiguration)
        *   component: Component object where the configuration resides
        *   configuration: Configuration to which Order Enrichment was added
        *   orderEnrichmentConfiguration: Order Enrichment Configuration which was added
*   **beforeOrderEnrichmentConfigurationDelete** - invoked before an Order Enrichment Configuration is deleted. To prevent the Delete action, resolve the hook with Boolean false.
    *   function (component, configuration, orderEnrichmentConfiguration)
        *   component: Component object where the configuration resides
        *   configuration: Configuration from which Order Enrichment needs to be deleted
        *   orderEnrichmentConfiguration: Order Enrichment Configuration which is being deleted
*   **afterOrderEnrichmentConfigurationDelete** - invoked after Order Enrichment Configuration is deleted
    *   function (component, configuration, orderEnrichmentConfiguration)
        *   component: Component object where the configuration resides
        *   configuration: Configuration from which Order Enrichment was deleted
        *   orderEnrichmentConfiguration: Order Enrichment Configuration which was deleted
*   **beforeRelatedProductAdd** - invoked before a new Related Product/Add-On is added. To prevent the Add action, resolve the hook with Boolean false.
    *   function (component, configuration, relatedProduct) - The configuration parameter is the configuration to which the Related product is added to
        *   component: Component object where the configuration resides
        *   configuration: Configuration to which the Related Product needs to be added
        *   relatedProduct: Related Product that needs to be added
*   **afterRelatedProductAdd** - invoked after a Related Product/Add-On is added to the component
    *   function (component, configuration, relatedProduct)
        *   component: Component object where the configuration resides
        *   configuration: Configuration to which the Related Product needs to be added
        *   relatedProduct: Related Product that was added

&lt;page_number&gt;57&lt;/page_number&gt;

---


## Page 58

*   **beforeRelatedProductDelete** - invoked before a Related Product/Add-On is deleted. To prevent the Delete action, resolve the hook with Boolean false.
    *   function (component, configuration, relatedProduct)
        *   component: Component object where the configuration resides
        *   configuration: Configuration from which the Related Product needs to be deleted
        *   relatedProduct: Related Product that needs to be deleted
*   **afterRelatedProductDelete** - invoked after a Related product/Add-On is deleted
    *   function (component, configuration, relatedProduct)
        *   component: Component object where the configuration resides
        *   configuration: Configuration from which the Related Product was deleted
        *   relatedProduct: Related Product that was deleted
*   **beforeAttributeUpdated** - invoked before an Attribute is updated. To prevent the Update action, resolve the hook with Boolean false.
    *   function(component, configuration, attribute, newValuesMap)
        *   component: Component object where the configuration resides
        *   configuration: Configuration whose attribute is being updated
        *   attribute: Attribute before update
        *   newValuesMap: Dictionary of the property and value that is being updated
*   **afterAttributeUpdated** - invoked after an Attribute is updated
    *   function(component, configuration, attribute, oldValueMap)
        *   component: Component object where the configuration resides
        *   configuration: Configuration whose attribute was updated
        *   attribute: Attribute after update
        *   oldValueMap: Dictionary of the property and value before the update
*   **beforeAttributeValidation** - invoked after beforeAttributeUpdated but before attribute validation. It should return a promise which resolves into a Boolean. To proceed, it must resolve as true.
    *   function(component, configuration, attribute, newValuesMap)
        *   component: Component object where the configuration resides
        *   configuration: Configuration whose attribute is being validated
        *   attribute: Attribute before validation
        *   newValuesMap: Dictionary of the property and value that is being updated
*   **afterAttributeValidation** - invoked once validation is performed. It should return a promise which resolves into a Boolean. To proceed, it must resolve as true.
    *   function(component, configuration, attribute, validationResult, newValuesMap)
        *   component: Component object where the configuration resides
        *   configuration: Configuration whose attribute was validated
        *   attribute: Attribute after validation
        *   validationResult: The result of default validations depends on the attribute type and if any custom validation is defined
        *   newValuesMap: Dictionary of the property and value that is being updated
*   **beforeImport** - invoked before the component data is imported
    *   function(component, fileData)
        *   component: Component object where the data needs to be updated
        *   fileData: The result from parsing the ExcelSheet using the SheetJS library
*   **afterImport**
&lt;page_number&gt;58&lt;/page_number&gt;

---


## Page 59

*   function (updatedComponent)
    *   updatedComponent: Component which was updated after successful import
*   beforeConfigurationAddedToMacBasket - invoked before a Configuration is added to the MAC Basket
    *   function (componentName, configurationGuid)
        *   componentName: Name of the current component
        *   configuration: GUID of the configuration which is added to the MAC Basket
*   afterConfigurationAddedToMacBasket - invoked after a Configuration is added to the MAC Basket.
    *   function (componentName, configurationGuid)
        *   componentName: Name of the current component
        *   configuration: GUID of the configuration which is added to the MAC Basket
*   beforeAddonDataInitialized - invoked before setting the AOM data in AOM service. Allows the data to be updated. The hook should return the updated aomData object.
    *   function (aomData, component, configuration, priceItemAttribute)
        *   aomData: Add-On data
        *   component: Component on which the configuration exists
        *   configuration: Configuration Add-Ons belong to
        *   priceItemAttribute: Attribute with Price Item value
*   afterAddonDataInitialized - invoked after setting the AOM data in AOM service
    *   function (aomData, component, configuration, priceItemAttribute)
        *   aomData: Add-On data
        *   component: Component on which the configuration exists
        *   configuration: Configuration Add-Ons belong to
        *   priceItemAttribute: Attribute with Price Item value
*   beforeOESplit - invoked before Order Enrichment Split process. Return false to stop order enrichment splitting.
    *   function ( component, configurationGuid, OEConfigurationGuids )
        *   component: Solution - Component on which OE configurations exist
        *   configurationGuid: string
        *   OEConfigurationGuids: string[]
*   afterOESplit - invoked after Order Enrichment Split process
    *   function ( component, configurationGuid, OEConfigurationGuids )
        *   component: Solution - Component on which the OE configurations exist
        *   configurationGuid: string
        *   OEConfigurationGuids: string[]
*   beforeQuantityUpdated - invoked before quantity update. Return false to stop updating quantity
    *   function ( component, configurationGuid, oldQuantity, newQuantity )
        *   component: Solution - Component which contains the target Configuration
        *   configurationGuid: string - GUID of the target Configuration
        *   oldQuantity: number - old value of the Quantity property
        *   newQuantity: number - updated value of the Quantity property
*   afterQuantityUpdated - invoked after Configuration quantity is updated
    *   function ( component, configurationGuid, oldQuantity, newQuantity )
        *   component: Solution - Component which contains the target Configuration
        *   configurationGuid: string - GUID of the target Configuration

&lt;page_number&gt;59&lt;/page_number&gt;

---


## Page 60

*   **oldQuantity**: number - old value of the Quantity property
*   **newQuantity**: number - updated value of the Quantity property
*   **beforeConfigurationUndelete** - invoked before undeleting a configuration
    *   function ( component, configuration )
        *   **component** Solution - Component on which a configuration will be undeleted
        *   **configuration** Configuration - Configuration which will be undeleted
*   **afterConfigurationUndelete** - invoked after undeleting a configuration
    *   function ( component, configuration )
        *   **component** Solution - Component on which a configuration is undeleted
        *   **configuration** Configuration - Configuration which was undeleted
*   **beforeSolutionCloned** - invoked before the clone solution. It can be used to prevent a clone in case of a failed business validation.
    *   function( originalSolutionId )
        *   **originalSolutionId**: Id of the solution to be cloned
*   **afterSolutionCloned** - invoked after the clone solution is completed
    *   function( originalSolutionId, clonedSolutionId )
        *   **originalSolutionId**: Id of the solution to be cloned
        *   **clonedSolutionId**: Id of the solution which is cloned

## Basket Plugin Hooks

Each Basket Plugin can implement one of the following hooks:

*   **beforeBasketSubmit** - invoked before basket submit. Return false to stop basket submit
    *   function ( solutions )
        *   **solutions**: Solution[] - List of dirty Solutions to be submitted as part of the Basket Submit job
*   **afterBasketSubmit** - invoked after Basket Submit is updated
    *   function ( basketSubmitResult, solutionConfigMap )
        *   **basketSubmitResult**: (BasketSubmitResult) BasketSubmitResult Object containing the Basket Submit result details and array of updated Solutions
            ```
            {
                failedConfigurations: Array<string>;
                completed: boolean;
                error?: string;
                solutions: Solution[];
            }
            ```
        *   **solutionConfigMap**: Object containing Solution Ids and their corresponding Configuration GUIDs submitted as part of the Basket Submit job
*   **beforeFetchingPrices** - invoked before getting prices. It can be used to prevent from getting prices in case of a failed business validation.
    *   function( cart )
        *   **cart**: common cart data
*   **afterFetchingPrices** - invoked after getting prices

&lt;page_number&gt;60&lt;/page_number&gt;

---


## Page 61

*   `function( cart )`
    *   `cart`: common cart data with pricing
*   `beforePriceAggregation` - invoked before aggregating all discounts from all sources
*   `function( commonCart, cartItemFields )`
    *   `cart`: common cart data with pricing
    *   `cartItemFields`: cartItem fields on the cartItem.customData that would be part of the aggregation
*   `afterPriceAggregation` - invoked before aggregating all discounts from all sources
*   `function( commonCart, cartItemFields )`
    *   `cart`: common cart data with pricing
    *   `cartItemFields`: cartItem fields on the cartItem.customData that would be part of the aggregation

## Cache Manager

A general purpose Cache Manager is available as a part of the Solution Management Module, to speed up the repeated retrieval of data from remote services. Although it is primarily intended for internal Solution Management Module use, its API is exposed so that it can be used by the third party code as well.

### Initialization

The Cache Manager is initialized together with the Solution Management instance, and can be accessed as a property of the SM instance object:

```javascript
const solutionManager = new SolutionManager(
  restCallback,
  {
    orgId: '00D30000000aBcD',
    cacheStrategy: new IndexedDbCachingStrategy()
  }
);
console.log(await solutionManager.cacheManager.get('cachedValue'));
```

Aside from the required parameter, "orgId", the connection settings object can contain the following optional parameters related to the Caching Manager:

*   `cacheStrategy`: CachingStrategy
    *   An instance of a class implementing the CachingStrategy interface from the @cloudsense/cs-caching-manager NPM module, will be used to dispatch the caching requests to a specific storage (IndexedDB, Redis, MongoDB, in-memory cache object etc.)
*   `cacheExpiryLimit`: number
    *   The maximum time for which the cached object is retrievable from the cache storage, expressed in **milliseconds**; the default for the cssmgnt package, and the maximum allowed value, is 604800000 (i.e. 7 days)
*   `solutionTemplatesLastUpdated`: number
    *   The timestamp of the most recent update to the Solution Definitions; used to check whether the cached Solution Definitions should be refreshed from the remote server (most commonly SFDC organization)

&lt;page_number&gt;61&lt;/page_number&gt;

---


## Page 62

# Caching Strategies

By default, the Solution Management Module uses the NoCacheCachingStrategy, which ignores the cache requests, and retrieves all data from remote servers and services.

In the browser context (Solution Console from the cssmgnt package), the Solution Manager uses the IndexedDB strategy to cache certain values retrieved from the remote server. In the Node context (Solution Management Service), the Solution Manager can use the Redis strategy for the same purpose

If they so require, the users have the option to use their own Caching Strategy to cache the incoming data:

```typescript
import { CachingStrategy } from "@cloudsense/cs-caching-manager";

class CustomCachingStrategy implements CachingStrategy { /*...*/ }

solutionManager.cacheManager.strategy = new CustomCachingStrategy();
```

## API

All API calls are asynchronous and return a Promise resolved with an actual return value.

### get

`get(key: string): Promise<Cacheable>`

Returns the data cached under a specified key, or undefined if the key is not found, or the item has expired (exceeded its Time-To-Live period)

```typescript
const value = await solutionManager.cacheManager.get('a-specific-key');
console.log(value);
```

### set

`set(key: string, value: Cacheable, ttl?: number): Promise<void>`

Stores the value under a key for a tenant ID specified during the Solution Management initialization.

*   Optional: `ttl` - a number specifying the time-to-live in milliseconds for the given key and value; if not specified, the value is cached until manually removed

```typescript
await solutionManager.cacheManager.set('a-specific-key', value);
await solutionManager.cacheManager.set('a-time-limited-key', value, 3600000);
```

### list

`list(prefix?: string, suffix?: string): Promise<string[] | undefined>`

Retrieves a list of keys currently present in the cache for the current tenant ID

&lt;page_number&gt;62&lt;/page_number&gt;

---


## Page 63

*   Optional: `prefix` - constrains the returned list to contain only the keys starting with the specified prefix
*   Optional: `suffix` - constrains the returned list to contain only the keys ending with the specified suffix

```typescript
const allKeys = await solutionManager.cacheManager.list();
// allKeys = [
//   'separate-key',
//   'prefixed-key-1',
//   'prefixed-key-2',
//   'key-1-with-suffix',
//   'key-2-with-suffix'
// ];
const prefixedKeys = await solutionManager.cacheManager.list('prefixed');
// prefixedKeys = ['prefixed-key-1', 'prefixed-key-2']
const suffixedKeys = await solutionManager.cacheManager.list(undefined, 'with-suffix');
// suffixedKeys = ['key-1-with-suffix', 'key-2-with-suffix']
const keysBoth = await solutionManager.cacheManager.list('prefix', '1');
// keysBoth = ['prefixed-key-1']
```

**remove**

`remove(key: string): Promise<Cacheable>`

Removes an item stored under a key from the cache storage and returns its value to the caller. If the cache item has expired, the returned value will be undefined.

```typescript
const valueBefore = await solutionManager.cacheManager.get('a-specific-key');
// valueBefore = 123
const removedValue = await solutionManager.cacheManager.remove('a-specific-key');
// removedValue = 123
const valueAfter = await solutionManager.cacheManager.get('a-specific-key');
// valueAfter = undefined
```

**flush**

`flush(prefix?: string, suffix?: string): Promise<string[]>`

Removes the items currently present in the cache for the current tenant ID and returns the list of removed keys

*   Optional: `prefix` - removes only the items under the keys starting with the specified prefix
*   Optional: `suffix` - removed only the keys under the keys ending with the specified suffix

If no optional parameters are specified, all the keys will be removed

&lt;page_number&gt;63&lt;/page_number&gt;

---


## Page 64

typescript
let allKeys = await solutionManager.cacheManager.list();
// allKeys = [
//   'one-key',
//   'separate-key',
//   'prefixed-key-1',
//   'prefixed-key-2',
//   'key-1-with-suffix',
//   'key-2-with-suffix'
// ];
let removedKeys = await solutionManager.cacheManager.flush('prefixed');
// removedKeys = ['prefixed-key-1', 'prefixed-key-2']
allKeys = await solutionManager.cacheManager.list();
// allKeys = ['one-key', 'separate-key', 'key-1-with-suffix', 'key-2-with-suffix']
removedKeys = await solutionManager.cacheManager.flush(undefined, 'with-suffix');
// removedKeys = ['key-1-with-suffix', 'key-2-with-suffix']
allKeys = await solutionManager.cacheManager.list();
// allKeys = ['one-key', 'separate-key']
removedKeys = await solutionManager.cacheManager.flush();
// removed = ['one-key', 'separate-key']
allKeys = await solutionManager.cacheManager.list();
// allKeys = []
```

## flushExpiredItems

flushExpiredItems(): Promise<void>

Removes all items which have exceeded their Time-To-Live period at the time of calling the method

```typescript
await solutionManager.cacheManager.set('key-1', value, 5000);
await solutionManager.cacheManager.set('key-2', value, 7000);
await solutionManager.cacheManager.set('key-3', value, 9000);

await delay(8000);

await solutionManager.cacheManager.flushExpiredItems();

const allKeys = await solutionManager.cacheManager.list();
// allKeys = ['key-3']