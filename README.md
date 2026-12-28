# Mining and land cover in Sri Lanka, 2022

Trained classifiers for the Sentinel-2 optical and Sentinel-1 radar experiments. The manifest pairs each model with its ordered input list. SHA256SUMS records the original model hashes.

- P1-P4: monthly optical and radar experiments
- P5-P7: monthly fusion and selected monthly features
- P8-P11: temporal summaries and selected temporal features
- P12: 25 monthly and 15 temporal features
- TOTAL: 544 features, with a separate 59-component PCA pipeline

The P10 comparison includes Random Forest, linear SVM and Extra Trees alongside the common 200-tree experiment.

## Prediction

Only load trusted joblib files. Prepare a matrix X with one row per pixel and columns in the exact feature order in the manifest. Use the original 2022 preprocessing and mask missing observations before prediction. The PCA pipeline accepts the full stack.

    import joblib
    model = joblib.load('models/P7_ExtraTrees_200.joblib')
    labels = model.predict(X)

Class IDs: 1 mining, 2 water, 3 bare soil, 4 vegetation, 5 agriculture, 6 built-up, 7 rock exposure. Zero denotes unmapped pixels in the maps.

This archive includes fitted models and input names. Source imagery, sample locations and training data are excluded.
