# Orders and Subscriptions Telecoms Module User Guide R36 MR1

1
Orders and Subscriptions Telecoms Module - User Guide R36
Maintenance Release 1 R36 MR1
User Guide R36 Maintenance Release 1 R36 MR1
June 2023
File Modified
CloudSense Orders and Subscriptions Telecoms Module R36 MR1 User Guide.
pdf
Aug 15, 2023 by Jan
Hinkelman
Contents
Package Details
Please refer to the Release Notes for the package installation details.
It is recommended that any package updates are regression-tested in a sandbox before installing in a production
environment as these cannot be rolled back.
Minimum Requirements
The following packages must be installed before the Module can be installed:
Configurator
Orchestrator
Orders and Subscriptions Codebase
Messaging
Additional Requirements
Orders and Subscriptions Telecoms Link Package (required only if used in conjunction with the Sales Console)
Orders and Subscriptions Connected App (required only if the O&S Service is used)
References to The Module in Document
For the remainder of this document, The O&S Telecoms Module is referred to as "The Module".
Known Issues
Please refer to the section Known Issues taking particular note of issue 1.
Introduction

2
CloudSense Order Management (CSOM) can be used as a standalone order management application on the Force.
com platform. However, when used together with the Salesforce Sales and Service clouds, CSOM provides the
glue between the two "Clouds" with full lifecycle order management.
As part of CSOM, Orders & Subscriptions (O&S) sits at the heart of the CSOM package linking the sales process to
the delivery process and subsequently to the billing and collections processes and ending in the support, renewal,
and change processes.
The Module is an application provided as part of the O&S infrastructure; supported by CloudSense Orchestrator, it
provides the capability to govern how the various components in Salesforce and CSOM will interact together,
thereby implementing an out-of-the-box full order management application covering
Order generation

3
Order fulfillment
In-Flight changes
Change orders (MACD)
With full delta identification
Key O&S Objects
The O&S data model package provides data model infrastructure to support the modelling of any order
management scenario. The key objects in this data model are shown in the following high-level ERD

4
1.
2.
NOTE: The Module supports the usage of either the Custom CloudSense Asset object or the
standard Salesforce Asset object. The Salesforce Asset is used by default.
Order
An order is one or more instructions to execute certain actions. It is used to represent a container on basket level
which contains a representation of three types of concepts:
Delivery of products
Short delivery life cycle
Order is complete on delivery of the product
Charges are non-recurring
For example An additional handset or a replacement router
Provisioning of Services
Extended delivery life cycle
Results in a Subscription with one or more Services
Long-term contract
Service support relationship
For example Broadband and TV
Change of existing Subscriptions and Services
Upgrade
Downgrade
Relocation
Cancellation
Order Product
The Order Product record represents an envelope for the delivery of products and provisioning of Services based
on one commercial entity (the root item in the Product Configuration hierarchy).
In the previous release, an order record was generated for each root item in the Product Configuration hierarchy.
Previously, such orders had the order type field "Product Order" or "Package Order". This is now obsolete.
Based on the product type, there are two types of Order Products. If the product type is set to "Subscription", the
Order Product type will be set to "Subscription". If the product type is set to "Delivery", the Order Product type will
be "One Time Purchase".
There are two different decomposition options for generating an Order Product.
One Order Product is generated for all units of the Product Configuration quantity
One Order Product is generated for each unit of the Product Configuration quantity
The strategy is configured at the Product Definition Level, specified on the Boolean field 'Order Product per Unit of
Quantity' on Product Definition.
If the 'Order Product per Unit of Quantity' is unchecked, that means that only one Order Product will be created for
each root Product Configuration regardless of the quantity of root Product Configurations.
If the Order Product per Unit of Quantity’ is checked, that means that as many Order Products will be created as
the quantity of root Product Configurations.
Deliverable
A Deliverable record is a representation (in the system) of a short delivery of the product to a customer. For
example, an additional handset or a replacement router.

5
Deliverable Line Item
Deliverable Line Items can only exist for Deliverables, ("Delivery" product type).
Deliverable line items are:
Billable line items; and
Always "One-Off" charges
Ad-hoc Deliverable line items can also be created. These represent charges identified after the order capture
process in the CPQ is done. Ad-hoc order line items are always "One-Off" charges.
NOTE: When using ad-hoc Deliverable line items, it is always recommended that an approval
process is used to ensure that such ad-hoc charges are governed by a business process and cannot
be applied to a customer by mistake
Subscription
The Subscription object represents a commitment from the customer to consume one or more Services for a
length of time. At the same time, the Subscription is a commitment from the Service provider to provide one or
more Services.
In essence, the Subscription represents an envelope that commercially binds one or more Services together. These
Services are provided to a customer as one commercial entity (the Subscription) even though they are made up of
potentially standalone Services.
A Subscription contains one or more Services. For example, a broadband and TV Subscription would be made up
of 2 Services connected to one Subscription, with the additional constraint that broadband is required for the TV
Service to work.
In most cases, billing and change (MACD) processes should always be run from the context of the Subscription
(other than in the case of Solution Management).
NOTE: MACD = Move – Add – Change – Delete
Subscription Line Item
Subscription Line Items are:
Billable line items
Can be "One-Off" or "Recurring" charges
They are typically used when the price of a standalone Service item is different from the price of that item
when bundled together with some other items
Service
A Service record is a representation (in the system) of a long-lasting Service provided to a customer. Together, the
Service records provide a long-lasting view of:
All the Services to be provisioned for a customer
All current live Services delivered to a customer
The entire Service history linked to a customer
Service Line Item
Service Line Items are:

6
Billable line items
Can be "One-Off" or "Recurring" charges
Typically, a Service would have a recurring charge
Some Services may have no charges associated with them
Ad-hoc Service Line Items can also be created. These represent charges identified after the order capture process
in the CPQ is done. Ad-hoc Service Line Items are always "One-Off" charges.
NOTE: When using ad-hoc Service Line Items it is always recommended that an approval process is
used to ensure that such ad-hoc charges are governed by a business process and cannot be applied
to a customer by mistake
Asset
A record representing a logical or physical Deliverable of a Deliverable or Service. Examples of an Asset: - A
mobile handset is an example of an asset provided to a customer as part of a one-off Deliverable - A landline and
a router are two assets provided to a customer to enable them to use a broadband Service
The Module supports both the CloudSense Asset object and the standard Salesforce Asset object. By default,
Salesforce Assets are used. A System Administrator can select which variant is used by running a Visual Force
page named 'ObjectTypeSelector'.
Caution! The 'ObjectTypeSelector' page should be run, and the options there set, only once -
immediately after the O&S Codebase package is installed. If the Asset object type is changed after
some Assets have been created, there is no mechanism to migrate existing assets from one type to
another.
Solution
A Solution is a grouping mechanism to provide a wrapper around other objects when they are logically related due
to a business/client definition, but they don’t necessarily form a strict hierarchy. An example of a Solution:
A hub and spoke solution containing a hub and one or more spokes. The hub and each of the spokes
individually represent independent Subscriptions with one or more Services within each of them. However,
together they represent a Solution provided to a customer to fulfil a business need that the customer had.
Module Installation Process
The Module is distributed as a Force.com managed package and is installed in the standard way as described in
the following sections.
Start The Installation
Use the URL provided by CloudSense to install the desired version of the Module. Also, see chapter 1 of this user
guide.
Log Into A Salesforce Organisation
Log into your Salesforce organisation using your Salesforce credentials.

7
Install The Module Package
In the address bar, remove everything after .com/
In the example above, everything from /ui/setup/Setup?setupid=Quote should be removed and replaced with the
Module package link. In the end, the URL should look like this:
Press Enter.
NOTE: "na15" is the Salesforce server name and this will differ from one Salesforce organization to
another
Review The Package Installation Details

8
Choose The Security Level
Select your preferred setting, then click Next.
NOTE: Best practice when installing packages is to "Install for Admins Only". This ensures that
standard users are not given access to features of the package that they should not get access to.
NOTE: Once installed, profiles or permission sets can then be used to give permissions to non-admin
users
Install
Click Install.
Review the Installation Message

9
If the package takes too long to install (more than 2 to 3 minutes), the system will prompt you that the processing
will continue in batch mode, and you will be informed via email once the installation is complete.
Check Your Inbox
Once the installation is complete you will get an e-mail similar to this from Salesforce:
View Managed Packages
Navigate to Your Name | Setup then click on Installed Packages in the sidebar. You should see The Module
package.

10
Module Registration
The O&S package provides a pluggable architecture allowing order generation "Modules" to be plugged into the
O&S package. Plugin modules can also have versions. Therefore, to determine which "Module" will be used to
generate orders, both the module name and version number will need to be provided.
The Module package is such a module. The Module is automatically registered with the O&S package during
package installation.
NOTE: Since the module is automatically registered by the package installer, there is no need to re-
register it, except if the registration has been manually removed for some reason.
Currently, The Module package provides a single module version for order generation. To configure which Module
or version of a module should be used by the O&S package, the relevant module details should be set in the
custom setting mentioned in the previous section.
The following code registers a new module or a new version of a module:
// Delete the module with the following code:
List<CSORD__Registered_Module__c> regModuleList = [
select id
from CSORD__Registered_Module__c
where Name = 'CS Order Implementation Module Telco A'
];
if (!regModuleList.isEmpty()) {
delete regModuleList;
}
// Register the module with the following code:
CSORDCB.ModuleDefinition md = new CSORDCB.ModuleDefinition();
md.uniqueName = 'CS Order Implementation Module Telco A';
md.version = '1.0';
md.dataCarrierClassnameT = csordtelcoa.OrderModuleImpl.
OrderDataCarrier.class;
md.moduleManagerClassnameT = csordtelcoa.OrderModuleImpl.
OrderModuleManager.class;
md.orderManagerClassnameT = csordtelcoa.OrderModuleImpl.
OrderOrderManagerEx.class;
md.stateTransitionManagerClassnameT =
csordtelcoa.OrderModuleImpl.OrderStateTransitionManager.class;
md.legalStateTransitions = 'order:initialised;'
+ 'order:initialised,Order Submitted;'
+ 'order:initialised,In Progress;'
+ 'order:Order Submitted,In Progress;'
+ 'solution:initialised;'
+ 'Subscription:initialised;'
+ 'Subscription:initialised,Subscription created;'
+ 'Service:initialised;'
+ 'Service:initialised,Service created';
md.callbackResponderClassnameT =
csordtelcoa.OrderModuleImpl.OrderCallbackResponder.class;

11
CSORDCB.OrdersAndSubscriptions_API_V1 api = new CSORDCB.
OrdersAndSubscriptions_API_V1();
api.register(md);
The above code can be executed to register a new module or to re-register an already registered module. Re-
registering a module will not affect the data that has already been generated using that module.
NOTE: When creating a new sandbox from a production organisation that already has The Module
installed, the module will be copied to the new sandbox. However, the registration data will not be
copied (because it is a data record in an object) and therefore it will be necessary to register the
module using the code shown above.
Configuring Package Custom Settings
The Module includes custom settings that can be modified to suit the implementation of the current Salesforce
organisation. These are set up with the most common configuration when the package is installed, but can of
course be configured based on the requirements of the implementation.
NOTE: The following chapters in this user guide explain all of these options in detail
Activate The Essential Custom Settings
It is essential to set the following 2 custom settings before The Module is ready to be used on the current
Salesforce organisation.
Orders & Subscriptions Options
Activate this custom setting at the organisation level.
Make sure that, at a minimum, the following required settings are populated:
Name Description
Module Name

12
CS Order Implementation Module Telco
A
Module Version
Number
1.0
Change Types
Assign Values to the Product Type Picklist for Both Product Definition Record Types
The Product Definition object has 2 record types: "Package definition" and "Product Definition". For both of these
record types, move all the values of the 'Product Type' picklist in 'Picklists available for editing' ('Subscription',
'Delivery', 'Nothing') from 'Available Values' to 'Selected Values', set the default to 'Subscription' and click save.

13
After that, set the Product Type picklist to the appropriate value on all Product Definitions.
NOTE: If Product Type picklist values are not enabled for all Product Definition record types and
then set appropriately, the order generation process will fail.
Module High-Level ERD
The Module links the CloudSense Configurator with the Salesforce and O&S infrastructure. The following is a high-
level ERD highlighting all connections and fields added by The Module.
Order Generation
The Module extends the CloudSense CPQ order capture user journey by generating Orders and (in the case of
Subscription Orders) their respective order details which include:
Order Product
Subscriptions
Subscriptions Line Items

14
Services
Service Line Items
Deliverable
Deliverable Line Items
Assets
based on information captured during the CPQ order capture user journey. The package supports the generation
of orders and order details from CloudSense Product Baskets.
Basket-Based Order Generation
Custom Setting Setup
To generate orders from Product Baskets, the following field in the "Orders & Subscriptions Options" custom
setting is required to be set to "True".
Generate Orders From Basket
It is recommended that the following option is set to "True" to ensure that users are only able to generate orders
from synchronised baskets.
Enforce Synchronisation
What does a synchronized basket mean? In the context of The Module with the Product Basket, the
"Synchronized with Opportunity" flag serves as a mechanism to identify the Product Basket (out of
a potential many) to be used to generate orders and order details from.
NOTE: If "Enforce Synchronization" is set to false, then it is the responsibility of the underlying order
capture (or sales process) to ensure that only one Product Basket exists at the time of order
generation.
If the Product Basket is related to an Opportunity, then the following custom setting must be set to "True".
Basket Linked To Opportunity
The "Basket Linked To Opportunity" custom field denotes that generated orders and Subscriptions should be
linked to the Opportunity, not the basket. The following custom settings are optional.
Name Description
Batch Size The size of each batch chunk if the batch mode is used
Opportunity
Stages creating
orders
A CSV list listing the Opportunity stages which, if the Opportunity is set to any of them, The
Module will initiate the generation of orders and order details
Use Batch
Mode
Set this flag to true to ensure that order generation is done in batch mode. This option
should be used when processing a large number of Product Configurations within a Product
Basket
Standalone basket
In a scenario where a basket is not attached to an Opportunity, to facilitate order generation, a separate picklist
field on the Product Basket labeled "Basket Stage" must be set to the same value as that entered in the custom
setting "Opportunity Stages Creating Orders".

15
To maintain backwards compatibility, the Status picklist on the Product Basket can also be used to trigger order
generation. Please note that this scenario is now considered legacy and might be deprecated in the future.
Opportunity Page Layout Setup
The orders related list should be added to the Opportunity page layout as shown in the diagram below:
NOTE: The orders-related list should not have a "New Order" button as all orders should be
autogenerated by The Module. NO orders should be generated manually.
The orders related list should contain the following list of fields:
Order Name
Account
Primary Order
Status
Created Date
Order & Order Details Generation Process
When the Opportunity is set to any of the stages listed in the custom setting field "Opportunity Stages creating
orders", orders and order details are generated.
NOTE: The "Opportunity Stages creating orders" custom setting is defaulted to "Closed Won" if left
blank.
Order and order details generation is done based on the following rules:
If a product type picklist on the Product Configuration’s definition is set to 'Nothing' or the flag 'Ignore for
Order Decomposition' is checked on the Product Configuration, that configuration and all its Child Product
Configurations are ignored and nothing is generated from them
A Basket will produce:
one Basket Order record
one or more Order Line Item records if any basket level charges exist
Each top-level Product Configuration in the Product Basket (i.e. products that are not related to another
product as a child), will produce:
One or more Order Product records (related to the above order record)
A Subscription record (related to the above order and Order Product record)

16
One or more Subscription Line Items if the configuration’s definition record type equals "Package
Definition" (related to the above Subscription record)
A Service record if the configuration’s definition record type equals "Product Definition" (Service will be
related to the above Subscription, Order Product, and order records)
One or more Service Line Items if the configuration’s definition record type equals "Product Definition"
(related to the above Service record)
A Deliverable record if the configuration’s definition record type equals "Product Definition" (Deliverable
will be related to the above Order Product and order records)
One or more Deliverable line items if the configuration’s definition record type equals "Product Definition"
(related to the above Deliverable record)
Each child-level Product Configuration (i.e. Product Configurations associated with another Product
Configuration as a child or Product Configurations placed in package slots), will produce
One or more Service records (related to the above Subscription and order records). Furthermore, the Service
will be also related to its parent Service
One or more Service Line Items (related to the respective child Service record)
One or more Deliverable records (related to the above Order Product and order records). Furthermore, the
Deliverable will be also related to its parent Deliverable or its parent Service.
One or more Deliverable line items (related to the respective child Deliverable record)
Each Product Configuration Attribute flagged for asset generation will generate one asset for each child
Attribute field that is flagged as an asset
This process is illustrated in the diagram below.

17
1.
2.
NOTE: The diagram above describes the process for Subscription type Order Products. The process
for delivery, one-time purchase type Order Product is described in detail in the section titled
"Deliverable".
Asset Generation
Assets are generated as a part of an order. They are modelled as Attribute fields in the CloudSense CPQ.
A flag on the Attribute Definition "Is Asset Generating" denotes that the Attribute represents one or more
Assets.
The assets themselves are modelled as Attribute Fields.
The flag "Is Asset" on the Attribute Field Definition denotes that the Attribute Field represents a single
Asset.
The field "Asset Name" on the Attribute Field Definition contains the Name of the Asset, e.g. "Router" and
is mapped to the Name field of the Asset record at Order Generation time
The Value of the Attribute Field is set at runtime (by Rules) to a meaningful value such as the model
number, e.g. "Cisco713" and will be mapped to the "Asset Value" field on the Asset record at Order
Generation time.
A single asset-generating Attribute can result in the generation of multiple assets through the addition of
modelling multiple "asset" Attribute Fields attached to a single Attribute.
At Order Generation time, Asset records will be attached to
a Deliverable (in case of Delivery Orders) or
a Service (in case of Subscription Orders).
An asset-generating Attribute can optionally also be line item generating. In this case, each Asset record will
be linked to
a Deliverable Line Item (in the case of Delivery Orders) or
a Service Line Item (in the case of Subscription Orders).
Asset Naming Limitations
There are two limitations related to naming to be taken into account when setting up Assets:
All Attribute Field Definition names (and Attribute Field names) must be unique in the scope of an Attribute.
Since Attribute Fields are matched to the Attribute Field Definitions by name, any duplicate names
would cause invalid mapping of Attribute Fields to Assets.
Names of assets that stem from the same Product Configuration Attribute must be defined and unique. In
other words, the value of the field Asset_Name__c on the cscfga__Attribute_Field_Definition__c SObject
must be non-empty and unique.
Otherwise, the delta calculation will not work correctly for assets.
An example of an incorrect asset setup
In this case, the setup is invalid because there are two field definitions marked as assets bearing the same name:

18
Attribute field definition
name
Asset
Name
Is
Asset
Asset Router True
Asset Switch True
In this case, the setup is invalid because there are two field definitions marked as assets bearing the same asset
name:
Attribute field definition
name
Asset
Name
Is
Asset
Asset Router true
Asset2 Router true
An example of a correct asset setup
This setup is correct since the two fields have a different Attribute Field Definition Name and a different Asset
Name:
Attribute field definition
name
Asset
Name
Is
Asset
Asset Router true
Asset2 Switch true
Although highly unlikely, the following setup is technically correct because the second field is not marked as an
asset:
Attribute field definition
name
Asset
Name
Is
Asset
Asset Router true
Asset Router false
Attribute as JSON Limitations
The CloudSense (Summer ’16 and later releases) Configurator enables the storage of Attributes in a JSON
attachment by checking the field "Store as JSON" on the Attribute’s Attribute Definition.
Asset generating Attributes cannot be stored as JSON. All asset generating Attributes must have the "Store as
JSON" flag cleared.
Line Item Types
Every Subscription, Service, or Deliverable line item has a line item type. The types are:
Charge - the default, "regular" line item
Discount Charge - a line item generated from the product level discount
Time Limited Discount Charge - a line item generated from the product level discount but one that has a
limited duration. Time-limited discount line items will have the duration field populated.

19
Product Level Charges and Discounts on Charge
Charges are analogous to Line Item Attributes but saved as a JSON structure in a dedicated text field on the
Product Configuration record. More details can be found in the relevant section of the Configurator User Guide.

20
Each Charge will result in a single O&S line item.
Each Charge discount will result in a single O&S line item, as well.
Charge line items are created after "regular" line items in the exact order in which they appear in the CloudSense
CPQ Charge JSON expression. Each charge line item is assigned a sequence number in order of creation.
The sObject type of the line item depends on the Product Configuration on which the charge is defined:
If a Product Configuration is a package, The Module will create a Subscription Line Item for each charge.
If a Product Configuration is not a package, and its definition’s product type is "Subscription", The Module will
create one Service Line Item for each charge
If a Product Configuration is not a package, and its definition’s product type is "Delivery", The Module will
create a line item for each charge
If the "Do Not Produce Line Items" checkbox is checked on the Product Configuration’s Product Definition, then no
line items of any kind will be created. Likewise, if a Product Configuration definition’s type is set to "Nothing" or if
the Product Configuration is marked with the flag ” Ignore for Order Decomposition”, nothing will be generated.
Product Level Discounts
The Product Level Discounts functionality in CloudSense CPQ enables users to add multiple discounts to a single
product. A simplistic example of a product-level discount would be a mobile phone tariff with a recurring monthly
charge. A user may be able to apply a new customer discount of 5% to the recurring charge and then a further 5%
"January Sale" discount, bringing the total discount to 9,75% (because discounts are applied in sequence, always
the next one starting with the result of the previous discount).
The detailed breakdown of these discounts is held in a JSON structure against the Product Configuration. Each
one of those discounts will result in a separate Service/Subscription/order line item when order decomposition
takes place. The charge for each of those items will be negative.

21
Each product level discount will result in a single O&S line item.
NOTE: Discounts structure stored against the product configuration record may contain entries that
are not decomposed as line items. (see below: "Product Price Setting" and "Attribute Price Setting
or Modification")
Discount line items are created after "regular" line items in the exact order in which they appear in the CloudSense
CPQ Product Level Discount JSON expression. Each discount line item is assigned a sequence number in order of
creation.
The type of the line item depends on the Product Configuration on which the product level discount is defined:
If a Product Configuration is a package, The Module will create a Subscription Line Item for each product level
discount.
If a Product Configuration is not a package, and its definition’s product type is "Subscription", The Module will
create one Service Line Item for each product level discount
If a Product Configuration is not a package, and its definition’s product type is "Delivery", The Module will
create a line item for each product level discount

22
If the "Do Not Produce Line Items" checkbox is checked on the Product Configuration’s Product Definition then
no line items of any kind will be created. Likewise, if the Product Configuration definition’s type is set to
"Nothing" or if the Product Configuration is marked with the flag ” Ignore for Order Decomposition”, nothing
will be generated.
NOTE: CloudSense CPQ has a mechanism that allows Product Level Discounts to be inherited from
parent Product Configurations. The Module does not support Product Level Discount Inheritance
and support for Product Level Discount inheritance is not currently on the product roadmap.
Product Price Setting
A discount entry with a chargeType = "__PRODUCT__" and type="init" or type="override" is not represented by a
line item: It directly modifies the service/deliverable TCV/ACV.

23
Attribute Price Setting or Modification
A discount entry whose "discountCharge" field contains a name of an existing attribute line item is recognized as
attribute price modification and does not result in a separate O&S line item: it modifies the price of an existing line
item generated from a product configuration attribute.

24
Totals
CloudSense CPQ (configurator) calculates TCV and ACV and stores the values in the Product Configuration fields
"Total Contract Value" and "Unit Price". It aggregates the values of any related product line items into the root
product’s "Total Contract Value" and "Unit Price". The same is true for packages.
In other words, Configurator calculates TCV and ACV for Subscriptions. However, Configurator does not account
for lookup-based relationships (aka "Attribute-Based Lookups").
The Module calculates TCV (Total Contract Value) and ACV (Annual Contract Value) for Subscriptions and ACV
and SCV (Service Contract Value) for each individual Service.
NOTE: Ad-hoc line items are not part of the TCV/ACV/SCV since they don’t exist at the time of order
decomposition.
Deliverable does not have an ACV since they are one-off. Also, since time-limited discounts do not apply to one-
off purchases, the rollup field "Total One-Off Charges" contains the correct sum of all Deliverable line items.
Time Limited Discounts
Time-limited discounts are, by convention, calculated after "normal" discounts. If there are several overlapping
time-limited discounts, the discount is a function of time and therefore cannot be calculated at order
decomposition time.
For such discounts, only the duration and offset are populated.
The "duration" field expresses the duration of the discount line item. It depends on the Contract Term Period.
The "offset" field expresses the start of the discount line item.

25
Calculating the Discount’s End Date
The Module cannot know the exact date when the billing date should start because that depends on the
provisioning process, but if it is given a start date, it can calculate the end date of a line item.
Therefore, the Module exposes an API method:
csordtelcoa.calculateDiscountLineItemEndDate(startDateByLineItemId : Map<Id, Date>)
: Map<Id, Date>
This method receives a map of starting dates keyed by discount line item ids. It calculates the end date for each
given startDate and returns a map where the end date is keyed by the discount line item Id.
This map can then be used to populate the end dates of discount line items.
Discount and Charge Delta Calculation
There are several properties the changing of which influences the discount or charge line item. Those are:
name
Discount type

26
Discount value
Duration
Offset
sequence
Changing any of these values means that the discount/charge was changed and the delta calculation will record it
as changed. The display of the Discount/Charge Line Item Delta will be analogous to the display of the Service
/Subscription Line Item delta.
The total price is not among the significant fields. That is because the price is a function of other significant fields
and the Service total. If the Service total is changed, the Discount Total Price will change too, even though the
discount itself was not changed. In this case, the discount status will be "Unchanged".
Basket Level Charges and Discounts on Charges
The Module supports basket-level charges based on implementation and support by Configurator. Basket-level
charges are related to the following scenarios:
Delivery Charges (or shipment related in general, including packaging or insurance)
Deposits and Refunds
Mitigation Payments, Upfront Payments
£50 off voucher consumed on the basket
Tiered spend discount: Spend over £100, get £10 back
Tiered freebie: Spend over £100, get a free product X
Basket level charge type can only be "One-Off", there is no support for recurring type. There is no support for
inherent discounts either.
O&S will model and present basket level charges using Order Line Items as child objects of basket order,
regardless of the order decomposition strategy.
Order Line Item Type will contain one of the following values (Basket Charge or Basket Discount Charge), related
to basket level charges.

27
For every charge record from Configurator, a new line item will be created in the Telecoms Module. The detailed
breakdown of these charges is held in a JSON structure against the Product Basket. Based on the JSON structure,
Configurator creates one or several Charges.
Several changeable properties influence the discount. Those are:
name
Discount type
Discount value
Duration
Offset
Sequence
Changing any of these values means that the discount was changed and the delta calculation will record it as
changed. The display of the Discount Line Item Delta will be analogous to the display of the Service/Subscription
Line Item delta.
Batch Mode
Order generation by default happens synchronously. However, if a basket contains a large number of Product
Configurations (> 100) it becomes necessary for this process to be executed in batch mode. The Module provides
a custom setting flag to allow order generation to happen in batch mode. The relevant option is in the "Orders &
Subscriptions Options" custom setting
Name Description
Use Batch
Mode
Generate orders and order details in batch
mode
NOTE: For batch processing to work, the batch engine must be started. Once started, the engine will
run indefinitely. For details on how to manage the batch engine, see the separate "Batch Engine"
chapter.
Viewing Configuration Attributes From a Service

28
1.
2.
3.
A button "View Product Configuration Attributes" is available on the Service detail page layout giving the ability to
view the Attributes associated with the Product Configuration linked to the Service, as well as any Attributes
belonging to the Product Configurations linked to any child Services.
The Attributes and Attribute fields are presented in a collapsible table as shown below. If an Attribute should not
be displayed in this view, uncheck the 'Show in Product Visualizer' field on the Attribute’s Product Definition.
This mechanism makes it easier for users (in particular provisioning user) to access the Attributes and view their
values in one screen and should help avoid overcrowding the Service object with custom fields for mapped
Attributes.
Backward Compatibility Order Generation Strategies
Order Decomposition changes have been introduced to existing Telecoms Module customers levelling their
existing business processes while keeping disruption to a minimum. Regardless of which Order Generation
Strategy is chosen, the downstream systems will need to be modified to accommodate the new data structure,
(including Order Products, Deliverables).
Custom Setting Setup
To be able to continue with the existing order decomposition system (now legacy), it will be required to select
Order Decomposition Strategy in the "Order Generation Strategy" field in the "Orders & Subscriptions Options"
custom setting. Valid values of Order Generation Strategy:
'One Order per Basket' -> (default strategy)
'One Order per Root Product Configuration' -> (support for backward compatibility)
'Basket Order + One Order Per Root Product Configuration' -> (support for backward compatibility)

29
If an invalid value is set, an exception will occur during Order Decomposition Process.
One Order per Root Product Configuration Order Decomposition process
Customers that have been using the "One Order per Root Product Configuration" order generation strategy will be
impacted. This was the default order generation strategy up until the Spring ’16 release.
Order and order details generation is done based on the following rules:
A Basket will NOT produce a basket order record.
Each top-level Product Configuration in the Product Basket (i.e. products that are not related to another
product as a child) will produce:
An Order
One or more Order Products (related to the above order).
A Subscription record (related to the above Order and Order Product record)
One or more Subscription Line Items if the Product Configuration’s definition record type equals "Package
Definition" (related to the above Subscription record)
A Service record if the Product Configuration’s definition record type equals "Product Definition" (Service
will be related to the above Subscription, Order Product, and Order records)
One or more Service Line Items if the Product Configuration’s definition record type equals "Product
Definition" (related to the above Service record)
A Deliverable record if the Product Configuration’s definition record type equals "Product Definition"
(Deliverable will be related to the above Order Product and Order records)
One or more Deliverable Line Items if the Product Configuration’s definition record type equals "Product
Definition" (related to the above Deliverable record)
Each child-level Product Configuration (i.e. Product Configurations associated with another Product
Configuration as a child or Product Configurations placed in Package slots), will produce
One or more Service records (related to the above Subscription, Order Product, and Order records).
Furthermore, the Service will be also related to its parent Service
One or more Service Line Items (related to the respective child Service record)
One or more Deliverable records (related to the above Order Product and Order records). Furthermore, the
Deliverable will be also related to its parent Deliverable or its parent Service.
One or more Deliverable Line Items (related to the respective child Deliverable record)
Each Product Configuration Attribute flagged for Asset generation will generate one Asset record for each
child Attribute field that is flagged as being an Asset This process is illustrated in the diagram below.

30
Basket Order + One order per Root Order Decomposition process
Customers that have switched to the Winter ’18 or Spring ’18 release of the telecoms module will be affected.
They had to adapt to the new model where one order was generated at the Basket level and for each
Subscription, a separate Order was generated. It will create all items as before but we will also create the new
Order Product records - to facilitate an easier transition to the new order decomposition strategy.
Order and Order details generation is done based on the following rules:
A Basket will produce:
one Basket Order record
one or more Order Line Item records if any basket level charges exist
Each top-level Product Configuration in the Product Basket (i.e. products that are not related to another
product as a child), will produce:
An Order (related to the above basket order)
One or more Order Products (related to the above basket order)
A Subscription record (related to the above Order and Order Product record)
One or more Subscription Line Items if the Product Configuration’s definition record type equals "Package
Definition" (related to the above Subscription record)
A Service record if the Product Configuration’s definition record type equals "Product Definition" (Service
will be related to the above Subscription, Order Product, and Order records)
One or more Service Line Items if the Product Configuration’s definition record type equals "Product
Definition" (related to the above Service record)
A Deliverable record if the Product Configuration’s definition record type equals "Product Definition"
(Deliverable will be related to the above Order Product and Order records)
One or more Deliverable Line Items if the Product Configuration’s definition record type equals "Product
Definition" (related to the above Deliverable record)
Each child-level Product Configuration (i.e. Product Configurations associated with another Product
Configuration as a child or Product Configurations placed in Package slots), will produce
One or more Service records (related to the above Subscription, Order Product, and Order records).
Furthermore, the Service will be also related to its parent Service
One or more Service Line Items (related to the respective child Service record)
One or more Deliverable records (related to the above Order Product and Order records). Furthermore, the
Deliverable will be also related to its parent Deliverable or its parent Service.
One or more Deliverable line items (related to the respective child Deliverable record)
Each Product Configuration Attribute flagged for asset generation will generate one asset for each child
Attribute field that is flagged as an asset
This process is illustrated in the diagram below.

31
CloudSense CPQ To O&S Field Mapping
The Module allows for the mapping of information captured during the order capture process in the CS CPQ to the
O&S objects at two levels:
Service
Service Line Item or Deliverable line item
NOTE: In future releases, the package will allow mapping to any O&S object.
CS CPQ to Service Field Mapping
Attribute values in CS CPQ may be mapped to fields on the Service object. To achieve this, follow the steps
described below:
Edit the Attribute Product Definition
Add the desired Service field API name to the Attribute Definition field "Output Mapping"
NOTE: Make sure that the data type set against the Attribute Definition matches the type of the
Service field to be mapped to.
CS CPQ to Service Line Item, Deliverable Line Item, and Subscription Line Item Field Mapping
Attribute field values in CS CPQ may be mapped to fields on the Service Line Item, Deliverable line item, or
Subscription Line Item object. To achieve this, follow the steps described below:
Manage the "Attribute Field Line Item Map" custom setting
Add a new mapping record to the custom setting
Field Label Description
Name Attribute field name (case sensitive)
Line Item Field API
Name
API name of the Service or order line item field to be mapped
to
Data Type Specifies the type of value

32
NOTE: Attribute field names should not have any spaces
Additional Discount Custom Data to the O&S Line Item Field Mapping
It is used to map custom data value to fields on the Service Line Item or Deliverable Line Item object. The value has
no effect on the discounting mechanism within the Configurator.
To achieve this, follow the steps described below:
Manage the "Attribute Field Line Item Map" custom setting
Add a new mapping record to the custom setting
Field Label Description
Name Custom data key (case sensitive)
Line Item Field API
Name
API name of the O&S line item field to be mapped
to
Line Item Field Type Specifies the type of value
Line Item Reference Key
To ensure that Service Line Item or Subscription Line Item changes are identified by The Module, it is essential that
every Attribute declared in a Product Definition to produce a line item has a unique reference key within that
Product Definition. This can be achieved by creating an Attribute field where the default value is set to a unique
reference key.
The Attribute field should then be configured to map to the line item field csordtelcoa__Line_Item_Referen
.ce_Id__c
If the Attribute field is not mapped correctly to or if thecsordtelcoa__Line_Item_Reference_Id__c
mapped Attribute field is empty, Delta statuses of Service Line Items and Subscription Line Items cannot be
calculated and will be set to 'Unknown'.

33
Service Hierarchy
Some Services, when created, may be bound together in a hierarchical structure (i.e. parent-child relationships
between Service records). This hierarchical structure is inherited from the Product Configuration hierarchy which
the Services came from.
CloudSense CPQ supports two mechanisms for building Product Configuration hierarchies. These are:
Related Products
Attribute-based "Lookup" relationships
The Module supports both types of hierarchical relationships. Due to the explicit nature of the "Related Products"
relationship (a Force.com level lookup relationship between Product Configurations), it is inherited automatically
by The Module.
In the case of Attribute-based "Lookup" relationships, the actual relationship between Product Configurations is
held at a metadata Attribute level. To inherit this type of relationship, The Module provides the "Parent Product
Configuration" field on the Service object. Any "Lookup Config" Attribute declared in a Product Definition to
represent a parent-child relationship between two Product Configurations should have an output mapping to
“csordmedia__Parent_Product_Configuration__c”. Once the Service is created, the package translates the parent
Product Configuration relationship into a Service parent-child relationship.
NOTE: When a Subscription undergoes a change process, a Basket may be auto-generated
containing a copy of the Product Configurations associated with the Services underlying the
Subscription. If those cloned Product Configurations contain any Attribute based "Lookup"
relationships to model a parent-child hierarchy, The Module will translate the relationship and point
the child Product Configuration to the newly cloned parent Product Configuration by updating the
value of the relevant Attribute.
Attribute as JSON limitations
An Attribute Definition that is used for an Attribute based lookup relationship (as described above) cannot be
stored as JSON. Its "Store as JSON" flag must be unchecked.
Fulfilment Processes
Fulfilment processes can be kicked off based on the creation of the Subscription and Service records.
Currently, the triggers for these processes have to be implemented in custom code as a part of customer
implementation.
Deliverables
The Module provides support for "Deliverables". Deliverables are associated with the purchase and delivery of
tangible products; for example, a one-off purchase of a mobile handset, a one-off purchase of a book, or a one-off
purchase of software. Deliverables do not result in the establishment of ongoing Subscriptions and Services.
To initiate the creation of Deliverables, one must create a Product Definition with a Product Type of "Delivery".
Product Configurations based on that Product Definition will result in the creation of a Deliverable record. All
Product Configuration Attributes defined as Line Items will produce Deliverable Line Item records.
Output Mapping functionality is analogous to Subscription orders. - Attribute values are mapped to fields on the
Deliverable object.; and - Attribute Field values are mapped to fields on the Deliverable Line Item object.
If the “Do Not Produce Line Items“ checkbox is checked on the Product Definition, then no order line items will be
generated, which is behaviour analogous to the Service Line Item.

34
It’s important to note that a Deliverable can be a parent to another Deliverable, but it cannot be a parent to a
Service.
Services, on the other hand, can be parents of a Deliverable.
The process of Deliverable creation is described in the diagram below.
MACD of Deliverable
Since Deliverables are considered to be one-off charges, they do not participate in the MACD process.
Take, for example, an original Basket configuration that resulted in the creation of the following O&S image:
1 x Subscription with two child items: 1 x Deliverable 1 x Service (itself with a child item) 1 x child Deliverable,

35
If the Subscription undergoes a MACD configuration, then, assuming the only change was an upgrade to the
existing Service, the resulting version of the image will look like this: 1 x Subscription with one child item: 1 x
Service (itself with a child item)
NOTE: It is important to be aware of the following: as part of the process of creating a MACD
Basket, Product Configurations are cloned from the Source Basket to the MACD Basket. Product
Configurations of type "Delivery" will be cloned and then immediately deleted from the MACD
Basket. If a Custom "After Insert" trigger is implemented on the Product Configuration object,
precautions must be taken to ensure that actions are only done on non-“Delivery“ type Product
Configurations.
Order Generation API
The module is configured out-of-the-box to initiate the generation of Orders once the Opportunity/Standalone
Basket reaches a certain (configurable in custom settings) stage. That behavior can be overridden by checking the
"Initiate order generation manually" flag in the "Orders & Subscriptions Options" custom settings.
If the "Initiate order generation manually" flag is checked, order generation will not be triggered automatically.
Rather, a custom implementation must invoke one of the API methods directly to trigger the order generation
process.
The API is implemented as a global static class within The Module package: csordtelcoa.API_V1.
Method generateOrdersFromOpportunities
This method takes a list of Opportunities, reads Product Configurations from their Basket, and decomposes them
into O&S objects, as described in the "Basket Based Order Generation" chapters of this user manual.
Parameters
Parameter Type Description
opportunit
yIds
List
{{<Id>}}
List of Ids of opportunities to be processed
processAs
ync
Boolean True if order decomposition should be processed in async (batch), false if it should be
processed synchronously
Return
Nothing
Example
csordtelcoa.API_V1.generateOrdersFromOpportunities(opportunityIds, false);
Method generateOrdersFromBaskets
This method takes a list of standalone Baskets (i.e. baskets with no parent Opportunity), reads their Product
Configurations, and decomposes them into O&S objects as described in the "Basket Based Order Generation"
chapter of this user manual.
Parameters

36
Paramete
r
Type Description
basketIds List
{{<Id>}}
List of Ids of baskets to be processed
processAs
ync
Boolean True if order decomposition should be processed in async* (batch), false if it should be
processed synchronously
Return
Nothing
Example
csordtelcoa.API_V1.generateOrdersFromBaskets(basketIds, false);
NOTE: It is important to note that, if batch processing is toggled (by setting the processAsync
parameter to "true"), a batch process will not be initiated immediately. Rather, the opportunity
/standalone basket will be marked for batch processing and will be picked up by the batch engine
(as described in the "Batch Engine" chapter of the user manual.)
API for the Rollback of Order Generation Changes
The Module exposes methods that can be used to clean up all records created by The Module during order
decomposition for a list of Opportunities/standalone Product Baskets.
Method cleanGeneratedOSObjectsFromOpportunities
This method accepts a list of Opportunity Ids and deletes all O&S records associated with Opportunities in the
input list.
NOTE: Only records created directly by The Module will be deleted. Custom records created through
triggers, observers, results of remote actions, etc. need to be handled manually.
Parameters
Parameter Type Description
opportunityI
ds
List
{{<Id>}}
List of Ids of Opportunities to be processed
processAsy
nc
Boolean True if delete should be processed in async (batch), false if it should be processed
synchronously
Return
Nothing
Example
csordtelcoa.API_V1.cleanGeneratedOSObjectsFromOpportunities (opportunityIds, false);
Method cleanGeneratedOSObjectsFromBaskets

37
This method accepts a list of Opportunity Ids and deletes all O&S records associated with baskets in the input list.
Only records created directly by The Module will be deleted. Custom records created through triggers, observers,
results of remote actions, etc. need to be handled manually.
Parameters
Parameter Type Description
basketIds List
{{<Id>}}
List of Ids of standalone baskets to be processed
processAsy
nc
Boolean True if delete should be processed in async (batch), false if it should be processed
synchronously
Return
Nothing
Example
csordtelcoa.API_V1. cleanGeneratedOSObjectsFromBaskets (basketIds, false);
Executing Code After Order Generation is Completed
In a lot of cases, custom implementations need to execute a piece of code after the Order Generation process is
completed. The most obvious solution is to put the custom code in a trigger. Unfortunately, there are a lot of
problems with the "trigger" approach. Since the module does several things at once, it’s hard to pinpoint when the
order generation is completed – even in a synchronous execution scenario. It is impossible to do so in batch mode.
To solve this problem, the module implements the Observer pattern.
An Observer is a well-known behavioural software design pattern that provides a way for an object (observable)
that is a source of change to notify interested parties (observers) that a change has occurred.
In this particular case, the order generation process notifies an arbitrary number of observers that order generation
is completed.
Observers announce their interest in a particular event by registering a piece of code that they want the module to
run once order generation is completed.
Registering a New Observer
For the custom code to be executed after order generation is completed, the implementation must:
Provide a class that implements the IObservable interface and implement custom code in the "execute" method
Register that code with the module using the Observer custom metadata
When the module is done with order generation – synchronous or batch – it will execute each registered class’
"execute" method.
Implement csordcb.ObserverApi.IObserver interface
In your custom code, write a new class that implements the IObserver interface defined in the O&S Codebase
package.

38
In the class’ execute method, cast the more generic csordcb.ObserverApi.Observable input parameter into
csordtelcoa.OrderGenerationObservable. The global csordtelcoa.OrderGenerationObservable class instance
contains Ids of all O&S objects created during order generation and is exposing them through global getter
methods:
getOrderRequestIds
getOrderIds
getOrderProductIds,
getSubscriptionIds
getServiceIds
getDeliverableIds,
getSolutionIds
getServiceLineItemIds
getDeliverableLineItemIds,
getCloudsenseAssetIds
getSalesforceAssetIds
getErrors
Example implementation:
global with sharing class ObserverReferenceImplementation implements
csordcb.ObserverApi.IObserver {
global ObserverReferenceImplementation() {
}
global void execute(csordcb.ObserverApi.Observable o, Object arg)
{
csordtelcoa.OrderGenerationObservable observable =
(csordtelcoa.OrderGenerationObservable)o;
List<Id> orderRequestIds = observable.getOrderRequestIds();
List<Id> subscriptionIds = observable.getSubscriptionIds();
List<Id> serviceIds = observable.getServiceIds();
List<Id> orderIds = observable.getOrderIds();
List<Id> orderProdIds = observable.getOrderProductIds();
List<Id> deliverableIds = observable.getDeliverableIds();
List<Id> solutionIds = observable.getSolutionIds();
List<Id> sliIds = observable.getServiceLineItemIds();
List<Id> dliIds = observable.getDeliverableLineItemIds();
List<Id> sfAssetIds = observable.getSalesforceAssetIds();
List<Id> csAssetIds = observable.getCloudsenseAssetIds();
Map<Id, csordtelcoa.OSErrorDetail> errors = observable.getErrors();
System.debug('Order request count:' + orderRequestIds.size());
System.debug('Subscriptions count:' + subscriptionIds.size());
System.debug('Services count:' + serviceIds.size());
System.debug('Orders count:' + orderIds.size());
System.debug(OrderProducts count:' + orderProdIds.size());
System.debug(Deliverables count:' + deliverableIds.size());

39
System.debug('Solution count:' + solutionIds.size());
System.debug('Service Line Item count:' + sliIds.size());
System.debug('Deliverable Line Item count:' + dliIds.size());
System.debug('SF Asset count:' + sfAssetIds.size());
System.debug('CS Asset count:' + csAssetIds.size());
System.debug('Failed configs:' + errors.size());
}
}
Register your Observable with the Module
Locate the custom metadata type labelled "Observer" from the installed "CloudSense Order Codebase" package.
Select "Manage Records". In the list of records, click the "New" button. Populate the new record:
Fiel
d
Description
Labe
l
Record description. Any text will do. (e.g. OrderGenerationFinish)
Obs
erve
r
Nam
e
The name identifying this record. Any text will do. (e.g.OrderGenerationFinish)
Clas
s
Nam
e
Name of the class that implements the IObserver interface. This class’ execute method will be invoked
by the module when order generation is complete. Building on the example above, we would enter
"ObserverReferenceImplementation" (exclude quotation marks) here
Exec
utio
n
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 1)
Obs
erva
ble
Name of the observed event. You must enter "AfterOrderGenerated" (exclude quotation marks).
A sample Observer record is displayed in the image below:

40
Classes Participating in Observer Pattern Implementation
Csordcb.ObserverApi.IObserver
The observer (subscriber) interface. Every observer must implement this interface and must subscribe to the
implementation in the Observer custom metadata record.
Csordcb.ObserverApi.Observable
This is a virtual class that is extended in the module with the OrderGenerationObservable class.
OrderGenerationObservable
This class extends Csordcb.ObserverApi.Observable by providing more details on the objects generated by the
order generation process. The methods it exposes are:
Method
name
Return type Description
getOrder
RequestI
ds
List{{<Id>}} A list of generated Order Request Ids
getOrderI
ds
List{{<Id>}} A list of generated Order Ids
getOrder
ProductId
s
List{{<Id>}} A list of generated Order Product Ids
getSubsc
riptionIds
List{{<Id>}} A list of generated Subscription Ids
getServic
eIds
List{{<Id>}} A list of generated Service Ids
getDelive
rableIds
List{{<Id>}} A list of generated Deliverable Ids
getSoluti
onIds
List{{<Id>}}> A list of generated Solution Ids
getServic
eLineItem
Ids
List{{<Id>}} A list of generated Service Line Item Ids
List{{<Id>}} A list of generated Deliverable Line Item Ids

41
getDelive
rableLineI
temIds
getCloud
senseAss
etIds
List{{<Id>}} A list of generated CloudSense Asset Ids
getSalesf
orceAsse
tIds
List{{<Id>}} A list of generated Salesforce Asset Ids
getErrors Map<Id,
csordtelcoa.
OSErrorDetail
>
A map of Product Configurations for which the order generation failed. Product
Configuration id is the map’s key, the value parameter (OSErrorDetail) is reserved
for future use and is always null
In cases where no items of a particular type are generated, the respective method will return an empty list.
In batch processing mode ("Use Batch" flag in the Orders & Subscriptions Options custom setting is ticked) any
registered observers will only be invoked once per batch (when the batch is completed), regardless of how many
Opportunities are processed by the batch.
In a hypothetical example where three (3) Opportunities are scheduled for order decomposition, the batch engine
will process all three at once, and OrderGenerationObservable’s getOrderIds will return all orders generated from
the Opportunities.
Order Decomposition Simulation
Sometimes it is useful to check the result of the order decomposition, MACD, or In-Flight change without actually
initiating that change. The Order Decomposition Simulation feature enables just that – it creates records in-
memory based on the Product Configurations in the Product Basket, compares them with the original records, and
outputs the change delta.
No new records are created during the simulation process and existing O&S records are not modified as the whole
process is executed in memory. One exception is the Product Configuration object where the "Hierarchy level"
field is updated.
NOTE: Product Configuration field "Hierarchy level" field (csordtelcoa__hierarchy_level__c) will be
updated. This field is an essential internal field and The Module needs to ensure that its value is
correct before proceeding with calculation. It is the only field that the simulation modifies.
Simulation is implemented via two Visual Force pages:
OrderDecompositionSimulation and
InflightSimulation
Each one of these pages accepts the Id of a Product Basket as a parameter. The most straightforward way to use
the order decomposition simulation:
Create a new custom button on the Product Basket SObject,
add it to the appropriate Product Basket page layout

42
Create a new provide basket, MACD basket, or In-flight change basket and push the button to simulate the
order decomposition

43
1.
2.
Limitations of Order Decomposition Simulation
Simulation operates on the whole basket and works in sync mode only. It is therefore subject to all governor
limits that apply to synchronous operations. In practice, the module will first reach the "Apex heap size" limit.
This limit will be reached with approximately 3000 Attributes in the Product Basket. (if Attribute values are
small in size, the number can be larger, if there are a lot of large text fields, the Attribute count will be smaller)
Simulation does not support CloudSense Assets. If CloudSense Assets are used, delta values for assets will not
be calculated correctly
Only changed Product Configuration Attributes are displayed. From that follows that for new provide
simulation, Product Configuration Attribute delta will never be displayed
Batch Engine
The Batch Engine is a self-queuing mechanism that enables the asynchronous order decomposition process. This
approach is necessary to ensure that current Salesforce governor limits related to asynchronous processing are
not violated. (From Spring ’18 the module allows for 5 asynchronous batch jobs running in parallel and a
maximum of 100 batch jobs queued at the same time).
The Batch Engine can run in two ways:
as a self-scheduling queueable; or
as a self-scheduling schedulable.
The Admin User has the option of selecting how to run the engine since queueable and schedulable have separate
API start methods. Queueable is the preferred way of running the batch engine since a self-scheduling
schedulable is subject to severe penalization by Salesforce.
NOTE: Schedulable and Queueable are two ways (among several) of running asynchronous
operations on Force.com. What differentiates these two from others is that they can reschedule
themselves after they complete running an operation. "Queueables" are preferred over
"Schedulables" since the Salesforce platform may impose delay penalties on "Schedulables" that re-
queue themselves.
The Batch Engine exposes API methods for starting it, stopping it, or just running it once. For convenience, there is
also a Visual Force page that allows these operations to be performed via a button click.
Both implementations use a private custom setting "Batch engine tracking":
Setting Description
Last engine execution
time
Holds information when the engine last ran
Last Order Generation
Batch Job Id
Id of the last batch job that was initiated by the batch engine
Reschedule Enabled A checkbox that the batch engine will check each time before it re-queues itself. If it’
s off, the engine will stop.
Batch Engine Frequency

44
Time between two runs of schedulable implementation (in seconds). Queueable
implementation ignores this setting.
These settings are private and not accessible from outside directly. Reschedule Enabled and Batch Engine
Frequency are, however, settable through the API. One can also get the Last execution time using the API method.
A Batch Engine is a "controlling" process that can invoke any number of separate processes. At the moment, the
batch engine takes care of:
Order Decomposition
In-flight basket processing
NOTE: The creation of a MACD basket is handled by a completely separate batch engine that is a
part of the CloudSense Product Configurator.
The Batch engine will actively look for items to process if:
The "Use Batch" flag in custom settings is checked
The Batch Engine is running
Order Decomposition
The engine processes Opportunities and baskets in the same way; there is no difference whatsoever from the
engine’s perspective if orders are generated from a basket or an Opportunity related bundle.
Once the Opportunity/basket transitions to an order generation stage ("Closed Won" by default) a "Process Order
Generation" flag will be set on the Opportunity/basket record marking it ready for order decomposition.
When the engine runs, it will query all Opportunities/Product Baskets that have the "Process Order Generation In
Batch" flag set and which have not yet been processed (i.e. where the Order Generation Batch Job Id field equals
"none").
It will then create a new order decomposition Batch job and the "Class Name" will be either
"OrderGenerationBatch2" or "OrderGenerationQuantityBatch" and will populate the "Order Generation Batch Job
Id" field on the Opportunity/basket with the Id of the batch job. After that, the batch engine has no relation to the
execution of the order decomposition batch job and a hypothetical failure of the order decomposition job does not
affect the batch engine itself.
In-flight Basket Processing
If an in-flight basket has the "Process Inflight in Batch" flag set and if its "Order Generation Batch Job Id" field is
empty, the batch engine will initiate a new in-flight basket processing job with the class name: ”
OrderGenerationBatch2” or ” OrderGenerationQuantityBatch ” (same as for order decomposition) and will
populate the "Order Generation Batch Job Id" on the in-flight basket. After that, the batch engine has no relation to
the execution of the in-flight basket processing batch job and a hypothetical failure of the in-flight basket
processing job does not affect the batch engine itself.
Queueable implementation
This implementation uses Queueable Apex.
It first checks if there are any Opportunities/baskets ready for processing. If there are, it checks if the last job has
finished. If it has, it starts a new batch job that will process all found Opportunities/baskets. Then it reschedules
itself (if rescheduling is enabled in the custom settings) and updates the last execution time and last batch id in the
custom settings.

45
NOTE: Queueable is the preferred way of running the batch engine. Salesforce introduces a delay
each time an asynchronous job reschedules itself. In the case of Queueables, the delay increases
exponentially and levels out at 60 seconds. In the past, Schedulables have often been intentionally
used in a way not intended by Salesforce. Therefore their usage can be severely penalized and
should be avoided for running self-scheduling asynchronous jobs.
Schedulable implementation
The Schedulable implementation is analogous to queueable. The main difference is related to rescheduling.
The Schedulable implementation reschedules itself at the frequency defined in the custom setting titled “Batch
Engine Frequency“ (measured in seconds).
Batch engine activity chart

46
API
The Batch engine exposes several methods that can be used to operate the batch engine.
Method startQueueableEngine
Starts the engine using the Queueable based implementation
Parameters
None
Returns
Void
Example
csordtelcoa.API_V1.startQueueableEngine();
Method startSchedulableEngine
Start the engine using the Schedulable based implementation. If no parameter is provided, it defaults to 60
seconds.
Parameters
Parameter Type Description
batchEngineFrequenc
y
Intege
r
Engine rescheduling rate (in
seconds)
Returns
Void
Example
csordtelcoa.API_V1.startSchedulableEngine();
Method stopBatchEngine
Stops the engine execution regardless of engine flavour (Queueable or Schedulable). The engine will not stop
immediately. This method will clear the 'Reschedule enabled' checkbox. When the engine runs again, it will check
this flag, will not reschedule, and will consequently stop.
Method getLastEngineExecutionTime
Gets the last engine execution time.
Parameters

47
1.
None
Returns
DateTime value when the engine last executed
Example
csordtelcoa.API_V1.stopBatchEngine();
GUI for batch engine handling
The Batch engine management page is titled 'Batch Engine'. For easier access, the user can create a custom
Visualforce Tab.
The page exposes 4 buttons:
Start Queueable – starts the engine using the queueable-based implementation
Start Schedulable - starts the engine using the schedulable-based implementation
Stop – stops the engine execution
Run now – executes a single engine cycle – no rescheduling
Based on the current state of the engine, some buttons will be clickable. If the engine is running, the Start
Requeueable, Start Schedulable, and Run Now buttons will be disabled.
If the engine is off, the Stop button will be disabled.
If the engine is stopping, all of the buttons will be disabled and the Stop button label will change to 'Stopping…'.
Batch error handling
During batch processing, sometimes (due to bad data, complex custom triggers, etc.) batch chunks can fail and be
rolled back. We expose a field 'errorsByPCIds' in OrderGenerationObservable that lists all Product Configurations
that were not properly decomposed and allow customers to take appropriate action against them.
In most cases, customers do not have a custom handler to safeguard against such cases.
Therefore, in batch mode: 1. all orders are initially marked as 'Incomplete'. If an error prevents order completion, it
will remain in 'Incomplete' status. If there are no errors related to the order, the order status is changed according
to the 'Order Initial State' setting in the batch’s 'finish' method.
NOTE: If the batch’s finish method fails, the only correct action for the order is to remain
"Incomplete". Downstream processes should be configured to ignore such orders.

48
1.
2.
Delta calculation is initiated in a finish method. Due to that, deltas are not calculated for partially generated
Subscriptions. In such cases, the delta status is set to "unknown" for all Services.
There exists a special flag in custom settings named "Graceful handle batch errors" that further enhances
batch error handling by attaching all available error details to the basket that is being processed. The
attachment name is the batch Id, and all errors are appended there. That way, catchable errors will be
recorded. The field 'errorsByPCIds' is used for all Product Configuration Ids, which is used to result in an
error. It is possible that there could be multiple PC Ids in the list, and only one of those is the source of an
error.
Soft Delete O&S Object Records
The Soft Delete operation does not delete records from the database, but only marks them as deleted.
The operation marks records deleted by setting the value of the field
‘cancelled_by_change_process__c’ on O&S Object records to ‘true’.
The operation is initialized by executing the callable API: 'softDeleteConfiguration'.
Example:
Map<String, Object> args = new Map<String, Object>{
'pcIds' => new List<Id>{'a0f4J0000004SnK'},
'basketId' => 'a0f4J0000004SXa'
};
Callable api = new csordtelcoa.API_V1();
api.call('softDeleteConfiguration', args);
Executing the callable API: 'softDeleteConfiguration', will mark the selected configuration as deleted, by setting
the value of the field ’cancelled_by_change_process__c’ on Product Configuration. Soft Deleting a parent
configuration will trigger soft deleting all Child Product Configurations as well.
During the order decomposition process, soft-deleted Product Configurations will produce O&S Object records
marked as soft-deleted.
MACD and the Full in-flight change process support both delete operations: Soft Delete and Hard Delete. The new
Selective in-flight change process supports only the Soft Delete operation.
MACD and In-flight delta viewer will present soft deleted O&S Object records as 'Deleted'.
There is an operation for Soft Undelete Configuration:
Example:
Map<String, Object> args = new Map<String, Object>{
'pcIds' => new List<Id>{ 'a0f4J0000004SnK'},
'basketId' => 'a0f4J0000004SXa'
};

49
Callable api = new csordtelcoa.API_V1();
api.call('softUnDeleteConfiguration', args);
In-Flight Changes
The Module allows for "In-Flight" changes to be applied to an Order while it is being fulfilled. This is done by
creating a special Product Basket with clones of all Product Configurations that are related to the Order under
change. The only prerequisite is that none of the Services or Deliverables that constitute the Order have passed
the "Point of No Return".
The "Point of No Return" is a checkbox on the Service and order sObject that can be ticked once the Service
/Deliverable has reached a point where it can no longer be changed.
There is no restriction on how many parallel in-flight changes are initiated on a single order. However, only one of
those changes can be successfully applied. Once a change has been applied, all other in-flight change baskets are
considered obsolete. In-flight changes are readily available with no additional configuration.
Buttons that can be added to the order page layout are:
"In-Flight Change" - used to initiate an in-flight change on an order
"Visualize In-Flight Delta" - renders a Visualforce page that shows the changes made by the in-flight change.

50
Initiating an In-Flight Change
An "In-Flight" change is initiated from the context of an Order by clicking the "In-Flight Change" button. This will
automatically create a new Product Basket of the "Inflight Change" record type and redirect the user to that
Basket.
All Product Configurations related to the Order under change are cloned into the new in-flight Basket. If The
Module is working in batch mode, users will need to wait until the cloning process is completed. Product
Configurations will not be revalidated – they will all have the "Requires Update" status.
NOTE: Cloned Product Configurations WILL NOT be upgraded to the latest Product Definition even
if one exists.
On the Order on which the change has been initiated and on all the secondary (child) Orders of that order the
checkbox "Participating in In-Flight Change" is ticked. That signals that the order is under in-flight change.
Initiating an In-Flight Change Programmatically
An In-Flight change can also be initiated programmatically by invoking the API method:
Id csordtelcoa.API_V1.createInflightChangeBasketForOrder(Id orderId, Boolean
processAsync);
The method takes an order Id and creates a new in-flight Product Basket of an "Inflight Change" record type. The
method returns the Id of the newly created Product Basket record.
Parameters
Parameter Type Description
orderId Id Id of the order
processAsyn
c
Boolea
n
If true, Product Configurations will be cloned in an async
process.
Return
The method returns the Id of a newly created in-flight Product Basket.
Example
Id inflightBasketId = csordtelcoa.API_V1.createInflightChangeBasketForOrder
(orderId, false);

51
Batch Custom Settings
If The Module is operating in "Batch Mode" (The checkbox "Use Batch Mode" in the "Orders & Subscriptions
Options" custom setting is ticked) then it is possible to change the number of Product Configurations that will be
processed in each batch chunk of the apex batch job by setting the "In Flight Batch Size" setting in the "Orders &
Subscriptions Options" custom setting.
The optimal number can vary and depends on the number and size of Product Configurations in the in-flight
baskets. The default of 10 should work for most use cases.
Executing Code After In-Flight Change Basket is Created
Once the cloning of Product Configurations and internal post-processing of cloned Product Configurations is
completed, the process notifies an arbitrary number of observers that the creation of an in-flight basket is
completed.
Observers can register their interest in this particular event by registering a piece of code that they want the
module to run once the in-flight basket creation is completed.
Registering a New Observer
For custom code to be executed after the in-flight basket is completed, the implementation must:
Provide a class that implements the IObservable interface and implement custom code in the "execute"
method; and
Register that code with the module using the Observer custom metadata
When the module has completed the creation of the in-flight basket ( synchronous or batch) it will execute the
"execute" method on each registered class.
Implement csordcb.ObserverApi.IObserver interface
In your custom code, write a new class that will implement the IObserver interface defined in the O&S Codebase
package.
In the class’ execute method, cast the more generic csordcb.ObserverApi.Observable input parameter into
csordtelcoa.InflightObservable. The global csordtelcoa.InflightObservable class instance contains a map of Ids of
all orders on which the change was initiated, keyed by using the Id of their in-flight change baskets. The map is
exposed through a global getter method: - getOrderIdByBasketIdMap
Example implementation:
global with sharing class ObserverReferenceImplementation implements
csordcb.ObserverApi.IObserver {
global ObserverReferenceImplementation() {
}
global void execute(csordcb.ObserverApi.Observable o, Object arg) {
csordtelcoa.InflightObservable observable = (csordtelcoa.
InflightObservable)o;
Map<Id, Id> ordIdByBasketId = observable.

52
getOrderIdByBasketIdMap ();
System.debug('Order id by basket id:' + ordIdByBasketId);
}
}
Register your Observable with the Module
Locate the custom metadata type labeled "Observer" from the "CloudSense Order Codebase" installed package.
Select "Manage Records". In the list of records, click the "New" button.
Populate the new record:
Lab
el
Record description. Any text will do. (e.g. InFlightChangeCreated)
Obs
erve
r
Nam
e
The name identifying this record. Any text will do. (e.g. InFlightChangeCreated)
Clas
s
Nam
e
The name of the class that implements the IObserver interface. This class’ execute method will be
invoked by the module once order generation is completed. Building on the example above, we would
enter "ObserverReferenceImplementation" (exclude quotation marks) here
Exec
utio
n
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 1)
Obs
erva
ble
Name of the observed event. You must enter "AfterInflightCloningCompleted" (exclude quotation
marks).
Classes Participating in Observer Pattern Implementation
Csordcb.ObserverApi.IObserver
Observer (subscriber) interface. Every observer must implement this interface and must subscribe to the
implementation in the Observer custom metadata record.
Csordcb.ObserverApi.Observable
This is a virtual class that is extended in the module with an OrderGenerationObservable class.

53
InflightObservable
This class extends Csordcb.ObserverApi.Observable by providing more details on the objects participating in the
in-flight change process. The method it exposes is:
Method name Return
type
Description
getOrderIdByBasketI
dMap
Map<Id,
Id>
A map of newly created in-flight basket Ids keyed by the Id of the order
they are changing
NOTE: In batch processing mode (i.e. the "Use Batch" flag in the Orders & Subscriptions Options
custom setting is ticked), registered observers will be invoked only once per batch (when the batch
is completed), regardless of how many in-flight baskets are processed by the batch.
Executing Code After In-Flight Change Basket is Created
Once the cloning of Product Configurations and internal post-processing of cloned Product Configurations is
completed, the process notifies an arbitrary number of observers that the creation of an in-flight basket is
completed.
Observers can register their interest in this particular event by registering a piece of code that they want the
module to run once the in-flight basket creation is completed.
Registering a New Observer
For custom code to be executed after the in-flight basket is completed, the implementation must:
Provide a class that implements the IObservable interface and implement custom code in the "execute"
method; and
Register that code with the module using the Observer custom metadata
When the module has completed the creation of the in-flight basket ( synchronous or batch) it will execute the
"execute" method on each registered class.
Implement csordcb.ObserverApi.IObserver interface
In your custom code, write a new class that will implement the IObserver interface defined in the O&S Codebase
package.
In the class’ execute method, cast the more generic csordcb.ObserverApi.Observable input parameter into
csordtelcoa.InflightObservable. The global csordtelcoa.InflightObservable class instance contains a map of Ids of
all orders on which the change was initiated, keyed by using the Id of their in-flight change baskets. The map is
exposed through a global getter method:
getOrderIdByBasketIdMap
Example implementation:
global with sharing class ObserverReferenceImplementation implements
csordcb.ObserverApi.IObserver {
global ObserverReferenceImplementation() {

54
}
global void execute(csordcb.ObserverApi.Observable o, Object arg)
{
csordtelcoa.InflightObservable observable = (csordtelcoa.
InflightObservable)o;
Map<Id, Id> ordIdByBasketId = observable.
getOrderIdByBasketIdMap ();
System.debug('Order id by basket id:' + ordIdByBasketId);
}
}
Register your Observable with the Module
Locate the custom metadata type labeled "Observer" from the "CloudSense Order Codebase" installed package.
Select "Manage Records".
In the list of records, click the "New" button.
Populate the new record:
Fiel
d
Description
Lab
el
Record description. Any text will do. (e.g. InFlightChangeCreated)
Obs
erve
r
Nam
e
The name identifying this record. Any text will do. (e.g. InFlightChangeCreated)
Clas
s
Nam
e
The name of the class that implements the IObserver interface. This class’ execute method will be
invoked by the module once order generation is completed. Building on the example above, we would
enter "ObserverReferenceImplementation" (exclude quotation marks) here
Exec
utio
n
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 1)
Obs
erva
ble
Name of the observed event. You must enter "AfterInflightCloningCompleted" (exclude quotation
marks).

55
Classes Participating in Observer Pattern Implementation
Csordcb.ObserverApi.IObserver
Observer (subscriber) interface. Every observer must implement this interface and must subscribe to the
implementation in the Observer custom metadata record.
Csordcb.ObserverApi.Observable
This is a virtual class that is extended in the module with an OrderGenerationObservable class.
InflightObservable
This class extends Csordcb.ObserverApi.Observable by providing more details on the objects participating in the
in-flight change process.
The method it exposes is:
Method name Return
type
Description
getOrderIdByBasketI
dMap
Map<Id,
Id>
A map of newly created in-flight basket Ids keyed by the Id of the order
they are changing
NOTE: In batch processing mode (i.e. the "Use Batch" flag in the Orders & Subscriptions Options
custom setting is ticked), registered observers will be invoked only once per batch (when the batch
is completed), regardless of how many in-flight baskets are processed by the batch.
Working with an In-Flight Basket
Users are free to make any changes they want to the Product Configurations in the in-flight basket. They can add,
modify and delete Product Configurations at will. Those changes have absolutely no effect until the in-flight
change is explicitly applied.
Applying In-Flight Changes
In-Flight changes are applied by invoking an API method:
csordtelcoa.API_V1.applyInflightChanges(Id inflightBasketId, Boolean processAsync);
The method takes the Id of a Product Basket and performs an in-place update of the records affected by the in-
flight change.
Parameters
Para
mete
r
T
y
p
e
Description
inflig
htBas
ketId
Id Id of the in-flight Product Basket

56
proce
ssAs
ync
B
o
ol
ea
n
If true, the in-flight basket will be marked for asynchronous processing. The Module’s batch engine
will create a new batch job with the class name "OrderGenerationBatch2" (same as for the order
decomposition process)
Return
nothing
Example
csordtelcoa.API_V1.applyInflightChanges(inflightBasketId, processAsync);
The Module does not offer a convenience button to apply the in-flight changes, but it is easy to create this button
and add it to the Product Basket layout associated with the "Inflight Change" record type.
Added Items
If new items are added to the in-flight basket, the rules for performing an order decomposition of such items are
identical to the order decomposition rules governing a new provide order decomposition and change request order
decomposition.
Modified items
If changes are made to the existing items, those changes will be reflected on the existing O&S items to which
these items are mapped.
For instance, where an Attribute is output-mapped to a Service field, and the value of that Attribute changes, the
new value will be output-mapped to the Service. If an Attribute is marked as a line item in the in-flight change, a
new line item record will be created against the existing Service record. Etc.
NOTE: For the in-place replacement to work for line items, every line item must have its Line Item
Reference Key set up as described in the chapter "CS CPQ to Service Line Item, Order Line Item, and
Subscription Line Item Field Mapping".
Deleted Items
If a Product Configuration is deleted, the corresponding Service, Subscription, or order will not be deleted. They
will be marked as "Canceled by Change Process".
"Canceled By Change Process" is a checkbox found on every O&S Object.
For instance, if a root Product Configuration in the in-flight basket is deleted, the Order, Deliverable, Subscription,
Service, and all Line Items corresponding to that Product Configuration will be flagged as "Canceled by Change
Process".
Please note that items marked as "Cancelled by Change Process" are not physically deleted. It is expected from
the termination process to eventually delete the cancelled Service.
Executing Code After In-Flight Change Basket is Applied
Once the changes in the in-flight Basket are applied to a corresponding Order and its related O&S objects, the
process notifies the (arbitrary number of) observers that the process is completed.

57
Observers can register their interest in this particular event by registering a piece of code that they want the
module to run once the in-flight basket creation is completed.
Registering a New Observer
For custom code to be executed after the if-flight changes were applied, the implementation must:
Provide a class that implements the IObservable interface and implement the required custom code in the
"execute" method
Register that code with the module using the Observer custom metadata
When the module is done with the in-flight basket creation (synchronous or batch) it will execute each registered
class’ "execute" method.
Implement csordcb.ObserverApi.IObserver interface
In your custom code, write a new class that will implement the IObserver interface defined in the O&S Codebase
package.
In the class’ execute method, cast the more generic csordcb.ObserverApi.Observable input parameter into
csordtelcoa.InflightObservable. The global csordtelcoa.InflightObservable class instance contains a map of the Ids
of all orders on which the change was initiated, keyed by the Id of their in-flight change basket. The map is
exposed through a global getter method:
getOrderIdByBasketIdMap
Example implementation:
global with sharing class ObserverReferenceImplementation implements
csordcb.ObserverApi.IObserver {
global ObserverReferenceImplementation() {
}
global void execute(csordcb.ObserverApi.Observable o, Object arg)
{
csordtelcoa.InflightObservable observable = (csordtelcoa.
InflightObservable)o;
Map<Id, Id> ordIdByBasketId = observable.
getOrderIdByBasketIdMap ();
System.debug('Order id by basket id:' + ordIdByBasketId);
}
}
Register your Observable with the Module
Locate the custom metadata type labeled "Observer" from the "CloudSense Order Codebase" installed package.

58
Select "Manage Records". In the list of records, click the "New" button. Populate the new record:
Lab
el-
Record description. Any text will do. (e.g. InFlightChangeCompleted)
Obs
erve
r
Na
me
The name identifying this record. Any text will do. (e.g. InFlightChangeCompleted)
Clas
s
Na
me
The name of the class that implements the IObserver interface. This class’ execute method will be
invoked by the module once the order generation is completed. Building on the example above, we
would enter "ObserverReferenceImplementation" (exclude quotation marks) here
Exe
cuti
on
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 1)
Obs
erva
ble
The name of the observed event. You must enter "AfterInflightApplied" (exclude quotation marks).
Classes Participating in Observer Pattern Implementation
Csordcb.ObserverApi.IObserver
The Observer (subscriber) interface. Every observer must implement this interface and must subscribe to the
implementation in the Observer custom metadata record.
Csordcb.ObserverApi.Observable
This is a virtual class that is extended in the module with the OrderGenerationObservable class.
InflightObservable
This class extends Csordcb.ObserverApi.Observable by providing more details on the objects participating in the
in-flight change process.
The method it exposes is:
Method name Return
type
Description
getOrderIdByBasketI
dMap
Map<Id,
Id>
A map of newly created in-flight basket Ids keyed by the Id of the order
they are changing

59
NOTE: In batch processing mode (the "Use Batch" flag in the Orders & Subscriptions Options
custom setting is ticked), registered observers will be invoked only once per batch (when the batch
is completed), regardless of how many in-flight baskets are processed by the batch.
In-Flight Change Delta
If the checkbox "Generate Inflight Change Delta" in the "Orders & Subscriptions Options" custom setting is ticked,
once the in-flight change is applied, a delta will be generated displaying all the modifications on the order caused
by the in-flight change.
The Delta can be viewed by clicking the "Visualize In-Flight Delta" button that was previously added to the order
layout. This will redirect the user to a Visualforce page where in-flight changes are visualized similar to the
"Subscription delta viewer".
If several in-flight changes are executed in the same order, one after another in a series, the in-flight delta viewer
enables browsing the changes as they happened.

60
NOTE: For in-flight changes, the delta is calculated even for Deliverables. Deliverable line items are
matched by name.
NOTE: For the Service Line Item and Subscription Line Item delta calculation to work, the Line Item
Reference Key must be configured on all line items.
Non-price Affecting In-Flight Changes
Non-price-affecting in-flight changes (functionality-wise) are a subset of in-flight changes. They can be initiated
only on the level of the Service, cannot affect child Services, and only allow changes that are guaranteed not to
affect the commercial aspect of the Service is changed.
Non-price-affecting in-flight changes are viable in a scenario where only small, non-price-affecting changes are
required.
NOTE: Non-price affecting in-flight changes are a niche, legacy feature, and using the standard in-
flight changes feature is the recommended path.
Non-Price Affecting In-Flight Changes Setup
The following steps detail what needs to be done to enable "Non-Price Affecting In-Flight" changes:
Configure a Configurator screen flow for each Product Definition which supports "Non-Price Affecting In-
Flight" changes
Add the field "Screen Flow For Service Changes" to the Product Definition page layout
Assign the screen flow (configured in step 1 above) to be used for "Non-Price Affecting In-Flight" changes by
editing the value of the "Screen Flow For Service Changes" field on the relevant Product Definition
Finally, add the "Modify Service Configuration" button to the Service page layout

61
Non-Price Affecting In-Flight Changes Process
Initiating a "Non-Price Affecting In-Flight" change is done from the context of a Service by clicking on the "Modify
Service Configuration" button. This will automatically take the user to the CloudSense CPQ Product Configuration
edit screen, invoking the screen flow configured against the Product Definition linked to the Service.
On Saving the Product Configuration, the user is then returned to the Service object. If any edited Attributes have
an output mapping to any fields on the Service object, the mapping is performed after the Product Configuration is
saved.
If any asset generating Attributes are part of the screen flow, asset values will be synchronized with the values of
asset generating Attribute fields.
NOTE: For Asset values to be updated with Attribute Field values, the Asset generating Attribute
must be a part of the screen flow for Service changes.
Non-Price Affecting In-Flight Changes Screen Flow
In-Flight changes screen flows should only contain fields that do not impact the commercial aspect of the
Subscription that a Service belongs to. In particular, the screen flow should not include the following:
Attributes that impact line items; and
Attributes that are flagged as "Desynchronises Bundle".
The Screen flow also cannot contain related Product Configurations. Those configurations can be accessed
through their respective Services.
Selective In-Flight Change
The Selective In-flight change process will execute an In-flight change on a specific Order Product belonging to an
Order. The Selective In-flight change process will only clone the product configurations related to the selected
order product into a new In-flight basket. Other Product Configurations, (not related to the selected order product
on Order), will not be cloned to the new in-flight basket and will remain Unchanged.
The "selective in-flight basket" only supports the Soft Delete operation on product configurations.
The O&S calculation of ACV / TCV will not consider if the configuration is soft deleted.
A customer-supplied implementation will be required to implement rules that will remove line items and set ETCs
for a subscription that is to be 'soft deleted'. If the user 'soft deletes' a configuration, it is the user’s responsibility
to remove regular charges and introduce termination charges if necessary. For O&S and Configurator, it is
business as usual: custom implementation will ensure those line items, and charges are set appropriately and TCV
and ACV recalculated correctly. The TCV/ACV of the 'soft deleted' PC will be reflected in the configurator’s TCV
/ACV.
The Selective In-flight basket differs from the full in-flight basket by the value of the field, 'in_flight_change_type'
on the basket:
'Full' – full in-flight changes, (old in-flight change process),
'Selective' – selective in-flight changes, (new in-flight process).
Selective In-Flight changes are required to handle all Order Products related to a product configuration quantity
group. They are not allowed to execute selective in-flight changes on partial Order Products related to a product
configuration quantity group.

62
The Selective In-flight change is initialized by executing the callable API:
'createSelectiveInflightChangeBasketForOrder' The method will clone the supplied order product’s Product
Configurations and create a new in-flight Product Basket. The method requires the following parameters:
orderProductIds, a list of Ids of orderProducts whose Product Configuration’s clones are appended to the
supplied Product Basket
processAsync, if true, the change order will be processed in batch mode. If false, it will be processed in sync
mode
orderId, Id of the provided Order
Example:
Map<String, Object> args = new Map<String, Object>{
'orderProductIds' => new List<Id>{'a1X4J0000009BLd'},
'orderId' => 'a1X4J0000009XXX',
'processAsync' => false
};
Callable api = new csordtelcoa.API_V1();
Id basketId = api.call('createSelectiveInflightChangeBasketForOrder',
args);
There is an API for deleting the Selective In-flight Basket: 'deleteSelectiveInflightChangeBasket':
The method will delete the selective in-flight Basket with all Product Configurations. The method requires the
following parameter: - basketId, Id of the provided Product Basket
Example:
Map<String, Object> args = new Map<String, Object>{
'basketId' => 'a1X4J0000009XXX'
};
Callable api = new csordtelcoa.API_V1();
api.call('deleteSelectiveInflightChangeBasket', args);
The functionality to add an additional Order Product to the existing in-flight Basket is provided by the API method:
'addOrderProductToSelectiveInflightBasket'.
The method will clone the supplied Order Product’s Product Configurations to the supplied Product Basket. The
method requires the following parameters:
orderProductIds, A list of Ids of orderProducts whose Product Configuration’s clones are appended to the
supplied Product Basket
processAsync, If true, the change order will be processed in batch mode. If false, it will be processed in sync
mode
orderId, Id of the provided Order
basketId, Id of the provided Product Basket

63
Example:
Map<String, Object> args = new Map<String, Object>{
'orderProductIds' => new List<Id>{'a1X4J0000009BLd'},
'orderId' => 'a1X4J0000009XXX',
'basketId' => 'a0c4J0000004je2',
'processAsync' => false
};
Callable api = new API_V1();
api.call('addOrderProductToSelectiveInflightBasket', args);
Simulating In-Flight Change
As with new provide and MACD order decomposition, it is possible to perform a simulation of in-flight changes
without actually initiating the changes.
The process described in detail in chapter Order Decomposition Simulation applies to in-flight changes too.
Change Orders and Delta Identification
In addition to generating orders and order details for "New Business" sales, The Module enables the generation
and management of change orders. Furthermore, the package is capable of automatically identifying delta
changes highlighting what changed between the original and replacement Services.
NOTE: In a change scenario, the resulting replacement Subscription will retain the same
Subscription number as the replaced Subscription
Change Order Setup
Change Order functionality can be set up for the Product Basket order generation processes.
Opportunity Based Order Capture
The following fields in the "Orders & Subscriptions Options" custom setting are required to be set:
Name Description
Create Mac Opportunities A flag to determine if "Change" Opportunities will be generated to manage the
change order process
Create Mac Opportunities
Button Label
The label of the button which, when clicked, will generate a change Opportunity
to initiate the change order process
Initial Mac Opportunity
Stage
The initial stage for the change Opportunity
Standalone Product Basket Based Order Capture

64
The following fields in the "Orders & Subscriptions Options" custom setting must be set:
Name Description
Create Mac Baskets A flag to determine if "Change" baskets will be generated to manage the change
order process
Create Mac Baskets
Button Label
The label of the button which, when clicked, will generate a change basket to initiate
the change order process
Setup Of Change Types
The Module provides for the ability to declare any number of change types. Currently, change types support three
types of processes:
A change process that generates a new change Opportunity linked to a Subscription being changed, with an
auto-generated Product Basket containing a copy of the relevant Product Configurations representing the
Services undergoing change
A change process that generates a new change Opportunity linked to a Subscription where a new Service
should be added
A change process that invokes an Orchestrator process on a Subscription
Name Description
Name Name of the change type
Add To
Existing
Subscription
A flag to indicate that this change type will initiate a process whereby a new Service will be
added to the Subscription where the change is initiated
Auto Create
Basket
A flag to indicate that this change type will initiate a process whereby a new basket containing
a copy of the relevant Product Configurations representing the Services undergoing change is
created
Invoke
Process
If this flag is on, this change type will invoke a CloudSense Orchestrator process
Process To
Invoke
The process template name to invoke
Request Date Request a date to be collected (Only available if "Invoke Process" is true)
Requested
Date Label
The label to use for the Date field being requested
Subscription
Date Field
API Name
The API name of the date field on the Subscription object to map the requested date to Allow
Multiple Subscriptions If the flag is on, the change type can be used for multiple Subscriptions
MAC processes
Sort Order Defines the sort order by which change type options are listed in related select lists

65
Optional Custom Setting Fields
The following options relating to change orders are also available in the "Orders & Subscriptions Options" custom
setting
Name Description
Replacement
Subscription
Delivered
State
A field to configure the state which indicates that a Subscription is replacing an already "Live"
Subscription. This state will be monitored and it will trigger the closing of the replaced
Subscription. If the value is not entered, it is defaulted to "Delivered"
Statuses Not
Allowing
Change
A CSV list of statuses which, if a Subscription is set to any of them, then change order
processes on that Subscription cannot be initiated
Subscription
Closed
Replaced
State
A field to configure the state that a Subscription is to be set to when its replacement
Subscription reaches the state indicated by the "Replacement Subscription Delivered State"
field above. If not entered, the value is defaulted to "Closed Replaced"
Revalidate
Cloned
Product
Configuration
Defines if the Product Configurations should be revalidated as soon as they are cloned
Activating Change Orders
To activate the change order processes, add the following button to the Subscription page layout
"Change Request" button

66
Initiate A Change Process
As described earlier in this guide, a Subscription is a commercial envelope that binds multiple Services together
commercially. Therefore, to protect the integrity of the commercial envelope, change order processes are always
initiated from the context of a Subscription.
A change process can be initiated from the detail page of the Subscription to be changed by clicking on the
"Change Request" button.
Change Opportunity or Change Product Basket
Change Opportunity
When a change Opportunity is generated, the change Opportunity is automatically linked to the Subscription
being changed or the Subscription being added to, and the change type of the Opportunity is automatically set to
the change type selected during the change request step (see above).
Add the following fields to the Opportunity page layout:
Change Type
Subscription To Be Added To
Subscription (related list linking the Opportunity to the Subscription(s) to be changed)
If the requested change is configured to auto-generate a basket, a new Basket is generated. This basket will
include a copy of the Product Configurations linked to the Services associated with the Subscription being
changed.
The auto-generated Product Configurations are linked to the Product Configuration as well as the Service being
replaced. Add the following 2 fields to the Product Configuration page layout
Replaced Product Configuration
Replaced Service

67
Change Basket
When a change Basket is generated, it is automatically linked to the Subscription being changed or the
Subscription being added to, and the change type of the Opportunity is automatically set to the change type
selected during the change request step (see above).
Add the following fields to the basket page layout:
Change Type
Subscription To Be Added To
Subscription (related list linking the Opportunity to the Subscription(s) to be changed)
The change Basket will include a copy of the Product Configurations linked to the Services associated with the
Subscription being changed.
The auto-generated Product Configurations are linked to the Product Configuration as well as the Service being
replaced. Add the following 2 fields to the Product Configuration page layout:
Replaced Product Configuration
Replaced Service
Accessing Change Information in CloudSense CPQ
With links to the replaced Subscription at the Opportunity or Basket level and links to the replaced Service and
Product Configuration at the new Product Configuration level, it becomes simple to access information, while
configuring the new Product Configurations in CloudSense CPQ, from the Subscription and Services undergoing
change.
Accessing Subscription Details
Accessing information from the Subscription is done by using the "$Linked" expression context in CloudSense
CPQ. 
NOTE: Refer to the CloudSense CPQ user guide for more information on this
Accessing Service & Product Configuration Details

68
The following steps show how to access details from a Service linked to the Product Configuration replacing it:
Set up an Attribute in the Product Definition
Name – ConfigId (the name is arbitrary)
Type – User Input
Add a rule containing
No Predicate
A JavaScript action
The JavaScript action should contain the following code:
var confId =
(RegExp('configId=' + '(.+?)(&|$)').exec(location.search)||[,
null])[1];
if (confId) {
CS.setAttribute('ConfigId_0', confId);
}
Using the Attribute holding the Product Configuration Id, use a dynamic lookup to fetch the replaced Service Id
associated with the Product Configuration. Then, create a further dynamic lookup to fetch details from the Service
object filtering on the retrieved Service Id.
Replacement Subscription
Once the change Opportunity sales process is finished and the Opportunity status is Closed Won (similarly, in the
case of a basket user journey, once the Basket status is Closed Won), a change Order and order details
representing the requested change will be produced. This will include a replacement Subscription which will be
linked to the old Subscription.
To see the relationship between the replaced and replacement Subscriptions add the following two fields to the
Subscription page layout:
Replaced Subscription
Replacement Subscription

69
The Replaced Subscription is linked to its change order. Its change order can be viewed by adding a "Change
Orders" related list to the Subscription layout.
Once the replacement Subscription is fulfilled by activating all of its underlying Services, then the replaced
Subscription and all of its underlying Services are all set to "Closed Replaced" or whatever is configured in the
"Subscription Closed Replaced State" custom setting field.
NOTE: If any of the replaced Services has previously reached a status listed in the Service Final
States custom setting, it will not be moved to the "Closed Replaced" state.
Delta Identification
Identifying the delta during a change scenario is crucial when trying to understand what has changed between the
original and the new state of any entity undergoing change.
The Module provides the ability to automatically identify the delta of a change scenario. The delta can be identified
at 6 levels:
Subscription
Subscription Line Item
Service
Service Line Item
Asset
Product Configuration Attribute
Consider the following scenario shown in the diagram below:

70
This scenario shows an initial Subscription containing four Services being replaced with a new Subscription
containing 4 Services. The Module automatically identifies the following:
Two Services are deleted, where for one service termination charges are applied
On one Service
One Service Line Item was deleted; and
One Service Line Item was added
Two Services were added
One Service was unchanged
Delta Identification Setup
To activate delta identification and generation, the following field in the custom setting "Order & Subscriptions
Options" must be set to true
Name Description
Generate Delta On
Change
Set to True to generate the delta between a Subscription and its
replacement
Furthermore, the following button needs to be added to the Subscription page layout
Visualise Subscription Delta
Delta Generation

71
The Module identifies the delta of change as follows:
A link between the original and new Subscriptions is established through the replaced and replacement
Subscription fields
A link is established between the original Product Configuration and the new Product Configuration through
the replaced Product Configuration field
A new "Delta Status" field is populated on the Service object to highlight how the Service was changed.
Possible delta statuses are:
Continuing In Subscription
Added To Subscription
Deleted From Subscription
A new "Delta Status" field is populated on the Service Line Item object to highlight how the line item within a
Service was changed. Possible delta statuses are:
Added
Deleted
Name Changed
Price Changed
Price And Name Changed
Unchanged
Unknown
A new "Delta Status" field is populated on the Asset object to highlight how the Asset within a Service was
changed. Possible delta statuses are:
Added
Deleted
Changed
Unchanged
Note: If a replacement record is not generated for the entity (ie. entity was "hard deleted") the
"Deleted" status will only be set against Services, line items, and assets belonging to the original
Subscription. While all other delta statuses are set on Services, line items, and assets in the
replacement Subscription. If a Line Item Delta status is "Unknown", mapping to the Line Item
Reference Key field is incorrect.
A JSON document containing the full "Delta" is stored as an attachment against the replacement Subscription
Visualizing The Full Delta

72
Visualising the delta between the original Subscription and the replacement Subscription can be done by clicking
on the "Visualise Subscription Delta" button available on the Subscription detail page.
Visualization of Product Configuration Attributes
All changed Attributes will be displayed by default. To prevent an Attribute from being represented in Delta
Viewer, the "Calculate Delta" field in the Attribute’s Attribute Definition must be unchecked.
The Attribute is represented by an Attribute label. If a label is empty, the Attribute Name is used instead.
Note: If new Attributes have been added to the MAC Product Configuration (most likely by
upgrading Product Configuration to the latest Product Definition), newly added Attributes will not
be displayed in the Subscription delta visualizer as it only displays changed Attributes
JSON Delta Attachment
A sample from the JSON delta attachment is shown below
{
"subscriptionId": "a0C1n00001cwp4sEAA",
"subscription": {
"attributes": {
"type": "csord__Subscription__c",
"url": null
},
"Id": "a0C1n00001cwp4sEAA",
"Name": "Yaris"
},
"serviceDeltaList": [{
"serviceLineItemDeltaList": [{

73
"serviceLineItem": {
"attributes": {
"type": "csord__Service_Line_Item__c",
"url": null
},
"Name": "Cosmopolitan Yaris",
"Id": "a0ww0000005eh0pAAA"
},
"serviceLineItemDeltaStatus": "Price And Name Changed"
}
],
"assetDeltaList": [],
"productConfigurationDelta": null,
"service": {
"attributes": {
"type": "csord__Service__c",
"url": null
},
"Id": "a0A1n00000naL2EEAU",
"Name": "Yaris",
"csord__Subscription__c": "a0C1n00001cwp4sEAA",
"csordtelcoa__Replaced_Service__c": "a0A1n00000naL20EAE",
"csordtelcoa__Cancelled_By_Change_Process__c": false
},
"serviceDeltaStatus": "Continuing"
}, {
"serviceLineItemDeltaList": [{
"serviceLineItem": {
"attributes": {
"type": "csord__Service_Line_Item__c",
"url": null
},
"Id": "a0w4K000000YaG1QAK",
"Name": "Cancellation fee"
},
"serviceLineItemDeltaStatus": "Added"
}, {
"serviceLineItem": {
"attributes": {
"type": "csord__Service_Line_Item__c",
"url": null
},
"Id": "a0w4K000000YaFvQAK",
"Name": "Recurring charge"
},
"serviceLineItemDeltaStatus": "Deleted"
}
],
"assetDeltaList": [],
"productConfigurationDelta": null,
"service": {
"attributes": {

74
"type": "csord__Service__c",
"url": null
},
"Id": "a0A4K000001ZknLQAS",
"Name": "A Soft deleted service",
"csord__Subscription__c": "a0C1n00001cwp4sEAA",
"csordtelcoa__Replaced_Service__c": "a0A4K000001ZknGQAS",
"csordtelcoa__Cancelled_By_Change_Process__c": true
},
"serviceDeltaStatus": "Deleted From Subscription"
}, {
"serviceLineItemDeltaList": [{
"serviceLineItem": {
"attributes": {
"type": "csord__Service_Line_Item__c",
"url": null
},
"Id": "a0w4K000000YaFvQAK",
"Name": "Recurring charge"
},
"serviceLineItemDeltaStatus": "Deleted"
}
],
"assetDeltaList": [],
"productConfigurationDelta": null,
"service": {
"attributes": {
"type": "csord__Service__c",
"url": null
},
"Id": "a0A1n00000pO54fEAC",
"Name": "A hard deleted service",
"csord__Subscription__c": "a0C1n00001cvkJGEAY",
"csordtelcoa__Cancelled_By_Change_Process__c": false
},
"serviceDeltaStatus": "Deleted From Subscription"
}
],
"subscriptionLineItemDeltaList": []
}
Reloading The JSON Delta Attachment
The JSON Delta can be reloaded into the following APEX object structure
public class ProductConfigurationAttributeDelta {
public String name {get; set;}
public cscfga__Attribute__c attribute {get; set;}
public String attributeDeltaStatus {get; set;}

75
public String originalValue {get; set;}
public String newValue {get; set;}
public ProductConfigurationAttributeDelta() {
}
}
public class ProductConfigurationDelta {
public String name {get; set;}
public String id {get; set;}
public cscfga__Product_Configuration__c productConfiguration
{get; set;}
public List<ProductConfigurationAttributeDelta>
productConfigurationAttributeDeltaList {get; set;}
public ProductConfigurationDelta() {
}
}
public class ServiceLineItemDelta {
public csord__Service_Line_Item__c serviceLineItem {get; set;}
public String serviceLineItemDeltaStatus {get; set;}
public ServiceLineItemDelta(csord__Service_Line_Item__c sli,
String sliStatus) {
serviceLineItem = sli;
serviceLineItemDeltaStatus = sliStatus;
}
}
public class SubscriptionLineItemDelta {
public csord__Subscription_Line_Item__c subscriptionLineItem
{get; set;}
public String subscriptionLineItemDeltaStatus {get; set;}
public SubscriptionLineItemDelta(csord__Subscription_Line_Item__c
sli, String sliStatus) {
subscriptionLineItem = sli;
subscriptionLineItemDeltaStatus = sliStatus;
}
}
public class AssetDelta {
public SObject asset {get; set;}
public String assetDeltaStatus {get; set;}
public String originalValue {get; set;}
public String newValue {get; set;}
public AssetDelta(SObject asset, String assetStatus) {
this(asset, assetStatus, null, null);
}
public AssetDelta(SObject asset, String assetStatus, String
originalValue, String newValue) {
this.asset = asset;
this.assetDeltaStatus = assetStatus;
this.originalValue = originalValue;
this.newValue = newValue;

76
}
}
public class ServiceDelta {
public csord__Service__c service {get; set;}
public String serviceDeltaStatus {get; set;}
public List<ServiceLineItemDelta> serviceLineItemDeltaList {get;
set;}
public List<AssetDelta> assetDeltaList {get; set;}
public ProductConfigurationDelta productConfigurationDelta {get;
set;}
public ServiceDelta(csord__Service__c svc, String svcStatus) {
service = svc;
serviceDeltaStatus = svcStatus;
serviceLineItemDeltaList = new List<ServiceLineItemDelta>();
assetDeltaList = new List<AssetDelta>();
}
}
public class SubscriptionDelta {
public List<ServiceDelta> serviceDeltaList {get; set;}
public List<SubscriptionLineItemDelta>
subscriptionLineItemDeltaList {get; set;}
public String subscriptionId {get; set;}
public csord__Subscription__c subscription {get; set;}
public SubscriptionDelta(String subId, csord__Subscription__c
sub) {
this (subId, sub, new List<ServiceDelta>(), new
List<SubscriptionLineItemDelta>());
}
public SubscriptionDelta(String subId, csord__Subscription__c
sub, List<ServiceDelta> svcDeltaList) {
this(subId, sub, svcDeltaList, new
List<SubscriptionLineItemDelta>());
}
public SubscriptionDelta(String subId, csord__Subscription__c
sub, List<ServiceDelta> svcDeltaList,
List<SubscriptionLineItemDelta> subliDeltaList
) {
this.subscriptionId = subId;
this.subscription = sub;
this.serviceDeltaList = svcDeltaList;
this.subscriptionLineItemDeltaList = subliDeltaList;
}
}
Soft Delete vs. Hard Delete in Delta Attachment
The Soft Delete operation does not delete records from the database, but only marks them as deleted (see the
"Soft Delete O&S Object Records" chapter for more details).

77
If a product configuration in the MACD basket is hard deleted, a new Service record is not generated for that
Service. Therefore the delta attachment will contain the original Service. If a product configuration is soft deleted, a
new Service record is generated and its delta status is set to "Deleted From Subscription" (the original record’s
delta status is untouched). That new record is added to the JSON delta attachment.
Orchestrator Change Processes
An Orchestrator-based change process can be initiated based on the "Delta Status" on the Service and Service
Line Item records, to ensure that the correct fulfilment or cancellation processes are kicked off.
Currently, the triggers for these processes have to be implemented in custom code as part of customer
implementation.
Invoking Orchestrator Processes from a Change Request
Apart from invoking change requests that result in "Change Opportunities" or "Change Baskets", The Module
allows the user to invoke a CloudSense Orchestrator process. To invoke a process as a result of initiating a change
request, a change type should be configured in the "Change Types" custom setting as follows:
Name: The name of the change type
Invoke Process: True
Process To Invoke: The name of the template to Invoke
Furthermore, if you require a date to be collected at the same time as placing the change request, this can be
configured as follows:
Request Date: True
Requested Date Label: The label you wish to display next to the requested date field on the change request
screen
Subscription Date Field API Name: The API name of the date field on the Subscription record you want the
requested date to be mapped to (note that the field must be created on the Subscription object)
When an Orchestrator process is initiated, a new Change order will be created and linked to the original
Subscription. Change orders can be viewed by adding a "Change Orders" related list to the Subscription layout.
Multiple Subscriptions Process
A change process can also be initiated from the detail page of the related account by clicking the "Change
Subscription(s)" button.
This enables users to select multiple Subscriptions from the provided list of related Subscriptions for the selected
account. Subscriptions with statuses listed in the "Statuses Not Allowing Change" custom setting and
Subscriptions marked as "Closed replaced" are not listed. The rest of the process from this point is the same as in
the single Subscription change process case.

78
When a MAC Opportunity or basket is created from the multiple Subscriptions, on the Opportunity or basket detail
page, the Subscriptions to Be Changed related list will have all selected Subscriptions listed.
Removing Subscriptions to be changed from the basket
By removing records from the "Subscriptions to be changed" related list, the system removes all related Product
Configurations from the basket that were included in the multiple Subscriptions change process. The effect is the
same as if the target Subscriptions were not included in the selection list in the initial multiple Subscriptions
change process.
NOTE: Deleting top-level Product Configurations from the basket might not cause the same effect.
Adding extra Subscriptions to be changed to the MAC Opportunity or basket
To add some extra Subscriptions to be changed to the existing MAC Opportunity, there is an option to click on the
"Add Subscriptions to Opportunity" button. This opens a screen that allows selecting extra Subscriptions attached
to the account. The result is the same as if the extra Subscriptions were selected in the initial multiple Subscription
selection processes.

79
The stages in which the addition of new Subscriptions to Opportunity or basket is not possible can be listed in a
custom setting labelled "Subscription Appending Not Allowed".
Change process API support
The API exposes several methods enabling multi-Subscription MAC Opportunities / baskets. Methods enable the
creation of a MAC Opportunity / Basket from a list of Subscriptions, adding additional Subscriptions to an already
created MAC Opportunity / Basket and polling of method execution.
Since multiple Subscriptions are processed and each Subscription can be related with a quite complex Product
Configuration structure, the method can invoke asynchronous processing in a batch (especially for Product
Configuration cloning). When batch processing is enabled in custom settings, the method stores the batch process
Id against the Opportunity or basket record (the "Product Configuration Clone Batch Job Id" field).
The API is implemented as a global static class within The Module package: csordtelcoa.API_V1.
Method createMacOpportunityFromSubscriptions(List subscriptions, Change_Types__c changeType, String
oppRecordType, String opportunityName, ICallback callback)
The method takes a list of Subscriptions and creates a new MAC Opportunity object based on a change type. The
method can be invoked for a single Subscription (in that case even Add to Existing Subscription change types are
supported). The method returns the Id of the newly created Opportunity record.
Parameters
Param
eter
Type Description
subscri
ptions
List List of Subscription objects to include in the MAC Opportunity. Each object must
have Id and csord__Account__c fields fetched
change
Type
csordtelcoa__
Change_Type
s__c
A Change Type, one of the available from the Change Type Custom Setting. All
fields must be fetched (for instance using Change_Types__c.getAll().get
('ChangeTypeName'))
oppRe
cordTy
pe
String An Opportunity record type Id. If defined, the new Opportunity will be created using
the record type.

80
opport
unityN
ame
String A name for the new Opportunity. If left blank, the system will default to a string:
'MAC on [CurrentDate]'
callbac
k
ICallback Callbacks are deprecated. This parameter must always be null.
Return
The method returns the Opportunity Id of new created MAC Opportunity.
Example
Id newOpportunityId = csordtelcoa.API_V1.createMacOpportunityFromSubscriptions
(subscriptionList, aChangeType, null, ‘Opportunity name’, null);
Method createMacOpportunityFromSubscriptions(List{{<Id}}> SubscriptionIds, String changeTypeName, Id
oppRecordTypeId, String opportunityName, Boolean processAsync)
The method takes a list of Subscriptions and creates a new MAC Opportunity object based on the change type.
The method can be invoked for a single Subscription (in that case even Add to Existing Subscription change types
are supported). The method returns the Id of the new Opportunity record.
Parameters
Parameter Type Description
subscriptionI
ds
List
{{<Id>}}
List of Ids of Subscription objects to include in the MAC Opportunity
changeType
Name
String The name of the Change Type, one of those available from the Change Type Custom
Setting
oppRecordTy
peId
Id The Opportunity record type Id. If defined, the new Opportunity will be created using
the record type.
opportunityN
ame
String The name for the new Opportunity. If left blank, the system will default to a string:
'MAC on [CurrentDate]'
processAsyn
c
Boolean True if change order should be fulfilled in async fashion (batch), false if it should be
processed synchronously
Return
The method returns the Opportunity Id of new MAC Opportunity.
Example
Id newOpportunityId = csordtelcoa.API_V1.createMacOpportunityFromSubscriptions
(subscriptionIdList, ‘Upgrade’, null, ‘Opportunity name’, false);
Method addSubscriptionsToMacOpportunity(Opportunity opportunity, List subscriptions, ICallback callback)

81
The method adds additional Subscriptions to an existing MAC Opportunity (perhaps created using the
createMacOpportunityFromSubscriptions method). If there is a running job from a previous batch process on the
same Opportunity, the method raises an exception.
Parameters
Pa
ra
m
et
er
T
y
p
e
Description
op
po
rtu
nit
y
O
p
p
or
tu
ni
ty
MAC Opportunity to extend with additional Subscriptions (the result of previous executed
createMacOpportunityFromSubscriptions method). Fields Id, Name, cscfga__Product_Baskets__r,
Product_Configuration_Clone_Batch_Job_Id__c, Change_Type__c, accountid, recordtypeid, and
StageName must be fetched
su
bs
cri
pti
on
s
Li
st
List of Subscription objects to include additionally in the MAC Opportunity. Only the Id field is
required
cal
lb
ac
k
IC
all
b
ac
k
Callbacks are deprecated. This parameter must always be null.
Return
Returning the same MAC Opportunity Id.
Example
csordtelcoa.API_V1.addSubscriptionsToMacOpportunity(opportunity, subscriptionList, null);
Method addSubscriptionsToMacOpportunity(List{{<Id>}} subscriptionIds, Id opportunityId, Boolean processAsync)
The method adds additional Subscriptions to an existing MAC Opportunity (possibly created by the
createMacOpportunityFromSubscriptions method). If there is a running job from a previous batch process on the
same Opportunity, the method raises an exception.
Parameters
Parame
ter
Type Description
List of Ids of Subscription objects to add to the MAC Opportunity

82
subscrip
tionIds
List
{{<Id
>}}
opportu
nityId
Id Id of a MAC Opportunity to extend with additional Subscriptions (the result of a previously
executed createMacOpportunityFromSubscriptions method)
process
Async
Boole
an
True if change order should be fulfilled in async fashion (batch), false if it should be
processed synchronously
Return
Returns the same MAC Opportunity Id.
Example
csordtelcoa.API_V1.addSubscriptionsToMacOpportunity(subscriptionIdList,
opportunityId, false);
Method pollOpportunitySubscriptionsResult
The method checks the status of the batch process. This is useful for polling from, for example Visualforce. The
method takes the MAC Opportunity Id and returns an instance of the StatusResult object.
Parameters
Parameter T
y
p
e
Description
macOppor
tunityId
Id Id of the MAC Opportunity (the result of previous executed
createMacOpportunityFromSubscriptions or addSubscriptionsToMacOpportunity methods)
Return
StatusResult object instance.
Example
csordtelcoa.StatusResult status = csordtelcoa.API_V1.
pollOpportunitySubscriptionsResult(opportunityId);
Method createMacBasketFromSubscriptions(List subscriptions, Change_Types__c changeType, String
basketName, ICallback callback)
The method takes a list of Subscriptions and creates a new MAC Basket object without the creation of an
Opportunity. The method can be invoked for a single Subscription (in that case even Add to Existing Subscription
change types are supported). The method returns the Id of the new created basket record.
Parameters
Type Description

83
Para
mete
r
subs
cripti
ons
List List of Subscription objects to include in the MAC basket. Fields Id, csord__Account__c
must be fetched
chan
geTy
pe
csordtelcoa__
Change_Types
__c
A Change Type, one of the available from the Change Type Custom Setting. All fields
must be fetched (for instance using Change_Types__c.getAll().get
('ChangeTypeName'))
bask
etNa
me
String A name for the new basket. If left blank, the system will default to a string: 'MAC
basket: [CurrentDate]'
Callb
ack
ICallback Callbacks are deprecated. This parameter must always be null
Return
The method returns the Basket Id of new created MAC Basket.
Example
Id newBasketId = csordtelcoa.API_V1.createMacBasketFromSubscriptions
(subscriptionList, aChangeType, ‘Basket name’, null);
Method createMacBasketFromSubscriptions(List{{<Id>}} subscriptionIds, String changeTypeName, String
basketName, Boolean processAsync)
The method takes a list of Subscription Ids and creates a new standalone MAC basket object (i.e. a basket with no
parent Opportunity). The method can be invoked for a single Subscription (in that case even "Add to Existing
Subscription" change types are supported). The method returns the Id of the newly created basket record.
Parameters
Parameter Type Description
subscriptionI
ds
List
{{<Id>}}
A list of ids of Subscription objects to include in the MAC basket
changeTypeN
ame
String A name of a change type, one of the available from the Change Type Custom
Setting
basketName String A name for the new basket. If left blank, system will default to a string: 'MAC basket:
[CurrentDate]'
processAsync Boolean True if change order should be fulfilled in async fashion (batch). False it should be
processed synchronously
Return
The method returns the Basket Id of new created MAC Basket.

84
Example
Id newBasketId = csordtelcoa.API_V1.createMacBasketFromSubscriptions
(subscriptionIdList, ‘Upgrade’, ‘Basket name’, false);
Method addSubscriptionsToMacBasket(cscfga__Product_Basket__c basket, List subscriptions, ICallback callback)
The method adds additional Subscriptions to an existing MAC Basket (possibly created using the
createMacBasketFromSubscriptions method). If there is a running job from a previous batch process on the same
basket, the method will raise an exception.
Parameters
Param
eter
Type Description
basket cscfga__Produc
t_Basket_c
MAC basket to extend with additional Subscriptions (the result of a previously
executed createMacBasketFromSubscriptions method)
subscri
ptions
List A list of Subscription objects to include additionally in the MAC basket. Only the Id
field must be fetched
callbac
k
ICallback Callbacks are deprecated. This parameter must always be null
Return
Returning the same MAC Basket ID.
Example
csordtelcoa.API_V1.addSubscriptionsToMacBasket(aProductBasket, subscriptionList, null);
Method addSubscriptionsToMacBasket(List{{<Id>}} subscriptionIds, Id basketId, Boolean processAsync)
The method adds additional Subscriptions to an existing MAC Basket (possibly created using the
createMacBasketFromSubscriptions method). If there is a running job from a previous batch process on the same
basket, the method will raise an exception.
Parameters
Paramet
er
Type Description
subscript
ionIds
List
{{<Id>
}}
A list of Ids of Subscription objects to add to the MAC basket
basketId Id Id of the MAC basket to extend with additional Subscriptions (the result of previous
executed createMacBasketFromSubscriptions method)
process
Async
Boole
an
True if the change order should be fulfilled in async fashion (batch), false if it should be
processed synchronously
Return

85
Returns the same MAC basket ID.
Example
csordtelcoa.API_V1.addSubscriptionsToMacBasket(subscriptionIdList, productBasketId,
false);
Method pollBasketSubscriptionsResult
The method checks the status of the batch process. This is useful for polling from e.g. visual force pages in the
similar way as BatchProgressComponent polls batch execution status. The method takes the MAC basket Id and
returns an instance of the StatusResult object.
Parameters
Parame
ter
Ty
pe
Description
macBas
ketId
Id Id of the MAC basket (the result of previous executed createMacBasketFromSubscriptions or
addSubscriptionsToMacBasket methods)
Return
StatusResult object instance.
Example
csordtelcoa.StatusResult status = csordtelcoa.API_V1.pollBasketSubscriptionsResult
(basketId);
Method createProcess
The method can be executed for Invoke Process enabled change types. For all supplied Subscriptions, the method
will create a new Opportunity process as defined by the selected change type.
Parameters
Pa
ra
me
ter
Type Description
su
bs
cri
pti
on
s
List A list of Subscriptions on which the process will be created. Only the Id field must be fetched
ch
an
ge
Ty
pe
csordtelco
a__Chang
e__Types
__c
A Change Type, one of the available from the Change Type Custom Setting. The method
raises an exception if the Change Type is not an Invoke Process change type. All fields must
be fetched (for instance using Change_Types__c.getAll().get('ChangeTypeName'))

86
Return
StatusResult object instance.
Example
csordtelcoa.StatusResult result = csordtelcoa.createProcess(subscriptionList,
aChangeType);
StatusResult object
The StatusResult object represents the response in the poll methods calls.
Properties
Property Type Description
status Enum One of the following: RUNNING, SUCCESS, ERROR,
batchId Id Id of the underpinning apex batch process
progress Decimal Percentage of execution (from batch). If SUCCESS, the result is 100.
errorMessage String If status == ERROR defines the error message, null otherwise
errorSubscription
s
List
{{<Id>}}
This property is deprecated, is not used and will always be null
failedRecordIds List
{{<Id>}}
In case of error, the field has the list of all records on which an error has
occurred
Filtering MACD Opportunity record types
Record Types are an optional feature that offers a way to group records that are used for a similar purpose. For
example, one can use record types to differentiate between different business processes and display different
picklists and page layouts to different users based on their profiles.
The Module supports the creation of MACD Opportunities with a custom record type. If enabled, it will display a
picklist with all Opportunity record types available to the user’s profile.

87
Some Opportunity record types do not make sense in the MACD context. It’s possible to limit the record types
available in the picklist.
The record type filtering is accomplished by combining two custom settings entries and Record Type settings in
user profiles.
To enable custom record types for MACD Opportunities, check the "Use Opportunity Record Types" checkbox in
the "Orders & Subscriptions Options" custom setting.
In the Administration Setup -> Manage Users -> Profiles, a profile can be selected, and then it is possible to set
which record types can be used by a particular profile in the "Record Type Settings" section. Modifying
Opportunity record types affects all Opportunities, not just MACD Opportunities.
The two custom settings are used to refine record type related behaviour when creating MACD Opportunities.
If no MACD Opportunity record type handling is required, the "Use Opportunity Record Types" setting should be
left untouched. That way all MACD Opportunities will be created with a default record type for the user’s profile -
be it Master or a custom record type. (That record type can be edited on the standard Opportunity layout once the
Opportunity is created.) If, however, "Use Opportunity Record Types" is checked, a second setting, "MACD
Opportunity record types" is inspected to decide which record types can be assigned to a MACD Opportunity.
If "MACD Opportunity record types" is empty, it is disregarded and all Opportunity types allotted to the user’s
profile are displayed.
If, on the other hand, it contains a comma-separated list of record types, a cross-section of that list and the profile’
s Opportunity types is displayed. If the result of a cross-section is an empty set of record types, the default record
type is used.
Mapping Service Field from Original to MAC Service
There are use cases where fields exist that are unrelated to the Product Configuration and fit better to the Service
itself.
Those fields are defined on the Service Object and are updated directly by the user rather than having originally
been configured in the Product Configuration and mapped onto the Service Record.

88
1.
2.
3.
4.
It is possible to create a mapping for those fields so that they can participate in the business rules execution during
the order capturing process and be transferred to the new MAC Service. To accomplish that, a mapping between
Product Definition Attribute and Service mapping is necessary. Here is an example of creating a new mapping:
The Service Object field with API name “Service_Field__c” is now mapped to the "Shadow Port Speed" Attribute
of the Product Definition "IPVPN Site". It can now participate in the business rules execution during the order
capturing process. If we wanted to ignore this mapping in cases when “Service_Field__c” is empty or null, we
would select the "Ignore Empty" checkbox.
NOTE: In case of invalid mapping in configuration i.e. when a non-existing Service field is entered in
the configuration setting, or if a Service field is mapped to a non-existing Product Configuration
Attribute, or if the field types do not match, the entire change request process will fail.
If the field Service_Field__c needs to be mapped back to the MACD Service that’s created once the Opportunity is
Closed Won, we need to add output mapping to the "Shadow Port Speed" Attribute:
To sum up the above description, here are steps to set up the mapping:
Create a custom field on the Service custom object
Create an Attribute Definition on the appropriate Product Definition and set its data type to correspond to
the Service custom field type
Enter a new row in the "Service Fields MACD Mapping" custom settings
Add the Service object field’s API name to the Product Definition Output Mapping property
All fields entered in the mappings will be copied over to the new MACD Service once it is created.
NOTE: After a Service enters MACD it should not be changed. A business process should be
implemented to prevent changes to a Service while it is changing.
NOTE: Only Attributes that have output mapping set on Attribute Definition will be copied over to
the MAC Service.

89
1.
2.
NOTE: When defining MACD mapping, make sure that the "Is Contextualized" flag is set on the
target Product Definition. Only Attributes on Product Configurations whose definition has the flag
set are eligible for Service field mapping (Is Contextualized is checked by default but can be
unchecked on imported Product Definitions).
Executing Code After MACD Basket is Populated
In a lot of cases, a custom implementation needs to execute a piece of code after the MACD Basket has been
populated with all the Product Configurations, and/or all Product Configurations in a MACD basket have been
revalidated.
The module leverages the Observer pattern to enable implementers to do this.
The Observer pattern is a well-known behavioural software design pattern that provides a way for an object
(observable) that is a source of change to notify interested parties (observers) that a change has occurred.
In this particular case, a change request process notifies an arbitrary number of observers when
all Product Configurations have been cloned to the Product Basket; and
all Product Configurations have been revalidated (only invoked if the "Revalidate Cloned Product
Configuration" flag in custom settings has been set).
Observers announce their interest in a particular event by registering a piece of code that they want the module to
run once one or both of the above events has occurred.
Registering a New Observer
For the custom code to be executed after the cloning or revalidation is completed, the implementation must:
Provide a class that implements the IObservable interface, and implement custom code in the "execute" method
Register that code with the module using the Observer custom metadata
When the module is done with order generation (synchronous or batch) it will execute each registered class’
"execute" method.
Implement csordcb.ObserverApi.IObserver interface
In your custom code, write a new class that will implement the IObserver interface defined in the O&S Codebase
package.
In the class’ execute method, cast the more generic csordcb.ObserverApi.Observable input parameter into
csordtelcoa. ChangeRequestObservable. The global csordtelcoa. ChangeRequestObservable class instance
contains a List of Ids of all Product Configurations that have been cloned into the new basket and it is exposing
them through a global getter method:
getProductConfigurationIds
Example implementation:
global with sharing class ObserverReferenceImplementation implements
csordcb.ObserverApi.IObserver {
global ObserverReferenceImplementation() {
}

90
1.
2.
global void execute(csordcb.ObserverApi.Observable o, Object arg)
{
csordtelcoa.ChangeRequestObservable observable = (csordtelcoa.
ChangeRequestObservable)o;
List<Id> clonedIds = observable.getProductConfigurationIds();
System.debug('Clone count:' + orderRequestIds.size());
}
}
Register your Observables with the Module
Locate the custom metadata type labeled "Observer" from the "CloudSense Order Codebase" installed package.
Select "Manage Records". In the list of records, click the "New" button. For each observer, populate the new
record. There are two events you can observe:
After the Product Configuration cloning is completed
After the Product Configuration revalidation is completed
Registering cloning completed observer
Fiel
d
Description
Lab
el
The record description. Any text will do. (e.g. ChangeRequestCloningCompleted)
Obs
erve
r
Nam
e
The name identifying this record. Any text will do. (e.g. ChangeRequestCloningCompleted)
Clas
s
Nam
e
The name of the class that implements the IObserver interface. This class’ execute method will be
invoked by the module once order generation is completed. Building on the example above, we would
enter "ObserverReferenceImplementation" (exclude quotation marks) here
Exec
utio
n
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 10)

91
Obs
erva
ble
Name of the observed event. You must enter "AfterChangeRequestCloningCompleted" (exclude
quotation marks)
Registering revalidation completed observer
Fiel
d
Description
Lab
el
The record description. Any text will do. (e.g. ChangeRequestRevalidationCompleted)
Obs
erve
r
Nam
e
The name identifying this record. Any text will do. (e.g. ChangeRequestRevalidationCompleted)
Clas
s
Nam
e
The name of the class that implements the IObserver interface. This class’ execute method will be
invoked by the module once order generation is completed. Building on the example above, we would
enter "ObserverReferenceImplementation" (exclude quotation marks) here
Exec
utio
n
Ord
er
If there is more than one observer, you can define the execution order here. Any integer will do (e.g. 10)
Obs
erva
ble
Name of the observed event. You must enter "AfterChangeRequestRevalidationCompleted" (exclude
quotation marks)
A sample Observer record is displayed in the image below:
Classes Participating in Observer Pattern Implementation
Csordcb.ObserverApi.IObserver
The observer (subscriber) interface. Every observer must implement this interface and must subscribe to the
implementation in the Observer custom metadata record.
Csordcb.ObserverApi.Observable

92
This is a virtual class that is extended in the module with the OrderGenerationObservable class.
ChangeRequestObservable
This class extends Csordcb.ObserverApi.Observable by providing more details on the objects generated by the
order generation process.
The methods it exposes are:
Method name Return
type
Description
getProductConfigurationId
s
List{{<Id>}} A list of cloned and/or revalidated Product Configuration
Ids
Legacy Quantity-Based Selling
Using quantities in the CloudSense CPQ enables the generation of a large number of identical or very similar
Subscriptions/Services from a single Product Configuration.
Using quantities can significantly reduce the usage of enterprise storage space and simplify the handling of
Product Basket since multiple identical configurations can be reduced to a single configuration.
In an example where we want to create 100 identical Subscriptions, we can either create 100 identical Root
Product Configurations or we can create a single Product Configuration with a quantity of 100 and the result will
be the same - 100 Subscriptions. The latter is using 100x fewer resources and is significantly simpler to handle
than the former.
This image illustrates how the Product Configuration of quantity = 10 decomposes into orders and Subscriptions:

93
The difference here is that all items stemming from the Product Configuration with a quantity greater than 1 are
grouped into a solution. A Solution encompassing all the objects is called a "Quantity grouping".
A Solution has a look-up to the Product Configuration that created it.
Limitations
Using legacy quantities has some limitations.
They only save resources when a subscription is newly provided. After a subscription is created, it continues its
lifecycle independent of the module, so it or its constituents can be changed at will. When a MACD is
performed on this subscription, some of the changes made can be brought into MACD via "Service Fields
MACD Mappings" custom setting. From that follows that each subscription needs to be represented with a
single product configuration, with a quantity of 1. Hence, resources saved during new provide are not
propagated to MACD. To avoid this, please use the new iteration of the Quantity-Based Selling feature
described in the next chapter.
Quantity greater than approx. 5000 can cause issues with the Order Decomposition Batch Engine. If the
project needs to support quantities greater than 5000, it is recommended to use the Orders and Subscriptions
Service.
Only Root Product Configurations can have a quantity greater than one. Although the CloudSense CPQ engine
allows a quantity > 1 to be set on related products, The Module does not yet support such a scenario.
NOTE: Since The Module allows for creating Product Configuration hierarchies using Attribute
based 'Lookup' relationships, it’s technically possible to create a hierarchy where Child Product
Configurations will have a quantity greater than 1. However, that configuration is not supported and
the order decomposition of such a configuration will not work correctly.
Order Product Generation
There are two different decomposition options for generating an Order Product.
One Order Product is generated for all units of the Product Configuration quantity
One Order Product is generated for each unit of the Product Configuration quantity
The strategy is configured at the Product Definition Level, specified on the Boolean field 'Order Product per Unit of
Quantity' on Product Definition.
If the 'Order Product per Unit of Quantity' is unchecked, that means that only one Order Product will be created for
each root Product Configuration regardless of the quantity of root Product Configurations.
If the ’Order Product per Unit of Quantity’ is checked, that means that as many Order Products will be created as
there are root Product Configurations.
As shown previously, for each Product Configuration with a quantity > 1, a set of Subscriptions is generated. The
Subscription count is equal to the quantity.
If we compare the order decomposition of 10 identical Product Configurations to the order decomposition of a
single Product Configuration with a quantity = 10, there are only 2 differences:
If the 'Order Product per Unit of Quantity' is set to false on Product Definition then in the first case we get one
basket order and 10 Order Products, while in the quantity case we get one order and only one Order Product

94
If the 'Order Product per Unit of Quantity' is set to true on Product Definition then in the first case we get one
basket order and 10 Order Products, and in the quantity case we get one order and 10 Order Products
In the quantity case order, Order Product, Subscriptions, Deliverable, and Services are added to a solution
Deliverable
If a Product Configuration’s definition is of type 'Delivery', order decomposition will create a number of
Deliverables equal to the quantity of the source Product Configuration. The below image illustrates the
decomposition of a Product Configuration into a Deliverable.
Change Request (MACD)
With a change request (MACD), we initiate a Subscription change by adding, removing, or modifying existing
Services or Service properties.
In the case of a MACD, all root Product Configurations have a quantity = 1 since we are always changing
individual Subscriptions. If the quantity is increased on a root Product Configuration, it results in new
Subscriptions being generated.

95
If the root Product Configuration quantity is increased in the MACD basket, order decomposition will create a
number of Subscriptions equal to the quantity in the root Product Configuration. However, it is worth noting that
only one of those Subscriptions will be treated as a change Subscription replacing the original Subscriptions, while
the rest will be treated as a new provide. That will be visible from the delta calculation where Services belonging
to the change Subscription will be denoted as 'Continuing In Subscription', while the rest will be treated as new
provides and as such will not have a delta status.
Quantity-Based Selling
Overview
Quantity Based Selling (QBS) is the name given to the process where a Product Configuration is submitted for
Order Decomposition with a Quantity > 1.
For every Product Configuration with multiple quantities, the order decomposition process will create multiple
O&S records. For a single Product Configuration record with the quantity of 5, there will be 5 Order Products, 5
Subscriptions, and 5 Services or 5 Deliverables. After Order Decomposition, all Subscriptions, Services, and
Deliverables will point to the same related single Product Configuration record. The Order Decomposition process
supports the decomposition of MACD or In-flight baskets with both QBS and Non-QBS Product Configurations.
Limitations
The QBS capability is only implemented in the "One Order per Basket" order decomposition strategy.
The QBS implementation uses the "One Order Product per unit of quantity" strategy. So, for every unit of quantity
a separate Order Product record is created.
The QBS implementation does not support the "One single Order Product for all units of quantity" strategy.
Quantity-Based Selling Configuration
The Is quantity-based selling flag
Product Configuration records to undergo QBS are marked by setting the value of the field
“is_quantity_based_selling__c” to true. This is achieved using a special API .setQBSConfigurations
The API reverses the setting.unsetQBSConfigurations
To be able to successfully convert a Product Configuration from QBS to a Non-QBS use case, the configuration
requires to have quantity = 1, otherwise, an exception will be thrown.
It is only valid for the top-level (root) Product Configuration to have quantity >1.
Solution
During the order decomposition process, a Solution record with the type of "Quantity Based Selling" is created as
an "umbrella" Solution record, to group all the O&S records that are created during order the decomposition
process for a related configuration. Every O&S record (Order Products, Subscription, Services, and Deliverables)
created from a given Product Configuration will have the same solution records.
The QBS implementation uses a solution record to create and add QBS Product Configurations into a MACD
basket.
Quantity Based Selling Functionality in MACD or In-Flight baskets

96
There are several QBS functions supplied to enable the manipulation of Product Configurations in a basket.
Set QBS Configurations
Will convert a Non-QBS Product Configuration to a QBS Product Configuration. This method will accept a set of
Non-QBS Product Configurations.
Unset QBS Configuration
Will convert a QBS Product Configuration to a Non-QBS Product Configuration. It is not possible to convert a QBS
Product Configuration with a quantity greater than 1 to a Non-QBS Product Configuration. This method will
accept a set of QBS Product Configurations.
Split QBS Configuration
A single MACD Product Configuration can be split into one or many parts. Each part internally maintains a list of
subscriptions under change (replaced subscriptions). QBS Product Configuration can be split when one group of
subscriptions needs to be differentiated from the other. Splitting Product Configurations should be performed on
Product Configuration before Order Decompositions.
The method will accept the configuration that is being split and a delta list of order product that needs to be split
assigned to the split product configuration.
Increase Quantity
This method will accept a QBS Product Configuration and the quantity increase amount. The result will be that the
amount passed in the input parameters is added to the existing quantity.
Decrease Quantity
The QBS implementation does not support a quantity decrease in the MACD basket or the In-Flight basket.
Product Configuration quantity decrease is supported by a combination of configuration splitting and soft delete.
Delete Configuration from MACD Basket
To delete Product Configuration from the basket SoftDelete API must be used. QBS implementation does not
support the hard delete of Product Configuration.
QBS New Provide
Overview
A QBS New Provide basket is created in the same way as the legacy quantity-based selling new provide basket.
There is no difference between a QBS new provide basket and a legacy quantity-based selling New Provide
basket except that product configurations have to be marked as QBS using QBS API, .setQBSConfigurations
The QBS new provide basket is decomposed in the same way as the legacy quantity-based selling new provide
basket. The results are exactly the same.
QBS MACD
Overview
Quantity Based Selling offers a new way of creating MACD - based on the "Quantity Based Selling" solution.
When MACD is invoked on a "Quantity Based Selling" solution, a new MAC basket is created with a single root

97
configuration, with a quantity of "n" representing the whole solution. This is different from the current way we
handle quantities. If we start with a single root configuration with a quantity of "n", that we decompose into "n"
subscriptions, and we then perform MACD on all those subscriptions:
In a classic MACD, we would generate "n" product configurations - one for each subscription
In the new QBS implementation we only generate a single Product Configuration with a quantity of "n"
Consequently, the MACD basket is much smaller. That is possible with QBS since QBS enforces equality of all
subscriptions and services in a solution, from the O&S standpoint.
Create MACD basket with QBS configurations
The MACD basket is created based on the "Quantity Based Selling" solution, using QBS APIs, createMacBasket
, or . Adding additional ProductFromQBSSolutions createMACOpportunityFromQBSSolutions
Configurations to the basket is achieved by using either oraddQBSSolutionToMacBasket addQBSSolutionTo
APIs.MacOpportunity
NOTE: This new functionality is exposed via API only!
The MACD basket can be split, a Product can be added and QBS Product Configurations can be soft-deleted (The
hard deletion of Product Configuration from a MACD basket is not allowed).
MACD Limitations
The QBS implementation enforces that all QBS-based subscriptions must go under MACD together! Initiating a
change request on a single subscription that is part of a QBS is not allowed!
NOTE: Product Configurations can only be soft-deleted from a basket required. The QBS
implementation does not support the hard delete of Product Configurations!
NOTE: The QBS implementation ignores Service MACD mappings!
QBS Order Decomposition
The Order Decomposition of a MACD basket is performed in the same way as in Non-QBS use cases with some
exceptions. Product Configurations do not have a lookup to the replaced subscription, as a single Product
Configuration replaces many subscriptions. Replaced Subscriptions and Replaced Services lookup fields will be
empty on a Product Configuration record after the MACD Order Decomposition process has been completed.
There will be multiple Replaced Subscriptions and Replaced Services for a single QBS Product Configuration
record. Instead, the QBS implementation maintains an internal record in an attachment (to the Product
Configuration record), containing a list of replaced subscriptions.
QBS Order Decomposition Limitations
Quantity greater than approx. 5000 can cause issues with the Order Decomposition Batch Engine. If the project
needs to support quantities greater than 5000, it is recommended to use the Orders and Subscriptions Service.
QBS In-Flight
Overview
QBS Product Configurations in an In-Flight basket have the lookup to the original configuration the same way
standard In-flight Product Configurations do.

98
Create an In-Flight basket with QBS configurations
The creation and processing of an In-Flight basket are based on Order in the same way as it is for standard
quantity In-flight change.
The In-Flight basket can be split, a Product can be added and QBS Product Configurations can be soft-deleted
(The hard deletion of Product Configuration from an In-Flight basket is not allowed).
Selective In-Flight
The creation and processing of a Selective In-Flight basket are based on Order Product in the same way as it is in
Non-QBS use cases.
In-Flight limitations
Product Configurations can only be soft-deleted from a basket required. The QBS implementation does not
support the hard delete of Product Configurations.
QBS actions
Basket manipulation
Set QBS Configurations
Unset QBS Configurations
Split QBS Configuration By Order Products
Increase QBS Configurations
Soft Delete Configuration
Soft UnDelete Configuration
Support for the MACD process
Create MacBasket From QBS Solutions
Add QBS Solution To Mac Basket
Create MAC Opportunity From QBS Solutions
Add QBS Solution To Mac Opportunity
Support for In-Flight process
Create an In-flight Change Basket For Order
Create a Selective In-flight Change Basket For Order
Add Order Product To Selective In-flight Basket
O&S Service
It is possible to leverage the O&S Service for change order creation, In-flight change, and order decomposition via
global API methods.
In a nutshell: The Module gathers all data relevant to the change request or order decomposition process in a
single message, and posts that message to the O&S Service which then processes the input data and posts back a
set of records. In case of a change order, the records are MAC Opportunity, Product Basket, Product
Configurations, Attributes, and Attribute Fields. In the case of order decomposition, they are Order, Order Product,
Subscription, Service, Deliverable, etc.

99
1.
2.
3.
4.
5.
1.
2.
3.
1.
2.
3.
4.
1.
2.
The data is then inserted into Salesforce.
This process performs the same steps as the standard Salesforce-based process.
For change request:
Creating the new Product Basket, Opportunity
Cloning all objects relevant to Subscription(s) under change into the new basket
Upgrading the affected Product Configurations to the latest Product Definition
Performing MACD mappings from service to attributes
Invoking custom observers
For order decomposition:
Create all relevant records (Order, Subscription, Service, Deliverable, etc.)
Generate subscription delta (if required)
Invoke custom observers
For In-flight change basket creation:
Creating the new In-flight Product Basket
Cloning all objects relevant to order product(s) under change into the In-flight basket
Performing MACD mappings from service to attributes
Invoking custom observers
For applying In-flight changes:
Update all relevant records (Order, Subscription, Service, Deliverable etc.) in-place and create new records
Invoke custom observers
The differences are roughly that:
There is no sync/async option – the Salesforce batch processes are not used, but data is processed in two
synchronous phases instead: in the first phase, a single transaction gathers all necessary data and sends it to
the O&S Service via a single callout, and in the second phase O&S Service makes many parallel callbacks that
insert data into Salesforce
If processing a very large payload, the outgoing message will be compacted and O&S Service will initiate
further calls to Salesforce using the standard Salesforce REST API to acquire all relevant data
All steps except for Custom Observers are performed remotely by the O&S Service
Observers must be executed on SF as observers are apex code, but O&S Service orchestrates observer
invocation so that observers can be configured to run in one or multiple separate transactions. (Please note
that observers now run in synchronous transactions and therefore have to obey synchronous transaction
limits).
It is no longer possible to query the change request status via the API method
"pollOpportunitySubscriptionsResult" as there is no opportunity yet! The process’ status (for both order
decomposition and change order generation) can be tracked via the new API method
"pollChangeRequestCreationStatus"
SObjects serialized into the Subscription Delta file (generated during order decomposition) no longer contain
superfluous fields. The only fields they now hold are Id and Name. Additionally, serialized service records
contain lookups to the subscription and the replaced service
API support
The Module exposes additional global methods:
createChangeRequest(List{{<Id>}} subscriptionIds, String changeTypeName, Id recordTypeId, String name)

100
The method takes a list of subscription Ids and creates a new MAC Opportunity (or, if Orders & Subscriptions
Options custom settings mandate, a standalone product basket ) based on the supplied change type, and record
type.
It returns an Id of the csordtelcoa__Task__c record. That Id can be used to poll the status of the change order
creation.
Parameters
Paramet
er
Typ
e
Description
subscrip
tionsIds
List
{{<Id
>}}
List of Ids of subscription objects to include in the MAC opportunity
changeT
ypeNam
e
Strin
g
Name of a change type, as defined in the Change Type Custom Setting
recordT
ypeId
Id An opportunity record type Id. If defined, the new opportunity will be created using the
record type. If null is used, the opportunity will be created with the default record type
name Strin
g
A name for the new opportunity
Return
The method returns the id of the task record
Example
csordtelcoa.OSServiceActions.createChangeRequest(subscriptionIdsList, 'Upgrade',
null, 'MAC Opportunity');
addToChangeRequest(List{{<Id>}} subscriptionIds, Id existingContainerId)
The method takes a list of subscription Ids and appends all Product Configurations relevant to these subscriptions
and related services to an existing MAC Opportunity (or to an existing standalone product basket).
It returns an Id of the csordtelcoa__Task__c record. That Id can be used to poll the status of the change order
creation.
Parameters
Parameter Type Description
subscriptionsId
s
List
{{<Id>}}
List of Ids of subscription objects to include in the MAC opportunity
existingContai
nerId
Id Id of the MAC opportunity (or a standalone product basket) to which the new
subscriptions are added
Return

101
The method returns the id of the task record
Example
csordtelcoa.OSServiceActions.addToChangeRequest(subscriptionIdsList, opportunityId);
salesOrderDecomposition(List{{<Id>}} salesOrderIds)
This method accepts a list of either standalone product basket Ids or opportunity Ids.
It returns an Id of the csordtelcoa__Task__c record. That Id can be used to poll the status of the order
decomposition process.
Parameters
Parameter Type Description
salesOrderId
s
List
{{<Id>}}
List of either opportunity Ids or standalone product basket
Ids
Return
The method returns the Id of the task record
Example
csordtelcoa.OSServiceActions.salesOrderDecomposition(new List{‘ 0061n00000Z7SK3’ });
pollTaskStatus(Id taskId)
This method takes in the Id of the csordtelcoa__Task__c record and checks the status of the task. It returns the
csordtelcoa.StatusResult object. The properties of the returned StatusResult object are as follows:
status: either RUNNING, SUCCESS or ERROR.
errorMessage: If the status is ERROR, the field will be populated with error details
redirectId: if the status is SUCCESS, for the change request task the field will be populated with the Id of the
MAC Opportunity or the standalone basket, for order decomposition with the change request Id and the In-
flight change with the id of the In-flight basket
The remaining members of the StatusResult objects should be ignored.
Parameters
Paramete
r
Typ
e
Description
taskId Id Id of the
task
Return
The method returns the csordtelcoa.StatusResult that contains information on the current status of the change
order creation or order decomposition process
Example

102
csordtelcoa.OSServiceActions.pollTaskStatus(taskId);
createSelectiveInflightChange(List orderProductIds)
The method takes a list of order product Ids and creates a new In-flight change product basket. It returns an Id of
the csordtelcoa__Task__c record. That Id can be used to poll the status of the task.
Parameters
Parameter Type Description
orderProductId
s
List
{{<Id>}}
List of Ids of order product ids that participate in the In-flight
change
Return
The method returns the id of the task record
Example
csordtelcoa.OSServiceActions.createSelectiveInflightChange(orderProductIdList);
addToSelectiveInflightChange(List{{<Id>}} orderProductIds, Id inflightBasketId)
The method takes a list of order product ids and appends all Product Configurations relevant to these order
products to an existing In-flight product basket.
It returns an Id of the csordtelcoa__Task__c record. That Id can be used to poll the status of the task.
Parameters
Parameter Type Description
orderProduct
Ids
List
{{<Id>}}
List of Ids of order product records to include in the In-flight process
inflightBaske
tId
Id Id of the In-flight product basket to which the order product-related product
configurations are added
Return
The method returns the Id of the task record
Example
csordtelcoa.OSServiceActions.addToSelectiveInflightChange(orderProductIdList,
inflightBasketId);
applySelectiveInflightChange(Id selectiveInflightBasketId)
This method accepts an In-flight product basket Id.
It returns an Id of the csordtelcoa__Task__c record. That Id can be used to poll the status of the task.
Parameters

103
Parameter Typ
e
Description
selectiveInflightBasketI
d
Id An In-flight product basket
Id
Return
The method returns the Id of the task record
Example
csordtelcoa.OSServiceActions.applySelectiveInflightChange('a0O1n00000Z7SK3');
Observer Invocation
"After Change Request Cloning Completed", "After Order Generated", "After In-Flight Cloning Completed" and
"After In-Flight Applied" observers are now executed in one or more separate transactions. It is possible to
configure the number of transactions observers are actually executed in. Observers are grouped by their labels. All
observers that have the same label will be executed in a single transaction with a caveat that execution order is
always maintained: If two observers have the same label but there is a third observer with an execution order that
places it in between them, each observer will run in a separate transaction.
NOTE: Execution of "After Revalidation Completed" observers are unchanged - they are executed as
a separate async task.
Example 1
Label Observer Nam
e
Execution order Class
Name
Observable
Group
1
my_observer 10 RefImpl AfterChangeRequestCloningComplete
d
Group
2
my_observer_
2
20 RefImpl2 AfterChangeRequestCloningComplete
d
In this example, each observer will run in a separate transaction, since the observer’s labels are different. (Group 1
<> Group 2) The observer with a lower execution order will run first.
Example 2
Label Observer Nam
e
Execution order Class
Name
Observable
Group
1
my_observer 10 RefImpl AfterChangeRequestCloningComplete
d
Group
1
my_observer_
2
20 RefImpl2 AfterChangeRequestCloningComplete
d
In this example, both observers will run in the same transaction, since the observer’s labels are the same (Group 1
== Group 1).

104
Example 3
Label Observer Nam
e
Execution order Class
Name
Observable
Group
1
my_observer 10 RefImpl AfterChangeRequestCloningComplete
d
Group
2
my_observer_
2
20 RefImpl2 AfterChangeRequestCloningComplete
d
Group
1
my_observer_
3
30 RefImpl2 AfterChangeRequestCloningComplete
d
In this example, an observer with a different label (Group 2) needs to be executed after the first observer
(my_observer) and the third observer (my_observer_3).
Even though both the first and the third observer have the same label (Group 1), they will be executed in separate
transactions because an observer with a different label (Group 2) needs to be executed before the first and after
the third observer.
Troubleshooting
Each request submission to O&S Service, whether change request, In-flight change, or order decomposition is
associated with a single task record. If an error occurs during the request processing, error details will be recorded
in an attachment stored against the Task record. This is the default behaviour.
If more detailed troubleshooting data is required, a custom setting "O&S Service Log Level" in ” Orders &
Subscriptions Options” can be set to "DEBUG".
In this mode, in addition to error details, all incoming and outgoing messages will be stored against the task record.
NOTE: Please note that the size of a single message can be measured in megabytes. It is therefore
not advisable to use the "DEBUG" setting except when really required!
Performance Analysis
To analyze the duration of each change request, the Heroku Log Level can be set to "PERFORMANCE".
In this mode, a JSON file containing the duration of the change request is stored against each task record.
Known Issues and Limitations
Change types where the "Add to Existing Subscription" checkbox is selected is not supported
CloudSense Assets are not supported. O&S Service works only with Salesforce Asset records
Order decomposition strategies other than "One Order per Basket" are not supported
Order decomposition simulation is currently not supported. Order Decomposition Simulation is planned for a
future release
In-Flight change supports only "soft" delete (see chapter "Soft Delete O&S Object Records"). There are no
plans to support hard delete in the In-flight basket
In-Flight Change Delta is missing. In-Flight Change Delta generation is planned for a future release
Orders and Subscriptions Service Data Synchronization

105
1.
2.
3.
4.
Orders and Subscriptions Service Data Synchronization enables uni-directional synchronisation i.e., replication of
Orders and Subscriptions records to the Orders and Subscriptions service database. The purpose of
synchronization is to improve the speed and performance of processing by making these records readily available
to the Orders and Subscriptions Service and other CloudSense Services at the time of processing. By having the
data readily available, the Orders and Subscriptions Service no longer needs to fetch the data from Salesforce and
therefore it improves the processing speed.
Synchronised Entities
These entities are synchronized with the Orders and Subscriptions Service:
Order Request
Order
Order Product
Deliverable
Subscription
Service
Service Line Item
Subscription Line Item
Order Line Item
Deliverable Line Item
Solution
Service Fields MACD Mapping custom setting
Attribute Field Line Item Map custom setting
NOTE: Please note that Assets are not synced. If CloudSense Orders and Subscriptions is used to
manage the Asset lifecycle on a Salesforce org, synchronization cannot be enabled on this org.
Enabling Synchronization
To start data synchronization between a Salesforce org and the Orders and Subscriptions service, follow these
steps:
Install The Module R36 MR1 (or later)
Provision the org to use The Orders and Subscriptions Service
Adjust custom settings
Perform the initial sync
Install the R36 MR1 Release of The Module
R36 MR1 release of The Module (or later) contains all the necessary endpoints and custom settings needed for the
Orders and Subscriptions data sync. Data Sync is not possible with earlier releases of The Module.
Provision the org to use the Orders and Subscriptions Service
If the org was already provisioned to use the Orders and Subscriptions Service (or other CloudSense services) you
can almost skip this step (see note below). If not, please refer the the "Step-by-Step Orders and Subscriptions
Service Setup Guide" in the Orders and Subscriptions Service user guide.
NOTE: Even if the org is fully provisioned, a new "Object Graph Callout Handler" record needs to be
created. See Step-by-Step Orders and Subscriptions Service Setup Guide -> Integration Setup ->
Create the Handler section in the Orders and Subscriptions Service User Guide.

106
1.
2.
3.
4.
Adjust the custom settings
Go to custom settings, find "Orders & Subscriptions Options" and click "Manage".
Click "Edit"
Find the "Sync to Orders and Subscriptions Service" flag and make sure it is checked
Click "Save"
NOTE: This setting should only be set on the "top" (org) level. Modifying the setting on the profile or
user level may result in unpredictable behaviour and should be avoided at all costs.
Perform the initial sync
Orgs can typically contain millions of existing records. The initial sync will ensure these records are synchronized
with the Orders and Subscriptions Service. It enables performant synchronization of large quantities of data that
can be performed in stages over a longer period and is fully customizable.
NOTE: In this release, initial sync involves creating and executing custom code. In future releases, it
will be possible to perform all these steps via a graphical user interface.
Creating Custom Classes to Facilitate the Initial Synchronization
A new batch class for creating initial sync records
Create a new Apex class and name it "SyncInitialBatch". Paste this code into it:
/**
* Populates the csordtelcoa__OS_Synchronization__c SObject with all
the records it receives in the input query
* e.g.: for input query "select id from csord__Order_Request__c",
this bach will create
* one sync entry for each csord__Order_Request__c that the query
returns
*/
public with sharing class SyncInitialBatch implements Database.
Batchable<SObject>, Database.Stateful {
public final String query;
public SyncInitialBatch(String query) {
this.query = query;
}
public Database.QueryLocator start(Database.BatchableContext BC) {
return Database.getQueryLocator(query);
}
public void execute(Database.BatchableContext BC, List<sObject>
scope) {
String correlationId = csam.SecurityUtils.
generateNewCorrelationId();

107
String objectType;
if (scope.size() > 0) {
objectType = String.valueOf(scope[0].getSObjectType());
}
List<csordtelcoa__OS_Synchronization__c> syncItems = new
List<csordtelcoa__OS_Synchronization__c>();
for (SObject s : scope) {
// insert records in the OS-Synchronization table and set
its status to new
csordtelcoa__OS_Synchronization__c item = new
csordtelcoa__OS_Synchronization__c(
csordtelcoa__object_type__c = objectType,
csordtelcoa__reference_id__c = s.id,
csordtelcoa__status__c = 'ready'
);
syncItems.add(item);
}
insert syncItems;
}
public void finish(Database.BatchableContext BC) {
}
}
A new batch class for submitting sync records to the Orders and Subscriptions Service
Create a new Apex class and name it "SyncInitialCalloutToHerokuBatch". Paste this code into the class:
/**
* Pushes all csordtelcoa__OS_Synchronization records to the Orders
and Subscriptions Service sync queue, and sets them to in-sync status
*/
public with sharing class SyncInitialCalloutToHerokuBatch implements
Database.Batchable<SObject>, Database.Stateful, Database.
AllowsCallouts {
public final String query;
private String osSyncHandlerName = 'OS Sync';
private static csam__AsyncMessOptions__c csamAsyncMessOptions =
csam__AsyncMessOptions__c.getInstance();
public SyncInitialCalloutToHerokuBatch(String query) {
this.query = query;
}

108
public Database.QueryLocator start(Database.BatchableContext BC) {
return Database.getQueryLocator(query);
}
public void execute(Database.BatchableContext BC,
List<csordtelcoa__OS_Synchronization__c> scope) {
try {
SyncPayload payload = getRecordsBySyncId(scope, false);
String jsonPayload = JSON.serialize(payload);
sendMessage(osSyncHandlerName, jsonPayload);
for (csordtelcoa__OS_Synchronization__c s : scope) {
s.csordtelcoa__status__c = 'in-sync';
}
} catch (Exception ex) {
for (csordtelcoa__OS_Synchronization__c s : scope) {
s.csordtelcoa__status__c = 'error';
}
}
update scope;
}
public void finish(Database.BatchableContext BC) {
}
public class SyncPayload {
public Map<Id, SObject> recordBySyncId = new Map<Id,
SObject>();
public Boolean hasMore = false;
}
/**
* Returns a map of records (real records - services,
subscriptions, etc.) that need to be synced keyed by the sync record
id
*/
private SyncPayload getRecordsBySyncId
(List<csordtelcoa__OS_Synchronization__c> syncRecords, Boolean
hasMore) {
Map<Id, SObject> recordBySyncId = new Map<Id, SObject>();
Map<String, List<csordtelcoa__OS_Synchronization__c>>
syncRecordsByType = getSyncRecordsGroupedByObjectType(
syncRecords
);
List<SObject> recordsToSync = new List<SObject>();
Map<string, string> sObjFieldsByName = getFieldsForSobjects
(syncRecordsByType.keySet());
for (String key : syncRecordsByType.keySet()) {
Set<Id> recordIds = new Set<Id>();

109
for (csordtelcoa__OS_Synchronization__c syncRecord :
syncRecordsByType.get(key)) {
recordIds.add(syncRecord.
csordtelcoa__reference_id__c);
}
recordsToSync.addAll(
Database.query(
String.format(
'select {0} from {1} where id IN :recordIds
ALL ROWS',
new List<string>{ sObjFieldsByName.get(key),
key }
)
)
);
Map<Id, SObject> recordsToSyncById = new Map<Id,
SObject>();
for (SObject record : recordsToSync) {
recordsToSyncById.put(record.id, record);
}
for (csordtelcoa__OS_Synchronization__c sync :
syncRecords) {
SObject record = recordsToSyncById.get(sync.
csordtelcoa__reference_id__c);
recordBySyncId.put(sync.id, record);
}
}
SyncPayload payload = new SyncPayload();
payload.recordBySyncId = recordBySyncId;
payload.hasMore = hasMore;
return payload;
}
private Map<String, List<csordtelcoa__OS_Synchronization__c>>
getSyncRecordsGroupedByObjectType(
List<csordtelcoa__OS_Synchronization__c> syncRecords
) {
Map<String, List<csordtelcoa__OS_Synchronization__c>>
recordsByType = new Map<String,
List<csordtelcoa__OS_Synchronization__c>>();
for (csordtelcoa__OS_Synchronization__c record : syncRecords)
{
if (!String.isBlank(record.csordtelcoa__object_type__c)) {
if (!recordsByType.containsKey(record.
csordtelcoa__object_type__c)) {
recordsByType.put(
record.csordtelcoa__object_type__c,

110
new List<csordtelcoa__OS_Synchronization__c>()
);
}
recordsByType.get(record.csordtelcoa__object_type__c).
add(record);
}
}
return recordsByType;
}
private Map<string, string> getFieldsForSobjects(Set<String>
sObjectNames) {
Map<string, string> sObjFieldsByName = new Map<string,
string>();
DescribeSObjectResult[] describeResults = Schema.
describeSObjects(new List<String>(sObjectNames));
for (Integer i = 0; i < describeResults.size(); i++) {
DescribeSObjectResult desObj = describeResults[i];
String objectName = desObj.getName();
List<String> fields = new List<String>(desObj.fields.
getMap().keySet());
sObjFieldsByName.put(objectName, String.join(fields,
','));
}
return sObjFieldsByName;
}
private void sendMessage(String ogCalloutHandlerName, string
jsonPayload) {
csam__ObjectGraph_Callout_Handler__c handler = [
SELECT id, name, csam__method__c,
csam__integration_endpoint_name__c, csam__url_path__c
FROM csam__ObjectGraph_Callout_Handler__c
WHERE name = :ogCalloutHandlerName //'OS Sync'
];
csam__Integration_Endpoint__c endpoint = [
SELECT id, name, csam__callout_host__c
FROM csam__Integration_Endpoint__c
WHERE name = :handler.csam__integration_endpoint_name__c
];
String url_host = endpoint.csam__callout_host__c;
String url_path = handler.csam__url_path__c;
String content_type = 'application/json; charset=utf-8';
String http_method = handler.csam__method__c;

111
String correlationId = csam.SecurityUtils.
generateNewCorrelationId();
HttpResponse response = submit(
url_host,
url_path,
content_type,
http_method,
new Map<string, string>(),
jsonPayload,
correlationId
);
Integer statusCode = response.getStatusCode();
if (statusCode >= 300) {
throw new SyncException(
'Error while submitting sync data to Heroku. Error
code: ' + response.getStatusCode()
);
}
}
private System.HttpResponse submit(
String url_host,
String url_file,
String content_type,
String http_method,
Map<string, string> headerParams,
String json_payload,
String correlationId
) {
URL url = new URL('https', url_host, url_file);
HttpRequest req = new HttpRequest();
Http http = new Http();
Blob body = Blob.valueOf(json_payload);
req.setTimeout(30000);
req.setEndpoint(url.toExternalForm());
req.setHeader('Content-Type', content_type);
req.setMethod(http_method);
req.setBodyAsBlob(body);
req.setCompressed(true);
// if a certificate is available, use it. Otherwise, default
to the security store entry!
String signature;
if (String.isNotBlank(csam__AsyncMessOptions.
csam__callout_certificate_name__c)) {
signature = csam.SecurityUtils.

112
generateCalloutSignatureWithCertificate(
body,
csam__AsyncMessOptions.
csam__callout_certificate_name__c
);
} else {
signature = csam.SecurityUtils.generateCalloutSignature
(body);
}
req.setHeader('CS-Signature', signature);
req.setHeader('CS-Certificate', UserInfo.getOrganizationId().
substring(0, 15));
req.setHeader('CS-Correlation-Id', correlationId);
// put correlation id as Heroku request id, Heroku router
will use the value and log it
req.setHeader('X-Request-Id', correlationId);
for (string key : headerParams.keySet()) {
req.setHeader(key, headerParams.get(key));
}
return http.send(req);
}
public class SyncException extends Exception {
}
}
Create Sync Records
Now utilize the newly created "SyncInitialBatch" class to create sync records. Copy this code into the Developer
Console and execute it:
/**
* Step 1:
* Populate the OS-data-sync table with all the records that need to
be synced to Heroku
*/
String query = 'SELECT id FROM csord__Order_Request__c';
SyncInitialBatch batch = new SyncInitialBatch(query);
Database.executeBatch(batch, 1000);
String query2 = 'SELECT id FROM csord__Order__c';
SyncInitialBatch batch2 = new SyncInitialBatch(query2);
Database.executeBatch(batch2, 1000);
String query3 = 'SELECT id FROM csord__Order_Line_Item__c';
SyncInitialBatch batch3 = new SyncInitialBatch(query3);

113
Database.executeBatch(batch3, 1000);
String query4 = 'SELECT id FROM csord__Order_Product__c';
SyncInitialBatch batch4 = new SyncInitialBatch(query4);
Database.executeBatch(batch4, 1000);
String query5 = 'SELECT id FROM csord__Solution__c';
SyncInitialBatch batch5 = new SyncInitialBatch(query5);
Database.executeBatch(batch5, 1000);
String query6 = 'SELECT id FROM csord__Subscription__c';
SyncInitialBatch batch6 = new SyncInitialBatch(query6);
Database.executeBatch(batch6, 1000);
String query7 = 'SELECT id FROM csord__Subscription_Line_Item__c';
SyncInitialBatch batch7 = new SyncInitialBatch(query7);
Database.executeBatch(batch7, 1000);
String query8 = 'SELECT id FROM csord__Service__c';
SyncInitialBatch batch8 = new SyncInitialBatch(query8);
Database.executeBatch(batch8, 1000);
String query9 = 'SELECT id FROM csord__Service_Line_Item__c';
SyncInitialBatch batch9 = new SyncInitialBatch(query9);
Database.executeBatch(batch9, 1000);
String query10 = 'SELECT id FROM csord__Deliverable__c';
SyncInitialBatch batch10 = new SyncInitialBatch(query10);
Database.executeBatch(batch10, 1000);
String query11 = 'SELECT id FROM csord__Deliverable_Line_Item__c';
SyncInitialBatch batch11 = new SyncInitialBatch(query11);
Database.executeBatch(batch11, 1000);
Map<String, csordtelcoa__Attribute_Field_Service_Line_Item_Map__c>
attFieldToSvcMappings =
csordtelcoa__Attribute_Field_Service_Line_Item_Map__c.getAll();
List<csordtelcoa__OS_Synchronization__c> syncItems = new
List<csordtelcoa__OS_Synchronization__c>();
for (SObject s : attFieldToSvcMappings.values()) {
// insert records in the OS-Synchronization table and set its
status to new
csordtelcoa__OS_Synchronization__c item = new
csordtelcoa__OS_Synchronization__c(
csordtelcoa__object_type__c =
'csordtelcoa__Attribute_Field_Service_Line_Item_Map__c',
csordtelcoa__reference_id__c = s.id,
csordtelcoa__status__c = 'ready'
);
syncItems.add(item);
}
insert syncItems;

114
Map<String, csordtelcoa__Service_Fields_MACD_Mapping__c> macdMappings
= csordtelcoa__Service_Fields_MACD_Mapping__c.getAll();
List<csordtelcoa__OS_Synchronization__c> syncItems2 = new
List<csordtelcoa__OS_Synchronization__c>();
for (SObject s : macdMappings.values()) {
// insert records in the OS-Synchronization table and set its
status to new
csordtelcoa__OS_Synchronization__c item = new
csordtelcoa__OS_Synchronization__c(
csordtelcoa__object_type__c =
'csordtelcoa__Service_Fields_MACD_Mapping__c',
csordtelcoa__reference_id__c = s.id,
csordtelcoa__status__c = 'ready'
);
syncItems2.add(item);
}
insert syncItems2;
When this code is executed, a set of batch jobs will be scheduled to run. After they are finished, a sync record will
be created in the Orders and Subscriptions Synchronization table for every existing record on the org.
NOTE: If there is a fear that too many records will be created, a multi-stage initial sync can be set up
by either modifying the queries in the script, executing only one or a few batches at once, or a
combination of both.
Submit Records to the Orders and Subscriptions Service
First, ensure all batch processes initiated in the previous step have been completed successfully. Then, paste this
code to the Developer Console and execute it:
/**
* Step 2 (final step):
* Push all records in the OS-data-sync to the Orders and
Subscriptions Service using callouts. As the sync progresses, the
Orders and Subscriptions service will do the rest
*/
String query = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Order_Request__c\'';
SyncInitialCalloutToHerokuBatch batch = new
SyncInitialCalloutToHerokuBatch(query);
Database.executeBatch(batch, 1000);
String query2 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Order__c\'';

115
SyncInitialCalloutToHerokuBatch batch2 = new
SyncInitialCalloutToHerokuBatch(query2);
Database.executeBatch(batch2, 1000);
String query3 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Order_Line_Item__c\'';
SyncInitialCalloutToHerokuBatch batch3 = new
SyncInitialCalloutToHerokuBatch(query3);
Database.executeBatch(batch3, 1000);
String query4 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Order_Product__c\'';
SyncInitialCalloutToHerokuBatch batch4 = new
SyncInitialCalloutToHerokuBatch(query4);
Database.executeBatch(batch4, 1000);
String query5 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Solution__c\'';
SyncInitialCalloutToHerokuBatch batch5 = new
SyncInitialCalloutToHerokuBatch(query5);
Database.executeBatch(batch5, 1000);
String query6 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Subscription__c\'';
SyncInitialCalloutToHerokuBatch batch6 = new
SyncInitialCalloutToHerokuBatch(query6);
Database.executeBatch(batch6, 1000);
String query7 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Subscription_Line_Item__c\'';
SyncInitialCalloutToHerokuBatch batch7 = new
SyncInitialCalloutToHerokuBatch(query7);
Database.executeBatch(batch7, 1000);
String query8 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Service__c\'';
SyncInitialCalloutToHerokuBatch batch8 = new
SyncInitialCalloutToHerokuBatch(query8);
Database.executeBatch(batch8, 1000);

116
String query9 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Service_Line_Item__c\'';
SyncInitialCalloutToHerokuBatch batch9 = new
SyncInitialCalloutToHerokuBatch(query9);
Database.executeBatch(batch9, 1000);
String query10 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Deliverable__c\'';
SyncInitialCalloutToHerokuBatch batch10 = new
SyncInitialCalloutToHerokuBatch(query10);
Database.executeBatch(batch10, 1000);
String query11 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csord__Deliverable_Line_Item__c\'';
SyncInitialCalloutToHerokuBatch batch11 = new
SyncInitialCalloutToHerokuBatch(query11);
Database.executeBatch(batch11, 1000);
String query12 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csordtelcoa__Attribute_Field_Service_Line_Item_Map__c\'';
SyncInitialCalloutToHerokuBatch batch12 = new
SyncInitialCalloutToHerokuBatch(query12);
Database.executeBatch(batch12, 1000);
String query13 = 'SELECT id, csordtelcoa__object_type__c,
csordtelcoa__reference_id__c, csordtelcoa__status__c FROM
csordtelcoa__OS_Synchronization__c WHERE csordtelcoa__object_type__c
= \'csordtelcoa__Service_Fields_MACD_Mapping__c\'';
SyncInitialCalloutToHerokuBatch batch13 = new
SyncInitialCalloutToHerokuBatch(query13);
Database.executeBatch(batch13, 1000);
When executed, the code above will create a series of Apex batch jobs that will select records in the Orders and
Subscriptions Synchronization table and submit them to Heroku. As records are processed by the Orders and
Subscriptions Service, successfully synced records will be removed from the table. When the process is complete,
the Orders and Subscriptions Synchronization table will be empty and only newly created, modified, or deleted
records will be added to the table by The Module.
Syncing large amounts of Data

117
If a large number of records (approximately more than 10 000 records) is changed at once, it may take the sync
process several minutes to catch up. This time grows linearly based on the number of changed records. Using
Orders and Subscriptions Service to perform actions on those records before they are synced may yield incorrect
results.
To facilitate faster sync in these special circumstances, one can use the "SyncInitialCalloutToHerokuBatch" class
as described in the last step of the "Perform the Initial Sync" chapter.
NOTE: In a future release, The Module will actively check whether there is a pending sync when
performing Orders and Subscriptions Service operations, and will expose separate API methods to
enable third-party code to do the same.
Checking if Any Records Await Sync
In a future release, The Module methods will perform these checks OOTB. The Module will also provide API
methods to enable third parties to perform these checks in the custom code. For now, a SOQL query can be
initiated to check whether any affected records are not synced.
Here is a sample query that will list the type, status, and number of records that await sync:
select csordtelcoa__object_type__c, csordtelcoa__status__c, count(id)
from csordtelcoa__OS_Synchronization__c
group by csordtelcoa__object_type__c, csordtelcoa__status__c
Here is another example that will check whether a subscription record with id "a0C1n00001WLcb1AAC" is
awaiting sync:
select id
from csordtelcoa__OS_Synchronization__c
where csordtelcoa__object_type__c = 'csord__Subscription__c' and
csordtelcoa__reference_id__c = 'a0C1n00001WLcb1AAC'
(Please take care to use the 18-character form of the record id). The same query can be modified to check for a
random-order product record.
Final Notes
Synchronization Delay and Risks
The delay between records being modified and records being synced carries a risk that the Orders and
Subscriptions Service will operate on stale data. While in most cases this delay is measured in seconds, this still
carries a risk. To mitigate the risk, implementation needs to query the csordtelcoa__OS_Synchronization__c
table directly before performing operations to ensure no records on which the operation is initiated are pending
sync.
Assets

118
As stated previously, Asset records are not synced. Any orgs that use the CloudSense Orders and Subscriptions to
handle Assets cannot use the Orders and Subscriptions Data Sync. This limitation is by design.
Overview of the Sync Process
An administrator can review the Sync process only by using the standard SalesForce UI to view the O&S
Synchronization SObject or by writing SOQL queries.
Custom Settings
Order & Subscriptions Options
Name Description
Basket Linked To
Opportunity
If set to true, the system will enforce a link between the Product Basket and Opportunity
Batch Size The number of Product Configurations processed in a single batch of a single order
generation job (if batch mode is used)
Create Mac Baskets A flag to determine if "Change" baskets will be generated to manage the change order
process
Create Mac Baskets
Button Label
The label of the button which, when clicked, will generate a change basket to initiate the
change order process
Create Mac
Opportunities
A flag to determine if "Change" Opportunities will be generated to manage the change
order process
Create Mac
Opportunities
Button Label
The label of the button which, when clicked, will generate a change Opportunity to
initiate the change order process
Disable Observers A flag to disable all observers in The Module
Disable Triggers A flag to disable all triggers in The Module
Enforce
Synchronisation
A flag to ensure that only a synchronised Product Basket will generate orders and the
respective order details
Generate Delta On
Change
Set to true to generate the delta between a Subscription and its replacement
Generate Orders
From Basket
A flag to indicate that order and order detail generation will be based on a Product
Basket from the CS CPQ
Generate Orders
From Bundle
This flag is obsolete
Initial Mac
Opportunity Stage
The initial stage for the change Opportunity
MACD Opportunity
Record Types

119
Comma separated list of record types that can be used in a MACD process. If empty, all
record types are used. Valid only if the 'Use MACD Opportunity Record Types' setting is
set.
Order Generation
Strategy
Determines the order decomposition scenario. Valid values of Order Generation
Strategy: 1.) 'One Order per Basket' 2.) 'One Order per Root Product Configuration' 3.)
'Basket Order + One Order Per Root Product Configuration' The default value is 'One
Order per Basket'.
If an invalid value is
set, an exception
will occurred during
order
decomposition
process.
Module Name Module name. Defaulted to "CS Order Implementation Module Telco A"
Module Version
Number
Module version number. Defaulted to "1.0"
Opportunity Stages
creating orders
A CSV list listing Opportunity stages which, if the Opportunity is set to any of them, The
Module will initiate the generation of orders and order details on. When used in the
context of a Product Basket, this becomes a CSV list of basket statuses which, if the
basket is set to any of them, The Module will initiate the generation of orders and order
details on.
Order Initial State Initial status of an order
Replacement
Subscription
Delivered State
A field to configure the state which indicates that a Subscription is replacing an already
"Live" Subscription. This state will be monitored and it will trigger the closing of the
replaced Subscription. If the value is not entered, it is defaulted to "Delivered"
Cloned Product
Configuration
Defines if the Product Configurations should be revalidated as soon as they are cloned
Service Final States Comma separated list of statuses. Once a Service reaches one of these statuses, the
system will not change it as it is listed as a final state
Service Initial State Initial status of a Service
Service number
Prefix
A prefix used for the auto-generated Service number. Defaults to “SVC-“
Statuses Not
Allowing Change
A CSV list of statuses which, if a Subscription is set to any of them, then change order
processes on that Subscription cannot be initiated
Statuses Not
Allowing In Flight
Change
A CSV list of statuses which, if a Service is set to any of them, signifies that in flight
changes cannot be initiated
Subscription
Appending Not
Allowed
A comma separated list of Opportunity stages where appending of additional
Subscriptions to an Opportunity is not possible. If left empty, it’s disregarded.

120
Subscription Closed
Replaced State
A field to configure the state that a Subscription is to be set to when its replacement
Subscription reaches the state indicated by the "Replacement Subscription Delivered
State" field above. If not entered, the value is defaulted to "Closed Replaced"
Subscription Initial
State
Initial status of a Subscription
Subscription
Number Prefix
A prefix used for the auto-generated Subscription number. Defaults to “SN-“
Use Batch Mode Set this flag to true to ensure that both order generation and MAC Opportunity creation
are done in batch mode. This option should be used when processing a large number of
Product Configurations within a Product Basket
Use Opportunity
Record Types
Check this field to enable record type selection when creating a new Opportunity
Initiate order
generation
manually
If selected, order generation will not be triggered automatically, no matter what other
settings say – it must be manually invoked using the API method
Inflight Batch Size The number of Product Configurations that is processed in a single batch of a single
apply inflight change job (if batch mode is used)
Deliverable Initial
State
Initial status of a Deliverable
Deliverable Number
Prefix
A prefix used for the auto-generated Deliverable number. Defaults to “DLV-“
Order Product
Initial State
Initial status of an Order Product
Generate Inflight
Change Delta
Set to true to generate the delta between the original order and the same order after the
in-flight change was applied
O&S Service Log
Level
Only relevant if using O&S Service. Level of debugging information stored against each
task record. Entries: - ERROR: only errors will be recorded - PERFORMANCE: error and
performance data is stored - DEBUG: all available trace information, including serialized
outgoing and incoming message is stored
O&S Service Chunk
Size
Only relevant if using O&S Service. Defines the max number of records inserted by a
single callback transaction
Graceful Batch
Error Handling
Turn on advanced error handling of batch order decomposition errors
Quantity Batch Size The number of quantity units processed in a single batch of a single quantity order
generation job (if batch mode is used)
O&S Service
Parallel
Transactions
Defines a maximum number of parallel transactions for inserting O&S records
Sync to O&S
Service
Push all changes to O&S records to the O&S Service

121
Change Types
Name Description
Name Name of the change type
Add To
Existing
Subscription
A flag to indicate that this change type will initiate a process whereby a new Service will be
added to the Subscription where the change is initiated
Auto Create
Basket
A flag to indicate that this change type will initiate a process whereby a new basket
containing a copy of the relevant Product Configurations representing the Services
undergoing change is created
Invoke
Process
If this flag is on, this change type will invoke a CloudSense Orchestrator process
Process To
Invoke
The process template name to invoke
Request Date Request a date to be collected (Only available if "Invoke Process" is true)
Requested
Date Label
The label to use for the Date field being requested
Subscription
Date Field API
Name
The API name of the date field on the Subscription object to map the requested date to
Allow Multiple
Subscriptions
If the flag is on, the change type can be used for multiple Subscriptions MAC processes
Sort Order Defines the sort order by which change type options are listed in related select lists
Attribute Field Service Line Item Map
Field Name Description
Name The Attribute field name (case sensitive)
Line Item Field API
Name
The API of the Service Line Item field to be mapped to
Line Item Field Type Data type of the line item field to which attribute field value is mapped
to
Service Fields MACD Mapping
Field Name Description
Name The description of mapping

122
Service Field Name The API Name of the Service field whose value is being transferred to the new
Service
Product Definition Name The name of the Product Definition the Service is related to
Product Definition
Attribute Name
The name of the Product Definition Attribute to which the Service field is
mapped
Ignore Empty If checked, the Service field whose value is empty (or null) will not be mapped
back to the Attribute
Known Issues
Is
s
u
e
N
u
m
b
e
r
Description Workaround Target Fix
Release
1 If a custom field is added to a Service object that has the same API
name as the packaged field, the output mapping from the Product
Configuration Attribute to the custom field will not work. For example:
adding field Service_Number__c where
csordtelcoa__Service_Number__c exists)
Ensure custom
fields API
names differ
from the
packaged
fields.
N/A
2 Service to Product Configuration mappings defined in "Service Fields
MACD Mapping" won’t work if the field "Is Contextualized" introduced
to Product Definition is not checked. Build 1.78 of Telecoms Module
introduced the field but initially left it blank
Set Is
Contextualized
field to "true"
for all affected
Product
Definitions
Fixed in v1.84
(If v1.78 was
installed, the
field must be
updated
manually)
3 If several consecutive commercially impacting in-flight changes are
performed on a package-based order (if constituents are removed from
the package in one change iteration and re-added in the next), the in-
flight change basket will not be populated correctly and manual
correction will be required
Post-
processing of
the in-flight
basket is
required in the
observer
Appendix
Observer Events
This is a list of currently supported Observer Events. More details on a specific event can be found in the relevant
section of the User Guide.

123
AfterInflightApplied
AfterInflightCloningCompleted
AfterChangeRequestCloningCompleted
AfterChangeRequestRevalidationCompleted
AfterOrderGenerated
