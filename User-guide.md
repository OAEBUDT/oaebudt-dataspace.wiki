# Overview

The OAEBUDT dataspace enables secure sharing of ebook usage data, referred to as reports, between participants. This user guide covers the three essential components for interacting with the dataspace:

* Identity Provider (IDP) Authentication – How a user can authenticate and get their authorization to interact with their connector APIs.
* Publishing Reports – How to publish a report and push it into the dataspace.
* Consuming Reports – How to fetch and request access to a report and retrieve it within the dataspace.

# Authentication and Token Retrieval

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

## Token Retrieval Using `curl` and `jq`

The following example shows how to request a token using [`curl`](https://curl.se/) and [`jq`](https://github.com/jqlang/jq) from the command line:

```bash
curl -X POST "https://<your-dataspace-domain-name>/realms/<realm-name>/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=<your-client-id>" \
  -d "client_secret=<your-client-secret>" \
  -d "username=<your-username>" \
  -d "password=<your-password>" | jq
```

> 💡 This command uses jq to format the JSON response for easier readability. Ensure that jq is installed on your system, or remove the | jq part if it's not available.

**Response**

After making the token request, you'll receive a JSON response in your terminal. The most important field is the `access_token`, which you'll use to authenticate API requests.

Here’s an example of what the response might look like:

[![image](https://github.com/user-attachments/assets/98946cc1-a658-4b59-9df1-31c7e6ec39e3)](https://github.com/user-attachments/assets/98946cc1-a658-4b59-9df1-31c7e6ec39e3)

Once you've received the `access_token`, it becomes your key to authenticate any API request made to the connector endpoints. You will need this token to proceed with the next steps in the workflow, such as publishing a report via the connector API.
 
## Use Postman Web (UI-Friendly Tool)

If you're not comfortable using the command line or prefer a graphical interface, you can use [Postman](https://www.postman.com/), a user-friendly API client.

To use the web version without installing anything:

1. Visit [web.postman.co](https://web.postman.co/)
2. Sign in or sign up (Google login is supported for convenience)
3. If redirected to the onboarding page (`https://web.postman.co/onboarding/user`), simply navigate back to [https://web.postman.co/](https://web.postman.co/) to skip onboarding and access the Postman home page.

[![Postman Home](https://github.com/user-attachments/assets/5fca79a7-b9c1-4a38-a796-41436a18a45f)](https://github.com/user-attachments/assets/5fca79a7-b9c1-4a38-a796-41436a18a45f)

4. Click **"New Request"** to start creating your API call. This opens the request editor:

[![Request Editor](https://github.com/user-attachments/assets/4d3a8051-ae34-4ba8-ac98-1f250aabad27)](https://github.com/user-attachments/assets/4d3a8051-ae34-4ba8-ac98-1f250aabad27)

5. Paste your API request into the request editor's URL and body sections.

> ⚠️ **Important:** Make sure to **replace all placeholders** (`<your-username>`, `<your-client-id>`, etc.) with your actual credentials and information. Do not use the example snippet as-is—it's just a reference.

[![Parameter Replacement](https://github.com/user-attachments/assets/f4a8149d-ea4f-4ccf-8f09-6f242e02594b)](https://github.com/user-attachments/assets/f4a8149d-ea4f-4ccf-8f09-6f242e02594b)

6. After pasting the request, Postman will auto-fill relevant fields, especially under the **Body** tab, based on the parameters in the API snippet.

7. Click **Send** to execute the request. Postman will contact the Keycloak identity provider and return your access token.

You should receive a response similar to what you'd see in the terminal:

[![Token Response](https://github.com/user-attachments/assets/f2456677-531f-44ac-b2bb-fef036b49d00)](https://github.com/user-attachments/assets/f2456677-531f-44ac-b2bb-fef036b49d00)

# Report Publishing

This section explains how a participant in the **OAEBUDT dataspace** uses the APIs of their connector to publish a report. It covers the full process—from preparing the report and creating an asset that describes it, to pushing the asset into the dataspace so that it becomes discoverable by other participants through federated catalog queries.

The connector APIs follow the architecture and protocols defined by the [Eclipse Dataspace Components (EDC)](https://projects.eclipse.org/projects/technology.edc) framework.

Before publishing any report, the data provider (publisher) must define **who is allowed to discover the asset and access the report**. 

This is achieved by setting up **Partner Groups**—groups of participants. When the asset representing the report is created, it is linked to a specific Partner Group via an **Access Definition**.

As a result, the asset will only be **discoverable** and the report will be only **accessible** to the participants included in the associated Partner Group. All others will be restricted from seeing or accessing the report.

> 🔐 This ensures that reports are shared securely and only with authorized participants in the dataspace.

## Partner Groups Management

In this step, the **Publisher** creates **Partner Groups** to organize participants into logical groups that specify **who can discover and access a report**.

> **Note:** This step can be performed *at any time* — even before the report is prepared — as it focuses solely on configuring access control.

Each Partner Group consists of one or more participants. When a report asset is published, the publisher assigns the relevant Partner Group to define **which participants can discover and request access** to that report.

To add participants to a group, each participant must be uniquely identified. The OAEBUDT Dataspace currently uses **Web Decentralized Identifiers (DIDs)** for this purpose.

- **DID Format:** `did:web:<participant-domain-name>`
- **Example:** `did:web:publisher.oaebudt.think-it.io`

### Create Partner Group

* Use the following API request to create a new Partner Group. You must provide a group name and a list of participant DIDs.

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
> - Deleting a Partner Group once created

**Recommendation:**  
If you need to update the list of participants, the best practice is to **create a new Partner Group** with the correct set of participants.

### Use Postman Web and Add Your Authentication Token to the Request

As mentioned earlier, you can use **Postman Web** to send API requests. Simply copy and paste the API request snippet from this documentation into Postman.

To successfully authenticate your request, you **must include your authentication token**.  
If you do **not** include the token, the request will fail with an **authentication error**, just like on the command line.

You can copy and paste the API request **without the token** from the snippet, because the token will be added separately in Postman.

### How to Add the Token in Postman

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

### 3. Partner Groups Management

In this step, the **Publisher** creates **Partner Groups** to organize participants into logical groups that define **who can discover and access a report**.

> **Note:** This step can be performed *at any time* — even before the report is prepared — since it is solely about setting up access control.

Each Partner Group includes one or more participants. When an asset representing a report is published, the publisher assigns the appropriate Partner Group to control **who can discover and request access** to that report.

To define participants in a group, each participant must be uniquely identified. Currently, the OAEBUDT Dataspace implements **Web Decentralized Identifiers (DIDs)**. These are used when creating Partner Groups.

**DID Format:** `did:web:<participant-domain-name>`

**Example:** `did:web:publisher.oaebudt.think-it.io`

---

#### 📡 API Request: Create Partner Group

Use the following API request to create a new Partner Group:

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


Since OAEBUDT dataspace connectors are based on [Eclipse Dataspace Components](https://projects.eclipse.org/projects/technology.edc) (EDC), this guide aligns with the data exchange processes defined by the framework (EDC).

* Web-hosted report:
The publisher can host the report on their own web server and create an asset representing it. This asset includes metadata describing the report, along with a data address (i.e., the report’s web address, e.g., [report.json](https://report.oaebudt.think-it.io/report.json)) that points to the hosted file. This data address is only shared with the recipient after a successful contract negotiation—it is not exposed during the catalog discovery phase. In this approach, any file format is supported, as the recipient accesses the report directly through the provided web link. The format itself doesn't matter—as long as the report is accessible and readable via the link.

* File-based report:
Alternatively, the report can be provided as a file rather than being hosted online. In this case, the publisher uploads the file directly into the dataspace through an API call. For now, only the JSON format is supported in this approach.


## Web-hosted report:
### 1. Preparing report: 
Preparing a report for the web-hosted option simply means making the report available online via a public web link. It does not matter how or with what tool the report is hosted—as long as it is accessible through a direct URL (e.g., [report.json](https://report.oaebudt.think-it.io/report.json)).

🔐 **Note:**  
The report link can be protected using an **authorization mechanism**, such as a bearer token. In this case, the **authorization credentials** must be included during the **asset creation** process. This ensures that when a recipient requests access to the report from their side, the necessary **authorization information will be properly provided.



### 3. Partner Groups management:
In this step, the **Publisher** creates **Partner Groups** to organize participants into logical groups that define **who can discover and access a report**.

> **Note:** This step can be performed *at any time*—even before the report is prepared—since it is solely about access control setup.

Each Partner Group includes one or more participants. When an asset is published that represents the report, the publisher assigns the appropriate Partner Group to control **who can discover and request access** to that report.

To define participants in a group, each participant must be uniquely identified. Currently The OAEBUDT Dataspace implements **Web Decentralized Identifiers (DIDs)**. These are used when creating Partner Groups.

**DID Format:** : did:web:`participant-domain-name`

**Example:** : did:web:publisher.oaebudt.think-it.io

#### 📡 API Request: Create Partner Group

Use the following API request to create a new Partner Group:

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

If you try the API request as shown above, you will encounter an **authentication error**. This is because the request does **not include any authentication mechanism** by default.

![image](https://github.com/user-attachments/assets/01b0eec3-51fe-4024-ae6c-b21af5f482c4)

To resolve this, you need to include a valid **access token** that was obtained during the **authentication stage** (explained below). This token must be passed in the request headers to ensure that your API call is properly authenticated.


#### ✅ Example with Authentication Token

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
* Replace <your-access-token> with the actual token obtained during authentication.

![image](https://github.com/user-attachments/assets/c4c9861f-822d-4890-8d25-ac9e5a2c6f14)

⚠️ **Important Note:**  
Once you add a participant (e.g., `participant-a`) to `group-1` and later add another participant to the same group, `group-1` will contain **both participants**.This behavior is similar to **adding items to a list** — each API call appends new participants to the group.<br>
Currently, the system **does not support removing participants** from a group or **deleting an existing Partner Group**.<br>
If you need to change the group’s participants, the recommended approach is to **create a new Partner Group** with the correct set of participants.

💡 **Tip: Use Postman Web and Add Your Authentication Token to the Request**

As mentioned above, you can use **Postman Web** to send API requests. Simply copy and paste the API request from the snippet provided in this documentation into Postman, as detailed earlier.

However, to **authenticate your request**, you must include your **authentication token**.  
If you do **not** include the token in Postman, your request will fail with an **authentication error**, just like it would from the command line.

You can copy and paste the API request **without the token** from the snippet provided, since the token will be added separately in Postman.

### 🔐 How to Add the Token in Postman

1. After pasting the API request into the **URL** field.
2. Go to the **Authorization** tab.
3. On the left side, in the **Type** dropdown, select **Bearer Token**.
4. On the right side, paste your token into the **Token** field.

Once added, Postman will automatically include the token in the request headers.

![image gif](https://github.com/user-attachments/assets/1f57602f-59f9-4d7e-81a1-cb718eb51519)

**Note on Authorization Handling**

For API requests made via Postman, the Authorization token is not included directly in the request snippet.

Instead, as described in the section below, you should manually add the token using Postman's Authorization tab.
To use any of the API request snippets:

Copy and paste the request into Postman.

Then follow the instructions below to add the token in the Authorization tab.

If you prefer to run the API request directly from the terminal (without Postman), you can include the token directly in the request headers. This method is also demonstrated later in this documentation.

**Recommended:**
We recommend using Postman Web because it simplifies API request handling and offers a user-friendly interface, especially for non-engineering users.

* Retrieve Participant Group

 You can chack the pariiripant groipe create with your connector or you conetxte in other side or on your side via the apir eauest following  

```bash
curl --location 'https://<your-participant-domain-name>/api/web/participant/group' | jq
```
![image](https://github.com/user-attachments/assets/598e8df9-d7a4-437b-adee-a74b89ab80c0)

### 3. Asset Creation

After creating a **Partner Group**, the next step is to create the **Asset** that represents the data usage report. This Asset will be published to the dataspace and will be discoverable and accessible by participants defined in the associated Partner Group.

The following fields are required when creating an Asset, and they must be defined in the **body of the API request**.

#### 🔹 Mandatory Fields

- `"title"`:  
  A descriptive title for the report.

- `"metadata"`:  
  This is a **required field**, but its **content is optional**.  
  You may leave it empty or use it to include additional descriptive information about the report, such as identifiers, date ranges, or schema versions.  
  This metadata is displayed when participants browse the catalog.

- `"reportType"`:  
  Specifies the type of report, e.g., `"ITEM_REPORT"`. This is used to define the report’s category (e.g., COUNTER reports).
⚠️ **Note:**  
  For now, and within the scope of the PoC, only the following values are supported:  
  - `"ITEM_REPORT"`  
  - `"TITLE_REPORT"`
Make sure to use **exactly** one of these supported values.

  Make sure to use **exactly** one of these supported values.

- `"accessDefinition"`:  
  Refers to the **Partner Group** that is allowed to discover and request access to the report.

- `"url"`:  
  The publicly accessible **web link** to the hosted report (as discussed in the *preparation* section above).

- `"method"`:  
  The HTTP method used to access the report (usually `"GET"`).

- `"headers"`:  
  This is a **required field**, but its **content is optional**. Custom headers required to access the report from the server.  
  This may include values like `Content-Type`, `Accept`, depending on how the report is hosted.  
  If no custom headers are needed, you can still include the field with an empty object `{}`.

#### 🔸 Optional Fields

- **Metadata content**:  
  While the `"metadata"` field itself is mandatory, its contents are fully customizable.  
  You may include any attributes relevant to your report—just ensure they follow valid JSON format.

- **Authorization information**:  
 If the report is protected using an **authorization mechanism** (such as a bearer token), you must provide the necessary credentials so the system can access the report.
For example, you can include the following fields in your API request body:
  
```json
  "authHeaderKey": "Authorization",
  "authCode": "Bearer abc123token"
```

Example Asset Creation Body
```json
{
  // 🔴 Mandatory
  "title": "Monthly Sales Report",

  // 🔴 Mandatory (field itself is required; contents are optional)
  "metadata": {
    // 🟠 Optional metadata content
    "report_id": "TR_B1_2024_UMich",
    "report_type": "TR_B1",
    "publisher": "University of Michigan Press",
    "isbn": "xxxxxx",
    "data_source": "Fulcrum",
    "data_accuracy_level": 3,
    "schema_version": "Release 5.1.0",
    "date_start": "2024-01-01",
    "date_end": "2024-03-31"
  },

  // 🔴 Mandatory
  "reportType": "ITEM_REPORT",

  // 🔴 Mandatory
  "accessDefinition": "allow-friend",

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

Example: API Request with Mandatory Fields Only
Below is an example of a an api request to create a report asset with only the mandatory fields in the request body. The --data section corresponds to the Body tab in Postman.

```bash
curl --location 'https://<your-participant-domain-name>/api/web/report' \
--header 'Content-Type: application/json' \
--data '{
  "title": "ITEM Report Publisher XYZ 1st semester",
  "metadata": {},
  "reportType": "ITEM_REPORT",
  "accessDefinition": "group-1",
  "url": "https://report.oaebudt.think-it.io/report.json",
  "method": "GET",
  "headers": {}
}' | jq
```

Recommended: Adding Metadata to Describe Your Report
While metadata can be empty, it is strongly recommended to include detailed metadata to describe the report for better identification and processing.
Note:
In this example, the report URL is not protected by any authorization mechanism, so authorization fields are absent from the request.

```bash
curl --location 'https://<your-participant-domain-name>/api/web/report' \
--header 'Content-Type: application/json' \
--data '{
  "title": "ITEM Report Publisher XYZ 1st semester",
  "metadata": {
        "report_id": "TR_B1_2024_UMich",
        "report_type": "TR_B1",
        "publisher": "Publisher XYZ",
        "data_accuracy_level": 3,
        "schema_version": "Release 5.1.0",
        "date_start": "2025-01-01",
        "date_end": "2025-06-01"
  },
  "reportType": "ITEM_REPORT",
  "accessDefinition": "group-1",
  "url": "https://report.oaebudt.think-it.io/report.json",
  "method": "GET",
  "headers": {}
}' | jq
```

![image](https://github.com/user-attachments/assets/90ad16ec-9375-4d5b-8547-50add933ea43)
