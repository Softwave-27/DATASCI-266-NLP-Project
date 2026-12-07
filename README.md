# How Misspellings and Abbreviations Affect Disease Name Recognition in Biomedical Abstracts

Prince Hossain · DATASCI 266, Natural Language Processing

Can training on misspellings help a model recognize a disease name when a letter changes? This project compares BERT and BioBERT on the NCBI Disease Corpus. Each model trained on clean text, clean text plus random errors, and clean text plus human-informed errors.

[(PDF)](paper/How_Misspellings_and_Abbreviations_Affect_Disease_Name_Recognition_in_Biomedical_Abstracts_Prince_Hossain.pdf)

## Results

| Question | File |
| --- | --- |
| How did each run score on clean and altered abstracts? | [Precision, recall and F1 for all 126 evaluations](results/final_ner_v1/metrics.csv) |
| How do the main paper results average across seeds? | [Clean and noisy F1, mean and sample standard deviation](results/final_ner_v1/paper_table.csv) |
| Which disease mentions contained a typo, and which did the models find? | [Edited mentions and model predictions](results/mention_review/mention_examples.csv) |
| What changed when a full disease name was abbreviated? | [Paired predictions for the full name and its abbreviation](results/casi_abbreviations_v1/paired_mentions.csv) |

The main experiment used two models, three training conditions and three seeds (42, 43 and 44). Each of the 18 runs was evaluated on the same test abstracts in seven forms: the original text and two kinds of spelling errors at 5%, 10% and 20% of eligible words. In the summary table, `human_average` is the mean F1 across the three human-informed test rates for each run. CSV scores are on a 0–1 scale and  F1 on a 0–100 scale. The abbreviation test counts exact matches on the same 15 mentions under each condition.

## Notebooks

| Order | Notebook | Purpose |
| --- | --- | --- |
| 01 | `01_Corpus_and_Spelling_Data.ipynb` | Download the source files and read the corpus splits and spelling pairs. |
| 02 | `02_Labels_and_Spelling_Augmentation.ipynb` | Align disease labels and build matched versions of the text with spelling errors. |
| 03 | `03_WordPiece_Windows.ipynb` | Tokenize the abstracts and divide them into model inputs. |
| 04 | `04_Train_and_Evaluate.ipynb` | Train the models and score exact disease spans on the seven test sets. |
| 05 | `05_Edited_Mentions.ipynb` | Compare training conditions on the disease mentions that contain an edit. |
| 06 | `06_Clinical_Abbreviations.ipynb` | Compare predictions before and after each abbreviation substitution. |
| 07 | `07_Results_and_Figures.ipynb` | Summarize the runs and plot the paired comparisons. |
