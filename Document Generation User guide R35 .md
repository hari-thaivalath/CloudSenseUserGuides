## Page 1

# Document Generation - User Guide R35

User Guide R35 - November 2021

Author: CloudSense.
November 2021, Version: **R35**

<table>
<thead>
<tr>
<th>File</th>
<th>Modified</th>
</tr>
</thead>
<tbody>
<tr>
<td>&lt;img&gt;CloudSense Logo&lt;/img&gt; Document Generation - User Guide R35.pdf</td>
<td>Dec 06, 2021 by Loren Krzanic</td>
</tr>
</tbody>
</table>

## Table Of Content

### Introduction

This document describes CloudSense Document Generation setup. It also describes the basic features and functionality provided by the product. The purpose of this document is to guide the authorised user / administrator through the installation and configuration of the package. In addition, the document serves as a guide on how to use CloudSense Document Generation for generating a basic document.

### Setup

For setup, install the latest version of Document Generation, available from the link provided by CloudSense.

**Warning on upgrading Document Generation to version 1.8+**

Do not upgrade/use Document Generation 1.8 in parallel with previous versions (e.g. 1.5 and lower) if you plan on using the same Document Generation username on different versions of Document Generation. Doing so could result in you losing access to Doc Configs and the ability to edit them. If this happens, please raise a ticket with the details. Please note that the process of resolving this might take a few days!

### Configuration

#### Configure Permission sets

Create a new permission set and add permissions by following these steps:

1. Go to Setup > search for permission set in the Quick Find search box
2. Create a New permission set
    a. Label: CS Document Generation Admin Local
    b. API Name: CS_Document Generation_Admin_Local

&lt;page_number&gt;1&lt;/page_number&gt;

---


## Page 2

Permission Set
Create

Help for this Page ?

Save Cancel

Enter permission set information

I = Required Information

Label CS Creator Admin Local
API Name CS_Creator_Admin_Local
Description
Session Activation Required ☐ i

Select the type of users who will use this permission set

Who will use this permission set?
-Choose '--None--' if you plan to assign this permission set to multiple users with different user and permission set licenses.
-Choose a specific user license if you want users with only one license type to use this permission set.
-Choose a specific permission set license if you want this permission set license auto-assigned with the permission set.

Not sure what a permission set license is? Learn more here.
License --None--

Save Cancel

&lt;page_number&gt;2&lt;/page_number&gt;


1. Add the following permissions to the Permission Set:
    a. Assigned Apps > Edit; add the CS Document Generation Apps:

    Permission Set
    **CS Creator Admin Local**

    Find Settings... | Clone Delete Edit Properties Manage Assignments

    Permission Set Overview > Assigned Apps ▾

    Assigned Apps

    Available Apps
    Content (standard__Content)
    Data Assessment (standard__DataAssessment)
    Lightning Usage App (standard__LightningInstr
    Marketing (standard__Marketing)
    Platform (standard__Platform)
    Sales (standard__LightningSales)
    Sales (standard__Sales)
    Sales Console (standard__LightningSalesCons
    Salesforce Chatter (standard__Chatter)
    Sample Console (standard__ServiceConsole)
    Service (standard__Service)
    Service Console (standard__LightningService)
    Site.com (standard__Sites)
    Work.com (standard__Work)
    cscfga.CloudSense Configurator (cscfga__Clou

    Enabled Apps
    csdg.CloudSense Creator (csdg__CadmusClass
    csdg.CloudSense Creator (csdg__CloudSenseC

    Add
    ▸
    Remove
    ◀

    Save Cancel
&lt;page_number&gt;2&lt;/page_number&gt;

---


## Page 3

&lt;img&gt;Screenshot showing the "Permission Sets" page under "SETUP". The section displayed is titled "CS Creator Admin Local". It includes a search bar labeled "Find Settings...", buttons for Clone, Delete, Edit Properties, and Manage Assignments. Below this, a dropdown menu shows "Permission Set Overview > Assigned Apps". Under "Assigned Apps", two rows are listed:
- App Name: csdg.CloudSense Creator (csdg__CadmusClassic)
  Installed Package: CloudSense Creator
- App Name: csdg.CloudSense Creator (csdg__CloudSenseCreator)
  Installed Package: CloudSense Creator
An "Edit" button is visible next to the list.&lt;/img&gt;

b. In the Permission Set, click CS Document Generation Admin Local, go to Assigned Connected Apps, click Edit and add CloudSense Document Generation Connected Apps:

&lt;img&gt;Screenshot showing the "Permission Set" page with "CS Creator Admin Local". A search bar labeled "Find Settings..." is present, along with buttons for Clone, Delete, Edit Properties, and Manage Assignments. Below this, a dropdown menu shows "Permission Set Overview > Assigned Connected Apps". Under "Assigned Connected Apps", two sections are visible:
- **Installed Connected Apps**
  - Chatter Desktop
  - Chatter Mobile for BlackBerry
  - Salesforce Chatter
  - Salesforce Files
  - Salesforce for Android
  - Salesforce for iOS
  - SalesforceA
- **Enabled Connected Apps**
  - CloudSense Creator APAC1
  - CloudSense Creator EU1
  - CloudSense Creator US1
Buttons for Add and Remove are shown between the two lists.&lt;/img&gt;

c. Under "System Permissions" enable "View All Custom Settings" by checking it and clicking Save

&lt;page_number&gt;3&lt;/page_number&gt;

---


## Page 4

&lt;img&gt;Screenshot of Salesforce Setup > Permission Sets page showing various permission options.&lt;/img&gt;

d. Update the "Data Sources" sObject permissions and make sure that all Record Types are available to the permission set (Permission sets > Object Settings > Data Sources)
* Make sure that all Record Types are available to the permission set
* Give all object permissions to the permission set

&lt;page_number&gt;4&lt;/page_number&gt;

---


## Page 5

Permission Set
CS Creator Admin Local

Find Settings... | Clone Delete Edit Properties Manage Assignments

Permission Set Overview > Object Settings Data Sources

Data Sources

Tab Settings

Available Visible

☑ i ☑ i

Data Source: Record Type Assignments

<table>
  <thead>
    <tr>
      <th>Record Types</th>
      <th>Assigned Record Types</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>KEYVALUE</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>PICKLIST TRANSLATION</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>PICTURE LIST</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>SOQL</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>STATIC VALUES</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

Object Permissions

<table>
  <thead>
    <tr>
      <th>Permission Name</th>
      <th>Enabled</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Read</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Create</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Delete</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>View All</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Modify All</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

e. Update the "Doc Config" sObject permissions and make sure that all Record Types are available to the permission set (Permission sets > Object Settings > Doc Configs)
* Make sure that all Record Types are available to the permission set
* Give all object permissions to the permission set

&lt;page_number&gt;5&lt;/page_number&gt;

---


## Page 6

&lt;img&gt;Blue square with white person icon&lt;/img&gt; SETUP
# Permission Sets

## Permission Set
## CS Creator Admin Local

🔍 Find Settings... | Clone Delete Edit Properties Manage Assignments

Permission Set Overview > Object Settings ▼ Doc Configs ▼

Doc Configs

Save Cancel

### Tab Settings

<table>
  <thead>
    <tr>
      <th>Available</th>
      <th>Visible</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>☑ i</td>
      <td>☑ i</td>
    </tr>
  </tbody>
</table>

### Doc Config: Record Type Assignments

<table>
  <thead>
    <tr>
      <th>Record Types</th>
      <th>Assigned Record Types</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EMAIL</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Main Excel Document</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Main Word Document</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Static PDF</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Template Word Document</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

### Object Permissions

<table>
  <thead>
    <tr>
      <th>Permission Name</th>
      <th>Enabled</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Read</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Create</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Delete</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>View All</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Modify All</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

f. Assign all users that need to configure documents with CS Document Generation the CS Document Generation Admin Local permission set (Permission sets > Manage Assignments > Add Assignments)

&lt;page_number&gt;6&lt;/page_number&gt;

---


## Page 7

&lt;img&gt;Screenshot showing Salesforce Setup > Permission Sets page with "CS Creator Admin Local" selected. The top bar shows "SETUP" and "Permission Sets". Below that, under "Permission Set", "CS Creator Admin Local" is highlighted. A "Video Tutorial | Help for this Page" link is visible on the right. Underneath, there's a search bar labeled "Find Settings..." followed by buttons: Clone, Delete, Edit Properties, and Manage Assignments (highlighted). Further down, under "Permission Set Overview", it says "Assignment Summary CS Creator Admin Local" with a note: "Permission set CS Creator Admin Local has been assigned to 3 users." and a "Help for this Page" link.&lt;/img&gt;

**Configure Manage Connected Apps and validate object settings**

1. Configure Manage Connected Apps
    a. Search for Connected Apps in the Quick Find search box in setup and select Manage Connected Apps.

&lt;page_number&gt;7&lt;/page_number&gt;

---


## Page 8

&lt;img&gt;Blue grid icon&lt;/img&gt; SETUP
# Manage Connected Apps

## Connected Apps
Manage access to apps that connect to this Salesforce organization.

### App Access Settings
☑ Allow users to install canvas personal apps

View: All ▼ Create New View

A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Master Label ↑</th>
      <th>Application Version</th>
      <th>Permitted Users</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Edit</td>
      <td>Chatter Desktop</td>
      <td>20.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>Chatter Mobile for BlackBerry</td>
      <td>20.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>CloudSense Creator APAC1</td>
      <td>11.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>CloudSense Creator EU1</td>
      <td>11.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>CloudSense Creator US1</td>
      <td>11.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>Salesforce Chatter</td>
      <td>13.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>Salesforce Files</td>
      <td>18.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>Salesforce for Android</td>
      <td>20.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>Salesforce for iOS</td>
      <td>20.0</td>
      <td>All users may self-authorize</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>SalesforceA</td>
      <td>14.0</td>
      <td>All users may self-authorize</td>
    </tr>
  </tbody>
</table>

b. Configure Connected Apps by editing policies for each CS Document Generation connected App.
c. Click Edit Policies for each connected app and update the Permitted Users – Admin approved users are pre-authorized.

Connected App
# CloudSense Creator EU1

## Connected App Edit

&lt;img&gt;Cloud icon&lt;/img&gt;

### Basic Information

Start URL ____________ &lt;img&gt;Download icon&lt;/img&gt; &lt;img&gt;Info icon&lt;/img&gt;

### OAuth policies

**Permitted Users**
☑ Admin approved users are pre-authorized

**Enable Single Logout**
☐ &lt;img&gt;Info icon&lt;/img&gt;

&lt;page_number&gt;8&lt;/page_number&gt;

---


## Page 9

Enable Lightning SOQL builder

1. Enable Lightning SOQL builder:
    a. Click Data Source SOQL Layout v2.0
    b. Go to the section Salesforce Mobile and Lightning Experience Actions and add the SOQL Builder button if not present.

**Salesforce Mobile and Lightning Experience Actions** i

<table>
  <tr>
    <td>SOQL Builder</td>
    <td>Delete</td>
    <td>Clone</td>
    <td>Edit</td>
  </tr>
</table>

Save the Page layout. You are now ready to use the SOQL Builder.

Add Remote Sites

1. Add Remote Sites:
    a. Navigate to Setup > Security > Remote Site Settings.
    b. Click the New Remote Site button and create 3 remote sites as shown in the image and table below.

&lt;img&gt;Screenshot showing the "Remote Site Settings" page with a table titled "All Remote Sites". The table has columns: Action, Remote Site Name, Namespace Prefix, Remote Site URL, Active, Created. Three rows are visible: EU1, US1, APAC1, each with their respective URLs and active status.&lt;/img&gt;

<table>
  <thead>
    <tr>
      <th>Remote Site Name</th>
      <th>Remote Site URL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>APAC1</td>
      <td>https://apac1.pdfbutler.com</td>
    </tr>
    <tr>
      <td>US1</td>
      <td>https://us1.pdfbutler.com</td>
    </tr>
    <tr>
      <td>EU1</td>
      <td>https://eu1.pdfbutler.com</td>
    </tr>
  </tbody>
</table>

Registering with CloudSense Document Generation

Go to the CloudSense Document Generation App and then to the Admin tab.

&lt;img&gt;Screenshot showing the CloudSense Creator app interface with tabs: CloudSense Creator, Data Sources, Doc Configs, Packs, Admin. The Admin tab is highlighted.&lt;/img&gt;

&lt;page_number&gt;9&lt;/page_number&gt;

---


## Page 10

Fill in all your details and then click the Request API Key button. Make sure you choose the Region first. The timeout value is default.

*The username must be unique. If your chosen username already exists, you will get an error message. In that case, choose a new username and try again.*

Registration will complete immediately, and the username and password will be saved automatically.

&lt;img&gt;CloudSense Creator Admin&lt;/img&gt;

▼ Registration & Info

CUSTOM SETTING
Version v4.0
Timeout 120000
Region EU1
Clear settings

REQUEST AN API KEY FOR YOUR REGION(EU1)
* Username Enter Username (can only contain lower and uppercase characters, numbers and underscores)
* First Name Enter First Name
* Last Name Enter Last Name
* Email Address Enter Email Address
Role Developer
Company Enter Company
* Country Enter Country
* Postal Code Enter Postal Code
Request API Key

CREDENTIALS (IF YOU ALREADY HAVE AN ACCOUNT, THERE IS NO NEED TO REGISTER AGAIN)
* Username
* Admin Password
* User Password
Store Credentials

If you already have CloudSense Document Generation credentials from a previous registration, enter these and save them.

If you need to create a new user account register by entering all the required data. After the registration is complete, an email will be sent to the registered email address provided above. The email contains a PDF with the login credentials. Once you get the email with the login credentials, you will need to verify your user with the link received in your email (otherwise you will get errors when trying to edit Doc Config Data).

Note: This is the only place where you will have access to your credentials, so be sure to keep this document safe.

Either way, finish the login process by clicking the 'Store Credentials' button.

CREDENTIALS (IF YOU ALREADY HAVE AN ACCOUNT, THERE IS NO NEED TO REGISTER AGAIN)
* Username
ICSCreator
* Admin Password
*
* User Password
&lt;page_number&gt;10&lt;/page_number&gt;

---


## Page 11

Store Credentials

When this is done, you will see a success message on the screen, and you are ready to use CloudSense Document Generation.

**Admin User Setup**

**Admin TAB**

**Region & Info**

Select your Region and click the Set Region button. If you already have your CloudSense Document Generation credentials, you can use those, there is no need to register again.

&lt;img&gt;Screenshot of CloudSense Creator Admin interface showing "Successfully stored your credentials." banner and "Registration & Info" section with fields for Version (v4.0), Timeout (120000), Region (EU CENTRAL), Stage (PROD), and a "Set Region" button.&lt;/img&gt;

Once the region is set, populate all required fields and click the Request API Key button.

**Profile configuration**

Navigate to the System Administrator profile (or any other profile that is using the app) and configure the following:

1.  Search for the Data Source under Custom Record Type Settings and click edit.

**Custom Record Type Settings**
Actionables --Master-- [ Edit ]
Config Types --Master-- [ Edit ]

&lt;page_number&gt;11&lt;/page_number&gt;

---


## Page 12

Criteria
Data Sources --Master--
[ Edit ]
Doc Configs --Master--
[ Edit ]

Make sure that the Select Record Types box looks like the one shown in the image below (Standard and Enhanced User Interface presented).

Additionally, define the Default record type to be SOQL.

in Standard User Interface

Edit Record Type Settings
**Data Source**

Record Type Settings Edit

Save Cancel

User Profile PT1
Record Type Data Source

**Selected Record Types**
Select the record types for this user profile. You need to add the record type field to the page layout associated with this profile to display it on record detail and edit pages.

**Available Record Types**
--Master--

Add
Remove

**Selected Record Types**
KEYVALUE
PICKLIST TRANSLATION
PICTURE LIST
SOQL
STATIC VALUES

**Default Record Type**
Select the default record type for this user profile. The default record type is used when creating a new record.

Default SOQL

Save Cancel

or Enhanced Profile User Interface

Data Source: Record Types and Page Layout Assignments

<table>
  <thead>
    <tr>
      <th>Record Types</th>
      <th>Page Layout Assignment</th>
      <th>Assigned Record Types</th>
      <th>Default Record Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>--Master--</td>
      <td>Data Source SOQL Layout v2.0</td>
      <td>☐</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>KEYVALUE</td>
      <td>Data Source KEYVALUE Layout v2.0</td>
      <td>☑</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>PICKLIST TRANSLATION</td>
      <td>Data Source TRANSLATION PICKLIST Layout</td>
      <td>☑</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>PICTURE LIST</td>
      <td>Data Source PICTURE LIST Layout</td>
      <td>☑</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>SOQL</td>
      <td>Data Source SOQL Layout v2.0</td>
      <td>☑</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

1. Search for Doc Config under Custom Record Type Settings and click edit.
&lt;page_number&gt;12&lt;/page_number&gt;

---


## Page 13

Make sure that the Select Record Types box looks like the one shown in the image below (Standard and Enhanced User Interface presented).

Additionally, define the Default record type to be Main Word Document.

in Standard User Interface

Edit Record Type Settings
Doc Config

Record Type Settings Edit

User Profile PT1
Record Type Doc Config

Selected Record Types

Select the record types for this user profile. You need to add the record type field to the page layout associated with this profile to display it on record detail and edit pages.

Available Record Types
--Master--

Add
&lt;img&gt;Right arrow icon&lt;/img&gt;

Remove
&lt;img&gt;Left arrow icon&lt;/img&gt;

Selected Record Types
EMAIL
Main Excel Document
Main Word Document
Static PDF
Template Word Document

Default Record Type

Select the default record type for this user profile. The default record type is used when creating a new record.

Default
Main Word Document

Save Cancel

or Enhanced Profile User Interface

Doc Config: Record Types and Page Layout Assignments

<table>
  <thead>
    <tr>
      <th>Record Types</th>
      <th>Page Layout Assignment</th>
      <th>Assigned Record Types</th>
      <th>Default Record Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>--Master--</td>
      <td>Document Config Main Layout v2.0 &lt;img&gt;Info icon&lt;/img&gt;</td>
      <td>☐</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>Main Excel Document</td>
      <td>Document Config Main Layout v2.0 &lt;img&gt;Info icon&lt;/img&gt;</td>
      <td>☑</td>
      <td>☐</td>
    </tr>
    <tr>
      <td>Main Word Document</td>
      <td>Document Config Main Layout v2.0 &lt;img&gt;Info icon&lt;/img&gt;</td>
      <td>☑</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Template Word Document</td>
      <td>Document Config Template Layout v2.0 &lt;img&gt;Info icon&lt;/img&gt;</td>
      <td>☑</td>
      <td>☐</td>
    </tr>
  </tbody>
</table>

Data Sources Record Type

Navigate to the Data Source object through setup (Setup > Object > Data Source). Click the Page Layout Assignment under the Record Types section. Make sure that Record Types are distributed as shown in the image below.

Record Types
(1-4 of 6) Next>
<table>
  <thead>
    <tr>
      <th>Master</th>
      <th>KEYVALUE</th>
      <th>PICKLIST TRANSLATION</th>
      <th>PICTURE LIST</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Data Source SOQL Layout v2.0</td>
      <td>Data Source KEY/VALUE Layout v2.0</td>
      <td>Data Source TRANSLATION PICKLIST Layout</td>
      <td>Data Source PICTURE LIST Layout</td>
    </tr>
  </tbody>
</table>
&lt;page_number&gt;13&lt;/page_number&gt;

---


## Page 14

<table>
  <tr>
    <td>Record Types</td>
    <td>SOQL</td>
    <td>STATIC VALUES</td>
  </tr>
  <tr>
    <td></td>
    <td>Data Source SOQL Layout v2.0</td>
    <td>Data Source STATIC VALUES Layout v1.0</td>
  </tr>
</table>

# Doc Config Record Type

Navigate to the Doc Config object through the Setup > Object manager > Doc Config > Page Layouts > Page Layout Assignment button. Click on Page Layout Assignment under Record Types. Make sure that Record Types are distributed as shown in the image below.

<table>
  <tr>
    <td>Record Types</td>
    <td>Master</td>
    <td>EMAIL</td>
    <td>Main Excel Document</td>
    <td>Main Word Document</td>
  </tr>
  <tr>
    <td></td>
    <td>Document Config Main Layout v2.0</td>
    <td>Document Config Main Layout v2.0</td>
    <td>Document Config Main Layout v2.0</td>
    <td>Document Config Main Layout v2.0</td>
  </tr>
</table>

(1-4 of 6) Next>

<table>
  <tr>
    <td>Record Types</td>
    <td>Static PDF</td>
    <td>Template Word Document</td>
  </tr>
  <tr>
    <td></td>
    <td>Document Config Main Layout v2.0</td>
    <td>Document Config Template Layout v2.0</td>
  </tr>
</table>

<Prev (5-6 of 6)

# Connected Apps

*   Navigate to the Connected Apps (Setup > Manage Apps > Connected Apps)
*   Click the Edit button against the app you are using:
    *   CloudSense Creator APAC1, CloudSense Creator EU1, or CloudSense Creator US1.
    *   On the edit page, change the Permitted Users value from "All users may self-authorize" into "Admin approved users are pre-authorized".
    *   Click Save.
*   Click on the Connected App you are using (NOT the Edit button) and under the Profiles related list, click the Manage Profiles button.
*   Assign a System Administrator profile (or any other that needs to use the app).

# Stages and Migration - Export and Import Doc Config records

## Stages

CS Document Generation supports multiple stages and migration of Doc Config records between different stages. This allows the users to test changes within their orgs without impact on production

By default two stages are enabled:

*   PROD
*   TEST

It is also possible to enable additional stages if there is a need. To enable additional stages please contact Cloudsense support. The list of available stages is as follows:

*   PROD
*   UAT
*   TEST
*   TRG
*   STAGING
*   INT
*   QA
*   DEMO
*   DEV1
*   DEV2
*   DEV3
*   DEV4

&lt;page_number&gt;14&lt;/page_number&gt;

---


## Page 15

Once a stage is enabled from the backend, the following script will have to be executed from a Salesforce Org's anonymous console

```javascript
csdg.CadmusInterfaceController.setStageOverwrite('<<stage>>');
```

Eg. for adding DEV1 stage:

```javascript
csdg.CadmusInterfaceController.setStageOverwrite('DEV1');
```

On the CS Document Generation Configuration UI, the 'Allow migration' checkbox enables stage change. After changing a stage in the Stage dropdown menu, DocConfigs can be imported/exported without losing data.

&lt;img&gt;Screenshot showing the CS Document Generation Configuration UI with options like Main menu, Save to server, Test Conversion, Enable logging on server, Allow Migration, and a dropdown for Doc Config Data. The dropdown shows stages PROD, TEST, DEMO, DEV1, DEV2.&lt;/img&gt;

Confirm by clicking the 'Save to server' button. Navigate to the Main menu > Document Config Management, to verify document config Ids:

**Doc Config Mgmt**

Add Word Document Config

<table>
  <thead>
    <tr>
      <th>action</th>
      <th>name</th>
      <th>type</th>
      <th>stage</th>
      <th>document config id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>&lt;img&gt;Trash icon&lt;/img&gt; &lt;img&gt;Trash icon&lt;/img&gt;</td>
      <td>DEV2 Opportunity (DEMO)</td>
      <td>MAIN</td>
      <td>DEV2</td>
      <td>2b1c914c-44cf-4a9d-929b-ee5a1723d7b2</td>
    </tr>
    <tr>
      <td>&lt;img&gt;Trash icon&lt;/img&gt; &lt;img&gt;Trash icon&lt;/img&gt;</td>
      <td>DEV2 Opportunity (DEMO)</td>
      <td>MAIN</td>
      <td>PROD</td>
      <td>2b1c914c-44cf-4a9d-929b-ee5a1723d7b2</td>
    </tr>
    <tr>
      <td>&lt;img&gt;Trash icon&lt;/img&gt; &lt;img&gt;Trash icon&lt;/img&gt;</td>
      <td>Opportunity (DEMO)</td>
      <td>MAIN</td>
      <td>DEMO</td>
      <td>6811ffd1-f8d3-4862-9bf1-08f302ca4771</td>
    </tr>
    <tr>
      <td>&lt;img&gt;Trash icon&lt;/img&gt; &lt;img&gt;Trash icon&lt;/img&gt;</td>
      <td>Opportunity (DEMO)</td>
      <td>MAIN</td>
      <td>DEV1</td>
      <td>6811ffd1-f8d3-4862-9bf1-08f302ca4771</td>
    </tr>
  </tbody>
</table>

**Migration**

Prerequisites for export from / import to another Salesforce ORG are:

*   Same CS Document Generation Username on both orgs
*   Same Region set on both orgs
*   Same Stage set on both orgs
*   Export CS Document Generation DocConfigs or Packs on source org

If you are logged on to another ORG with the same CS Document Generation user and within the same Region, you can export/import Doc Configs or Packs.

Please note:

*   You need to be logged on to both orgs with the same CSDG Account to use the migration feature

&lt;page_number&gt;15&lt;/page_number&gt;

---


## Page 16

* Different stages and different regions are different instances of your account and do not share Doc Configs without migration
* If you change your document on one Stage (i.e. TEST), you will need to export it to the other Stage (i.e. PRODUCTION) for any changes to be made

**Export**

Navigate to CS Document Generation Admin > Migration > Export:

&lt;img&gt;Screenshot showing "Migration" section with "Data Migration" tab open, displaying two buttons: "Get DocConfigs" and "Export DocConfigs". The "Export" tab is selected.&lt;/img&gt;

Click the Get DocConfigs button and select Doc Configs you wish to export. Confirm with button Export DocConfigs.

&lt;img&gt;Screenshot showing "Migration" section with "Data Migration" tab open, displaying two buttons: "Get DocConfigs" and "Export DocConfigs". The "Export" tab is selected, and below it, a table titled "Action" shows checkboxes next to "Document Configuration (Test)" and "Opportunity (DEMO)".&lt;/img&gt;

Depending on browser settings, you may need to give permission – confirmation by clicking the 'Open' button in a pop-up window.

**Import**

* Import CS Document Generation DocConfigs

Navigate to CS Document Generation > Admin > Migration > Import

&lt;img&gt;Screenshot showing "Migration" section with "Data Migration" tab open, displaying two buttons: "Get DocConfigs" and "Export DocConfigs". The "Import" tab is selected.&lt;/img&gt;

&lt;page_number&gt;16&lt;/page_number&gt;

---


## Page 17

&lt;img&gt;Data Migration interface with Export and Import tabs, Upload File button, Select your file input field, and Import DocConfigs button.&lt;/img&gt;

Click the Upload File button and then select and upload the file that you exported from another org. User message is shown: 'Successfully imported docConfigs':

&lt;img&gt;CloudSense Creator Admin interface showing "Successfully imported docConfigs." notification.&lt;/img&gt;

> Registration & Info
>
> Configuration
>
> Migration

&lt;img&gt;Data Migration interface with Export and Import tabs, Upload File button, Select your file input field, and Import DocConfigs button.&lt;/img&gt;

**Configuration - Enable/Disable Logging**

To enable / disable Logging, navigate to CS Document Generation > Admin > Configuration

&lt;img&gt;CloudSense Creator Admin interface showing "CloudSense Creator Admin" title, "Registration & Info", and "Configuration" sections.&lt;/img&gt;

&lt;img&gt;CloudSense Creator Admin interface showing "CloudSense Creator Admin" title, "Registration & Info", and "Configuration" sections, with "Logging" section highlighted.&lt;/img&gt;

&lt;page_number&gt;17&lt;/page_number&gt;

---


## Page 18

Enable logging: &lt;img&gt;toggle switch&lt;/img&gt;
Save Logging Settings

> Migration

Confirm by clicking the Save Logging Settings button.

## Using CS Document Generation

After the initial setup and registration are done, you can start creating and setting up your Data Sources and DocConfigs and using CS Document Generation. The CS Document Generation menu consists of the following items:

*   Data Sources
*   Doc Configs
*   Packs
*   Admin

Common terms used in CloudSense Document Generation:

<table>
  <thead>
    <tr>
      <th>Term</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Account</td>
      <td>Username you are registered to CS Document Generation with, this ties all your licenses, extra options, and disparate Stages to one unique identifier</td>
    </tr>
    <tr>
      <td>Region</td>
      <td>Location of backend service servers, choose one closest to your own region. Note Your Doc Configs are not shared across Regions</td>
    </tr>
    <tr>
      <td>Stage</td>
      <td>Single instance of Doc Configs related to the account. The best practice for STAGE use in a Salesforce context is to set the Stage corresponding to your Org type. - Developer org or Sandbox: TEST - Production org: PROD Note: Different Stages can cohabit on a Document Generation user account, meaning there can be one version of the same document in the Stage TEST and one in PROD. When migrating from a Sandbox to PROD, you will need to upgrade the Stage of the Document Config as well.</td>
    </tr>
    <tr>
      <td>Mass Volume</td>
      <td>Special feature for very large datasets and documents generated through CS Document Generation, please contact CS Support if you need this enabled</td>
    </tr>
    <tr>
      <td>Data Source</td>
      <td>Source of the data to be used when converting documents.</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;18&lt;/page_number&gt;

---


## Page 19

<table>
  <tr>
    <td>Doc Config</td>
    <td>Information that will be used for converting a document. Linked to this is all the configuration required to convert the document.</td>
  </tr>
  <tr>
    <td>Config Type</td>
    <td>Configuration type indicates the type of Data from Salesforce that will be used in the document as well as how and what data should be used by the Doc Config</td>
  </tr>
  <tr>
    <td>Merge Field Id</td>
    <td>Area in the Word document that needs to be replaced. This is key as, without Merge Fields, CloudSense Document Generation would not know what to look for in a document and how to treat it. A merge field always has to start with [ [ ! and end with ! ] ]. E.g. the field [ [ !OPP_OWNER! ] ] is the example document.</td>
  </tr>
  <tr>
    <td>Criteria</td>
    <td>With different criteria you can specify rules that are used to determine whether it is required to show or hide an entire block in the document, or which data to use for replacing Merge Fields.</td>
  </tr>
  <tr>
    <td>Template</td>
    <td>Sample document from which Document Generation will generate your files. This Template uses the Merge Fields as stand-ins for any data queried from Salesforce, and all other elements will be rendered as they are in the template document</td>
  </tr>
  <tr>
    <td>Actionable</td>
    <td>Method of tying execution of custom code with different Doc Configs and/or Packs</td>
  </tr>
  <tr>
    <td>Packs</td>
    <td>Set of Doc Configs and/or actionables that will be created and executed together</td>
  </tr>
  <tr>
    <td>Alternatives</td>
    <td>Alternate template documents bound to same data sources and configurations, i.e. separate branding or alternate languages</td>
  </tr>
</table>

## Doc Config

When creating new Doc Config, you can select one of the following options:

*   Main Word Document (can include multiple templates)
*   Email
*   Main Excel Document
*   Static PDF
*   Template Word Document (partial document that can be used on a 'Main Word Document')
*   Character Separated Value Document (CSV)

New Doc Config
&lt;page_number&gt;19&lt;/page_number&gt;

---


## Page 20

Select a record type

☐ Main Word Document
Main document that can include multiple templates.

☐ EMAIL

☐ Main Excel Document
Main Excel document

☐ Static PDF

☐ Template Word Document
Partial document that can be used on a 'Main Word Document'

Cancel Next

Note: Documents generated using CloudSense Document Generation are able to auto update their Table of Contents in the generated document.

The CloudSense Document Generation User Interface consists of the following:

1. Header: core functionalities (Main menu, Save to Server, Test Conversion, Customer, Log-out, enable logging on server and Allow Migration options)
2. Navigation pane (Home, Data Sources and Config Types with Quick find search box)
3. Detail pane (Doc config Data, Doc Config MetaData, Doc Config Documents)
4. Popup screens

Main menu Save to server Test Conversion Enable logging on server Allow Migration Customer Logout

Home

Data Sources
Add DataSource

Config Types
Add ConfigType
Quick find

▼ Doc_Config_Data

Name (calling name)
DEV2 Opportunity (DEMO)

Stage
DEV2

Unique name (identifier for backend systems)
2b1c914c-44cf-4a9d-929b-ee5a1723d7b2

Document type
Main

▶ Doc_Config_MetaData

▼ Doc_Config_Documents

Default Document 0 0 0

Choose file No file chosen
Default Alternative Name
Default Alternative Name

&lt;page_number&gt;20&lt;/page_number&gt;

---


## Page 21

# Main Word Document

Create a document config from the Doc Configs tab on the CloudSense Document Generation app. Click the new button to add a new Doc Config and select the record type Main Word Document.

Fill in the Document Config name and save the record.

After saving, the detail page will have a link in the Custom Links section of the page. If the registration and verification is done correctly, the CloudSense Document Generation user interface will open up in a new window (maximise the working area).

&lt;img&gt;Screenshot of the CloudSense Document Generation app showing the "Doc Config" section with "Opportunity (DEMO)" selected. The "Related List Quick Links" show "DocConfig Datasources (6)", "Actionables (0)", and "Creator Packs (0)". The "Details" tab is active, displaying fields like "Document Config Name", "Description", "Document Title", "System Information", "Created By", "Last Modified By", "Owner", "Record Type", "Delivery option", and "Custom Links". A blue box highlights the "Custom Links" section with "Open CloudSense Creator Configuration".&lt;/img&gt;

Attach the Word Document and click the Save to server button. Your document is now registered with CloudSense Document Generation and is ready for use. Check Doc Config Data header for Default document, select button 'See details' and make sure the All is OK! message appears on-screen.

&lt;img&gt;Screenshot of the CloudSense Document Generation app showing the left sidebar with "Home", "Data Sources", and "Config Types" sections. The right side shows a "Messages" dialog with an "INFO" message saying "All is OK!" and a "WARNING" message. Below that, an "ERROR" message is displayed. Buttons like "Main menu", "Save to server", "Test Conversion", and checkboxes for "Enable logging" and "Enable email notifications" are visible.&lt;/img&gt;

In case you want to add an Alternative document (e.g. for another language), populate the Alternative name field. In case the Alternative name is left blank, a user message appears: 'The document must have an alternative name'.

# Emails

&lt;page_number&gt;21&lt;/page_number&gt;

---


## Page 22

CloudSense Document Generation enables generating and send emails. In this case, instead of just generating a PDF or a DOCX document, the product will generate and send an email containing the generated documents. The user can create a word template as before and the output will be an HTML email.

*Note: Follow the same steps as when creating Main Word Document Doc Config; select the Email option when creating new Doc Config.*

Fill in the Title (as this will be used as the subject of your email) and confirm by clicking Save.

<table>
  <tr>
    <td>Related</td>
    <td>Details</td>
  </tr>
  <tr>
    <td>Document Config Name</td>
    <td>Owner</td>
  </tr>
  <tr>
    <td>Opportunity (DEMO) - EMAIL</td>
    <td>&lt;img&gt;Avatar icon&lt;/img&gt;</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Record Type</td>
  </tr>
  <tr>
    <td></td>
    <td>EMAIL</td>
  </tr>
  <tr>
    <td>Document Title &lt;img&gt;Info icon&lt;/img&gt;</td>
    <td>Delivery option</td>
  </tr>
  <tr>
    <td>Order Overview - [[!OpportunityNameTitle!]]</td>
    <td>BASE64</td>
  </tr>
  <tr>
    <td colspan="2">&lt;img&gt;Expand arrow icon&lt;/img&gt; System Information</td>
  </tr>
  <tr>
    <td>Created By</td>
    <td>Last Modified By</td>
  </tr>
  <tr>
    <td>&lt;img&gt;Avatar icon&lt;/img&gt; ____________</td>
    <td>&lt;img&gt;Avatar icon&lt;/img&gt; ____________</td>
  </tr>
  <tr>
    <td colspan="2">&lt;img&gt;Expand arrow icon&lt;/img&gt; Custom Links</td>
  </tr>
  <tr>
    <td colspan="2">Open CloudSense Creator Configuration</td>
  </tr>
</table>

*Note: If you leave the Title field empty, your email will not have a Subject!*

## Main Excel Document

CloudSense Document Generation provides the ability to generate and send Excel Documents. When creating a new Doc Config, select the Main Excel Document option, click 'Next' and fill in the mandatory data, select the delivery option etc.:

New Doc Config: Main Excel Document

<table>
  <tr>
    <td>Information</td>
    <td></td>
  </tr>
  <tr>
    <td>* Document Config Name</td>
    <td>Owner</td>
  </tr>
  <tr>
    <td>Opportunity (DEMO) EXCEL</td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Record Type</td>
  </tr>
  <tr>
    <td>DocConfig with record type Main Excel Document</td>
    <td>Main Excel Document</td>
  </tr>
  <tr>
    <td>Document Title &lt;img&gt;Info icon&lt;/img&gt;</td>
    <td>Delivery option</td>
  </tr>
  <tr>
    <td>____________</td>
    <td>ATTACHMENTS</td>
  </tr>
</table>

&lt;page_number&gt;22&lt;/page_number&gt;

---


## Page 23

Cancel Save & New Save

Navigate to the CloudSense Document Generation Configuration UI, and add Data Sources (see examples above). Before adding Config Types, the Excel template needs to be uploaded to the Main Excel Document Doc Config in order to load merge fields, sheets and regions defined in the template. When adding Config Types, you have the following options:

*   Single
*   Sheet
*   Region
*   Picture
*   Title

Config Type

Name
Name

Type
SINGLE
SINGLE
SHEET
REGION
PICTURE
TITLE

DataSourceField
MergeField

Copy Mergefield: &lt;img&gt;file icon&lt;/img&gt;
[[]]

OK Cancel

Character seperated Value (CSV) Doc Config

CloudSense Document Generation provides the ability to generate and send CSV Documents. When creating a new Doc Config, select the Character-seperated values option, click 'Next' and fill in the mandatory data, select the delivery option etc.

```javascript
//sample template for CSV
//supports commas or spaces for separators
//if you have a text field that might have commas or spaces in it you can put your merge fields in qutations to treat them as seperate data
```

&lt;page_number&gt;23&lt;/page_number&gt;

---


## Page 24

Id, Name, Account
[ [!Id!] ], "[ [!Name!] ]", [ [!Amount!] ]

**Static PDF**

Static PDFs can be documents that do not regularly change and are required in other documents, like terms and conditions. This can be easily implemented by creating a Static PDF DocConfig and then using it in a Pack (for example, a pack for sending an email with merged DocConfigs).

Config Type

Name
Name

Type
SINGLE
SINGLE
SHEET
REGION
PICTURE
TITLE

DataSourceField
DataSourceField

MergeField
MergeField

Copy Mergefield:
[ [!!] ]

OK Cancel

Click Next > fill in mandatory data, delivery option/

Note: The title is not required, but we will use 'Terms and conditions' in our example:

Edit Opportunity (DEMO) - Static PDF

* Document Config Name
Opportunity (DEMO) - Static PDF

Description
DocConfig with record type Static PDF that will be used in the Pack DEMO

Document Title
Terms and conditions

Owner

Record Type
Static PDF

Delivery option
BASE64

&lt;page_number&gt;24&lt;/page_number&gt;

---


## Page 25

System Information

Created By
Last Modified By

Custom Links

Open CloudSense Creator Configuration

Cancel Save & New Save

Confirm by clicking Save.

Open the CS Document Generation Configuration UI. Upload the PDF document (or several in case if you use Alternative documents) and Save to server. Click the See details button to receive the 'All is OK!' success message.

Main menu Save to server Test Conversion ☐ Enable logging on server ☐ Allow Migration

Home

Data Sources
Add DataSource

Config Types
Add ConfigType
Quick find

▶ Doc Config Data
▶ Doc Config MetaData
▼ Doc Config Documents

Default Document 1 0 0 See details
Choose file Terms and Co...tic PDF.pdf &lt;img&gt;doc icon&lt;/img&gt;
Default Alternative Name
en_GB

Alternative Document: nl_NL 1 0 0 See details
Choose file Terms and Co...tic PDF.pdf &lt;img&gt;doc icon&lt;/img&gt;
Default Alternative Name
nl_NL

Created Static PDF DocConfig can be used in a Pack. For more, see Using CS Document Generation > Packs.

Template Word Document

This DocConfig type is partial document which, just like static PDF, can be used within a 'Main Word Document'. To create a new one, navigate to Doc Configs and click the 'New' button. Select the 'Template Word Document' option:

Confirm by clicking 'Next' and enter the mandatory data:

New Doc Config: Template Word Document

&lt;page_number&gt;25&lt;/page_number&gt;

---


## Page 26

# Information

*   **Document Config Name**
    Opportunity (DEMO) - Template Word Document
*   **Owner**
*   **Description**
    DocConfig with record type Template Word Document
*   **Record Type**
    Template Word Document

<table>
  <tr>
    <td style="text-align: center;">Cancel</td>
    <td style="text-align: center;">Save & New</td>
    <td style="text-align: center;">Save</td>
  </tr>
</table>

Confirm by clicking 'Save'.

Navigate to Advanced Setup > Template documents for more details and demo case.

Available Config Types in the CS Document Generation Configuration UI are the same as for Main Word Document Doc Config.

## Actionables

Actionables represent actions we want to take before or after we have requested to create a document or Email via CS Document Generation. When creating a new Actionable you can select one of the following:

1.  Adobe Sign (Sends document via AdobeSign)
2.  Auto Email (Sends out your documents created by CS Document Generation via email. Uses an SFDC Template)
3.  Email DocConfig (Used when the DocConfig is of type EMAIL. This action will send out the resulting email.)
4.  Run Class (Run a class that inherits AbstractAfterActionable, or AbstractBeforeActionable)

NOTE: When using Auto Email and Email DocConfig actionables, the Org Wide Email Address needs to be set up on your Salesforce org. Go to Setup – Email – Organization-Wide Addresses to set up the Org Wide Email Address

Note: For initial setup for Actionables, please navigate to Object manager > Users > Permissions sets and update CS Document Generation Admin Local permission set – Object settings > Actionables, like shown on the picture below:

&lt;img&gt;Screenshot showing the Salesforce Setup -> Permission Sets page with "CS Creator Admin Local" selected under "Permission Set". Below it, there's a section titled "Permission Set Overview" with links to "Object Settings" and "Actionables".&lt;/img&gt;

&lt;page_number&gt;26&lt;/page_number&gt;

---


## Page 27

# Actionables

[Save] [Cancel]

## Actionable: Record Type Assignments

<table>
  <thead>
    <tr>
      <th>Record Types</th>
      <th>Assigned Record Types</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AdobeSign</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Auto Email</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Email DocConfig</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Run Class</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

## Object Permissions

<table>
  <thead>
    <tr>
      <th>Permission Name</th>
      <th>Enabled</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Read</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Create</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Edit</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Delete</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>View All</td>
      <td>☑</td>
    </tr>
    <tr>
      <td>Modify All</td>
      <td>☑</td>
    </tr>
  </tbody>
</table>

If needed, add required field(s) via Object manager > Actionables > Page Layouts > Actionable Layout > Fields.

## Auto Email actionable

This actionable is used when we want to send an email using Salesforce email templates. To set up your email template go to Setup – Email – Classic Email Templates.

New Actionable: Auto Email

### Information

*   **Actionable Name** Owner
    *   Auto Email Actionable
*   **Class**
    *   Actionable_AutoEmail
*   **Doc Config**
    *   Search Doc Configs...
*   **When**
    *   AFTER
*   **Active**
    *   ☑
*   **Pack**
    *   Search Packs...
*   **Record Type**
    *   Auto Email
*   **Email Template Name**
    *   Creator_Template
*   **Org Wide Email Address**
    *   Creator Test Email
*   **Email Target Object**
    *   Opportunity Primary Contacts
*   **Email To Addresses**
    *   Search Data Sources...
*   **Email Cc Addresses**
    *   Search Data Sources...
*   **Email Bcc Addresses**
    *   Search Data Sources...

&lt;page_number&gt;27&lt;/page_number&gt;

---


## Page 28

EmailDocConfig actionable

In our demo example we need to create a new related actionable with the type Email DocConfig:

Fill in the Actionable name, select Doc Config, enter the Class manually (`'Actionable_EmailDocConfig'`) select AFTER in the When field and mark the Active checkbox:

New Actionable: Email DocConfig

**Information**

*   **Actionable Name**
    Email DocConfig Actionable
*   **Class**
    Actionable_EmailDocConfig
*   **Doc Config**
    Opportunity Demo (EMAIL)
*   **When**
    AFTER
*   **Active**
    ☑
*   **Pack**
    Search Packs...
*   **Record Type**
    Email DocConfig
*   **Owner**
*   **Email Template Name**
    ____________
*   **Org Wide Email Address**
    Creator Test Email
*   **Email Target Object**
    Opportunity Primary Contacts
*   **Email To Addresses**
    Search Data Sources...
*   **Email Cc Addresses**
    Search Data Sources...
*   **Email Bcc Addresses**
    Search Data Sources...

Confirm by clicking Save:
&lt;img&gt;Green banner with white checkmark and text "Actionable [Demo EMAIL Actionable] was created."&lt;/img&gt;

Create Data Source with record type SOQL and the following query:

SELECT Id FROM Contact WHERE Id IN (SELECT csdg__Primary_Contact__c FROM Opportunity WHERE Id = :recordId)

&lt;page_number&gt;28&lt;/page_number&gt;

---


## Page 29

In this query, we used a custom field (lookup) for the Primary contact. We will use this DataSource as the Email Target Object:

&lt;img&gt;Data Source "Opportunity Primary Contacts" was created.&lt;/img&gt;

**Related List Quick Links**
*   Data Sources (0)
*   DocConfig Datasources (0)

**General**
*   **Data Source Name:** Opportunity Primary Contacts
*   **Description**
*   **Record Type:** SOQL
*   **Type:** Single sObject
*   **SOQL Builder Managed:** ☐

**Child DataSource Settings**
*   **Parent DataSource**
*   **Grouping Field Name**
*   **Grouping Field Type:** Id
*   **Parent Query Field Name**

**Query Settings**
*   **SOQL:** SELECT Id FROM Account WHERE Id IN (SELECT csdg__Primary_Contact__c FROM Opportunity WHERE Id = :recordId

**Run Class**

Run Class actionable can be used before or after the Document is generated via Document Generation.

You can implement your own Actionables in Apex by implementing the following interfaces:
AbstractBeforeActionable and AbstractAfterActionable. Make sure your class is "global".

**AbstractBeforeActionable**

The class has 1 method to implement:

```apex
global void execute(csdg__Actionable__c actionable,
    Id docConfig,
    Id objectId,
    Map<String, Object> inputMap,
    csdg.ConvertController.ConvertDataModel cdm) {
    //your custom code
}
```

The most common usage for the "Before" actionable is to add data to the inputMap. This data can be used for variables in SOQL Data sources or to be directly added to Document Generation

1.  Variables: just add a key/value to the Map. If the key matches a variable in SOQL, then it will be used
2.  Single Data Source: the data must always map to a Data Source in Document Generation

&lt;page_number&gt;29&lt;/page_number&gt;

---


## Page 30

Create a new KEYVALUE Data Source. Make sure that the Data Source is of Type "Single sObject".

The Data Source will get a unique identifier to identify it over all environments. This key will be required to add data to the inputMap.

Here is some example code for adding data for this Data Source:

```java
//Get Data Sources
List<csdg__Data_Source__c> dss = [SELECT Id, Name, csdg__CustomerDataSourceId__c, csdg__Image_Name__c From csdg__Data_Source__c];

Map<String, csdg__Data_Source__c> dsMap = new Map<String, csdg__Data_Source__c>();
for(csdg__Data_Source__c ds : dss) {
    dsMap.put(ds.csdg__CustomerDataSourceId__c, ds);
}

//DUMMY 1 ROW
Map<String, String> dummy = new Map<String, String>();
dummy.put('test', 'test'); inputMap.put(dsMap.get('00D1t000000FRu9_a0Y1t000001npJi').Id, dummy);
```

1. List Data Source: the data must always map to a Data Source. In the Document Generation app Create a new KEYVALUE Data Source:

Make sure that the Data Source is of Type "List of sObject". Here is some example code for adding data for this Data Source:

```java
//Get Data Sources
List<csdg__Data_Source__c> dss = [SELECT Id, Name, csdg__CustomerDataSourceId__c, csdg__Image_Name__c From csdg__Data_Source__c];

Map<String, csdg__Data_Source__c> dsMap = new Map<String, csdg__Data_Source__c>();
for(csdg__Data_Source__c ds : dss) {
    dsMap.put(ds.csdg__CustomerDataSourceId__c, ds);
}

//LIST
<SELECT YOUR DATA TO ADD> eg variable accnts
//create the list of maps
List<Map<String, String>> myMapsList = new List<Map<String, String>>();

for(Account acc : accnts) {
    Map<String, String> dummy = new Map<String, String>();
    dummy.put('Id', acc.Id);
    dummy.put('Name', acc.Name);
    myMapsList.add(dummy);
}

---


## Page 31

java
inputMap.put(dsMap.get('00D1t000000FRu9_a0Y1t000001npJi').Id,
myMapsList);
```

## AbstractAfterActionable

The most common usage for the "After" actionable is to handle the documents. The documents are available via the wrapper.

This way, you can store the documents where you want ifwish if you do not wantwish to use the OOTBdefault storage capabilities, ege.g. store the document linked to another object then the one that was used to initiate the Document Generation call.

You can also integrate here with your own internal or external applications or define actions.

The class has 1 method to implement:

```java
global void execute(csdg__Actionable__c actionable,
Id docConfig,
Id objectId,
Map<String, Object> inputMap,
csdg.ConvertController.ConvertDataModel cdm,
csdg.DocGenerationWrapper wrapper) {
    //your custom stuff
}
```

## Custom actionables

The Easiest way for using custom Actionables (custom Apex classes) is to use it from the DocConfig.

Add a new Actionable via the Related list on DocConfig. After selecting "Run Class" as a record type, fill in the details – make sure your Actionable is active. The Actionable will run before or after the document is generated by Document Generation.

&lt;img&gt;Screenshot showing a Data Source named "Opportunity Primary Contacts" with a related list quick link for "Data Sources (0)" and "DocConfig Datasources (0)". A green notification bar indicates that the data source was created.&lt;/img&gt;

&lt;page_number&gt;31&lt;/page_number&gt;

---


## Page 32

html
<div>
  <div>
    <button>Query Settings</button>
    <textarea>
SOQL
SELECT Id FROM Account WHERE Id IN (SELECT csdg__Primary_Contact__c FROM Opportunity WHERE Id = :recordId
    </textarea>
  </div>
  <div>
    An alternative way is to use it with Document Generation Packs.
  </div>
  <div>
    &lt;img&gt;green_square_icon&lt;/img&gt; Data Source<br>
    **Opportunity Primary Contacts**
  </div>
  <div>
    <button>✓</button> Data Source "Opportunity Primary Contacts" was created. &lt;img&gt;close_icon&lt;/img&gt;
  </div>
  <div>
    Related List Quick Links &lt;img&gt;info_icon&lt;/img&gt;
  </div>
  <div>
    &lt;img&gt;green_circle_icon&lt;/img&gt; Data Sources (0) &nbsp;&nbsp;&nbsp;&nbsp; &lt;img&gt;yellow_square_icon&lt;/img&gt; DocConfig<br>
    Datasources (0)
  </div>
  <div>
    <button>▼</button> General
  </div>
  <div>
    Data Source Name<br>
    Opportunity Primary Contacts
  </div>
  <div>
    Description
  </div>
  <div>
    SOQL Builder Managed &lt;img&gt;info_icon&lt;/img&gt;<br>
    ☐
  </div>
  <div>
    <button>▼</button> Child Data Source Settings
  </div>
  <div>
    Parent Data Source
  </div>
  <div>
    Grouping Field Name &lt;img&gt;info_icon&lt;/img&gt;
  </div>
  <div>
    Grouping Field Type &lt;img&gt;info_icon&lt;/img&gt;<br>
    Id
  </div>
  <div>
    Parent Query Field Name &lt;img&gt;info_icon&lt;/img&gt;
  </div>
  <div>
    <button>▼</button> Query Settings
  </div>
  <div>
    SOQL &lt;img&gt;info_icon&lt;/img&gt;<br>
    SELECT Id FROM Account WHERE Id IN (SELECT csdg__Primary_Contact__c FROM Opportunity WHERE Id = :recordId
  </div>
</div>
```

# Packs

This feature allows a set of DocConfigs to be merged into one single document. To create a new pack, navigate to Packs > New:

1. Select the Leading DocConfig In our example we will use the EMAIL Doc Config as the leading DocConfig:

New Pack

## Information

* Leading Doc Config
  * Owner
  * &lt;img&gt;yellow_square_icon&lt;/img&gt; Opportunity (DEMO) - EMAIL
* Name
  * Packs DEMO - Email

Cancel Save & New Save

&lt;page_number&gt;32&lt;/page_number&gt;

---


## Page 33

1. Fill in the Leading Doc Config and enter the name of the pack you want to create. Confirm by clicking Save.
2. Add additional DocConfigs to the pack for all documents you want to merge (e.g. Static PDF, dynamic documents etc).
3. Add Actionable for Email sending (see Actionables for more information). Save changes.

New Actionable: Email DocConfig

**Information**

*   **Actionable Name**
    Email DEMO Actionable
*   **Owner**
*   **Doc Config**
    Opportunity (DEMO) - Main Word Document
*   **Record Type**
    Email DocConfig
*   **Pack**
    Packs DEMO - Email
*   **Org Wide Email Address**
    info@cloudsense.com
*   **Class**
    Actionable_EmailDocConfig
*   **Email Target Object**
    Demo AdobeSign - Primary Contacts
*   **When**
    AFTER
*   **Active**
    ☑
*   **Email To Addresses**
    Search Data Sources...
*   **Email Cc Addresses**
    Search Data Sources...
*   **Email Bcc Addresses**
    Search Data Sources...

Cancel Save & New Save

1. Verify that your Pack now consists of the leading document and additional Pack DocConfigs (two in our example) with the Email Actionable we created:

Pack
Packs DEMO - Email

Related List Quick Links

No related lists to display

Related Details

Pack DocConfigs (2)
New

&lt;page_number&gt;33&lt;/page_number&gt;

---


## Page 34

Creating Lightning components for packs

1. Navigate to the Opportunity record page and Open Lightning App Builder via the Edit page option. Add the Lightning Component and fill in the following:

*   Pack Id (Id of the pack we created)
*   Name of the pack
*   Manually enter 'MERGE' (to merge all documents into one single document)
*   Select the checkbox Allow File Upload (enables the upload of additional files during runtime)

Note: In this example we used the MERGE option for Pack documents. You can also set NONE on the Pack's lightning component if you want to send the additional Doc Configs as separate PDF documents.

Creator Document Selection

EMAIL DEMO - PACK ACTIONS

Opportunity (DEMO) - EMAIL:
*   Opportunity (DEMO) - EMAIL
*   Opportunity (DEMO) - Static PDF EMAIL

DYNAMIC FILES

Demo Upload
[Upload Files] Or drop files

Opportunity Record Page

Save Activation...

Page > CloudSense Creator DocConfigs

Profiles who can generate PDF's

&lt;page_number&gt;34&lt;/page_number&gt;

---


## Page 35

&lt;img&gt;Screenshot showing Salesforce Lightning Component interface with sections like Creator Document Selection, Dynamic Files, Contact Roles, Products, and configuration options such as Auto download enabled, Show Preview in modal enabled, Pack Id, Name of the pack, 'MERGE', empty or 'NONE', Allow File Upload?, Set Component Visibility, Filters, Add Filter.&lt;/img&gt;

You can find more on fields related to packs in the 'Set up Lightning Component for document generation' section.

1. Save changes, navigate to the Opportunity and click the EMAIL button on the Pack lightning component.
   Documents are generated and sent via E-mail.

You can easily change the value from MERGE to NONE if you want to send the documents separately as attachments. With the MERGE option they are merged into one single PDF document.

*Note: In addition to dynamic documents merged into one document using DocConfigs, CloudSense Document Generation also introduces Static PDF. For more see the section Static PDF.*

## Data Sources

Data Source is the source of information that will be used to create a document. The data source can be generated via a SOQL statement or using an APEX class. In the following example we will be using SOQL for generating the data source.

When creating a new Data source, available record types are:

&lt;page_number&gt;35&lt;/page_number&gt;

---


## Page 36

*   SOQL
*   Keyvalue (see section KEY-VALUE Data Source)
*   Picklist translation (see section Picklist Translation Data Source)
*   Picture list (see section Dynamic images)
*   Static values (see section Static values Data Source)

New Data Source

Select a record type

☐ SOQL
☐ KEYVALUE
☐ PICKLIST TRANSLATION
☐ PICTURE LIST
Type for adding sending dynamic pictures to Creator
☐ STATIC VALUES

Cancel Next

SOQL can be created via SOQL Builder or by manually entering and adjusting SOQL statements in the Query field.
In this part of the document, we will adjust the SOQL queries manually.

Navigate to section 'SOQL Builder in SF Lightning' for more information on how to use SOQL Builder.

We have the following Data Source types:

1.  Single Data Source
2.  List Data Source

**SINGLE Data Source**

The SOQL statement must return exactly one record. The basic way of using CloudSense Document Generation is that all data is linked to one record. The parameter in the SOQL must be named recordId!

Check out the advanced sections if you require more control over how the data will be sent to CloudSense Document Generation using APEX.

Go to the Data Sources tab to create a new data source using the record type SOQL as below (SF Classic):

&lt;img&gt;Data Source Opportunity (DEMO)&lt;/img&gt;

Data Source Detail

General

Data Source Name Opportunity (DEMO)
Description

Data Sources [0] | Config Types [4] | Criterias [0]

Edit Delete Clone

Record Type SOQL [Change]
Type ☐ Single sObject

&lt;page_number&gt;36&lt;/page_number&gt;

---


## Page 37

SELECT Id, Name, Account.Name, Amount, Owner.Name, StageName FROM Opportunity WHERE Id = :recordId

Edit Delete Clone

# LIST Data Source

When there are multiple records to consider, create a Data Source list.

*Note: Check out the nested Data Sources section if you need to use SOQL's that are dependent on each other*

Go to the Data Sources tab to create a new data source using record type SOQL as below (SF Lightning):

New Data Source: SOQL

## General

*   **Data Source Name**
    Opportunity Line Item (DEMO)
*   **Record Type**
    SOQL
*   **Type**
    List of sObjects

## Child Data Source Settings

*   **Parent Data Source**
    Search Data Sources...
*   **Grouping Field Name**
    Id
*   **Parent Query Field Name**

## Query Settings

*   **SOQL**
    SELECT Id, UnitPrice, Quantity, Description, Product2.Name, OpportunityId FROM OpportunityLineItem WHERE OpportunityId = :recordId

&lt;page_number&gt;37&lt;/page_number&gt;

---


## Page 38

sql
SELECT Id, UnitPrice, Quantity, Description, Product2.Name, OpportunityId FROM OpportunityLineItem WHERE OpportunityId = :recordId
```

# Add Data Source

Open CS Document Generation Configuration UI. Click the Add Data Source button in the navigation pane. A popup with all registered Data Sources in SFDC will appear. Link both the Opportunity Line Item (DEMO) and Opportunity (DEMO):

&lt;img&gt;Screenshot showing the CS Document Generation Configuration UI with "Data Sources" selected on the left sidebar, displaying "Home", "Data Sources", and "Add DataSource". On the right, a popup titled "DataSource" lists two data sources: "Opportunity Line Item (Demo)" and "Opportunity (Demo)". Below this, fields "a44de58a-e831-46f2-9140-a3dc9ace4dea" and "Document type Main" are visible.&lt;/img&gt;

Select your Data Source; the detail page will open with all data filled. It will automatically take all fields from the SOQL. Make sure to adapt the type for every field.

&lt;img&gt;Screenshot showing the "DataSource" detail page with a "Reload from SFDC" button at the top. Below, there are fields: "Name" with "Opportunity (DEMO)", "Unique identifier" with "00D0Y000000pPGP_a010Y00000Rbg7O", "Type" with "Single", and "Fields" section with "Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!". An "Add field" button is present, followed by a table with rows for "Id" and "Name" under "Name" and "TEXT" under "Type".&lt;/img&gt;

&lt;page_number&gt;38&lt;/page_number&gt;

---


## Page 39

Repeat this for the Opportunity Line Item (DEMO) Data Source.

DataSource &lt;img&gt;Reload from SFDC button&lt;/img&gt;

**Name**
Opportunity Line Item (DEMO)

**Unique identifier**
00D0N000001Mlqu_a150N00000BjqBN

**Type**
List

**Fields**
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

Add field

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Id</td>
      <td>TEXT</td>
    </tr>
    <tr>
      <td>UnitPrice</td>
      <td>CURRENCY</td>
    </tr>
    <tr>
      <td>Quantity</td>
      <td>NUMBER</td>
    </tr>
    <tr>
      <td>Description</td>
      <td>TEXT</td>
    </tr>
    <tr>
      <td>Product2.Name</td>
      <td>TEXT</td>
    </tr>
    <tr>
      <td>OpportunityId</td>
      <td>TEXT</td>
    </tr>
  </tbody>
</table>

OK Cancel

&lt;page_number&gt;39&lt;/page_number&gt;

---


## Page 40

Double check the related list on your Doc Config to validate that both Data Sources are linked correctly. If not, create a new record manually. The link of the Data Sources to the Doc Config is important for SFDC to collect the data automatically.

When you update the SOQL in SFDC, you can always reload it in CloudSense Document Generation. Any existing configuration will be maintained, but a new field will be added:

&lt;img&gt;Reload from SFDC button&lt;/img&gt;

## Config Types

When creating a new Config type via CS Document Generation Configuration UI, you can select one of the following config types (depending on the Data Source type, fields may differ):

### Main/Template Word Document Config:

<table>
  <thead>
    <tr>
      <th>Config Type</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Single</td>
      <td>To replace one Mergefield in the document</td>
    </tr>
    <tr>
      <td>Textarea</td>
      <td>To generate multiline text inside</td>
    </tr>
    <tr>
      <td>Paragraph</td>
      <td>For grouping single Config Types or repeating the entire paragraph for every record in the Data Source</td>
    </tr>
    <tr>
      <td>Table row</td>
      <td>Use this Config Type to repeat rows in a table</td>
    </tr>
    <tr>
      <td>Table column remover</td>
      <td>To remove a column (currently not available)</td>
    </tr>
    <tr>
      <td>Document</td>
      <td>To add a Template Word Document within the Main Word document</td>
    </tr>
    <tr>
      <td>Document v2 (recommended)</td>
      <td>To add a Template Word Document within the Main Word document</td>
    </tr>
    <tr>
      <td>Table</td>
      <td>The TABLE Config Type has multiple usages 1. Group a couple of Single Config Types that you want to show or hide depending on criteria 2. Repeat the entire table for every record in the Data Source</td>
    </tr>
    <tr>
      <td>Table row non empty list</td>
      <td>To hide a row of a table in the Word document when there is no data in the Data Source selection (e.g. Opportunity has no products).</td>
    </tr>
    <tr>
      <td>Table block non empty list</td>
      <td>To hide an entire block in the Word document when there is no data in the Data Source selection (e.g. Opportunity has no products)</td>
    </tr>
    <tr>
      <td>Title</td>
      <td>To specify the document name</td>
    </tr>
    <tr>
      <td>Picture</td>
      <td>For generating pictures using the PICTURE LIST Data Source</td>
    </tr>
    <tr>
      <td>Rich text</td>
      <td>For generating data from a Rich text type field</td>
    </tr>
    <tr>
      <td>Bookmark</td>
      <td>Currently not available</td>
    </tr>
    <tr>
      <td>Bookmark CLM</td>
      <td>Used with the CloudSense Contract Lifecycle Management package</td>
    </tr>
    <tr>
      <td>Link</td>
      <td>To create hyperlinks in the document</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;40&lt;/page_number&gt;

---


## Page 41

<table>
  <tr>
    <td>Conditional section</td>
    <td>To display or hide a section depending on criteria logic</td>
  </tr>
  <tr>
    <td>Conditional section</td>
    <td>To display or hide a section depending on criteria logic</td>
  </tr>
</table>

**Main Excel Document Config:**

<table>
  <thead>
    <tr>
      <th>Config Type</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sheet</td>
      <td>For repeating multiple sheets in the XLS</td>
    </tr>
    <tr>
      <td>Region</td>
      <td>For repeating a group of cells in the sheet</td>
    </tr>
    <tr>
      <td>Picture</td>
      <td>For generating Pictures</td>
    </tr>
    <tr>
      <td>Title</td>
      <td>Used to specify the document name with merge fields</td>
    </tr>
  </tbody>
</table>

**Email Config:**

<table>
  <thead>
    <tr>
      <th>Config Type</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Picture to URL</td>
      <td>Used to link pictures to a URL</td>
    </tr>
  </tbody>
</table>

**The SINGLE Config Type**

Use a SINGLE Config Type to replace one Mergefield in the document. In this example: [ [ !OPP_OWNER! ] ]

*   You will see that the Mergefield has the markup that you expect when replaced with data
*   You can use the same Mergefield multiple times in the same document, but make sure this is the result you want.

&lt;img&gt;salesforce platinum ISV partner&lt;/img&gt;
&lt;img&gt;CloudSense&lt;/img&gt;

&lt;page_number&gt;41&lt;/page_number&gt;

---


## Page 42

Your contact person: [[!OPP_OWNER!]]

---

Commercial in Confidence
For authorised recipients only

The TITLE Config Type

All documents are stored as an attachment linked to the record. They should be given a specific name, especially for sending out to customers. You can specify the document name with Mergefields in the same way as you specify them in the Word document template.

*Note: the .pdf or .docx extension is added automatically. In our example, we want the account name, an underscore, and the stage name as the document name. This can be specified as the Document Title - [ [ !AccountName! ] ]_ [ [ !StageName! ] ]*

&lt;img&gt;Screenshot of Doc Config Opportunity (DEMO) page showing Related List Quick Links, Document Config Name, Description, Document Title, System Information, Created By, Last Modified By, Owner, Record Type, Delivery option, and Custom Links.&lt;/img&gt;

Save and open the CS Document Generation Configuration UI. Add the Account Name Config type with Type set to Title. Pick a Data Source (Opportunity DEMO in our example) and select the Data SourceField as Account. Name. Enter the Mergefield as it was set and saved in the CS Document Generation app.

Repeat the same for the StageName Mergefield.

Save changes and check for errors. Navigate to the Opportunity and generate the document. The title of the document is now set as expected (in our example, we used Mergefields as follows: [ [ !AccountName!! ] ]_ [ [ !StageName! ] ]).

The PARAGRAPH Config Type

&lt;page_number&gt;42&lt;/page_number&gt;

---


## Page 43

The PARAGRAPH Config Type has multiple uses:

1. Grouping a couple of Single Config Types that you want to show or hide depending on criteria
2. Repeating the entire paragraph for every record in the Data Source

We will look at option 2 in the example below. The numbered list will be repeated for every record in the selected Data Source.

Create the Config Type as follows:

1. Click Add Config Type from the navigation pane,
2. Select PARAGRAPH as Type
3. Fill in the necessary fields

You will see that:

1. It is linked to the LIST Data Source we created earlier,
2. The Mergefield is the field in the document to replace
3. Remove the Mergefield Action: keep it to NONE for now. You can use this field to have more control over the rendering of the Paragraph Mergefield. In most cases, you will replace the Mergefield with a SINGLE Config Type (as in this example). In cases where you cannot replace it, you can choose to remove it.
    * NONE: take no action on the Mergefield, another SINGLE Config Type is expected
    * CONTAINING PARAGRAPH: remove an entire paragraph from the Word document. All text in the paragraph, if any, will also be removed
    * MERGE FIELD ONLY: only remove the Mergefield, any text in the paragraph will be left untouched.
4. Under the Paragraph Product Config Type, create 2 new ones of type SINGLE. Click the
&lt;img&gt;+&lt;/img&gt;
sign to add a child Config Type. It is not necessary to select a Data Source for these SINGLE Config Types, the Data source will be inherited from the parent Config Type.
    a. OPP_PRODUCT_P: Product name
    b. OPP_PRICE_P: Product price
5. Save the Doc Config to server
6. Create PDF

Go to the Opportunity, make sure products are added.

Click the Create PDF button and review the PDF document.

CloudSense Document Generation would have repeated the numbered list and the Word paragraph, and replaced every Mergefield linked to a SINGLE Config Type.

**PARAGRAPH:**

1. GenWatt Diesel 1000kW: 100000.0 €
2. SLA: Bronze: 10000.0 €
3. Installation: Portable: 5000.0 €

**The TABLE_ROW Config Type**

Use this Config Type to repeat rows in a table. This Config Type is linked to a list Data Source.

&lt;page_number&gt;43&lt;/page_number&gt;

---


## Page 44

The configuration is the same as with PARAGRAPH. There is a parent Config Type to identify the row to multiply and the list of SINGLE Config Types to fill the Mergefields in the row. The SINGLE Config Types will also have no Data Source as it will be inherited from the parent.

*   Every row can again contain another TABLE, TABLE_ROW, or PARAGRAPH Config Type that has its own Data Source. With Nested Data Sources, you can even have sub-data within every row.
*   The SINGLE cannot be linked to another LIST Data Source but can be linked to a Single Data Source if you want static data in the row.

In the Word document, this will look as follows:

**TABLE_ROW:**

<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Quantity</th>
      <th>Sales Price</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>[[!OPP_PROD_TR!]]</td>
      <td>[[!OPP_QUANT_TR!]]</td>
      <td>[[!OPP_PRICE_TR!]]</td>
    </tr>
  </tbody>
</table>

The configuration of the parent TABLE_ROW and child SINGLES:

**Opportunity Line Item (TR)**

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TABLE_ROW</td>
      <td>OPP_PROD_TR</td>
      <td>Opportunity Line Item (DEMO)</td>
      <td></td>
    </tr>
  </tbody>
</table>

**OPP_PROD_TR**

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>OPP_PROD_TR</td>
      <td></td>
      <td>Product2.Name</td>
    </tr>
  </tbody>
</table>

**Criteria**
Add Criteria

**OPP_QUANT_TR**

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>OPP_QUANT_TR</td>
      <td></td>
      <td>Quantity</td>
    </tr>
  </tbody>
</table>

**Criteria**
Add Criteria

**OPP_PRICE_TR**

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>OPP PRICE TR</td>
      <td></td>
      <td>UnitPrice</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;44&lt;/page_number&gt;

---


## Page 45

Criteria
Add Criteria

Save changes by clicking 'Save to Server'. This will result in the following PDF fragment. The style is copied from the Word document:

**TABLE_ROW:**

<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Quantity</th>
      <th>Sales Price</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Product 1</td>
      <td>15.0</td>
      <td>10.0</td>
    </tr>
    <tr>
      <td>Product 1</td>
      <td>10.0</td>
      <td>33.0</td>
    </tr>
    <tr>
      <td>Product 2</td>
      <td>3.0</td>
      <td>22.0</td>
    </tr>
    <tr>
      <td>Product 4</td>
      <td>4.0</td>
      <td>44.0</td>
    </tr>
  </tbody>
</table>

**The TABLE Config Type**

The TABLE Config Type has multiple usages

1. Group a couple of Single Config Types that you want to show or hide depending on the criteria
2. Repeat the entire table for every record in the Data Source

In the example below, we will look at repeating the entire table for every record in the selected Data Source.

The configuration is identical to PARAGRAPH. There is a parent Config Type to identify the table to multiply, and a list of SINGLES to fill the Mergefields in the table. The SINGLES also have no Data Source, as it is inherited from the parent. In the Word document, this will look as follows:

**TABLE:**

<table>
  <tr>
    <td><u>Product info:</u></td>
  </tr>
  <tr>
    <td>Product: [[!OPP_PRODUCT_T!]]</td>
  </tr>
  <tr>
    <td>Price: [[!OPP_PRICE_T!]]</td>
  </tr>
  <tr>
    <td>Quantity: [[!OPP_QUANTITY_T!]]</td>
  </tr>
</table>

*If the table has no padding and no borders, it will be invisible in the document*

The configuration of the parent TABLE and child SINGLES:

**Opportunity Line Item (Table)**

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TABLE</td>
      <td>OPP_PRODUCT_T</td>
      <td>Opportunity Line Item (DEMO)</td>
      <td></td>
    </tr>
  </tbody>
</table>

OPP_PRODUCT_T

&lt;page_number&gt;45&lt;/page_number&gt;

---


## Page 46

<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OPP_PRODUCT_T</td>
    <td></td>
    <td>Product2.Name</td>
  </tr>
</table>

Criteria
Add Criteria

<table>
  <tr>
    <td colspan="4">OPP_PRICE_T</td>
  </tr>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OPP_PRICE_T</td>
    <td></td>
    <td>UnitPrice</td>
  </tr>
</table>

Criteria
Add Criteria

<table>
  <tr>
    <td colspan="4">OPP_QUANTITY_T</td>
  </tr>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OPP_QUANTITY_T</td>
    <td></td>
    <td>Quantity</td>
  </tr>
</table>

This will result in the following PDF fragment. The style is copied from the Word document:

**TABLE:**
**Product info:**
Product: GenWatt Diesel 1000kW
Price: 100000.0
Quantity: 1.0

**Product info:**
Product: SLA: Bronze
Price: 10000.0
Quantity: 2.0

**Product info:**
Product: Installation: Portable
Price: 5000.0
Quantity: 1.0

The TABLE_BLOCK_NON_EMPTY_LIST Config Type

&lt;page_number&gt;46&lt;/page_number&gt;

---


## Page 47

This is a special Config Type. In certain cases, you may want to show or hide an entire block in the Word document when there is no data in the Data Source selection (e.g. Opportunity has no products).

The configuration is identical to PARAGRAPH. There is a parent Config Type to identify the table to multiply and a list of SINGLES to fill the Mergefields in the table.

In the Word document, this will look as follows:

**TABLE_BLOCK_NON_EMPTY_LIST**

Hi, I only show when there are actually products in the list

Stage: [[!STAGE_NAME!]]

1. *If the table has no padding and no borders, it will be invisible in the document*
2. *This can also be done by doing a count on the records and adding criteria to the TABLE Config Type*

The configuration of the parent TABLE_BLOCK_NON_EMPTY_LIST and child SINGLES:

<table>
  <thead>
    <tr>
      <th colspan="5">Opportunity Block</th>
    </tr>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TABLE_BLOCK_NON_EMPTY_LIST</td>
      <td>STAGE_NAME</td>
      <td>Opportunity Line Item (DEMO)</td>
      <td></td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="5">STAGE_NAME</th>
    </tr>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>STAGE_NAME</td>
      <td>Opportunity (DEMO)</td>
      <td>StageName</td>
    </tr>
  </tbody>
</table>

Criteria
Add Criteria

This will result in the following PDF fragment (in this example, there are records). The style is copied from the Word document:

**TABLE_BLOCK_NON_EMPTY_LIST**

Hi, I only show when there are actually products in the list

Stage: Closed Won

**The TABLE_ROW_NON_EMPTY_LIST**

&lt;page_number&gt;47&lt;/page_number&gt;

---


## Page 48

You may want to show or hide a row of a table in the Word document when there is no data in the Data Source selection (e.g. Opportunity has no products).

The configuration is identical to the TABLE_ROW. There is a parent Config Type to identify the table row to multiply, and a list of SINGLES to fill the Merge fields in the table.

<table>
  <thead>
    <tr>
      <th colspan="4">Opportunity Line Items Row</th>
    </tr>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TABLE_ROW_NON_EMPTY_LIST</td>
      <td>ProductName</td>
      <td>Opp line items (DEMO ADV)</td>
      <td></td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th colspan="4">Product name</th>
    </tr>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>ProductName</td>
      <td></td>
      <td>Product2.Name</td>
    </tr>
  </tbody>
</table>

Criteria Rules
Add Criteria Rule

The table in the generated document won't contain rows if there are no products on an Opportunity object.

## The DOCUMENT Config Type

You can select the rendering moment for the Document Config type:

*   Build (pre-processed, at generate time, all the templates are already loaded)
*   Generation (no pre-processing, when the PDF is generated, the Template will be dynamically chosen)

Config Type

Name
Name

Type
DOCUMENT

Render moment (the moment, the template gets loaded into this document)
BUILD (pre-processed, at generate time, all the templates are already loaded (fastest option))
BUILD (pre-processed, at generate time, all the templates are already loaded (fastest option))
GENERATION time (no pre-processing, when the PDF is generated, the Template will be dynamically chosen)

Account (DEMO ADV)

MergeField
MergeField

Copy Mergefield:
[[!]]

☐ Double spacing: a paragraph with a line break will be added. (default)
☐ Single spacing: an empty paragraph will be added.

&lt;page_number&gt;48&lt;/page_number&gt;

---


## Page 49

For additional information and use case, please navigate to the following section of this document: Add a Document Config Type to the Main Document.

**The PICTURE Config Type**

Available additional options when creating Picture config type are:

*   None (scales to document placeholder width and height)
*   Scale ratio by the width of placeholder picture (width will be fixed)
*   Scale ratio by the height of placeholder picture (height will be fixed)

Cloudsense Document Generation passes on the mime-type (e.g. PNG, JPEG, ...) from SFDC to the backend. This drastically speeds up the time to parse images. If this is not present in SFDC it will treat the images as raw inputs causing a slightly longer processing time.

Dynamic images offer further information.

**The RICH-TEXT Config Type**

Use this Config Type for rich-text type fields.

*Note: Salesforce limitation: The maximum size of an image that can be uploaded in a rich text area field is 1 MB. You can upload only .gif, .jpg, and .png file types.*

**The TEXTAREA ConfigType**

The Textarea ConfigType is used for generating multiline formatted text from a field of type text.

<table>
  <tr>
    <td>Text Area (Long)</td>
  </tr>
  <tr>
    <td>-Banking</td>
  </tr>
  <tr>
    <td>-Communications</td>
  </tr>
  <tr>
    <td>-Retail</td>
  </tr>
</table>

The formatting of the text won't change during the generation of the document, lines will be generated exactly as they are defined in the text field on your SF org.

- Banking
- Communications
- Retail

*NOTE: Generating multiline text with a Single Config Type will add an extra space between the lines.*

**The LINK Config Type**

To generate hyperlinks in your documents, use the LINK Config Type. The Label and URL of the link can be entered manually.

They can also be dynamically generated from the data on your org by checking "With custom label" or "With custom URL" checkboxes and selecting desired fields. This Config Type can also be used in repeating paragraphs, tables, or table rows as a child Config Type.

The image below shows the setup for dynamically generated hyperlinks:

Config Type
&lt;page_number&gt;49&lt;/page_number&gt;

---


## Page 50

Name
Link to website

Type
LINK

Datasource
Account

☑ With custom label ?
Label field
Name

☑ With custom Url ?
URL field
Website

MergeField
LINK
Copy Mergefield: &lt;img&gt;Clipboard icon&lt;/img&gt;
[[!LINK!]]

OK Cancel


# The CONDITIONAL_SECTION Config Type

In certain scenarios, you may want to hide a part of your document (group of paragraphs, tables, singles, etc.) based on some predetermined condition. This can be achieved by using the CONDITIONAL_SECTION Config Type and adding criteria logic to it.

This Config Type must be a parent Config Type to all Config Types that need to be hidden. In the template, merge fields that need to be hidden must be wrapped with merge fields for CONDITIONAL_SECTION and a section break.

# The REGION ConfigType

The Region ConfigType is used for repeating a group of cells in an Excel template. It is used with the 'List of sObjects' type of Data Source. It must be defined in the template before the setup in the Document Generation:

&lt;img&gt;Screenshot of Microsoft Word ribbon showing FILE, HOME, INSERT, PAGE LAYOUT, FORMULAS, DATA, REVIEW, VIEW tabs. The Clipboard group under HOME is highlighted.&lt;/img&gt;

&lt;page_number&gt;50&lt;/page_number&gt;

---


## Page 51

2.

<table>
  <tr>
    <td>A</td>
    <td>B</td>
    <td>C</td>
  </tr>
  <tr>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>5</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>7</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>8</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>9</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>10</td>
    <td>Opportunities</td>
    <td></td>
  </tr>
  <tr>
    <td>11</td>
    <td>[[!OPP_NAME!]]</td>
    <td>[[!OPP_STAGE!]]</td>
  </tr>
  <tr>
    <td>12</td>
    <td></td>
    <td>[[!OPP_DATE!]]</td>
  </tr>
  <tr>
    <td>13</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>14</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>15</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>16</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>17</td>
    <td></td>
    <td></td>
  </tr>
</table>

1.

After the template is uploaded to the Main Excel Document DocConfig, all of the defined regions from the template will be uploaded to the DocConfig and therefore be visible in the Region name dropdown list.

Here is an example of a Region ConfigType setup in Document Generation:

Config Type

Name
Opportunity region

Type
REGION

Datasource
Opportunity(TEST)

Region name ?
Field formatting- formulae
Opp_format
Product_format
Sheet2
Opportunities_2
Sheet1
Opportunities
Opp_translate
Opp_translate
Custom tests
Custom
Opp
Products_sheet
Sheet3
Opportunities ren

&lt;page_number&gt;51&lt;/page_number&gt;

---


## Page 52

Opportunities_roy
Products

# The SHEET ConfigType

Sheet ConfigType is used for repeating sheets in the generated document. All of the template's sheets are visible in the DocConfig.

# The PICTURE_TO_URL ConfigType

If you want to link images to websites in your email templates you can use the PICTURE_TO_URL ConfigType. You need to create a 'Static values' DataSource with picture mergefields from the template and add a link to the website like this:

&lt;img&gt;Screenshot showing a Salesforce interface with "Data Source Pictures to URL" selected under "Related List Quick Links". Below that, under "General", fields are shown: "Data Source Name Pictures to URL", "Description", and "Customer Data Source Id 00D250000008yBE_a044J000005YZP5". Under "CS Creator Static Data", a table is displayed with one row: "NAME 1 CloudSense" and "VALUE https://www.cloudsense.com". Buttons "Add Row" and "Remove Row" are visible.&lt;/img&gt;

Make sure the 'Name' field of the DataSource matches the mergefield in the template.

&lt;img&gt;Screenshot showing a Microsoft Word interface with a picture of "CloudSense" inserted into a document. The "Picture Styles" gallery is open at the top, and the "Arrange" tab is active on the right. The "Selection Pane" is also open, showing "[!CloudSense!]".&lt;/img&gt;

&lt;page_number&gt;52&lt;/page_number&gt;

---


## Page 53

For more information about Static values, Data Sources go to Static values DataSource.

**Add Config Type**

1. click the Add Config Type button on the navigation page
2. Select SINGLE as Type
3. Fill in the data

Config Type

Name
Opportunity Owner

Type
SINGLE

Datasource
Opportunity (DEMO)

DataSourceField
Owner.Name

MergeField
OPP_OWNER

Copy Mergefield: &lt;img&gt;Clipboard icon&lt;/img&gt;
[OPP_OWNER]

☐ Translate
☐ Strip tags (might be you input contains HTML tags or enters and you do not want these to show)

OK Cancel

You can quickly copy the Mergefield to the clipboard by clicking the small icon next to the "Copy Mergefield" title.

1. Save the Doc Config so CloudSense Document Generation can apply the changes by clicking the Save to server button:

Main menu Save to server Test Conversion ☐ Enable logging on server ☐ Allow Migration

The See details button will show a pop-up window with Info, Warning and Error messages:

Main menu Save to server Test Conversion ☐ Enable logging on server ☐ Allow Migration

&lt;img&gt;Screenshot showing a pop-up window titled "Messages" with sections labeled "INFO", "All is OK!", and "WARNING". The INFO section shows "INFO" and "All is OK!". The WARNING section shows "WARNING". The background of the pop-up is white.&lt;/img&gt;

&lt;page_number&gt;53&lt;/page_number&gt;

---


## Page 54

Opportunity (DEMO)
Opportunity Line Item (DEMO)
Account (DEMO ADV)

Config Types
Add ConfigType
Quick find
Opportunity Owner

DEV2
Unique na
2b1c914
Document
Main
ERROR
Cancel

▶ Doc Config MetaData
▼ Doc Config Documents
Default Document 1 0 See details
Choose file 3-OPP_Owner test.docx
Default Alternative Name
DemoDoc

Set up a Create PDF button for Salesforce classic

Add a new custom button to the object, which is the source for the data to be merged into the document. In our case, we are working with Opportunity, so we will create a new custom button on the Opportunity object.

Edit Opportunity Custom Button or Link
Create PDF

Custom Button or Link Edit
Save Quick Save Preview Cancel

Label Create PDF
Name Create_PDF_Classic i
Description
Display Type
☐ Detail Page Link View example
☑ Detail Page Button View example
☐ List Button View example
Behavior Execute JavaScript
View Behavior Options
Content Source OnClick JavaScript ▼
JavaScript custom buttons may reduce application security and block compatibility with Lightning Experience. We advi
See Lightning Alternatives to JavaScript Buttons.

Select Field Type
Opportunity
Insert Field
-- Insert Merge Field -- Insert Operator
Functions
-- All Function Categories -- ▼
ABS
ADDMONTHS
AND
BEGINS
BLANKVALUE
CASE
Insert Selected Function

```javascript
{ !REQUIRESCRIPT("/soap/ajax/38.0/connection.js") }
{ !REQUIRESCRIPT("/soap/ajax/38.0/apex.js") }

try {
    var documentId = sforce.apex.execute("csdg.ConvertController", "convertToPdf",
        {docConfigId:"a0p1t00000025Nmg", objectId:{!Opportunity.Id}});
    window.open('../servlet/servlet.FileDownload?file='+documentId[0]);
}
catch(e) {alert("An error occured while creating the document!\n" + e.faultstring);}
```

You may want to copy the code below to your button

```javascript
{ !REQUIRESCRIPT(/soap/ajax/38.0/connection.js) }
{ !REQUIRESCRIPT(/soap/ajax/38.0/apex.js) }
try {
    var documentId = sforce.apex.execute(csdg.ConvertController,
    convertToPdf,
    {docConfigId:<docConfig id>,objectId:{!Opportunity.Id}});
    window.open('../servlet/servlet.FileDownload?file='+documentId[0]);
}
```

&lt;page_number&gt;54&lt;/page_number&gt;

---


## Page 55

javascript
} catch(e) {
  alert(An error occured while creating the document!\n + e.
faultstring);
}
```

In the button logic, change `<docConfig id>` to the Id of the DocConfig you have just created.

Navigate to an opportunity and edit the page layout and add this Create PDF button. Clicking the Create PDF will now create the PDF document with the data merged from the opportunity.

*If the window does not open, it is possible that your browser is blocking it. Make sure popups are allowed.*

*CloudSense Document Generation does not store data or PDFs after conversion. The Doc Configs can also not be shared between customers. If you keep your secret keys secret, your Word template documents are visible only to you.*

The generated PDF document will be:

&lt;img&gt;Salesforce Platinum ISV Partner logo&lt;/img&gt;

# CloudSense

&lt;watermark&gt;Product Name&lt;/watermark&gt;

Your Contact Person: Joe Blog

---

Commercial in Confidence
For authorised recipients only

&lt;page_number&gt;55&lt;/page_number&gt;

---


## Page 56

Note: the [[:OPP_OWNER!]] field from the document template is replaced by the opportunity owner's name.

## Set up Create PDF action for Salesforce Lightning

CloudSense Document Generation can be integrated with a Lightning page using Lightning component actions. Please follow the steps below for creating a lightning component action:

1.  **Create a Lightning Component**
    a. Go to Developer Console > New > Lightning Component
    b. Name: LC_ConvertToPDF
    c. Component Configuration: Lightning Quick Action
2.  **Add the following code to the Lightning component:**

```html
<aura:component implements="force:lightningQuickActionWithoutHeader,
force:hasRecordId controller=DemoConvertController access=global">
<aura:handler name="init" value="{!this}" action="{!c.init}"/>
<aura:attribute name="documentId" type="String" access="private"/>
<aura:attribute name="recordId" type="Id"/>
<aura:attribute name="docConfigId" type="String"/>

<lightning:spinner variant="brand" size="large" aura:id="mySpinner"/>
<iframe src="{!!'/servlet/servlet.FileDownload?file=' + v.documentId}" width="600" height="700"></iframe>
</aura:component>
```

1.  **Add the following code to the Lightning Controller:**

```javascript
({
    init : function(component, event, helper) {
        var spinner = component.find('mySpinner');
        var action = component.get(c.convertToPdfLightning);
        action.setParams({objectId: component.get(v.recordId), docConfigId: '<docConfigID>'});
        action.setCallback(this, function(response) {
            var state = response.getState();
            if(component.isValid() && state == SUCCESS) {
                component.set(v.documentId, response.getReturnValue());
            } else {
                console.log('There was a problem and the state is: ' + state);
            }
            $A.util.toggleClass(spinner, 'slds-hide');
            $A.get('e.force:refreshView').fire();
        });
    }
});

---


## Page 57

apex
}
$A.enqueueAction(action);
}
```

1. Create an APEX controller class DemoConvertController, as referred to in the component above.
    a. Go to Developer Console > New > Apex Class
    b. New Apex class name: DemoConvertController
    c. Copy the following code into the class:

```apex
global class DemoConvertController {

    webService static String convertToPdf(Id docConfigId, Id objectId) {
        Map<String, Object> inputMap = new Map<String, Object>();
        inputMap.put('recordId', objectId);
        csdg.DocGenerationWrapper result;
        if (docConfigId != null) {
            result = csdg.DocumentDataHandler.generate(docConfigId, objectId, inputMap);
        } else {
            result = new csdg.DocGenerationWrapper();
        }
        return result.attachmentId;
        //return null;
    }

    @AuraEnabled
    global static String convertToPdfLightning(Id docConfigId, Id objectId) {
        return convertToPdf(docConfigId, objectId);
    }
}
```

1. Add the Lightning Component to Opportunities quick action
    a. Go to Setup
    b. Search for Object Manager in the Quick Find box
    c. Click on Opportunity > Buttons, Link and Actions
    d. Click New Action > Create a new action selecting Action Type as 'Lightning Component', as shown below:

&lt;img&gt;Screenshot showing Salesforce Setup > Object Manager with "Opportunity" selected. The "Opportunity Actions" section shows "New Action" highlighted under "Details".&lt;/img&gt;

&lt;page_number&gt;57&lt;/page_number&gt;

---


## Page 58

<header>Fields & Relationships</header>

- Page Layouts  
- Lightning Record Pages  
- Buttons, Links, and Actions  
- Compact Layouts  
- Field Sets  
- Object Limits  
- Record Types  
- Related Lookup Filters  
- Search Layouts  
- Triggers  
- Validation Rules  

&lt;img&gt;Screenshot showing the "Enter Action Information" page within Salesforce's Setup interface. The form includes fields such as Object Name (Opportunity), Action Type (Lightning Component), Lightning Component (c:LC_ConvertToPDF), Height (800px), Standard Label Type (--None--), Label (Create PDF), Name (Create_PDF), Description (empty field), and Icon (lightning bolt icon with "Change Icon" link). Two buttons, Save and Cancel, are visible at the top right and bottom right of the form.&lt;/img&gt;

1. Create PDF:  
   a. After creating the new action, go to Setup > Object Manager > Opportunity > Page Layouts > Opportunity Layout  
   b. Add the Create PDF action to the page.

Note: Actions in this section are predefined by Salesforce. You can override the predefined actions to set a customized list of actions on Lightning Experience and mobile app pages that use this layout. If you customize the actions in the Quick Actions in the Salesforce Classic Publisher section, and have saved the layout, then this section inherits that set of actions by default when you click to override.

**Salesforce Mobile and Lightning Experience Actions**

Actions in this section are predefined by Salesforce. You can override the predefined actions to set a customized list of actions on Lightning Experience and mobile app pages that use this layout. If you customize the actions in the Quick Actions in the Salesforce Classic Publisher section, and have saved the layout, then this section inherits that set of actions by default when you click to override.

Now you should be able to create PDFs from Opportunities on Salesforce Lightning.

**Set up Lightning Component for document generation**

The package also contains a managed Lightning Component for document generation. Add the component to the page for generating documents.

&lt;page_number&gt;58&lt;/page_number&gt;

---


## Page 59

Setup:

1. Navigate to the page of the object you want to configure (i.e. Opportunity)
2. Click the Setup wheel
3. Click Edit Page
4. On the left side of the screen, under Custom-Managed section, select CloudSense Document Generation DocConfigs(csdg) and drag it to the page
5. Click Save

&lt;img&gt;Screenshot of Salesforce Lightning App Builder with Opportunity Record Page setup.&lt;/img&gt;

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Doc Configs to retrieve</td>
      <td>Comma separated list of Id's of the docConfigs you want to show</td>
    </tr>
    <tr>
      <td>Locale Required</td>
      <td>In case you have formatters, Locale is required</td>
    </tr>
    <tr>
      <td>API name of the field to use as locale</td>
      <td>API name of the field to use as Locale. If you do not want the user to fill it manually and there is a field that has the information, indicate this field is to be used</td>
    </tr>
    <tr>
      <td>Alternatives enabled</td>
      <td>If you have licenses for Alternatives, the alternative name is required</td>
    </tr>
    <tr>
      <td>API name of the field to use as Alternative</td>
      <td>API name of the field to use as Alternative. If you do not want the user to fill it manually and there is a field that has the information, indicate this field is to be used</td>
    </tr>
    <tr>
      <td>Profiles who can generate PDF's</td>
      <td>List of profile names that have the PDF button enabled. Leave empty to allow access for everyone. The list has to be comma separated</td>
    </tr>
    <tr>
      <td>Profiles who can generate Word</td>
      <td>List of profile names that have the DOCX button enabled. Leave empty to allow access for everyone. The list hats to be comma separated</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;59&lt;/page_number&gt;

---


## Page 60

<table>
  <tr>
    <td>Profiles who can generate Excel</td>
    <td>List of profile names that have the XSLX button enabled. Leave empty to allow access for everyone. The list hats to be comma separated</td>
  </tr>
  <tr>
    <td>Auto download enabled</td>
    <td>Download the generated document for quick opening</td>
  </tr>
  <tr>
    <td>Show Preview in modal enabled</td>
    <td>Preview the generated document for quick validation</td>
  </tr>
  <tr>
    <td>Pack Id</td>
    <td>Pack to show on screen</td>
  </tr>
  <tr>
    <td>Name of the pack</td>
    <td>Pack name</td>
  </tr>
  <tr>
    <td>'MERGE', empty or 'NONE'</td>
    <td>Action to perform on any PDF in the pack</td>
  </tr>
  <tr>
    <td>Allow File Upload</td>
    <td>Check to enable File upload</td>
  </tr>
</table>

Populate the 'DocConfigs to retrieve' field with a comma separated list of Id's of the docConfigs you want to show.
Save and Activate the CS Document Generation DocConfig lightning component.

&lt;img&gt;Screenshot of Lightning App Builder showing Opportunity Record Page configuration with Lightning Components panel on the left and Page Configuration section on the right.&lt;/img&gt;

Doc Configs and their action buttons will be visible on the CS Document Generation DocConfig lightning component:

&lt;img&gt;Screenshot of Lightning App Builder showing Opportunity Record Page configuration with Lightning Components panel on the left and Page Configuration section on the right.&lt;/img&gt;

&lt;page_number&gt;60&lt;/page_number&gt;

---


## Page 61

&lt;img&gt;Screenshot showing Salesforce interface elements on the left (Related List - Single, Related List Quick Links, Related Lists, Related Record, Report Chart, Rich Text, Tabs, Topics, Trending Topics, Visualforce) and the middle (Recap your call... Add button, Filters: All time • All activities • All types dropdown, Refresh Expand All link, Next Steps section with "No next steps. To get things moving, add a task or set up a meeting.", Past Activities list with tasks like Confirm Delivery Date, Orchestrator Test, Call customer, and timestamps), and the right side (DOCONFIG NAME column with dummy dc, Opp Line Items - excel, Creator Document Selection section with Locale, Alternative Name fields, SEND EMAIL OPP section with Send email - acc: Static PDF #1, Static PDF #2, EMAIL button, DYNAMIC FILES section with Demo Upload, Product Baskets (1) section with New Basket button).&lt;/img&gt;

Note: In addition to generating documents, this component also supports Alternatives for multi-language support and Packs.

# Build DOCX (WORD) documents

## Set up a Create DOCX button for Salesforce Classic

The CloudSense Document Generation enables creating Word documents with a DOCX extension instead of PDFs. The same configuration (and customization) options can be used.

Create a new button that uses the same Doc config as the PDF button but generates the Word document.

On Opportunity, create a new button as shown below:

Edit Opportunity Custom Button or Link
Create DOCX

&lt;img&gt;Screenshot of the "Custom Button or Link Edit" form for creating a custom button.
The form has sections:
- Label: Create DOCX
- Name: Create_DOCX_Classic
- Description: (empty)
- Display Type: Detail Page Button View example
- Behavior: Execute JavaScript
- Content Source: OnClick JavaScript
  Below this, a warning message reads: "JavaScript custom buttons may reduce application security and block compatibility with Lightning Experience. We advise See Lightning Alternatives to JavaScript Buttons."
- Select Field Type: Opportunity
- Insert Field: -- Insert Merge Field --
- Insert Operator: -- All Function Categories --
  Functions listed include ABS, ADDMONTHS, AND, BEGINS, BLANKVALUE, CASE.
- A JavaScript code snippet is visible under the Content Source field.&lt;/img&gt;

&lt;page_number&gt;61&lt;/page_number&gt;

---


## Page 62

javascript
{ !REQUIRESCRIPT('/soap/ajax/38.0/connection.js') }
{ !REQUIRESCRIPT('/soap/ajax/38.0/apex.js') }

try {
    var documentId = sforce.apex.execute(csdg.ConvertController,
    convertToDocx,
    {docConfigId: <<docConfig id>>, objectId:{!Opportunity.Id}});
    
    window.open('../servlet/servlet.FileDownload?file=' + documentId[0]);
} catch (e) {
    alert(An error occured while creating the document!\n + e.faultstring);
}
```

In the above code, change the selected part `<<docConfig id>>` to the Id of the DocConfig you have just created. Add the button to the Opportunity Page Layout. Go to an Opportunity:

&lt;img&gt;Screenshot of Salesforce Opportunity page showing "GenePoint Lab Generators" opportunity with fields like Opportunity Owner, Opportunity Name, Account Name, Type, Lead Source, Order Number, Current Generator(s), Tracking Number, Created By, Description, Custom Links, Amount €125,000.00, Expected Revenue €75,000.00, Close Date 10/05/2017, Next Step, Stage Id. Decision Makers, Probability (%), Primary Campaign Source, Main Competitor(s), Delivery/Installation Status Yet to begin, Last Modified By.&lt;/img&gt;

Click the Create DOCX button that you have added to the Page Layout earlier. The Word document will be downloaded.

## Mergefield replace actions

When creating Config Types of types: Paragraph, Table, Table Row and Table Block Non Empty List, you need a Mergefield in the document to identify them. In some cases, it is possible that you do not want it or can replace the Mergefield with a Single Config Type. For example, if you want to show or hide a table or paragraph in which no Mergefields need to be replaced. There are 3 actions to choose from:

1. NONE: take no action on the Mergefield. If you have no SINGLE Config Type to replace the Mergefield with a text, it will remain as is (with [ [ ! !mergefield! ] ]) in your document.
2. CONTAINING PARAGRAPH: Take an action, remove the entire paragraph in which the Mergefield is contained. If the paragraph only contains the Mergefield ([ [ ! !mergefield! ] ]), this is the best option. Also, when there is a new line that you want removed, it is removed together with the paragraph
3. MERGEFIELD ONLY: Take an action, remove the Mergefield ([ [ ! !mergefield! ] ]) but not the rest of the paragraph. This is useful when the paragraph contains texts that you want to keep.

*When your Config Type is of type PARAGRAPH, do not select the action CONTAINING PARAGRAPH as it will remove your paragraph completely. CloudSense Document Generation will show a warning when you do so.*

&lt;page_number&gt;62&lt;/page_number&gt;

---


## Page 63

See the example below. We will see how this behaves for:

1.  Paragraphs
2.  Tables
3.  Other Config Types that behave in a similar manner.

The image shows a Word view with the Paragraph endings enabled. This helps when creating documents for CloudSense Document Generation. You can enable it with this icon in Word:
&lt;img&gt;Word icon for paragraph endings&lt;/img&gt;

**MERGEFIELD REPLACE ACTIONS**
**1° PARAGRAPHS**
[[!TEST_PARAGRAPH_NONE!]] You should see this and the Mergefield
[[!TEST_PARAGRAPH_MERGE_FIELD_ONLY!]] You should see this but not the Mergefield

**2° TABLES**
[[!TEST_TABLE_NONE!]] You should see this and the Mergefield
HERE GOES YOUR CONTENT

[[!TEST_TABLE_CONTAINING_PARAGRAPH!]] You will not see this! You should see this and not the paragraph with the text above. Notice that the entire line is gone, removing the paragraph, removes the line, it does leave an empty line in your document.
HERE GOES YOUR CONTENT

[[!TEST_TABLE_MERGE_FIELD_ONLY!]]You should see this but not the Mergefield
HERE GOES YOUR CONTENT

**Date & DateTime field formatting**

CloudSense Document Generation allows the formatting of Date & DateTime fields. The formatting can depend on the locale, or a combination of language and country. Formats supported:

**Date:**

1.  SHORT (11/3/17)
2.  MEDIUM (Nov 3, 2017)
3.  LONG (November 3, 2017)
4.  FULL (Friday, November 3, 2017)

Input data must be correct and follow ISO standards; here is an example:

*   Date: 2017-11-04

**DateTime:**

1.  SHORT (11/3/17 2:48 PM)

&lt;page_number&gt;63&lt;/page_number&gt;

---


## Page 64

2. MEDIUM (Nov 3, 2017 2:48:34 PM)
3. LONG (November 3, 2017 2:48:34 PM Z)
4. FULL (Friday, November 3, 2017 2:48:34 PM Z)

Input data must be correct and follow ISO standards; here is an example:

*   DateTime: 2017-11-04T19:18:25.932Z

When the input data cannot be transformed into a valid date, the formatting will be skipped and the text of the input data will be printed in the resulting document.

The section to replace in the demo document:

**Date:** [[!CLOSE_DATE!]]
**Date & Time:** [[!CREATED_DATE_TIME!]]

Update the SOQL of the Data Source by adding 2 extra fields (when working in Lightning, you can also use the SOQL Builder):

1.  CloseDate
2.  CreatedDate

SELECT Id, Name, Account.Name, Amount, Owner.Name, StageName, CloseDate, CreatedDate FROM Opportunity WHERE Id = :recordId

Open the CloudSense Document Generation UI and refresh the Data Source (Edit > Reload from SFDC). When using the SOQL builder, the field types will be automatically filled:

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
</tr>
</thead>
<tbody>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; Account.Name</td>
<td>TEXT</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; Id</td>
<td>TEXT</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; Name</td>
<td>TEXT</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; Amount</td>
<td>NUMBER</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; Owner.Name</td>
<td>TEXT</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; StageName</td>
<td>TEXT</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; CloseDate</td>
<td>DATE</td>
</tr>
<tr>
<td>&lt;img&gt;x icon&lt;/img&gt; CreatedDate</td>
<td>DATE_TIME</td>
</tr>
</tbody>
</table>

OK Cancel

&lt;page_number&gt;64&lt;/page_number&gt;

---


## Page 65

Add 2 new Config Types:

1. Close Date using the [[!CLOSE_DATE!]] mergefield
2. Created Date using the [[!CREATED_DATE_TIME!]]

Generate the document; the formatted fields should look like this:

Date: Saturday, November 4, 2017
Date & Time: Nov 4, 2017 7:18:25 PM

Format date based on a Locale

The locale information can be provided via the JavaScript code used for Create PDF button. Please see blow:

*   Salesforce classic – Create PDF button JS

```javascript
{ !REQUIRESCRIPT('/soap/ajax/38.0/connection.js') }
{ !REQUIRESCRIPT('/soap/ajax/38.0/apex.js') }

try {
    var documentId = sforce.apex.execute(csdg.ConvertController,
        convertToPDF,
        {docConfigId: <<docConfig id>>, objectId: {!Opportunity.Id}}, locale: en_US);

    window.open('../servlet/servlet.FileDownload?file=' + documentId[0]);
} catch(e) {
    alert('An error occured while creating the document!\n' + e.faultstring);
}
```

*   Salesforce Lightning – change lightning component controller

```javascript
({
    init : function(component, event, helper) {
        var spinner = component.find(mySpinner);
        var action = component.get(c.convertToPdfLightning);
        action.setParams({objectId: component.get(v.recordId),
            docConfigId: <<docConfigID>>, locale:en_US});
        action.setCallback(this, function(response) {
            var state = response.getState();
            if(component.isValid() && state == SUCCESS) {
                component.set(v.documentId, response.getReturnValue());
            } else {
                console.log('There was a problem and the state is: ' + state);
            }
        });
    }
})

---


## Page 66

javascript
$A.util.toggleClass(spinner, slds-hide);
$A.get('e.force:refreshView').fire();
});

$A.enqueueAction(action);
}
}
```

# Alternatives - Document selection by Criteria

Alternatives can be used if you need multiple document versions to bind the same data and configuration. Use cases:

*   Multi-language
*   Multi-branding
*   Customer segmentation
*   A/B testing, etc.

**Note:** Alternatives is an add-on feature. If you do not have it enabled or you need more alternative documents per DocConfig, contact your CloudSense account manager.

Cloudsense Document Generation supports DOCX, XLSX and PDF as alternatives at this time.

In this example, you have to download the 2 documents on the website. The links are next to the Alternatives bullet. You will see that these documents are almost identical but the 1st is in English and the other one in French. See snippets from the documents below:

<table>
  <tr>
    <td>Hi, this is the English Alternative</td>
    <td>Salut, c'est l'alternative Française</td>
  </tr>
  <tr>
    <td>Date: [[!CloseDate!]]</td>
    <td>La date: [[!CloseDate!]]</td>
  </tr>
  <tr>
    <td>Date Time: [[!LastModifiedDate!]]</td>
    <td>Date et heure: [[!LastModifiedDate!]]</td>
  </tr>
</table>

1. Create the new docConfig in Salesforce.com:
    *   Required fields:
        *   Name: Alternatives (DEMO)
        *   Delivery Option: choose your preferred method
2. Open the CloudSense Document Generation UI and add the documents:
    *   Default document alternative:
        *   Upload: CloudSenseDocumentGenerationDemoAlternative_EN.docx
        *   Name: English
    *   **Note:** When none or a wrong Alternative name is supplied during the conversion request, the default document will be used.
    *   Document alternative 1:
        *   Upload: CloudSenseDocumentGenerationDemoAlternative_EN.docx
        *   Name: English

Default Document &lt;img&gt;Green square with number 0&lt;/img&gt; &lt;img&gt;Yellow square with number 0&lt;/img&gt; &lt;img&gt;Red square with number 0&lt;/img&gt;

&lt;page_number&gt;66&lt;/page_number&gt;

---


## Page 67

Choose File no file selected

**Default Alternative Name**

Default Alternative Name

Alternative Document: 0 0 0 &lt;img&gt;Red X icon&lt;/img&gt;

Choose File no file selected

**Default Alternative Name**

Alternative Name

1. Add the Data Source:

**DataSource** &lt;img&gt;Reload from SFDC button&lt;/img&gt; &lt;img&gt;X icon&lt;/img&gt;

**Name**
Opportunity (DEMO)

**Unique identifier**
00D0Y000001i1a1_a030Y00000HS4f1

**Type**
Single

**Fields**
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

**Add field**

**Name**
Account.Name

**Type**
TEXT

1. Add the Config Type as shown in the picture:
* Opportunity Owner
* Close Date
* Last Modified DateTime

**Note:** When you use Alternatives and TEMPLATES, the template can also have the Alternative name. When no TEMPLATE is found with that Alternative name, the default Alternative TEMPLATE will be used.

&lt;page_number&gt;67&lt;/page_number&gt;

---


## Page 68

# Opportunity Owner

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>OPP_OWNER</td>
      <td>Opportunity (DEMO)</td>
      <td>Owner.Name</td>
    </tr>
  </tbody>
</table>

## Criteria
[Add Criteria]

# Close Date

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>CloseDate</td>
      <td>Opportunity (DEMO)</td>
      <td>CloseDate</td>
    </tr>
  </tbody>
</table>

## Criteria
[Add Criteria]

# Last Modified DateTime

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>LastModifiedDate</td>
      <td>Opportunity (DEMO)</td>
      <td>CreatedDate</td>
    </tr>
  </tbody>
</table>

## Criteria
[Add Criteria]

1. Generate the PDF. The Lightning component was used to enable this.

<table>
  <thead>
    <tr>
      <th>Creator Document Selection</th>
      <th>Creator Document Selection</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Locale<br>
        en_US<br>
        Alternative<br>
        English<br><br>
        DOCONFIG NAME<br>
        Opportunity (Demo)<br>
        <button>PDF</button> <button>DOCX</button><br><br>
        Alternatives (Demo)<br>
        <button>PDF</button> <button>DOCX</button>
      </td>
      <td>
        Locale<br>
        fr_BE<br>
        Alternative<br>
        French<br><br>
        DOCONFIG NAME<br>
        Opportunity (Demo)<br>
        <button>PDF</button> <button>DOCX</button><br><br>
        Alternatives (Demo)<br>
        <button>PDF</button> <button>DOCX</button>
      </td>
    </tr>
  </tbody>
</table>

Hi, this is the English Alternative

Date: Monday, May 22, 2017
DateTime: May 14, 2017 7:37:05 PM

Salut, c'est l'alternative Française

La date: lundi 22 mai 2017
Date et heure: 14-mai-2017 19:37:05

Note: If Lightning is not enabled, you can use a button to generate the document. Here is an example that uses attachments:

```javascript
{!REQUIRESCRIPT('/soap/ajax/38.0/connection.js')}
{!REQUIRESCRIPT('/soap/ajax/38.0/apex.js')}

try {
```

&lt;page_number&gt;68&lt;/page_number&gt;

---


## Page 69

javascript
var data = new sforce.Xml(csdg.ConvertDataModel);
data.docConfigId = a000Y00000SsFOr;
data.objectId= {!Account.Id};
data.targetType= PDF;
data.alternativeName= Test3;
data.locale= nl_BE;
data.country= ;
data.language= ;

var documentId = sforce.apex.execute(csdg.ConvertController,
convert,>{data:data});

window.open('../servlet/servlet.FileDownload?
file='+documentId[0]);
} catch (e) {
alert(e.faultstring);
}
```

# Picklist Translation Data Source

In case you use Alternatives for multi-language purposes, you might want to translate picklists in the language of the customer as well. Translate the Picklist item: Stage from Opportunity. This can be done via the Translation Workbench.

1. Make the required translations in the translation workbench (all non-translated values will remain in English)

Translation Workbench
Translate

To get started in the Translation Workbench:
1. Select a language (if you're a translator for more than one language).
2. Select a setup component.
3. If necessary, select an object and aspect. For example, a workflow task has an object (Account, Contact, etc.) and aspect (Subject or Comment) to filter for translatable terms.
4. Double click in the translation column to enter new values. You can tab to jump to the next row.

<table>
  <tr>
    <td>Select the filter criteria:</td>
  </tr>
  <tr>
    <td>Language</td>
    <td>French</td>
  </tr>
  <tr>
    <td>Setup Component</td>
    <td>Picklist Value</td>
  </tr>
  <tr>
    <td>Object</td>
    <td>Opportunity</td>
  </tr>
  <tr>
    <td>Show Inactive Values</td>
    <td>☐</td>
  </tr>
</table>

<table>
  <thead>
    <tr>
      <th>Master Picklist Value Label</th>
      <th>Picklist Value Label Translation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Forecast Category</td>
      <td>Fermé Perdu</td>
    </tr>
    <tr>
      <td>Lead Source</td>
      <td>Fermé Gagné</td>
    </tr>
    <tr>
      <td>Opportunity Contact Role</td>
      <td>Décideurs</td>
    </tr>
    <tr>
      <td>Stage</td>
      <td>Analyse des besoins</td>
    </tr>
    <tr>
      <td>Closed Lost</td>
      <td>Négociation / Révision</td>
    </tr>
    <tr>
      <td>Closed Won</td>
      <td>Analyse de perception</td>
    </tr>
    <tr>
      <td>Id. Decision Makers</td>
      <td>Proposition/Devis</td>
    </tr>
    <tr>
      <td>Needs Analysis</td>
      <td>Prospection</td>
    </tr>
    <tr>
      <td>Negotiation/Review</td>
      <td>Qualification</td>
    </tr>
    <tr>
      <td>Perception Analysis</td>
      <td>Propositions de valeur</td>
    </tr>
    <tr>
      <td>Proposal/Price Quote</td>
      <td></td>
    </tr>
    <tr>
      <td>Prospecting</td>
      <td></td>
    </tr>
    <tr>
      <td>Qualification</td>
      <td></td>
    </tr>
    <tr>
      <td>Value Proposition</td>
      <td></td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;69&lt;/page_number&gt;

---


## Page 70

1. Create a Data Source of type PICKLIST TRANSLATION.
    a. There are 2 main fields to consider: Translation Object: sObject the picklist value belongs to
    b. Translation Picklist: Picklist field

New Data Source: PICKLIST TRANSLATION

*   **Data Source Name**
    Opportunity Stage - Picklist Translation
*   **Record Type**
    PICKLIST TRANSLATION
*   **Description**
    (empty)
*   **Translation Object**
    Opportunity
*   **Translation Picklist**
    Stage
*   **Owner**
    (empty)

Cancel Save & New Save

Note: You have to indicate the language. In this example, this is done in the controller (ConvertComponentController.cls) behind the Lightning component (see Alternatives on how to set in the Classic Button).

1. Add the Data Source to your Doc Config. Dummy field needs to be added to the Data Source because Data Sources without fields cannot be saved.

DataSource Reload from SFDC

**Name**
Opportunity Stage - Picklist Translation

**Unique identifier**
00D1t000000FDZW_a0n1t000000IDZ6

**Type**
Single

**Fields**
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

Add field

**Name**
Dummy

**Type**
TEXT

&lt;page_number&gt;70&lt;/page_number&gt;

---


## Page 71

1. Create the Stage Config Type:
    a. Select SINGLE Config Type
    b. Check the Translate checkbox
    c. Select the translation Data Source

Config Type
Name
Stage
Type
SINGLE
Datasource
Opportunity (DEMO ADV)
DataSourceField
StageName
MergeField
StageNameTranslation
Copy Mergefield: &lt;img&gt;file icon&lt;/img&gt;
[[!StageNameTranslation!]]
Translate
Translation Datasource
Opportunity Stage - Picklist Translation
☐ Strip tags (might be you input contains HTML tags or enters and you do not want these to show)

OK Cancel


1. Generate the PDF

**Static values Data Source**

There are times where constant (same) values are required at various places in the document and may be in different documents as well. As these values are constants these may not available in any Salesforce object.

To add the CS Document Generation Static Data Lightning component, navigate to Data Sources > click the Setup wheel > Edit page.

&lt;img&gt;Star icon with dropdown arrow&lt;/img&gt; &lt;img&gt;Plus icon&lt;/img&gt; &lt;img&gt;Question mark icon&lt;/img&gt; &lt;img&gt;Gear icon&lt;/img&gt; &lt;img&gt;Bell icon&lt;/img&gt;

&lt;page_number&gt;71&lt;/page_number&gt;

---


## Page 72

&lt;img&gt;Screenshot showing Salesforce Setup menu with options like Setup for current app, Service Setup, Developer Console, Edit Page, Edit Object.&lt;/img&gt;

In the Lightning App Builder, you add the 'LC_staticValuesComponent' Lightning component with the drag and drop mouse action. Confirm with Save. Create a new Data source with record type Static Values:

Click Next and fill in the Data Source name.

New Data Source: STATIC VALUES

General

*   **Data Source Name**
    Demo - Static Values
*   **Record Type**
    STATIC VALUES

Description

Confirm with Save.

&lt;img&gt;Screenshot showing CloudSense Creator interface with Data Sources tab selected, showing "Demo - Static Values" data source. Related List Quick Links show "DocConfig Datasources (0)". General section shows Data Source Name "Demo - Static Values" and Record Type "STATIC VALUES". Buttons visible are Cancel, Save & New, Save.&lt;/img&gt;

&lt;page_number&gt;72&lt;/page_number&gt;

---


## Page 73

Customer Data Source Id
00D4J000000En1K_a044J000001rUMk

CS Creator Static Data
Add Row

<table>
  <thead>
    <tr>
      <th>NAME</th>
      <th>VALUE</th>
      <th>VIEW</th>
    </tr>
  </thead>
  <tbody>
    <!-- No data rows visible in the provided image -->
  </tbody>
</table>

Now you can add static data in the CS Document Generation Static Data Lightning component:

1. Click the Add Row button
2. Edit field and populate fields (Name and value)
3. Save changes

CS Creator Static Data
Add Row

<table>
  <thead>
    <tr>
      <th>NAME</th>
      <th>VALUE</th>
      <th>VIEW</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1 CompanyName</td>
      <td>CloudSense</td>
      <td>Remove Row</td>
    </tr>
    <tr>
      <td>2 CompanyWebSite</td>
      <td>www.cloudsense.com</td>
      <td>Remove Row</td>
    </tr>
  </tbody>
</table>

Navigate to the CS Document Generation Configuration UI and Add the Data Source:

DataSource &lt;img&gt;Reload from SFDC button&lt;/img&gt;

Name
Demo - Static Values

Unique identifier
00D4J000000En1K_a044J000001rUMk

Type

&lt;page_number&gt;73&lt;/page_number&gt;

---


## Page 74

Note: For now, we need to create fields manually (Roadmap, known issue).

Click the Add field button and add 2 fields (as we added 2 Static data records in our example, Company name and Company web site).

DataSource &lt;img&gt;Reload from SFDC&lt;/img&gt;

Name
Demo - Static Values

Unique identifier
00D4J000000En1K_a044J000001rUMk

Type
Single

Fields
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

Add field

Name
Company Name
Company Web Site

Type
TEXT
TEXT

OK Cancel

Click the 'Add Config Type' button and when a Static DataSource is selected, you will have Static value fields that we created offered:

Config Type

Name
Name

Type
SINGLE

Datasource

&lt;page_number&gt;74&lt;/page_number&gt;

---


## Page 75

Demo - Static Values

**DataSourceField**
*   CompanyName
*   CompanyWebSite
*   Merge field

Copy Mergefield: &lt;img&gt;Copy icon&lt;/img&gt;
[[!!]]

OK Cancel

**CompanyName-Static**
*   Type: SINGLE
*   Merge field: COMPANY_NAME
*   Datasource: Demo - Static Values
*   Datasource field: CompanyName

**Criteria Rules**
Add Criteria Rule

**Company Web - Static**
*   Type: SINGLE
*   Merge field: COMPANY_WEB
*   Datasource: Demo - Static Values
*   Datasource field: CompanyWebSite

**Criteria Rules**
Add Criteria Rule

Note: In the earlier version of CloudSense Document Generation, static values could have been included using Apex classes. Static Values as a data source simplifies the way common text can be used as Config Type merge fields.

**SOQL Builder**

You can create a Data Source SOQL query via SOQL Builder. Navigate to the Data sources and select Data Source and then click the button labeled 'SOQL Builder'.

Note: Use the search field to filter the objects and fields.

1.  Select sObject:

    Select Object Select Fields Add Filters Review

    Filter the SObjects, minimal 3 characters required:
    Opp

&lt;page_number&gt;75&lt;/page_number&gt;

---


## Page 76

<table>
  <thead>
    <tr>
      <th>OBJECT</th>
      <th>ACTION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Opportunity</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityChangeEvent</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityCompetitor</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityContactRole</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityFeed</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityFieldHistory</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityHistory</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityLineItem</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityPartner</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityShare</td>
      <td>Select sObject</td>
    </tr>
    <tr>
      <td>OpportunityStage</td>
      <td>Select sObject</td>
    </tr>
  </tbody>
</table>

1. Select fields (Add Fields, Add relations):

Select Object Select Fields Add Filters Review

Filter the fields, minimal 3 characters required:
Filter text (minimal 3 characters)
Opportunity

<table>
  <thead>
    <tr>
      <th>FIELD</th>
      <th>ACTION</th>
      <th>ACTION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Account ID</td>
      <td>Add Field</td>
      <td>Relation</td>
    </tr>
    <tr>
      <td>Amount</td>
      <td>Add Field</td>
      <td></td>
    </tr>
    <tr>
      <td>Campaign ID</td>
      <td>Add Field</td>
      <td>Relation</td>
    </tr>
    <tr>
      <td>Close Date</td>
      <td>Add Field</td>
      <td></td>
    </tr>
    <tr>
      <td>Closed</td>
      <td>Add Field</td>
      <td></td>
    </tr>
    <tr>
      <td>Contract ID</td>
      <td>Add Field</td>
      <td>Relation</td>
    </tr>
    <tr>
      <td>Created By ID</td>
      <td>Add Field</td>
      <td>Relation</td>
    </tr>
    <tr>
      <td>Created Date</td>
      <td>Add Field</td>
      <td></td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;76&lt;/page_number&gt;

---


## Page 77

Deleted Add Field
Description Add Field
Expected Amount Add Field
Fiscal Period Add Field
Fiscal Quarter Add Field
Fiscal Year Add Field
Forecast Category Add Field
Forecast Category Add Field

1.  Add Filters:

**Note:** here it is important to know which record we are currently on (e.g. we use Opportunity page, Id in our example). Check the 'Set Limit' checkbox and enter a value in case if you want to set a limit to the output results.

Select Object Select Fields Add Filters Review

Create 'Where' Clause Add

*   Select field:
    Opportunity ID ▲
    ▼
*   Select operator:
    = ▲
    ▼

Select Type
*   Use recordId
*   Custom value

Set LIMIT in query
☐ Set Limit?

1.  Review and Save Query Before saving the Query, review and make changes in the query if needed.

Select Object Select Fields Add Filters Review

Selected Field

&lt;page_number&gt;77&lt;/page_number&gt;

---


## Page 78

<table>
  <thead>
    <tr>
      <th>FIELD</th>
      <th>ACTION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Type</td>
      <td>Remove Field</td>
    </tr>
    <tr>
      <td>Id</td>
      <td>Remove Field</td>
    </tr>
    <tr>
      <td>Account.Id</td>
      <td>Remove Field</td>
    </tr>
    <tr>
      <td>AccountId</td>
      <td>Remove Field</td>
    </tr>
    <tr>
      <td>Amount</td>
      <td>Remove Field</td>
    </tr>
  </tbody>
</table>

Where Clauses

<table>
  <thead>
    <tr>
      <th>FIELD</th>
      <th>ACTION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SOQL</td>
      <td></td>
    </tr>
  </tbody>
</table>

SELECT Type, Id, Account.Id, AccountId, Amount FROM Opportunity LIMIT 3000

Save Query Clear Query

After saving the query created via SOQL Builder, you will see that the query is automatically added into the Query settings SOQL field.

**SOQL Builder Custom Labels**

Enabling the Custom Labels checkbox in SOQL builder allows you to list the fields by their labels rather then SF names. This is useful in the case that you have fieds or objects with the same name for differentiation within the SOQL builder.

**Metadata actions**

Metadata actions allow you to generate a size and row number of records returned from a Data Source query or check whether the Data Source result is empty.

You can choose between the following actions:

*   @Size()
*   @IsEmpty()
*   @RowNumber()

Select one of the actions at DataSourceField field of the Doc Config which is the child of repeated Doc Configs (TABLE, PARAGRAPH, TABLE_ROW etc.).

If you are using nested Data Sources (e.g. Account – Opportunity –Opportunity Line Item), you can generate the metadata from the child Data Source and display it in the parent (e.g. generating the size of Opportunity Line Items related to one Opportunity).

Config Type
&lt;page_number&gt;78&lt;/page_number&gt;

---


## Page 79

Name
Opportunity

Type
SINGLE

Datasource
Use parent datasource

DataSourceField
Id
Name
StageName
CloseDate
Amount
Description
AccountId
@Size()
@IsEmpty()
@RowNumber()
@Size(Opportunity Line Items (TEST))
@IsEmpty(Opportunity Line Items (TEST))

Rollup Summary Fields

Rollup Summary Fields enable performing arithmetic operations and aggregate functions over Salesforce numeric fields (number, currency, percent etc.) on child Data Source fields and displaying it as a parent Data Source field.

You can choose between the SUM arithmetic operation or AVG, MIN and MAX aggregate functions.

Before adding a Rollup Summary field check that the numeric fields of child Data Source are set to the correct type at the configuration UI.

To add a Rollup Summary field, click on the edit icon of the desired Data Source, select Add Rollup Summary field and choose the child Data Source, operation and field.

DataSource &lt;img&gt;Reload from SFDC&lt;/img&gt;

Name
Account

Unique identifier
00D4J000000p2xp_a044J000005YX5W

Type
Single

Fields
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

Add field Add Rollup Summary field

Name Type
&lt;page_number&gt;79&lt;/page_number&gt;

---


## Page 80

<table>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Id</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Name</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Phone</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Website</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>NumberOfEmployees</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Description_Rich__c</td>
    <td>TEXT</td>
  </tr>
  <tr>
    <td>&lt;img&gt;x icon&lt;/img&gt;</td>
    <td>Opportunity</td>
    <td>SUM</td>
    <td>Amount</td>
    <td>CURRENCY</td>
  </tr>
  <tr>
    <td colspan="5">
      <table>
        <tr>
          <td>SUM</td>
          <td>AVG</td>
          <td>MIN</td>
          <td>MAX</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

# Nested Data Sources

Nested Data Sources are used to query complex object relations.

*The relations do not have to follow Lookups or Master-Detail relationships. Any field can be selected to use a parameter for a nested DataSource.*

Consult the following diagram:

&lt;img&gt;A diagram showing three Salesforce objects (Opportunity, Account, Product) connected by lines with arrows, indicating nested data sources. The Opportunity object has fields like Account Name, Amount, Close Date, etc. The Account object has fields like Account Name, Account Number, Account Owner, etc. The Product object has fields like Created By, Date, Discount, etc. The Opportunity is connected to the Account via a line with an arrow pointing from Opportunity to Account. The Opportunity is also connected to the Product via a line with an arrow pointing from Opportunity to Product.&lt;/img&gt;

In our example, we want to list all open opportunities for an account, and the corresponding line items for every Opportunity. We will show a table in a table, like this:

**NESTED DATASOURCES:**

<table>
  <thead>
    <tr>
      <th>Opp Name</th>
      <th>Opportunity Line Items</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ACCOUNT NAME TRIM</td>
      <td>PRODUCT NAME TRIM</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;80&lt;/page_number&gt;

---


## Page 81

<table>
  <tr>
    <td><b>[[!OPP_NAME_TR!]]</b></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td><b>Product</b></td>
    <td><b>Quantity</b></td>
  </tr>
  <tr>
    <td></td>
    <td><b>[[!OLI_PROD_TR!]]</b></td>
    <td><b>[[!OLI_QUANT_TR!]]</b></td>
  </tr>
</table>

Note: 'Opp Name' (first table) will list all Opportunities for the account. 'Opportunity Line Items' (sub-table) will list all products linked to the Opportunity

## Setting up DataSources

We need to create the following 3 DataSources:

1. Select to Account
2. Select all Opportunities linked to the Account
3. Select all Opportunity Line Items (Opportunity Products) linked to the Opportunities

### Account DataSource

In the Basic example, we already explained how to create a DataSource. Please consult it if you require instructions on how to do so.

Query:
```sql
SELECT Id, Name FROM Account WHERE Id = :recordId
```

### Opportunity DataSource

For this, we will have to set the Child DataSource settings.

Child DataSource Settings:

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Parent DataSource</td>
      <td>If you create it from the related list in the DataSource this will be set automatically</td>
    </tr>
    <tr>
      <td>Grouping Field Name</td>
      <td>This is the field name that is entered in the SOQL WHERE clause. Make sure that this field is also in the SELECT of the SOQL. Document Generation will need it as input data to link parent and child records</td>
    </tr>
    <tr>
      <td>Grouping Field Type</td>
      <td>Id in this case</td>
    </tr>
    <tr>
      <td>Parent Query Field Name</td>
      <td>This is the field in parent DataSource SELECT statement that will be used as input to query the child DataSource. Is this case it is the Id of the Account</td>
    </tr>
  </tbody>
</table>

Query:
```sql
SELECT Id, Name, AccountId FROM Opportunity WHERE AccountId IN :Id
```
Make sure to use IN in the WHERE clause as = will result in an error even when the parent DataSource is of type Single sObject.

&lt;page_number&gt;81&lt;/page_number&gt;

---


## Page 82

# Opportunity Line Item DataSource

This is again a child of the Opportunities selected. The data selected will be dependent on the data on the parent. The explanation is given in the previous DataSource overview.

**Query:**

```sql
SELECT Id, UnitPrice, Quantity, Description, Product2.Name, ProductCode,
OpportunityId FROM OpportunityLineItem WHERE OpportunityId IN :Id
```

# Template documents

If you have a document that should be reused in different DocConfigs, for instance, Terms & Conditions, this option is offered in Document Generation. The templates can have Mergefields and can even inherit the DataSource from the parent ConfigType. A Terms & Conditions example will be used as template. Please download it from our website.

# Template Doc Config

The first step to take is to make a new DocConfig of Record Type Template Word Document.

&lt;img&gt;New Doc Config icon&lt;/img&gt;
**Select Doc Config Record Type**
Select a record type for the new doc config. To skip this page in the future, change your record type settings on your personal setup page.

**Select Doc Config Record Type**
Record Type of new record: Template Word Document

Continue Cancel

**Available Doc Config Record Types**
<table>
  <thead>
    <tr>
      <th>Record Type Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Main Word Document</td>
      <td>Main document that can include multiple templates.</td>
    </tr>
    <tr>
      <td>Template Word Document</td>
      <td>Partial document that can be used on a 'Main Word Document'</td>
    </tr>
  </tbody>
</table>

Just as with a normal DocConfig, add the required ConfigTypes, and add the document in the Document Generation User Interface.

&lt;img&gt;Doc Config icon&lt;/img&gt;
**T&C (DEMO ADV)**
Show Feed
Back to List: Custom Object Definitions

DocConfig Datasources [0]

**Doc Config Detail**
Document Config Name: T&C (DEMO ADV)
Description:

**System Information**
Created By:

**Custom Links**
Open PDF Butler

Edit Delete Clone Sync

**Config Type**

**Name**
ACC NAME T&Cs

**Type**
SINGLE

**Datasource**

&lt;page_number&gt;82&lt;/page_number&gt;

---


## Page 83

Use parent datasource

DataSourceField as used in the MAIN doc config
Name

MergeField
ACC_NAME_T&Cs

Copy Mergefield: &lt;img&gt;copy icon&lt;/img&gt;
[!ACC_NAME_T&Cs!]

OK Cancel

Observe that the ConfigType ACC_NAME_T&Cs has no DataSource in this example. We will reuse the DataSource from the Main Doc Config in which it will be included. Also, the DataSourceField is not a dropdown box. Make sure to enter the name of the field in the SOQL correctly!

NOTE: If you want to use additional Data Sources in the Template Doc Config, those Data Sources must be added to the Main Doc Config to avoid errors during document generation.

## Add a Document Config Type to the Main Document

We will reuse the Main DocConfig created in the previous section (on DataSources). Add a ConfigType with record type Document:

Config Type

Name
T&C|

Type
DOCUMENT

Render moment (the moment, the template gets loaded into this document)
BUILD (pre-processed, at generate time, all the templates are already loaded (fastest option))

Datasource
Account (DEMO ADV)

MergeField
T&C

Copy Mergefield: &lt;img&gt;copy icon&lt;/img&gt;
[!T&C!]

Template Document
T&C (DEMO ADV)

&lt;page_number&gt;83&lt;/page_number&gt;

---


## Page 84

1. It is linked to the DataSource
2. It is linked to the Template DocConfig created earlier
3. Set the Mergefield as specified in the Word document

## Dynamic Templates

Sometimes you do not know which template will be required, or you need to add templates constantly and you do not want to update the MAIN document every time. For instance, if you have a different template for each product. That would mean that for every product you have to add the template to the MAIN document and define criteria in order to show or hide the template. With dynamic templates, you can reference the required template from data and CS Document Generation will load it dynamically.

For example, say there are 2 templates:

1. TemplateMotors.docx
2. TemplateOptions.docx

### Create the DocConfigs for our templates:

1. Motors template:

This is the block we want to copy for every Product:

**Hi, this is the TEMPLATE for Product Family “MOTORS”**

<table>
<thead>
<tr>
<th>Product</th>
<th>Product Code</th>
<th>Quantity</th>
</tr>
</thead>
<tbody>
<tr>
<td>[[!PROD_NAME!]]</td>
<td>[[!PROD_CD!]]</td>
<td>[[!PROD_QUANT!]]</td>
</tr>
</tbody>
</table>

Create the DocConfig in Salesforce, ensuring that the Record Type is Template:

&lt;img&gt;Screenshot of Salesforce Doc Config page for "Template Motors"&lt;/img&gt;

Open the Document Generation User Interface and upload the TemplateMotors.docx template document. At the same time, create 3 SINGLE ConfigTypes (a DataSource is not required because the template inherits the DataSource of the ConfigType in the MAIN document):

&lt;img&gt;Screenshot of Document Generation User Interface showing "Config types" with a single row for PROD_NAME&lt;/img&gt;

&lt;page_number&gt;84&lt;/page_number&gt;

---


## Page 85

Note: Do not forget to save your DocConfig!

1. Options template:

This is the block we want to copy for every Product:

**Hi, this is the TEMPLATE for Product Family “OPTIONS”**

Product
[![PROD_NAME!]]

Quantity
[![PROD_QUANT!]]

Create the DocConfig in Salesforce, ensuring that the Record Type is Template:

&lt;img&gt;Screenshot of Salesforce Doc Config page showing "Doc Config" and "Template Options". The page includes navigation links like "Show Feed", "< Back to List: Custom Object Definitions", and tabs for "Doc Config Detail" with sections for "Document Config Name", "Template Options", "Description", "System Information", and "Custom Links". Buttons for "Edit", "Delete", "Clone", and "Sync" are visible.&lt;/img&gt;

&lt;page_number&gt;85&lt;/page_number&gt;

---


## Page 86

Open the Document Generation User Interface and upload the TemplateOptions.docx template document. At the same time, create 2 SINGLE ConfigTypes (DataSource is not required because the template inherits the DataSource of the ConfigType in the MAIN document):

&lt;img&gt;Config types screenshot showing two Config Types: PROD_NAME and PROD_QUANT. Each has columns for Type, Merge field, Datasource, and Datasource field. PROD_NAME has Type=SINGLE, Merge field=PROD_NAME, Datasource=Product2.Name. PROD_QUANT has Type=SINGLE, Merge field=PROD_QUANT, Datasource=Quantity.&lt;/img&gt;

Note: Do not forget to save your DocConfig!

Create a new Lookup field on Product2

Product Custom Field
**Template**
Back to Product Fields

Validation Rules [0]

Custom Field Definition Detail
Edit Set Field-Level Security View Field Accessibility

Field Information
<table>
  <tr>
    <td>Field Label</td>
    <td>Template</td>
  </tr>
  <tr>
    <td>Field Name</td>
    <td>Template</td>
  </tr>
  <tr>
    <td>API Name</td>
    <td>Template__c</td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
  </tr>
  <tr>
    <td>Help Text</td>
    <td></td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
  </tr>
</table>

Object Name Product
Data Type Lookup

Modified By

Lookup Options
Related To Doc Config
Related List Label Products
Required ☐
What to do if the lookup record is deleted? Clear the value of this field.

Child Relationship Name Products

Lookup Filter
Filter Criteria Template: Record Type: Record Type Name EQUALS TEMPLATE
Filter Type Required. The user-entered value must match filter criteria.
Error Message Value does not exist or does not match filter criteria.
Lookup Window Text
Active ☑

This lookup will be used in the SOQL to retrieve the DocConfig identifier Update the products as follows:

&lt;img&gt;Screenshot of a list view with columns Action, Product Name, Product Code, Product Description, Product Family, PDF Butler Template. Visible entries include GenWatt Diesel 10kW, GenWatt Diesel 1000kW, GenWatt Diesel 200kW, all under the Product Family MOTORS and PDF Butler Template Template Motors.&lt;/img&gt;

&lt;page_number&gt;86&lt;/page_number&gt;

---


## Page 87

<table>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Gasoline 2000kW</td>
    <td>GC5060</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Gasoline 300kW</td>
    <td>GC5020</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Gasoline 750kW</td>
    <td>GC5040</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Propane 100kW</td>
    <td>GC3020</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Propane 1500kW</td>
    <td>GC3060</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>GenWatt Propane 500kW</td>
    <td>GC3040</td>
    <td>MOTORS</td>
    <td>Template Motors</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>Installation: Industrial - High</td>
    <td>IN7080</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>Installation: Industrial - Low</td>
    <td>IN7040</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>Installation: Industrial - Medium</td>
    <td>IN7060</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>Installation: Portable</td>
    <td>IN7020</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>SLA: Bronze</td>
    <td>SL9020</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>SLA: Gold</td>
    <td>SL9060</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>SLA: Platinum</td>
    <td>SL9080</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
  <tr>
    <td>☐ Edit | Deactivate</td>
    <td>SLA: Silver</td>
    <td>SL9040</td>
    <td>OPTIONS</td>
    <td>Template Options</td>
  </tr>
</table>

Every product now has a DocConfig Template defined. Select the required field in your DataSource, update the Opportunity Line Items (DEMO ADV) DataSource as follows:

&lt;img&gt;Data Source Opportunity Line Items (DEMO)&lt;/img&gt;

Data Sources [0] | DocConfig Datasources [1]

Customize Page | Edit Layout

**Data Source Detail**

**General**
Data Source Name Opportunity Line Items (DEMO)
Description

Record Type SOQL [Change]
Type List of sObjects

**Child Data Source Settings**
Parent Data Source Opportunity (DEMO)
Grouping Field Name OpportunityId
Parent Query Field Name Id
Grouping Field Type Id

**Query Settings**
SOQL SELECT Id, UnitPrice, Quantity, Description, Product2.Name, ProductCode, Product2.Template__r.csdg__CustomerDocumentConfigId__c, OpportunityId FROM OpportunityLineItem WHERE OpportunityId IN :Id

Edit Delete Clone

```sql
SELECT Id, UnitPrice, Quantity, Description, Product2.Name,
ProductCode, OpportunityId,
Product2.Template__r.csdg__CustomerDocumentConfigId__c FROM OpportunityLineItem WHERE OpportunityId IN :Id
```

Remember to update your DataSource in the Document Generation User Interface accordingly!

## Create the Config Types

This is the part in the Word doc that we want to repeat for every product in every Opportunity:

>This entire block is in a Table with no borders and no spacing. It blends right in.

## Dynamic templates:

[![DynamicTemplateOpp!]](image.png) [![DynamicTemplateOppName!]](image.png)
[![DynamicTemplate!]](image.png)

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DynamicTemplate Opp</td>
      <td>placeholder Mergefield for the ConfigType that handles the list of Opportunities. We will remove this Mergefield and will not replace it.</td>
    </tr>
    <tr>
      <td>DynamicTemplate OppName</td>
      <td>Single ConfigType, the name of the Opportunity</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;87&lt;/page_number&gt;

---


## Page 88

<table>
  <tr>
    <td>DynamicTemplate</td>
    <td>Mergefield for the templates to load</td>
  </tr>
</table>

We will create 3 ConfigTypes:

1. Product Dynamic Template
   a. Name: Product Dynamic Template
   b. Type: TABLE
   c. DataSource: Opportunity (DEMO ADV)
   d. MergeField: DynamicTemplateOpp
   e. Remove Mergefield Action: MERGE FIELD ONLY

Config Type
Name
Dynamic Template Opp
Type
TABLE
Datasource
Opportunity (DEMO ADV)
MergeField
DynamicTemplateOpp
Copy Mergefield: &lt;img&gt;Copy icon&lt;/img&gt; [[!DynamicTemplateOpp!]]
Remove Mergefield Action
MERGE FIELD ONLY
Criteria Logic
()
AND &lt;img&gt;Dropdown arrow&lt;/img&gt; Add Condition Add Group Remove Group OK Cancel

1. Dynamic Template Opp Name
   a. Name: Dynamic Template Opp Name
   b. Type: SINGLE
   c. DataSource: Parent
   d. DataSourceField: Name
   e. MergeField: DynamicTemplateOppName
   f. Remove Mergefield Action: MERGE FIELD ONLY

Config Type
&lt;page_number&gt;88&lt;/page_number&gt;

---


## Page 89

Name
Dynamic Template Opp Name

Type
SINGLE

Datasource
Use parent datasource

DataSourceField
Name

MergeField
DynamicTemplateOppName
Copy Mergefield: &lt;img&gt;PDF icon&lt;/img&gt;
[!DynamicTemplateOppName!]

OK Cancel


1. Product Dynamic Template
    a. Name: Product Dynamic Template
    b. Type: DOCUMENT
    c. Render moment: GENERATION
    d. DataSource: Opportunity Line Items (DEMO ADV)
    e. DataSourceField: Product2.PDF_CSCreator_Template__CustomerDocumentConfigId__c
        i. This is the field to the unique identifier of your DocConfig template
    f. MergeField: DynamicTemplate

Config Type x

Name
Product Dynamic Template

Type
DOCUMENT

Render moment (the moment, the template gets loaded into this document)
GENERATION time (no pre-processing, when the PDF is generated, the Template will be dynamically chosen)

Datasource
Opportunity Line Items (DEMO)

DataSourceField
Product2.Template__r.csdg__CustomerDocumentConfigId__c

MergeField
&lt;page_number&gt;89&lt;/page_number&gt;

---


## Page 90

Dynamic Template

Copy Mergefield: &lt;img&gt;Document icon&lt;/img&gt;
[![DynamicTemplate!]]

☐ Double spacing: a paragraph with a line break will be added. (default)
☐ Single spacing: an empty paragraph will be added.

Criteria Logic
()

AND ▼ &lt;img&gt;Add Condition button&lt;/img&gt; &lt;img&gt;Add Group button&lt;/img&gt; &lt;img&gt;Remove Group button&lt;/img&gt;

OK Cancel

The end result should look like this:

**Dynamic Template Opp**
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TABLE</td>
      <td>DynamicTemplateOpp</td>
      <td>Opportunity (DEMO)</td>
      <td></td>
    </tr>
  </tbody>
</table>

**Dynamic Template Opp Name**
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>DynamicTemplateOppName</td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Criteria Rules**
Add Criteria Rule

**Dynamic Template Product**
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>DOCUMENT</td>
      <td>DynamicTemplate</td>
      <td>Opportunity Line Items (DEMO)</td>
      <td>Product2.Template__r.csdg__CustomerDocumentConfigId__c</td>
    </tr>
  </tbody>
</table>

Sample PDF with dynamic templates:
**Dynamic templates:**
GenePoint Standby Generator
GenePoint Lab Generators
Hi, this is the TEMPLATE for Product Family “MOTORS”
<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Product Code</th>
      <th>Quantity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GenWatt Gasoline 2000kw</td>
      <td>CC5060</td>
      <td>10</td>
    </tr>
  </tbody>
</table>

&lt;page_number&gt;90&lt;/page_number&gt;

---


## Page 91

GenWatt Gasoline 2000kW GC3000 1.0

Hi, this is the TEMPLATE for Product Family “OPTIONS”

<table>
<thead>
<tr>
<th>Product</th>
<th>Quantity</th>
</tr>
</thead>
<tbody>
<tr>
<td>Installation: Industrial - High</td>
<td>3.0</td>
</tr>
</tbody>
</table>

Hi, this is the TEMPLATE for Product Family “MOTORS”

<table>
<thead>
<tr>
<th>Product</th>
<th>Product Code</th>
<th>Quantity</th>
</tr>
</thead>
<tbody>
<tr>
<td>GenWatt Diesel 200kW</td>
<td>GC1040</td>
<td>2.0</td>
</tr>
</tbody>
</table>

## Criteria

Criteria are designed to make decisions based on the value of fields in the DataSource. There are 2 ways Criteria can work:

1. For a SINGLE ConfigType: Select which value to show. For instance, check if a value is empty or not. You can define up to 5 Criteria evaluating fields to select the correct one.
2. For all other ConfigTypes: Criteria define to show or hide the entire ConfigType block. You can build logic to combine Criteria outcomes. The logic is built with the AND, OR and brackets. The example will show how.

In the example document:

## CRITERIA – SINGLE (OR TITLE):

[![PHONE_OR_FAX!]]

## Criteria for SINGLE (or TITLE) ConfigType

1. Update the DataSource We will use extra fields in this example. Update the DataSource SOQL for the Account as shown below.

&lt;img&gt;Data Source Account (DEMO ADV)&lt;/img&gt;

**Data Source Detail**

**General**
* Data Source Name: Account (DEMO ADV)
* Description: ____________

**Child Data Source Settings**
* Parent Data Source: ____________
* Grouping Field Name: ____________
* Grouping Field Type: Id
* Parent Query Field Name: ____________

**Query Settings**
* SOQL: SELECT Id, Name, Phone, Fax FROM Account WHERE Id = :recordId

SELECT Id, Name, Phone, Fax FROM Account WHERE Id = :recordId

Make sure to reload the DataSource in the CS Document Generation user interface so the fields will become available.

1. Create new ConfigType of type SINGLE
    * Make sure it is linked to the Account DataSource.

&lt;page_number&gt;91&lt;/page_number&gt;

---


## Page 92

* For the DataSource field, select Phone, for example. Without Criteria, this field would be used to select the value of the Mergefield.

PHONE OR FAX

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>DataSource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>PHONE_OR_FAX</td>
      <td>Account (DEMO ADV)</td>
      <td>Phone</td>
    </tr>
  </tbody>
</table>

Criteria
Add Criteria

1. Create 2 Criteria
* Click the Add Criteria button
* We want to show the value of the non-empty field
* Check the Phone field
    * Leave the Criteria Value field empty
    * The Operator is NOT EQUAL TO, as we want to validate that it is not empty
    * The DataSource is inherited from the parent ConfigType. There is no need to fill it. If desired, you can define a SINGLE DataSource here and get a value from somewhere else.

Criteria

Name
Crit1

Datasource
Use parent datasource

DataSourceField
Phone

Operator
NOT_EQUAL_TO

Value
Value

OK Cancel

&lt;page_number&gt;92&lt;/page_number&gt;

---


## Page 93

a. Check the Fax field -Leave the Criteria Value field empty
* The Operator is NOT EQUAL TO, as we want to validate that it is not empty
* The DataSource is inherited from the parent ConfigType. There is no need to fill it. If you want, you can define a SINGLE DataSource here and get a value from somewhere else.

&lt;img&gt;Screenshot showing a form titled "Criteria" with fields:
- Name: Crit2
- Datasource: Use parent datasource
- DataSourceField: Fax
- Operator: NOT_EQUAL_TO
- Value: (empty)
Buttons: OK, Cancel&lt;/img&gt;

2. Save your changes to Document Generation.
3. Run the PDF generaton from Account.

You will see Phone is empty, so the Fax will be selected to fill in the resulting PDF.

&lt;img&gt;Screenshot showing an "Account Detail" section with fields:
- Account Owner: GenePoint [View Hierarchy]
- Account Name: GenePoint
- Parent Account: ____________
- Account Number: CC978213
- Account Site: ____________
- Type: Customer - Channel
- Industry: Biotechnology
- Annual Revenue: €30,000,000
- Billing Address: 345 Shoreline Park, Mountain View, CA 94043 USA
- Customer Priority: Low
- SLA Expiration Date: 15/12/2017
- Number of Locations: 1
- Active: Yes
- Created By: ____________
- Description: Genomics company engaged in mapping and sequencing of the human genome and developing gene-based drugs
- Custom Links: Billing

On the right side:
- Rating: Cold
- Phone: (650) 867-3450
- Fax: ____________
- Website: http://www.genepoint.com
- Ticker Symbol: ____________
- Ownership: Private
- Employees: 265
- SIC Code: 3712
- Shipping Address: 345 Shoreline Park, Mountain View, CA 94043 USA
- SLA: Bronze
- SLA Serial Number: 7324
- Upsell Opportunity: Yes
- Last Modified By: ____________

Buttons: Edit, Delete, Include Offline, Create PDF&lt;/img&gt;

The result: The Fax number is shown although the Phone was the DataSource field in the ConfigType. This was overwritten via the Criteria. Remove the value from Fax and fill in the Phone. Observe what happens.

&lt;page_number&gt;93&lt;/page_number&gt;

---


## Page 94

# CRITERIA – SINGLE (OR TITLE):

(650) 867-3450

## Criteria for TABLE_ROW

The exercise is actually the same as with the nested DataSources but in this case, we only want to see Opportunities that are not Closed Won.

*We can of course do this in the WHERE clause of the SOQL in the DataSource.*

*We can do the same for all other ConfigTypes like TABLE, PARAGRAPH, TEMPLATE, etc.*

In the document, it looks the same as in the previous exercise, but we renamed the Mergefields!

## CRITERIA – TABLE_ROW:

We only want to show Opportunities that do not have stage “Closed Won”

<table>
<thead>
<tr>
<th>Opp Name</th>
<th colspan="2">Opportunity Line Items</th>
</tr>
<tr>
<td></td>
<td>Product</td>
<td>Quantity</td>
</tr>
</thead>
<tbody>
<tr>
<td>[[!OPP_NM_TR_CT!]]</td>
<td>[[!OLI_PRD_TR_CT!]]</td>
<td>[[!OLI_QNT_TR_CT!]]</td>
</tr>
</tbody>
</table>

1.  **DataSource**

We will use extra fields in this example. Update the DataSource SOQL for the Account as shown below.

&lt;img&gt;Screenshot showing the "Data Source" section for "Opportunity (DEMO ADV)". It includes tabs for "Data Sources [1]", "Config Types [2]", and "Criteria [0]". The "Data Source Detail" section has "General" and "Child Data Source Settings" expanded. Under "General", "Data Source Name" is set to "Opportunity (DEMO ADV)" and "Description" is blank. Under "Child Data Source Settings", "Parent Data Source" is set to "Account (DEMO ADV)", "Grouping Field Name" is set to "AccountId", "Grouping Field Type" is set to "Id", and "Parent Query Field Name" is set to "Id". Under "Query Settings", the SOQL is shown as "SELECT Id, Name, AccountId, StageName FROM Opportunity WHERE AccountId IN :Id". Buttons for "Edit", "Delete", and "Clone" are visible.&lt;/img&gt;

```sql
SELECT Id, Name, AccountId, StageName FROM Opportunity WHERE AccountId IN :Id
```

*Note: Make sure to reload the DataSource in the Document Generation User Interface so the fields become available.*

1.  **Build the ConfigTypes**

These are the same as with nested DataSources except we used a different naming scheme to tell them apart.

&lt;img&gt;Screenshot showing the "TR for OPP_NM_TR_CT" section. It includes a table with columns "Type", "Merge field", "Datasource", and "Datasource field". The "Type" column shows "TR for OPP_NM_TR_CT". The "Merge field" column is empty. The "Datasource" column is empty. The "Datasource field" column is empty. Buttons for adding (+), deleting (x), and editing (edit icon) are visible at the top right.&lt;/img&gt;

&lt;page_number&gt;94&lt;/page_number&gt;

---


## Page 95

<table>
  <tr>
    <td>TABLE_ROW</td>
    <td>OPP_NM_TR_CT</td>
    <td>Opportunity (DEMO ADV)</td>
    <td></td>
  </tr>
</table>

# OPP_NM_TR_CT

<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OPP_NM_TR_CT</td>
    <td></td>
    <td>Name</td>
  </tr>
</table>

## Criteria
[Add Criteria]

# TR for OLI_PRD_TR_CT

<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>TABLE_ROW</td>
    <td>OLI_PRD_TR_CT</td>
    <td>Opportunity Line Items (DEMO ADV)</td>
    <td></td>
  </tr>
</table>

# OLI_PRD_TR_CT

<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OLI_PRD_TR_CT</td>
    <td></td>
    <td>Product2.Name</td>
  </tr>
</table>

## Criteria
[Add Criteria]

# OLI_QNT_TR_CT

<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>OLI_QNT_TR_CT</td>
    <td></td>
    <td>Quantity</td>
  </tr>
</table>

## Criteria
[Add Criteria]

1. Build the Criteria
* Use the navigation pane to navigate to ConfigType: TR for OPP_NAME_TR
* Click
&lt;img&gt;Icon&lt;/img&gt;

&lt;page_number&gt;95&lt;/page_number&gt;

---


## Page 96

to edit the ConfigType
* The section shown below is the Criteria Builder

Criteria Logic
()
AND ▼ Add Condition Add Group Remove Group

* Click Add Condition to create your first criteria
* Build your criteria by filtering out all the Opportunities that do not have Stage Closed Won

Criteria Logic
(StageName <> "Closed Won")
AND ▼ Add Condition Add Group Remove Group
StageName ▼ <> Closed Won ▶

* Click OK and save your DocConfig

You can build complex statements here, just add groups to add brackets in your criteria. Conditions are linked to the fields on your DataSource. All fields from the selected DataSource (or parent DataSource) will be shown together with all fields of all SINGLE DataSources.

1. Run the PDF from Account

In this case, the table has multiple pages but you can see that only one Opportunity is shown. The others are filtered out.

**CRITERIA – TABLE_ROW:**

We only want to show Opportunities that do not have stage “Closed Won”

<table>
  <thead>
    <tr>
      <th>Opp Name</th>
      <th colspan="2">Opportunity Line Items</th>
    </tr>
    <tr>
      <td></td>
      <td>Product</td>
      <td>Quantity</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GenePoint Lab Generators</td>
      <td>Installation: Portable</td>
      <td>2.0</td>
    </tr>
    <tr>
      <td></td>
      <td>SLA: Silver</td>
      <td>2.0</td>
    </tr>
    <tr>
      <td></td>
      <td>GenWatt Gasoline</td>
      <td>2.0</td>
    </tr>
    <tr>
      <td></td>
      <td>300kW</td>
      <td></td>
    </tr>
    <tr>
      <td></td>
      <td>GenWatt Diesel 10kW</td>
      <td>1.0</td>
    </tr>
  </tbody>
</table>

**KEY-VALUE Data Source**

In some cases, you want to control data required for the PDF from APEX instead of SOQL’s. This can be done by adding a Map to the input, as highlighted below. This opens up a very powerful way of supplying data to Document Generation.

&lt;page_number&gt;96&lt;/page_number&gt;

---


## Page 97

java
global class DemoConvertController {

    webService static String convertToPdf(Id docConfigId, Id objectId) {
        /**
         System.debug('docConfig: ' + docConfigId);
         System.debug('objectId: ' + objectId);

         Map<String, Object> inputMap = new Map<String, Object>();
         inputMap.put('recordId', objectId);

         /* Again create a Map<String, String>. This can contains anything you like. But, formatted to a String */
         Map<String, String> constantsMap = new Map<String, String>();
         /* Example: We get todays date. The key maps to the 'Data Source Field/Key' inside the Data Source */
         constantsMap.put('DATE_NOW', DateTime.Now().format('dd-MM-yyyy'));
         constantsMap.put('CURRENT_USER_NAME', System.UserInfo.getName());
         constantsMap.put('CURRENT_USER_EMAIL', System.UserInfo.getUserEmail());

         csdg__Data_Source__c constantsDS = [SELECT Id FROM csdg__Data_Source__c WHERE Name = 'Constants (DEMO ADV)' Limit 1];
         /* Add this constantsMap to your input parameter. Don't forget to use the Salesforce Id of the Data Source (Type==KEYVALUE) as key (!) */
         inputMap.put(constantsDS.Id, constantsMap);

         //Add a constant to be used by the Current User query
         inputMap.put('userId', System.UserInfo.getUserId());

         csdg.DocGenerationWrapper result;
         if(docConfigId != null) {
             result = csdg.DocumentDataHandler.generate(docConfigId, objectId, inputMap);
         } else {
             result = new csdg.DocGenerationWrapper();
         }

         return result.attachmentId;
         //return null;
     }

    @AuraEnabled
    global static String convertToPdfLightning(Id docConfigId, Id objectId) {
        return convertToPdf(docConfigId, objectId);
    }
}
```
&lt;page_number&gt;97&lt;/page_number&gt;

---


## Page 98

csharp
//return null;
}
}
```

And in the Word document, it looks just like normal Mergefields:

**KEY-VALUE DATASOURCE:**

```
[[!DATE_NOW!]]
[[!CURRENT_USER_NAME!]]
[[!CURRENT_USER_EMAIL!]]
```

1. Create DataSource (Key/Value) Create a new DataSource of type KEYVALUE. No further config is required here.

&lt;img&gt;Screenshot showing a "Data Source" section with "Constants (DEMO ADV)" selected. The top bar shows "Data Source" and "Customize Page | Edit Layout | Printable View | Help for this Page". Below that, there are links "Config Types [3]" and "Criteria [0]". Under "Data Source Detail", there's a "General" section with fields "Data Source Name" and "Description". The "Data Source Name" field contains "Constants (DEMO ADV)". The "Description" field contains "Customer Data Source Id 00D0Y000001j813_a090Y000002VSe". Buttons "Edit", "Delete", and "Clone" are visible.&lt;/img&gt;

1. Open the Document Generation User Interface (via the DocConfig) and link this DataSource to the DocConfig by clicking Add DataSource in the navigation pane. It is important to create the fields manually as shown here:

&lt;img&gt;Screenshot showing a "DataSource" section with a "Reload from SFDC" button. Below it, there's a "Name" field containing "Constants (DEMO ADV)". Further down, there's a "Unique identifier" field containing "00D0Y000000pPGP_a010Y00000XRbUi". A "Type" field shows "Single". Under "Fields", there's a note "Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!". A "Add field" button is visible. Below that, there's a "Name" field with "DATE NOW" and a "Type" field showing "TEXT".&lt;/img&gt;

&lt;page_number&gt;98&lt;/page_number&gt;

---


## Page 99

DATE_NOW
CURRENT_USER_NAME
CURRENT_USER_EMAIL

OK Cancel

1. In the DocConfig, add 3 new ConfigTypes
* The date
* The current username
* Email address of the current User

<table>
<thead>
<tr>
<th>Type</th>
<th>Merge field</th>
<th>Datasource</th>
<th>Datasource field</th>
</tr>
</thead>
<tbody>
<tr>
<td>SINGLE</td>
<td>DATE_NOW</td>
<td>Constants (DEMO ADV)</td>
<td>DATE_NOW</td>
</tr>
</tbody>
</table>

Criteria
Add Criteria

<table>
<thead>
<tr>
<th>Type</th>
<th>Merge field</th>
<th>Datasource</th>
<th>Datasource field</th>
</tr>
</thead>
<tbody>
<tr>
<td>SINGLE</td>
<td>CURRENT_USER_NAME</td>
<td>Constants (DEMO ADV)</td>
<td>CURRENT_USER_NAME</td>
</tr>
</tbody>
</table>

Criteria
Add Criteria

<table>
<thead>
<tr>
<th>Type</th>
<th>Merge field</th>
<th>Datasource</th>
<th>Datasource field</th>
</tr>
</thead>
<tbody>
<tr>
<td>SINGLE</td>
<td>CURRENT_USER_EMAIL</td>
<td>Constants (DEMO ADV)</td>
<td>CURRENT_USER_EMAIL</td>
</tr>
</tbody>
</table>

Criteria
Add Criteria

1. Make sure to Save the DocConfig with the Document Generation service.
2. Create a button to call the APEX service we have created earlier.

&lt;page_number&gt;99&lt;/page_number&gt;

---


## Page 100

* Create the button: Make sure to put in the correct Identifier of your DocConfig.

Account Custom Button or Link
Create PDF (With KeyValue)

Help for this Page ?

Custom Button or Link Detail

<table>
  <tr>
    <td>Label</td>
    <td>Create PDF (With KeyValue)</td>
    <td>Object Name</td>
    <td>Account</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>Create_PDF_With_KeyValue</td>
    <td>Display Type</td>
    <td>Detail Page Button</td>
  </tr>
  <tr>
    <td>Behavior</td>
    <td>Execute JavaScript</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>OnClick JavaScript</td>
    <td>
      {!REQUIRESCRIPT('/soap/ajax/38.0/connection.js')}
      {!REQUIRESCRIPT('/soap/ajax/38.0/apex.js')}
      var documentId = sforce.apex.execute("DemoConvertController","convertToPdf",{docConfigId:'a0A0Y000002LsJf',objectId:'{!Account.Id}'});
      window.open('../servlet/servlet.FileDownload?file='+documentId[0]);
    </td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
    <td>Modified By</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td>Edit</td>
    <td>Delete</td>
    <td>Where is this used?</td>
  </tr>
</table>

```javascript
{
  !REQUIRESCRIPT('/soap/ajax/38.0/connection.js')
}
{
  !REQUIRESCRIPT('/soap/ajax/38.0/apex.js')
}

try {
  var documentId = sforce.apex.execute(DemoConvertController,
    convertToPdf, {docConfigId:a0A0Y000002LsJf, objectId:{!Account.Id}});
  window.open('../servlet/servlet.FileDownload?file='+documentId[0]);
} catch(e) {
  alert(exception occurred: + e.faultstring);
}
```

* Add the button to the Account page layout.
3. Create the PDF by clicking the button.

GenePoint

Customize Page | Edit Layout | Printable View | Help for this Page ?

Hide Feed Click to add topics:

Post File New Task More ▼

Write something...

Show All Updates

There are no updates.

Back to List: Accounts

Contacts [1] | Opportunities [3] | Cases [2] | Open Activities [0] | Activity History [0] | Notes & Attachments [5+] | Partners [0]

Account Detail

<table>
  <tr>
    <td>Account Owner</td>
    <td>&lt;img&gt;User Icon&lt;/img&gt;</td>
    <td>Rating</td>
    <td>Cold</td>
  </tr>
  <tr>
    <td>Account Name</td>
    <td>GenePoint [View Hierarchy]</td>
    <td>Phone</td>
    <td>(650) 867-3450</td>
  </tr>
  <tr>
    <td>Parent Account</td>
    <td></td>
    <td>Fax</td>
    <td></td>
  </tr>
  <tr>
    <td>Account Number</td>
    <td>CC978213</td>
    <td>Website</td>
    <td>http://www.gene-point.com</td>
  </tr>
  <tr>
    <td>Account Site</td>
    <td></td>
    <td>Ticker Symbol</td>
    <td></td>
  </tr>
  <tr>
    <td>Type</td>
    <td>Customer - Channel</td>
    <td>Ownership</td>
    <td>Private</td>
  </tr>
  <tr>
    <td>Industry</td>
    <td>Biotechnology</td>
    <td>Employees</td>
    <td>265</td>
  </tr>
  <tr>
    <td>Annual Revenue</td>
    <td>€30,000,000</td>
    <td>SIC Code</td>
    <td>3712</td>
  </tr>
  <tr>
    <td>Billing Address</td>
    <td>345 Shoreline Park<br>Mountain View, CA 94043<br>USA<br>Mountain View, CA</td>
    <td>Shipping Address</td>
    <td>345 Shoreline Park<br>Mountain View, CA 94043<br>USA</td>
  </tr>
  <tr>
    <td>Customer Priority</td>
    <td>Low</td>
    <td>SLA</td>
    <td>Bronze</td>
  </tr>
  <tr>
    <td>SLA Expiration Date</td>
    <td>15/12/2017</td>
    <td>SLA Serial Number</td>
    <td>7324</td>
  </tr>
  <tr>
    <td>Number of Locations</td>
    <td>1</td>
    <td>Upsell Opportunity</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Active</td>
    <td>Yes</td>
    <td>Last Modified By</td>
    <td></td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Genomics company engaged in mapping and sequencing of the human genome and developing gene-based drugs</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Custom Links</td>
    <td>Billing</td>
    <td></td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td>Edit</td>
    <td>Delete</td>
    <td>Include Offline</td>
    <td>Create PDF</td>
    <td>Create PDF (With KeyValue)</td>
  </tr>
</table>

&lt;page_number&gt;100&lt;/page_number&gt;

---


## Page 101

1. See the result. The data we have provided via APEX is used to replace the Mergefields in the PDF.

**KEY-VALUE DATASOURCE:**

23-05-2019
John Smith
info@cloudsense.com

**Custom parameter for SOQL DataSource**

Until now we only saw that there is one SOQL parameter that you can use- recordId. That parameter is available by default, but you can extend the parameters easily via APEX. See the highlighted code on how to create an extra parameter.

```java
global class DemoConvertController {

    webService static String convertToPdf(Id docConfigId, Id objectId) {
        /**
        System.debug('docConfig: ' + docConfigId);
        System.debug('objectId: ' + objectId);

        Map<String, Object> inputMap = new Map<String, Object>();
        inputMap.put('recordId', objectId);

        /* Again create a Map<String, String>. This can contains anything you like. But, formatted to a String */
        Map<String, String> constantsMap = new Map<String, String>();
        /* Example: We get todays date. The key maps to the 'Data Source Field/Key' inside the Data Source */
        constantsMap.put('DATE_NOW', DateTime.Now().format('dd-MM-yyyy'));
        constantsMap.put('CURRENT_USER_NAME', System.UserInfo.getName());
        constantsMap.put('CURRENT_USER_EMAIL', System.UserInfo.getUserEmail());

        csdg__Data_Source__c constantsDS = [SELECT Id FROM csdg__Data_Source__c WHERE Name = 'Constants (DEMO ADV)' Limit 1];
        /* Add this constantsMap to your input parameter. Don't forget to use the Salesforce Id of the Data Source (Type==KEYVALYE) as key (!) */
        inputMap.put(constantsDS.Id, constantsMap);

        //Add a constant to be used by the Current User query
        inputMap.put('userId', System.UserInfo.getUserId());
```
&lt;page_number&gt;101&lt;/page_number&gt;

---


## Page 102

java
csdg.DocGenerationWrapper result;
if (docConfigId != null) {
    result = csdg.DocumentDataHandler.generate(docConfigId,
    objectId, inputMap);
} else {
    result = new csdg.DocGenerationWrapper();
}

return result.attachmentId;
//return null;
}
```

```java
@AuraEnabled
global static String convertToPdfLightning(Id docConfigId, Id
objectId) {

    return convertToPdf(docConfigId, objectId);
    //return null;
}
}
```

In this example, we will query user data via a SOQL DataSource. The user's identifier to query comes as an extra parameter.

1. Create the SOQL DataSource

You can see that the parameter in the SOQL is different from recordId. This is perfectly possible if you provide the parameter via APEX. Mind that the Type is Single sObject!

&lt;img&gt;A screenshot showing the "Data Source" section with "Current User (DEMO ADV)" selected. Below it, under "Data Source Detail", there are sections for "General", "Child Data Source Settings", and "Query Settings". The "General" section shows "Data Source Name: Current User (DEMO ADV)", "Description" field is empty, and "Record Type: SOQL [Change]", "Type: Single sObject". The "Child Data Source Settings" section has fields for "Parent Data Source", "Grouping Field Name", "Grouping Field Type: Id", and "Parent Query Field Name". The "Query Settings" section contains a SOQL query: "SELECT Id, Name, Email FROM User WHERE Id = :userId". Buttons for "Edit", "Delete", and "Clone" are visible.&lt;/img&gt;

SELECT Id, Name, Email FROM User WHERE Id = :userId

1. Open the Document Generation User Interface (via the Doc Config) and link this Data Source to the Doc Config by clicking Add Data Source in the navigation pane. As this is a SOQL, all fields will be pre-filled.
2. Create Config Types.

&lt;img&gt;A screenshot showing a form titled "LOGGEDON_USER_NAME" with two columns. The first column has headers "Type" and "Merge field". The second column has headers "Datasource" and "Datasource field". There are no rows currently filled in the table.&lt;/img&gt;

&lt;page_number&gt;102&lt;/page_number&gt;

---


## Page 103

<table>
  <tr>
    <td>SINGLE</td>
    <td>LOGGEDON_USER_NAME</td>
    <td>Current User (DEMO ADV)</td>
    <td>Name</td>
  </tr>
</table>

# Criteria
[Add Criteria]

---

# LOGGEDON_USER_EMAIL
<table>
  <tr>
    <td>Type</td>
    <td>Merge field</td>
    <td>Datasource</td>
    <td>Datasource field</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>LOGGEDON_USER_EMAIL</td>
    <td>Current User (DEMO ADV)</td>
    <td>Email</td>
  </tr>
</table>

# Criteria
[Add Criteria]

1. Save the Doc Config with Document Generation.
2. Create the PDF

&lt;img&gt;GenePoint logo&lt;/img&gt; GenePoint
[Customize Page] | [Edit Layout] | [Printable View] | [Help for this Page ?]

[Hide Feed] Click to add topics: [i]

[Post] [File] [New Task] More ▾

Write something...

[Share]
[Follow]
Followers
No followers.

[Show All Updates]

There are no updates.

[Back to List: Accounts]

Contacts [1] | Opportunities [3] | Cases [2] | Open Activities [0] | Activity History [0] | Notes & Attachments [5+] | Partners [0]

## Account Detail
<table>
  <tr>
    <td>Account Owner</td>
    <td>&lt;img&gt;User icon&lt;/img&gt;</td>
  </tr>
  <tr>
    <td>Account Name</td>
    <td>GenePoint [View Hierarchy]</td>
  </tr>
  <tr>
    <td>Parent Account</td>
    <td></td>
  </tr>
  <tr>
    <td>Account Number</td>
    <td>CC978213</td>
  </tr>
  <tr>
    <td>Account Site</td>
    <td></td>
  </tr>
  <tr>
    <td>Type</td>
    <td>Customer - Channel</td>
  </tr>
  <tr>
    <td>Industry</td>
    <td>Biotechnology</td>
  </tr>
  <tr>
    <td>Annual Revenue</td>
    <td>€30,000,000</td>
  </tr>
  <tr>
    <td>Billing Address</td>
    <td>345 Shoreline Park<br>Mountain View, CA 94043<br>USA<br>Mountain View, CA</td>
  </tr>
  <tr>
    <td>Customer Priority</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>SLA Expiration Date</td>
    <td>15/12/2017</td>
  </tr>
  <tr>
    <td>Number of Locations</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Active</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Genomics company engaged in mapping and sequencing of the human genome and developing gene-based drugs</td>
  </tr>
  <tr>
    <td>Custom Links</td>
    <td>[Billing]</td>
  </tr>
</table>

[Edit] [Delete] [Include Offline] [Create PDF] [Create PDF (With KeyValue)]

Rating Cold
Phone (650) 867-3450
Fax
Website http://www.gene-point.com
Ticker Symbol
Ownership Private
Employees 265
SIC Code 3712
Shipping Address 345 Shoreline Park<br>Mountain View, CA 94043<br>USA
SLA Bronze
SLA Serial Number 7324
Upsell Opportunity Yes
Last Modified By

[Edit] [Delete] [Include Offline] [Create PDF] [Create PDF (With KeyValue)]

1. Validate the PDF. The Mergefields will be replaced with data from the SOQL DataSource.

## Dynamic images

Document Generation can generate your documents with images imbedded in the document, but in some cases your images have to be added dynamically. This can be because they change quite often, there are a lot of them and they are dependent on the data you serve to Document Generation, etc.

With Document Generation, you have full control over the size and resolution of your images.

&lt;page_number&gt;103&lt;/page_number&gt;

---


## Page 104

Adding dynamic pictures has an impact on performance. Make sure to only use this when it is really required and make sure that your image is sized correctly. Do not use a photo of 5MB but instead reduce the size of the photo to, e.g. 150KB. In most cases, the image quality will not deteriorate noticeably.

As indicated, the image size and resolution can be controlled at design time. In the document, you will have a placeholder image at the exact location and with the exact size you want it to be.

To reduce document size, use the same placeholder image everywhere, e.g. a grey square that you copy paste to every location you need a dynamic picture in.

In order for Document Generation to map your config to your image, you will have to change the image name. This can be done as follows:

1. Select the image
2. In the Picture Tools ribbon, enable Selection Pane
3. In the Selection Pane, you can change the name to the Mergefield you want. This works in just the same way as any other Mergefield for Document Generation.

&lt;img&gt;Screenshot of Microsoft Word interface showing "PICTURE TOOLS" tab selected, with "FORMAT" sub-tab active. The "HOME" tab is also visible. The "Selection Pane" is open on the right, displaying two items: "[YourLogo!]" and "[AccountLogo!]". A document area shows a placeholder image with "Dynamic pictures:" and "Your Logo:" labels.&lt;/img&gt;

Create the logo DataSource

1. In SFDC:
    * Make sure the DataSource RecordType is PICTURE LIST
    * Image source: DOCUMENTS
    * Image name: Document Unique Name, CloudSense_Logo
    * Parent Query Field Name: folder the document resides in: csdg

&lt;img&gt;Screenshot of Salesforce Data Source page for "CLOUDSENSE LOGO". It shows the Data Source Detail section with fields like Data Source Name, Description, Record Type (PICTURE LIST), and a button labeled "DocConfig Datasources".&lt;/img&gt;

&lt;page_number&gt;104&lt;/page_number&gt;

---


## Page 105

Child Data Source Settings

Parent Data Source

Edit Delete Clone

1. In Document Generation
    * Add the DataSource to the DocConfig via the Document Generation User Interface

Create the account DataSource

1. In SFDC:
    * Go to the Account (DEMO ADV) DataSource
    * In the Data Sources related list, create a new DataSource
    * Make sure the DataSource RecordType is PICTURE LIST
        * Data Source Name: Account Picture (DEMO ADV)
        * Image source: ATTACHMENTS
        * Image name: The name of the attachment: logo
        * Parent Query Field Name: Id of the parent object: Id

&lt;img&gt;
Data Source
Account Picture (DEMO ADV)
« Back to List: Data Sources
&lt;/img&gt;

Data Source Detail

General

Data Source Name Account Picture (DEMO ADV)
Description

Record Type PICTURE LIST [Change]
Image source ATTACHMENTS
Image Name logo

Child Data Source Settings

Parent Data Source Account (DEMO ADV)

Edit Delete Clone

If your Org uses Files instead of Attachments, change the Image source to FILES

1. In Document Generation
    * Under DataSource, click the + button to add a new child DataSource
    * All is pre-filled, just click the OK button and save the DocConfig

Account (DEMO ADV)

<table>
  <tr>
    <td>Type</td>
    <td>Identifier</td>
  </tr>
  <tr>
    <td>SINGLE</td>
    <td>00D0Y000000pPGP_a010Y00000XRa06</td>
  </tr>
</table>

DataSource &lt;img&gt;Reload from SFDC&lt;/img&gt;

Name

Account Picture (DEMO ADV)

Unique identifier

00D0Y000000nPGP_a010Y000000XRi6i

&lt;page_number&gt;105&lt;/page_number&gt;

---


## Page 106

Type
Picture

Fields
Make sure to update the field types accordingly and validate that the fields in SFDC are copied correctly!

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>base64</td>
      <td>TEXT</td>
    </tr>
    <tr>
      <td>name</td>
      <td>TEXT</td>
    </tr>
    <tr>
      <td>parentId</td>
      <td>TEXT</td>
    </tr>
  </tbody>
</table>

Parent query field
Id

Grouping field
parentId

OK Cancel

Create the logo ConfigType
1. Select the Type PICTURE.
2. Click OK and Save

Create the account ConfigType
1. Create the Account Config Type
2. Click OK and Save

If you link this ConfigType to a Parent ConfigType that has a DataSource of type LIST, you will see that the specific image linked to the parent is shown for every record in the parent.

Create the PDF
First, make sure that you have the data set correctly 1. Add an image to the Attachments of the Account you are using

Notes & Attachments
New Note Attach File View All
Action Type Title Related To Last Modified

&lt;page_number&gt;106&lt;/page_number&gt;

---


## Page 107

Edit | View | Del Attachment logo GenePoint 23/08/2017 14:10

1. Make sure the name is logo, edit the attachment if required Next, generate the PDF

Customize Page | Edit Layout | Printable View | Help for this Page ?

&lt;img&gt;GenePoint logo&lt;/img&gt; GenePoint
&lt;img&gt;Twitter icon&lt;/img&gt; &lt;img&gt;Facebook icon&lt;/img&gt; &lt;img&gt;LinkedIn icon&lt;/img&gt; &lt;img&gt;YouTube icon&lt;/img&gt;

Hide Feed Click to add topics: i

Post File New Task More ▼
Write something... Share

Follow
Followers
No followers.

Show All Updates

There are no updates.

« Back to List: Accounts

Contacts [1] | Opportunities [3] | Cases [2] | Open Activities [0] | Activity History [0] | Notes & Attachments [5+] | Partners [0]

Account Detail

<table>
  <tr>
    <td>Account Owner</td>
    <td>&lt;img&gt;User icon&lt;/img&gt;</td>
    <td>Rating</td>
    <td>Cold</td>
  </tr>
  <tr>
    <td>Account Name</td>
    <td>GenePoint [View Hierarchy]</td>
    <td>Phone</td>
    <td>(650) 867-3450</td>
  </tr>
  <tr>
    <td>Parent Account</td>
    <td></td>
    <td>Fax</td>
    <td></td>
  </tr>
  <tr>
    <td>Account Number</td>
    <td>CC978213</td>
    <td>Website</td>
    <td>http://www.genepoint.com</td>
  </tr>
  <tr>
    <td>Account Site</td>
    <td></td>
    <td>Ticker Symbol</td>
    <td></td>
  </tr>
  <tr>
    <td>Type</td>
    <td>Customer - Channel</td>
    <td>Ownership</td>
    <td>Private</td>
  </tr>
  <tr>
    <td>Industry</td>
    <td>Biotechnology</td>
    <td>Employees</td>
    <td>265</td>
  </tr>
  <tr>
    <td>Annual Revenue</td>
    <td>€30,000,000</td>
    <td>SIC Code</td>
    <td>3712</td>
  </tr>
  <tr>
    <td>Billing Address</td>
    <td>345 Shoreline Park<br>Mountain View, CA 94043<br>USA<br>Mountain View, CA</td>
    <td>Shipping Address</td>
    <td>345 Shoreline Park<br>Mountain View, CA 94043<br>USA</td>
  </tr>
  <tr>
    <td>Customer Priority</td>
    <td>Low</td>
    <td>SLA</td>
    <td>Bronze</td>
  </tr>
  <tr>
    <td>SLA Expiration Date</td>
    <td>15/12/2017</td>
    <td>SLA Serial Number</td>
    <td>7324</td>
  </tr>
  <tr>
    <td>Number of Locations</td>
    <td>1</td>
    <td>Upsell Opportunity</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Active</td>
    <td>Yes</td>
    <td>Last Modified By</td>
    <td></td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Genomics company engaged in mapping and sequencing of the human genome and developing gene-based drugs</td>
  </tr>
  <tr>
    <td>Custom Links</td>
    <td>Billing</td>
    <td></td>
    <td></td>
  </tr>
</table>

Edit Delete Include Offline Create PDF Create PDF (With KeyValue)

When you created the document, the images from Salesforce.com will be inserted dynamically, but the size and position will be exactly as those in the template:

Dynamic pictures:

Your Logo:
&lt;img&gt;CloudSense logo&lt;/img&gt;

&lt;img&gt;CloudSense logo&lt;/img&gt;

&lt;page_number&gt;107&lt;/page_number&gt;

---


## Page 108

Bigger picture:

# Dynamic Tables

Document Generation supports the creation of dynamic tables in generated documents. This is required when the structure of the table is not known at design time.

This feature will be particularly useful in scenarios where, based on a condition, the table will have fewer or more columns.

Such tables must be configurated in a specific way. The following chapter describes how.

# Configuration Requirements

As with any Document Generation configuration, here is what is needed:

*   KeyValue data source for columns of type list of sObjects
*   KeyValue data source for rows of type list of sObjects
*   Actionable 'Before' for creating dynamic data for columns and row
*   Document template with defined merge fields
*   Doc Config setup for data source and config types

For the configuration, in this document we will consider following scenario/structure:

*   Document will be generated on Opportunity
*   Parent data source will be a list of OpportunityItems and we will name it as "Opportunity Products". For the 1st OpportunityItem we will have a table with 1 column, for the 2nd we will have a table with 2 columns and so on to demonstrate dynamic table creation using Document Generation.
*   Row and Column data sources will be created as child data sources of the "Opportunity Products" data source.

## Opportunity Products Datasource

This is the parent data source to get OpportunityLineItems of an Opportunity.

&lt;img&gt;Screenshot showing the "General" section of a data source configuration. It includes:
- Data Source Name: Opportunity Products
- Record Type: SOQL
- Type: List of sObjects
- Description: Datasource to test dynamic columns
&lt;/img&gt;

&lt;img&gt;Screenshot showing the "Child Data Source Settings" section of a data source configuration. It includes:
- Parent Data Source (empty field)
- Grouping Field Name (empty field)
- Grouping Field Type (empty field)
- Id (empty field)
&lt;/img&gt;

&lt;page_number&gt;108&lt;/page_number&gt;

---


## Page 109

Patient Query Field Name

▼ Query Settings

SQL
SELECT OpportunityId, Opportunity.Name, Product2.Name, Quantity, TotalPrice, Product2Id, Id FROM OpportunityLineItem WHERE OpportunityId = :recordId

# Column Datasource

▼ General

Data Source Name
COLUMN REPEATER - Columns Data

Description

Customer Data Source Id
00D1t000000FoDM_a031t00000iN5Cb 1

Record Type
KEYVALUE

Type

List of sObjects

▼ Child Data Source Settings

Parent Data Source
Opportunity Products

Grouping Field Name
parentId

Grouping Field Type
Id

Parent Query Field Name
Id

Note the above Customer Data Source Id (00D1t000000FoDM_a031t00000iN5Cb) & Child Data Source settings that will be required when coding Actionable class.

# Row Datasource

▼ General

Data Source Name
ROW REPEATER - Rows Data

Description

Customer Data Source Id
00D1t000000FoDM_a031t00000iN5Cl 3

Record Type
KEYVALUE

Type

List of sObjects

▼ Child Data Source Settings

Parent Data Source
Opportunity Products

Grouping Field Name
parentId

Grouping Field Type
Id

Parent Query Field Name
Id

Note the above Customer Data Source Id (00D1t000000FoDM_a031t00000iN5Cl) & Child Data Source settings that will be required when coding Actionable class.

# Actionable Class

```apex
global class MyActionable_ColumnRepeaterDemo implements csdg.AbstractBeforeActionable {

    global void execute(
        csdg_Actionable_c actionable,
        Id docConfig, Id objectId, Map<String, Object> inputMap,
        csdg.ConvertController.ConvertDataModel cdm
    ) {

        //DataSource ids of column and row data sources
```
&lt;page_number&gt;109&lt;/page_number&gt;

---


## Page 110

java
String colsDs = '00D1t000000FoDM_a031t00000iN5Cb';
String rowsDs = '00D1t000000FoDM_a031t00000iN5C1';

List<csdg__Data_Source__c> dss = [select
    id, csdg__customerdatasourceid__c
from csdg__data_source__c
where csdg__customerdatasourceid__c = :colsDs
or csdg__customerdatasourceid__c = :rowsDs
];

Map<String, csdg__Data_Source__c> dsMap = new Map<String,
csdg__Data_Source__c>();

for (csdg__Data_Source__c ds : dss) {
    dsMap.put(ds.csdg__CustomerDataSourceId__c, ds);
}

List<OpportunityLineItem> oppProds = [
    select id, product2.name
from OpportunityLineItem
where opportunityid = :objectId
];

//Data structure for column and row data.
List<Map<String, String>> colDataList = new List<Map<String,
String>>();
List<Map<String, String>> rowsDataList = new List<Map<String,
String>>();

/*
* To showcase dynamic table,
* columns will be dynamically added for each product.
*/

Integer columnCounter = 1;
for (OpportunityLineItem oppProd : oppProds) {

    //Following loop is to populate data for column headers.
    for (Integer colCounter = 0; colCounter < columnCounter;
        ++colCounter) {
        Map<String, String> colData = new Map<String, String>();

        //parentId will link data column datasource to the parent
        //datasource
        colData.put('parentId', oppProd.Id);
        colData.put('header', 'Col-' + (colCounter + 1));

        //add map to the column datasource list
        colDataList.add(colData);
    }

    /*
     * Following loop is to populate data for cells of every
```
&lt;page_number&gt;110&lt;/page_number&gt;

---


## Page 111

java
columnm-row.
    * Here we are adding 4 rows for every column. The data can
    be complex and
    * be retrieved using SQOL.
    */
    for(Integer rowCounter = 1; rowCounter <= 4; ++rowCounter) {
        Map<String, String> rowsData = new Map<String, String>();

        //Relate row to the parent datasource via parentId
        rowsData.put('parentId', oppProd.Id);

        for(Integer colCount = 0; colCount < columnCounter;
            ++colCount) {
            if (colCount == 0) {

                /*
                * Notice that the key for relating row with the
                column is row_item for
                * 1st row
                */
                rowsData.put(
                    'row_item',
                    'row[' + rowCounter + '][' + (colCount+1) +']'
                );

            } else {
                /*
                * Notice that the key for relating row with the
                column is
                * row_item + col number for 2nd row onwards.
                */
                rowsData.put(
                    'row_item_' + colCount,
                    'row[' + rowCounter + '][' + (colCount+1) +']'
                );
            }
        }

        //add map to row datasource list
        rowsDataList.add(rowsData);
    }

    //increment the counter to have an additional column for the
    next product table.
    columnCounter++;
}

/*Add column data and row data to the inputMap.
* inputMap will be used to get data for merge
* fields of table
*/
inputMap.put(dsMap.get(colsDs).Id, colDataList);
```

&lt;page_number&gt;111&lt;/page_number&gt;

---


## Page 112

java
}
}
```

Please read the comments in the class above on how actionable is used to populate the data for column and row data sources. Notice the use of parentId and how the row cell is linked to the column using row_item_.

Doc Config

**Data Sources**
*   Home
*   Add DataSource
    *   Opportunity Products
        *   COLUMN REPEATER - Columns Data
        *   ROW REPEATER - Rows Data

**Config Types**
*   Add ConfigType
    *   Quick find
    *   TABLE
    *   COL_ITEM
    *   COL_ITEM
    *   ROW
    *   ROW_COL_VALUE
    *   PROD_NAME

**Data Sources**

**Opportunity Products**
*   Type
    *   LIST
*   Identifier
    *   00D1t000000FoDM_a031t00000iN5CM

**COLUMN REPEATER - Columns Data**
*   Type
    *   LIST
*   Identifier
    *   00D1t000000FoDM_a031t00000iN5Cb

**ROW REPEATER - Rows Data**
*   Type
    *   LIST
*   Identifier
    *   00D1t000000FoDM_a031t00000iN5CI

**Config types**

**TABLE**
*   Type
    *   TABLE_ROW
*   Merge field
    *   TABLE
*   Datasource
    *   Opportunity Products
*   Datasource field

**COL_ITEM**
*   Type
    *   SINGLE
*   Merge field
    *   COL_ITEM
*   Datasource
*   Datasource field
    *   header

**Criteria Rules**
*   Add Criteria Rule

**ROW**
*   Type
    *   TABLE_ROW
*   Merge field
    *   ROW
*   Datasource
    *   ROW REPEATER - Rows Data
*   Datasource field

**ROW_COL_VALUE**
*   Type
    *   SINGLE_FOR_TABLE_COLUMN_REPEATER
*   Merge field
    *   ROW_COL_VALUE
*   Datasource
*   Datasource field
    *   row_item

&lt;page_number&gt;112&lt;/page_number&gt;

---


## Page 113

PROD_NAME
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Merge field</th>
      <th>Datasource</th>
      <th>Datasource field</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SINGLE</td>
      <td>PROD_NAME</td>
      <td></td>
      <td>Product2.Name</td>
    </tr>
  </tbody>
</table>

Criteria Rules
Add Criteria Rule

Document Template

Finally, the document template with the merge fields will look like this:

<table>
  <tr>
    <td colspan="2">[[!TABLE!]]This is the table we will use to repeat for every Opp Product</td>
  </tr>
  <tr>
    <td colspan="2">[[!PROD_NAME!]]</td>
  </tr>
  <tr>
    <td colspan="2">[[!ROW!]]</td>
  </tr>
  <tr>
    <td>[[!COL_ITEM!]]</td>
    <td>[[!ROW_COL_VALUE!]]</td>
  </tr>
</table>

Output Document

Hi, this is the main document.

This is the table we will use to repeat for every Opp Product

GenWatt Diesel 200kW

<table>
  <tr>
    <td></td>
    <td>Col-1</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[1][1]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[2][1]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[3][1]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[4][1]</td>
  </tr>
</table>

This is the table we will use to repeat for every Opp Product

GenWatt Diesel 10kW

<table>
  <tr>
    <td></td>
    <td>Col-1</td>
    <td>Col-2</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[1][1]</td>
    <td>row[1][2]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[2][1]</td>
    <td>row[2][2]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[3][1]</td>
    <td>row[3][2]</td>
  </tr>
  <tr>
    <td>[[!ROW!]]</td>
    <td>row[4][1]</td>
    <td>row[4][2]</td>
  </tr>
</table>

This is the table we will use to repeat for every Opp Product

GenWatt Gasoline 2000kW

&lt;page_number&gt;113&lt;/page_number&gt;

---


## Page 114

<table>
<thead>
<tr>
<td></td>
<td>Col-1</td>
<td>Col-2</td>
<td>Col-3</td>
</tr>
</thead>
<tbody>
<tr>
<td>[[!ROW!]]</td>
<td>row[1][1]</td>
<td>row[1][2]</td>
<td>row[1][3]</td>
</tr>
<tr>
<td>[[!ROW!]]</td>
<td>row[2][1]</td>
<td>row[2][2]</td>
<td>row[2][3]</td>
</tr>
<tr>
<td>[[!ROW!]]</td>
<td>row[3][1]</td>
<td>row[3][2]</td>
<td>row[3][3]</td>
</tr>
<tr>
<td>[[!ROW!]]</td>
<td>row[4][1]</td>
<td>row[4][2]</td>
<td>row[4][3]</td>
</tr>
</tbody>
</table>


# Appendix

## Validate object settings

As these settings are all pre-filled on Document Generation 1.18+ These settings have been kept in case of needing to troubleshoot permissions or upgrade purposes

1. Validate the Doc Config object settings
    a. Navigate to Setup > Object Manager.
    b. Click Doc Config to get to the settings of the Doc Config.

&lt;img&gt;Screenshot showing the "Setup > Object Manager" section with "Doc Config" selected. The left sidebar shows sections like "Details", "Fields & Relationships", "Page Layouts", "Lightning Record Pages", and "Buttons, Links, and Actions". The right panel under "Page Layouts" lists two items: "Document Config Main Layout v2.0" and "Document Config Template Layout v2.0". Buttons at the top right include "Quick Find", "New", and "Page Layout Assignment".&lt;/img&gt;

c. Click Page Layouts > Page Layout Assignment. Profiles should have the following RecordType assignment:

<table>
<thead>
<tr>
<th>Record Type</th>
<th>Assignment</th>
</tr>
</thead>
<tbody>
<tr>
<td>Master Document</td>
<td>Config Main Layout v2.0</td>
</tr>
<tr>
<td>EMAIL Document</td>
<td>Config Main Layout v2.0</td>
</tr>
<tr>
<td>Main Excel Document</td>
<td>Document Config Main Layout v2.0</td>
</tr>
<tr>
<td>Main Word Document</td>
<td>Document Config Main Layout v2.0</td>
</tr>
<tr>
<td>Static PDF Document</td>
<td>Config Main Layout v2.0</td>
</tr>
<tr>
<td>Template Word Document</td>
<td>Document Config Template Layout v2.0</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="4">Record Types</th>
</tr>
<tr>
<th>Master</th>
<th>EMAIL</th>
<th>Main Excel Document</th>
<th>Main Word Document</th>
</tr>
</thead>
<tbody>
<tr>
<td>Document Config Main Layout v2.0</td>
<td>Document Config Main Layout v2.0</td>
<td>Document Config Main Layout v2.0</td>
<td>Document Config Main Layout v2.0</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">Record Types</th>
</tr>
<tr>
<th>Static PDF</th>
<th>Template Word Document</th>
</tr>
</thead>
<tbody>
<tr>
<td>Document Config Main Layout v2.0</td>
<td>Document Config Template Layout v2.0</td>
</tr>
</tbody>
</table>

&lt;page_number&gt;114&lt;/page_number&gt;

---


## Page 115

1. a. Click the Main Word Document RecordType. Under Picklist Available for Editing, edit Delivery Option.

Record Type
**Main Word Document (Managed)**
* Back to Custom Object: Doc Config

Use the Edit button to change the properties of this record type. Use the Edit links in the Picklist Values related list to choose the picklist values available for records with this record type.

This Record Type is managed, meaning that you may only edit certain attributes. Display More Information

<table>
  <tr>
    <td>Record Type Label</td>
    <td>Main Word Document</td>
    <td>Active</td>
    <td>☑</td>
  </tr>
  <tr>
    <td>Record Type Name</td>
    <td>MAIN</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Namespace Prefix</td>
    <td>csgd</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Installed Package</td>
    <td>CloudSense Creator</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Main document that can include multiple templates.</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Created By</td>
    <td></td>
    <td>Modified By</td>
    <td></td>
  </tr>
</table>

Picklists Available for Editing
<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Field</th>
      <th>Modified Date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Edit</td>
      <td>Delivery option</td>
      <td>26/03/2019 09:26</td>
    </tr>
  </tbody>
</table>

Validate it like shown in the image:

Record Type Edit
# Delivery option

General Properties
<table>
  <tr>
    <td>Field Label</td>
    <td>Delivery option</td>
  </tr>
  <tr>
    <td>Record Type</td>
    <td>Main Word Document</td>
  </tr>
</table>

Picklist Values
Select an item from the Available Values list and add it to the Selected Values list value for this Record Type.

Available Values
--None--

Add
Remove

Selected Values
ATTACHMENTS
BASE64
FILES

Default ATTACHMENTS ▼

2. Validate the Data Source object settings
   a. In Setup, search for Object Manager using the Quick Find search box
   b. Click Data Source to get to the settings of the Data Source.
   c. Click Page Layouts > Page Layout Assignment.

&lt;page_number&gt;115&lt;/page_number&gt;

---


## Page 116

# Fields & Relationships

## Page Layouts

| PAGE LAYOUT NAME | CREATED BY | MODIFIED BY |
|---|---|---|
| Data Source KEY/VALUE Layout v2.0 |  |  |
| Data Source KEYVALUE Layout v2.0 |  |  |
| Data Source PICTURE LIST Layout |  |  |
| Data Source SOQL Layout v2.0 |  |  |
| Data Source STATIC VALUES Layout v1.0 |  |  |
| Data Source TRANSLATION PICKLIST Layout |  |  |

Page Layouts should have the following RecordType assignment:

<table>
<thead>
<tr>
<th>Record Type</th>
<th>Assignment</th>
</tr>
</thead>
<tbody>
<tr>
<td>Master</td>
<td>Data Source SOQL Layout v2.0</td>
</tr>
<tr>
<td>KEYVALUE</td>
<td>Data Source KEYVALUE Layout v2.0</td>
</tr>
<tr>
<td>PICKLIST TRANSLATION</td>
<td>Data Source TRANSLATION PICKLIST Layout</td>
</tr>
<tr>
<td>PICTURE LIST</td>
<td>Data Source PICTURE LIST Layout</td>
</tr>
<tr>
<td>SOQL</td>
<td>Data Source SOQL Layout v2.0</td>
</tr>
<tr>
<td>STATIC VALUES</td>
<td>Data Source STATIC VALUES Layout v1.0</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Record Types</th>
<th>Master</th>
<th>KEYVALUE</th>
<th>PICKLIST TRANSLATION</th>
<th>PICTURE LIST</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>Data Source SOQL Layout v2.0</td>
<td>Data Source KEYVALUE Layout v2.0</td>
<td>Data Source TRANSLATION PICKLIST Layout</td>
<td>Data Source PICTURE LIST Layout</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>Record Types</th>
<th>SOQL</th>
<th>STATIC VALUES</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>Data Source SOQL Layout v2.0</td>
<td>Data Source STATIC VALUES Layout v1.0</td>
</tr>
</tbody>
</table>

# Email Quick Action Setup

The Email Action is used to edit your email and change who you want to send it to from Salesforce with all the attached documents from Document Generation.

To set it up follow the following procedure:

1. Go to Object Manager on the object you want to use Document Generation on
2. Create a quick action on the object
    a. Type: Send Email
    b. Name: Any
    c. Save Quick Action
    d. Save the layout without making any changes
3. On the Object Manager listing of Object from Step 1 go to Page Layout
    a. From the lightning actions menu drag the Lighting action with the Name from step 2 onto your layout
    b. Save Layout
4. In the Document Generation application go to the Packs tab and create a new Pack for the Email
    a. Click New Pack
    b. Give the Pack any name
    c. The leading Doc Config needs to be the email doc config you wish to use
        i. Delivery for the leading Doc Config should be set to "Base64"
    d. Add any other Doc Configs to the pack that you want to send with your email

&lt;page_number&gt;116&lt;/page_number&gt;

---


## Page 117

i. Any Doc Configs that are to be included in the component should have their delivery set to "Files"

5. Create an actionable for the New Pack
    a. On the Page for the Pack you created in Step 4 click the Actionable Dropdown and click New Actionable
    b. Type: Email Doc Config for Quick Action, click Next
    c. Actionable Name: Any
    d. When: After Generation
    e. Class: csdg.Actionable_EmailDocConfigQuickAction
    f. Action Object: Object from Step 1.
    g. Email Target Object: Data Source that selects the Primary contact for your opportunity
    h. Action Name: API Name from Step 2
    i. Active: Click the checkbox to activate the Actionable

6. On the Page for the Object from step 1 go to the Edit Page
    a. On the Activity section Add the Document Generation Component (Cloudsense Creator Doc Configs)
    b. On the Cloudsense Creator Doc Config set the Pack ID from step 4

7. On the Page for the Object from step 1 click the Document Type Component from step 6
    a. The document should be generated
    b. The document should be attached to the Edit Email screen and the user routed to the edit Email screen

&lt;page_number&gt;117&lt;/page_number&gt;