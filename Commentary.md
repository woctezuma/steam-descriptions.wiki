# Google's Universal Sentence Encoder

Matches obtained with cosine similarity and Minkowski distance are identical. The reason could be that Google's Universal Sentence Encoder likely normalizes its output.

## Interesting matches

![Hunter](https://i.imgur.com/qGggcR5.jpg)
---
![Warthunder](https://i.imgur.com/0YyoM4U.jpg)
---
![Celeste](https://i.imgur.com/8mndXEb.png)
---
![Robocraft](https://i.imgur.com/12OnFz6.png)
---
![TF2 gatling gun](https://i.imgur.com/KgIljHw.png)
---
![GTA 5](https://i.imgur.com/LmxBQYl.png)
---
![Day of Defeat](https://i.imgur.com/8cFpvEw.jpg)
---
![Evolve](https://i.imgur.com/YpvRdGt.png)
---
![Civ 5](https://i.imgur.com/X5ecBiM.jpg)
---
Physics:
![HL 2](https://i.imgur.com/4c82fY4.jpg)
---
Zombie disease:
![No more room in hell](https://i.imgur.com/cUlgYBU.jpg)
---
Wasteland:
![Borderlands 2](https://i.imgur.com/e0uBAUo.png)
---
Truck simulator:
![EuroTruck](https://i.imgur.com/DXEQSRm.jpg)
---
Dinosaurs:
![ARK Fittest](https://i.imgur.com/wYIxYfN.jpg)
---
Medieval fights:
![Chivalry](https://i.imgur.com/PR9A9E0.jpg)
---
Basketball:
![Basketball](https://i.imgur.com/IKcUd3r.jpg)
---
Horror:
![Outlast](https://i.imgur.com/c3DIhwV.png)

## Close matches

![Witcher 2](https://i.imgur.com/WlDBJ1u.jpg)
---
![Witcher 3](https://i.imgur.com/45LCnSs.png)
---
![L4D](https://i.imgur.com/VVPv06Z.png)
---
![L4D 2](https://i.imgur.com/3HhUnrX.png)
---
![Do not starve](https://i.imgur.com/i5cEPXS.jpg)
---
![Do not starve Together](https://i.imgur.com/oWiBdH1.jpg)
---
![Bioshock](https://i.imgur.com/Ax6n9Ac.png)
---
![Bioshock Infinite](https://i.imgur.com/rBoi2o2.png)
---
![Fallout New Vegas](https://i.imgur.com/PQma2w6.png)
---
![Fallout 4](https://i.imgur.com/g9BnWtn.jpg)
---
![HL deathmatch](https://i.imgur.com/SKzkgUr.png)
---
![HL2 episode 1](https://i.imgur.com/qJEPqdA.png)
---
![HL2 lost coast](https://i.imgur.com/keRmU86.png)
---
![HL Blue Shift](https://i.imgur.com/LYBHY0T.png)
---
![CS](https://i.imgur.com/GmlnpMK.png)
---
![Portal 2](https://i.imgur.com/aip8ZI9.jpg)
---
![Abe](https://i.imgur.com/DIyp9ab.jpg)
---
![Hitman 2](https://i.imgur.com/ur2NXTO.png)
---
![Payday 2](https://i.imgur.com/3dycIcf.png)
---
![Skyrim](https://i.imgur.com/Dy9WLWS.jpg)
---
![Life is Strange](https://i.imgur.com/mXwOzgx.jpg)
---
![Age of Empires II](https://i.imgur.com/mzAdJKu.png)
---
[Call of Duty](https://i.imgur.com/zo4vxMx.jpg)
---
![Cities Skylines](https://i.imgur.com/gp8f97K.jpg)
---
![GTA 4](https://i.imgur.com/qFosk7N.png)
---
![Icarus](https://i.imgur.com/iic7xb1.png)

# Baselines

## Term Frequency * Inverse Document Frequency (Tf-Idf)

-   [Corpus as Bag-of-Words (BoW)](baseline_0)

Straightforward matches of words:

Battle Royale:
![Last Man Standing](https://i.imgur.com/sIELIBc.jpg)
---
Mountain climbing:
![Celeste](https://i.imgur.com/DMgcMvu.jpg)
---
Cards:
![Elder Scrolls Legends](https://i.imgur.com/URrl3Tx.jpg)
---
![Witcher](https://i.imgur.com/fH7gjaS.png)
---
![Neverwinter](https://i.imgur.com/zztvDnF.png)
---
![Chivalry](https://i.imgur.com/UkoDt3a.jpg)
---
![CS](https://i.imgur.com/7ZwcLTL.png)
---
![Deer Hunter](https://i.imgur.com/kCARYiY.jpg)
---
Vegas:
![Vegas](https://i.imgur.com/nc1LoER.jpg)
---
Rockets:
![Rocket League](https://i.imgur.com/XW4wk7P.jpg)
---
Monster Hunter (literally):
![Monster Hunter World](https://i.imgur.com/3587NOu.jpg)
---
Icarus:
![Guns of Icarus](https://i.imgur.com/iteEWwD.jpg)
---
![EuroTruck](https://i.imgur.com/NMcedvQ.jpg)
---
![Wallpaper Engine](https://i.imgur.com/KuYBvHv.jpg)
---
![Basketball](https://i.imgur.com/Vlb9Wcj.jpg)

Good at detection sequels:

![Amnesia](https://i.imgur.com/Cu2H7eU.png)
---
![Hitman 2](https://i.imgur.com/O1nOfhy.png)
---
![Payday 2](https://i.imgur.com/MJdBvOh.png)
---
![TF](https://i.imgur.com/rcdOPvc.png)
---
![TF2](https://i.imgur.com/9OcOnGU.png)
---
![L4D](https://i.imgur.com/yechexg.png)
---
![L4D2](https://i.imgur.com/1veLucO.png)
---
![HL2 lost coast](https://i.imgur.com/rEFtUze.png)
---
![HL2 deathmatch](https://i.imgur.com/omrR4k9.png)
---
![CS source](https://i.imgur.com/5Z9oX3J.png)
---
![Portal](https://i.imgur.com/BSx4Hsh.png)
---
![Portal 2](https://i.imgur.com/388wCCK.jpg)
---
![CS condition zero](https://i.imgur.com/ptcYuN8.png)
---
![GTA 4](https://i.imgur.com/HjnZTqB.png)
---
![GTA 5](https://i.imgur.com/vY4TTQj.png)
---
![Skyrim](https://i.imgur.com/51WVo61.jpg)
---
![Civ 5](https://i.imgur.com/GrvdECG.jpg)
---
By the devs of Far Cry and Crysis:
![Warface](https://i.imgur.com/qxLofxT.jpg)
---
![Borderlands 2](https://i.imgur.com/Dg0bros.png)
---
![Rainbow Six](https://i.imgur.com/4B70aGC.jpg)
---
![CS zombie](https://i.imgur.com/JfPbPEG.png)
---
![Do not starve together](https://i.imgur.com/FXhPIm5.png)
---
![Day of Defeat](https://i.imgur.com/3XjJ9FC.png)
---
![Abe](https://i.imgur.com/UTK7wI5.png)
---
![Half-Life](https://i.imgur.com/J7vEVaN.png)
---
![HL Force](https://i.imgur.com/eJ2xJIm.png)
---
![HL Blue](https://i.imgur.com/5qDdVbG.png)
---
![ARK](https://i.imgur.com/PTOFyAy.png)
---
![ARK Fittest](https://i.imgur.com/3Zkhvjj.jpg)
---
![Life is Strange](https://i.imgur.com/Nhg71uq.png)
---
![Tomb Raider](https://i.imgur.com/Za4nKlw.png)
---
![Age of Empires 2](https://i.imgur.com/ZVAws7W.png)
---
![Fallout 4](https://i.imgur.com/z7YCV4M.png)
---
![CoD](https://i.imgur.com/6qr1QkF.png)
---
![Bioshock](https://i.imgur.com/QWSi7MC.png)
---
![Fallout Shelter](https://i.imgur.com/3g0NnwL.png)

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

### Removing word components

-   [Substract mean from word vectors](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_0)
-   [Remove 1 word component](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_1)
-   [Remove 2 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_2)
-   [Remove 10 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10)

### Tweaks

-   [Tf-Idf weights](sif_embedding_glove_toggle_use_idf_weights)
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
