# The academic publication set for the ICONSAD'26 congress — urgent

From the publication session of 2026-12-08, on the owner's instruction of the same day ("submit handovers ... to build what is necessary for an academic publication set to be urgent"). Kind: HANDOVER, for action by the recipient.

## Why this is urgent, and what is fixed from outside

The owner submits one full-text paper to the 6th International Congress on Scientific Advances (ICONSAD'26), held online on 23–26 December 2026. The submission closes on **13 December 2026**; the owner sends a Word file by email, and no change is allowed after submission except those a reviewer asks for. The owner presents orally, live, on Zoom. These facts come from the congress pages read on 2026-12-08 (https://www.iconsad.org and its paper-submission page); the congress does not publish the length of a presentation or a fee.

Submission rules read there: an abstract of 200 to 750 words in Turkish and in English, written in the congress's Abstract Template; a full text of at most 15 pages, written in its Full Text Template; a paper written in English may leave out the Turkish title and abstract, but the owner wants both written. The research field named in the email is Engineering. The two template files were not fetched by the publication session; the recipient fetches them from the submission page.

The 13 December date is the congress's and cannot move. Any date below is a forecast of the publication session, not a promise.

## What exists

The folder `09-academic-paper` holds the manuscript "An Algebraic Solution for Variation Management in Ontologies" (file `pib_vaf_document_v21_0_0.docx`, about 9,300 words, IEEE style). Its own README says it was written in a separate thread, that its statements about this package were taken from the package's published documents and not re-derived from the live ontology, and that it should be reviewed against the live state before it is treated as authoritative. Nothing has done that review yet.

## What the publication session found that bears on the manuscript

1. **The framework it stands on has moved and is not finished.** The package pins the first release of the Variant Algebra Framework by hash, and its own addendum of 2026-09-17 says the pin now covers two different generations: the Python enumeration engine and the ontology-native route. The framework's own lineage was closed today by partial achievement: the mission's clauses 5 to 7 are achieved in full and clauses 1 to 4 only in part; the C# reader, the run on public projects, the bound of forty-eight names and the open points of the language are out of scope. Its algebra has had rulings for the whole of November and the start of December (the either-of operator, counts, the complement, the inverse, order) that the manuscript does not contain. The latest whole measurement of the framework is of its release 9.60.0.
2. **The manuscript's operator count is stale in both directions.** The framework's own log records the canonical count as 12 at its release 2.1.1, and the algebra has been extended since, so no count in the manuscript can be trusted until the framework states its current one.
3. **The manuscript claims more than the package can show.** The framework has no run on a real project; the manuscript's first paragraphs and its closing argue for use beyond ontologies ("roadmaps, workflows, governed lineages") that nothing in either package demonstrates.
4. **A small error:** the author block names the Department of Software Engineering at İstanbul Kültür University; the owner teaches in the Computer Engineering Department.

## What the owner decided

- The main subject of the paper is the profile mechanism and the integration interface of this package. The framework is explained extensively, but as its foundation, at the version the package actually pins.
- The paper keeps its honest result that the ontology-native route is slower than the earlier Python route, and says why that is accepted.
- The paper claims no real-world project use. Its limits are stated openly.
- The owner will edit and rewrite the text by hand; what he wants is a sound academic format, not a finished voice.

## What the recipient is asked to do

1. **Verify every statement the manuscript makes about this package** against the live package (Variation Capacity, the two-gate validation, the worked example and its nine admissible wirings, the registered objectives and their figures, the vocabulary). Record, for each statement, how it was verified. Correct what has changed.
2. **Say which engine produced each figure.** Where a number comes from the pinned enumeration route, say so; where it comes from the ontology-native route, say so; where a number cannot be re-run in minutes, date it and say that it is older. A fast targeted re-run of the pinned route is wanted; the hours-long measurement is not.
3. **Rewrite the algebra section as foundation.** Describe the framework as pinned, state no operator count of its own, and mark the later rulings as work that continues. A separate handover has asked the framework for a citable statement of its current operator set, laws and limits; use it if it arrives in time, and make the paper true if it does not.
4. **Add a section of limits and threats to validity**: what the package shows, what it does not, the single worked example, the absence of a real project, and what the framework has not built.
5. **Check the references.** Each reference in the manuscript is retrieved and confirmed; one that cannot be confirmed is marked and either replaced or removed. Give the references in the template's own style.
6. **Build the set, as editable files**, kept with the paper in `09-academic-paper`:
   - the full text in the congress's Full Text Template, at most 15 pages, as a Word file;
   - the abstract in the Abstract Template, 200 to 750 words, in Turkish and in English, as a Word file (the congress reviews nothing that misses the template or the word count);
   - a deck for a live Zoom presentation, built for about fifteen minutes (the congress gives no length) and easy to shorten;
   - a one-page note listing each claim of the paper against its evidence, so the owner can check the paper before he sends it.
7. **Order of delivery**, as a forecast: the abstract first, because it is short and it can be sent alone if the full text is late; then the full text; then the deck.
8. **Correct the author block** to the Computer Engineering Department.

## How to work

Route and register this work in the package's own way and under its own discipline; the owner's instruction is that it is urgent. A records-and-documents release takes the light path: fast, targeted checks, no whole measurement unless code, data or pages change. The recipient answers in its own records; the owner sends the final Word files himself.
