[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001293-blue)](https://doi.org/10.82901/nemar.nm001293)

Derivative MEG subset of the cognitive-map cued-recall study: 72 of 90 upstream FIF recordings, comprising both functional-localizer parts for 30 participants and cued recall for 12. The other 18 cued-recall recordings are omitted, as detailed below. This is not the complete upstream dataset.

# Reactivation strength during cued recall is modulated by graph distance within cognitive maps

## Pinned source and rights

Simon Kern, *Reactivation strength during cued recall is modulated by graph distance within cognitive maps*, Zenodo **v1**, https://doi.org/10.5281/zenodo.8001755 (https://zenodo.org/records/8001755). The registered title is retained verbatim. The source record lists Kern, Simon as its sole creator and licenses this version under CC BY 4.0. The same license applies here; see LICENSE.

The associated paper is https://doi.org/10.7554/eLife.93357. Its data-availability statement cites this exact Zenodo record. Later Zenodo versions and resting-state data are not included.

## Scope and file reconciliation

The pinned source contains **91 files: 90 FIF recordings and trigger_description.txt**. This deposit contains **72 FIF recordings**, each with a MEG JSON sidecar, channels.tsv, events.tsv and events.json: 30 first-localizer recordings, 30 second-localizer recordings and 12 cued-recall recordings. There are 30 participant rows and 30 subject directories. The paper reports 30 retained participants after replacing one excluded participant; the pinned source also contains 30 distinct recording prefixes.

The original conversion excluded the 18 files listed below because its filename filter classified the literal `_test_` token as test/pilot data (the conversion log reports `test_or_pilot: 18`). This was a filename-filter error: the source identifies these as study testing recordings, not pilots. They remain outside this explicitly documented subset; no scientific exclusion is claimed. Files using `_testing_` were retained. No recording content is added or removed by this metadata revision.

Omitted source recordings, all for the filename-filter reason above:

- `DSMR103_test_trans[localizer1]_tsss_mc.fif`
- `DSMR101_test_trans[localizer1]_tsss_mc.fif`
- `DSMR111_test_trans[localizer1]_tsss_mc.fif`
- `DSMR113_test_trans[localizer1]_tsss_mc.fif`
- `DSMR114_test_trans[localizer1]_tsss_mc.fif`
- `DSMR117_test_trans[localizer1]_tsss_mc.fif`
- `DSMR119_test_trans[localizer1]_tsss_mc.fif`
- `DSMR121_test_trans[localizer1]_tsss_mc.fif`
- `DSMR122_test_trans[localizer1]_tsss_mc.fif`
- `DSMR123_test_trans[localizer1]_tsss_mc.fif`
- `DSMR124_test_trans[localizer1]_tsss_mc.fif`
- `DSMR125_test_trans[localizer1]_tsss_mc.fif`
- `DSMR126_test_trans[localizer1]_tsss_mc.fif`
- `DSMR127_test_trans[localizer1]_tsss_mc.fif`
- `DSMR128_test_trans[localizer1]_tsss_mc.fif`
- `DSMR129_test_trans[localizer1]_tsss_mc.fif`
- `DSMR130_test_trans[localizer1]_tsss_mc.fif`
- `DSMR131_test_trans[localizer1]_tsss_mc.fif`

The remaining omitted source file, `trigger_description.txt`, is documentation rather than a recording. Its trigger meanings are incorporated into events.json and cited there; the source text file itself is not copied. No anatomical images, participant speech recordings, or behavioural exports are supplied by this pinned source inventory or included here.

## Task labels

The existing task labels retain normalized upstream filename tokens:

| BIDS task label | Source condition | Number of recordings |
|---|---|---:|
| localizer1translocalizer1tsssmc | First functional-localizer part, transformed to the initial localizer head position and Maxwell-filtered upstream | 30 |
| localizer2translocalizer1tsssmc | Second functional-localizer part, with the same upstream processing | 30 |
| testingtranslocalizer1tsssmc | Cued-recall testing, with the same upstream processing | 12 |

Subject labels preserve the source recording prefixes, with one label per retained person. No demographic values or cross-study participant matching were added.

## Acquisition, processing and physical units

The paper reports a MEGIN/Elekta TRIUX with 306 MEG sensors (102 magnetometers and 204 planar gradiometers), acquired at **1000 Hz** with a **0.1–330 Hz acquisition band-pass**. The deposited FIF recordings also use **1000 Hz**. The source describes MaxFilter processing and movement correction to the initial localizer head position; this is why DatasetType is derivative. Later analysis preprocessing described in the paper is not asserted to have been applied to this deposit.

Each deposited recording has 331 channels: 306 MEG sensor channels, 12 other MEG/system channels, nine head-localization channels, three miscellaneous biological channels and one stimulus channel. Channel units are read from FIF header unit codes: magnetometers T, planar gradiometers T/m, and voltage-valued biological/active-shielding channels V. Channels whose FIF header has no physical unit remain n/a. STI101 is represented as dimensionless trigger codes (n/a), even though its acquisition header uses a voltage unit. Channel-count fields reconcile with channels.tsv, including three miscellaneous channels per recording.

The existing conversion removed recording dates, subject information, experimenter, free-text description and project fields from FIF headers. It applied no additional signal filtering, resampling or re-referencing. This revision changes metadata and event descriptions only.

## Events

The 72 events.tsv files contain **51,439 rows** in total. These retain the raw STI101 trigger codes and their stored sample/onset timing. The localizer and testing trigger tables in the pinned source define different code sets, and each events.json uses the appropriate table. Image/item numbers remain source stimulus codes; no semantic image labels are invented. Other localizer codes retain the source's generic debugging description. No event rows are added, removed or retimed by this revision.

## Ethics

The paper's Participants section states:

> The study was approved by the ethics committee of the Medical Faculty Mannheim of Heidelberg University (ID: 2020-609).

This exact sentence is stored in EthicsApprovals. The paper additionally describes written consent to share anonymized raw and processed data in an open-access repository.

## Recording duration and quality report

FIF headers sum to **19.304444 hours** across the 72 deposited recordings (sample counts divided by sampling frequency). The recording probe read all 72 files and found no corrupt, all-NaN or entirely flat recordings. The [NeuralReport](derivatives/neuralreport/report.html) provides light-tier QC for a subset of three participants; it is not a full-cohort scientific analysis. The QC loader uses the FIF first-sample offset to align its timeline and event onsets; the deposited signals and events.tsv files are unchanged.
