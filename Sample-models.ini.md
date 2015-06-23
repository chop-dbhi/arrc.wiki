    #CONFIGURATION INPUTS FOR model_persist.py
    #ASSUMPTIONS:
    #scikit-learn version 0.16
    #scikit-learn CountVectorizer used in pipeline for feature generation
    #arrc.learn.nlp.textprocessor used to preprocess text before input to CountVectorizer
    #arrc.learn.sklearn_extensions.SparseToArray used to convert CountVectorizer sparse array to full array for
    #Decision Tree and RandomForest models
    #unspecified parameters will use scikit-learn defaults

    #INNER EAR REGION PARAMETERS
    [inner_vectorizer]
    analyzer: word
    binary: False
    ngram_range_start: 1
    ngram_range_stop: 3

    [inner_classifier]
    type: LinearSVC
    C: 0.1

    #MIDDLE EAR REGION PARAMETERS
    [middle_vectorizer]
    analyzer: char_wb
    binary: False
    ngram_range_start: 1
    ngram_range_stop: 3

    [middle_classifier]
    type: RandomForestClassifier
    max_depth: 5
    n_estimators: 150

    #OUTER EAR REGION PARAMETERS
    [outer_vectorizer]
    analyzer: word
    binary: False
    ngram_range_start: 1
    ngram_range_stop: 1

    [outer_classifier]
    type: LogisticRegression
    C: 3.333333

    #MASTOID EAR REGION PARAMETERS
    [mastoid_vectorizer]
    analyzer: word
    binary: False
    ngram_range_start: 1
    ngram_range_stop: 2

    [mastoid_classifier]
    type: LinearSVC
    C: 10.0