# Overview

The OAEBUDT dataspace enables secure sharing of ebook usage data, referred to as reports, between participants. This user guide covers the three essential components for interacting with the dataspace:

* Identity Provider (IDP) Authentication – How a user can authenticate and get their authorization to interact with their connector APIs.
* Publishing Reports – How to publish a report and push it into the dataspace.
* Consumption Reports – How to fetch and request access to a report and retrieve it within the dataspace.

> [!NOTE]
> The User Guide doesn't include how to provision identity. It's the task of the coordinating office. It is part of the [Administration documentation](https://github.com/OAEBUDT/oaebudt-dataspace/wiki/Administration-Guide)


> [!TIP]
> You can get a quick introduction to DataSpaces in [this link](https://internationaldataspaces.org/why/data-spaces/)


> [!TIP]
> All through this document we use angle bracket `<value>` to show things that you need to replace using a value from your configuration. For example if you see `<username>` you are expected to replace the everthing(including the angle brackets with your username. 
> If your username was "JohnDough" and you see something like
 ```
 {
   "username": "<username>"
}
```
The you are expected to change 
```
{ "username": "JohnDough"}
```


## Participant, Connector, DID, and Participant Groups in OAEBUDT Dataspace

In the **OAEBUDT Dataspace**, each **Participant** (an organization or institution) is uniquely associated with **one EDC Connector**. This is a strict **one-to-one relationship**:

- **One Participant → One Connector**  
- **One Connector → One Participant**

> ⚠️ **Note:** While **EDC (Eclipse Dataspace Connector)** allows organizations to have multiple connectors (e.g., for different departments), The **OAEBUDT Dataspace** is designed to restrict each organization to **one connector only**.

A **DID (Decentralized Identifier)** represents the identity of a Participant. Since the connector belongs to only one participant, the DID also **implicitly identifies the connector** in this context.

A **Participant Group** is a logical grouping of participants, specifically a collection of their DIDs. Given the one-to-one mapping, a Participant Group effectively represents a collection of EDC Connectors belonging to different participants. These groups are created by data publishers to define specific audiences for their reports.

# 1. Authentication and Token Retrieval

The connector APIs are secured using [Keycloak](https://www.keycloak.org/), an identity provider (IdP) that supports standard authentication protocols such as **OAuth 2.0**.

Each participant is assigned a dedicated, single-tenant Keycloak instance that manages a pool of registered users. By default, each pool contains one pre-configured user, but additional users can be added as needed.

Keycloak handles user authentication and issues **access tokens** that are valid for **one hour**. These tokens are required to access the connector’s secured API endpoints.

To authenticate and retrieve an access token, the following credentials are required:

- **Client Secret** – shared across users to enforce security  
- **Username**
- **Password**

In addition, the following configuration details are needed:

- **Realm Name**
- **Client ID**
- **Grant Type** – always set to `password`
- **Token Endpoint URL** – including the participant’s dataspace domain name

> ℹ️ The Think-it Team is responsible for securely distributing all required credentials and configuration details to each participant.

## 1.1. Token Retrieval Using `curl` and `jq`

The following example shows how to request a token using [`curl`](https://curl.se/) and [`jq`](https://github.com/jqlang/jq) from the command line:

```bash
curl -X POST 'https://<your-dataspace-domain-name>/realms/<realm-name>/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=password' \
  -d 'client_id=<your-client-id>' \
  -d 'client_secret=<your-client-secret>' \
  -d 'username=<your-username>' \
  -d 'password=<your-password>' | jq
```

> 💡 This command uses jq to format the JSON response for easier readability. Ensure that jq is installed on your system, or remove the | jq part if it's not available.

**Response**

After making the token request, you'll receive a JSON response in your terminal. The most important field is the `access_token`, which you'll use to authenticate API requests.

Here’s an example of what the response might look like:

[![image](https://github.com/user-attachments/assets/f0d477be-2fd8-4778-bf46-2d87acfb31a8)](https://github.com/user-attachments/assets/f0d477be-2fd8-4778-bf46-2d87acfb31a8)

Once you've received the `access_token`, it becomes your key to authenticate any API request made to the connector endpoints. You will need this token to proceed with the next steps in the workflow, such as publishing a report via the connector API.
 
## 1.2. Use Postman Web (UI-Friendly Tool)

If you're not comfortable using the command line or prefer a graphical interface, you can use [Postman](https://www.postman.com/), a user-friendly API client.

To use the web version without installing anything:

1. Visit [web.postman.co](https://web.postman.co/)
2. Sign in or sign up (Google login is supported for convenience)
3. If redirected to the onboarding page (`https://web.postman.co/onboarding/user`), simply navigate back to [https://web.postman.co/](https://web.postman.co/) to skip onboarding and access the Postman home page.

[![Postman Home](https://github.com/user-attachments/assets/5fca79a7-b9c1-4a38-a796-41436a18a45f)](https://github.com/user-attachments/assets/5fca79a7-b9c1-4a38-a796-41436a18a45f)

4. Import Postman Collection

In order make using Postman easier, we have created a collection that you can import using [this file](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/connector/deployment/assets/postman/OAEBUDT-IDS.postman_collection.json). 



4. Click **"New Request"** to start creating your API call. This opens the request editor:

[![Request Editor](https://github.com/user-attachments/assets/4d3a8051-ae34-4ba8-ac98-1f250aabad27)](https://github.com/user-attachments/assets/4d3a8051-ae34-4ba8-ac98-1f250aabad27). 

Once the file is downloaded follow watch the video below to see how to download it 

[![Import A Postman Collection JSON](https://img.youtube.com/vi/9E4oULuhwrA/maxresdefault.jpg)](https://www.youtube.com/watch?v=9E4oULuhwrA)


5. Paste your API request into the request editor's URL and body sections.

> ⚠️ **Important:** Make sure to **replace all placeholders** (`<your-username>`, `<your-client-id>`, etc.) with your actual credentials and information. Do not use the example snippet as-is—it's just a reference.

[![Parameter Replacement](https://github.com/user-attachments/assets/f4a8149d-ea4f-4ccf-8f09-6f242e02594b)](https://github.com/user-attachments/assets/f4a8149d-ea4f-4ccf-8f09-6f242e02594b)

6. After pasting the request, Postman will auto-fill relevant fields, especially under the **Body** tab, based on the parameters in the API snippet.

7. Click **Send** to execute the request. Postman will contact the Keycloak identity provider and return your access token.

You should receive a response similar to what you'd see in the terminal:

[![Token Response](https://github.com/user-attachments/assets/f2456677-531f-44ac-b2bb-fef036b49d00)](https://github.com/user-attachments/assets/f2456677-531f-44ac-b2bb-fef036b49d00)

> [!TIP]
> You can either use Postman for the rest of this guide or use the CLI commands 


# 2. Report Publishing

This section explains how a participant in the **OAEBUDT dataspace** uses the APIs of their connector to publish a report. It covers the full process—from preparing the report and creating an asset that describes it, to pushing the asset into the dataspace so that it becomes discoverable by other participants through federated catalog queries.

The connector APIs follow the architecture and protocols defined by the [Eclipse Dataspace Components (EDC)](https://projects.eclipse.org/projects/technology.edc) framework.

Before publishing any report, the data provider (publisher) must define **who is allowed to discover the asset and access the report**. 

This is achieved by setting up **Participant Groups**—groups of participants. When the asset representing the report is created, it is linked to a specific Participant Group via an **Access Definition**.

As a result, the asset will only be **discoverable** and the report will be only **accessible** to the participants included in the associated Participant Group. All others will be restricted from seeing or accessing the report.

> 🔐 This ensures that reports are shared securely and only with authorized participants in the dataspace.

## 2.1. Participant Groups Management

In this step, the **Publisher** creates **Participant Groups** to organize participants into logical groups that specify **who can discover and access a report**.

> **Note:** This step can be performed *at any time* — even before the report is prepared — as it focuses solely on configuring access control.

Each Participant Group consists of one or more participants. When a report asset is published, the publisher assigns the relevant Participant Group to define **which participants can discover and request access** to that report.

To add participants to a group, each participant must be uniquely identified. The OAEBUDT Dataspace currently uses **Web Decentralized Identifiers (DIDs)** for this purpose.

- **DID Format:** `did:web:<participant-domain-name>`
- **Example:** `did:web:publisher.oaebudt.think-it.io`

DID's of each participants is shared by the coordinating office.

A participant group includes multiple DIDs, and each DID points to a single connector.

**Practical Scenarios**

**Case 1: One Report, Two Organizations**
You are a data publisher who wants to share the same COUNTER report with two organizations:
* Create one Participant Group containing the DIDs of both organizations.
* Publish your offer (e.g., COUNTER report) and assign it to that Participant Group.
* You use your single connector for this.

**Case 2: Five Different Reports to Five Different Organizations**
You want to send different reports to different organizations:
* Create five separate Participant Groups, each with one DID.
* Each offer is targeted to one specific group.
* Again, you use your single connector to publish all five offers.

### 2.1.1. Create Participant Group

* Use the following API request to create a new Participant Group. You must provide a group name and a list of participant DIDs.

```bash
curl --location 'https://<your-dataspace-domain-name>/api/web/participant/group' \
--header 'Content-Type: application/json' \
--data '{
  "groupName": "<group-name>",
  "participants": [
    "did:web:participant1-domain-name",
    "did:web:participant2-domain-name",
    "did:web:participant3-domain-name"
  ]
}' | jq
```

⚠️ **Authentication Required** 
If you execute the API request as shown above without modifications, it will result in an authentication error because it lacks the necessary authentication headers.

All API requests to the connector must include a valid access token in the request headers to be authorized. This token is obtained through the authentication process described earlier in this guide.

[![Authentication Error](https://github.com/user-attachments/assets/01b0eec3-51fe-4024-ae6c-b21af5f482c4)](https://github.com/user-attachments/assets/01b0eec3-51fe-4024-ae6c-b21af5f482c4)

* Make sure to include the token in every API call to ensure successful authorization and access.

**API Request (With Authentication)**

```bash
curl --location 'https://<your-participant-domain-name>/api/web/participant/group' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <your-access-token>' \
--data '{
  "groupName": "<group-name>",
  "participants": [
    "did:web:participant1.domain.io",
    "did:web:participant2.domain.io",
    "did:web:participant3.domain.io"
  ]
}' | jq
```

* Replace `<your-access-token>` with the actual token obtained during authentication.

[![Authentication ok](https://github.com/user-attachments/assets/c4c9861f-822d-4890-8d25-ac9e5a2c6f14)](https://github.com/user-attachments/assets/c4c9861f-822d-4890-8d25-ac9e5a2c6f14)

⚠️ **Important Note:**  
When you add a participant (e.g., `participant-a`) to a group (e.g., `group-1`), and then later add another participant, `group-1` will include **both participants**.

This behavior is similar to **appending items to a list** — each API call adds new participants to the group without replacing the existing ones.

> The system currently **does not support**:
> - Removing participants from an existing group  
> - Deleting a Participant Group once created

**Recommendation:**  
If you need to update the list of participants, the best practice is to **create a new Participant Group** with the correct set of participants.

### Use Postman Web and Add Your Authentication Token to the Request

As mentioned earlier, you can use **Postman Web** to send API requests. Simply copy and paste the API request snippet from this documentation into Postman.

To successfully authenticate your request, you **must include your authentication token**.  
If you do **not** include the token, the request will fail with an **authentication error**, just like on the command line.

You can copy and paste the API request **without the token** from the snippet, because the token will be added separately in Postman.

**How to Add the Token in Postman**

1. Paste the API request URL into the **URL** field in Postman.  
2. Navigate to the **Authorization** tab.  
3. From the **Type** dropdown on the left, select **Bearer Token**.  
4. Paste your access token into the **Token** field on the right.  

Once added, Postman will automatically include the token in the request headers for you.

[![Add Token in Postman](https://github.com/user-attachments/assets/1f57602f-59f9-4d7e-81a1-cb718eb51519)](https://github.com/user-attachments/assets/1f57602f-59f9-4d7e-81a1-cb718eb51519)

---

**Note on Authorization Handling**

When using Postman, the **Authorization token is not embedded directly in the request snippet**.

Instead, you should **manually add the token** via Postman’s **Authorization** tab as described above.

To use any of the provided API request snippets:

- Copy and paste the request into Postman.  
- Then add the token using the **Authorization** tab following the steps above.

If you prefer running API requests from the terminal (without Postman), you must include the token directly in the request headers. This method is demonstrated elsewhere in this documentation.

⚡ ***Recommended:***  
Using **Postman Web** is highly recommended because it simplifies API requests and offers a user-friendly interface, especially beneficial for users without deep technical backgrounds.

---

### 2.1.2. Retrieve Participant Group

You can check the participant groups created with your connector by using the following API request:


```bash
curl --location 'https://<your-participant-domain-name>/api/web/participant/group' | jq
```

⚠️ **Don't Forget:** Add your **access token** in the **Authorization** tab of Postman.

[![Retrieve Participant Group](https://github.com/user-attachments/assets/598e8df9-d7a4-437b-adee-a74b89ab80c0)](https://github.com/user-attachments/assets/598e8df9-d7a4-437b-adee-a74b89ab80c0)

#### Granular Access within Participant Groups

It is important to clarify that **inclusion in a Participant Group does _not_ grant universal access** to all data flowing through a particular data publisher's connector. Instead, access is **granular and asset-specific**.

A data publisher's connector can publish numerous **Assets** (reports), each governed by its own distinct access policy. These policies reference specific Participant Groups.

Therefore, a participant whose DID is part of a given Participant Group will only gain access to the **specific Assets** whose policies explicitly permit that group.

This design ensures that data publishers retain **precise control** over who accesses which particular pieces of data, enabling fine-grained management of data sharing relationships within the OAEBUDT Dataspace.

## 2.2. Asset Creation

After creating a **Participant Group**, the next step is to create and define the **Asset** that represents a particular usage report in the dataspace. This Asset will be advertised to the dataspace so its metadata can be discoverable and accessible by participants defined in the associated Participant Group. Designated data recipients included in the Participant Group associated with a given asset will be able to request and/or initiate the transfer of the data behind the asset metadata.

There are two ways to publish a report using the connectors supported by **OAEBUDT** within the scope of the PoC: 

**Web-Hosted Report :**

In this method, the publisher hosts the report on their own web server and creates an asset that points to it. The asset includes:

- **Metadata** describing the report.
- A **data address** that points to the hosted file  
  (e.g., [`report.json`](https://report.oaebudt.think-it.io/report.json)).

> **Note:** The data address is shared **only after** a successful contract negotiation, i.e. the successful discovery and request for the asset by a data recipient is approved (manually or automatically) by the data provider.  
> The data endpoint address is **not visible** when a data recipient is viewing the asset discovery catalog.

This approach supports **any file format**, since the recipient accesses the report directly via the provided link.  
The format doesn’t matter — as long as the report is accessible and readable through the URL.

**File-Based Report :**

Alternatively, the report can be provided as a file rather than being hosted online.  
In this case, the publisher uploads the file directly to the dataspace using an API call.

> [!NOTE]
> The uploaded file is stored in a protected database that is part of the participant’s connector stack (also referred to as the participant context). Each participant has its own dedicated database instance. Once a file-based report is uploaded, it is securely stored within that instance.
> This infrastructure is hosted on AWS and managed by the Coordinating Office, which is responsible for the setup and maintenance of the shared environment.
> 
> For the purposes of this POC, the effective SLA is that the file remains within the participant’s context and is not accessible to any other participants. However, it is accessible to the infrastructure team maintaining the POC environment, who operate the shared AWS platform.
> 
> The file is not referenced via a local path (e.g., desktop location); instead, it is directly uploaded and stored in the participant’s internal database. The dataspace connector retrieves the file from this controlled and isolated storage, ensuring appropriate handling in line with access control and data governance expectations for the POC.

> Note: For now, **only the JSON format** is supported for this approach.

### 2.2.1. Metadata Rulebook

The OAeBUDT Data Space requires standardized metadata from data publishers when creating an asset that represents a report.

According to Section II Part II of the [OAEBUDT Participant Rulebook](https://doi.org/10.5281/zenodo.11163157), specific information must be disclosed for each data asset connected to the dataspace. This metadata must be included as key-value pairs in the metadata field of the asset.

For full details about required attributes and validation rules, refer to the GitHub issue: 
[OAeBUDT Dataspace Issue #115](https://github.com/OAEBUDT/oaebudt-dataspace/issues/115)

**Required Metadata:**

Below is a sample metadata block that conforms to the rulebook:

```json
"metadata": {
  "legalOrganizationName": "University XYZ",
  "countryOfOrganization": "United States",
  "organizationWebsite": "https://www.example-press.org",
  "contactPerson": "Jane Smith",
  "contactEmail": "jane.smith@example-press.org",
  "dataProcessingDescription": "Raw usage logs are processed using COUNTER Release 5 processing rules...",
  "qualityAssuranceMeasures": "Monthly data validation process including outlier detection, completeness checking...",
  "dataLicensingTerms": "Data is provided under CC-BY license...",
  "dataAccuracyLevel": 3,
  "dataGenerationTransparencyLevel": 2,
  "dataDeliveryReliabilityLevel": 3,
  "dataFrequencyLevel": 2,
  "dataGranularityLevel": 2,
  "dataConsistencyLevel": 2
}
```
⚠️ Note:
If your API request includes incorrect or invalid metadata, the API will return an error. These fields are required, but you're free to include additional custom metadata as needed — just ensure it's valid JSON.

### 2.2.2. Web-Hosted Report 

#### Preparing the Report

For the **web-hosted** option, preparing a report simply means making it accessible online via a **public web link**.

It does **not** matter what tool, platform, or server is used to host the report — as long as it is reachable through a **direct URL**.

📄 **Example:** [`report.json`](https://report.oaebudt.think-it.io/report.json)

As long as the report can be accessed through the link above (or a similar one), it is considered "prepared" for publication.

> Note:
> The report link can be protected using an authorization mechanism, such as a bearer token. In this case, the authorization credentials must be included during the asset creation process. This ensures that when a recipient requests access to the report from their side, the necessary **authorization information will be properly provided.

#### Create the asset

Now that the report is already **prepared and hosted online**, the next step is to **create an Asset** that represents this report within the dataspace.

This Asset will include metadata and a reference (i.e., the **web link**) to the hosted report. Once created, it will be **published to the dataspace** and become **discoverable** by participants based on the assigned Participant Group.

Creating the asset allows the dataspace to understand:
- What the report is about (via metadata),
- Where the report can be accessed (data address),
- Who is allowed to discover and request it (via the associated Participant Group).

**Required Fields**

| Field            | Type    | Description                                                                 |
|------------------|---------|-----------------------------------------------------------------------------|
| `title`          | String  | Descriptive title for the report                                            |
| `metadata`       | Object  | Additional report informatin  |
| `reportType`     | String  | Report category – currently supports `"ITEM_REPORT"` or `"TITLE_REPORT"`    |
| `accessDefinition` | String  | Name of the Participant Group allowed to access the report. Must start with `"allow-"`, e.g. `"allow-group-1"` |
| `url`            | String  | Public web link to the hosted report                                        |
| `method`         | String  | HTTP method to access the report (usually `"GET"`)                          |
| `headers`        | Object  | Custom headers for accessing the report (can be empty, but the field is required) |

**Optional Fields**

| Field            | Type    | Description                                                                 |
|------------------|---------|-----------------------------------------------------------------------------|
| `authHeaderKey`  | String  | Authorization header name (e.g., `"Authorization"`)                         |
| `authCode`       | String  | Authorization value (e.g., `"Bearer abc123token"`)                          |

- **Metadata content**:  
Apart from the required metadata according to the OAeBUDT Participant Rulebook, you are free to add any other information about your asset.

- **Authorization information**:  
  If the report is protected using an **authorization mechanism** (such as a bearer token), you must provide the necessary credentials so the system can access the report.  
  For example, you can include the following fields in your API request body:

```json
{
  "authHeaderKey": "Authorization",
  "authCode": "Bearer abc123token"
}
```

**Example: Asset Creation API Request Body**

```json
{
  // 🔴 Mandatory
  "title": "Monthly Sales Report",

  // 🔴 Mandatory (field itself is required; contents are optional)
  "metadata": {
    // 🔴 Mandatory
    "legalOrganizationName": "University XYZ",
    "countryOfOrganization": "United States",
    "organizationWebsite": "https://www.example-press.org",
    "contactPerson": "Jane Smith",
    "contactEmail": "jane.smith@example-press.org",
    "dataProcessingDescription": "Raw usage logs are processed using COUNTER Release 5 processing rules...",
    "qualityAssuranceMeasures": "Monthly data validation process including outlier detection, completeness checking...",
    "dataLicensingTerms": "Data is provided under CC-BY license...",
    "dataAccuracyLevel": 3,
    "dataGenerationTransparencyLevel": 2,
    "dataDeliveryReliabilityLevel": 3,
    "dataFrequencyLevel": 2,
    "dataGranularityLevel": 2,
    "dataConsistencyLevel": 2

    // 🟠 Optional metadata content
    "report_id": "TR_B1_2024_UMich",
    "report_type": "TR_B1",
    "publisher": "University of Michigan Press",
    "isbn": "xxxxxx",
    "schema_version": "Release 5.1.0",
    "date_start": "2024-01-01",
    "date_end": "2024-03-31"
  },

  // 🔴 Mandatory
  "reportType": "ITEM_REPORT",

  // 🔴 Mandatory
  "accessDefinition": "allow-group-1",

  // 🔴 Mandatory
  "url": "https://jsonplaceholder.typicode.com/todos",

  // 🔴 Mandatory
  "method": "GET",

  // 🟠 Optional (only if the report is protected by authorization)
  "authHeaderKey": "Authorization",
  "authCode": "Bearer abc123token",

  // 🔴 Mandatory (custom headers needed to access the hosted report)
  "headers": {
    // 🟠 Optional headers content
    "Content-Type": "application/json",
    "Accept": "application/json"
  }
}
```

> Use this JSON structure in your API request body when creating an asset that points to a web-hosted report. Adjust the values based on your actual data and hosting configuration.

Example: API Request with Mandatory Fields Only : 

Below is an example of an API request to create a report asset using only the **mandatory fields**.  
The `--data` section corresponds to the **Body** tab in Postman.

```bash
curl --location 'https://<your-participant-domain-name>/api/web/report' \
--header 'Content-Type: application/json' \
--data '{
  "title": "ITEM Report Publisher XYZ 1st semester",
  "metadata": {
    "legalOrganizationName": "University XYZ",
    "countryOfOrganization": "United States",
    "organizationWebsite": "https://www.example-press.org",
    "contactPerson": "Jane Smith",
    "contactEmail": "jane.smith@example-press.org",
    "dataProcessingDescription": "Raw usage logs are processed using COUNTER Release 5 processing rules...",
    "qualityAssuranceMeasures": "Monthly data validation process including outlier detection, completeness checking...",
    "dataLicensingTerms": "Data is provided under CC-BY license...",
    "dataAccuracyLevel": 3,
    "dataGenerationTransparencyLevel": 2,
    "dataDeliveryReliabilityLevel": 3,
    "dataFrequencyLevel": 2,
    "dataGranularityLevel": 2,
    "dataConsistencyLevel": 2 
  },
  "reportType": "ITEM_REPORT",
  "accessDefinition": "allow-group-1",
  "url": "https://report.oaebudt.think-it.io/report.json",
  "method": "GET",
  "headers": {}
}' | jq
```

Recommended (Add Metadata for Better Identification):
It’s strongly recommended to include meaningful values apart from the required metadata related to the OAeBUDT Rulebook. This enhances the discoverability, processing, and understanding of the report.

> Note:
> In this example, the report URL is not protected by any authorization mechanism, so authorization fields are absent from the request.

The image below shows a successful API request sent to the connector to create an Asset.

[![View Asset Example](https://github.com/user-attachments/assets/e90d8322-d09a-4593-8166-350749b7b862)](https://github.com/user-attachments/assets/e90d8322-d09a-4593-8166-350749b7b862)

### 2.2.3. File-Based Report

#### Preparing the Report

To use the **file-based report** method, you only need a **usage report file in JSON format**.

- Ensure the report file is **saved locally** on your machine.
- No need to host the file online.
- Only **`.json` files** are currently supported.

#### Create the asset

Creating an asset from a **file-based report** is slightly different from the web-hosted version.  
Instead of sending raw JSON in the body, this method uses `multipart/form-data` to upload the file and associated metadata and other information** that describes the report (such as its **title**, **report type**, and **participant group**).

Once created, the asset is published to the dataspace and becomes discoverable by participants based on the assigned **Participant Group**.

**Required Fields**

| Field             | Type   | Description                                                                 |
|------------------|--------|-----------------------------------------------------------------------------|
| `file`            | File   | The usage report file (must be in JSON format)                              |
| `title`           | String | Descriptive title for the report                                            |
| `metadata`        | Object | Additional report information                                               |
| `reportType`      | String | Report category – supports `"ITEM_REPORT"` or `"TITLE_REPORT"`              |
| `accessDefinition` | String  | Name of the Participant Group allowed to access the report. Must start with `"allow-"`, e.g. `"allow-group-1"` |

**Optional Fields**
- Apart from the required metadata according to the OAeBUDT Participant Rulebook, you are free to add any other information about your asset.
- You may include any attributes relevant to your report—just ensure they follow valid JSON syntax.

Example: API Request to Upload Report File

```bash
curl --location 'https://<your-participant-domain-name>/api/web/report/upload' \
--form 'file=@"<path-to-your-local-file-report>"' \
--form 'title="ITEM Report Publisher XYZ 1st semester"' \
--form 'reportType="ITEM_REPORT"' \
--form 'accessDefinition="allow-group-1"' \
--form 'metadata="{
  \"legalOrganizationName\": \"University XYZ\",
  \"countryOfOrganization\": \"United States\",
  \"organizationWebsite\": \"https://www.example-press.org\",
  \"contactPerson\": \"Jane Smith\",
  \"contactEmail\": \"jane.smith@example-press.org\",
  \"dataProcessingDescription\": \"Raw usage logs are processed using COUNTER Release 5 processing rules...\",
  \"qualityAssuranceMeasures\": \"Monthly data validation process including outlier detection, completeness checking...\",
  \"dataLicensingTerms\": \"Data is provided under CC-BY license...\",
  \"dataAccuracyLevel\": 3,
  \"dataGenerationTransparencyLevel\": 2,
  \"dataDeliveryReliabilityLevel\": 3,
  \"dataFrequencyLevel\": 2,
  \"dataGranularityLevel\": 2,
  \"dataConsistencyLevel\": 2
}"'
```
**Note:**  
The file provider in the API request uses the syntax `file=@"<path-to-your-local-file-report>"`.  
The <absolute-path-to-your-local-json-file> should be the full path to the JSON report file on your machine, for example:
* On macOS/Linux: /Users/user-1/Desktop/report.json
* On Windows: C:\Users\user-1\Desktop\report.json

Make sure the path points directly to the local JSON report file you want to upload.

If you paste the API request into **Postman**, it becomes much easier to update the file, edit the metadata, and modify other fields. Postman provides a **user-friendly UI** that allows you to conveniently change and send the asset request.

**Therefore, we strongly recommend using Postman**, especially for managing and testing asset creation, as it simplifies the entire process.

[![Create an Asset](https://github.com/user-attachments/assets/352ea438-236b-4ec8-a8e4-93e24e985d28)](https://github.com/user-attachments/assets/352ea438-236b-4ec8-a8e4-93e24e985d28)

# 3. Report Consumption

Once the **asset has been created and published** into the dataspace, it becomes **discoverable** and **accessible** to recipients who belong to the **Participant Group** defined in the `accessDefinition` field during asset creation.

This asset represents the **usage data report**, and access to it follows the standardized **data sharing principles** defined by the **Eclipse Dataspace Components (EDC)** framework.

The process of **report consumption** begins with discovering what is shared within the dataspace—this is done by **fetching the federated catalog**.

After discovering the dataspace, if a recipient decides they want access to a specific report (asset)—based on the metadata displayed within the catalog—they initiate a **contract negotiation**. 

If the negotiation is successful, the process advances to the **data transfer** stage. During this step, the recipient’s connector is responsible for retrieving the report directly from the data publisher’s source system.

The following sections will detail each step—**catalog discovery**, **contract negotiation**, and **data transfer**—with example API requests and UI screenshots for clarity.

**Upcoming Content**
- [3.1 Fetching Catalog ](#31-fetching-the-catalog)
- [3.2. Contract Negotiation and Agreement](#32-contract-negotiation-and-agreement)
- [3.3. Transfer Process Initiation](#33-transfer-process-initiation)
- [3.4. Retrieve Endpoint Data Reference (EDR)](#34-retrieve-endpoint-data-reference-edr)
- [3.5. Fetch the Usage Data Report](#35-fetch-the-usage-data-report)


## 3.1. Fetching the catalog


> [!NOTE]
> ⚠️ **Important:** Authentication is required to complete this. See how it to do it  [in step 1](https://github.com/OAEBUDT/oaebudt-dataspace/wiki/Data-spaces-participants-User-Guide#1-authentication-and-token-retrieval)

As described in the [OAeBUDT Dataspace Architecture](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/docs/PoC-Proposal-architecture.png), each participant operates their own **federated catalog** inside their contexte.

The federated catalog is responsible for **crawling other connectors** and **caching the assets available** within the dataspace. This decentralized approach ensures that the federated catalog always holds an up-to-date cache of all assets shared within the dataspace. By default, the catalog refreshes approximately every **5 seconds** to update its cached information.

The catalog enables recipients to:

- Retrieve a list of assets representing usage reports shared within the dataspace.
- Review metadata properties describing each report (but not the report content itself).
- Choose which report asset they want to request access to.

⚠️ **Important:** When fetching the catalog, only the metadata of each report is displayed, along with information related to access definitions and connection details—such as the type of the distribution (e.g., HttpData-PUSH, S3—though S3 is out of scope). 

The actual report content remains secure and accessible **only after access is granted** during the later consumption process. 

Therefore, providing clear and detailed metadata when publishing an asset is essential to help recipients evaluate and decide if they want to request access to the report.

The catalog fetching process is performed via API requests.

**API Request to fetch the catalog**:

```bash
curl --location 'https://<your-participant-domain-name>/api/catalog/v1alpha/catalog/query' \
--header 'Content-Type: application/json' \
--data '{
  "@context": {
    "@vocab": "https://w3id.org/edc/v0.0.1/ns/"
  },
  "@type": "QuerySpec"
}' | jq
```

**Key Fieds to fill** 
| Field                         | Description                                                               | Example Value                          | Obtained From                          |
|------------------------------|---------------------------------------------------------------------------|----------------------------------------|----------------------------------------|
| `<your-participant-domain-name>`       | Your domain name                       | `company.think-it.io`| Initial data shared |


⚠️ **Important:** As a recipient, do **not** forget to set your authorization token in the **Authorization** tab within Postman after obtaining it, as described here: [Authorization](https://github.com/OAEBUDT/oaebudt-dataspace/wiki/User-guide#authentication-and-token-retrieval).  
Authentication is handled the same way for both publishers and recipients.

[![Fetch the catalog](https://github.com/user-attachments/assets/6b446bf6-6997-4345-9b5e-ead9f38d4471)](https://github.com/user-attachments/assets/6b446bf6-6997-4345-9b5e-ead9f38d4471)

### 3.1.1. Key Components of an Asset in the Federated Catalog

When discovering an asset via the federated catalog, there are **two important parts** that provide essential information:

**1. `dcat:dataset`**

```json
"dcat:dataset": {
  "@id": "ITEM_REPORT", // 🔴 important: unique asset ID
  "@type": "dcat:Dataset",
  "odrl:hasPolicy": {
    "@id": "YWxsb3ctZ3JvdXAtMS1JVEVNX1JFUE9SVA==:SVRFTV9SRVBPUlQ=:MDk2YjhhNTYtY2Q5NC00OTc3LTk0NDktNzg5YzJlNzZhNDI3", // 🔴 important: policy ID
    "odrl:permission": { // 🔴 important: access control
      "odrl:action": {
        "@id": "odrl:use"
      },
      "odrl:constraint": {
        "odrl:leftOperand": {
          "@id": "TrustedGroup"
        },
        "odrl:operator": {
          "@id": "odrl:eq"
        },
        "odrl:rightOperand": "group-1"
      }
    }
  },
  ...
  // 🟠 metadata
  "countryOfOrganization": "United States",
  "name": "ITEM Report Publisher XYZ 1st semester"
  ...
}
```

- `@id` after `"dcat:dataset"`: the **unique identifier of the asset**, required to reference and initiate the contract negotiation.

- `@id` after `"odrl:hasPolicy"`: the **policy ID** that governs access to the asset. One asset can have multiple policies, each granting access under different conditions.

- `odrl:permission`: defines **who can access the asset**. For example, `"group-1"` under `"TrustedGroup"`.

- Includes **metadata** such as the **publisher’s name** and **country**, which help recipients evaluate the asset before requesting access.


**2. `dspace:participantId`**

* This field identifies the publisher of the asset using a decentralized identifier (DID).

```json
"dspace:participantId": "did:web:publisher.oaebudt.think-it.io"
```

## 3.2. Contract Negotiation and Agreement

Once a recipient discovers a report asset in the **federated catalog** and selects the report they want to access, they must initiate a **contract negotiation** to formally request access. This negotiation ensures that both the **publisher** and **recipient** agree on the **terms of use**, such as access permissions, before any data transfer takes place.

**API Request to Initiate Contract Negotiation:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/contractnegotiations' \
--header 'Content-Type: application/json' \
--data '{
  "@context": [
    "https://w3id.org/edc/connector/management/v0.0.1"
  ],
  "@type": "ContractRequest",
  "counterPartyAddress": "https://<data-publisher-domain-name>/api/dsp",
  "counterPartyId": "<data-publisher-did>",
  "protocol": "dataspace-protocol-http",
  "policy": {
    "@type": "Offer",
    "@id": "<asset-policy-id>",
    "assigner": "<data-publisher-did>",
    "permission": {
      "action": "use",
      "constraint": {
        "leftOperand": "TrustedGroup",
        "operator": "eq",
        "rightOperand": "<participant-group>"
      }
    },
    "prohibition": [],
    "obligation": [],
    "target": "<asset-id>"
  },
  "callbackAddresses": []
}' | jq
```

**Fields to Fill in the Contract Negotiation Request:**

| Field                         | Description                                                               | Example Value                          | Obtained From                          |
|------------------------------|---------------------------------------------------------------------------|----------------------------------------|----------------------------------------|
| `<data-publisher-did>`       | Decentralized identifier (DID) of the data publisher                       | `did:web:publisher.oaebudt.think-it.io`| Catalog response (`dspace:participantId`) |
| `<asset-policy-id>`          | Policy ID governing the asset                                              | `YWxsb3ctZ3JvdXAtMS1...`               | Catalog → `odrl:hasPolicy → @id`       |
| `<participant-group>`            | The participant group name authorized to access the asset                              | `group-1`                              | Catalog → `odrl:permission → rightOperand` |
| `<asset-id>`                 | Unique identifier of the asset                                             | `ITEM_REPORT`                          | Catalog → `dcat:dataset → @id`         |

[![Initiate Contract Negotiation](https://github.com/user-attachments/assets/e682b8b6-8689-47ee-8f95-44c62adaa344)](https://github.com/user-attachments/assets/e682b8b6-8689-47ee-8f95-44c62adaa344)

**Note:** When you send your contract negotiation API request, you will receive a response that includes the Contract Negotiation ID.
This ID is important to track the status of the negotiation (e.g., requested, finalized, or terminated).

**Retrieve Contracts Negotiation:**

This request fetches the list of contract negotiations you have initiated with other participants.

**API Request to Retrieve Contract Negotiation List:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/contractnegotiations/request' \
--header 'Content-Type: application/json' \
--data '{
  "@context": [
    "https://w3id.org/edc/connector/management/v0.0.1"
  ],
  "@type": "QuerySpec"
}' | jq
```

**API Request to Retrieve Contract Negotiation by its ID:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/contractnegotiations/<contract-negotiation-id>' | jq
```

[![Contract Negotiation Status](https://github.com/user-attachments/assets/8884cd87-1630-4a15-9f2c-16ece2760691)](https://github.com/user-attachments/assets/8884cd87-1630-4a15-9f2c-16ece2760691)

**Contract Negotiation Statuses:**

The negotiation process goes through several possible statuses:

- **`REQUESTED`**:  
  The contract request has been submitted and is being validated by the publisher’s connector. At this stage, the publisher’s connector checks if the recipient meets the conditions defined in the asset’s plolcy such as `accessDefinition` (e.g., belongs to the required participant group). 

- **`FINALIZED`**:  
  The negotiation was successful. Both parties agreed on the contract, and the terms of access are fully satisfied according to the asset's policy.

- **`TERMINATED`**:  
  The negotiation was rejected. This may happen if the recipient does not meet the conditions defined in the access policy (e.g., not part of the authorized group), if other validation criteria are not met, or if there is a technical issue during the process.  
  You can view detailed error messages or reasons for termination in the logs of both the recipient and publisher connectors for troubleshooting.

⚠️ **Important:**  
A successful contract negotiation (`FINALIZED`) returns a `contractAgreementId`, which is required in the **next step** to initiate the **data transfer**.

[![Contract Agreement](https://github.com/user-attachments/assets/3838c05b-66b4-4e65-b72a-27f3e166414b)](https://github.com/user-attachments/assets/3838c05b-66b4-4e65-b72a-27f3e166414b)

## 3.3. Transfer Process Initiation

Once the **contract negotiation is successfully finalized** and you have retrieved the **contract agreement ID**, you can initiate the **data transfer**.

This step marks the beginning of the actual transfer process between the two connectors — the **publisher** and the **recipient**.

The transfer process is initiated using the Contract Agreement ID, which serves as a reference to the agreed terms between both parties.
It also links directly to the specific asset (i.e., the report) that the recipient wants to access, ensuring that the transfer is properly authorized and aligned with the conditions defined during contract negotiation.

**API Request to Initiate Transfer:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/transferprocesses' \
--header 'Content-Type: application/json' \
--data '{
    "@context": [
        "https://w3id.org/edc/connector/management/v0.0.1"
    ],
    "@type": "TransferRequestDto",
    "connectorId": "<data-publisher-did>",
    "counterPartyAddress": "https://<data-publisher-domain-name>/api/dsp",
    "counterPartyId": "<data-publisher-did>",
    "contractId": "<contract-agreement-id>",
    "protocol": "dataspace-protocol-http",
    "transferType": "HttpData-PULL"
}' | jq
```

[![Transfer Process Initiation](https://github.com/user-attachments/assets/03644836-dc48-4d58-9124-1790f57b6b62)](https://github.com/user-attachments/assets/03644836-dc48-4d58-9124-1790f57b6b62)

Like contract negotiations, **data transfers are asynchronous processes**, which means their status isn't immediately final. We need to **periodically query their status** to track progress.

Once the API response includes `"state": "STARTED"`, it indicates that the data transfer has begun, and we can proceed to the next step.

When a transfer is initiated, the API returns a **transfer process ID**. Using this ID, we must **fetch the current status** of the transfer process to monitor its progress.

**API Request to Retrieve Data Transfer Process Status by ID:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/transferprocesses/<transfer-process-id>' | jq
```

[![Transfer Process Status](https://github.com/user-attachments/assets/72b65661-81bd-46de-a43c-8f312885c6f1)](https://github.com/user-attachments/assets/72b65661-81bd-46de-a43c-8f312885c6f1)

**API Request to Retrieve Transfer Process List:**

You can retrieve all data transfer processes that your connector (as a recipient) has initiated by using the following API request:

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/transferprocesses/request' \
--header 'Content-Type: application/json' \
--data '{
  "@context": [
    "https://w3id.org/edc/connector/management/v0.0.1"
  ],
  "@type": "QuerySpec"
}' | jq
```

⚠️ **Notes:**  
We are using a type of data transfer called **HttpData-PULL**. This means we can get the data directly from the **publisher's public API**, just like calling any regular website or service.

However, to access the data, we need a special **access token** (like a temporary password). This token is given to the recipient as part of something called an **Endpoint Data Reference (EDR)**.

To get this token, the recipient must **call their own EDR endpoint** — a special API that gives them the token needed to download the data.

## 3.4. Retrieve Endpoint Data Reference (EDR)

This step is required to obtain the **access token** that allows you to retrieve **the usage data report** from the **publisher connector's public endpoint**. This is done in two steps:

- **Get the Endpoint Data Reference**: Making a request to retrieve the **Endpoint Data Reference (EDR)** and noting the value of the `@id` field. This value should match the `transferProcessId` you received when the data transfer was initiated.

- **Get the Access Token**: Use the `transferProcessId` from the previous step in the URL path to request the **access token**. This token is needed to authenticate your request to the publisher's public data endpoint.

### 3.4.1. Get the Endpoint Data Reference

This is done by sending a **request to an API that returns all Endpoint Data References (EDRs)** currently held by your connector — similar to a cache.

**API Request to Retrieve Endpoint Data Reference:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/edrs/request' \
--header 'Content-Type: application/json' \
--data '{
  "@context": [
    "https://w3id.org/edc/connector/management/v0.0.1"
  ],
  "@type": "QuerySpec"
}' | jq
```

[![Get EDR](https://github.com/user-attachments/assets/b36adfeb-aa4e-4f88-82b4-4a9b2c3831ad)](https://github.com/user-attachments/assets/b36adfeb-aa4e-4f88-82b4-4a9b2c3831ad)

From the response, you can find the specific EDR related to your transfer by matching the `@id` with the `transferProcessId` you received when the transfer was initiated. The response will also include other important information, such as the asset ID, the publisher (provider) ID, the contract agreement ID, and the contract negotiation ID.

### 3.4.2. Get access token for EDR

After retrieving the `transferProcessId` from the EDR, you can use it to request the **access token**. This token allows you to fetch the **usage data report** from the **publisher connector's public endpoint**.


**API Request to Retrieve Access Token for EDR:**

```bash
curl --location 'https://<your-participant-domain-name-as-a-recipient>/api/management/v3/edrs/<transfer-process-id>/dataaddress' | jq
```
> ⚠️ Don't forget to replace <transfer-process-id> with the actual ID returned in the EDR response (@id field).

[![Get Access Token](https://github.com/user-attachments/assets/7062e9ba-32d0-498c-8e2f-7fc20f272739)](https://github.com/user-attachments/assets/7062e9ba-32d0-498c-8e2f-7fc20f272739)

## 3.5. Fetch the Usage Data Report
Now that the **access token** has been successfully retrieved, you can use it to access the **usage data report**.

This is done by sending a request directly to the **publisher's connector**, specifically pulling the report from its **public endpoint**. This is possible because the data transfer method used is **HttpData-PULL**, which allows the recipient to retrieve the data on demand.

Using the **publisher's public endpoint** and the **access token** obtained in the previous step, you can now retrieve the usage data report.

**API Request to Fetch the Usage Data Report:**

```bash
curl --location 'https://<data-publisher-domain-name>/api/public' \
--header 'Authorization: <access-token-from-edr>' | jq
```
> ⚠️ **Important:** Make sure to:
> * Use the **publisher's domain name** in the URL (not your own as the recipient), as this is the **public endpoint of the publisher's connector**.
> * Replace `<access-token-from-edr>` with the actual token you received during the **"Get Access Token for EDR"** step. The `<access-token-from-edr>` should be included in the **Authorization header**.

[![Fetch the Usage Data Report](https://github.com/user-attachments/assets/377982ae-f951-45f9-8da0-bba2ecdf1f44)](https://github.com/user-attachments/assets/377982ae-f951-45f9-8da0-bba2ecdf1f44)

# 4. Conclusion

This user guide has demonstrated the end-to-end flow of data sharing in the dataspace from both the **publisher's** and **recipient's** perspectives:
* **How to authenticate and obtain an API access token** to interact securely with your connector.
* How a **publisher** creates and publishes an asset representing a data usage report with access policies that specify which participant groups are authorized to access the data.
* How a **recipient** discovers assets in the federated catalog and evaluates metadata to decide which report to request.
* How the recipient initiates a **contract negotiation** to request access based on the publisher's defined policies.
* Upon successful negotiation, how the **data transfer** process is initiated, allowing the recipient to securely pull the report data directly from the publisher's public endpoint.

# 5. Notes about EDC Pull

The current implementation of the app uses a Data Pull to retrieve the data from the connector. 
However, another option is to do a Data Push such that the Provider. 

You can learn more about [this here](https://eclipse-edc.github.io/documentation/for-adopters/control-plane/#consumer-pull-and-provider-push-transfers)

# 6. Further References

International Data Space Association ([IDSA](https://internationaldataspaces.org/)) [where Think-it is an Architectural Committee Member]
- [What are Data Spaces?](https://internationaldataspaces.org/why/data-spaces/)
- [What we mean with data sovereignty?](https://internationaldataspaces.org/why/data-sovereignty/)
- [Most Important Documents](https://internationaldataspaces.org/publications/most-important-documents/)
Data Space Support Center ([DSSC](https://dssc.eu/)) [whom we are in close contact with and support]
- [Data Spaces Blueprint 2.0](https://dssc.eu/space/BVE2/1071251457/Data+Spaces+Blueprint+v2.0+-+Home)
- Eclipse Dataspace Components ([EDC](https://github.com/orgs/eclipse-edc/repositories)) [where we are the biggest contributor to the open source project]
   - Leading Protocols - Dataspace Protocol (DSP) and Decentralized Claims Protocol (DCP) [Think-it leading contributor]
Catena-X Automotive Network ([Catena-X](https://catena-x.net/)) - [where Think-it has been long-standing member and Architecture Committee Contributor]
- Mobility Data Space ([MDS](https://mobility-dataspace.eu/)) [where Think-it is the leading technical partner]
   - [MDS Wiki](https://github.com/Mobility-Data-Space/mobility-data-space/wiki)
- [AWS & Think-it: Setting up an MVDS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-building-data-spaces/introduction.html) - Technical Pattern
being updated right now, under this [link](https://github.com/Think-iT-Labs/aws-patterns-edc)
- [AWS & Think-it: Building data spaces for sustainablity use cases (story telling)](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-building-data-spaces/introduction.html)

