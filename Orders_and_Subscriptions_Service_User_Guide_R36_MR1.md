# Orders and Subscriptions Service User Guide R36 MR1

# Orders and Subscriptions Service - User Guide R36 Maintenance Release 1 R36 MR1

User Guide R36 Maintenance Release 1 R36 MR1

-   June 2023

+------------+---------------------------------------+-----------------+
| ** **      | **File**                              | **Modified**    |
+============+=======================================+=================+
| Labels     | PDF File [CloudSense Orders and       | Aug 15, 2023 by |
|            | Subscriptions Service R36 MR1 User    | [Jan            |
| -   No     | Guide.pdf](file:/                     | Hinkelman](f    |
|     labels | ///wiki/download/attachments/33838539 | ile:////wiki/pe |
|            | 55/CloudSense%2520Orders%2520and%2520 | ople/6315952e97 |
| -          | Subscriptions%2520Service%2520R36%252 | 94410874c6b6fb) |
|            | 0MR1%2520User%2520Guide.pdf%3fapi=v2) |                 |
| Preview    |                                       |                 |
| [V         |                                       |                 |
| iew](file: |                                       |                 |
| ////wiki/d |                                       |                 |
| ownload/at |                                       |                 |
| tachments/ |                                       |                 |
| 3383853955 |                                       |                 |
| /CloudSens |                                       |                 |
| e+Orders+a |                                       |                 |
| nd+Subscri |                                       |                 |
| ptions+Ser |                                       |                 |
| vice+R36+M |                                       |                 |
| R1+User+Gu |                                       |                 |
| ide.pdf%3f |                                       |                 |
| version=1) |                                       |                 |
+------------+---------------------------------------+-----------------+

# Contents

# Overview

The Orders and Subscriptions Service package describes:

-   How to configure a Salesforce org for communication with the Orders
    and Subscriptions Service

-   The distinctions between Orders and Subscriptions Service and the
    default Force.com implementation

**NOTE**: Details on the rules that govern the change request process,
order decomposition process, and instructions on how to use the Orders
and Subscriptions Service with the Telecoms Module can be found in the
Telecoms Module User Guide.

# Setup

## User Account Creation

The Orders and Subscriptions Service connects to Salesforce to fetch and
store various data. Additionally, each account that uses the Orders and
Subscriptions Service must be authorized to do so.

## Account OAuth Authorization

To use the newly created user account to access the SFDC org, the Orders
and Subscriptions Service requires Authorization via OAuth. In order to
enable this, use the URLs specified in the subsections below.

**NOTE**: The URLs reference login.salesforce.com. If you are on a
sandbox org, please change the URL domain segment from
login.salesforce.com to test.salesforce.com.

Unless you switch to a browser without any SFDC meetings, as the
appropriate user account needs to be authorized, it is strongly advised
that you start this job in a new browser or log out of any active SFDC
sessions. In order to grant access, SFDC will ask you to log in as the
appropriate user before allowing you to perform the URL. As in the case
below, the account you want to authorize against will be clearly visible
on the screen when the authorization window loads.

**WARNING**: If you are already logged into SFDC, you will be taken
directly to the Allow Access Authorization page, which will most likely
be for the account you last used.

After granting the application authorization, log out of Salesforce at
login.salesforce.com (or test.salesforce.com) so you can sign in again.

![](media/image1.png)

### CloudSense Orders and Subscriptions Service

The Orders and Subscriptions Service for dev/sandbox/prod (client) has a
singular URL:

[Click for
link](https://login.salesforce.com/services/oauth2/authorize?client_id=3MVG9fTLmJ60pJ5IfjvT6MUmPsZQVgT5LRcoktmlalxhskkLn.pLsm_PFJK4HFBxIltgVako8SnkW4sL1UYkn&redirect_uri=https://www.cloudsense.com/cloudsense-os-success&response_type=code)

## Integration Setup

The following section explains how to configure the Orders and
Subscriptions Service endpoints in the SFDC org.

### Configuration of Orders and Subscriptions Service Endpoints

Orders and Subscriptions Service endpoints must be configured in two
different setting pages:

-   Custom Settings

-   Remote Site Settings

The default URL is: messaging-api-eu.cloudsense.com

**Important**: If your SFDC org is US or North America based, use
messaging-api-us.cloudsense.com instead.

Apply the changes to the following settings:

#### Custom Settings

1.  Navigate to Setup -\> Custom Settings

2.  Click \"Manage\" next to \"Integration Endpoint\" or create a new
    record

3.  Click the \"Edit\" button next to \"OSIntegration\"

4.  In the \"Callout Host\" field, enter the endpoint you were provided
    by CloudSense. Additionally, enter the URL without https. Here is an
    example: messaging-api-eu.cloudsense.com

![](media/image2.png)

#### Remote Site Setting

1.  Navigate to Setup -\> Security Controls -\> Remote Site Settings

2.  Click the \"Edit\" button next to \"OSIntegration\" or create a new
    record

3.  In the \"Remote Site URL\" field enter the endpoint you were
    provided by CloudSense.

The URL must be entered with https. Here is an example:
<https://messaging-api-eu.cloudsense.com>

![](media/image3.png)

### Create the Handler

Four new \"Object Graph Callout Handler\" records need to be created.

**NOTE**: Records are not created automatically during the first
installation, so the Admin must do so manually.

The following SOQL retrieves the records:

select id, name from csam\_\_ObjectGraph_Callout_Handler\_\_c

The query can be executed in the Developer Console, or the SOQL
Workbench.

If the records are missing, the following script needs to be executed in
the Developer Console (Debug -\> Open Execute Anonymous Window):

csam\_\_ObjectGraph_Callout_Handler\_\_c ogh = new
csam\_\_ObjectGraph_Callout_Handler\_\_c(

name = \'OS Change Request\',

csam\_\_method\_\_c = \'POST\',

csam\_\_integration_endpoint_name\_\_c = \'OSIntegration\',

csam\_\_url_path\_\_c = \'/services/os/change-request\',

csam\_\_StartPoint_Type_Name\_\_c = \'csord\_\_Subscription\_\_c\'

);

insert ogh;

csam\_\_ObjectGraph_Callout_Handler\_\_c ogh2 = new
csam\_\_ObjectGraph_Callout_Handler\_\_c(

name = \'OS Order Decomposition\',

csam\_\_method\_\_c = \'POST\',

csam\_\_integration_endpoint_name\_\_c = \'OSIntegration\',

csam\_\_url_path\_\_c = \'/services/os/order-decomposition\',

csam\_\_StartPoint_Type_Name\_\_c = \'cscfga\_\_Product_Basket\_\_c\'

);

insert ogh2;

csam\_\_ObjectGraph_Callout_Handler\_\_c ogh3 = new
csam\_\_ObjectGraph_Callout_Handler\_\_c(

name = \'OS In-Flight Create\',

csam\_\_method\_\_c = \'POST\',

csam\_\_integration_endpoint_name\_\_c = \'OSIntegration\',

csam\_\_url_path\_\_c = \'/services/os/in-flight-create\',

csam\_\_startPoint_type_name\_\_c = \'csord\_\_Order_Product\_\_c\'

);

insert ogh3;

csam\_\_ObjectGraph_Callout_Handler\_\_c ogh4 = new
csam\_\_ObjectGraph_Callout_Handler\_\_c(

name = \'OS In-Flight Apply\',

csam\_\_method\_\_c = \'POST\',

csam\_\_integration_endpoint_name\_\_c = \'OSIntegration\',

csam\_\_url_path\_\_c = \'/services/os/in-flight-apply\',

csam\_\_startPoint_type_name\_\_c = \'cscfga\_\_Product_Basket\_\_c\'

);

insert ogh4;

csam\_\_ObjectGraph_Callout_Handler\_\_c ogh5 = new
csam\_\_ObjectGraph_Callout_Handler\_\_c(

name = \'OS Sync\',

csam\_\_method\_\_c = \'POST\',

csam\_\_integration_endpoint_name\_\_c = \'OSIntegration\',

csam\_\_url_path\_\_c = \'/services/os/data-sync\',

csam\_\_startPoint_type_name\_\_c = \'csord\_\_Order_Request\_\_c\'

);

insert ogh5;

System.debug(ogh.Id);

System.debug(ogh2.Id);

System.debug(ogh3.Id);

System.debug(ogh4.Id);

System.debug(ogh5.Id);

Please note that the value of Integration Endpoint Name must match the
name of a custom setting entry inserted in step **Configuration of
Orders and Subscriptions Service Endpoints -\> Custom Settings**.

## Security Setup

To comply with security standards, every request sent from the Client to
the Orders and Subscriptions Service must be signed with a private key.
The private key is stored in the CloudSense Messaging Security Keystore.
Additionally, a self-signed certificate can be generated or imported
into the Salesforce key store using the Salesforce Certificate and Key
Management.

If a certificate in Salesforce key store is used, the certificate's
label must be entered in the CloudSense Asynchronous Messaging Options
custom setting under the \"Callout Certificate Name\". The following
three chapters describe all three variations.

### Populating the CloudSense Messaging Security Keystore

The csam_Security_Keystore\_\_c object serves as a key store for keys
needed by SFDC components for connection with Heroku's Orders and
Subscriptions Service.

#### Ensure that a CloudSense Messaging Security KeyStore record exists

The following SOQL determines whether a CloudSense Messaging Security
Key Store exists.

**NOTE**: Records are not created automatically during the first
installation, so the Admin must do so manually.

select id, name from csam\_\_Security_Keystore\_\_c

(The query may be executed in the Developer Console, or the SOQL
Workbench)

If no record exists, the following script needs to be executed in in the
Developer Console (Debug -\> Open Execute Anonymous Window):

csam\_\_Security_Keystore\_\_c k = new csam\_\_Security_Keystore\_\_c(

name = UserInfo.getOrganizationId().substring(0, 15)

);

insert k;

System.debug(k.Id);

Make a note of the new record's Id. The private/public key pair to
secure communications between SFDC and the Orders and Subscriptions
Service Integration layer can now be created.

#### Create the Keys for Secure Communication between SFDC and Orders and Subscriptions Service

A private/public key pair must be created in order to accomplish this.
The *openssl* CLI utility can be used from the terminal window/command
line to generate a pair of RSA 1024 keys. In the current folder, the
utility generates two files containing RSA keys.

Private key generation:

openssl genrsa -out private_key.pem 1024

Public key generation (using the previously generated private key):

openssl rsa -pubout -in private_key.pem -out public_key.pem

The private key needs to be added into the csam_Security_Keystore\_\_c
record you created above.

Navigate to the View page for the record. If your Salesforce instance is
cs81 and your newly created KeyStore Id is \"bca87654321\" then the URL
for the view page will be: <https://cs81.salesforce.com/bca87654321>

This is what the screen should look like:

![](media/image4.png)

Click the \"Edit\" button and enter the private key you generated in the
\"Callout Private Key\" field.

**NOTE**: The key must be added without the first and last lines i.e.

\-\-\-\--BEGIN RSA PRIVATE KEY\-\-\-\--

And

\-\-\-\--END RSA PRIVATE KEY\-\-\-\--

Example:

MIICXQIBAAKBgQDUB9DKrVauKCLVbE3/J3sR8QvgUaG1MFKo8IFIgAaC3OabCKwX7RCsU4+ih3SV+a+TUqcBDl+Zi+I0Mj1Qnhc5PKDmBVc6KVjw70+p+JAYrrKiXXJo82mm/4Idl76sJxxQAHfSqxOKIVG6/nGw8HRisWcSTI+WwCOXLlAoLqaCiwIDAQABAoGBAL8ceE5mpM1/Mb6Ky1ajgGNwkBLVoVrOPoM1nGH7u2Kyt0ygKXW7YR7ihoGpdCVGE8JHam4iRXsBwZbofamvhR+W5x+54rs0FCJi7crxCzSdgTJMEsFQ4bQPKmsaMx7JXTK6PLwb9bWXqfQzmGYeYpRI5DyP7xWwtLcu/FzVWQuxAkEA72GbpPoWnA9Z4q9FKiMcfdWX6OeH64IEhlNz6ZGQ4C5eCxYOHlXy2g3oSZDHPVnCGkyHxj0vM1jZIESncllT6QJBAOLAHiMknhO3E4p2BwUeAykr/FE8LRXzUrYAE/aeVcAgsFfoeiPqjAsrqJfL36nevG7DQLK+mlwm/uyK4/MjHlMCQGafsdpIXOkKq75C5aPq6YwIxddTazHLy6TKoibAARwaxLZ7/hGDR1m0HKFtL/1dPZmItayHDnU04eCzjhW3tgECQAKRNkYjlf6XJgt9RpsSOervao3o5oHHHXqeCZvTMxlXxWdZZHifoTJHLkN5tXCQ6wU+BK+BZPICJwS6ldYc4a0CQQCm2cnpVPgG2dsr4tOQLVSvYCdyQNWCD2yJmTStX14umxGcVFMpKPyWitNnk/pADIho4yhQ9kbEkgHSVaUYjZV9

This is what needs to be inserted from the openssl command into the
private key field.

**NOTE**: Do not enter the number shown above because it is only an
example of the format. Use the data from the private_key.pem file
instead.

Click the \"Save\" button.

The end result should look like this:

![](media/image5.png)

### Generating a self-signed certificate using the Salesforce Certificate and Key Management

This is a very easy way to generate RSA key pairs. The validity of key
pairs generated in this way, however, is restricted to one year
(2048-bit key length) or two years. (4096-bit key length). If this
approach is chosen for production use, make sure to schedule a key
update at a suitable time. The Certificate used for signing requests
with the RSA method can be created and stored in Salesforce if the
Client sending requests to Orders and Subscriptions Service is accessing
it through a Salesforce instance.

In Salesforce Setup, open \"Security Controls\" and click on the
\"Certificate and Key Management\" menu entry. In the Certificates
related list, click the \"Create Self-Signed Certificate\" button. Enter
values in Label and Unique Name and click Save. The provided Name of the
Certificate should be used as a parameter when generating RSA request
headers.

![](media/image6.png)

Following the creation of the certificate, a public key should be
extracted because it is required during the registration procedure. Save
the certificate to your device by clicking \"Download Certificate.\"
Follow the procedures in the section **\"Extracting the public key\"**
to extract the public key.

### Importing an existing self-signed certificate in Salesforce Keystore

An existing certificate can also be imported into Salesforce Keystore.
Salesforce allows importing an existing certificate chain and private
key in the Java Key Store format (JKS).

In Salesforce Setup, open \"Security Controls\" and click on
\"Certificate and Key Management\". In the Certificates related list,
click the \"Import from Keystore button\". Click the \"Choose file
button\" and select the keystore file from your computer. If you've set
a keystore password use it in this step as the \"Keystore Password\".
After clicking \"Save\", the imported certificate will become visible in
the Certificates list as shown in the image below.

![](media/image7.png)

Clicking on the certificate name will open the Certificate and Key
detail page. After creating the certificate, a public key should be
extracted needed for the registration process. Click on \"Download
Certificate\" and save the certificate to your device. To extract the
public key, follow the steps described in the **\"Extracting the public
key\"** section.

#### Certificate validity/expiration date

When generating a self-signed certificate through the Salesforce UI
(under Certificate and Key Management), a limit on certificate validity
is imposed by Salesforce. Certificates with a key size of 2048 have a
default, unchangeable validity of 1 year, which means that the generated
certificate will become unusable after 1 year (the date of expiration is
listed under \"Expiration Date\"). Additionally, Certificates with a key
size of 4096 have a default, unchangeable validity of 2 years, which
means that after that the generated certificate will become unusable
after 2 years (the date of expiration is listed under \"Expiration
Date\").

It is recommended that the certificate is created manually to avoid the
Salesforce restriction. When manually generating the certificate, the
validity time can be set to a longer period. Here, an option \"Validity
(days):\" will appear, where you can enter a larger number, such as 3650
days to obtain a 10-year validity period. That certificate can then be
imported into Salesforce Keystore as described in the chapter
\"Importing an existing self-signed certificate in Salesforce
Keystore\".

If you decide to use a certificate with a short validity period, please
keep in mind that when the certificate expires, both parties (the client
and CloudSense) will need to make changes to their systems for the new
certificate to be used. In a production instance, that means
coordinating the process to ensure that the downtime period is minimized
while putting the new certificate in place.

#### Extracting the public key

The public key of the certificate generated in the previous chapter must
be converted to text format as it will be used in the registration
process described in the chapter \"Required for Setup Completion by
CloudSense.\" As command input parameter, provide the name of the public
key (PEM file) or certificate (CRT file).

Converting the public key or certificate to text format:

openssl x509 -pubkey -noout -in certificate_name.crt

The following is an example of the extracted public key in text format:

\-\-\-\--BEGIN PUBLIC KEY\-\-\-\--

MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAo0F8YsNNWpL/RgoODzSK

DhdnoLZABVGM+bgf+JnK5VIrM0a1nxEYVH1WvVMxrquJ8vPVjfZ/0/npRJtrDWXc

RYCuKiG70L1kuUNoHOqe2NJ+aJ0yiFGP/RWluU6h95bOdaY9QK3UB6jCBYDFEq/7

deaTJYYeu2RWrWNqmT5lYcfefiYhXcGXFQiEs3LTYfc2XUvNTtUN5gkltdpcxDP3

THiRPCXiD8nuSmY1AzFQrUuio0UiWHpnzYIHmZqyUVZZdLRC+X4PnfvZgPFulZ/v

cg7SwvgEzp7CEWnjpqvK2cfHTThfGGTCB140c+aL5MBK8SIMkck7Whn+8ocOc469

swIDAQAB

\-\-\-\--END PUBLIC KEY\-\-\-\--

The generated public key should be copied into a file (public_key.pem)
and attached to the email, as described in section \"Enforcing
Certificate Usage\". The data's recipient's email address is
CSHerokuSecurity@cloudsense.com.

### Enforcing Certificate usage

By default, Orders and Subscriptions Service will attempt to sign the
messages it transmits to Orders and Subscriptions Service using the
record in the CloudSense Messaging Security Keystore. To enforce
certificate usage, a certificate label must be entered in the \"Callout
Certificate Name\" field of the \"Asynchronous Messaging Options\"
custom setting. An example setup for a certificate labeled \"my_test\"
can be seen in the image below.

![](media/image8.png)

## Required for Setup Completion by CloudSense

### Introduction

The following information must be sent to CloudSense so the service can
be provisioned. The email address to be used is
CSHerokuSecurity@cloudsense.com

### Data required

**NOTE**: All 10 fields in the following table must be correctly
populated as CloudSense can only process complete and consistent
requests.

  ------------------------------------------------------------------------
  **Field**     **Description**
  ------------- ----------------------------------------------------------
  Customer      Customer name

  Requestor     Requestor / responsible person email
  Email Address 

  Org Id        The 15-character Salesforce.com Organization Id

  Org Name      A short description of the Salesforce.com Organization

  Org Location  EU / NA / APAC

  Org Login     Either login.salesforce.com or test.salesforce.com
  Domain        

  Environment   DEV/SIT/UAT/PROD
  Type          

  Purpose       Purpose of the Org, description of the usage (development,
                demo, test, UAT, production...)

  O&S User      The username created in chapter **User Account Creation**

  RSA Public    The public_key.pem file generated in chapter **Importing
  Key           an existing self-signed certificate**, **Extracting the
                public key section**, or chapter **Enforcing Certificate
                usage**, **Ensure that a CloudSense Messaging Security
                KeyStore record exists** must be attached
  ------------------------------------------------------------------------

**NOTE**: Please start the email subject with Orders and Subscriptions
Security Request.

## Refreshing the sandbox

The org Id of your sandbox changes each time your sandbox is refreshed.
A sandbox refresh should be considered a new org. In addition, the best
practice would be going through the install setup steps, checking the
data, and ensuring that the data on the refreshed sandbox is aligned
with the information provided in this install guide. After the data is
aligned, the new org Id and public key need to be entered and sent to
CloudSense.

# Differences to Force.com implementation

Except for a few outliers, using the Orders and Subscriptions Service
for Order decomposition and change request creation yields the same
outcomes as the standard Force.com implementation. These exceptions are
few, and they are detailed below.

## Order Decomposition

### Order generation strategy

The \"One Order per Basket\" strategy is the only one that is accepted.

Other strategies cannot be used because they have been classified as
legacy by the Orders and Subscriptions Service, and there are no plans
to implement support for them.

### Order Decomposition Delta File

Objects serialized into the Subscription Delta file (generated during
Order decomposition) no longer contain unnecessary fields. The only
fields they now hold are Id and Name. Additionally, serialized Service
records contain the csordtelcoa\_\_Cancelled_By_Change_Process\_\_c
field and lookups to the Subscription and replaced Service.

### Soft delete

If a change request \"soft deletes\" a related Service or Deliverable,
the Force.com version presently marks all line items associated with the
cancelled Service/Deliverable as cancelled by the change process,
whereas the Orders and Subscriptions Service does not. This has an
impact on how Early Termination Charges are handled and TCV/ACV is
determined.

### CloudSense Asset

The Orders and Subscriptions Service currently does not support
CloudSense Assets.

The package will create Salesforce Asset records during Order
decomposition, irrespective of whether the org enforces CloudSense
Assets or not.

### Simulation

Order Decomposition Simulation is currently not supported by the Orders
and Subscriptions Service.

### Decomposing an empty Product Basket

If the order decomposition is initiated on an empty Product Basket or a
Product Basket where all product configurations are ignored for Order
decomposition, the Orders and Subscriptions Service will generate an
empty Order record.

## Change Request

### Change type \"Add to Existing Subscription\"

Change types are set in the \"Change Types\" custom setting. The Orders
and Subscriptions Service does not support change types that have the
field \"Add to Existing Subscription\" selected.

**Workaround**: Create a change type that does not have the \"Add To
Existing Subscription\" checkbox checked. Initiate a change on the
Subscription using that change type and add a related Product
Configuration representing the new Service to the basket in the
appropriate place in the hierarchy.

## Product Configuration attachments not cloned into MACD Product Baskets

Custom attachments (i.e. all attachments except Attributes as JSON
attachment) that may be attached to a Product Configuration are not
cloned into a MACD Product Basket.

This behaviour is consistent with the Force.com synchronous Change
Request process and is by design.

## In-flight changes

### In-flight Product Basket and Ignored Product Configurations

Only product configurations from which Subscriptions, Services, or
Deliverables are generated are cloned into the in-flight basket.

If a related product configuration in the original Product Basket is
ignored for Order decomposition, it does not participate in the
in-flight change. This behavior is, again, by design.

### In-flight Change Delta

Currently, in-flight change does not support Delta generation as it will
be supported in a future release.

# Message Processing Details

This section explains the communication flow between the Telecoms Module
and the Orders and Subscriptions Service.

## Submitting a Message to the Orders and Subscriptions Service

Once a Salesforce org is connected to the Orders and Subscriptions
Service, API methods are used to issue commands and monitor the progress
of the running tasks.

When an order decomposition or change order request is issued via API,
the Module will:

-   Create a new Task (csordtelcoa\_\_Task\_\_c) record with the initial
    status \"In Progress\"

-   Issue a series of SOQL queries to collect data relevant to the
    request

-   Serialize all that data into JSON

-   Issue a POST request to Orders and Subscriptions Service with the
    serialized data attached as payload

**NOTE**: In most use cases, the outgoing message will be very small and
the Orders and Subscriptions Service will initiate further calls to
Salesforce using the standard Salesforce REST API, to acquire all
relevant data. This is an internal implementation detail and it does not
affect the end result.

## Processing the Incoming Message

When the Orders and Subscriptions Service receives the message, it will:

-   De-serialize the message and fetch any additional data it needs to
    perform the action

-   Perform the requested operation (change order creation, order
    decomposition, in-flight)

-   Create a JSON representation of all records that need to be created
    or updated

-   Issue a series of small parallel POST requests (aka micro-callbacks)
    back to Salesforce where those records will be inserted (or in case
    of existing records - updated)

## Storing Data back into Salesforce

The Orders and Subscriptions Service organizes output records in a
hierarchical tree structure (where top-level records like Product Basket
or Order are closer to the root). In addition, it partitions that
structure into a hierarchy of chunks that are grouped into generations
where items in the same generation are independent of each other. That
means that items in any single generation can be submitted to Salesforce
in parallel, but they can't be submitted until the previous generation
was successfully processed.

Each submitted chunk is processed by Salesforce in a separate
synchronous transaction. The number of records in each request can be
configured in each org by setting the \"O&S Service Chunk Size\" setting
in the Orders and Subscriptions Options. The default value is 30, which
means that each micro-callback will upsert up to 30 records. All records
are inserted in the context of the user that initiated the action.

## Revalidation

If the \"Revalidate Cloned Product Configuration\" setting is checked in
the Orders and Subscriptions Options custom setting, Orders and
Subscriptions will initiate a revalidation on Salesforce-side.
Revalidation is an async process, so Orders and Subscriptions Service
triggers it, and does not wait for it to finish, but continues with the
next step immediately - which in this case is to mark the task as
\"Completed\".

**NOTE**: If AfterChangeRequestRevalidationCompleted observers are
registered, they are invoked by Force.com once revalidation is actually
completed. If those observers fail, that failure is not recorded in the
task, since the Orders and Subscriptions Service is not aware of it.

## Observers

Once all the records are inserted into Salesforce, the Orders and
Subscriptions Service orchestrates observer execution in the correct
order. Based on execution order and group, the Orders and Subscriptions
Service invokes a dedicated endpoint exposed by The Module and indicates
which observer class needs to be invoked. However, \"After
Revalidation\" observers are the exception to this rule. Their execution
is handled by Force.com and the Orders and Subscriptions Service has no
knowledge of them. Finally, observers run in the context of the
Integration User - the initial user whose username was provided when the
org was provisioned.

