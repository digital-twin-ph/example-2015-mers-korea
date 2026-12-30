# MERS-CoV, South Korea, 2015

A Fieldwork worked example, for teaching: the line list and probable contacts of the first weeks of the 2015 MERS-CoV
outbreak in South Korea, as published in the R package `outbreaks`.

| File | What it holds |
| --- | --- |
| `data/mers_korea_2015_linelist.csv` | 162 cases, 15 columns: age, sex, place of infection, hospital, dates of onset, report, exposure, diagnosis and death, outcome |
| `data/mers_korea_2015_contacts.csv` | 98 probable links between cases, with the place of exposure and the days between onsets |
| `data/mers_korea_2015_facilities.csv` | Each hospital named in the line list's `loc_hosp`, as written, with the facility it is, its coordinates, their source and how sure the identification is. ODbL 1.0 |
| `data/kdca_mers_2015_cases.csv` | All 185 cases KDCA confirmed in Korea: order, province of the reporting hospital, sex, age, week of report. Korea Disease Control and Prevention Agency, data.go.kr 15155636, no restriction on use. Its values as KDCA writes them, in Korean; only the encoding changed, from CP949 to UTF-8 |
| `source/kdca_mers_2015_cases_cp949.csv` | The KDCA file as downloaded, CP949 |
| `data/kdca_mers_2015_dictionary.csv` | Each KDCA column with a short English label, described in English, with data.go.kr's own Korean field description beside it and the codes of province and sex |
| `data/mers_event_milestones.csv` | The outbreak as one event: emergence, detection and notification dates, and three candidate dates for early response complete, each with the action and its source |
| `fieldwork-project.json.gz` | The Fieldwork project: twelve workflows from *How quickly was each case detected and reported?* through *How soon after onset did cases die, and did it differ by sex?*, targeting WHO-style Situation report, Gallery, and Story map |
| `scripts/convert.R` | Reads the package's `.RData` and writes the two CSVs, changing no value |
| `NOTICE.txt`, `provenance.json` | Where the data come from, the terms as found, and what was done |

**Terms.** No licence for the data is stated by the package or by ECDC; the package describes the dataset as meant for
teaching. It is used here on that basis. `LICENSE` (CC0) covers this repository's own files, not the data. See
`NOTICE.txt`.

**Where the hospitals are.** `data/mers_korea_2015_facilities.csv` has one row for each of the 13 ways the line list
writes a hospital, so it joins on `loc_hosp` as written. Eleven are placed at the facility, from OpenStreetMap or Wikidata;
Asan Seoul Clinic only at the middle of its street, as the clinic is not mapped; 365 Seoul Yeollin Clinic not at all.
Each is checked against the hospitals the Korean government named on 7 June 2015. "Hallym University Medical Center"
names a network of hospitals: Dongtan is the most likely and is marked low confidence. The package defines `loc_hosp`
as the hospital where a case was hospitalized, and its counts follow where cases were exposed; a map of it shows the
hospitals named for cases, not where each was infected. The file carries OpenStreetMap data, so it is under the Open
Database License 1.0: © OpenStreetMap contributors.

**Limits.** Dates are per case. Onset to report and onset to diagnosis can be computed for the 135 cases with an onset
date; a 7-1-7 review of the outbreak as one event cannot, because no early response action dates are held.

**The workflow.** *How quickly was each case detected and reported?* reads the line list, applies Fieldwork's
published *7-1-7 timeliness* ruleset (2.0.0) with `dt_onset`, `dt_diag` and `dt_report` as emergence, detection and
notification, and counts each verdict:

| Interval | Met | Not met | No verdict |
| --- | --- | --- | --- |
| Onset to diagnosis, within 7 days | 94 | 41 | 27, no onset date |
| Diagnosis to report, within 1 day | 161 | 1 | 0 |

Seven cases were reported a day before their diagnosis date; their interval is −1 days, as the file holds it. No case
has a response date, so none has a verdict on the third target. *Who infected whom, and where?* reads the 98 probable links and counts the cases each source infected (11 sources;
SK_14 38, SK_1 26, SK_16 21) and where exposure happened (hospital room 44, emergency room 33, hospital visit 12, contact
with a health worker 8, family member 1). It also draws who infected whom as a tree:
the line list related to the contacts with one row per recorded source (Relate keeps one row per match), so SK_39's
three sources and SK_107's two are all drawn, the first placing the case and the others dashed. 162 cases in 67 chains;
the largest starts with SK_1 and holds 94 cases over 4 generations.

*Where were the cases in hospital?* counts the cases by `loc_hosp` as the line list writes it, relates each count to the
hospitals table on that name, places the hospitals, and maps them over South Korea's 17 provinces, every mark one size and
coloured by its cases in five classes from light to dark, so a hospital near Samsung Medical Center is not hidden under
its mark. Samsung Medical Center's two spellings stay two rows at one place, 80 and 5, as written. 12 hospitals are drawn; 365 Seoul Yeollin Clinic has no position and is listed, not drawn. The map shows the
hospitals named for cases, which the package defines as where each was hospitalized; it is not where each was infected.
The provinces are geoBoundaries' gbOpen ADM1 for South Korea (release 9469f09, from Natural Earth, 2021, Public Domain),
carried inside the project. Needs Fieldwork 0.110.0 or later: earlier versions draw the hospitals in one colour, and before 0.106.0 refuse the
provinces as one inside another.

*Who were the 185 cases KDCA confirmed?* reads KDCA's file of every case confirmed in Korea, 185 against the package's
162, with KDCA's field descriptions as the data dictionary, and counts the cases by week of report (an epidemic curve),
by the province of the reporting hospital and by sex. The province is the hospital's, not where the case lived; the week
is of the hospital's report. The file has no dates finer than a week, so it cannot be timed against 7-1-7 case by case.

*Did the outbreak’s response meet 7-1-7?* treats the outbreak as one event, with the same 7-1-7 ruleset: emergence on
11 May 2015, the onset of the first case (SK_1); detection on 20 May, its laboratory confirmation; notification on
20 May, the day Korea notified WHO. **Early response complete is not one recorded date**, so three candidates are each a
row: contacts quarantined and the first hospital closed (29 May), the 24 affected hospitals named (7 June), and a Rapid
Response Team set up (8 June). Detection took 9 days, against 7: not met. Notification was the same day: met. The early
response was 9, 18 or 19 days after detection, not met whichever action counts. The dates are from published
literature and WHO, cited in the table; which action completes the early response is a judgement this example does not
make.

*How deadly was it, and for whom?* counts the line list's 162 cases by age class and outcome, with each age class's
deaths and survivals as shares of it (70-79: 7 of 25 died, 28%), and by sex and outcome into a two-by-two: 14 of 99 men
died and 5 of 63 women, 14.1% against 7.9%, a ratio of 1.78 (95% interval 0.67 to 4.71). The interval holds 1, and no
study design is connected, so the ratio is named by its arithmetic and claims nothing about sex as a cause. The same
two-by-two within age class, one table for each of the eight: across them, a Mantel-Haenszel ratio of 1.97 (95%
interval 0.77 to 5.00), and Breslow-Day's test of alike odds ratios gives p = 0.75.

*How long from exposure to onset, and from onset to death?* computes two columns for every case with rules written on
the step: the days from the last day of exposure to onset, and from onset to death. The median from exposure to onset is
6 days for the 118 survivors with both dates and 7 for the 15 who died. Some cases have onset before their last day
of exposure (as low as −8 days): the exposure window ran past onset, so the figure is not an incubation period for them,
and they are counted as written. Onset to death has both dates for 7 of the 19 deaths.

*Who spread it, and how fast?* reads the 98 probable links: the secondary cases per source with each source's share of
all links, and the median days between a source's onset and its case's, by setting (family member 7, contact with a
health worker 14, hospital room 12, hospital visit 12, emergency room 18). The days are the package's `diff_dt_onset`;
a link with an undocumented basis gives an interval no firmer than the link.

*How many did each case infect?* counts each source's probable links, relates the counts onto all 162 cases (a case no
link names as a source is declared 0, with that reason), and counts the cases by how many they infected, as a table and
as bars: 151 infected no recorded case, 5 one, 2 two, 1 four, and three infected 21, 26 and 38. Most cases infected
nobody and three caused most of the outbreak: superspreading. The links are probable, as the package says, so these are
recorded links, not every infection.

*Did it come in waves?* follows each case's recorded source back to the case its chain starts with (Fieldwork's
Transmission chains). The 162 cases make 67 chains: one of 94 cases starting with SK_1, over 4 generations; one of 3
starting with SK_76; and 65 cases with no recorded source, each a chain of one. The epidemic curve by generation counts
each dated case once (135; 27 have no onset date): 40 in generation 0, 28 in the first, 65 in the second, 2 in the
third. The second generation is the large wave, the cases infected by the first generation's superspreaders. A table
lists the chains by size. A chain is the record's: a recorded link is not a proven infection.

*Were some hospitals deadlier, once age is allowed for?* compares each hospital's deaths with the deaths its cases'
ages would give at the case fatality of all 162 cases, age class by age class (indirect standardization, Fieldwork's
Rate with a denominator). Apply ruleset counts each case (`cases`, 1) and each death (`died`, 1 where `outcome` is
Dead); Total within groups adds both up by `age_class` over every hospital, the reference; Rate divides `died` by
`cases` by `loc_hosp`, the hospital a case was in, standardized by `age_class` against that reference, each figure with
its exact Poisson 95% interval. Over every hospital, 19 deaths were observed and 19 expected: the reference is these
same cases, so the comparison is of each hospital with the outbreak as a whole, not with a population.

| Hospital | Observed | Expected | Observed over expected (95% interval) |
| --- | --- | --- | --- |
| Samsung Medical Center, Seoul | 7 | 8.21 | 0.853 (0.343 to 1.76) |
| Pyeongtaek St. Mary, Hospital, Pyeongtaek, Gyeonggi | 5 | 3.62 | 1.38 (0.448 to 3.22) |
| Konyang University Hospital, Daejeon | 4 | 2.29 | 1.75 (0.476 to 4.47) |
| Dae Cheong Hospital, Daejeon | 2 | 2.17 | 0.922 (0.112 to 3.33) |
| Pyeongtaek goodmorning hospital | 1 | 1.02 | 0.979 (0.0248 to 5.45) |

Six hospitals had no death and a figure of 0, each with its interval; two, Gangdong Kyuang Hee University Hospital
and Pyeongtaek fraternity hospital, had cases only aged 30 to 39, where no case died, so no death was expected and
there is nothing to compare: the result names them with that reason. Every interval includes 1, so at this size no
hospital's deaths differ from what its cases' ages would give. Rate's smallest denominator is set to 0, so a hospital
of few cases is shown with the width of its interval rather than held back. Samsung Medical Center's two spellings
stay two rows, as written. The line list is read with `age` as its value column, so the reference also carries the sum
of ages in each class, which nothing reads.

*How soon after onset did cases die, and did it differ by sex?* reads the line list into Fieldwork's Time to event:
days from `dt_onset` to `dt_death`, a death being Dead in `outcome`, and every case without a death followed to 16 June
2015, the day of the file's last diagnosis (the workflow's choice of cut, not the source's). One Kaplan–Meier curve per
`sex`, the log-rank test between them and the risk by day 14; Chart draws each curve as steps with its 95% range.
35 of the 162 cases are left out: 27 with no onset date, and 8 who died with no date of death (a ninth such death also
has no onset). So 7 of the file's 19 deaths can be timed, and the curves are of those.

| Sex | Followed | Deaths | Person-days | Risk by day 14 (95% interval) |
| --- | --- | --- | --- | --- |
| F | 54 | 2 | 770 | 3.8% (1% to 14.4%) |
| M | 73 | 5 | 1,043 | 6.1% (2.3% to 15.5%) |

The median is not reached in either. Log-rank chi-square 0.58 on 1 degree of freedom, p = 0.445: at this size the two
curves do not differ. The log-rank test compares curves; it does not estimate a hazard ratio. A case followed to the cut
alive is censored there, not known to have survived. Needs Fieldwork 0.237.0 or later.

*Where were the cases in hospital?* now has a focus inset on its static map: Pyeongtaek enlarged in a circle a third of
the figure wide, named Gyeonggi from the boundary, where four of the ten placed hospitals are within about 10 km of each
other and their marks overlap at the scale of the country. The circle needs Fieldwork 0.145.0 or later; earlier
versions draw the same inset in a rectangle.

**Notes, Writing towards, Gallery, and Story Map.** The project targets **Situation report, WHO style** (`sitrep-who`),
**Gallery** (`gallery`), and **Story map** (`story-map`), assembled on Fieldwork's live canvas.

- **WHO-style Situation report (`sitrep-who`):** Populates all written masthead and report sections (Report number, Data
  as of, Highlights, Situation in numbers, Risk assessment, Preparedness and response, and Recommendations) alongside 9
  source-verified authored draft notes spanning Background, Methods, Epidemiological update, Interpretation, and
  Limitations — all explicitly marked as illustrative drafts for practitioner review.
- **Gallery (`gallery`):** Marks all six visual figures across W2 (transmission tree), W3 (hospitals map with Gyeonggi
  focus inset), W4 (KDCA weekly epidemic curve), W9 (offspring distribution), W10 (stacked epidemic curve by generation),
  and W12 (Kaplan–Meier survival curves by sex).
- **Story map (`story-map`):** Six chapters spanning May–July 2015 across the six visual outputs, all six Story Map
  written parts populated as illustrative drafts, and three **Explore** stops with bundled SVG diagrams (*One outbreak,
  twelve workflows*, *Superspreading and healthcare amplification*, and *What these teaching data do not say*).

**Sources, in the write-up.** Each source step records what it is, who published it, where it was read, its licence and
its citation, so the project's Notes say where every table came from and References lists them.

**What the package's line list does not say.** It was compiled by ECDC's Epidemic Intelligence from public reports in the
outbreak's first weeks, so it stops at 162 cases. The meaning of `dt_report` against `dt_diag` is not documented, and
7 cases are reported a day before their diagnosis, SK_1 among them; they are counted as written. How the probable links
were assigned is not documented either.

Open `fieldwork-project.json.gz` in Fieldwork with **Import**. Needs Fieldwork 0.116.0 or later for every step's Methods note and the sources in References; 0.114.0 or later for
the medians.
