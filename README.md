# Breath sound classification with HeAR embeddings

This project classifies short breath sound clips as normal or abnormal. It uses Google's HeAR audio model to turn each clip into an embedding, then trains simple classifiers on top.

## Data

Clips come from [SPRSound](https://github.com/SJTU-YONGFU-RESEARCH-GRP/SPRSound), an open paediatric respiratory sound dataset.

| Label | Sounds included |
|---|---|
| Normal (0) | Normal |
| Abnormal (1) | Wheeze, Wheeze+Crackle, Rhonchi, Stridor |

Recordings marked "Poor Quality" are skipped. Other event types, such as crackles on their own, are left out.

## Method

1. Cut each recording into its annotated sound events.
2. Resample to 16 kHz and trim or pad each clip to 2 seconds.
3. Generate a 512-dimension HeAR embedding for each clip.
4. Train four classifiers on 5,695 clips and test on 815.

## Results

Test set of 815 clips (688 normal, 127 abnormal). Precision, recall and F1 are for the abnormal class.

| Model | Precision | Recall | F1 | AUC |
|---|---|---|---|---|
| MLP (128, 64) | 0.89 | 0.91 | 0.90 | 0.987 |
| Linear SVM | 0.93 | 0.82 | 0.87 | 0.987 |
| Logistic regression | 0.90 | 0.80 | 0.85 | 0.981 |
| Random forest | 0.97 | 0.70 | 0.81 | 0.979 |

The MLP missed the fewest abnormal clips.

## Limitations

- The test clips come from SPRSound's 2022 intra-subject test set, which uses children who are also in the training data. Expect lower scores on new patients. Testing on the inter-subject set is the next step.
- The labels describe sounds, not diagnoses. An abnormal clip does not mean asthma. Some variable names in the notebooks still say "asthma" from an earlier version.
- The data comes from children only.
- This is research code and is not for clinical use.

## Run it

Both notebooks were written for Google Colab and read and write files on Google Drive.

1. `Generate_Audio_Embeddings.ipynb` downloads SPRSound, cuts the clips and saves the embeddings. You need a Hugging Face account with access to `google/hear`.
2. `Model_Training.ipynb` loads the embeddings, trains the four models and reports the results.

## License

Apache 2.0
