An in-depth commentary is provided on the [Commentary](Commentary) page.
Overall, I would suggest to match store descriptions with:
-   either [Term Frequency * Inverse Document Frequency (Tf-Idf)](baseline_0),
-   or a weighted average of GloVe word embeddings, with Tf-Idf reweighting, after removing some components:
    - either [only sentence components](sif_embedding_glove_cosine_sent_comp_10),
    - or [both sentence and word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10_sent_comp_10) (for slighly better results, by a tiny margin).

A retrieval score can be computed, thanks to a ground truth of games set in the same fictional universe.
Alternative scores can be computed as the proportions of genres or tags shared between the query and the retrieved games.

When using average of word embeddings as sentence embeddings:
-   removing only [sentence components](https://openreview.net/forum?id=SyK00v5xx) provided a very large increase of the score (+105%),
-   removing only [word components](https://openreview.net/forum?id=HkuGJ3kCb) provided a large increase of the score (+51%),
-   removing both components provided a very large increase of the score (+108%),
-   relying on a weighted average instead of a simple average lead to better results,
-   Tf-Idf reweighting lead to better results than [Smooth Inverse Frequency](https://openreview.net/forum?id=SyK00v5xx) reweighting,
-   GloVe word embeddings lead to better results than Word2Vec.

![Influence of the removal of sentence components (the same fictional universe)](img/plot.png)

Plot on a smaller range, and with a tweak to dismiss the retrieved game which is the query itself:

![Influence of the removal of sentence components (the same fictional universe), on a smaller range](img/plot_small_range.png)

Similar plots with alternative retrieval scores:
-   based on the proportion of genres shared,

![Influence of the removal of sentence components (sharing genres)](img/plot_genres_small_range.png)

-   based on the proportion of tags shared.

![Influence of the removal of sentence components (sharing tags)](img/plot_tags_small_range.png)

A table with scores for each major experiment is [available](steam_descriptions).
For each game series, the score is the number of games from this series which are found among the top 10 most similar games (excluding the query). The higher the score, the better the retrieval.

Results can be accessed from the following links:

# Google's Universal Sentence Encoder

-   [Cosine similarity](Universal_Sentence_Encoder_with_cosine_similarity)
-   [Minkowski distance](Universal_Sentence_Encoder_with_Minkowski_distance)

# Baselines

## Term Frequency * Inverse Document Frequency (Tf-Idf)

-   [Corpus as Bag-of-Words (BoW)](baseline_0)
-   [Corpus as BoW with unit vectors](baseline_0_normalize_vectors)
-   [Corpus as BoW with soft cosine similarity](baseline_0_soft_cosine)

## Latent Semantic Indexing (LSI/LSA)

-   [Corpus as Bow with 100 topics](baseline_1)
-   [Corpus as Bow with 200 topics](baseline_1_num_topics_200)
-   [Corpus as BoW with 200 topics and with unit vectors](baseline_1_num_topics_200_normalize_vectors)
-   [Corpus as Tf-Idf with 100 topics](baseline_2)

## Random Projections (RP)

-   [Corpus as Bag-of-Words](baseline_3)
-   [Corpus as Tf-Idf](baseline_4)

## Latent Dirichlet Allocation (LDA)

-   [Corpus as Bag-of-Words](baseline_5)
-   [Corpus as Tf-Idf](baseline_6)

## Hierarchical Dirichlet Process (HDP)

-   [Corpus as Bag-of-Words](baseline_7)
-   [Corpus as Tf-Idf](baseline_8)

# Doc2Vec

## AppIDs

-   [With inference](doc2_vec_appIDs)
-   [Without inference](doc2_vec_appIDs_without_inference)

## AppIDs and categories

-   [With inference](doc2_vec_appIDs_categories)
-   [Without inference](doc2_vec_appIDs_categories_without_inference)

## AppIDs and genres

-   [With inference](doc2_vec_appIDs_genres)
-   [Without inference](doc2_vec_appIDs_genres_without_inference)

## AppIDs, categories and genres

-   [With inference](doc2_vec_appIDs_categories_genres)
-   [Without inference](doc2_vec_appIDs_categories_genres_without_inference)

# Weighted average of word embeddings

## GloVe

### Main results

-   [Cosine similarity](sif_embedding_glove_cosine)
-   [Minkowski distance](sif_embedding_glove_minkowski)

### Removing sentence components

-   [Cosine: remove 1 sentence component](sif_embedding_glove_cosine_sent_comp_1)
-   [Cosine: remove 2 sentence components](sif_embedding_glove_cosine_sent_comp_2)
-   [Cosine: remove 10 sentence components](sif_embedding_glove_cosine_sent_comp_10)
-   [Cosine: remove 14 sentence components](sif_embedding_glove_cosine_sent_comp_14)
-   [Cosine: remove 15 sentence components](sif_embedding_glove_cosine_sent_comp_15)

### Removing word components

-   [Substract mean from word vectors](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_0)
-   [Remove 1 word component](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_1)
-   [Remove 2 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_2)
-   [Remove 10 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10)

### Removing both sentence and word components

-   [Remove 10 sentence components and 10 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10_sent_comp_10)
-   [Ditto, and replace Tf-Idf weights](sif_embedding_glove_toggle_use_idf_weights_toggle_preprocess_word_vectors_num_comp_10_sent_comp_10)

### Tweaks

-   [Replace Tf-Idf weights](sif_embedding_glove_toggle_use_idf_weights)
-   [Unit vectors](sif_embedding_glove_toggle_use_unit_vectors)
-   [Non-weighted average](sif_embedding_glove_with_non_weighted_average)
-   [Without counting words out of vocabulary](sif_embedding_glove_toggle_count_words_out_of_vocabulary)

## Word2Vec

### Main results

-   [Cosine similarity](sif_embedding_cosine_sent_comp_0)
-   [Minkowski distance](sif_embedding_minkowski_sent_comp_0)

### Cosine: removing sentence components

-   [Cosine: remove 1 sentence component](sif_embedding_cosine_sent_comp_1)
-   [Cosine: remove 2 sentence components](sif_embedding_cosine_sent_comp_2)
-   [Cosine: remove 10 sentence components](sif_embedding_cosine_sent_comp_10)

### Minkowski: removing sentence components

-   [Minkowski: remove 1 sentence component](sif_embedding_minkowski_sent_comp_1)
-   [Minkowski: remove 2 sentence components](sif_embedding_minkowski_sent_comp_2)
-   [Minkowski: remove 10 sentence components](sif_embedding_minkowski_sent_comp_10)
