# Companies House Integration

> ServiceNow Scoped Application — `x_722079_compani_0`  
> PDI Instance: `dev316617.service-now.com`  
> Version: `1.0.0`

---

## Overview

This application integrates ServiceNow with the [UK Companies House public API](https://developer-specs.company-information.service.gov.uk/companies-house-public-data-api/) to automatically retrieve and maintain company registration data and director information.

On each run the flow iterates over all `core_company` records that have a Companies House registration number, calls the API for each one, and upserts the results into two custom tables. No manual data entry is required.

---

## What It Does

- Fetches company profile data (name, status, type, accounts dates) from the Companies House API
- Creates or updates a `companies_house` record per company
- Fetches the active officers list and upserts a `company_director` record for each current director
- Links director records back to both the `companies_house` record and the corresponding `core_company` record
- Safe to re-run — upsert logic prevents duplicate records

---

## Application Details

| Property | Value |
|---|---|
| Application Name | Companies House |
| Scope Prefix | `x_722079_compani_0` |
| Scope Sys ID | `2bcfdb87836f7210da89c765eeaad3dd` |
| Version | 1.0.0 |
| JS Level | ES Latest |
| Runtime Access | Permissive |

---

## Data Model

### `x_722079_compani_0_companies_house` — Companies House

Stores the raw company data retrieved from the API. One record per registered company.

| Field | Column Label | Type | Notes |
|---|---|---|---|
| `company_number` | Company Number | String | **Unique. Display field.** Natural key from the API. |
| `company_name` | Company Name | String | Official registered name (uppercase). |
| `company_status` | Company Status | String | e.g. `active`, `dissolved` |
| `type` | Type | String | Company type code, e.g. `ltd` |
| `last_accounts` | Last Accounts | Date | Date of most recently filed accounts. |
| `next_accounts` | Next Accounts | Date | Deadline for next accounts filing. |
| `last_synced` | Last Synced | String | Timestamp of the most recent successful sync. |
| `sys_id` | Sys ID | GUID | ServiceNow internal identifier. |

---

### `x_722079_compani_0_company_director` — Company Director

Stores active directors per company. Deduplicated on `person_number` + `company`.

| Field | Column Label | Type | Notes |
|---|---|---|---|
| `number` | Number | String | Auto-generated record number (`COM0001xxx`). |
| `name` | Name | String | Reformatted from `SURNAME, Forename` → `Forename SURNAME`. |
| `role` | Role | String | e.g. `director` |
| `appointed_on` | Appointed On | Date | Date appointed to this role. |
| `person_number` | Person Number | String | Companies House unique ID for the individual. Part of dedup key. |
| `company` | Company | Reference → `companies_house` | Part of dedup key. |
| `core_company` | Core Company | Reference → `core_company` | Links director to the internal ServiceNow company record. |
| `sys_id` | Sys ID | GUID | ServiceNow internal identifier. |

---

### `core_company` Extension (OOTB Table)

One custom field added to the standard ServiceNow company table:

| Field | Column Label | Type | Notes |
|---|---|---|---|
| `u_company_number` | Company Number | String | 8-digit Companies House registration number. **Join key** between `core_company` and the `companies_house` table. |

---

### Entity Relationships

```
core_company
  └─ u_company_number  ──►  companies_house.company_number  (1:1)

companies_house
  └─ sys_id  ◄──  company_director.company  (1:many)

company_director
  ├─ company       ──►  companies_house.sys_id
  └─ core_company  ──►  core_company.sys_id

Dedup key: person_number + company
```

---

## Automation

### Flow: Companies House

| Property | Value |
|---|---|
| Internal Name | `companies_house` |
| Sys ID | `f9f0f3178367f210da89c765eeaad399` |
| Status | Draft (v2) |
| Run As | System |
| Trigger | Scheduled |

**Flow steps:**

1. **Look Up Records** — Query `core_company` for all records where `u_company_number` is populated.
2. **For Each** — Iterate over each `core_company` record.
3. **Companies House REST (Company)** *(custom action)* — Call the Company action, passing `u_company_number`. Upserts the `companies_house` record.
4. **Look Up Records** — Query `companies_house` by `company_number` to get the `sys_id`.
5. **For Each** — Iterate over the `companies_house` record(s) found.
6. **Companies House REST (Officers)** *(custom action)* — Call the Officers action, passing `company_number` and the `companies_house` `sys_id`. Upserts `company_director` records.

---

### Action: Companies House REST (Company)

| Property | Value |
|---|---|
| Internal Name | `companies_house_rest` |
| Sys ID | `ec80585b8363b210da89c765eeaad3f3` |
| State | Published |
| Input | `company_number` (String) |
| Input | `company_sys_id` (String) |

**Steps:**
1. **REST Step** — `GET /company/{company_number}` from the Companies House API.
2. **Parse Company** *(Script Step)* — Parses the JSON response body, extracts fields.
3. **Upsert** — Creates or updates the `companies_house` record with parsed values. Sets `last_synced` to the flow run start time.

**Outputs:** `company_number`, `company_name`, `company_status`, `company_type`, `next_accounts_due`, `last_accounts`, `last_synced`

---

### Action: Companies House REST (Officers)

| Property | Value |
|---|---|
| Internal Name | `companies_house_officers` |
| Sys ID | `b65ea87383af3210da89c765eeaad3eb` |
| State | Published |
| Input | `company_number` (String) |
| Input | `company_sys_id` (String — `sys_id` of the `companies_house` record) |

**Steps:**
1. **Look Up Record** — Retrieves the `companies_house` record by `sys_id`.
2. **REST Step** — `GET /company/{company_number}/officers` from the Companies House API.
3. **Process Officers** *(Script Step)* — Parses the officers response and upserts `company_director` records. See [Script Detail](#process-officers-script) below.

**Outputs:** `director_count` (String)

---

## Process Officers Script

### Inputs

| Input | Description |
|---|---|
| `officers_response_body` | Raw JSON string from the Companies House officers endpoint. |
| `company_sys_id` | `sys_id` of the `companies_house` record. |

### Logic

1. **Parse** — `JSON.parse(inputs.officers_response_body)`, extract `body.items`.
2. **Resolve `core_company`** — Two-step GlideRecord lookup:
   - `get()` on `companies_house` using `company_sys_id` → retrieve `company_number`
   - Query `core_company` where `u_company_number = company_number` → retrieve `sys_id`
   - Failures are logged via `gs.warn()` and `core_company` will be blank on that run.
3. **Filter officers** — Only process items where `officer_role === 'director'` **and** `resigned_on` is falsy.
4. **Reformat name** — Split on `', '`: `SURNAME, Forename` → `Forename SURNAME`.
5. **Upsert** — Query `company_director` on `person_number + company`:
   - **Match found** → update `name`, `appointed_on`, `role`, `core_company`
   - **No match** → insert new record with all fields
6. **Output** — Return `directorCount` as string via `outputs.director_count`.

### Current Script

```javascript
(function execute(inputs, outputs) {

    gs.info('officers_response_body = ' + inputs.officers_response_body);

    var body  = JSON.parse(inputs.officers_response_body);
    var items = body.items || [];
    var directorCount = 0;

    var coreCompanySysId = '';
    var chGr = new GlideRecord('x_722079_compani_0_companies_house');
    if (chGr.get(inputs.company_sys_id)) {
        var companyNumber = chGr.getValue('company_number');

        var coreGr = new GlideRecord('core_company');
        coreGr.addQuery('u_company_number', companyNumber);
        coreGr.setLimit(1);
        coreGr.query();
        if (coreGr.next()) {
            coreCompanySysId = coreGr.getUniqueValue();
        } else {
            gs.warn('No core_company found for company_number: ' + companyNumber);
        }
    } else {
        gs.warn('companies_house record not found for sys_id: ' + inputs.company_sys_id);
    }

    for (var i = 0; i < items.length; i++) {
        var officer = items[i];

        if (officer.officer_role === 'director' && !officer.resigned_on) {

            var nameParts   = officer.name.split(', ');
            var displayName = nameParts.length > 1
                ? nameParts[1] + ' ' + nameParts[0]
                : officer.name;

            var gr = new GlideRecord('x_722079_compani_0_company_director');
            gr.addQuery('person_number', officer.person_number);
            gr.addQuery('company', inputs.company_sys_id);
            gr.query();

            if (gr.next()) {
                gr.setValue('name',         displayName);
                gr.setValue('appointed_on', officer.appointed_on || '');
                gr.setValue('role',         officer.officer_role);
                gr.setValue('core_company', coreCompanySysId);
                gr.update();
            } else {
                var newGr = new GlideRecord('x_722079_compani_0_company_director');
                newGr.initialize();
                newGr.setValue('name',          displayName);
                newGr.setValue('appointed_on',  officer.appointed_on || '');
                newGr.setValue('role',          officer.officer_role);
                newGr.setValue('person_number', officer.person_number);
                newGr.setValue('company',       inputs.company_sys_id);
                newGr.setValue('core_company',  coreCompanySysId);
                newGr.insert();
            }

            directorCount++;
        }
    }

    outputs.director_count = directorCount + '';

})(inputs, outputs);
```

---

## External API

| Endpoint | Method | Purpose |
|---|---|---|
| `/company/{company_number}` | GET | Company profile: name, status, type, accounts dates. |
| `/company/{company_number}/officers` | GET | Full officers list (active and resigned). |

API docs: https://developer-specs.company-information.service.gov.uk/companies-house-public-data-api/

---

## Component Reference

| Component | Type | Internal Name / Sys ID |
|---|---|---|
| Companies House | Scoped Application | `2bcfdb87836f7210da89c765eeaad3dd` |
| `companies_house` | Custom Table | `x_722079_compani_0_companies_house` |
| `company_director` | Custom Table | `x_722079_compani_0_company_director` |
| Companies House *(flow)* | Flow Designer Flow | `companies_house` / `f9f0f3178367f210da89c765eeaad399` |
| Companies House REST (Company) | Flow Designer Action | `companies_house_rest` / `ec80585b8363b210da89c765eeaad3f3` |
| Companies House REST (Officers) | Flow Designer Action | `companies_house_officers` / `b65ea87383af3210da89c765eeaad3eb` |

---

## Known Issues & Change Log

### Fixed

| Date | Issue | Resolution |
|---|---|---|
| 17 Mar 2026 | `core_company` blank on all director records | `u_reference_3` (reference field) was replaced by `u_company_number` (string field) on `core_company`. The Process Officers script was still querying the removed field, so `coreCompanySysId` always stayed empty. Fixed by doing a two-step lookup: `companies_house` → `company_number` → `core_company.u_company_number`. |

### Outstanding

- **Resigned directors** — No mechanism to deactivate or flag director records when a director subsequently resigns. A `resigned_on` field and re-sync deactivation logic should be considered.
- **Backfill required** — Records COM0001060–COM0001066 (created 17 Mar 2026 before the fix) have `core_company` blank. These should be updated to `86bf5b5783e3f210da89c765eeaad345` (Specsavers Plymouth Armada Way).
- **Flow is in Draft** — The flow must be activated before it will run in production.
- **No schedule configured** — A trigger schedule or Scheduled Script Execution needs to be set up to automate regular runs.
