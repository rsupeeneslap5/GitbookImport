---
description: >-
  SlapFive has a powerful Application Programming Interface (API) that includes
  webhooks, GET and POST endpoints.
---

# SlapFive API

## Authentication

When making requests to any SlapFive API endpoint, you must include **api-authorization** as a key in the HTTP header, with your **API Key** as the value. To find or generate your API Key, go to your Admin menu and click Client Settings, and scroll down to the **API Keys** section, where you can copy and paste the value that appears, or generate a new one.

## Pagination

For using GET endpoints to retrieve more than 1,000 records, SlapFive recommends using pagination to retrieve 1,000 records at a time. To do this, include the limit and the offset parameters as URL parameters like this:

```
?limit=1000&offset=0
```

or in the body of the request, like this:

```
{
  "limit": 1000,
  "offset": 0
}
```

## Created and Last Updated Dates

The SlapFive API GET endpoints all include the Created Date and Last Updated Date for each record in their response output, like this:

```
{
 "createdAt":"2025-03-06T20:27:45.111289+00:00",
 "updatedAt":"2025-03-06T20:43:45.122277+00:00"
}
```

## Get Records based on Last Updated Dates

You can append GET URLs with these two parameters to get records that have been updated within a certain period:

This gets all records with an updatedAt date since January 1, 2026, or whatever date you insert.

```
...api/api/customers/?since=2026-01-01
```

This gets all records with an updatedAt date within the last 1,000 hours, or whatever hours you insert.

<pre><code><strong>...api/api/customers/?hoursBack=1000
</strong></code></pre>

These parameters are enabled for these objects: Activities, Boards, Companies, Members, Page Views,  Requests, Request Fulfillment Companies/Members, Request Fulfillment Boards, Shares, and Stories.

## Get Specific Fields

You can append GET URLs with the field names of the fields you want returned, rather than return all fields, like this example for pulling Member (customer) fields:

```
...api/api/customers/?fields=fname,lname,title,email
```

You can also specify the names of fields from related objects, like this example for pulling Company information for the Members:

```
...api/api/customers/?fields=fname,lname,title,email,company.name,company.location
```

## Get Data with Role Filters Applied

You can append GET URLs with scope=Role to filter the data returned using the Role Filters for the specified Role. For example, to filter Company data by the filter for the Company entity defined in the Salesforce Role:

```
...api/api/companies?scope=Role:Salesforce%20Company
```

## **Search Members and Companies by Field Values**

You can append the Members and Companies GET URLs with search parameters to return only the records that match. Each parameter name is either a standard field name or a dynamic field label:

* **Standard fields:** use the field’s API name, such as `lname`, `email`, `industry` or `salesforceAccountId`.
* **Dynamic fields:** use the field’s **Label** as shown in Client Settings, such as `Preferred Industry`. Do not use its data name. URL-encode spaces and special characters.

```
...api/api/customers/?lname=Smith
...api/api/customers/?Preferred%20Industry=Healthcare
...api/api/companies/?Tier=Gold
```

Multiple parameters are combined with AND:

```
...api/api/customers/?lname=Smith&Preferred%20Industry=Healthcare
```

**Searching on related records**

To filter Members by fields on their Company, wrap the Company field name or dynamic field label in `company[...]`:

```
...api/api/customers/?company[name]=Acme%20Corp
...api/api/customers/?company[Account%20Tier]=Gold
...api/api/customers/?lname=Smith&company[name]=Acme%20Corp
```

To return Companies that have at least one Member matching a field, wrap the Member field name or dynamic field label in `customers[...]`:

```
...api/api/companies/?customers[email]=jsmith@abcindustries.com
...api/api/companies/?customers[Preferred%20Industry]=Healthcare
```

Bracketed and top-level parameters are always combined with AND.

**Combining with other parameters**

Search parameters can be combined with `limit`, `offset`, `hoursBack`, `fields` and `scope`:

```
...api/api/customers/?lname=Smith&hoursBack=720&fields=fname,lname,email&limit=100&offset=0
```

**Results**

* If no records match, the endpoint returns `200` with an empty array (`[]`), not a `404`.
* **Unrecognized parameters are ignored.** If a parameter name doesn’t match a standard field or a dynamic field label, that criterion is silently dropped and the remaining criteria still apply. A misspelled field name or label therefore returns _more_ records than expected, not fewer. If results look broader than expected, check the spelling and capitalization of each parameter name against Client Settings.

## **Advanced Search for Members and Companies**

For more complex queries, use the POST search endpoints. They support OR logic, comparison operators, and referencing dynamic fields by data name.

Method: POST\
URL: `https://your_company.slapfive.com/api/api/customers/search`\
URL: `https://your_company.slapfive.com/api/api/companies/search`

**Request body**

json

```json
{
  "match": "all",
  "criteria": [
    {
      "field": "email",
      "value": "jsmith@abcindustries.com",
      "operator": "_eq",
      "isDynamicField": false,
      "relatedEntity": null
    }
  ]
}
```

| Parameter                   | Required | Description                                                                                                                                   |
| --------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `match`                     | No       | `all` (default) returns records matching every criterion (AND). `any` returns records matching at least one criterion (OR).                   |
| `criteria`                  | Yes      | Array of conditions.                                                                                                                          |
| `criteria[].field`          | Yes      | A standard field name, or the dynamic field’s **data name** when `isDynamicField` is `true`.                                                  |
| `criteria[].value`          | Yes      | The value to compare against.                                                                                                                 |
| `criteria[].operator`       | No       | Comparison operator. Defaults to `_eq`. See the operators table below.                                                                        |
| `criteria[].isDynamicField` | No       | Set to `true` to target a dynamic field. Defaults to `false`.                                                                                 |
| `criteria[].relatedEntity`  | No       | Set to `company` on a Member search to filter on the Member’s Company, or `customers` on a Company search to filter on the Company’s Members. |

> **Note:** Advanced Search identifies dynamic fields by their **data name** (for example `preferredIndustry`), not by their label. This differs from the GET search, which uses labels. Data names are listed in Get Client Settings under `DynamicFields`.

**Operators**

| Operator       | Meaning                                        |
| -------------- | ---------------------------------------------- |
| `_eq`          | Equals (default)                               |
| `_neq`         | Does not equal                                 |
| `_like`        | Matches a pattern (case-sensitive)             |
| `_ilike`       | Matches a pattern (case-insensitive)           |
| `_gt` / `_gte` | Greater than / greater than or equal to        |
| `_lt` / `_lte` | Less than / less than or equal to              |
| `_in`          | Matches any value in a list                    |
| `_nin`         | Matches no value in a list                     |
| `_is_null`     | Field is empty (`true`) or not empty (`false`) |

If no records match, the endpoint returns `200` with an empty array (`[]`).

**Examples**

Exact match on a standard field:

json

```json
POST /api/api/customers/search
{ "criteria": [ { "field": "email", "value": "jsmith@abcindustries.com" } ] }
```

Members whose Company name matches, case-insensitive:

json

```json
POST /api/api/customers/search
{ "criteria": [ { "field": "name", "value": "Acme Corp", "relatedEntity": "company", "operator": "_ilike" } ] }
```

Members by a dynamic field value:

json

```json
POST /api/api/customers/search
{ "criteria": [ { "field": "personas", "value": "Support", "isDynamicField": true } ] }
```

Members matching either of two values (OR):

json

```json
POST /api/api/customers/search
{
  "match": "any",
  "criteria": [
    { "field": "email", "value": "jsmith@abcindustries.com" },
    { "field": "salesforceContactId", "value": "0031234567890ABC" }
  ]
}
```

Companies by name:

json

```json
POST /api/api/companies/search
{ "criteria": [ { "field": "name", "value": "Acme Corp" } ] }
```

Companies that have a Member with a given email:

json

```json
POST /api/api/companies/search
{ "criteria": [ { "field": "email", "value": "jsmith@abcindustries.com", "relatedEntity": "customers" } ] }
```

**Choosing between GET search and Advanced Search**

|                              | GET search (URL parameters)         | Advanced Search (POST)                          |
| ---------------------------- | ----------------------------------- | ----------------------------------------------- |
| Logic                        | AND only                            | AND or OR                                       |
| Operators                    | Equals only                         | `_eq`, `_ilike`, `_gt`, `_in`, and more         |
| Dynamic fields identified by | Label                               | Data name                                       |
| Unrecognized fields          | Silently ignored                    | _(to confirm)_                                  |
| Best for                     | Quick lookups with a few conditions | Complex queries, partial matches, ranges, lists |

## Available API endpoints

***

### Boards

#### Get all Boards

This API returns all Boards in an array, with the Board Name and Board ID.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/boards/

#### Get Boards created or changed in last XX hours

This returns Boards that have been created or changed within the specified number of hours.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/boards/?hoursBack=XX

#### Get specific Board and its Stories

This API accepts a Board ID as parameter and returns that Board along with all the Stories on that Board. The Stories are returned with all the data about the Customer who contributed the Story.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/boards/\<boardID>

#### Webhook for new or changed Board

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Board is created/updated
'webhook_id': 'board'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Board

If a Board record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/boards/\
Required: id OR name.\
storyIds: passing storyIds will remove all currently attached Stories from the Board and add the Stories that correspond to the storyIds in the order in which they are provided in the array.\
\
**Sample JSON request data:**

```
{
"id":"cjy4vfgam01eq8357x44uihd3",
"name":"Customer Success Story for IGM",
"templateId":"cjy4vfgam01eo0197xg4uihd3",
"headline":"IGM transforms its customer experience with help from Sandbox",
"tagline":"Success Story",
"body":"This is a sentence or two of text.",
"boardImageUrl":"https://www.anyimageurl.com",
"customUrl":"https://sandbox.slapfive.com/b/435gdfw34/IGM",
"ctaHead":"See Sandbox in Action",
"ctaCopy":"This is a sentence or two of text.",
"ctaLink":"https://sandbox.com/demo",
"ctaLinkText":"Sign up for a demo",
"ctaImageUrl":"https://www.anyimageurl.com",
"allow_access_via_mcp":true,
"tags":"Large, Medium",
"activityTypeOnView_id":"cjy4vfgam01eq8357xg4uihd3",
"howToUse":"This is a sentence or two of text.",
"useAtStages":"Qualification",
"tokenAccessOnly":"true",
"tokenAccessForcedExpirationDays":"2",
"usePreMessage":"true",
"preMessageText":"This is a sentence or two of text.",
"preMessageButtonText":"Agree",
"usePreMessageReceipt":"true",
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"customFieldData": [
   "showInSalesforce":"Yes",
   "showInHighSpot":"No"
   ],
"storyIds": [
   "cmjbkaj2x1acw0own4vcoctig",
   "cmj8fbziv09yo0ps66kmzcnbf",
   "cmj8f829u09vj0ospaq0tfasm"
   ]
}
```

**Sample JSON output:**

```
{
"board": {
     "id": "cjy4vfgam01eo0197xg4uihd3"
     }
}
```

#### Delete Board

Delete a Board record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/boards/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Stories

#### Get all Stories

This API returns all Stories, in an array, with all the information from the Story and the Customer who contributed the Story.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/stories/

#### Get Stories created or changed in last XX hours

This API returns Stories that have been created or changed within the specified number of hours.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/stories/?hoursBack=XX

#### Get specific Story

This API accepts a Story ID as parameter and returns that Story with all the data about the Customer who contributed the Story.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/stories/\<storyID>

#### Webhook for new or changed Story

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
 'webhook_url': the URL that the webhook calls when a Story is created/updated
 'webhook_id': 'story'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
 'webhook_url': the URL that was subscribed
}
```

#### Create or update Story

If a Story record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/stories/\
Required for updating a Story:\
&#x20;    id\
Required for creating a new Story: \
&#x20;    customerId OR customerEmail,\
&#x20;    promptId\
&#x20;    type (if media is provided, type will be determined from the media)\
\
**Sample JSON request data:**

<pre><code>{
"id":"cjy4vfgam01eq8357xg44ihd3",
"customerId":"cjy4vfgam01eo0197xg4uihd3",
"customerEmail":"customer@company.com",
"promptId":"cjy4vfgam01eo0197xg4uihd3",
"type":"Video",
"url":"https://sandbox.com/asdfsadf",
"label":"What is your favorite thing about Sandbox?",
"text":"See Sandbox in Action",
"summary":"This is sentences of text.",
"transcript":"This is sentences of text.",
"permission":"",
"reviewStatus":"Released",
"source":"Customer interview",
"sourceUrl":"https://slapfive.slapfive.com/sdfsdf",
"tags": [
            "Qualification",
            "Tag 2"
        ],    
"language":"English",
"allow_access_via_mcp":true,
"aiPublishEnabled": true,
"aiPublishedAt": "2026-11-30T18:34:51.676+00:00",
"aiSummary": "AI Summary text",
"aiTopics": [
            "Topic 1",
            "Topic 2"
        ],
<strong>"journeyQuestionIds": [
</strong>            "CV01.04",
            "CV02.04"
        ],
"capturedByUserId":"cjy4vfgam01eo0197xg4uihd3",
"capturedByUserEmail":"user@company.com",
"capturedDate":"2026-11-23T00:00:00.000000+00:00",
"nextReviewDate":"2027-11-23T00:00:00.000000+00:00",
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"media": {
    "url": "https://mediaFileUrl",
    "label": "Media label",
    "transcription": "Transcription text",
    "companyAttachment_id": "cmhdx4r1d00th0os6coae28i5"
    }
}
</code></pre>

**Sample JSON output:**

```
{
"story": {
     "id": "cjy4vfgam01eo0197xg4uihd3"
     }
}
```

#### Delete Story

Delete a Story record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/stories/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Assets

#### Create or update Asset

If an Asset record exists with the id, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/assets/\
Required for updating an Asset:\
&#x20;    id\
Required for creating a new Asset: \
&#x20;    url

```
{
"id":"cjy4vfgam01e23257xg44ihd3",
"url":"https://sandbox.com/asdfsadf",
"filename":"ABC Company.pdf",             // optional to override the detected filename
"label":"ABC Company Case Study",
"visibility":"Public",                    // Public or Private
"tags":"",
"transcription":"This is the transcription of the file",
"companyAttachment_id":"",
"memberAttachment_id":""
}
```

#### Create or update Assets in Bulk

Use the same input fields and rules, but pass multiple objects within an array. The maximum body array size is 1000.

***

### Members

#### Get all Members

Method: GET\
URL: https://your\_company.slapfive.com/api/api/customers/

#### Get Members created or changed in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/customers/?hoursBack=XX

#### Get a specific Member by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/customers/\<memberID>

#### Get a specific Member by Email Address

Method: GET\
URL: https://your\_company.slapfive.com/api/api/customers/\<email>

#### **Search Members by field values**

Method: GET\
URL: `https://your_company.slapfive.com/api/api/customers/?<field>=<value>`

Returns all Members matching the criteria. Use standard Member field names, Member dynamic field labels, or `company[...]` to filter by the Member’s Company. See [_Search Members and Companies by Field Values_](slapfive-api.md#search-members-and-companies-by-field-values) for details.

```
...api/api/customers/?fname=Jeff
...api/api/customers/?Community%20Member%3F=true
...api/api/customers/?company[Tier]=Enterprise
```

For OR logic, partial matches, or comparison operators, use Advanced Search: POST /api/api/customers/search. See [_Advanced Search for Members and Companies_](slapfive-api.md#advanced-search-for-members-and-companies).

#### Webhook for new or changed Member

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
 'webhook_url': the URL that the webhook calls when a Member is created/updated
 'webhook_id': 'member'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

<pre><code>{
<strong> 'webhook_url': the URL that was subscribed
</strong>}
</code></pre>

#### Create or update Member

If a Member record exists with the id, email or salesforceContactId provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/customers/\
Required for updating a Member: id OR email OR salesforceContactId.\
Required for creating new Member: email, fname, lname, companyName.\
Required for updating the Member's salesforceContactId: id, new salesforceContactId.

Logic for associating Member with Company:

* If the companyName and/or companySalesforceAccountId MATCH either of those values for the Company that the Member currently belongs to, keep the Member attached to that Company.
* If the companyName and/or companySalesforceAccountId DO NOT MATCH either of those values for the Company that the Member currently belongs to, but MATCH another Company, associate the Member with that matching Company.
* If the companyName and/or companySalesforceAccountId DO NOT MATCH either of those values for the Company that the Member currently belongs to, and DO NOT MATCH another Company, create a new Company and associate the Member with that new Company.

**Sample JSON request data:**

```
{
"id":"cmhdx4r1w00ti0os6hqs486wv",
"email":"jsmith@abcindustries.com",
"fname":"Joseph",
"lname":"Smith",
"companyName":"ABC Industries",
"phone":"616.765.6787",
"phoneCountryCode":"US",
"title":"VP of Marketing",
"functionalRole":"Marketing",
"avatarImageUrl":"https://www.anyimageurl.com",
"activityTypesWillingToDo": [
      "Speak with an industry analyst", "Take a Reference call", "Network with peers"
   ]                         // add these Activity Types to the ATWD
"activityTypesWillingToDoWithLimits": [
      {"name": "Take a Reference Call", "limit": 3},
      {"name": "Case Study", "limit": 1}
   ],
"activityTypesWillingToDoReplace": [
      "Speak with an industry analyst", "Take a Reference call", "Network with peers"
   ]                         // set ATWDs to only these Activity Types, remove the rest
"activityTypesWillingToDoReplace": []                  // removes all ATWDs   
"linkedInUrl":"https://www.linkedin.com/in/josephsmith/",
"twitterHandle":"@joejoesmitty",
"salesforceContactId":"4GH876JhG9765763",
"type":"Client",
"trustedContacts":"joesmith@abc.com, bettyjones@xyz.com",
"activeStatus":"Active",
"inviteStatus":"Member",
"allow_access_via_mcp":true,
"engagementNote":"This text is added to the bottom of the Engagement Note field",
"engagementNoteReplace":"This text replaces what is in the engagementNote field.",
"nominatedBy":"Fred Johnson",
"nominatedDate":"",
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"attachments": [
    { 
       "url": "https://mysite.com/filename.pdf",
       "label": "Agreement"
    }
  ],
"companyActiveStatus":"Active",
"companyProgramStatus":"Member",
"companyDescription":"Global Manufacturing company",
"companyLogoUrl":"https://www.anyimageurl.com",
"companyPermissions": [
  "These are the permissions that have been explicitely granted",
  "Name Drop"
  ] 
"companyPermissions_denied": [
  "These are the permissions that the company has explicitely denied"
  ] 
"companyPermissions_unknown": [
  "These are the permissions that have not been explicitely granted or denied"
  ] 
"companySize":"100-500 employees",
"companyIndustry":"Computer Software",
"companyLocation":"Boston, MA",
"companySince":"July 2016",
"companyProductsOwned":"Product A, Product B, Product C",
"companyCompetitorsReplaced":"Competitor X",
"companyBusinessGoals":"World Domination and hyper-growth",
"companyEngagementNotes": "This text is added to the bottom of the Engagement Notes field",
"companyEngagementNotesReplace": "This text replaces what is in the Engagement Notes field",
"companySalesforceAccountId":"4GH876JhG9765763",
"companyTrustedContacts":"joesmith@abc.com, bettyjones@xyz.com",
"companyDynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // PICKMANY dynamic fields
           "Value1",
           "Value2"
       ]
    }
}
```

**Sample JSON output:**

```
{
"customer": {
     "id": "cjy4vfgam01eo0197xg4uihd3"
     }
}
```

#### Create or update Members in Bulk

Use the same input fields and rules, but pass multiple objects within an array. The maximum body array size is 1000.

#### Delete Member

Delete a Member record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/customers/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Companies

#### Get all Companies

Method: GET\
URL: https://your\_company.slapfive.com/api/api/companies/\
By default, this endpoint gets Companies changed in the last 24 hours. To also get Companies changed more than 24 hours ago, append the URL with /?hoursBack=XX as described in [Get Companies That Have Been Created or Changed in the Last XX Hours](https://www.slapfive.com/api/#getnewchangedcompanies).

#### Get a specific Company by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/companies/\<id>

#### Get Companies created or changed in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/companies/?hoursBack=XX

#### **Search Companies by field values**

Method: GET\
URL: `https://your_company.slapfive.com/api/api/companies/?<field>=<value>`

Returns all Companies matching the criteria. Use standard Company field names, Company dynamic field labels, or `customers[...]` to return Companies with a matching Member. See _Search Members and Companies by Field Values_ for details.

```
...api/api/companies/?industry=Manufacturing
...api/api/companies/?Tier=Gold
...api/api/companies/?customers[email]=jsmith@abcindustries.com
```

For OR logic, partial matches, or comparison operators, use **Advanced Search**: `POST /api/api/companies/search`. See [_Advanced Search for Members and Companies_](slapfive-api.md#advanced-search-for-members-and-companies).

#### Webhook for new or changed Company

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
 'webhook_url': the URL that the webhook calls when a Company is created/updated
 'webhook_id': 'company'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
 'webhook_url': the URL that was subscribed
}
```

#### Create or update Company

If a Company record exists with the name or salesforceAccountId provided, it updates that record, otherwise it creates a new record. In either case it returns the Company ID.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/companies/\
Required for updating a Company: name OR salesforceAccountId\
Required for creating new Company: name\
Required for updating the Company's name: id, new name.\
Required for updating the Company's salesforceAccountId: id, new salesforceAccountId.

**Sample JSON request data:**

```
{
"id":"cmjso15j1001k0osw6jau3a4r",
"name": "ABC Company",
"description": "Large Manufacturing Company",
"logoUrl":"https://www.anyimageurl.com",
"size": "100 employees",
"industry": "Manufacturing",
"location": "Houston, TX",
"since": "1995",
"productsOwned": "Product A",
"competitorsReplaced": "Competitor A",
"businessGoals": "Make more money",
"salesforceAccountId": "456hg45kj64j25332",
"matchingField1": "Texas",
"matchingField2": "",
"matchingField3": "",
"engagementNotes": "This text is added to the bottom of the Engagement Notes field",
"engagementNotesReplace": "This text replaces whatever is in the Engagement Notes field",
"activeStatus": "Active",
"programStatus": "Member",
"allow_access_via_mcp":true,
"trustedContacts": "joesmith@abc.com, bettyjones@xyz.com",
"anonymizedName": "",
"permissions": [
  "These are the permissions that have been explicitely granted",
  "Name Drop"
  ] 
"permissions_denied": [
  "These are the permissions that the company has explicitely denied"
  ] 
"permissions_unknown": [
  "These are the permissions that have not been explicitely granted or denied",
  "Name Drop"
  ] 
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"attachments": [
    { 
       "url": "https://mysite.com/filename.pdf",
       "label": "Agreement"
    }
  ]
}
```

**Sample JSON output:**

```
{
"company": {
     "id": "cjy4vfgam01eo0197xg4uihd3"
     }
}
```

#### Create or update Companies in Bulk

Use the same input fields and rules, but pass multiple objects within an array. The maximum body array size is 1000.

#### Delete Company

Delete a Company record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/companies/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Activities

#### Get all Activities

Method: GET\
URL: https://your\_company.slapfive.com/api/api/activityLogs/

#### Get a specific Activity by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/activityLogs/\<id>

#### Get Activities created or changed in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/activityLogs/?hoursBack=XX

#### Webhook for new or changed Activity

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
 'webhook_url': the URL that the webhook calls when an Activity is created/updated
 'webhook_id': 'activityLog'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
 'webhook_url': the URL that was subscribed
}
```

#### Create or update Activity

If an Activity record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/activity/\
Required for creating new Activity: email or customerId, activityName, date\
Required for updating Activity: id

**Sample JSON request data:**

```
{
"id":"sd234gsd432353f4v43534",
"customerId":"ckww22x5o00w70hr78mjp2i1s",
"email":"jsmith@abcindustries.com",
"activityName":"Speak at a conference",
"date":"2026-06-12 12:00:00",
"notes":"Spoke on customer panel at ABC Customer Conference",
"customPoints":400,
"points_override_mode":true,
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    }
}
```

**Sample JSON output:**

```
{
"status": "ok",
"message": “added activity type ‘Speak at a conference’ to John Smith”
}
```

#### Create or update Activities in Bulk

Use the same input fields and rules, but pass multiple objects within an array. The maximum body array size is 1000.

#### Delete Activity

Delete an Activity record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/activity/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Requests

#### Get Requests updated in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requests/?hoursBack=XX

#### Get Requests fulfilled in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requests/?fulfillmentHoursBack=XX

#### Get a specific Request by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requests/\<id>

#### Webhook for new or changed Request

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Request is created/updated
'webhook_id': 'request'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Request

If a Request record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/requests/\
Required: needDescription, needByDate\
\
**Sample JSON request data:**

```
{
"id": "53k3kj6322k45k3224",
"needDescription": "2 manufacturing customers in EMEA using product X",
"needFor": "Big Company sales opportunity",
"activityType": "Take a reference call",
"needByDate": "2026-04-29",
"requestDate": "2026-04-20",
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"requesterEmail": "bill@slapfive.com",
"requesterName": "Bill Salesguy",
"requester_external_id": "48j3j3k54hj3"      // UserID from CRM
"team": "Sales",
"requestStatus": "New",
"fulfillmentDate": "",
"assignedTo": "dana@slapfive.com",
"note": "This is the note field.",
"opportunityId": "006Hs000009ABCDEF",
"opportunity": {
     "opportunity_id": "006Hs000009ABCDEF",
     "name": "ACME Corp - Enterprise Deal Q2",
     "description": "New enterprise expansion opportunity",
     "url": "https://acme.my.salesforce.com/006Hs000009ABCDEF",
     "stage": "Negotiation/Review",
     "amount": 450000,
     "is_closed": false,
     "is_won": false,
     "close_date": "2026-06-30",
     "crm_type": "Salesforce",
     "external_account_id": "001dfsdfgdfgdf",
     "dynamicFields": {
       "fieldName1": "value",
       "fieldName2":"value",
       "fieldName3": [                      // PICKMANY dynamic field values
           "Value1",
           "Value2"
           ]
       },
     },
"preferredCustomers":"IBM, Cisco",
"archived":false
}
```

**Sample JSON output:**

```
{
"request": {
     "id": "cjy4vfggds534397xg4uihd3",
     "number": "455"
     }
}
```

#### Delete Request

Delete a Request record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/requests/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Fulfillment Members/Companies

#### Get all Fulfillment Members/Companies

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentMembers/

#### Get Fulfillment Members/Companies for a Request

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentMembers/\<requestID>

#### Get Fulfillment Members/Companies created/changed in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentMembers/?hoursBack=XX

#### Get specific Fulfillment Member/Company by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentMembers/\<id>

#### Webhook for new or changed Fulfillment Member/Company

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Fulfillment Member is created/updated
'webhook_id': 'fulfillmentMember'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Fulfillment Member/Company

If a Request Fulfillment Member record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentCustomers/\
Required for creating new Fulfillment Member/Company: \
&#x20;   request\_number or request\_id;\
&#x20;   customer\_email, customer\_id, or customer\_salesforceContactId;\
&#x20;   company\_name, company\_id, or company\_salesforceAccountId;\
Required for updating Fulfillment Member/Company: id

**Sample JSON request data:**

```
{
"id": "53k3kj6322k45k3224",
"request_Number": "223",
"request_Id": "",
"activityType_name": "Take a reference call",
"needByDate": "2026-04-29",
"customer_id":"5jjfg834kjjsojeruweg",
"customer_email": "fred@bigcompany.com",
"customer_salesforceContactId": "456hg45kj64j25332",
"company_id":"asdf7sd6fs6adf6asf6",
"company_name": "Big Company",
"company_salesforceAccountId": "456hg45kj64j25332",
"assignedTo_email": "dana@slapfive.com",
"statusChange_status": "Asked",
"statusChange_statusChangeDate": "2026-04-29",
"note":"IBM, Cisco",
"dynamicFields": {
      "fieldName1": "value",
      "fieldName2":"value",
      "fieldName3": [                      // replaces PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsAdd": {
      "fieldName1": [                      // adds PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    },
"dynamicFieldsDelete": {
      "fieldName1": [                      // deletes PICKMANY dynamic field values
           "Value1",
           "Value2"
       ]
    }
}
```

**Sample JSON output:**

```
{
"requestFulfillmentMember": {
     "id": "cjy4vfggds534397xg4uihd3"
     }
}
```

***

### Fulfillment Boards

#### Get all Fulfillment Boards

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentBoards/

#### Get Fulfillment Boards for a Request

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentBoards/\<requestID>

#### Get Fulfillment Boards created/changed in last XX hours

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentBoards/?hoursBack=XX

#### Get specific Fulfillment Board by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/requestFulfillmentBoards/\<id>

#### Webhook for new or changed Fulfillment Board

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Fulfillment Board is created/updated
'webhook_id': 'fulfillmentBoard'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

{\
‘webhook\_url’: the URL that was subscribed\
}

***

### Referrals

#### Get all Referrals

Method: GET\
URL: https://your\_company.slapfive.com/api/api/referrals/

#### Get specific Referral by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/referrals/\<id>

#### Webhook for new or changed Referral

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Referral is created/updated
'webhook_id': 'referral'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Referral

If a Referral record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/referrals/\
Required: \
\
**Sample JSON request data:**

```
{
"id": "53k3kj6322k45k3224",
"referredByCustomerId": "",               // Referrer's id or email
"prospectCustomerId": "",                 // Referral is existing Member
       - OR -
"prospectCustomer": {                     // Create new Member for Referral
  "email": "bob@prospect.com",
  "firstName": "Bob",
  "lastName": "Jones",
  "name": "Bob Jones",
  "title": "VP of Sales",
  "companyName": "Prospect Inc"
 },
"opportunity_id": "",                // Referral is for an existing SlapFive Opportunity
        - OR -
"opportunity": {                     // Create a new SlapFive Opportunit for CRM Opp
  "opportunity_id": "006ABC123",
  "name": "Prospect Inc - Enterprise",
  "description": "Enterprise deal sourced from customer referral",
  "url": "https://mycompany.lightning.force.com/006ABC123",
  "stage": "Negotiation",
  "amount": 150000,
  "is_closed": false,
  "is_won": false,
  "close_date": "2026-09-30",
  "crm_type": "salesforce",
  "external_account_id": "001ABC789",
  "type": "New Business",
  "lead_source": "Referral",
  "dynamicFields": {
    "fieldName1": "value",
    "fieldName2":"value",
  },
"referral_date": "2026-04-29",
"referral_reason": "Great fit for our enterprise plan",
"reward_or_recognition": "$500 gift card",
"status": "pending",
"external_referral_contact_id": "003ABC456",
"external_referral_account_id": "001ABC789",
"external_lead_id": "",
"crm_type": "salesforce"
}
```

***

### Campaigns

#### Get all Campaigns

Method: GET\
URL: https://your\_company.slapfive.com/api/api/campaigns/

#### Get specific Campaign by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/campaigns/\<id>

#### Webhook for new or changed Campaign

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Campaign is created/updated
'webhook_id': 'campaign'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

***

### Campaign Items

#### Get all Campaign Items for a Campaign

Method: GET\
URL: https://your\_company.slapfive.com/api/api/campaigns/\<campaignId>/items

#### Get specific Campaign Item

Method: GET\
URL: https://your\_company.slapfive.com/api/api/campaign-items/\<id>

#### Webhook for new or changed Campaign Item

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Campaign Item is created/updated
'webhook_id': 'campaignItem'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Campaign Item

If a Campaign Item record exists for the id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/campaigns/\<campaignId>/items/\
Required URL Parameter: campaignId\
Required Body Parameters: the object "entities" with name/value pairs in which the name is the Campaign Column Label.

**Sample JSON request data:**

```
{
    "id": "cmklm6ojn0c5a0oqzctvu3vtg",
    "entities": {
      "Advocate Name": "habington@pepsico.com",
      "Assigned To": "jeff@slapfive.com",
      "Comments": "this is another note"
  }
}
```

#### Create or update Campaign Items in Bulk

Method: POST\
URL: https://your\_company.slapfive.com/api/api/campaigns/\<campaignId>/items/bulk\
Required URL Parameter: campaignId\
Required Body Parameters: the object "entities" with name/value pairs in which the name is the Campaign Column Label.

**To get Campaign Column Labels to use as entities:**

```
 GET https://your_company.slapfive.com/api/api/campaigns/<campaignId>/bucket-configs
```

**URL Parameters:**

<table data-header-hidden><thead><tr><th width="140.7777099609375">Parameter</th><th width="121.7777099609375">Type</th><th width="101.22216796875"></th><th></th></tr></thead><tbody><tr><td>Parameter</td><td>Type</td><td>Required</td><td>Description</td></tr><tr><td><code>id</code></td><td>string</td><td>Yes</td><td>Campaign ID</td></tr><tr><td><code>batchSize</code></td><td>integer, <br>1–100</td><td>No</td><td>Items the server processes per internal chunk. Default 25. Results are the same for any value.</td></tr><tr><td><code>matchBy</code></td><td>string</td><td>No</td><td>Comma-separated Campaign Column Labels used as the upsert key when an item has no <code>id</code>, for example <code>Member</code> or <code>Member,Company</code>. Labels must match exactly, including case.</td></tr></tbody></table>

**Sample JSON request data:**

```
[
  {
    "id": "clx1a2b3c0001abcd1234efgh",          // if updating existing Campaign Item
    "entities": {
      "Member": "jane@acme.com",
      "Company": "Acme Corp",
      "Status": "Invited"
    }
  },
  {
    "id": "clx1a2b3c0002abcd1234efgh",
    "entities": {
      "Member": "sam@globex.com",
      "Company": "Globex Inc"
    }
  }
]
```

**Response:**

A request that passes the checks under Request errors returns `200` with one result per item, in the order sent.

<table data-header-hidden><thead><tr><th width="148.6666259765625"></th><th width="171.6666259765625"></th><th></th></tr></thead><tbody><tr><td>Field</td><td>Type</td><td>Description</td></tr><tr><td><code>index</code></td><td>integer</td><td>Position of the item in the request array, starting at 0.</td></tr><tr><td><code>id</code></td><td>string or null</td><td>ID of the inserted or updated item. On failure, the <code>id</code> you sent, or <code>null</code>.</td></tr><tr><td><code>success</code></td><td>string or <code>false</code></td><td><code>"inserted"</code> or <code>"updated"</code>, or <code>false</code> if the item failed.</td></tr><tr><td><code>error</code></td><td>string</td><td>Only on failures. The reason the item failed.</td></tr></tbody></table>

A `200` doesn't mean every item succeeded. Check each result's `success`.

***

### Content Shares

#### Get all Content Shares

Method: GET\
URL: https://your\_company.slapfive.com/api/api/shares/

#### Get a specific Content Share by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/shares/\<id>

#### Webhook for new Content Share

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when content is shared
'webhook_id': 'share'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Delete Content Share

Delete a Content Share record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/shares/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Content Views

#### Get all Content Views

Method: GET\
URL: https://your\_company.slapfive.com/api/api/pageViews/

#### Get a specific Content View by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/pageViews/\<id>

#### Webhook for new Content View

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when content is viewed
'webhook_id': 'pageView'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Delete Content View

Delete a Content View record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/pageViews/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

***

### Surveys & Prompts

#### Get all Survey/Prompt Invitations & Responses

Method: GET\
URL: https://your\_company.slapfive.com/api/api/promptIInvitation/

#### Get all Survey/Prompt Invitations & Responses by Status

Method: GET\
URL: https://your\_company.slapfive.com/api/api/promptInvitation/?status=completed,declined

Optional Parameters: any combination of comma-separated status values:

```
status=sent,accessed,in_progress,completed,abandoned,declined
```

#### Get a specific Survey/Prompt Invitation & Response by InvitationID, SurveyID, or PromptID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/promptInvitation/\<id>

#### Get all Prompts

Method: GET\
URL: https://your\_company.slapfive.com/api/api/prompts/

#### Get a specific Prompt by ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/prompts/\<id>

#### Send a Prompt

Method: POST\
URL: https://your\_company.slapfive.com/api/api/sendPrompt

Required parameters: customerId, promptId or promptGroupId\
Optional parameters: customGreeting, customSubject

#### Delete Prompt

Delete a Prompt record by id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/prompts/delete

**Sample JSON request data:**

```postman_json
{
  "ids": ["cmoc5omsq6vf345rq1nt4bepe", "cmoc635xn6s600mvag0ehajlp"]
} 
```

#### Webhook for Survey/Prompt Sent/Responded to

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when a Survey/Prompt is sent/responded to
'webhook_id': 'promptInvitation'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

***

### Opportunities

#### Get all Opportunities

Method: GET\
URL: https://your\_company.slapfive.com/api/api/opportunities/

#### Get a specific Opportunity by internal ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/opportunities/\<id>

#### Get a specific Opportunity by CRM opportunity ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/opportunities/\<opportunity\_id>

#### Webhook for New or Changed Opportunity

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when an Opportunity is created or changed
'webhook_id': 'opportunityUpdates'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Create or update Opportunity

If an Opportunity record exists for the id or opportunity\_id provided, it updates that record, otherwise it creates a new record. In either case it returns the id.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/opportunities/\
\
**Sample JSON request data:**

```
{
    "id":"c54g9dfgjlksgdfjlksdfgjsd",
    "opportunity_id": "123456789",
    "name": "Frisco Software - Enterprise License 2",
    "description": "This is the description",
    "url": "https://frisco.salesforce.com/opportunity/123456789",
    "stage": "Qualification",
    "amount": 100000,
    "is_closed": false,
    "is_won": false,
    "close_date": null,
    "crm_type": "salesforce",
    "external_account_id": null,
    "type": "New Business",
    "lead_source": "Customer Referral",
    "externalContacts": []
}
```

**Sample JSON output:**

```
{
"opportunity": {
     "id": "cjy4vfggds534397xg4uihd3"
     }
}
```

***

### Influence Events & Activities

#### Get all Influence Events

Method: GET\
URL: https://your\_company.slapfive.com/api/api/influence-events/

#### Get a specific Influence Event by internal ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/influence-events/\<id>

#### Webhook for New or Changed Influence Events

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when an Opportunity is created or changed
'webhook_id': 'influenceEvent'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

#### Get all Influence Activities

Method: GET\
URL: https://your\_company.slapfive.com/api/api/influence-activities/

#### Get a specific Influence Activity by internal ID

Method: GET\
URL: https://your\_company.slapfive.com/api/api/influence-activities/\<id>

#### Webhook for New or Changed Influence Activity

**Subscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/subscribe

body:&#x20;

```
{
'webhook_url': the URL that the webhook calls when an Opportunity is created or changed
'webhook_id': 'influenceActivity'
}
```

**Unsubscribe:**

Method: POST\
URL: https://slapfive.slapfive.com/api/webhooks/unsubscribe

body:&#x20;

```
{
'webhook_url': the URL that was subscribed
}
```

***

### Client Settings

#### Get Client Settings

Use this endpoint to retrieve Activity Types & Scores, Dynamic Fields, and other Client Settings.

Method: GET\
URL: https://your\_company.slapfive.com/api/api/client

#### Create or Update Activity Types

If an Activity Type record exists for the id provided, it updates that record, otherwise it creates a new record.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/activity-types/\
Required: \
&#x20;   name OR id\
\
**Sample JSON request data:**

```
[
   {
      "id": "cmjx1gxlz0guv0oqz5zj4ghyh",
      "name": "Take a Reference Call",
      "activityCategory": "Advocacy",
      "activityCategory_id": "id",
      "points": 100;
      "includeOnRequestForm": true,
      "allowBonusOptions": false,
      "parent": "Reference Activities",
      "parent_id": "id"
   }
]
```

**Sample JSON output:**

```
[
   {
       "id": "cmjx1gxlz0guv0oqz5zjmghyh",
       "name": "Case Study Interview",
       "points": 100,
       "includeOnRequestForm": true,
       "allowBonusOptions": false,
       "parent_id": null,
       "activityCategory_id": null,
       "__typename": "ActivityType",
       "success": "inserted"
   }
]
```

### Create or Update Dynamic Fields

If a Dynamic Field record exists for the id provided, it updates that record, otherwise it creates a new record.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/dynamic-fields\
Required for creating new Dynamic Field: label, type, entity\
\
**Sample JSON request data:**

```
{
  "id": "cmabc123xyz0001",
  "label": "Account Tier",
  "type": "PICKONE",
  "entity": "COMPANY",
  "data_name": "accountTier",                   // let the API generate from the label
  "description": "Salesforce Account Tier",
  "required": false,
  "flag": true,
  "sort": 0,
  "num_use_thousands_sep": false,
  "num_decimal_places": null,
  "num_currency_symbol": null,
  "override_type": false,
  "dynamicFieldPickListValues": ["Gold", "Silver", "Bronze"]
}
```

**Sample JSON output:**

```
{
    "id": "cmupnxqpg18zp0lrgdf23g91p",
    "label": "Account Tier",
    "data_name": "accountTier",
    "type": "PICKONE",
    "entity_name": "COMPANY",
    "description": "Salesforce Account Tier",
    "required": false,
    "flag": true,
    "sort": 0,
    "num_currency_symbol": null,
    "num_decimal_places": null,
    "num_use_thousands_sep": false,
    "dynamicFieldPickListValues": [
        {
            "id": "cmupnxqqg18zq0lrxb1lo8e27",
            "name": "Gold",
            "order": 0
        },
        {
            "id": "cmupnxqqg18zr0lrxgbdxa1g7",
            "name": "Silver",
            "order": 1
        },
        {
            "id": "cmupnxqqg18zs0lrxb699bwmd",
            "name": "Bronze",
            "order": 2
        }
    ]
}
```

### Create or Update Dynamic Field Picklist Values

If a Picklist value record exists for the id provided, it updates that record, otherwise it creates a new record.

Method: POST\
URL: https://your\_company.slapfive.com/api/api/dynamic-fields/**:fieldId**/picklist-values/\
To get the :fieldId, use the [Get Client Settings](https://docs.slapfive.com/customizations/slapfive-api#get-client-settings) endpoint.\
Required: \
&#x20;   name OR id\
\
**Sample JSON request data:**

```
[
   {
      "id": "cmjx360k90hh60ps14ebm31fw",
      "name": "Value 1",
      "order": 10
   },
   {
      "name": "Value 2",
      "order": 12
   }
]
```

**Sample JSON output:**

```
[
   {
      "id": "cmjx360k90hh60ps14ebm31fw",
      "name": "Value 1",
      "order": 10,
      "dynamic_field_id": "cleolm2ye000d3bahwyf3klm0",
      "__typename": "DynamicFieldPickListValue",
      "success": "inserted",
      "index": 0
   },
   {
      "id": "cmjx360k70hh50ps17f490xmw",
      "name": "Value 2",
      "order": 12,
      "dynamic_field_id": "cleolm2ye000d3bahwyf3klm0",
      "__typename": "DynamicFieldPickListValue",
      "success": "inserted",
      "index": 1
   }
]
```

### Prompt the SlapFive AI Assistant

Prompt the AI Assistant and get a response.

Method: POST\
URL: https://your\_company.slapfive.com/api/ai/assistant/\
Required: \
&#x20;   message\
\
**Sample JSON request data:**

```
{
      "message": "Your AI Assistant Prompt",      
}
```

\
**Sample JSON output:**

```
{
       "text": "This is the response to the AI Assistant Prompt",
       "usage": {}
}
```

### Audit Log API for SIEM Integration

[Click here to view details for this endpoint.](slapfive-api.md#audit-log-api-for-siem-integration)
