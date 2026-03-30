# Database Schema Visualization

Schema snapshot: 2026-02-03 · 104 tables

---

## Domain Overview

The schema covers 6 main domains:

| Domain | Key Tables |
|--------|-----------|
| **Identity & Org** | organizations, groups, users, roles, clients, persons, legal_entities |
| **Accounts & Portfolios** | accounts, account_taxonomy, portfolios, sleeves, models, custodians, managing_firms |
| **CRM / Activity** | meetings, phone_calls, tasks, cases, client_notes, calendar_events |
| **Onboarding / Forms** | account_forms, account_form_templates, account_form_envelopes, questionnaires, questions, answer_sets |
| **Messaging** | email_messages, email_proposals, chat_messages, summaries, transcripts |
| **ETL / Sync** | etl_items, external_references, raw_data_items, entity_events |

---

## 1 — Identity & Organization

```mermaid
erDiagram
    organizations {
        uuid id PK
        text name
        text state
    }
    groups {
        uuid id PK
        text name
        text code
        uuid organization_id FK
    }
    users {
        uuid id PK
        uuid organization_id FK
        uuid group_id FK
        text state
    }
    roles {
        uuid id PK
        text name
        uuid organization_id FK
    }
    role_assignments {
        uuid id PK
        uuid user_id FK
        uuid role_id FK
        uuid organization_id FK
    }
    clients {
        uuid id PK
        text name
        text state
        text type
        uuid group_id FK
        uuid organization_id FK
        numeric aum_total
        numeric net_worth_amount
    }
    persons {
        uuid id PK
        text given_name
        text family_name
        uuid group_id FK
        uuid organization_id FK
        text investor_status
        text financial_relation
    }
    legal_entities {
        uuid id PK
        uuid organization_id FK
    }
    client_parties {
        uuid id PK
        uuid client_id FK
        uuid organization_id FK
    }
    addresses {
        uuid id PK
        uuid client_id FK
        text address_line_1
        text city
        text state
    }
    party_emails {
        uuid id PK
        uuid client_id FK
    }
    party_phones {
        uuid id PK
        uuid client_id FK
    }

    organizations ||--o{ groups : "has"
    organizations ||--o{ users : "has"
    organizations ||--o{ clients : "owns"
    organizations ||--o{ roles : "defines"
    groups ||--o{ clients : "groups"
    groups ||--o{ persons : "groups"
    groups ||--o{ users : "belongs to"
    users ||--o{ role_assignments : "assigned"
    roles ||--o{ role_assignments : "via"
    clients ||--o{ client_parties : "has parties"
    clients ||--o{ addresses : "has"
    clients ||--o{ party_emails : "has"
    clients ||--o{ party_phones : "has"
```

---

## 2 — Accounts & Portfolios

```mermaid
erDiagram
    custodians {
        uuid id PK
        text name
    }
    account_taxonomy {
        uuid id PK
        text ownership_registration
        text account_type
        text account_subtype
        text display_group
        text tax_status
    }
    accounts {
        uuid id PK
        uuid custodian_id FK
        uuid account_type_taxonomy_id FK
        uuid group_id FK
        text state
        text management_style
        text taxlot_method
        text billing_status
        date open_date
        date close_date
    }
    account_ownership {
        uuid id PK
        uuid account_id FK
        uuid person_id FK
        uuid legal_entity_id FK
        text ownership_role
        numeric ownership_share
    }
    account_groups {
        uuid id PK
        uuid client_id FK
        text name
    }
    account_group_associations {
        uuid id PK
        uuid account_group_id FK
        uuid account_id FK
        uuid client_id FK
    }
    managing_firms {
        uuid id PK
        text name
    }
    models {
        uuid id PK
        text name
    }
    sleeves {
        uuid id PK
    }
    portfolios {
        uuid id PK
        uuid account_id FK
        uuid sleeve_id FK
        uuid model_id FK
        uuid managing_firm_id FK
        text state
        boolean is_cash
    }
    portfolio_performance {
        uuid id PK
        uuid portfolio_id FK
        date business_date
        numeric market_value
    }

    custodians ||--o{ accounts : "holds"
    account_taxonomy ||--o{ accounts : "classifies"
    accounts ||--o{ account_ownership : "owned via"
    accounts ||--o{ portfolios : "has"
    accounts ||--o{ account_group_associations : "grouped via"
    account_groups ||--o{ account_group_associations : "contains"
    portfolios ||--o{ portfolio_performance : "tracked by"
    portfolios }o--|| sleeves : "in sleeve"
    portfolios }o--|| models : "follows model"
    portfolios }o--|| managing_firms : "managed by"
```

---

## 3 — CRM & Activity

```mermaid
erDiagram
    meetings {
        uuid id PK
        uuid group_id FK
        uuid transcript_id FK
        uuid summary_id FK
        uuid conference_call_id FK
        text state
        text calendar_platform
        text conference_platform
        text recording_status
        text tasks_status
    }
    conference_calls {
        uuid id PK
        uuid user_id FK
        uuid assigned_meeting_id FK
        text conference_platform
        text state
    }
    transcripts {
        uuid id PK
        uuid organization_id FK
    }
    summaries {
        uuid id PK
        uuid organization_id FK
    }
    summary_revisions {
        uuid id PK
        uuid summary_id FK
    }
    phone_calls {
        uuid id PK
        uuid user_id FK
        uuid group_id FK
        uuid summary_id FK
        uuid transcript_id FK
        text state
        text call_type
    }
    tasks {
        uuid id PK
        uuid case_id FK
        uuid group_id FK
        uuid assigned_to FK
        uuid created_by FK
        uuid template_id FK
        uuid parent_id FK
        text state
        text status
        text priority
        text type
        date due_date
    }
    task_dependencies {
        uuid id PK
        uuid task_id FK
        uuid depends_on_task_id FK
    }
    task_templates {
        uuid id PK
        uuid organization_id FK
    }
    cases {
        uuid id PK
        uuid group_id FK
        uuid organization_id FK
        text state
    }
    client_notes {
        uuid id PK
        uuid client_id FK
        uuid user_id FK
    }
    comments {
        uuid id PK
        uuid note_id FK
        uuid task_id FK
        uuid user_id FK
        text state
    }
    calendar_events {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
    }

    meetings }o--|| transcripts : "has transcript"
    meetings }o--|| summaries : "has summary"
    meetings }o--|| conference_calls : "linked to"
    summaries ||--o{ summary_revisions : "versioned by"
    phone_calls }o--|| transcripts : "has transcript"
    phone_calls }o--|| summaries : "has summary"
    tasks ||--o{ task_dependencies : "depends on"
    tasks }o--|| cases : "in case"
    tasks }o--|| task_templates : "from template"
    tasks ||--o{ tasks : "subtask of (parent_id)"
    client_notes ||--o{ comments : "has"
    tasks ||--o{ comments : "has"
```

---

## 4 — Onboarding & Forms

```mermaid
erDiagram
    questionnaires {
        uuid id PK
        text name
        text scope
        text state
    }
    questions {
        uuid id PK
        uuid questionnaire_id FK
        text name
        text label
        text type
        boolean required
    }
    answer_sets {
        uuid id PK
        uuid client_id FK
        uuid questionnaire_id FK
        text state
    }
    answers {
        uuid id PK
        uuid answer_set_id FK
        uuid question_id FK
    }
    account_form_templates {
        uuid id PK
        uuid custodian_id FK
        text name
        text state
    }
    account_form_envelopes {
        uuid id PK
        uuid client_id FK
        text state
        text docusign_envelope_id
    }
    account_forms {
        uuid id PK
        uuid client_id FK
        uuid custodian_id FK
        uuid template_id FK
        uuid envelope_id FK
        uuid account_taxonomy_id FK
        integer order_index
        text state
    }

    questionnaires ||--o{ questions : "has"
    questionnaires ||--o{ answer_sets : "answered via"
    answer_sets ||--o{ answers : "contains"
    questions ||--o{ answers : "answered by"
    account_form_templates ||--o{ account_forms : "templates"
    account_form_envelopes ||--o{ account_forms : "envelopes"
```

---

## 5 — Messaging & Notifications

```mermaid
erDiagram
    email_messages {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        text state
        text direction
    }
    email_proposals {
        uuid id PK
        uuid meeting_id FK
        uuid organization_id FK
        text state
    }
    email_proposal_revisions {
        uuid id PK
        uuid proposal_id FK
    }
    chat_messages {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        text state
    }
    in_app_notifications {
        uuid id PK
        uuid recipient_id FK
        uuid from_user_id FK
        uuid linked_entity_id FK
        text type
        text state
    }
    email_notifications {
        uuid id PK
        uuid organization_id FK
        uuid recipient_id FK
        text type
        text state
    }

    email_proposals ||--o{ email_proposal_revisions : "versioned by"
```

---

## 6 — ETL & External Sync

```mermaid
erDiagram
    external_references {
        uuid id PK
        text external_system
        text external_id_type
        text external_id
        text internal_type
        uuid internal_id FK
        text state
    }
    etl_items {
        uuid id PK
        uuid organization_id FK
        text type
        text state
        jsonb payload
    }
    raw_data_items {
        uuid id PK
        uuid organization_id FK
        text type
        text state
    }
    entity_events {
        uuid id PK
        uuid organization_id FK
        text entity_type
        uuid entity_id FK
        text event_type
    }
    entity_sync_policies {
        uuid id PK
        uuid organization_id FK
        text entity_type
    }
    entity_sync_snapshot {
        uuid id PK
        uuid organization_id FK
        text entity_type
        uuid entity_id FK
    }
    ext_connections {
        uuid id PK
        uuid organization_id FK
        text provider
        text state
    }

    entity_events ||--o{ entity_sync_snapshot : "snapshotted"
```
