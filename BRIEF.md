# votemap: specification of an analytical system explaining the vote

Requested by Laurent Valdes. First written on 5 December 2026, rewritten in English and generalised the same day.

## 1. Goal

Build a reproducible analytical system that measures which characteristics (social, economic, demographic, cultural, political, spatial, temporal) account for **any electoral outcome** in France since 1988, and represents any variable along any dimension.

- **Any vote, not one party.** The system explains the score of any candidate, list, party or political bloc, as well as abstention, blank and spoilt ballots, and changes between rounds and between elections. The FN then RN vote is the first use case and the validation case. It is not a special case in the code.
- **Any explanatory variable.** Any measurable characteristic can enter the system through a variable catalogue (section 5) without code changes.
- **Every variable is a possible dimension.** Place (polling station, commune, department, type of area) and time (election, year, generation) are dimensions along which variables are broken down and represented, alongside age group, sex, occupation, education level, income decile and any other breakdown the sources provide. None of them is privileged: the system is not organised around geography or the calendar, and a view or an analysis can be built on any combination of dimensions (year × age group × score, income decile × education × abstention, commune × election × RN share…).
- **Place and time can explain too.** A region, a density class, a distance to a border or a year are legitimate explanatory variables like any other. Since they often stand for characteristics not yet measured, their contribution is always reported separately, so the reader sees how much is explained by *where* and *when* and how much by measured characteristics of the population.
- **Find the real reasons, peel everything.** The system does not stop at a handful of chosen hypotheses. It screens every outcome against every variable of the catalogue, along every dimension and slice the data allows, and keeps a record of every test, including the null ones. What survives the screen then goes through a ladder of increasingly demanding tests, up to designs that support causal claims (section 7). The aim is to separate what truly drives a vote from what merely travels with it.
- **Compare, do not confirm.** Competing hypotheses are confronted on the same data. The expected result is an argued ranking of factors, with their uncertainty, for each electoral outcome, and a comparison of factor profiles between outcomes (what distinguishes an RN vote from an LFI vote, from a centre vote, from abstention). Not a single cause.

## 2. Electoral outcomes to explain

Every outcome is defined in a versioned registry (`targets/`), not in code.

| Kind | Examples |
|---|---|
| Candidate or list | Le Pen 2022 first round, a given list at the 2019 European election |
| Party, harmonised over time | FN then RN, PS, LR and predecessors, PCF, EELV and predecessors, LFI |
| Political bloc | far left, left, centre, right, far right, ecologists; several classifications may coexist (for instance the Cagé and Piketty blocs), each named and versioned |
| Participation | abstention, turnout, blank ballots, spoilt ballots |
| Dynamics | change between two elections, second-round gain over the first round, estimated transfers between rounds |

Rules:

1. **Two denominators, always**: share of votes cast and share of registered voters. Abstention changes the reading.
2. **Compositional data.** The shares of one election sum to one. When several outcomes are modelled together, use methods that respect this constraint (log-ratio transforms, multinomial or Dirichlet models) rather than independent regressions alone.
3. **Party classification is a choice, and it is recorded.** Assigning a nuance or a list to a party or bloc is stored with its source and its date, and every result states which classification it uses.

## 3. Explanatory variables

### 3.1 Families of hypotheses

Each family is translated into one or more measurable variables. None is favoured a priori. The list is open: a new family is a catalogue entry, not a code change.

| Code | Family | Candidate variables |
|---|---|---|
| H1 | Demography | median age, share aged 65 and over, age structure, household size |
| H2 | Collective structures and isolation | share of one-person households, density of associations, union membership (national or sectoral only), religious practice where available |
| H3 | Deindustrialisation and economic structure | share and change of industrial employment, plant closures, sector mix, unemployment, precarious contracts |
| H4 | Political supply | number of candidates, presence of an incumbent, past scores of the main parties, local political tradition measured by past votes |
| H5 | Education | share without a diploma, share of higher-education graduates |
| H6 | Immigration and diversity | share of immigrants in the commune and in neighbouring communes (halo effect) |
| H7 | Distance from services | access time to facilities, closures of public services, healthcare density |
| H8 | Living standards and housing | median income, poverty rate, inequality, property prices, share of owners, social housing |
| H9 | Constrained mobility | commuting time, car dependence, type of area (suburban, rural, urban) |
| H10 | Occupation and social class | occupational structure, self-employed, farmers, manual and clerical workers |
| H11 | Public safety | recorded offences per inhabitant, where published at a fine enough scale |
| H12 | Health and life course | life expectancy, disability, mortality, where published |
| H13 | Digital and media access | broadband coverage, local press presence |
| H14 | Interpersonal and institutional trust (intermediate variable) | individual surveys only, see section 7 |

### 3.2 What counts as an explanatory variable

- **Any variable**: any measured characteristic of the population, the economy, the housing stock, the services or the political supply, including spatial lags (the average of a variable over neighbouring units), and place and time variables themselves (region, type of area, coordinates, distance to a border, year, generation).
- **Place and time variables** enter models either as variables of interest or as controls and fixed effects. In both cases their share of explained variance is reported apart from the others (section 7).
- **Political history** (past votes) is allowed as an explanatory variable only when explicitly flagged, because it explains a vote by a vote. Every model is reported with and without it.

## 4. Non-negotiable principles

1. **No national time correlation.** With seven to eleven elections, any rising series correlates with any rising vote. The unit of analysis is the most detailed combination of dimensions available (for instance commune by election, or age group by survey wave), and identification relies on differences between units and on changes within a unit.
2. **Ecological fallacy.** An aggregate result says nothing about an individual's behaviour. The report recalls it at every interpretation and cross-checks with individual data when it exists.
3. **Every claim carries its level of evidence.** Causal language is allowed only at the level the design supports, on this ladder:
   - **E1, association**: a correlation in one cross-section;
   - **E2, robust association**: stable across elections, slices, specifications and party classifications, and confirmed on held-out data;
   - **E3, within-unit association**: survives unit and election fixed effects (changes within a unit go with changes in the outcome);
   - **E4, quasi-experimental**: an identification design (event study, difference-in-differences, discontinuity, instrument) with its assumptions tested;
   - **E5, convergent**: E4 plus confirmation at the individual level or by an independent design.
   Below E4, write "associated with"; at E4 and above, "has an effect on", with the design named.
4. **Neutrality.** Descriptive vocabulary, no judgement on voters or parties. The same pipeline, the same tests and the same wording apply to every outcome.
5. **Reproducibility.** One command rebuilds everything from raw data. Raw data is immutable and comes with a manifest (source, download date, licence, checksum).
6. **Invent nothing.** Missing data stays missing. Any recomputed or approximated value is flagged as such in tables and outputs.
7. **Proxies are named.** For every model, publish the share of variance carried by place and time variables apart from the share carried by measured characteristics, because place and time often stand for something not yet measured.
8. **Discovery and confirmation are separated.** Screening everything finds spurious patterns by construction. Hypotheses are found on a discovery set (for instance elections up to 2017, or a random half of units) and confirmed on data the screen never saw (2022 and 2024, the other half). Multiple testing is controlled (false discovery rate), and the number of tests run is published with every result.
9. **Unmeasured confounding is bounded, not ignored.** Every E2 and E3 result reports how strong an omitted variable would have to be to cancel it (sensitivity analysis such as Oster bounds or E-values).

## 5. Data model

### 5.1 Dimensions

Every value in the system, outcome or explanatory variable, is an observation of a variable at a coordinate in a set of named dimensions. Dimensions are declared in the catalogue, each with its levels and correspondence tables:

- **place**: polling station (where results and boundaries allow), commune (default, harmonised to the latest geography), canton, constituency, employment zone, department, region, type of area;
- **time**: election and round, year, survey wave, birth cohort;
- **population breakdowns**: age group, sex, occupation, education level, income decile, housing tenure, and any other breakdown a source publishes (census tables, election-day polls, individual surveys);
- **individual**, in surveys (section 7), where each respondent is a coordinate.

A source rarely covers every dimension: census tables give age by commune, polls give vote by age nationally, results give vote by commune with no age. The system keeps each observation at the dimensions it actually has, says which combinations are observed and which are estimated, and never fills a combination silently.

Each variable declares its dimensions and its native level on each. Moving a variable to another level is an explicit, logged operation (weighted aggregation, areal interpolation), never an implicit join.

### 5.2 Variable catalogue

Every explanatory variable and every electoral outcome is a catalogue entry (`catalog/*.toml` or equivalent) with at least:

- identifier, label, concept and hypothesis family;
- source, licence, URL, vintages available;
- unit, dimensions and native level on each, aggregation rule (sum, population-weighted mean, median not aggregable…);
- transformations (log, share, standardisation) and whether a value is observed, derived or approximated.

A first list of 423 candidate variables in 28 families, with their hypothesised mechanism and possible source, is in `catalog/candidate_variables.csv` (see `catalog/README.md`); it is unverified and open-ended.

Adding a variable means adding a catalogue entry and, if needed, a source loader. The modelling code reads the catalogue and does not name variables.

### 5.3 Layout

```
raw/        immutable raw data + manifest.json
staging/    cleaned files, one per source and vintage
catalog/    variable and outcome definitions, party and bloc classifications
marts/      analysis tables (Parquet), long format: variable, one column per dimension, value, flags
models/     specifications, results, diagnostics
reports/    report and figures
```

- **Geographic harmonisation**: bring everything to the latest communal geography, with weighted aggregation for mergers and splits. It is the most delicate part of the project and is tested first.
- **Temporal alignment**: attach to each election the nearest vintage of each source, and record the gap in years per variable.
- **Proposed stack**: Python, `uv`, Polars and DuckDB for data, `statsmodels` and `linearmodels` for econometrics, `pytest` for tests, a `Makefile` or `justfile` as entry point. No notebook as source of truth. Laurent also works in Scala and Rust: ask before fixing this choice.

## 6. Data sources

Exact URLs and vintages are to be checked at milestone M0. Keep only open sources, and record the licence of each.

**Votes**

- Election results by commune, and by polling station where available, from the Ministry of the Interior on data.gouv.fr: presidential, legislative, European, regional, departmental and municipal elections, first and second rounds.
- Polling station boundaries (national electoral register, data.gouv.fr) for recent elections.
- The communal database of Julia Cagé and Thomas Piketty (*Une histoire du conflit politique*), which provides harmonised results and covariates over a long period. Assess it first, as it may spare much of the harmonisation.

**Covariates (Insee unless stated)**

- Population census: age, education, occupation, households, immigrants, housing tenure, commuting.
- Filosofi: median income, poverty, inequality.
- Permanent database of facilities (BPE): services and shops.
- Employment by sector and by employment zone; unemployment.
- Zonings: urban attraction areas, density grid.
- Official geographic code (COG) and correspondence tables, required to follow commune mergers.
- Land value requests (DVF, DGFiP) for property prices.
- National register of associations (RNA) for association density.
- Recorded crime statistics (Ministry of the Interior, SSMSI) at communal level where published.
- Healthcare density (DREES), broadband coverage (Arcep).

**Individual surveys (account required, ask Laurent)**

- European Social Survey (ESS), France, 2002 to 2023: left-right self-placement, interpersonal trust, age, vote.
- Cevipof political trust barometer.
- French Electoral Study panels, where accessible.

**Already checked during scoping**

- Mean and median age of the population, Insee: `https://www.insee.fr/fr/statistiques/fichier/2381476/demo-pop-age-moy.xlsx` (France, 1991 to 2026) and `https://www.insee.fr/fr/statistiques/fichier/8721185/6_Pop1janv_age_moyen_median.xlsx` (metropolitan France since 1946).
- The Ifop website refuses automated reading: do not circumvent it. Ipsos election-day reports are readable but vary from one election to the next.

## 7. Analysis plan

The same plan runs for every outcome in the registry.

0. **Exhaustive screen.** For every outcome, every catalogue variable, every available dimension and every slice: univariate and partial associations, non-linear checks, interactions with place, time and population breakdowns. All results are stored in a queryable table (outcome, variable, slice, specification, estimate, interval, p-value, adjusted q-value, sample), not only the significant ones. The screen runs on the discovery set only.
1. **Descriptive.** Maps and distributions of each outcome by election, by type of area, by size of unit.
2. **Cross-section by election.** Regression weighted by registered voters, standardised variables, one model per hypothesis family then a full model. Compare coefficient stability from one election to the next.
3. **Panel.** Unit and election fixed effects, keeping only changes within a unit. The most demanding test: a variable that explains differences between units but not changes over time is flagged as such.
4. **Place and time versus measured characteristics.** For each outcome, the share of variance explained by measured characteristics alone, by place and time variables alone, and by both together, so the overlap is visible.
5. **Breakdowns.** Any of these analyses can be run within a slice of any dimension (by age group, by type of area, by income decile, by period) to see whether an association holds everywhere or only in part of the population.
6. **Relative importance.** Decomposition of explained variance (Shapley values or dominance analysis), with bootstrap intervals. Flexible models (gradient boosting with SHAP values) may be used as a check on non-linearities and interactions, never as the sole result.
7. **Comparison across outcomes.** Factor profiles side by side for several outcomes of the same election, and compositional models of the full distribution of votes.
8. **Robustness.** Errors clustered by department, spatial autocorrelation tests and spatial models, exclusion of very small units, placebo tests, sensitivity to vintage choice and to party classification.
9. **Causal identification.** For the candidates that reach E3, look for designs that isolate them, for example:
   - **event studies and staggered difference-in-differences** on local shocks with known dates: plant closures, closures of maternity wards, post offices, railway lines or schools, opening of reception centres for asylum seekers, arrival of broadband, mergers of communes (with estimators robust to staggered adoption);
   - **discontinuities**: population thresholds that change local rules (for instance the municipal list-voting threshold), administrative borders where services or policies differ;
   - **instruments**: shift-share exposure to national sector trends for deindustrialisation, historical variables for current structures, with exclusion restrictions argued and tested where possible;
   - **mediation**: how much of an effect runs through an intermediate variable (for instance education through employment, or both through trust).
   Each design states its assumptions, tests them (pre-trends, placebo dates, placebo outcomes, balance at the threshold) and reports when they fail.
10. **Individual level.** On the ESS and other surveys, logistic or multinomial models of declared vote, to test whether trust acts as an intermediate between concrete variables (education, employment, isolation) and the vote. Note that some votes, the RN vote in particular, are under-reported in surveys.

## 8. Milestones and acceptance criteria

| Milestone | Content | Accepted when |
|---|---|---|
| M0 | Inventory of sources, licences, temporal coverage, harmonisation plan, catalogue format | a document lists every source with its checked URL and limits, and Laurent has validated the scope |
| M1 | Harmonised election results for all parties and outcomes in scope, with the party and bloc registry | recomputed national totals match official results within 0.1 point for every election and every party |
| M2 | Covariates joined through the catalogue | coverage of units and population published per variable and per election |
| M3 | Exhaustive screen and confirmation | for the FN/RN vote first, then at least two other outcomes (one bloc, abstention): the full screen table is published, every surviving result is confirmed or rejected on held-out data, with its evidence level, cross-section and panel estimates, and place and time share |
| M4 | Causal designs | at least three candidates that reached E3 each go through a quasi-experimental design with its assumption tests, successes and failures both reported |
| M5 | Report and outputs | a Markdown report, figures, interactive views, and a single command that regenerates everything |

Stop at the end of each milestone and present the result before going on.

## 9. Expected outputs

- A Markdown report, one chapter per outcome plus a comparative chapter.
- A summary table per outcome: for each variable that survived the screen, cross-section effect, panel effect, causal estimate where one exists, share of variance, place and time share, evidence level (E1 to E5).
- The screen table itself, queryable, with every test run and its adjusted significance, so anyone can check what was tried and what failed.
- Interactive 3D views of the kind explored during scoping (year, age group, value), generalised: the user picks any two or three dimensions and any variable of the catalogue (year × age group × RN share, income decile × education × abstention, map × election × any variable), fed by the system's tables, with estimated cells marked as such.
- An explicit list of what the data does not allow to conclude.

## 10. Open questions for Laurent before coding

1. Elections in scope: presidential only, or also legislative, European, regional, departmental and municipal?
2. Outcomes in scope for M3 beyond the FN/RN vote: which blocs, which classification?
3. Granularity: commune only, or polling station for large cities? (Population breakdowns: no prior choice; the screen covers every breakdown the sources provide, and M0 ranks them by coverage.)
4. Period: since 1988, or only since communal data is complete?
5. Stack: Python as proposed, or another?
6. Language of the report: English, French, or both?
7. Licence of the code and of the derived data.
8. ESS, Cevipof and French Electoral Study access: can he provide the files?

## Appendix: data gathered during scoping

To be used as control sets, not as primary sources. These are polls, accurate to a few points.

**FN then RN score in the first round of the presidential election, by age (% of votes cast)**

| Age | 1988 | 1995 | 2002 | 2007 | 2012 | 2017 | 2022 |
|---|---|---|---|---|---|---|---|
| 18-24 | 14 | 18 | 13 | 10 | 15 | 21 | 18 |
| 25-34 | 15 | 20 | 17 | 10 | 22 | 25 | 30 |
| 35-49 | 15 | 16 | 18 | 11 | 25 | 26 | 29 |
| 50-64 | 14 | 14 | 20 | 12* | 19 | 22 | 27 |
| 65+ | 16 | 10 | 15 | 9* | 9 | 14 | 18 |

Sources: Cevipof and Ifop (table by Jérôme Fourquet, Fondation Jean-Jaurès) for 1988 to 2017 except 2007, Cevipof (Nonna Mayer) for 2007, Harris Interactive for 2022. Values marked with an asterisk are approximate and to be rechecked.

**FN then RN score in the first round of the legislative elections, by age (Ipsos)**

| Age | 2002 | 2017 | 2022 | 2024 (RN and allies) |
|---|---|---|---|---|
| 18-24 | 6 | 14 | 18* | 33 |
| 25-34 | 13 | 13 | 18 | 32 |
| 35-49 | 13 | 23 | 26 | 36 |
| 50-59 | 13 | 14 | 30 | 40 |
| 60-69 | 9 | 10 | 13 | 35 |
| 70+ | 10 | 10 | 12 | 29 |

In 2002, the Ipsos age groups are 35-44 and 45-59. No breakdown by age found for 1988, 1993, 1997, 2007 and 2012.

**Median age of the population (Insee, on 1 January)**

1988: 33.2 (metropolitan France). 1995: 34.9. 2002: 36.9. 2007: 38.1. 2012: 39.3. 2017: 40.4. 2022: 41.2. 2024: 41.6.

**Share placing themselves on the right (7 to 10 on the left-right scale), by age**

| Age | ESS 2016 (computed on 1,867 respondents) | Ifop July 2020 |
|---|---|---|
| 18-24 | 25 | 37 |
| 25-34 | 23 | 40 |
| 35-49 | 25 | 38 |
| 50-64 | 28 | 38 |
| 65+ | 35 | 46 |

The two columns are not comparable in level: different survey modes.
