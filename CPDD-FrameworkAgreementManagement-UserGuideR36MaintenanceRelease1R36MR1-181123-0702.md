## Page 1

# Framework Agreement Management - User Guide R36 Maintenance Release 1 R36 MR1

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
<td>&lt;img&gt;CloudSense logo&lt;/img&gt; CloudSense Framework Agreement Management R36 MR1 User Guide.pdf</td>
<td>Oct 30, 2023 by Jan Hinkelman</td>
</tr>
</tbody>
</table>

## Contents

## Introduction

A Frame Agreement is a contract between a telecommunications service provider and a business customer that outlines the terms and conditions for the purchase and use of telecom products and services. It's designed to simplify the negotiation process and streamline the procurement of telecom products and services.

For example, a Frame Agreement between a telecom service provider and a large corporation may specify the pricing, discounts, and terms for services such as mobile voice, data, and messaging plans, cloud services, managed services, and other offerings.

The Frame Agreement is typically negotiated between the telecom service provider and the enterprise customer's procurement team, with input from various stakeholders such as IT, legal, and finance. Once the agreement is signed, it serves as a master contract that governs all subsequent transactions between the parties. As a result, it can greatly simplify the procurement process, reduce negotiation time and costs, and provide both parties with greater certainty and predictability.

The Framework Agreement Management package allows users to define the process of negotiating a frame agreement. High level architecture is explained on this page: Framework Agreement Management

## Purpose of a frame agreement

A Frame Agreement is a contract between a telecommunications service provider and a business customer that outlines the terms and conditions for the purchase and use of telecom products and services. It's designed to simplify the negotiation process and streamline the procurement of telecom products and services.

For example, a Frame Agreement between a telecom service provider and a large corporation may specify the pricing, discounts, and terms for services such as mobile voice, data, and messaging plans, cloud services, managed services, and other offerings.

The Frame Agreement is typically negotiated between the telecom service provider and the enterprise customer's procurement team, with input from various stakeholders such as IT, legal, and finance. Once the agreement is signed, it serves as a master contract that governs all subsequent transactions between the parties. As a result, it can greatly simplify the procurement process, reduce negotiation time and costs, and provide both parties with greater certainty and predictability.

&lt;page_number&gt;1&lt;/page_number&gt;

---


## Page 2

# Reasons for Frame Agreements

There are several other reasons why a company may choose to establish a frame agreement in a B2B perspective:

>- **Standardization:** A frame agreement can help to standardize procurement processes and ensure consistency across different departments or business units within a company. By establishing standard terms and conditions for all purchases made under the agreement, the company can help to avoid confusion or inconsistencies in the procurement process.
>- **Scalability:** A frame agreement can be structured to allow for scalability, enabling the company to increase or decrease the volume of purchases made under the agreement as needed. This can help the company to adapt to changes in demand or business needs without having to renegotiate terms or establish new agreements.
>- **Cost savings:** A frame agreement can help a company secure better pricing and terms from suppliers by committing to a certain volume of purchases over a period of time. This can help the company to reduce its overall procurement costs and increase profitability.
>- **Risk mitigation:** By establishing a frame agreement with a preferred supplier, a company can reduce its supply chain risk by ensuring a reliable and consistent source of goods or services. This can help to prevent disruptions in production or service delivery due to supplier failures or delays.
>- **Improved quality:** A frame agreement can help to ensure that a company receives consistent quality of goods or services from its preferred supplier. By establishing clear quality standards and expectations upfront, the company can avoid quality issues and minimize the need for returns or rework.

# Key Concepts

To understand frame agreements in B2B, it's important to understand the following key concepts:

*   **Long-term relationship:** Frame agreements are designed to establish long-term relationships between businesses and their suppliers or service providers. These agreements can span several years and provide a framework for both parties to work within.
*   **Flexibility:** Despite being a long-term agreement, frame agreements provide a degree of flexibility to both parties. This flexibility allows for changes to be made to the agreement as business needs change.
*   **Pricing and Payment Terms:** Frame agreements outline the pricing and payment terms for the products or services being provided. The agreement ensures that the price is fixed for the duration of the contract, providing both parties with cost certainty.
*   **Quality and Service Level Commitments:** Frame agreements outline the quality and service level commitments for the products or services being provided. This ensures that the supplier or service provider delivers the required level of quality and service in a consistent and reliable manner.
*   **Volume Commitments:** Frame agreements may include volume commitments, which outline the minimum or maximum quantities of products or services that the supplier or service provider is obligated to provide. This provides both parties with volume certainty.

# Installation and Setup

**Note:** Package installation and upgrade should be performed by a user with the 'System Administrator' profile. Users with other profiles may not have the privileges required for the installation process; this can result in unexpected outcomes.

## Installation Dependencies

FAM requires the installation of the following packages before it can be installed:

*   Configurator
*   ObjectGraph

&lt;page_number&gt;2&lt;/page_number&gt;

---


## Page 3

* Product and Pricing Data Model
* Utilities
* CRM Extensions
* Contracts Object Model
* Advanced Pricing Integration
* Product Lifecycle Management

## Custom Settings

Frame Agreement Console settings (FAC settings) control the behaviour of the application.

<table>
  <thead>
    <tr>
      <th>Field Label</th>
      <th>Api Name</th>
      <th>Data Type</th>
      <th>Description</th>
      <th>Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Account Fields</td>
      <td>csfam__account_fields__c</td>
      <td>Text</td>
      <td>Additional fields to be shown in account table while associating them with Frame Agreement</td>
      <td>Name, csfam__Active__c,Type</td>
    </tr>
    <tr>
      <td>Active Status</td>
      <td>csfam__active_status__c</td>
      <td>Text</td>
      <td>Used to define which Frame Agreement status value is used for activating Frame Agreement</td>
      <td>Active</td>
    </tr>
    <tr>
      <td>Approval Process Name</td>
      <td>csfam__approval_process_name__c</td>
      <td>Text</td>
      <td>Name of the approval process which will be invoked as a result of the negotiation</td>
      <td>FA Approval</td>
    </tr>
    <tr>
      <td>Approved Status</td>
      <td>csfam__approved_status__c</td>
      <td>Text</td>
      <td>Once Frame Agreement is approved we will change the status to this value</td>
      <td>Approved</td>
    </tr>
    <tr>
      <td>Approvers revise</td>
      <td>csfam__approvers_revise__c</td>
      <td>Checkbox</td>
      <td>Allow approver to edit FA while in "Pending" state.</td>
      <td>true</td>
    </tr>
    <tr>
      <td>Closed Status</td>
      <td>csfam__closed_status__c</td>
      <td>Text</td>
      <td>Status of Frame Agreement once it becomes closed replaced. E.g. when a new version is activated.</td>
      <td>Closed Replaced</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;3&lt;/page_number&gt;

---


## Page 4

<table>
  <tr>
    <td>Decomposition</td>
    <td>csfam_decomposition_chunk_size_c</td>
    <td>Numeric</td>
    <td>Number of items we will process on decomposition in one remote action. Used to tweak performance in case of issues with Salesforce limits.</td>
    <td>1000</td>
  </tr>
  <tr>
    <td>Chunk Size</td>
    <td>hunk_size_c</td>
    <td>Number</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Discount As Price</td>
    <td>csfam_discount_as_price_c</td>
    <td>Checkbox</td>
    <td>If selected, negotiated discount will be shown as new price instead of price difference.</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Draft Status</td>
    <td>csfam_draft_status_c</td>
    <td>Text</td>
    <td>Used to define which status will be used in Draft state</td>
    <td>Draft</td>
  </tr>
  <tr>
    <td>FA Editable Statuses</td>
    <td>csfam_fa_editable_statuses_c</td>
    <td>Text</td>
    <td>CSV list of statuses in which editing and negotiation can happen</td>
    <td>Draft, Requires Approval</td>
  </tr>
  <tr>
    <td>FA Number Prefix</td>
    <td>csfam_fa_number_prefix_c</td>
    <td>Text</td>
    <td>Prefix that is going to be assigned to Frame Agreement Number</td>
    <td>FA_</td>
  </tr>
  <tr>
    <td>Frame Agreement Fields</td>
    <td>csfam_frame_agreement_fields_c</td>
    <td>Text</td>
    <td>Additional Frame Agreement fields to show in FAM</td>
    <td>csconta_agreement_level_c, csconta_Valid_From_c</td>
  </tr>
  <tr>
    <td>Price Item Fields</td>
    <td>csfam_price_item_fields_c</td>
    <td>Text</td>
    <td>Populate if additional fields should be displayed in Commercial Product lists 1</td>
    <td>cspmb_description_c, cspmb_recurring_cost_c</td>
  </tr>
  <tr>
    <td>Negotiate min/max restriction</td>
    <td>csfam_input_minmax_restriction_c</td>
    <td>Checkbox</td>
    <td>When true prevents user to input value less than 0 and greater than charges original value.</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Product Chunk Size</td>
    <td>csfam_product_chunk_size_c</td>
    <td>Numeric</td>
    <td>Size of products to be loaded in one remote action.</td>
    <td>100</td>
  </tr>
</table>

&lt;page_number&gt;4&lt;/page_number&gt;

---


## Page 5

<table>
  <tr>
    <td>RCL Fields</td>
    <td>csfam__r cl_fields __c</td>
    <td>T e xt</td>
    <td>Additional Rate Card Line fields used for filtering. description_c</td>
    <td></td>
  </tr>
  <tr>
    <td>Requires Approval Status</td>
    <td>csfam__r requires_ approval_status_ c</td>
    <td>T e xt</td>
    <td>Used to define which Frame Agreement status will be used when approval is required</td>
    <td>Requires Approval</td>
  </tr>
  <tr>
    <td>Show New Frame Agreement</td>
    <td>csfam__ new_frame_agreement_c</td>
    <td>C h e c k b ox</td>
    <td>Toggle visibility of "New Frame Agreement" button</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Show Volume Fields</td>
    <td>csfam__ show_volume_fields_c</td>
    <td>C h e c k b ox</td>
    <td>If selected, additional volume and usage fields will be shown for each Commercial Product</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Volume Fields Visibility</td>
    <td>csfam__ volume_fields_visibility_c</td>
    <td>T e xt</td>
    <td>Additional fields to be shown in account table while associating them with Frame Agreement. On the condition that csfam__show_volume_fields_c is set to true: here you can list volume fields you want to show. Fields are represented with abbreviation (mv, mvp,muc,mucp)</td>
    <td>mv,mvp</td>
  </tr>
  <tr>
    <td>Standalone Addon Fields</td>
    <td>csfam__ standalo ne_addo n_fields_ c</td>
    <td>T e xt</td>
    <td>Populate if additional fields should be displayed in Standalone Addon lists 2</td>
    <td>cspmb__description_c, cspmb__recu rring_cost_c</td>
  </tr>
  <tr>
    <td>Truncate CP Fields</td>
    <td>csfam__t runcate_ product_ fields_c</td>
    <td>C h e c k b ox</td>
    <td>Used to create a nicer UI by truncating long values in custom fields</td>
    <td>true</td>
  </tr>
  <tr>
    <td>Usage Type Fields</td>
    <td>csfam__ usage_ty pe_fields _c</td>
    <td>T e xt A rea</td>
    <td>Additional Usage type fields.</td>
    <td>cspmb__unit_of_measure_c</td>
  </tr>
</table>

&lt;page_number&gt;5&lt;/page_number&gt;

---


## Page 6

<table>
  <tr>
    <td>Active Status Management</td>
    <td>csfam__active_status_management__c</td>
    <td>C</td>
    <td>On threshold breach while negotiating: FAM will automatically change status of FA to requires_approval_status__c. If all charges are within the threshold limits, it will return it back to draft_status__c.</td>
    <td></td>
  </tr>
  <tr>
    <td>Security Certificate Name</td>
    <td>csfam__certificate_name__c</td>
    <td>T</td>
    <td>The name of the self-signed certificate configured in Salesforce</td>
    <td>CS_PRE_Security</td>
  </tr>
  <tr>
    <td>Dispatcher Service Url</td>
    <td>csfam__dispatcher_service_url__c</td>
    <td>T</td>
    <td>The URL of the Dispatcher Service to which the org has obtained access</td>
    <td>https://cs-messaging-dispatcher-eu-dev.herokuapp.com</td>
  </tr>
  <tr>
    <td>Enable Pricing Service</td>
    <td>csfam__is_ps_enabled__c</td>
    <td>C</td>
    <td>This is reserved for future use so please do not enable it.</td>
    <td>false</td>
  </tr>
</table>

**Note:**

*   Enable Pricing Service is reserved for future use so please do not enable it. - For Price Item Fields and Standalone Addon Fields, by default Name will be displayed. Therefore it is not required to configure the Name field under Price Item Fields and Standalone Addon Fields.

## Frame Agreement custom button

To open Framework Agreement Management, it is suggested to add a custom button on the Account. To do this, navigate to Setup - Customize - Account - Buttons Links and Actions and add a New Button or Link (to show it in Lightning, create a Detail Page Button with the URL and add it to the layout) type Detail Page Button which will execute JavaScript with the OnClick JavaScript content source.

Code to be executed:

```javascript
window.open("apex/csfam__FAMEditor?account={!Account.Id}", "_blank");
```

## JSON Data (object csutil__JSON_Data__c) setup

Framework Agreement Management uses JSON Data to configure application behaviour. There are five JSON data records which can be configured. The correct setup is defined in the linked sections:

*   FA-Initial-Categorization - FAM - Product Initial Categorization
*   FA-Categorization - FAM - Product Categorization
*   FA-Custom Buttons - FAM - Custom Buttons

&lt;page_number&gt;6&lt;/page_number&gt;

---


## Page 7

*   FA-Header - FAM - Showing custom Frame Agreement fields
*   FA-Standard-Buttons - FAM - Controlling standard button visibility
*   FA-StandardPricebook - FAM - Defining standard pricebook
*   FA-Addon-Categorization - FAM - Product Categorization
*   FA-Bulk-Discount-List-Price - FAM - Bulk Discount Configuration

**Note:**
Due to restrictions in the patch release, the Bulk Discount Configuration is provided in the JSON Data. In the next major release, this will be moved to custom settings.
Please ensure that at least empty arrays are added to JSON Data even if you do not want to customize it.

# Overview

Frame Agreement Console is a Single Page Application used to manage Frame Agreements. It is opened in the context of a Salesforce Account and will list all associated Frame Agreements, and allow creating new ones.

## Selecting a Frame Agreement

Frame Agreement negotiation starts with the following page:

&lt;img&gt;Screenshot of Frame Agreement Negotiation Console showing a list of agreements with statuses (DRAFT, ACTIVE, REPLACED, MASTER) and an 'Add new Agreement' button.&lt;/img&gt;

Key features available here are:
*   Clicking on 'Add new Agreement' opens a dropdown from which the user can choose a type of Frame Agreement to create
*   All created Frame Agreements are linked in the list with corresponding statuses listed next to them
*   Searching for Frame Agreements is possible using the quick search box
*   Clicking on any Frame Agreement will open the Negotiation part of the Frame Agreement Console
*   Clicking on the three dots will open a menu that enables Clone, Delete, and Editing account associations

## Frame Agreement Negotiation

Once Frame Agreement is created or an existing one is selected, the following is available in the Frame Agreement Negotiation section:

&lt;page_number&gt;7&lt;/page_number&gt;

---


## Page 8

&lt;img&gt;Frame Agreement Details Original #1 DRAFT&lt;/img&gt;

<table>
  <tr>
    <td>Agreement Name</td>
    <td>Arb Field Integer</td>
    <td>Arb Field Text</td>
    <td>Arb Field Date</td>
  </tr>
  <tr>
    <td>Original #1</td>
    <td>1444</td>
    <td>Excepteur sint occaecat cupidatat non proident, sunt in culpa</td>
    <td>15.07.2020</td>
  </tr>
  <tr>
    <td>Arb Field Textarea</td>
    <td>Arb Field Picklist</td>
    <td>Arb Formula</td>
    <td>Arb Field Bool</td>
  </tr>
  <tr>
    <td>Lorem ipsum dolor sit amet, consectetur</td>
    <td>OptionB</td>
    <td>Double Calc.</td>
    <td>&lt;img&gt;Checkmark icon&lt;/img&gt;</td>
  </tr>
  <tr>
    <td>Account</td>
    <td>Arb Lookup Field</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>United Oil & Gas Corp.</td>
    <td>Test Child #2</td>
    <td></td>
    <td></td>
  </tr>
</table>

Products (3)

<table>
  <thead>
    <tr>
      <th></th>
      <th>Product name</th>
      <th>Contract Term</th>
      <th>Is Active</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>☐</td>
      <td>Project Manager</td>
      <td>24 Months</td>
      <td>true</td>
    </tr>
    <tr>
      <td>☐</td>
      <td>Google Pixel 32GB</td>
      <td>24 Months</td>
      <td>true</td>
    </tr>
    <tr>
      <td>☐</td>
      <td>Mobile L</td>
      <td>24 Months</td>
      <td>true</td>
    </tr>
  </tbody>
</table>

Quick search

Display Columns ▼

+ Add Products | Negotiate Products | Delete Products

**Key features available here:**

*   Standard and custom buttons are located in the top right corner. Custom buttons will be in a dropdown menu in case there is a large number of them.
*   The Back to Frame Agreement list button is located in the top left corner
*   The Frame Agreement header section is located under the header row. This allows users to see custom fields from Frame Agreement and edit those marked as editable.
*   The Products section displays the products added to the Frame Agreement
*   The Display Columns selection is used to select visible columns if multiple custom fields are added to Commercial Products
*   Quick Search is used to search the list of added Commercial Products. Quick search filters the lists of Commercial Products based on the fields of the Commercial Products configured in the custom settings. Fields with date value and the fields with associated objects will not be subject to filtering.
*   Clicking on any Commercial Product opens the section to negotiate Commercial Products, Add-Ons, or Rates
*   The footer contains standard buttons to Add Products, Delete Products, or do Bulk Negotiation
*   Only selected products will be deleted

**Adding Products to Frame Agreement**

Clicking on 'Add Products' will open the following page:

&lt;page_number&gt;8&lt;/page_number&gt;

---


## Page 9

Excepteur sint occaecat cupidatat non proident, sunt in culpa 15.07.2020 &lt;img&gt;Arrow icon&lt;/img&gt; &lt;img&gt;Arrow icon&lt;/img&gt; &lt;img&gt;X icon&lt;/img&gt;

# Add Product to Frame Agreement

&lt;img&gt;Product categorisation panel icon&lt;/img&gt; Product categorisation panel

Filter products

<table>
<thead>
<tr>
<th>Product name</th>
<th>Contract Term</th>
<th>Is Active</th>
</tr>
</thead>
<tbody>
<tr>
<td>Microsoft E3</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>GCPE1</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Virtual Receptionist</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Enterprise Mobility and Security</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Juniper</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Standard Calling</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>E1</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Attached to Acc</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>E5 with Phone System</td>
<td>24 Months</td>
<td></td>
</tr>
</tbody>
</table>

Add Selected

---

Excepteur sint occaecat cupidatat non proident, sunt in culpa 15.07.2020 &lt;img&gt;Arrow icon&lt;/img&gt; &lt;img&gt;Arrow icon&lt;/img&gt; &lt;img&gt;X icon&lt;/img&gt;

# Add Product to Frame Agreement

&lt;img&gt;X icon&lt;/img&gt; Close

Product Categorization

<table>
<thead>
<tr>
<th>Product name</th>
<th>Contract Term</th>
<th>Is Active</th>
</tr>
</thead>
<tbody>
<tr>
<td>Alpha</td>
<td>Microsoft E3</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td>Beta</td>
<td>GCPE1</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>Virtual Receptionist</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>Enterprise Mobility and S...</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>Juniper</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>Standard Calling</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>E1</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>Attached to Acc</td>
<td>24 Months</td>
<td></td>
</tr>
<tr>
<td></td>
<td>E5 with Phone System</td>
<td>24 Months</td>
<td></td>
</tr>
</tbody>
</table>

Clear Filter Apply Filter

Add Selected

&lt;page_number&gt;9&lt;/page_number&gt;

---


## Page 10

# Key features:

*   Ability to apply one or more Categorizations to constrain the list of available products
*   Select one or more products and add them to the Frame Agreement
*   Quick Search allows searching for specific products. Quick search filters the lists of Commercial Products based on the fields of the Commercial Products configured in the custom settings. Fields with date value and the fields with associated objects won't be subject to filtering.

**NOTE:** By default, Commercial Products with the field 'Type' set to Commercial Product and field 'Roles' set to Master, Variant, or Basic are shown. If there is a need to filter which Commercial Product roles are visible, please refer to the filtering functionality described in the section Product Initial Categorization.

# Adding Standalone Add-Ons to Frame Agreement

In addition to adding products to Frame Agreements, Add-Ons can also be added to a Frame Agreement on a standalone basis. To do so, navigate to the "Standalone Add-Ons" tab and then click the "+ Add Add-Ons" button.

&lt;img&gt;A screenshot showing a modal titled "Add stand-alone Add Ons". The modal contains a table with columns: Add On Name, Add On Name (repeated), Is Active, Billing Frequency, Contract Term. Rows include:
- Add On 1 - Add On 1 - ☑ - Annually - 12 Months
- Call Waiting - Call Waiting - ☑ - Quarterly - 12 Months
- VoiceMail - VoiceMail - ☑ - Monthly - 12 Months
- Call Divert - Call Divert - ☑ - Annually - 12 Months
- Last Number Redail - Last Number Redail - ☑ - Monthly - 12 Months
A "Filter addons" search bar is at the top right of the modal. A "Add Selected" button is at the bottom right.&lt;/img&gt;

# Key features:

*   Ability to apply one or more Categorizations to constrain the list of available Add-Ons
*   Select one or more Add-Ons and add them to the Frame Agreement
*   Quick Search allows searching for specific Add-Ons. Quick search filters the lists of Add-ons based on the fields of the Add-ons configured in the custom settings. Fields with date value and the fields with associated objects won't be subject to filtering.

# Negotiating Values

Once a Commercial Product is selected, the following is used to drive negotiation:

&lt;page_number&gt;10&lt;/page_number&gt;

---


## Page 11

# Products (3)

☐ Product name
☐ Project Manager
☐ Google Pixel 32GB

## Mobile L
30 Gb Internet + 5000 minutes/SMS

Contract Term: 24 Months
Is Active: true

Add-Ons | Charges (product) | Rate Cards | Allowances
---|---|---|---
Name | One Off Charge | Negotiated One Off | Recurring Charge | Negotiated Recurring
&lt;img&gt;flag icon&lt;/img&gt; Extra 200MB | 10 | 9.50 &lt;img&gt;-5.00%&lt;/img&gt; | 21.79 | 16.79 &lt;img&gt;-5.00%&lt;/img&gt;
&lt;img&gt;flag icon&lt;/img&gt; 1000 SMS | 10.99 | 8.99 &lt;img&gt;-2.00%&lt;/img&gt; | 31.99 | 28.99 &lt;img&gt;-3.00%&lt;/img&gt;

## Key features available here:

* Ability to negotiate Add-Ons, Charges, and Rates
* Negotiation will be either manual entry (clicking on a number to edit it), or a pre-configured list of values if Discount Levels are used
* Negotiating more than Discount Thresholds allow will display so on the screen in red
* Product row and Frame Agreement header will be marked in red as well if there are approvals required.

**NOTE:** While there is a many-to-many relationship between Commercial Product and Rate Card records in the CloudSense Product and Pricing Data Model, once Rate Cards are retrieved to the Framework Agreement, they are saved as separate Rate Cards against respective Commercial Products. For example, if a Rate Card was associated with 10 Commercial Products in the CloudSense Product and Pricing Data Model, changing a Rate Card in the Framework Agreement only changes that one instance of the Rate Card, not all 10 instances. If there is a need to do the same change on all Rate Card instances, please use the Bulk Negotiation functionality.

# Bulk Negotiation

To open Bulk Negotiation, select one or more products in the list. This allows users to perform actions against all selected products:

&lt;page_number&gt;11&lt;/page_number&gt;

---


## Page 12

# Bulk Negotiation

## Account
*   Agreement Level
*   Effective End Date
*   Effective Start Date

## 2 Selected Products

### Add Ons Charges Rate Cards

<table>
<thead>
<tr>
<th></th>
<th>Name</th>
<th>Present In</th>
<th>One Off</th>
<th>Recurring</th>
</tr>
</thead>
<tbody>
<tr>
<td>☐</td>
<td>Extra 200MB</td>
<td>1/2</td>
<td>10</td>
<td>21.79</td>
</tr>
<tr>
<td>☐</td>
<td>1000 SMS</td>
<td>1/2</td>
<td>10.99</td>
<td>31.99</td>
</tr>
</tbody>
</table>

### Discount options

**Discount to selection**
*   Percentage
*   Fixed Amount

**Discount to selection**
*   0

*   Apply discount
*   Reset Negotiations

*   Save to Frame Agreement

## Key features:

*   Ability to select all Add-Ons, Charges, or Rates, or only the shared ones among selected products
*   Ability to apply bulk discounts to items - either as a percentage or a fixed amount
*   Ability to apply bulk discounts for products with legacy pricing
*   Ability to apply bulk discounts on the list price or negotiated price (based on JSON settings configuration)
    *   If in the JSON Data, the field **FA-Bulk-Discount-List-Price** is to true, then the Bulk discounts will always be applied to the list price
    *   If in the JSON Data, the field **FA-Bulk-Discount-List-Price** is set to false or not configured, then the Bulk discounts will always be applied to the current negotiated price
*   Ability to reset negotiations for selected charges/add-ons/rate cards

**NOTE:** When applying bulk negotiations to Add-On/charges having discount associations, the negotiated price will be applied if and only if the negotiated price matches any of the values among the list of Discount Values specified in the Discount Levels associated with it.

## Approving Frame Agreement

Once the Frame Agreement is in Approval, it is possible to approve it directly from this application.

&lt;page_number&gt;12&lt;/page_number&gt;

---


## Page 13

&lt;img&gt;Approval history&lt;/img&gt;

Comment
Enter comment...

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Date</th>
      <th>Status</th>
      <th>Assigned to</th>
      <th>Actual Approver</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Step1</td>
      <td>07/30/2019, 10:56</td>
      <td>Pending</td>
      <td>International - Platinum/Gold</td>
      <td>International - Platinum/Gold</td>
      <td>-/-</td>
    </tr>
    <tr>
      <td>Approval Request Submitted</td>
      <td>07/30/2019, 10:56</td>
      <td>Started</td>
      <td>Marko Ivanetic</td>
      <td>Marko Ivanetic</td>
      <td>Submitted frame agreement...</td>
    </tr>
  </tbody>
</table>

**Key features:**

*   Shows the full list of approval history
*   Ability to Approve, Reject, and Recall

## Showing custom Frame Agreement fields

Custom fields can be shown on the Frame Agreement page. Fields can be set up to be read-only or editable.
Currently supported types for editing are:

*   date
*   Boolean
*   number
*   text
*   url
*   textarea
*   lookup
*   picklist

In order to define which fields are shown, create one record in the JSON Data object with the following details:

*   name = FA-Header
*   value = array of JSON entities with the following properties:
    *   field - API field name on the Frame Agreement object
    *   readOnly - true or false
    *   label - any custom label
    *   urlLabel - (url field only) label string to be displayed as link text
    *   type - one of the types mentioned above
    *   grid - number of rows the field should take (e.g. the text area might require multiple rows)
    *   visible - logic to determine if field is shown on UI. Multiple conditions can be evaluated with the use of \&\& (AND) and || (OR) operators.
    *   lookupData - used only for lookup type. Contains property "columns" which holds array of presented fields when operating with a lookup. Second property is whereClause which is used to filter the lookup data.
        The lookup data can process account Id dynamically in the whereClause when it is passed as _: accountId_. Refer example below on how to dynamically set account Id within whereClause.

"visible" examples

&lt;page_number&gt;13&lt;/page_number&gt;

---


## Page 14

json
... (no visible property) // Visible
"visible": "false", ... // Not visible
"visible": "", ... // Not visible
"visible": 'Arb_Field_Bool__c == true', // Visible if given checkbox is true
"visible": 'Arb_Field_Text__c != hide', // Visible if given input doesn't have specific value
"visible": 'Arb_Field_Text__c != hide && Arb_Field_Bool__c==true', // Visible if both conditions are true
```

JSON Data Example:

```json
[
  {
    "field": "csconta__Agreement_Name__c",
    "readOnly": false,
    "label": "Agreement Name",
    "type": "text",
    "grid": 2
  },
  {
    "field": "Arb_Field_Bool__c",
    "readOnly": false,
    "label": "Arb Field Bool",
    "type": "boolean",
    "grid": 1
  },
  {
    "field": "csfam__Arb_Field_Integer__c",
    "readOnly": false,
    "label": "Arb Field Integer",
    "type": "number",
    "grid": 2
  },
  {
    "field": "csfam__arb_url_field__c",
    "readOnly": true,
    "label": "Arb URL",
    "urlLabel": "Salesforce Lightning Icons",
    "type": "url",
    "grid": 2
  },
  {
    "field": "Arb_Field_Text__c",
    "readOnly": false,
    "label": "Arb Field Text",
    "type": "text",
    "grid": 2
  }
]
&lt;page_number&gt;14&lt;/page_number&gt;

---


## Page 15

json
},
{
  "field": "Arb_Field_Date__c",
  "readOnly": false,
  "label": "Arb Field Date",
  "type": "date",
  "grid": 2
},
{
  "field": "Arb_Field_Text_2__c",
  "readOnly": false,
  "label": "Arb Field Text 2",
  "type": "text",
  "grid": 2
},
{
  "field": "Arb_Field_Text_3__c",
  "readOnly": false,
  "label": "Arb Field Text 3",
  "type": "text",
  "grid": 2,
  "visible": "csfam__Arb_Field_Text__c==hide"
},
{
  "field": "Arb_Field_Textarea__c",
  "readOnly": false,
  "label": "Arb Field Textarea",
  "type": "textarea",
  "grid": 4
},
{
  field: 'csconta__Account__c',
  readOnly: false,
  label: 'Account',
  type: 'lookup',
  grid: 4,
  lookupData: {
    columns: [
      'Name',
      'Type'
    ],
    whereClause: "name != 'invalidTest' && arb_account__c = : accountId"
  }
}
]
```

Defining the standard price book

&lt;page_number&gt;15&lt;/page_number&gt;

---


## Page 16

Framework Agreement Management reads data from the CloudSense Product and Pricing Data Model. The entire data model can be found in the CloudSense Product and Pricing Data Model User Guide.

The negotiation process starts by adding Commercial Products to a Frame Agreement. This will allow the user to negotiate Add-Ons, Rate Cards, Charges (Price Elements), and Product Charges on Commercial Products.

In cases where Commercial Products use either charge level pricing (Price Element Type and Price Element) or product level pricing, a standard price book that will define the initial charge values must be defined.

To define a standard price book, create a JSON Data record with the following details:

*   JSON Data Name: FA-StandardPricebook
*   Value: Pricing Rule Group Id representing the standard price book

## Understanding and using the date effectivity

**Note:** Terms "expired" and "valid" used in the following text are considered from the context of the date effectivity. "Expired" in this context means either that the effective start date is a future date or that the effective end date is a past date. A valid Pricing Rule is a Pricing Rule with an effective date range (if defined) enclosing today's date.

Please consider the following guidelines when setting up date effectivity with Frame Agreements:

*   Switching between charge level pricing and product level pricing/legacy pricing and vice versa is not advisable.
*   When end dating a Pricing Rule, it should be ensured that a replacement Pricing Rule is also configured with appropriate CPPRAs.
*   Framework Agreement Management enforces the date effectivity of the Pricing Rule(s). When any of the Pricing Rule(s) associated with a Pricing Rule Group configured in FA-StandardPricebook is expired, FAM will default to an alternative valid Pricing Rule.
*   The date effectivity is considered for both the Pricing Rule and the Pricing Rule Group. The Pricing Rule Group effectivity will always override the effectivity of the Pricing Rule. I.e. if the Pricing Rule Group is expired, even though there are valid Pricing Rules and CPPRAs, the application will not consider the CPPRA prices. Ensure a valid effective date is set for the Pricing Rule Group or left blank (preferred).
*   If no new CPPRAs apply to the Commercial Product, the legacy price will be displayed.

When defaulting to alternative pricing, FAM will consider charge level pricing first, then product level pricing, and finally legacy pricing. More details on this can be found below.

### Fallback from expired charge level pricing

#### To charge level pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires (see note at the beginning of the section), FAM will look for the next valid Pricing Rule (PR2) for charge level pricing.

PR2 will be used for the list price, but the existing negotiated price (originally negotiated from PR1) will be kept. Price changes will be calculated according to the list price (i.e. PR2).

#### To product level pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires (see note at the beginning of the section), FAM will look for the next valid Pricing Rule (PR2) for charge level pricing and if the charge level pricing isn't applicable then FAM will look for product level pricing.

&lt;page_number&gt;16&lt;/page_number&gt;

---


## Page 17

Please note that the same product should not have both charge level pricing and product level pricing. Such configuration is not advisable and is covered here for completeness only.

In this case, both the list price and the sales price are switched to product level pricing. This means that **the existing negotiated price will not be retained**.

The reason behind the different behaviour in terms of preserving the negotiated price, as compared to the scenario above, is that the price on the product (i.e. either product level pricing or legacy pricing) and the price on the pricing element (i.e. charge level pricing) are fundamentally different concepts that are not mixed.

## To legacy pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires, and another valid Pricing Rule (PR2) cannot be found or even if there is a valid Pricing Rule (PR2) but has no applicable charge level pricing and product level pricing, FAM will default to legacy pricing.

The behaviour of legacy price in FAM is equivalent to product level pricing mentioned above.

## Fallback from expired product level pricing

### To charge level pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires, FAM will look for the next valid Pricing Rule (PR2) for charge level pricing.

In this case, both the list price and the sales price are switched to charge level pricing. This means that **the existing negotiated price will not be retained** (see section **Charge level pricing - Fallback to product level pricing** for more details about this behaviour).

### To product level pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires (see note at the beginning of the section), FAM will look for the next valid Pricing Rule (PR2) for charge level pricing and if charge level pricing isn’t applicable then FAM will look for product level pricing.

PR2 will be used for the list price, but the existing negotiated price (originally negotiated from PR1) will be kept. Price changes will be calculated according to the list price (i.e. PR2).

### To legacy pricing

When the original Pricing Rule (PR1) associated with the Pricing Rule Group configured in FA-StandardPricebook expires, and another valid Pricing Rule (PR2) can not be found, FAM will default to legacy pricing.

The behaviour of legacy price in FAM is equivalent to product level pricing mentioned above. (i.e) existing negotiated price will be retained.

## Defining Discount Threshold

B2B customers often negotiate pricing and discounts for the services they purchase from their telecom service provider. To help manage these negotiations and ensure that discounts are applied fairly and transparently, companies may establish a Discount Threshold. The Discount Threshold is a limit on the amount or percentage of discount that can be applied to a particular service or product. For example, if a B2B customer negotiates a discount of 10% on a particular telecom service, the Discount Threshold may limit the total discount that can be applied to 20% of the initial price of the service. By establishing a Discount Threshold, telecom providers can ensure that discounts are applied consistently and fairly across all customers and negotiations. This can help to

&lt;page_number&gt;17&lt;/page_number&gt;

---


## Page 18

prevent over-discounting and ensure that pricing remains profitable for the provider. Additionally, the Discount Threshold can help to streamline the approval process for discounts. If a customer negotiates a discount that exceeds the Discount Threshold, the discount may need to be approved by a higher-level manager or supervisor. This can help to prevent unauthorized discounts and ensure that all discounts are approved in accordance with company policies and procedures.

The Discount Threshold is used to set discount limit for any negotiations. If the negotiations done are withing the limit, then there is no approval needed. In case the negotiations have exceeded the limit, then the negotiations requires approval from the approver, based on the approval process configured in the custom settings. The discount threshold limit is calculated as:

In case of amount

Discount Threshold Limit = Initial Price - Discount Threshold Value

In case of percentage

Discount Threshold Limit = ((100 - Discount Threshold Percentage) * Initial Price) / 100

The Discount Threshold value should be configured in the Discount Threshold object based on the above calculation.

**Commercial Product**

**Legacy pricing/Product level pricing**

The Threshold Limit can be set for Commercial Product pricing by associating with the authorization level object. The Authorization Level (cspmb__Authorization_Level__c) should be associated to Discount Threshold (csp mb__Discount_Threshold__c) objects. Among all the associated Discount Threshold values, the highest value (based on calculation shown above) is taken into consideration for the discount limit.

**Charges**

The Authorization Level (cspmb__Authorization_Level__c) and the Discount Threshold (cspmb__Discount _Threshold__c) object setup is same as mentioned in_Legacy pricing/Product level pricing_. Additionally in order to set the Discount Threshold limit for Commercial Product charges (pricing elements), the Pricing Element Type (cspmb__Pricing_Element_Type__c) label name should be the same as that of the Discount Threshold name. In case where both the Pricing Element Type label name and the name is set, then the label name takes the higher precedence (i.e) the Pricing Element Type label name will be checked against the Discount Threshold name. In this way, a separate threshold limit is set for each of the charges (pricing elements). Eg: If the Pricing Element Type label name is 'Modem', then the discount threshold name should also be set as 'Modem'.

**Legacy Addon**

Same as Commercial Product setup, only difference being that the Authorization Level needs to be associated to the Add-On object.

**Rate Cards**

&lt;page_number&gt;18&lt;/page_number&gt;

---


## Page 19

The Authorization level (cspmb__Authorization_Level__c) should be associated to the Rate Card (cspmb__Rate_Card__c) object. In order to set the Discount Threshold limit for each of the Rate Card Lines (cspmb__Rate_Card_Line__c), the Rate Card Line name should be the same as that of the Discount Threshold name. Eg: If the Rate Card Line name is 'Internet Pack', then the Discount Threshold name should also be set as 'Internet Pack'.

## Defining Discount Levels

'Discount Levels' is a concept used to set pre-defined discounts for pricing entities such as products or services. The purpose of creating these discount levels is to simplify the negotiation process and ensure that customers receive consistent pricing based on their volume of purchases or other factors.

Discount levels can be set up in two ways:

*   By defining specific discount values in comma separated manner. Eg: 5, 10, 15
*   By setting parameters such as Discount Increment, Maximum Discount Value, and Minimum Discount Value
    *   If the Discount Increment is 2, the Maximum Discount Value is 12, Minimum Discount Value is 4, then the pre-defined discount values would be generated as 4, 6, 8, 10, 12

For example, a telecommunication company may offer discounts of 5%, 10%, and 15% for customers who purchase a certain volume of services. These values can be set as pre-defined discount levels to simplify the negotiation process.

When there are multiple discount levels configured, then all the discount levels sets will be concatenated into a single set. For instance, if a Discount level is configured with Discount values 5, 10, 15 and there is another Discount level is configured with Discount values 6, 12, 20, then concatenated set will consist of 5, 6, 10, 12, 15, 20. The discount set is also governed by custom settings. - If the Negotiate min/max restriction is enabled, the discount values exceeded the initial price of the product is ignored. Eg: if the initial price of the product is 12 and the discount values is configured as 5, 10, 15, then only 5, 10 will be considered for pre-defined discount set since 15 is greater than the initial price. - If the Discount As Price is enabled, then the discount set will be consisting of final price after applying discounts. If disabled, then the discount set will be consisting of relative discount prices. Eg: if the initial price of the product is 20 and the Discount As Price is enabled, then discount values is configured as 2, 4, 15. Then the pre-defined discount set will be displayed as 18(20 - 2), 16(20 - 4), 5(20 - 5), meaning negotiated price will be set as either 18 or 16 or 5. If Discount As Price is disabled, then discount values is configured as 2, 4, 15. Then the pre-defined discount set will be displayed as 2, 4, 15, meaning either 2 or 4 or 15 will be subtracted from the initial price and the final negotiated price will be set based on user's selection(i.e) if 2 is selected then negotiated price would be 18.

## Commercial Product

### Legacy pricing/Product level pricing

The pre-defined discount values can be set for Commercial Product pricing by associating with the Discount Level (cspmb__Discount_Level__c) object through Discount Associations (cspmb__Discount_Association__c).

### Charges

The Discount Level (cspmb__Discount_Level__c) object setup is same as mentioned in _Legacy pricing /Product level pricing_. Additionally in order to set the pre-defined discount values for Commercial Product charges (pricing elements), the Pricing Element Type (cspmb__Pricing_Element_Type__c) label name or the the Pricing Element Type Name should be the same as that of the Discount Level name. In case where both the Pricing Element Type label name and the name is set, then the label name takes the higher precedence (i.e) the Pricing Element Type label name will be checked against the Discount Threshold name. In this

&lt;page_number&gt;19&lt;/page_number&gt;

---


## Page 20

way, each of the charges (pricing elements) can be assigned a separate pre-defined discount set. Eg: If the pricing element type label name is 'Modem', then the Discount Level name should also be set as 'Modem'.

**Legacy Addon**

Same as Commercial Product setup, only difference being the Discount Level (`cspmb__Discount_Level__c`) needs to be associated to the Add-On object Discount Associations (`cspmb__Discount_Association__c`).

*NOTE: Discount Levels is not currently supported for rate cards.*

**Product Categorization**

Custom categories can be created for the Product explore section. This can be used to query a subset of commercial products and add them to a Frame Agreement. In order to set up custom categories, please create one JSON Data record with the following details:

*   name = FA-Categorization
*   value - an array of JSON entries with the following properties:
    *   name - text shown in the category explore
    *   field - API field name (e.g. categorization__c) - this needs to be a field on the Commercial Product record. Supported types are Text and Picklist.
    *   values - an array of values

To apply categorization, please click the Product Categorization icon, which will expand the available categories for selection:

&lt;img&gt;A screenshot showing a dropdown menu titled "Product Categorization" with two sections: "Alpha" and "Beta". Under "Alpha", there are three checkboxes labeled "Fixed", "Mobile", and "Static". Under "Beta", there are four checkboxes labeled "10GB", "20GB", "50GB", and "100GB". Below these sections are two buttons: "Clear Filter" and "Apply Filter". The left side of the screen shows a vertical bar with "Field Picklist" written at the top.&lt;/img&gt;

&lt;page_number&gt;20&lt;/page_number&gt;

---


## Page 21

Example:

```json
[
  {
    "name": "Alpha",
    "field": "Categorization_Alpha_c",
    "values": [
      "Fixed",
      "Mobile",
      "Static"
    ]
  },
  {
    "name": "Beta",
    "field": "Categorization_Beta_c",
    "values": [
      "10GB",
      "20GB",
      "50GB",
      "100GB"
    ]
  }
]
```

## Product Initial Categorization

Used to custom filter Commercial Products through this JSON configuration. The value is similar to the Product Configuration filter, but here the filtering of Commercial Products happens when the app is loaded. /

For example, if the JSON has a filter for the "cspmb__role__c" field with the value equal to "Master", in the "Add Products" dialog only Commercial Products of role "Master" will be loaded. Supported field types are String and Picklist. The filter can be applied only to one field. If there is a configuration for multiple filter fields, by default only the last filter field configuration will be used. /

This feature can be used to avoid problems on load due to the high volume of commercial product data, provided that the filter field configured in the JSON data filters data in such a way so that the final resulting data set is below the Salesforce limit.

*   name = FA-Initial-Categorization
*   value - an array of JSON entries with the following properties:
    *   name - text shown in the category explore
    *   field - API field name (e.g. categorization__c) - this needs to be a field on the Commercial Product object. Supported types are Text and Picklist.
    *   values - Array of values

Example:

```json
[
  {
    // JSON content is cut off at this point
  }
]
```
&lt;page_number&gt;21&lt;/page_number&gt;

---


## Page 22

json
{
  "name": "Alpha",
  "field": "Categorization_Alpha__C",
  "values": [
    "Fixed",
    "Mobile",
    "Static"
  ]
},
{
  "name": "Beta",
  "field": "Categorization_Beta__C",
  "values": [
    "10GB",
    "20GB",
    "50GB",
    "100GB"
  ]
}
]
```

# Controlling allowed values

Each Commercial Product can have one or more Discount Levels associated with it. Discount Levels can be used to constrain what can be negotiated for a particular Commercial Product. If any discount levels are present, the corresponding charge negotiation will be changed from free entry to a predefined picklist of allowed values.

Example of two add ons where one has associated Discount Levels and one has no constraints:

<table>
<thead>
<tr>
<th>Add-Ons</th>
<th></th>
<th></th>
<th>Charges (product)</th>
<th></th>
<th></th>
<th>Rate Cards</th>
<th></th>
<th>Allowances</th>
<th></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td>Name</td>
<td></td>
<td></td>
<td>One Off Charge</td>
<td></td>
<td>Negotiated One Off</td>
<td></td>
<td>Recurring Charge</td>
<td></td>
<td>Negotiated Recurring</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td>🪟 Extra 200MB</td>
<td></td>
<td></td>
<td>10</td>
<td></td>
<td>9.50<br><small>negotiated -0.50</small></td>
<td></td>
<td>21.79</td>
<td></td>
<td>16.79<br><small>negotiated -5.00</small></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td>-Clause 1000 SMS</td>
<td></td>
<td></td>
<td>10.99</td>
<td></td>
<td>8.99<br><small>negotiated -2.00</small></td>
<td></td>
<td>31.99</td>
<td></td>
<td>28.99<br><small>negotiated -3.00</small></td>
<td></td>
</tr>
</tbody>
</table>

# IgnoreSettings

IgnoreSettings allows users to disable the discount threshold on certain commercial products based on Frame Agreement field values. This is possible through utilization of the "onFaUpdate" event and the "ignoreSettings" store property.

IgnoreSettings is an internal JSON that holds a list of ignored products (and custom tabs, but this article focuses on products).

It looks similar to this:

```json
{
  "products": [ "a1F1t0000001JBjEAM", "a1F1t0000001JCDEA2" ],
  "tabs": [ "customTab1" ]
}

---


## Page 23

The way to edit this property is through an event hook (see FAM - API documentation > subscribe) which allows users to implement their own logic.

The "onFaUpdate" event is triggered on Frame Agreement field change. If the user is subscribed to this event, the current ignoreSettings will be provided as event parameter.

This is an intercept-type event; updated ignoreSettings need to be resolved from the event and have proper structure as validation will occur upon execution.

Here are a few examples of how this can be implemented:

Basic implementation template:

```javascript
// ES6
window.FAM.subscribe("onFaUpdate", ignoreSettings => {
  return new Promise(async () => {
    // custom logic
    resolve(ignoreSettings);
  });
});

// <=ES5
window.FAM.subscribe("onFaUpdate", function(ignoreSettings) {
  return new Promise(function(resolve) {
    // custom logic
    resolve(ignoreSettings);
  });
});
```

Updating ignoreSettings based on an fa field value:

```javascript
// ES6
window.FAM.subscribe("onFaUpdate", ignoreSettings => {
  return new Promise(async () => {
    // Get active frame agreement to compare properties
    let active_fa = await window.FAM.api.getActiveFrameAgreement();

    let _productsToIgnore = ["a1F1t0000001JBjEAM",
      "a1F1t0000001JCDEA2", "a1F1t0000001JC8EAM", "a1F1t00000017Y0EAI"];

    // Check if fa field has specific value
    if (active_fa.csfam__Disable_Levels__c === true) {
      // If yes, add products to ignoreSettings.products (in this case: whole premade array)
      ignoreSettings.products = _productsToIgnore;
    } else {
      // If not, no products are ignored
      ignoreSettings.products = [];
    }

    // Resolve new and updated ignoreSettings
    resolve(ignoreSettings);
  });
});
```

&lt;page_number&gt;23&lt;/page_number&gt;

---


## Page 24

javascript
});
});

// <=ES5
window.FAM.subscribe("onFaUpdate", function(ignoreSettings) {
    return new Promise(function(resolve) {
        window.FAM.api.getActiveFrameAgreement()
            .then(function(active_fa) {
                let _productsToIgnore = ["a1F1t0000001JBjEAM",
                    "a1F1t0000001JCDEA2", "a1F1t0000001JC8EAM", "a1F1t00000017Y0EAI"];
                if (active_fa.csfam__Disable_Levels__c === true) {
                    ignoreSettings.products = _productsToIgnore;
                } else {
                    ignoreSettings.products = [];
                }
                resolve(ignoreSettings);
            });
    });
});
```

Note that the API function "getCommercialProducts" will return a list of all commercial products (see FAM - API documentation > API > getCommercialProducts).

If provided by frame agreement Id parameter: it will only return products added to that specific agreement.

Subscription can make use of this:

```javascript
window.FAM.subscribe("onFaUpdate", ignoreSettings => {
    return new Promise(async () => {
        let active_fa = await window.FAM.api.getActiveFrameAgreement();
        // This will return list of all commercial products
        let _allProducts = await window.FAM.api.getCommercialProducts();

        /*
         Faster way for ES6 savy:
         let [active_fa, _allProducts] = await Promise.all([window.FAM.
         api.getActiveFrameAgreement(), window.FAM.api.
         getCommercialProducts()]);
         */

        // We only want their Id's
        _allProducts = _allProducts.map(cp => cp.Id);

        if (active_fa.csfam__Disable_Levels__c === true) {
            ignoreSettings.products = _allProducts;
        } else {
            ignoreSettings.products = [];
        }
    });
});
```

&lt;page_number&gt;24&lt;/page_number&gt;

---


## Page 25

javascript
resolve(ignoreSettings);
});
});
```

Ignoring discount levels for added products based on text/picklist field value:

```javascript
window.FAM.subscribe("onFaUpdate", ignoreSettings => {
    return new Promise(async () => {
        // Get active frame agreement to compare properties
        let active_fa = await window.FAM.api.getActiveFrameAgreement();
        // Get only added products
        let _addedProducts = await window.FAM.api.getCommercialProducts(active_fa.Id);

        if (active_fa.csfam__Disable_Type__c === "Mobile") {
            ignoreSettings.products = _addedProducts.filter(cp => cp.Name.startsWith("Mobile")).map(cp => cp.Id);
        } else if (active_fa.csfam__Disable_Type__c === "Fixed") {
            ignoreSettings.products = _addedProducts.filter(cp => cp.Name.startsWith("Fixed")).map(cp => cp.Id);
        } else {
            ignoreSettings.products = [];
        }

        resolve(ignoreSettings);
    });
});
```

# Cloning

It is possible to clone a negotiated Frame Agreement and continue negotiation on the new one. The cloned Frame Agreement will always end up being a Draft and will possibly need to go through approvals. In order to clone a Frame Agreement, navigate to Account and open the menu to select the appropriate action:

&lt;img&gt;A screenshot showing a list of Frame Agreements. The first item is labeled "Original #1" with options "Edit", "Clone", "Delete", and "Accounts". To the right, two Frame Agreements are visible: one labeled "DRAFT" and another labeled "ACTIVE". Below these, a "REPLACED" Frame Agreement is shown.&lt;/img&gt;

It is possible to intercept the clone action and invoke custom logic after cloning. In order to do that, users need to implement the RemoteActionDataProvider class and register it by creating an entry in the JSON Data object. Record details:

*   name = FA-Clone-Obsver
*   value = Name of Apex Class implementing RemoteActionDataProvider

&lt;page_number&gt;25&lt;/page_number&gt;

---


## Page 26

The implemented class will receive both the cloned and source Frame Agreement Ids in the payload.

# Approvals

Framework Agreement Management can be used to handle both out of the box and standard approval processes. Approval History can be seen above the product negotiation section of the Frame Agreement console:

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Date</th>
      <th>Status</th>
      <th>Assigned to</th>
      <th>Actual Approver</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Step1</td>
      <td>07/30/2019, 11:06</td>
      <td>Approved</td>
      <td>Marko Ivanetic</td>
      <td>International - Platinum/Gold</td>
      <td>-/-</td>
    </tr>
    <tr>
      <td>Approval Request Submitted</td>
      <td>07/30/2019, 11:05</td>
      <td>Started</td>
      <td>Marko Ivanetic</td>
      <td>Marko Ivanetic</td>
      <td>Submitted frame agreement...</td>
    </tr>
    <tr>
      <td>Step1</td>
      <td>07/30/2019, 11:05</td>
      <td>Rejected</td>
      <td>Marko Ivanetic</td>
      <td>International - Platinum/Gold</td>
      <td>-/-</td>
    </tr>
    <tr>
      <td>Approval Request Submitted</td>
      <td>07/30/2019, 11:05</td>
      <td>Started</td>
      <td>Marko Ivanetic</td>
      <td>Marko Ivanetic</td>
      <td>Submitted frame agreement...</td>
    </tr>
  </tbody>
</table>

If the user is designated as approver, he will be able to approve, reject or recall the approval process. Frame Agreement will reload history after any major action, but manual refresh is also possible in case custom approvals are used.

# Out of the box approval process

During negotiation time, any charge or rate that is negotiated will be evaluated against the associated Discount Threshold. Once Frame Agreement is saved with any values breaching Discount Threshold, the Frame Agreement status will be set to Requires Approval state defined in custom settings. An example of negotiating Add Ons with indication for required approval can be seen here:

<table>
  <thead>
    <tr>
      <th>Add-Ons</th>
      <th>Charges (product)</th>
      <th>Rate Cards</th>
      <th>Allotments</th>
      <th>One Off Charge</th>
      <th>Negotiated One Off</th>
      <th>Recurring Charge</th>
      <th>Negotiated Recurring</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Extra 200MB</td>
      <td></td>
      <td></td>
      <td></td>
      <td>10</td>
      <td>9.50<br>negotiated -0.50</td>
      <td>21.79</td>
      <td>16.79<br>negotiated -5.00</td>
    </tr>
    <tr>
      <td>1000 SMS</td>
      <td></td>
      <td></td>
      <td></td>
      <td>10.99</td>
      <td>8.99<br>negotiated -2.00</td>
      <td>31.99</td>
      <td>28.99<br>negotiated -3.00</td>
    </tr>
  </tbody>
</table>

The approval process name needs to be set in Custom Settings.

# State management

Framework Agreement Management allows users to define a lifecycle based on business requirements. There are five states which are required in the journey and need to be set up in FAC custom settings:

*   Draft Status - this is the initial status of Frame Agreement. Any FA which is cloned or created will end up in this status
*   Requires Approval Status - if any negotiation breaches Discount Thresholds, FAM will set the status of Frame Agreement automatically to this value
*   Approved Status - This is the state in which FA should end up once it is Approved
*   Closed Replaced status - This is the state in which a FA will be set once a new version is created and activated
*   Active Status - Once Frame Agreement is submitted / activated, we will perform decomposition of negotiated values into Product and Pricing Model objects and the UI will be blocked for editing

In addition to statuses above, it is possible to create any number of custom states and set up FAM to behave accordingly. Buttons controls are covered in FAM

&lt;page_number&gt;26&lt;/page_number&gt;

---


## Page 27

* Custom Buttons and FAM - Controlling standard button visibility sections. In order to define whether Frame Agreement should be negotiable or not, you can set the following custom setting value:
* FA Editable Statuses - CSV List of statuses which enable negotiation

# Activation and decomposition

In order to activate Frame Agreement, click the Activate button once it is available. Once Frame Agreement is Active, it will no longer be possible to negotiate products or change field values. Some custom buttons might be available if so configured.

&lt;img&gt;Screenshot showing the "Frame Agreement Details" page with fields like Agreement Name, Arb Field Integer, Arb Field Text, Arb Field Date, Arb Field Textarea, Arb Field Picklist, Arb Formula, Arb Field Bool, Account, and Test Account. There are also buttons labeled "Custom", "Save", and "Activate".&lt;/img&gt;

Activation will generate a Pricing Rule Group linked to this Frame Agreement with Pricing Rules and Commercial Product Pricing Rule Associations targeting Charges, Add-Ons and Commercial Products. Negotiated Rate Cards will remain in the Frame Agreement Attachment.

# Creating new versions

Once Frame Agreement is activated, a new version can be created. In order to do that, click the Create New Version button:

&lt;img&gt;Screenshot showing the "Frame Agreement Details" page with fields like Agreement Name, Arb Field Integer, Arb Field Text, Arb Field Date, Arb Field Textarea, Arb Field Picklist, Arb Formula, Arb Field Bool, Account, and Test Account. The status is ACTIVE, and there is a button labeled "Create New Version".&lt;/img&gt;

This will clone the original Frame Agreement and set it as Draft. After that, it is possible to amend it and go through the whole negotiation process again. After the new version Frame Agreement is activated, the replaced Frame Agreement will be marked as Closed Replaced. The pricing data of the initial version of Frame Agreement will be effectively end dated.

**NOTE:** - Draft, Activated and Closed Replaced statuses need to be defined in FAC Custom Settings.
- Only one new version of Framework Agreement can be created from an activated Framework Agreement

# Registering plugins

Framework Agreement Management supports custom plugins which can add business logic to the entire process. In order to register a plugin, you need to upload the code to Salesforce and store it in Static Resource as a JS file. This can then be registered in CS Util JSON settings:

&lt;page_number&gt;27&lt;/page_number&gt;

---


## Page 28

*   name - CustomResource/FAMeditor/1
*   JSON Configuration - {"type": "js", "path": "FAMCustomResource"}
    *   To avoid static resource caching, add "timestamp": "rnd" to JSON Configuration.

## Subscribing to events

Each plugin can subscribe to certain events in order to execute custom logic when required. Supported events and details are located in API Documentation - FAM - API documentation

## Controlling standard button visibility

It is possible to define the states in which certain custom buttons are available. This can be done by creating one record in the JSON Data object with the following details: - name = FA-Standard-Buttons - value - JSON with the following format: {{{"key" : [ array of statuses] }}} where key is the name of the standard button and the value is a list of allowed statuses

The value also support expressions if visibility is dependent on FA field.

{{{"key" : "expression" }}}

(For an example, see "FAM - Showing custom Frame Agreement fields" - "Visible examples")

Available standard buttons are:

*   Save
*   SubmitForApproval
*   Submit
*   DeleteProducts
*   DeleteAddons
*   BulkNegotiate
*   BulkNegotiateAddons
*   AddProducts
*   AddAddons
*   NewVersion
*   Delta

Example:
Error rendering macro 'code': Invalid value specified for parameter 'lang'

{
  "Save": [
    "Draft",
    "Requires Approval"
  ],
  "SubmitForApproval": [
    "Requires Approval"
  ],
  "Submit": [
    "Draft",
    "Approved"
  ],
  "DeleteProducts": [
    "Draft",
    "Requires Approval"
  ],
  "DeleteAddons": [
    "Draft",
    "Requires Approval"
  ],
  "BulkNegotiate": [
    "Draft",
    "Requires Approval"
  ],
  "BulkNegotiateAddons": [
    "Draft",
    "Requires Approval"
  ],
  "AddProducts": [
    "Draft",
    "Requires Approval"
  ],
  "AddAddons": [
    "Draft",
    "Requires Approval"
  ],
  "NewVersion": [
    "Draft",
    "Requires Approval"
  ],
  "Delta": [
    "Draft",
    "Requires Approval"
  ]
}

---


## Page 29

json
"Requires Approval"
],
"DeleteAddons": [
    "Draft",
    "Requires Approval"
],
"BulkNegotiateAddons": [
    "Draft",
    "Requires Approval"
],
"BulkNegotiate": "show_bulk_boolean__c == true && csconta__Status__c != Active",
"AddProducts": [
    "Draft",
    "Requires Approval"
],
"AddAddons": [
    "Draft",
    "Requires Approval"
],
"NewVersion": [
    "Active"
],
"Delta": [
    "*"
]
}
```

# Custom Buttons

Custom buttons can be added to the Frame Agreement Console. There are three types of buttons available:

Iframe button - opens a specified page in a modal window Redirect - redirects to another page Action - custom JS action which is invoked In order to do that, create one record in the JSON Data object with the following details:

*   name = FA-Custom-Buttons
*   value = Array of JSON entities with following properties:
    *   type - action / iframe / redirect
    *   label - custom label
    *   id - custom Id
    *   method - name of the JS function which will be invoked. This needs to be provided as part of a custom plugin
    *   hidden - List of Frame Agreement statuses in which this button should be hidden
    *   visible - Expression to be evaluated to determine button visibility
    *   location - Control of where the button is located on the UI (Editor | List | Footer)
    *   options (iFrame) - defining width, height and title of an iframe (use of % units for dimensions is encouraged). For full width and height, use "options": "max"

Custom buttons will be shown in the header's button container. Having 3 or more custom buttons will render them in a dropdown-like component.

The "hidden" property was not removed to maintain backward compatibility. It is suggested to use one or the other. Using both will convert hidden statuses to expression components and evaluate them with the AND operator.

&lt;page_number&gt;29&lt;/page_number&gt;

---


## Page 30

For instance:

```json
{
  ...
  "hidden": ["Pending", "Active"],
  "visible": "custom_field__c == true || custom_text__c == show"
  ...
}
```

Will effectively merge into this expression:

```json
"csconta__Status__c != Pending && csconta__Status__c != Active && custom_field__c == true || custom_text__c == show"
```

This will logically be evaluated as:

```json
( (A && B) && C ) || D
```

Example:

```json
[
  {
    "type": "action",
    "label": "Action button",
    "id": "bta1",
    "method": "ActionFunction",
    "location": "Editor",
    "hidden": [
      "Active"
    ]
  },
  {
    "type": "iframe",
    "label": "iFrame button",
    "id": "bta2",
    "method": "iFrameFunction",
    "location": "Editor",
    "options": {
      "title": "iFrame Title",
      "width": "100%",
      "height": "100%"
    },
    "hidden": [
      "Active"
    ]
  },
  {
    "type": "redirect",
    "label": "Redirect button",
    "id": "bta3",
    ...
  }
]
```

&lt;page_number&gt;30&lt;/page_number&gt;

---


## Page 31

json
{
  "method": "RedirectFunction",
  "location": "List",
  "hidden": [
    "Active"
  ]
}
```

Example of iFrame using "max" option:

```json
{
  "type": "iframe",
  "label": "iFrame button",
  "id": "bta2",
  "method": "iFrameFunction",
  "location": "Editor",
  "options": "max",
  "hidden": [
    "Active"
  ]
}
```

In order to register a function which is invoked in a custom button, the following needs to be added to custom plugin code (this is an example for the event onFaSelect):

```javascript
window.FAM.subscribe("onFaSelect", (data) => {
  return new Promise(resolve => {
    // window.FAM.api.toast("success", "Custom Resource", "Frame agreement selected");

    window.FAM.registerMethod("ActionFunction", () => {
      return new Promise(resolve => {
        // Do something
        // Resolve anything
        resolve("ActionFunction result")
      });
    });

    window.FAM.registerMethod("iFrameFunction", () => {
      return new Promise(resolve => {
        // Do something
        // Resolve url
        resolve("https://cscfga.eu8.visual.force.com/apex/ManageLayout");
      });
    });
  });
});

---


## Page 32

javascript
window.FAM.registerMethod("RedirectFunction", () => {
    return new Promise(resolve => {
        // Do something
        // Resolve url to be opened
        resolve("https://eu8.salesforce.com/0010N000049UjKmQAK");
    });
});

resolve(data);
});
```

IMPORTANT: Check the FAM - API documentation page to learn more about subscribing to methods.

## iFrame expansion (16.9)

Some improvements are made to make work with iframe easier:

*   default iFrame width is set to 90% of the screen. Override can be set in the options property of JSON Data.
*   title property in settings is optional. If set, it will appear above the iframe in the modal header (in the iframe wrapper)
*   close button and iframe will have their Id derived from the button Id:

```javascript
// Using above example for configuration
// "id": "bta2"

// Button
// 'btn-iframe-close-' + button.id
<button id="btn-iframe-close-bta2">...</button>

// Iframe close can be achieved through simulating click on it.

// Example of closing from FAM app:
document.getElementById("btn-iframe-close-bta2").click();

// Closing from within iframe:
parent.document.getElementById("btn-iframe-close-bta2").click();

// Iframe
// 'iframe-' + button.id
<iframe id="iframe-bta2"></iframe>
```

## Remote action and observer interface

Generic (customer defined) remote actions and the Frame Agreement clone observer will use the following generic interface:

&lt;page_number&gt;32&lt;/page_number&gt;

---


## Page 33

java
global interface RemoteActionDataProvider {
    Object performAction(String params);
}
```

Params will be either source/target Frame Agreement Ids in case of clone, or any custom parameter sent into the remote action.

Example:

Use case requires calling a method (from custom Apex class) inside FAM.

**CalculationClass** - Apex class which holds the method **initializeCalculation** - Method to call (requires 2 parameters)
**CalculationDataProvider** - Global class used to implement FAM's data provider

```java
global class CalculationDataProvider implements csfam.
RemoteActionDataProvider {

    global Object performAction(String param) {

        Map < String,
        Object > inputMap = (Map < String, Object > ) JSON.
deserializeUntyped(param);

        if ((String) inputMap.get('method') == 'initializeCalculation') {

            String sourceId = (String) inputMap.get('sourceId');
            Integer batchSize = (Integer) inputMap.get('batchSize');

            Object res = CalculationClass.initializeCalculation(sourceId,
            batchSize);
            return JSON.serialize(res).unescapeHtml4();
        }

        return null;
    }
}
```

Once set, `window.FAM.api.performAction` can be used to execute this.

```javascript
var className = 'CalculationClass';
var data = {
    method: 'initializeCalculation',
    sourceId: 'a4y3g000000g1c8',
    batchSize: 100,
};

window.FAM.api.performAction(className, JSON.stringify(data));
// returns a promise
```

&lt;page_number&gt;33&lt;/page_number&gt;

---


## Page 34

API documentation

FAM exposes an API that can be used to invoke actions and subscribe to events. These functionalities are accessible through the global object `window.FAM`.

Breakdown of the FAM object:

<table>
  <thead>
    <tr>
      <th>window.FAM.___</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>api</td>
      <td>Contains API functions</td>
    </tr>
    <tr>
      <td>eventList</td>
      <td>List of events you can subscribe to</td>
    </tr>
    <tr>
      <td>registerMethod</td>
      <td>Function used for registering actions that will be bound to custom buttons</td>
    </tr>
    <tr>
      <td>subscribe</td>
      <td>Function used for subscribing to events (from eventList)</td>
    </tr>
    <tr>
      <td>publish</td>
      <td>Function used for publishing events (from eventList)</td>
    </tr>
  </tbody>
</table>

API

Every API function is a promise, with the single exception of `window.FAM.api.toast()`.

activateFrameAgreement

**Parameters:** [ Id &lt;String&gt; faId] **Resolves:** [ void ] **Description:** (Promise) Starts activation process on a given Frame Agreement. **Example:**

```javascript
window.FAM.api.activateFrameAgreement("a1u4J000000Y8iGQAS").then((result => {}), reject => {}));
```

cloneFrameAgreement

**Parameters:** [ Id &lt;String&gt; faId ] **Resolves:** [ Object cloned_frame_agreement] **Description:** (Promise) Clones a given Frame Agreement **Example:**

```javascript
window.FAM.api.cloneFrameAgreement("a1u4J000000Y8iGQAS").then(result => {}, reject => {});
```

createNewVersionOfFrameAgreement

**Parameters:** [ Id &lt;String&gt; faId ] **Resolves:** [ Object frame agreement] **Description:** (Promise) Creates new version of a given FA, returns a new FA. FAM will not redirect to the new FA upon calling this API. Only on an activated Framework Agreement this API would be functional Only one new version of Framework Agreement can be created from an activated Framework Agreement **Example:**

&lt;page_number&gt;34&lt;/page_number&gt;

---


## Page 35

javascript
window.FAM.api.createNewVersionOfFrameAgreement("a1u4J000000Y8iGQAS").
then(result => {}, reject => {});
```

**getActiveFrameAgreement**

**Available:** With selected Frame Agreement **Parameters:** [ void ] **Resolves:** [ Object active_frame_agreement ] **Description:** (Promise) Return selected Frame Agreement **Example:**

```javascript
let _activeFa = await window.FAM.api.getActiveFrameAgreement();
```

**saveFrameAgreement**

**Parameters:** [ Id <String> faId ] **Resolves:** [ String action_message] **Description:** (Promise) Saves a given Frame Agreement **Example:**

```javascript
window.FAM.api.saveFrameAgreement("a1u4J000000Y8iGQAS").then(result =>
=> {}, reject => {});
```

**setStatusOfFrameAgreement**

**Parameters:** [ Id <String> faId, String new_state ] **Resolves:** [ String result ] **Description:** (Promise) Refreshes a given Frame Agreement. Resolves with "Success" or rejects with an error message. **Example**

```javascript
window.FAM.api.setStatusOfFrameAgreement("a1u4J000000Y8iGQAS",
"Draft").then(result => {}, reject => {});
```

**validateStatusConsistency**

**Parameters:** [ Id <String> faId ] **Resolves:** [ void ] **Description:** (Promise) If active status management is turned on, this will set the Frame Agreement to its true status. **Example:**

```javascript
window.FAM.api.validateStatusConsistency("a1u4J000000Y8iGQAS").then(
(result => {}, reject => {}));
```

**updateFrameAgreement**

**Parameters:** [ Id faId, String field_name, Any value] **Resolves:** [ void ] **Description:** (Promise) Updates field_name with a new value on a given FA. Does not call Save action afterwards. **Example:**

```javascript
window.FAM.api.updateFrameAgreement("a1u4J000000Y8iGQAS", "field_name", "value").then(
(result => {}, reject => {}));
```

&lt;page_number&gt;35&lt;/page_number&gt;

---


## Page 36

javascript
window.FAM.api.updateFrameAgreement("a1u4J000000Y8iGQAS",
"csconta__Valid_From__c", new Date().getTime()).then(result => {},
reject => {});
window.FAM.api.updateFrameAgreement("a1u4J000000Y8iGQAS",
"csconta__Agreement_Name__c", "Season sale Agreement").then(result => {},
{ }, reject => {});
```

**submitForApproval**

**Parameters:** [ Id <String> faId ] **Resolves:** [ Boolean result ] **Description:** (Promise) Submits a given Frame Agreement for approval. Resolves with true or rejects with false. **Example:**

```javascript
window.FAM.api.submitForApproval("a1u4J000000Y8iGQAS").then(result => {},
{ }, reject => {});
```

**isAgreementEditable**

**Parameters:** [ Id <String> faId ] **Resolves:** [ Boolean is_fa_editable] **Description:** Returns true if given FA is editable **Example:**

```javascript
// Not a promise!
var isFaEditable = window.FAM.api.isAgreementEditable
("a1u4J000000Y8iGQAS");
if  (isFaEditable) {
    ...
}
```

**addProducts**

**Parameters:** [ Id <String> faId, Array <String> commercial_product_id_list ] **Resolves:** [ Object active_frame_agreement ] **Description:** (Promise) Adds a list of commercial products to a given Frame Agreement. **Example:**

```javascript
window.FAM.api.addProducts("a1u4J000000Y8iGQAS", ["a1F1t0000001AAA",
"a1F1t0000001BBB", "a1F1t0000001CCC"]).then(result => {},
{ });
```

**removeProducts**

**Parameters:** [ Id <String> faId, Array <String> commercial_product_id_list ] **Resolves:** [ Object active_frame_agreement ] **Description:** (Promise) Removes the list of commercial products from a given Frame Agreement. **Example:**

&lt;page_number&gt;36&lt;/page_number&gt;

---


## Page 37

javascript
window.FAM.api.removeProducts("a1u4J000000Y8iGQAS",
["a1F1t0000001AAA", "a1F1t0000001BBB", "a1F1t0000001CCC"]).then
(result => {});
```

**getCommercialProducts**

**Parameters:** [ Id <String> faId ] (optional) **Resolves:** [ List Commercial Products ] **Description:** (Promise) Returns the list of available commercial products. If faId is passed in, it will return a list of added products. **Example:**

```javascript
window.FAM.api.getCommercialProducts("a1u4J000000Y8iGQAS").then
(result => {});
window.FAM.api.getCommercialProducts().then(result => {});
```

**getAttachment**

**Parameters:** [ Id <String> faId ] **Resolves:** [ Object attachment ] **Description:** (Promise) Loads the attachment for a given Frame Agreement. **Example:**

```javascript
window.FAM.api.getAttachment("a1u4J000000Y8iGQAS").then(result => {},
reject => {});
```

**NOTE:** The content of the attachment should not be directly modified as this might disrupt the application flow.

**negotiate**

**Parameters:** [ Id <String> faId, Object data ] **Resolves:** [ Object new_attachment ] **Description:** (Promise) Applies a new negotiated value on a charge. A Parameter is an object which contains information about price item, Add-On/Charge/Product Charge/Rate Card line Id, and the values to be applied. Selected properties should be passed depending on the wanted result.

**Data structure (full):**

```javascript
{
  priceItemId: String, //1
  cpAddon: String (Commercial Product Add-On Association Id), //2
  charge: String (Pricing Element Id), //3
  rateCard: String, //4
  rateCardLine: String, //5
  value: { //6
    recurring: Integer,
    oneOff: Integer
  },

---


## Page 38

mermaid
classDiagram
    class Product {
        value: Integer      //7
    }
```

# Negotiation Product Charges

requires: (#1, #6)

**Example:**

```javascript
let faId = "a1u4J000000Iyh8QAC";
// Negotiating only one charge type
let data_1 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  value: {
    recurring: 26.3
  },
}
window.FAM.api.negotiate(faId, data_1).then(result => {}, reject => {});

// Negotiating both charge types
let data_2 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  value: {
    recurring: 26.3,
    oneOff: 6.75
  },
}
window.FAM.api.negotiate(faId, data_2).then(result => {}, reject => {});
```

# Negotiation Add-On

Requires: (#1, #2, #6)

**Example:**

```javascript
let faId = "a1u4J000000Iyh8QAC";
// Negotiating only one charge type
let data_1 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  cpAddon: 'a1A1t0000002cIMEAY',
  value: {
    oneOff: 6.75
  },
}
window.FAM.api.negotiate(faId, data_1).then(result => {}, reject => {});

---


## Page 39

javascript
// Negotiating both charge types
let data_2 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  cpAddon: 'a1A1t0000002cIMEAY',
  value: {
    recurring: 26.3,
    oneOff: 6.75
  },
}
window.FAM.api.negotiate(faId, data_2).then(result => {}, reject => {});
```

# Negotiation Charge

Requires: (#1, #3, #6)

API will prevent you from negotiating a charge type that is not in line with charge. cspmb__pricing_element_type_c.

**Example:**

```javascript
let faId = "a1u4J000000Iyh8QAC";
// Negotiating charge with cspmb__pricing_element_type_c === "One-off charge"
let data_1 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  charge: 'a1I1t000001WkzjEAC',
  value: {
    oneOff: 6.75
  },
}
window.FAM.negotiate(faId, data_1).then(result => {}, reject => {});

// Negotiating charge with cspmb__pricing_element_type_c === "Recurring Charge"
let data_2 = {
  priceItemId: 'a1F1t0000001JCDEA2',
  charge: 'a1I1t000001WkzjEAC',
  value: {
    recurring: 26.3,
  },
}
window.FAM.api.negotiate(faId, data_2).then(result => {}, reject => {});
```

# Negotiation Rate card line

Requires: (#1, #4, #5, #7)

**Example:**

---


## Page 40

javascript
let faId = "a1u4J000000Iyh8QAC";
// Rate card line has only one value field
let data = {
  priceItemId: 'a1F1t00000017Y0EAI',
  rateCard: 'a1N1t0000001QxrEAE',
  rateCardLine: 'a1M1t000000BFrVEAW',
  value: 122.22,
}
window.FAM.api.negotiate(faId, data).then(result => {}, reject => {});
```

**resetNegotiation**

**Parameters:** [ Id <String> faId ] **Resolves:** [ void ] **Description:** (Promise) Sets all negotiations to the original value. **Example:**

```javascript
window.FAM.api.resetNegotiation("a1u4J000000Y8iGQAS").then(result => {}, reject => {});
```

**refreshFa**

**Parameters:** [ Id <String> faId, <boolean> shouldRefreshAttachment [optional] ] **Resolves:** [ Object active_frame_agreement ] **Description:** (Promise) Refreshes a given Frame Agreement. Refreshes the attachment as well if the second argument is set to true. If the argument is omitted, it defaults to false **Example:**

```javascript
window.FAM.api.refreshFa("a1u4J000000Y8iGQAS", true).then(result => {}, reject => {});
```

**setVolumeField (faId, productId, volume)**

**Parameters:** [ <String> faId, <String> productId, <Object> volume_data ] **Resolves:** [ void ] **Description:** (Promise) Updates volume fields for productId on a given Frame Agreement. The volume_data parameter is a map containing shorthand field properties and their new values. **Example:**

```javascript
// volume_data (full)
{
  mv: null // Minimum volume
  mvp: null // Minimum volume period
  muc: null // Minimum usage commitment
  mucp: null // Minimum usage commitment period
}

/*
The method will perform the assigned operation to the volume of the
```
&lt;page_number&gt;40&lt;/page_number&gt;

---


## Page 41

javascript
products so it only updates the fields present in volume_data.
*/
```

```javascript
// Update Minimum usage commitment fields
window.FAM.api.setVolumeFields("a1t1t000000A0gOAAS",
"a1F1t00000017Y0EAI", {muc: 4}).then(result => {}, reject => {});
// Update Minimum volume and Minimum volume period
window.FAM.api.setVolumeFields("a1t1t000000A0gOAAS",
"a1F1t00000017Y0EAI", {mvp: 5, mv: 5}).then(result => {}, reject => {});
```

**getCustomData**

**Parameters:** [ Id <String> faId ] **Resolves:** [ Object custom_data ] **Description:** (Promise) Returns parsed custom data from the attachment on a given Frame Agreement. **Example:**

```javascript
window.FAM.api.getCustomData("alu4J000000Y8iGQAS").then(result => {}, reject => {});
```

**setCustomData**

**Parameters:** [ Id <String> faId, String | Object data ] **Resolves:** [ void ] **Description:** (Promise) Sets value for the custom part of the attachment. Objects for the second argument will be serialized. **Example:**

```javascript
window.FAM.api.setCustomData("alu4J000000Y8iGQAS", {"test": 3}).then(result => {}, reject => {});
window.FAM.api.setCustomData("alu4J000000Y8iGQAS", '{"test": 3}').then(result => {}, r
```

**toast**

**Parameters:** [ String type, String title, String message , Integer timeout_ms [optional]] **Resolves:** N/A **Description:** Creates a toast message. Types: [ "success", "info", "warning", "error" ]. Timeout can be omitted [ default: 3000]. Setting it to null will bypass the removal, but onClick removal and api.clearToasts() will still work. **Example:**

```javascript
window.FAM.api.toast('success', 'Success!', 'Action resolved successfully.');
// toast will be removed after 3 seconds
window.FAM.api.toast('success', 'Success!', 'Action resolved successfully.', 5000)
// toast will be removed after 5 seconds
window.FAM.api.toast('success', 'Success!', 'Action resolved successfully.', null)
// toast will not be removed

---


## Page 42

clearToasts

Parameters: [ ] Resolves: [ void ] Description: Removes all toasts. Example:

```javascript
window.FAM.api.clearToasts();
```

performAction

Parameters: [ String class_name, String params ] Resolves: [ String serialized_result ] Description: (Promise) Invoke custom Apex code through generic remote action implementation. Example:

```javascript
window.FAM.api.performAction('PluginController',
    'a1N1t0000001QxrZUI').then(result => {}, reject => {});
```

subscribe

Subscribe takes the name of the event and callback function which MUST return a promise. Some of the events will have parameters that can be optionally altered but must always be resolved. The process which publishes these events will wait for the data and continue with it.

Example:

```javascript
window.FAM.subscribe("onBeforeAddProducts", (data) => {
    return new Promise(resolve => {
        // do something
        resolve(data);
    });
});
```

<table>
  <thead>
    <tr>
      <th>Event</th>
      <th>Description</th>
      <th>Event Data</th>
      <th>User can alter data?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>onLoad</td>
      <td>Fired when the list of Frame Agreements is loaded.</td>
      <td>Array of Frame Agreements</td>
      <td>false</td>
    </tr>
    <tr>
      <td>onFaSelect</td>
      <td>Fired when Frame Agreements is selected</td>
      <td>Selected Frame Agreement</td>
      <td>true</td>
    </tr>
    <tr>
      <td>onLoadCommercialProducts</td>
      <td>Fired after data is loaded for Frame Agreement</td>
      <td>Array of Commercial Products</td>
      <td>true</td>
    </tr>
    <tr>
      <td>onBeforeAddProducts</td>
      <td>Fired before adding products</td>
      <td>Array of products to be added</td>
      <td>true</td>
    </tr>
    <tr>
      <td>onAfterAddProducts</td>
      <td>Fired after adding products</td>
      <td>Array of Ids of newly added products</td>
      <td>false</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;42&lt;/page_number&gt;

---


## Page 43

<table>
  <tr>
    <td>onBeforeCreateFrame Agreement</td>
    <td>Fired before deleting standalone Add-Ons</td>
    <td>New Frame Agreement</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onBeforeDeleteAddons</td>
    <td>Fired before creating Frame Agreement</td>
    <td>Array of selected Add-Ons</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onBeforeDeleteProducts</td>
    <td>Fired before products are being deleted</td>
    <td>Map of products</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onAfterDeleteProducts</td>
    <td>Fired after products are being deleted</td>
    <td>Array of lds of all added products</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onAfterDeleteAddons</td>
    <td>Fired after deleting standalone Add-Ons</td>
    <td>Array of added standalone Add-Ons</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onBeforeSaveFrameAg reement</td>
    <td>Fired before the frame agreement is saved</td>
    <td>Frame Agreement Object</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onAfterSaveFrameAgr eement</td>
    <td>Fired after the frame agreement is saved</td>
    <td>New Frame Agreement Object</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onBeforeNegotiate</td>
    <td>Fired before negotiation</td>
    <td>Negotiation Context</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onAfterNegotiate</td>
    <td>Fired after negotiation</td>
    <td>Attachment Object</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onAfterActivation</td>
    <td>Fired after activation</td>
    <td>Pricing Rule Group Id</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onBeforeBulkNegotia tion</td>
    <td>Fired before bulk negotiation</td>
    <td>Negotiation Context along with attachment</td>
    <td>true</td>
  </tr>
  <tr>
    <td>onAfterBulkNegotiat ion</td>
    <td>Fired after bulk negotiation</td>
    <td>Attachment Object</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onBeforeSubmit</td>
    <td>Fired before Frame Agreement is submitted</td>
    <td>N/A</td>
    <td>false</td>
  </tr>
  <tr>
    <td>onAfterSubmit</td>
    <td>Fired after Frame Agreement is submitted</td>
    <td>N/A</td>
    <td>false</td>
  </tr>
</table>

The Negotiation context denotes what is being negotiated along with the previous negotiation price and current negotiated price. Below is the JSON structure representing the Negotiation context

NOTE: The user cannot alter the negotiation price data using event hooks, but can reject the negotiation.

```json
{
  "commercialProductId": {
    "type": "Commercial Product",
    "addons/charges/product/rateCards": {
      "currentNegotiations": {
        "[addonId/chargeId/rateCardId]": {
          "rateCardLineId": "<NegotiatedPrice>",
          "oneOff": "<NegotiatedPrice>"
        }
      }
    }
  }
}
```

&lt;page_number&gt;43&lt;/page_number&gt;

---


## Page 44

json
recurring: <NegotiatedPrice>
}
},
previousNegotiations: {
    [addonId/chargeId/rateCardId]: {
        rateCardLineId: <NegotiatedPrice>
        oneOff: <NegotiatedPrice>
        recurring: <NegotiatedPrice>
    }
}
}
}
}
```

Standalone Add-on

{
    [standaloneAddonId] {
        type: 'Standalone Addon',
        currentNegotiations: {
            oneOff:
            recurring:
        },
        previousNegotiations: {
            oneOff:
            recurring:
        }
    }
}
Example:

Commercial Product
{
    "type": "Commercial Products",
    "a1p4K000000DLuwQAG": {
        "addons": {
            "previousNegotiations": {
                "a1k4K0000017VYsQAM": {
                    "oneOff": 16.2,
                    "recurring": 9
                },
                "a1k4K000001plE1QAI": {
                    "oneOff": 36,
                    "recurring": 18
                }
            },
            "currentNegotiations": {
                "a1k4K0000017VYsQAM": {
                    "oneOff": 14.58,
&lt;page_number&gt;44&lt;/page_number&gt;

---


## Page 45

json
{
  "recurring": 8.1,
},
"a1k4K000001plE1QAI": {
  "oneOff": 32.4,
  "recurring": 16.2
}
},
"charges": {
  "previousNegotiations": {
    "a1s4K0000005Xm3QAE": {
      "oneOff": 81
    },
    "a1s4K000000YYYYMQA4": {
      "recurring": 31.5
    }
  },
  "currentNegotiations": {
    "a1s4K0000005Xm3QAE": {
      "oneOff": 72.9
    },
    "a1s4K000000YYYYMQA4": {
      "recurring": 28.35
    }
  }
},
"rateCards": {
  "previousNegotiations": {
    "a1z4K000000cIXsQAM": {
      "a1y4K0000005utqQAA": 108
    }
  },
  "currentNegotiations": {
    "a1z4K000000cIXsQAM": {
      "a1y4K0000005utqQAA": 97.2
    }
  }
},
"a1p4K000000cVbVQAU": {
  "addons": {
    "previousNegotiations": {
      "a1k4K000001plEBQAY": {
        "oneOff": 36,
        "recurring": 18
      }
    },
    "currentNegotiations": {
      "a1k4K000001plEBQAY": {
        "oneOff": 32.4,
        "recurring": 16.2
      }
    }
  }
}
}
&lt;page_number&gt;45&lt;/page_number&gt;

---


## Page 46

json
}
},
"product": {
    "previousNegotiations": {
        "oneOff": 36,
        "recurring": 9
    },
    "currentNegotiations": {
        "oneOff": 32.4,
        "recurring": 8.1
    }
}
}
Standalone Add-on
{
    "type": "Standalone Addons",
    "a1N4K000000dFe1UAE": {
        "previousNegotiations": {
            "oneOff": 15
        },
        "currentNegotiations": {
            "oneOff": 17
        }
    }
}
```

onFaSelect has been chosen as a perfect event where the user can make per-FA settings. The user can currently only disable various negotiation methods through it. If discount levels are disabled they will convert to negotiation inputs. If inline is disabled all inputs will be readOnly. So if both are true no negotiations can be performed on this FA except through API (including extensions) and bulk.

**Example:**

```javascript
Code Block
window.FAM.subscribe('onFaSelect', data => {
    return new Promise(resolve => {
        // both properties are optional
        resolve({
            disableDiscountLevels: true,
            disableInlineDiscounts: true
        });
    });
});
```

If onLoadCommercialProducts is subscribed to, Frame Agreements will receive the _filter property in the _u . This will be populated by a list of lds that are returned from the event and only these products will be available for adding.

**Example:**

&lt;page_number&gt;46&lt;/page_number&gt;

---


## Page 47

javascript
// Only products whose Id ends with 'EAM' will be available to ALL Frame Agreements.
window.FAM.subscribe("onLoadCommercialProducts", (cpList) => {
    return new Promise(resolve => {
        resolve(cpList.filter(cp => cp.Id.endsWith('EAM')));
    });
});

// On Frame Agreement "alt1t0000009wpQAAQ" only products with One-Off charge greater // then 35 will be available
window.FAM.subscribe("onLoadCommercialProducts", (cpList) => {
    return new Promise(resolve => {
        window.FAM.api.getActiveFrameAgreement()
            .then(activeFa => {
                if (activeFa.Id === 'alt1t0000009wpQAAQ') {
                    resolve(cpList.filter(cp => cp.cspmb__One_Off_Charge__c > 35));
                } else {
                    resolve(cpList);
                }
            });
    });
});
```

onBeforeActivation is exposed to support the famext package. Activation structure will not be disclosed as its usage is not recommended.

## registerMethod

(Available in active Frame Agreement)

Register method handler corresponding to the "method" field of a button in "FA-CustomButtons". As this functionality is available while there is an active Frame Agreement, it should be bound to "onFaSelect" or any later events.

```javascript
window.FAM.subscribe("onFaSelect", (data) => {
    return new Promise(resolve => {
        // window.FAM.api.toast("success", "Custom Resource", "Frame agreement selected");

        window.FAM.registerMethod("ActionFunction", () => {
            return new Promise(resolve => {
                // Do something
                // Resolve anything
                resolve("ActionFunction result")
            });
        });
    });
});
```

&lt;page_number&gt;47&lt;/page_number&gt;

---


## Page 48

javascript
window.FAM.registerMethod("iFrameFunction", () => {
    return new Promise(resolve => {
        // Do something
        // Resolve url
        resolve("https://cscfga.eu16.visual.force.com/apex/ManageLayout");
    });
});

window.FAM.registerMethod("RedirectFunction", () => {
    return new Promise(resolve => {
        // Do Something
        // Resolve url to be opened
        resolve("https://eu16.salesforce.com/a1N1t0000001X2d");
    });
});

resolve(data);
});
```

# Apex API documentation

All API calls can be accessed through the Framework Agreement Manager namespace prefix **csfam**.

`csfam.<API_Signature>(params)`

Example:
`csfam.API_1.getDelta('alu4J000000Y8iGQAS', 'alu4J000000Y8iGPUY')`

## getDelta(frameAgreementId_1, frameAgreementId_2)

Returns the difference between two Frame Agreements. The differences include additional/missing products and negotiated prices of the same products existing in both Frame Agreements.

### Signature

```apex
API_1.getDelta(Id frameAgreementId_1, Id frameAgreementId_2)
```

### Parameters

*   **frameAgreementId_1**
    Type: Id
*   **frameAgreementId_2**
    Type: Id

### Return Value

&lt;page_number&gt;48&lt;/page_number&gt;

---


## Page 49

Type: Map <String, Object>

**Usage**

Used to compare negotiated prices and missing/additional products in two different Frame Agreements.

**Example :**

```java
csfam.API_1.getDelta('alu4J000000Y8iGQAS', 'alu4J000000Y8iGPUY')
```

**activateFrameAgreement(frameAgreementId, isAsync)**

Activates a Frame Agreement

**Signature**

```java
API_1.activateFrameAgreement(Id frameAgreementId, Boolean isAsync);
```

**Parameters**

*   **frameAgreementId**
    Type: Id
*   **isAsync**
    Type: Boolean

**Return Value**

Type: String

The *String* is a stringified JSON consisting of the status (success or error) and a corresponding message (prld in case of success or a relevant error message in case of error).

**Usage**

Frame Agreement with the status active, requires approval, pending, or closed cannot be activated

Activation can be done synchronously or asynchronously.

*   If the synchronous activation API is invoked, the subsequent process will be executed only after the Frame Agreement activation completes.
*   If the asynchronous activation API is invoked, the Frame Agreement activation will be executed in the background and the status of the activation can be checked using getAsyncActivationStatus API.

**Example :**

```java
csfam.API_1.activateFrameAgreement('alu4J000000Y8iGQAS', true);
```

**getAsyncActivationStatus(frameAgreementId)**

Get the activation status of a Frame Agreement

&lt;page_number&gt;49&lt;/page_number&gt;

---


## Page 50

# Signature

```java
API_1.getAsyncActivationStatus(Id frameAgreementId);
```

# Parameters

frameAgreementId
Type: Id

# Return Value

Type: String

The *String* is denoting the activation status of the Frame Agreement

# Usage

When the Frame Agreement is activated asynchronously, the status of the activation can be checked via this API.

# Example :

```java
csfam.API_1.getAsyncActivationStatus('a1u4J000000Y8iGQAS');
```

# undoActivation(pricingRuleId)

Undo the activation or deactivation of a Frame Agreement

# Signature

```java
API_1.undoActivation(Id pricingRuleId);
```

# Parameters

pricingRuleId
Type: Id

# Return Value

Type: String

The *String* denoting the undo/deactivation status of the Frame Agreement

# Usage

When additional changes are required on an already activated Frame Agreement (i.e. changing the negotiated price or adding/removing a product or an add-on), it needs to be deactivated first. Deactivation can be done using the undoActivation API. Once the undoActivation API is invoked, further changes can be done on the Frame Agreement. If the activated Frame Agreement has a large number of products, the undo activation will be done in the background. The status of the undo activation can also be checked using the getAsyncUndoActivationStatus API.

# Example :

&lt;page_number&gt;50&lt;/page_number&gt;

---


## Page 51

javascript
csfam.API_1.undoActivation('a1u4J000000Y8iGFAS');
```

**getAsyncUndoActivationStatus(frameAgreementId)**

Get the deactivation status of a Frame Agreement

**Signature**

```javascript
API_1.getAsyncUndoActivationStatus(Id frameAgreementId);
```

**Parameters**

*   **frameAgreementId**
    Type: Id

**Return Value**

Type: String

The *String* denoting deactivation status of the Frame Agreement

**Usage**

When deactivating a Frame Agreement with a large number of products, the deactivation will be done in the background, the status of the activation can be checked using this API.

**Example :**

```javascript
csfam.API_1.getAsyncUndoActivationStatus('a1u4J000000Y8iGQAS');
```

## Custom Tabs

Additional tabs can be added to FAM Editor (alongside Products). This can be achieved in two steps:

### Add information in JSON Data

Create a JSON Data record "FA-Custom-Tabs". The value must be an array of objects, each representing one custom tab.

*   label - Name of custom tab
*   container_id - Id property of tab container element
*   onEnter - event to be triggered upon entering the tab

Example JSON Data:

```json
[
  {
    "label": "Custom Tab #1",
    "container_id": "customtab1",

---


## Page 52

json
{
  "label": "Custom Tab #1",
  "container_id": "customtab1",
  "onEnter": "customTabEnter1"
},
{
  "label": "Custom Tab #2",
  "container_id": "customtab2",
  "onEnter": "customTabEnter2"
}
]
```

Note that the onEnter handler defined in this setting must be registered using the FAM.registerMethod function.

Example:

```javascript
window.FAM.registerMethod('customTabEnter1', id => {
    return new Promise(async resolve => {
        // **************************
        console.log('Entered tab with id:' + id);
        renderUIforCustomTab(id);
        // **************************
        resolve();
    });
});
```

## Register plugin and resource

Create a new JSON Setting in csutil__Json_Settings__c.

*   name - CustomResource/FAMeditor/{any}
*   JSON Configuration - {"type":"js", "path":"name_of_static_resource"}

The custom tab should appear next to the "Products" tab.

Note that it is sometimes necessary to Hard Reload the app in order to load the changed custom static resource.

## Delta

FAM Delta allows users to compare two Frame Agreements and inspect the differences between them. Delta will compare both FA fields and their attachments.

With "Delta" button configured in standard buttons, we can now look at the simple example of its use case.

1. Take our Frame Agreement “Delta Test #1“ as a perfect candidate. It has several FA fields and two products to its name.

&lt;page_number&gt;52&lt;/page_number&gt;

---


## Page 53

Frame Agreement Details DRAFT
← Delta Test #1

Custom ▼ Save Compare Agreements

Agreement Name Arb Field Integer
Delta Test #1 249.89

Arb Field Text
Lorem ipsum dolor sit

Arb URL
Salesforce Lightning Icons

Arb Field Date
13.11.2019

Arb Field Textarea
Enter

Arb Field Picklist
OptionA ▼

Arb Formula
Lorem ipsum dolor sit TESTING TESTING

Arb Field Bool
Account
Test Account

Replaced FA
No record selected

Products (2)
Quick search Display Columns ▼

☐ Product Name Contract Term Is Active Minimum vol Minimum vol. period
☐ Google Pixel 32GB 24 Months ☑ 0 0
☐ Mobile L 24 Months ☑ 0 0

1. We added a discount to the “Mobile L” product.

☐ Mobile L 24 Months ☑ 0 0
30 Gb Internet + 5000 minutes/SMS

Add Ons Charges (product) Rate Cards Allowances

<table>
<thead>
<tr>
<th>Name</th>
<th>One Off Charge</th>
<th>Negotiated One Off</th>
<th>Recurring Charge</th>
<th>Negotiated Recurring</th>
</tr>
</thead>
<tbody>
<tr>
<td>Extra 200MB</td>
<td>10</td>
<td>10.00 --none</td>
<td>21.79</td>
<td>19.79<br>negotiated -2.00</td>
</tr>
<tr>
<td>1000 SMS</td>
<td>10.99</td>
<td>9.99 &lt;img&gt;pen icon&lt;/img&gt;<br>negotiated -1.00</td>
<td>31.99</td>
<td>31.99 &lt;img&gt;pen icon&lt;/img&gt;</td>
</tr>
</tbody>
</table>

☐ Mobile L 24 Months ☑ 0 0
30 Gb Internet + 5000 minutes/SMS

Add Ons Charges (product) Rate Cards Allowances

<table>
<thead>
<tr>
<th>Name</th>
<th>Usage Type</th>
<th>Rate Value</th>
<th>Negotiated Value</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="4">Domestic</td>
</tr>
<tr>
<td>Voice</td>
<td>UT1</td>
<td>124.99</td>
<td>119.99 &lt;img&gt;pen icon&lt;/img&gt;<br>negotiated -5.00</td>
</tr>
<tr>
<td>Data</td>
<td>UT1</td>
<td>N/A</td>
<td>0 &lt;img&gt;pen icon&lt;/img&gt;</td>
</tr>
<tr>
<td colspan="4">International</td>
</tr>
<tr>
<td>Voice</td>
<td>UT1</td>
<td>55.98</td>
<td>53.98 &lt;img&gt;pen icon&lt;/img&gt;<br>negotiated -2.00</td>
</tr>
<tr>
<td>Data</td>
<td>UT1</td>
<td>65.43</td>
<td>65.43 &lt;img&gt;pen icon&lt;/img&gt;</td>
</tr>
<tr>
<td>SMS</td>
<td>UT1</td>
<td>12.99</td>
<td>12.99 &lt;img&gt;pen icon&lt;/img&gt;</td>
</tr>
</tbody>
</table>

1. Let’s save this FA and clone it. On the cloned FA, we reverse all the negotiations, remove one product, add a new product and change some fields.

&lt;page_number&gt;53&lt;/page_number&gt;

---


## Page 54

Frame Agreement Details
Delta Test #1 - Clone DRAFT

Custom ▾ Save Compare Agreements

<table>
  <tr>
    <td>Agreement Name</td>
    <td>Arb Field Integer</td>
    <td>Arb Field Text</td>
    <td>Arb URL</td>
  </tr>
  <tr>
    <td>Delta Test #1 - Clone</td>
    <td>229.89</td>
    <td>Lorem ipsum</td>
    <td>Salesforce Lightning Icons</td>
  </tr>
  <tr>
    <td>Arb Field Date</td>
    <td>Arb Field Textarea</td>
    <td>Arb Field Picklist</td>
    <td></td>
  </tr>
  <tr>
    <td>14.11.2019</td>
    <td>Enter</td>
    <td>OptionC</td>
    <td></td>
  </tr>
  <tr>
    <td>Arb Formula</td>
    <td>Arb Field Bool</td>
    <td>Account</td>
    <td>Replaced FA</td>
  </tr>
  <tr>
    <td>Lorem ipsum dolor sit TESTING TESTING</td>
    <td>☑</td>
    <td>Test Account</td>
    <td>No record selected</td>
  </tr>
</table>

Products (2)
Quick search Display Columns ▾

<table>
  <thead>
    <tr>
      <th>Product Name</th>
      <th>Contract Term</th>
      <th>Is Active</th>
      <th>Minimum vol</th>
      <th>Minimum vol. period</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>☐ Mobile L</td>
      <td>24 Months</td>
      <td>☑</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <td>☐ E1</td>
      <td>24 Months</td>
      <td>☑</td>
      <td>0</td>
      <td>0</td>
    </tr>
  </tbody>
</table>

1. Let's enter the Delta modal by clicking "Compare Agreements"

&lt;img&gt;Delta Viewer Modal&lt;/img&gt;

On the left side, we can inspect the current FA using the JSON viewer-like component. On the right, we need to select the FA for comparison. Note that if the FA has a newer version, this dropdown will automatically select it.

1. Let's choose our original FA "Delta Test #1" and hit "Calculate Delta", which became available.

&lt;page_number&gt;54&lt;/page_number&gt;

---


## Page 55

Arb Field Date Arb Field Textarea Arb Field Picklist X

Delta Viewer

Delta Test #1 - Clone ▼ &lt;img&gt;Share icon&lt;/img&gt; Delta Test #1 ▼

Id: "a1t1t000000GFYEAA4"
Name: "AGR-011397"
Lastmodifieddate: 1574949439000
Account: "0011t00000Pq1WRAAZ"
Agreement Name: "Delta Test #1 - Clone"
Status: "Draft"
Frame Agreement Number: "011397"
Agreement Level: "Frame Agreement"
Arb Field Integer: 229.89
Arb Field Text: "Lorem ipsum"
Arb Field Date: 1573516800000
Arb Picklist: "OptionC"
Arb Formula: "Lorem ipsum dolor sit TESTING TESTING"
Arb Field Bool: true
▶ Products: (2)

Id: "a1t1t000000GFVPA4"
Name: "AGR-011396"
Lastmodifieddate: 1574949397000
Account: "0011t00000Pq1WRAAZ"
Agreement Name: "Delta Test #1"
Status: "Draft"
Frame Agreement Number: "011396"
Agreement Level: "Frame Agreement"
Arb Field Integer: 249.89
Arb Field Text: "Lorem ipsum dolor sit"
Arb Field Date: 1573516800000
Arb Picklist: "OptionA"
Arb Formula: "Lorem ipsum dolor sit TESTING TESTING"
Arb Field Bool: true
▶ Products: {} 2 keys

Calculate Delta Done

1. The difference structure will now be presented. Looking at “Frame Agreement Fields“ (left), it is clearly visible our differences have been properly detected.

Delta Test #1 - Clone 229.89 Lorem ipsum Salesforce Lightning Icons X

Delta Viewer

Frame Agreement Fields

Account: 0011t00000Pq1WRAAZ
UNCHANGED

Agreement Name: Delta Test #1 - Clone → Delta Test #1
CHANGED

Status: Draft
UNCHANGED

Agreement Level: Frame Agreement
UNCHANGED

Arb Field Integer: **229.89** → **249.89**
CHANGED

Arb Field Text: **Lorem ipsum** → **Lorem ipsum dolor sit**
CHANGED

Arb Field Date: **11/14/2019** → **11/12/2019**
CHANGED

Arb Picklist: **OptionC** → **OptionA**
CHANGED

Arb Formula: **Lorem ipsum TESTING TESTING** → **Lorem ipsum dolor sit TESTING TESTING**
CHANGED

Arb Field Bool: true
UNCHANGED

Products
E1:
REMOVED

Google Pixel 32GB:
ADDED

▶ Mobile L

< Switch to FA View Done

1. On the right side, we can see the difference between attachments. Before expanding the “Mobile L“, we can see that adding and removing of products has been recorded.

&lt;page_number&gt;55&lt;/page_number&gt;

---


## Page 56

// Switch to Lightning Experience Marko Ivanovic

# Delta Viewer

## Frame Agreement Fields

**Account:** 0011t00000Pq1WRAAZ
**Status:** Draft
**Agreement Name:** Delta Test #1 - Clone → Delta Test #1
**Agreement Level:** Frame Agreement
**Arb Field Integer:** 229.89 → 249.89
**Arb Field Text:** Lorem ipsum → Lorem ipsum dolor sit
**Arb Field Date:** 11/14/2019 → 11/12/2019
**Arb Picklist:** OptionC → OptionA
**Arb Formula:** Lorem ipsum TESTING TESTING → Lorem ipsum dolor sit TESTING TESTING
**Arb Field Bool:** true

---

**Products**

**E1:** REMOVED

**Google Pixel 32GB:** ADDED

### Product Charges

**One-Off Charge:** 69 UNCHANGED

**Recurring Charge:** 269 UNCHANGED

### Addons

**Extra 200MB**

**One-Off Charge:** 10 UNCHANGED

**Recurring:** 21.79 → 19.79 CHANGED

**1000 SMS**

**One-Off Charge:** 10.99 → 9.99 CHANGED

**Recurring:** 31.99 UNCHANGED

### Rate Cards:

#### Domestic

**Voice:** 124.99 → 119.99 CHANGED

#### International

**Voice:** 55.98 → 53.98 CHANGED

**Data:** 65.43 UNCHANGED

**SMS:** 12.99 UNCHANGED

#### Planetary

**RCL3.1:** 55.43 UNCHANGED

**RCL3.3:** 12.9 UNCHANGED

---

< Switch to FA View Done


Negotiation done in the original is properly reflected.

## Related Lists

Related lists can be added to FAM via JSON data “FA-Related-Lists“. Once defined, they will appear above the FA header as a tab.

Data record should have these properties:

*   name: FA-Related-Lists
*   value: - array of JSON entries with the following properties:
    *   label - title of related group table
    *   object - API name of object from which records will be presented
    *   fa_lookup - API name of the field on the above object which points to FA
    *   columns - CSV of fields to be presented on the UI from the object above

Example:
Error rendering macro 'code': Invalid value specified for parameter 'lang'

[
{
    "label": "Child FA",
    "object": "csconta__Frame_Agreement__c",
    "fa_lookup": "csconta__master_frame_agreement__c",
    "columns": "Name, Amount__c"
}
]

&lt;page_number&gt;56&lt;/page_number&gt;

---


## Page 57

json
{
  "label": "Pricing Rule Group",
  "object": "cspmb__Pricing_Rule_Group__c",
  "fa_lookup": "csconta__frame_agreement__c",
  "columns": "Id, cspmb__always_applied__c, cspmb__description__c"
}
]
```

A major persisting issue is the localization of the decimal separator. FAM will try to respect the user's localization while rendering inputs and number values, but the following points should be taken into consideration:

*   The decimal separator for number inputs is sourced from the language settings of the user's OS. This information is not exposed by the browser (which is important because we would consume this information otherwise).
*   Number values represented as text require custom enforcement. This information is taken from the globally exposed window.navigator object. The browser populates this value from the main language in settings (Settings > Languages).

Summary:

*   Input localization is taken from the OS, everything else is governed by the browser language.
*   The user should keep the two information sources in line

Sources: https://html.spec.whatwg.org/multipage/system-state.html https://developer.mozilla.org/en-US/docs/Web/API/NavigatorLanguage/language

[1] These fields will be conjoined with standard fields (Id, Name...) and categorization fields (fields defined in "FA-Addon-Categorization" JSON Data for Standalone Add-Ons).

[2] These fields will be conjoined with standard fields (Id, Name...) and categorization fields (fields defined in "FA-Addon-Categorization" JSON Data for Standalone Add-Ons).

&lt;page_number&gt;57&lt;/page_number&gt;