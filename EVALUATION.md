# Gahwa v1.1: Statistics and Evaluation

These statistics and coverage results correspond to Gahwa v1.1.

## Statistics

| Inventory | Count |
| --- | ---: |
| Entries | 28,661 |
| Distinct lemmas (L) | 8,620 |
| Distinct lemma–POS pairs (LP) | 9,159 |
| Distinct lemma–POS–gloss triples (LPG) | 11,332 |
| Records attributed to Gumar Ann | 20,511 |
| Records attributed to AE Verb Lexicon | 7,788 |
| Records attributed to Gulf Wiktionary | 1,247 |

L, LP, and LPG count distinct values of Lemma, Lemma + POS, and Lemma + POS + English_Gloss, respectively, using the released fields as stored. LPG uses the complete English_Gloss field.

Source counts refer to retained records carrying each source label. Records attributed to more than one source are counted under each source, so these counts overlap.

## Evaluation

We evaluate Gahwa through automatic coverage analysis of three Emirati datasets, GumarAE, Mixat, and the Ramsa Corpus, against existing Arabic morphological resources.

### Datasets

To our knowledge, no independent Emirati lexical gold standard is available. We therefore use three Emirati datasets as in-domain diagnostics of practical lexical coverage. For all of these sets, we remove punctuation- or symbol-only items, digit-containing items, foreign-language or web markers, and Arabic strings with attached symbols.

| Dataset | Tokens | Types |
| --- | ---: | ---: |
| GumarAE | 9,052,103 | 442,230 |
| Mixat | 91,865 | 15,636 |
| Ramsa Corpus | 26,489 | 7,873 |

### Coverage

GLF uses `calima-glf-01`, EGY uses `calima-egy-r13` (only analyses marked `[CALIMA]`), and MSA uses `camel-morph-msa-v1.2.2`. ANY is their union.

A type is in-vocabulary (INV) if any analyzer returns an analysis, and out-of-vocabulary (OOV) otherwise. Because the CAMeL Tools GLF analyzer does not provide English glosses, we evaluate Gahwa at the Lemma-POS (LP) level. POS matching is largely a case-insensitive identity mapping between the two tagsets.

We use two LP matching conditions: Exact compares lemma strings as given, whereas dediacritized matching (Dediac) strips Arabic diacritics before comparison. LP-match columns use analyzer-covered output as the denominator, while effective coverage uses the full evaluation corpus. All values below are percentages.

#### GumarAE

| Analyzer | INV types | INV tokens | Gahwa types Exact | Gahwa types Dediac | Gahwa tokens Exact | Gahwa tokens Dediac | Effective Exact | Effective Dediac |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GLF | 37.5 | 83.7 | 91.9 | 98.2 | 97.5 | 99.6 | 81.6 | 83.4 |
| EGY | 35.9 | 79.3 | 54.2 | 75.0 | 73.6 | 86.7 | 58.4 | 68.7 |
| MSA | 52.0 | 87.3 | 36.3 | 63.5 | 50.4 | 83.2 | 44.0 | 72.6 |
| ANY | 63.3 | 93.3 | 70.1 | 79.4 | 92.4 | 94.9 | 86.3 | 88.6 |
| ANY + RepNorm | 84.4 | 97.3 | 71.7 | 80.0 | 91.9 | 94.4 | 89.4 | 91.9 |

#### Mixat

| Analyzer | INV types | INV tokens | Gahwa types Exact | Gahwa types Dediac | Gahwa tokens Exact | Gahwa tokens Dediac | Effective Exact | Effective Dediac |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GLF | 70.8 | 89.6 | 93.9 | 99.1 | 97.9 | 99.8 | 87.7 | 89.4 |
| EGY | 75.8 | 91.0 | 59.5 | 81.3 | 73.6 | 88.5 | 67.0 | 80.5 |
| MSA | 87.8 | 95.7 | 43.5 | 73.1 | 47.8 | 80.7 | 45.8 | 77.2 |
| ANY | 95.6 | 98.8 | 79.8 | 86.5 | 92.8 | 95.3 | 91.6 | 94.1 |
| ANY + RepNorm | 95.9 | 98.8 | 79.8 | 86.5 | 92.8 | 95.3 | 91.7 | 94.2 |

#### Ramsa Corpus

| Analyzer | INV types | INV tokens | Gahwa types Exact | Gahwa types Dediac | Gahwa tokens Exact | Gahwa tokens Dediac | Effective Exact | Effective Dediac |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GLF | 66.6 | 81.7 | 95.1 | 99.4 | 97.9 | 99.8 | 80.0 | 81.6 |
| EGY | 76.8 | 88.1 | 56.7 | 76.4 | 70.0 | 84.3 | 61.7 | 74.3 |
| MSA | 90.7 | 96.3 | 40.3 | 70.0 | 44.3 | 79.6 | 42.7 | 76.6 |
| ANY | 95.4 | 98.3 | 75.7 | 82.3 | 85.8 | 90.4 | 84.3 | 88.9 |
| ANY + RepNorm | 95.8 | 98.4 | 75.6 | 82.3 | 85.8 | 90.4 | 84.4 | 89.0 |

## Repeated-letter normalization

We apply repeated-letter normalization (RepNorm) to all OOV forms by progressively collapsing repeated character sequences. We first reduce each repeated sequence to at most two characters; if the resulting form remains OOV, we reduce it further to a single character. The ANY + RepNorm rows above report coverage with this normalization.

## Limitations

We acknowledge that these matches may not necessarily be the correct analysis in context, but represent a possible analysis nonetheless.

One resource used to construct Gahwa, Gumar Ann, is derived from material related to GumarAE, although it represents only about 1.5% of its size. Coverage estimates also depend on the available morphological analyzers, whose own lexical limitations may underestimate the true coverage of Gahwa.
