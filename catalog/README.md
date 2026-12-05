# Candidate variables

`candidate_variables.csv` lists 423 variables that could plausibly be associated with an electoral outcome, in 28 families. It is a list of candidates for the exhaustive screen (BRIEF section 7), not a list of findings: no variable is assumed to matter, and many will turn out not to.

The list is deliberately broad and includes variables for which no data may exist. A variable without data is still worth listing: it names a gap and a possible confounder.

## Columns

| Column | Meaning |
|---|---|
| `id` | stable identifier, family code and number |
| `family_code`, `family` | family of hypotheses |
| `variable` | short name |
| `mechanism` | why it might be associated with a vote, stated as a hypothesis to test |
| `measure` | one possible way to measure it; others may be better |
| `possible_source` | a source that may provide it; empty when none is known |
| `native_level` | finest level at which it is likely to exist: individual, iris, commune, epci, constituency, zone, department, region, national |
| `availability` | best guess before M0: `open`, `restricted` (access on request), `survey` (individual surveys only), `unknown` |

**Nothing in this file has been checked yet.** Sources, levels and availability are educated guesses to be verified at milestone M0. A source named here may not exist at that level, for those years, or under an open licence.

## Families

| Code | Family | Count |
|---|---|---|
| DEM | Demography | 20 |
| HH | Households and family | 11 |
| EDU | Education | 15 |
| OCC | Occupation and social class | 14 |
| EMP | Employment and labour market | 20 |
| IND | Economic structure and deindustrialisation | 21 |
| INC | Income, wealth and inequality | 21 |
| HOU | Housing and property | 21 |
| SRV | Public services and facilities | 28 |
| MOB | Mobility and transport | 17 |
| TER | Territory and urban form | 17 |
| ENV | Environment and climate | 19 |
| AGR | Agriculture and rural economy | 11 |
| IMM | Immigration, origins and diversity | 14 |
| REL | Religion and cultural heritage | 10 |
| SOC | Social ties and civic life | 17 |
| HEA | Health | 14 |
| SAF | Public safety and crime | 14 |
| FIS | Public finances, taxes and local policy | 16 |
| POL | Political supply and history | 20 |
| ELE | Electoral mechanics and turnout costs | 12 |
| MED | Media, information and digital | 11 |
| LIF | Consumption and lifestyle | 11 |
| VAL | Values and attitudes | 16 |
| SHK | Shocks and events | 11 |
| HIS | Historical legacies | 11 |
| GLO | International exposure | 6 |
| TIM | Time and generation | 5 |

## Notes for use

- **Political history** (POL past votes, HIS legacies) explains a vote by a vote: flagged in models, reported with and without.
- **Values and attitudes** (VAL) exist only in surveys and are often closer to the vote than to its causes: treat them as intermediate variables (BRIEF section 7, mediation), not as root explanations.
- **National-level variables** (shocks, approval, inflation) vary only over time: with few elections they cannot be identified on their own (BRIEF principle 1), only through interactions with local exposure.
- **Any variable is also a possible dimension**: a variable with a few categories (density class, age group, farm type) can be used to slice any analysis.
- Adding a variable: append a row with the next number in its family. Never reuse or renumber an `id`.
