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

- [x] No need for this script if we set alpha to a high value in sif_embedding_perso.py.

- doc2vec_model.py

- [x] avoid_inference = False
- [x] include_genres = False
- [x] include_categories = True
- [x] include_app_ids = True

- sentence_baseline.py

TODO

- word_mover_similarity.py

- [x] Too slow.
