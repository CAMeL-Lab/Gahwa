# Gahwa: A Computational Lexicon for Emirati Arabic

## About

Gahwa is a publicly available, machine-readable lexicon for Emirati Arabic. It combines and enriches lexical information from multiple existing resources.

Each record links an entry form to its lemma and includes part-of-speech annotations, root information, English glosses, a Modern Standard Arabic lemma equivalent, lemma frequencies, and source information.

Gahwa is introduced in our [ArabicNLP 2026 paper](https://aclanthology.org/2026.arabicnlp-main.16/).

## Download

Download a specific version of Gahwa from [Releases](https://github.com/Alzaabi-S/Gahwa_testv1/releases).

## Data Format

The dataset is provided in TSV and Excel formats. Both files contain the same entries and columns. The TSV is UTF-8 encoded, with a header row and tab-separated fields.

The following table lists the dataset column names and their respective descriptions.

| Column | Description |
| --- | --- |
| Source | Original source of the lexical entry. |
| Index | Sequential record number within this release. |
| Root | Arabic root letters separated by dots, or NTWS (non-templatic word stem). |
| Type | LEMMA, WORD, or PHRASE. |
| Entry | Base word form represented by the record. |
| Lemma | Lemma linked to the represented form. |
| CAMeL_POS | Fine-grained part-of-speech morphological category. |
| POS | Core part-of-speech category. |
| English_Gloss | English gloss of the lemma. |
| MSA_Lemma | Modern Standard Arabic lemma equivalent. |
| CAMeLBERT_Freq | Lemma frequency from CAMeLBERT-Mix counts. |
| Source_ID | Identifier in the source resource; N/A when unavailable. |
| Root Verified | TRUE when marked verified; blank otherwise. |
| MSA Lemma Verified | TRUE when marked verified; blank otherwise. |

Spaces in multiword entries and English gloss expressions are represented by underscores. Source attribution and root alternatives are retained when records are merged.

## Evaluation

For detailed evaluation results and dataset statistics for v1.1, see [EVALUATION.md](EVALUATION.md).

## Changelog

For the version history, see [CHANGELOG.md](CHANGELOG.md).

## Citation

If you use Gahwa, please cite:

```bibtex
@inproceedings{alzaabi-etal-2026-gahwa,
  title = {Gahwa: A Computational Lexicon for Emirati Arabic},
  author = {Alzaabi, Saeed and Khalifa, Salam and Saeed, Mostafa and
            Dibas, Shahd and Aldarmaki, Hanan and Habash, Nizar},
  booktitle = {Proceedings of The Fourth Arabic Natural Language Processing Conference},
  year = {2026},
  pages = {219--227},
  publisher = {Association for Computational Linguistics},
  url = {https://aclanthology.org/2026.arabicnlp-main.16/}
}
```

## License

The Gahwa dataset is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

## Contact

- Saeed Alzaabi: [saeed.alzaabi@nyu.edu](mailto:saeed.alzaabi@nyu.edu)
- Salam Khalifa: [salam.khalifa@nyu.edu](mailto:salam.khalifa@nyu.edu)
- Mostafa Saeed: [mostafa.saeed@nyu.edu](mailto:mostafa.saeed@nyu.edu)
- Shahd Dibas: [shahd.dibas@mbzuai.ac.ae](mailto:shahd.dibas@mbzuai.ac.ae)
- Hanan Aldarmaki: [hanan.aldarmaki@mbzuai.ac.ae](mailto:hanan.aldarmaki@mbzuai.ac.ae)
- Nizar Habash: [nizar.habash@nyu.edu](mailto:nizar.habash@nyu.edu)
