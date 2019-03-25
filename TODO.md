# Commentary

- universal_sentence_encoder.py

- [x] use_cosine_similarity = True

- sif_embedding_perso.py

- [x] use_glove_with_spacy = True
- [x] use_cosine_similarity = True
- [x] num_removed_components_for_sentence_vectors = 0
- [x] count_words_out_of_vocabulary = True
- [x] use_idf_weights = True
- [x] alpha = 1e-3 # only relevant if use_idf_weights = False  # set to a high value, e.g. 99, to have a nearly non-weighted average
- [x] use_unit_vectors = False
- [x] pre_process_word_vectors = True ; num_removed_components_for_word_vectors = 0

- sentence_models.py

- [x]  Skipped in favor of setting alpha to a high value in sif_embedding_perso.py.

- doc2vec_model.py

- [x] avoid_inference = False
- [x] include_genres = False
- [x] include_categories = True
- [x] include_app_ids = True

- sentence_baseline.py

- [x] chosen_model_no:
    - [x] between 0 and 8 for Tf-Idf (0), LSI (1,2) , RP (3,4), LDA (5,6), HDP (7,8)
    - [x] 9 for Word2Vec. Skipped in favor of sif_embedding_perso.py.
- [x] use_spacy = True # only relevant if model is Word2Vec (chosen_model_no=9). Skipped in favor of sif_embedding_perso.py.
- [x] use_soft_cosine_similarity = True # only relevant if model is NOT Word2Vec. Done for baseline n°0, skipped for others.
- [x] num_topics for:
    - [x] lsi (chosen_model_no=1,2). Done for baseline n°1.
    - [x] rp (chosen_model_no=3,4). Skipped.
    - [x] lda (chosen_model_no=5,6). Skipped.
- [x] parameters of Dictionary: dct.filter_extremes(). Skipped.
    - [x] no_below=5
    - [x] no_above=0.5
- [x] whether to normalize vectors:
    - [x] tfidf_model = TfidfModel(corpus, id2word=dct, normalize=False) for tf-idf models (chosen_model_no=0,2,4,6,8). Done for baseline n°1.
    - [x] wv.init_sims(replace=True) for Word2Vec (chosen_model_no=9) without spaCy. Skipped in favor of sif_embedding_perso.py.

- word_mover_similarity.py

- [x] Too slow.
