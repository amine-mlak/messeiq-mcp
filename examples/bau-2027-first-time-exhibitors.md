# Walkthrough: first-time exhibitors at BAU 2027

BAU 2027 runs from 11 to 15 January 2027 in Munich. Companies that exhibit at a fair for the first
time have often not yet chosen their stand builder, staff, logistics or local partners, which makes
them worth an early look. This walkthrough shows the calls an assistant makes and the answers the
MesseIQ server gave on 12 December 2026.

## 1. Find the fair

The assistant calls `list_fairs` and picks the slug.

```json
{ "name": "list_fairs", "arguments": { "upcoming_only": true } }
```

BAU 2027 is listed with the slug `bau-2027` and 2,024 exhibitors.

## 2. Ask for first-time exhibitors

```json
{
  "name": "search_exhibitors",
  "arguments": { "fair": "bau-2027", "first_time_only": true, "limit": 25 }
}
```

The answer starts with `"total_matches": 577`: 577 exhibitors are marked as first-time. On that
date 1,274 of the 2,024 exhibitors had been checked; the other 750 carry `first_time: null` and are
left out of this result. An assistant should say so, and the server's instructions tell it to.

## 3. Narrow it down

A stand builder who works with Austrian customers adds the country:

```json
{
  "name": "search_exhibitors",
  "arguments": { "fair": "bau-2027", "country": "AT", "first_time_only": true }
}
```

`"total_matches": 29`. The first rows, shortened:

| Company | City | Hall | Booth | Website |
| --- | --- | --- | --- | --- |
| A Wood GmbH | Sankt Gilgen | A5 | A5.327 | austriawood.com |
| AIRMETIQ GmbH | Bregenz | B4 | B4.335 | airmetiq.com |
| Barbaric GmbH | Linz | B5 | B5.233 | barbaric.at |
| BAUMARKETING | Wien | C5 | C5.535 | baumarketing.at |
| Dorn Lift GmbH | Lauterach | C6 | C6.240 | dornlift.com |
| DRG Dicht- und Klebetechnik GmbH | Schneegattern | C4 | C4.222 | drg.at |

Each row also carries a `company_id`, the company's own description and
`"first_time_source": "research"`. For BAU 2027 the first-time mark comes from MesseIQ's research
into each company's fair history: no earlier BAU edition was found for the company. That is a
strong hint, not proof, so check a company before you tell it that it is new at the fair.

## 4. Keep the result

```json
{ "name": "create_list", "arguments": { "name": "BAU 2027 first-time, Austria" } }
```

```json
{
  "name": "add_to_list",
  "arguments": { "list_id": "<list_id from create_list>", "company_ids": ["<company_id>", "..."] }
}
```

The list is now in MesseIQ, where each company can be enriched, given a status and exported as CSV.
Later, in any chat:

```json
{
  "name": "update_list_item",
  "arguments": {
    "list_id": "<list_id>",
    "company_id": "<company_id>",
    "status": "contacted",
    "note": "Sent offer for stand construction",
    "append_note": true
  }
}
```

## 5. Come back for what is new

Organisers add exhibitors until shortly before a fair. `new_exhibitors` returns only what was added
since a date:

```json
{ "name": "new_exhibitors", "arguments": { "fair": "ish-2027", "since": "2026-12-01" } }
```

For ISH 2027 (15 to 19 March 2027, Frankfurt) this call returned companies first seen in the
directory on 7 December 2026, each with country, hall and booth. The same call works for any fair
in MesseIQ; it returns nothing when a fair's directory has not grown since the date.

## The same thing as one prompt

> Which companies from Austria exhibit at BAU 2027 for the first time? Show hall, booth and website,
> tell me how many exhibitors have not been checked yet, and put the companies on a new MesseIQ list
> called "BAU 2027 first-time, Austria".
