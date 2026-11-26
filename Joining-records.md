## Safe keys

| To identify | Use | Notes |
|---|---|---|
| A state legislator, across sessions | `legisGaGovId` | The General Assembly's own member number |
| A state legislator's votes within a session | member `id` | Opaque. Match it exactly; read nothing into its form |
| A member of Congress | `bioguideId` | |
| A bill | session **and** bill number, or `legislationId` | Bill numbers restart each General Assembly |
| A state roll call, per bill | `voteId` within its session | Form `<rollCallId>-<legislationId>` |
| A federal roll call | `voteId` within its Congress | `H<year>_<roll>` or `S<congress>_<session>_<roll>` |
| A race | race `id` with `cycle` | |
| A county | 5-digit FIPS, or VoteGA's slug | `data/county-codes.csv` maps them |
| An executive order | `number` | |
| A local government | `placeId` | For counties it matches the county slug |

The full account of state legislator identifiers is in [IDENTIFIERS.md](https://github.com/Votega/ga-legislators/blob/main/IDENTIFIERS.md).

## Do not use these as keys

- **Names.** Several unrelated Georgia legislators share surnames. Published names are the common form and can differ from the legislature's formal one.
- **District number alone.** Add the chamber, and the period: a seat changes hands, and a redistricted number may cover different ground.
- **`candidateId` in the races files, over time.** It encodes a position in the source export, so the same ID can point at a different person after a re-export. Use it only within one downloaded copy.
- **`ocdPersonId`.** A cross-reference that is missing for some people. Never required for identity.
- **`countyCode` in `millage.csv`.** It is not a FIPS code. Use `millage-places.json` (keyed by slug) or match on county name.

## State and federal do not join

The state files identify people by `legisGaGovId` and the federal files by `bioguideId`, and neither carries the other's. To connect identifiers across systems, use the [officeholder and candidate ID crosswalk](https://www.votega.org/about-the-data#officeholder--candidate-id-crosswalk) ([JSON](https://www.votega.org/assets/data/id-crosswalk.json)), which is published on votega.org and not in a repository. Its `ids` can hold `legisGaGovId`, `bioguideId` and campaign filing IDs for one person. Check each record's `provenance`; a null ID is not proof that none exists.

## County codes

County codes are 5-digit FIPS (`13217` for Newton). `ga-district-information` releases before 2.0.0 used the 3-digit suffix (`217`) under the same column names.

Read codes as text so spreadsheets don't reformat them.
