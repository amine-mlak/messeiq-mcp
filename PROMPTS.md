# Example prompts

Paste these into an assistant that has the MesseIQ connector switched on. The prompts about
exhibitors are written against the data of December 2026; replace the fair with one from
`list_fairs` when you read this later.

## Find out what is covered

- Which fairs in Germany between January and March 2027 are in MesseIQ? Show dates, city and number
  of exhibitors, sorted by date.

## Who exhibits where

- Which exhibitors from China are at BAU 2027 in Munich? Group them by hall with booth numbers, so I
  can plan a route through the halls.
- Find BAU 2027 exhibitors from outside Germany with doors or windows in the company name. Give
  country, hall and booth.
- Check the exhibitors from Switzerland at BAU 2027: which of them also exhibit at other fairs in
  MesseIQ, and at which ones?

## First-time exhibitors

- Which companies exhibit at BAU 2027 for the first time? Show the first-time exhibitors from Austria
  with hall, booth and website, and tell me how many exhibitors have not been checked yet.

First-time status is not checked for every exhibitor of every fair. `fairs.json` on the website
states how far the check has got per fair; BAU 2027 has the widest coverage.

## What is new since a date

- Which exhibitors have appeared in the ISH 2027 directory since December 1, 2026? List company,
  country, hall and booth.

## Work on your lists

- Create a list called "BAU 2027 Switzerland" in MesseIQ and put the exhibitors from Switzerland on
  it.
- Which companies on my MesseIQ lists are still to do? Summarise them by list.
- On my list "BAU 2027 Switzerland", set the company I just spoke to to contacted and add the note
  "sent offer".
