A table with scores for each major experiment is available [here](steam_descriptions).
For each game series, the score is the number of games from this serie which are found among the top 10 most similar games (excluding the query). The higher score, the better retrieval.

# Google's Universal Sentence Encoder

Matches obtained with cosine similarity and Minkowski distance are identical. The reason could be that Google's Universal Sentence Encoder likely normalizes its output.

-   [Cosine similarity](Universal_Sentence_Encoder_with_cosine_similarity)

Overall, good matches of games with similar genre, mechanics or story setting.

## Interesting matches

![Hunter](img/qGggcR5.jpg)
---
![Warthunder](img/0YyoM4U.jpg)
---
![Celeste](img/8mndXEb.png)
---
![Robocraft](img/12OnFz6.png)
---
![TF2 gatling gun](img/KgIljHw.png)
---
![GTA 5](img/LmxBQYl.png)
---
![Day of Defeat](img/8cFpvEw.jpg)
---
![Evolve](img/YpvRdGt.png)
---
![Civ 5](img/X5ecBiM.jpg)
---

Physics:
![HL 2](img/4c82fY4.jpg)
---

Zombie disease:
![No more room in hell](img/cUlgYBU.jpg)
---

Wasteland:
![Borderlands 2](img/e0uBAUo.png)
---

Truck simulator:
![EuroTruck](img/DXEQSRm.jpg)
---

Dinosaurs:
![ARK Fittest](img/wYIxYfN.jpg)
---

Medieval fights:
![Chivalry](img/PR9A9E0.jpg)
---

Basketball:
![Basketball](img/IKcUd3r.jpg)
---

Horror:
![Outlast](img/c3DIhwV.png)

## Close matches

![Witcher 2](img/WlDBJ1u.jpg)
---
![Witcher 3](img/45LCnSs.png)
---
![L4D](img/VVPv06Z.png)
---
![L4D 2](img/3HhUnrX.png)
---
![Do not starve](img/i5cEPXS.jpg)
---
![Do not starve Together](img/oWiBdH1.jpg)
---
![Bioshock](img/Ax6n9Ac.png)
---
![Bioshock Infinite](img/rBoi2o2.png)
---
![Fallout New Vegas](img/PQma2w6.png)
---
![Fallout 4](img/g9BnWtn.jpg)
---
![HL deathmatch](img/SKzkgUr.png)
---
![HL2 episode 1](img/qJEPqdA.png)
---
![HL2 lost coast](img/keRmU86.png)
---
![HL Blue Shift](img/LYBHY0T.png)
---
![CS](img/GmlnpMK.png)
---
![Portal 2](img/aip8ZI9.jpg)
---
![Abe](img/DIyp9ab.jpg)
---
![Hitman 2](img/ur2NXTO.png)
---
![Payday 2](img/3dycIcf.png)
---
![Skyrim](img/Dy9WLWS.jpg)
---
![Life is Strange](img/mXwOzgx.jpg)
---
![Age of Empires II](img/mzAdJKu.png)
---
![Call of Duty](img/zo4vxMx.jpg)
---
![Cities Skylines](img/gp8f97K.jpg)
---
![GTA 4](img/qFosk7N.png)
---
![Icarus](img/iic7xb1.png)

# Baselines

## Term Frequency * Inverse Document Frequency (Tf-Idf)

-   [Corpus as Bag-of-Words (BoW)](baseline_0)

Overall, good matches of sequels, or games set in the same universe. However, matched games can belong to different genres.

### Straightforward matching of words

Battle Royale:
![Last Man Standing](img/sIELIBc.jpg)
---

Mountain climbing:
![Celeste](img/DMgcMvu.jpg)
---

Cards:
![Elder Scrolls Legends](img/URrl3Tx.jpg)
---
![Witcher](img/fH7gjaS.png)
---
![Neverwinter](img/zztvDnF.png)
---
![Chivalry](img/UkoDt3a.jpg)
---
![CS](img/7ZwcLTL.png)
---
![Deer Hunter](img/kCARYiY.jpg)
---

Vegas:
![Vegas](img/nc1LoER.jpg)
---

Rockets:
![Rocket League](img/XW4wk7P.jpg)
---

Monster Hunter (literally):
![Monster Hunter World](img/3587NOu.jpg)
---

Icarus:
![Guns of Icarus](img/iteEWwD.jpg)
---
![EuroTruck](img/NMcedvQ.jpg)
---
![Wallpaper Engine](img/KuYBvHv.jpg)
---
![Basketball](img/Vlb9Wcj.jpg)

### Good at detecting sequels

![Amnesia](img/Cu2H7eU.png)
---
![Hitman 2](img/NQOoJDz.png)
---
![Payday 2](img/MJdBvOh.png)
---
![TF](img/rcdOPvc.png)
---
![TF2](img/9OcOnGU.png)
---
![L4D](img/yechexg.png)
---
![L4D2](img/1veLucO.png)
---
![HL2 lost coast](img/rEFtUze.png)
---
![HL2 deathmatch](img/omrR4k9.png)
---
![CS source](img/5Z9oX3J.png)
---
![Portal](img/BSx4Hsh.png)
---
![Portal 2](img/388wCCK.jpg)
---
![CS condition zero](img/ptcYuN8.png)
---
![GTA 4](img/HjnZTqB.png)
---
![GTA 5](img/vY4TTQj.png)
---
![Skyrim](img/51WVo61.jpg)
---
![Civ 5](img/GrvdECG.jpg)
---

By the devs of Far Cry and Crysis:
![Warface](img/qxLofxT.jpg)
---
![Borderlands 2](img/Dg0bros.png)
---
![Rainbow Six](img/4B70aGC.jpg)
---
![CS zombie](img/JfPbPEG.png)
---
![Do not starve together](img/FXhPIm5.png)
---
![Day of Defeat](img/3XjJ9FC.png)
---
![Abe](img/UTK7wI5.png)
---
![Half-Life](img/J7vEVaN.png)
---
![HL Force](img/eJ2xJIm.png)
---
![HL Blue](img/5qDdVbG.png)
---
![ARK](img/PTOFyAy.png)
---
![ARK Fittest](img/3Zkhvjj.jpg)
---
![Life is Strange](img/Nhg71uq.png)
---
![Tomb Raider](img/Za4nKlw.png)
---
![Age of Empires 2](img/ZVAws7W.png)
---
![Fallout 4](img/z7YCV4M.png)
---
![CoD](img/6qr1QkF.png)
---
![Bioshock](img/QWSi7MC.png)
---
![Fallout Shelter](img/3g0NnwL.png)

-   [Corpus as BoW with unit vectors](baseline_0_normalize_vectors)

Matches obtained with or without normalization of feature vector are identical.

-   [Corpus as BoW with soft cosine similarity](baseline_0_soft_cosine)

Similar matches. However, very slow.

### Interesting matches

![Day of Defeat](img/zI3Xu1H.jpg)
---
![EuroTruck](img/waBlkpS.jpg)
---
![Evolve](img/vcf1zCT.jpg)

## Latent Semantic Indexing (LSI/LSA)

-   [Corpus as Bow with 100 topics](baseline_1)

Mostly unappealing matches: i) sequels are often not retrieved, ii) games from different genres are matched.

![Dead by Daylight](img/SGor04i.png)
---
![Sekiro](img/9yCnnjz.png)

-   [Corpus as Bow with 200 topics](baseline_1_num_topics_200)

Ditto.

![Life is Strange](img/EHyMbOn.jpg)
---
![Amnesia](img/K8wcNbg.jpg)

-   [Corpus as BoW with 200 topics and with unit vectors](baseline_1_num_topics_200_normalize_vectors)

Ditto.

![Trove](img/axqllA5.png)

### Wrong matches

![Witcher 3 wrong](img/NCFNsGB.png)
---
![Witcher 2 wrong](img/MX2iCfn.png)

-   [Corpus as Tf-Idf with 100 topics](baseline_2)

Dragons
![Skyrim](img/3iiRNkf.jpg)
---

Ark:
![ARK Fittest](img/ea6VLAK.jpg)
---

Time mechanics:
![Life is Strange](img/JDlM2CH.png)
---
![Tomb Raider](img/BXelmFO.png)
---

Knights:
![Chivalry](img/rG3lDmU.jpg)
---
![Neverwinter](img/k8esUpD.jpg)
---

Deer hunter:
![Hunter](img/XEelWxd.jpg)
---

Monster hunter:
![Witcher](img/0sf96lA.png)
---
![Witcher 2](img/5hJuZtg.png)
---
![For Honor](img/33vQhbb.png)
---
![The Forest](img/5ih3ONN.png)
---
![Celeste](img/15HdACz.png)
---
![Sekiro](img/CwejX3y.jpg)
---
![Slay the Spire](img/7F6qsri.png)
---

Vault:
![Fallout Shelter](img/lXftDD9.png)

## Random Projections (RP)

-   [Corpus as Bag-of-Words](baseline_3)

Mostly unappealing matches.

![CS GO](img/BosC6zN.png)
---
![Portal 2](img/004LOzh.png)
---
![Tomb Raider](img/9zFs1Qx.jpg)

-   [Corpus as Tf-Idf](baseline_4)

Many unappealing matches. That being said, sequels are often correctly matched.

![Portal 2](img/JZOQnqS.png)
---
![CS Condition Zero](img/wntvUgx.png)
---
![Skyrim](img/fRkcGTk.png)
---
![HL 2](img/tn5uwdt.png)
---
![HL 2 deathmatch](img/aVYM0Ju.png)
---
![Borderlands 2](img/uzdXOYs.png)
---
![Abe](img/D5yDdGY.png)
---
![Hitman](img/4jYPA8S.png)
---
![Payday 2](img/isNato1.png)
---
![Ark](img/0qg6HHA.png)

## Latent Dirichlet Allocation (LDA)

-   [Corpus as Bag-of-Words](baseline_5)

Mostly unappealing matches.

![Portal](img/BOsWgyn.png)
---
![Sekiro](img/1whB2Su.png)
---
![Hitman 2](img/0F4cvas.png)
---
![EuroTruck](img/F5XWjSQ.png)
---
![Cities Skylines](img/InMF8QW.png)
---
![Hunter](img/B96ZlNY.jpg)
---

Mistake GTA 5 for a racing game:
![GTA 5](img/cjYNQNQ.jpg)

-   [Corpus as Tf-Idf](baseline_6)

Mostly unappealing matches. However, there are many original games, which makes the results interesting.

![L4D2](img/WM2Yo7B.png)
---

Thieves:
![Payday 2](img/wqBndZ5.png)
---

War planes:
![War thunder](img/2VLLqr9.png)
---
![EuroTruck](img/dMMu14v.jpg)
---
![Hunter](img/x4awOxi.png)
---
![GTA 4](img/7bwdo8V.png)
---
![Artifact](img/Gb4Ko7l.jpg)

## Hierarchical Dirichlet Process (HDP)

-   [Corpus as Bag-of-Words](baseline_7)

Bugged.

![Bug](img/iNs1hC9.jpg)

-   [Corpus as Tf-Idf](baseline_8)

Ditto.

# Doc2Vec

## AppIDs

-   [With inference](doc2_vec_appIDs)

![Portal 2](img/7fM3NK8.jpg)
---
![CS](img/0fU1C57.png)
---
![Payday 2](img/73i8r1O.png)
---
![Skyrim](img/7c6WtJ1.png)
---
![Civ 5](img/zzKXZHv.jpg)
---
![Monster Hunter](img/bNyBukz.jpg)
---
![Abe](img/dweLRJR.png)
---
![Hitman](img/Gfx8job.png)
---
![TF](img/VlSODjw.png)
---
![Life is Strange](img/vLxdRd8.jpg)
---
![Chivalry](img/3hk3sTy.png)
---
![Hunter](img/q3EIsqj.jpg)
---
![Slay the Spire](img/XzR07Kh.jpg)
---
![Last Man Standing](img/UIhAlzX.png)

-   [Without inference](doc2_vec_appIDs_without_inference)

Similar results, maybe slightly worse.

## AppIDs and categories

-   [With inference](doc2_vec_appIDs_categories)

Bugged.

-   [Without inference](doc2_vec_appIDs_categories_without_inference)

![L4D2](img/J9yoEl1.png)
---
![Portal](img/Yq5pHmb.jpg)
---
![Borderlands 2](img/h52MKcU.png)
---
![Hitman 2](img/Pzv6M4M.jpg)
---
![EuroTruck](img/3SXnspl.jpg)
---
![Evolve](img/kwiXXlG.png)
---
![Life is Strange](img/3FADmkr.jpg)
---
![Slay the Spire](img/iNDM6d8.jpg)

## AppIDs and genres

-   [With inference](doc2_vec_appIDs_genres)

Bugged: there are a few recurrent weird matches, likely due to inference.

![Portal 2](img/O2Bnx46.png)
---

Weird match:
![HL Opposing Force](img/kqvlQkj.png)
---
![Evolve](img/so0cpae.png)
---
![L4D](img/MgzgGem.png)
---
![Witcher 3](img/takPzOT.png)
---
![Witcher 2](img/Bf8J12f.png)

-   [Without inference](doc2_vec_appIDs_genres_without_inference)

Less bugged, but there are still some weird matches.

![Portal](img/IZvpfQr.png)
---
![HL2](img/6XzZyYA.png)
---
![Terraria](img/NPLfqLL.png)
---
![Clicker Heroes](img/rh4a2QF.png)
---
![Life is Strange](img/ztf8JHc.jpg)
---
![Tomb Raider](img/8cr20w2.png)
---
![Chivalry](img/RL3KbRi.png)
---

Weird match:
![Witcher 3](img/SLKJobt.png)
---
![Fallout Shelter](img/KF99eJ6.png)
---
![Saints Row](img/98vS6fZ.png)

## AppIDs, categories and genres

-   [With inference](doc2_vec_appIDs_categories_genres)

Bugged.

For instance:
![TF](img/XbYGxjH.png)

-   [Without inference](doc2_vec_appIDs_categories_genres_without_inference)

Weird matches.

![Life is Strange](img/qkfm0BY.jpg)
---
![Artifact](img/uDX4OSP.jpg)

# Weighted average of word embeddings

## GloVe

### Main results

-   [Cosine similarity](sif_embedding_glove_cosine)

![L4D](img/SgzXqYU.png)
---
![L4D2](img/6ByIDy1.png)
---
![HL2 lost coast](img/8lWm5VL.png)
---
![Payday 2](img/raaFC3X.png)
---
![Robocraft](img/MxWvcI2.png)
---
![GTA V](img/VyOuZra.png)
---
![Skyrim](img/zIf8g8a.jpg)
---
![Civ 5](img/Um1hzep.png)
---
![Monster Hunter](img/BEG7FqJ.jpg)
---
![Do not starve together](img/8b1xqPj.png)
---
![Day of Defeat](img/mLxWraR.jpg)
---
![Abe](img/pZf8rbB.png)
---
![Hitman 2](img/3OryzWS.png)
---
![Ark](img/HcZS6BA.png)
---
![Ark Fittest](img/y1fWbW9.png)
---
![Tomb Raider](img/4XXxT3p.png)
---
![Neverwinter](img/Zu7bgNN.png)
---
![Age of Empires 2](img/DBYEO08.jpg)
---
![Fallout 4](img/Gzvhksy.png)
---
![Witcher 2](img/zMIJOm4.png)
---
![GTA 4](img/eT6udpt.png)
---
![Saints Row](img/GLBgnA8.jpg)
---
![Fallout Vegas](img/RQ5wFTw.png)
---
![Fallout Shelter](img/zdSx7Jm.png)
---
![Guns of Icarus](img/Uhh5eG2.png)
---
![Sekiro](img/HgeQLUn.jpg)
---

Weird match:
![Celeste](img/OZpiLlj.png)

-   [Minkowski distance](sif_embedding_glove_minkowski)

Very similar results.

### Removing sentence components

-   [Cosine: remove 1 sentence component](sif_embedding_glove_cosine_sent_comp_1)

![CS](img/9Ad2Xga.png)
---
![Portal 2](img/344Lf26.jpg)
---
![GTA 5](img/ehdsms5.jpg)
---
![Skyrim](img/2r4qprP.png)
---
![Civ 5](img/FTrzU9n.png)
---
![Borderlands](img/atCgZYR.png)
---
![Saints Row](img/KcCSbuI.png)

-   [Cosine: remove 2 sentence components](sif_embedding_glove_cosine_sent_comp_2)

Slightly better matches of sequels (?).

![TF2](img/ZwXfnXK.png)
---
![GTA 5](img/dQ9AuTi.jpg)
---
![Life is Strange](img/rcCOiUi.png)
---
![Amnesia](img/CJc72LP.png)
---
![Saints Row](img/8WB0ms4.png)

-   [Cosine: remove 10 sentence components](sif_embedding_glove_cosine_sent_comp_10)

Slightly better matches of games set in the same universe.

![TF2](img/OUu71QN.png)
---
![HL2 lost coast](img/O0um1aF.png)
---
![CS Source](img/uqvprEb.png)
---
![CS](img/h3L7cTH.png)
---
![Portal 2](img/qNFIjG8.png)
---
![Portal](img/rQGekOd.jpg)
---
![GTA 5](img/X6VCg7q.jpg)
---
![Skyrim](img/XBUcWCR.jpg)
---
![HL2](img/OCfrhGl.png)
---
![Ricochet](img/rZsCafc.png)
---
![Rust](img/H2Qhs3r.jpg)
---
![Witcher 3](img/VtIBrKf.png)
---
![Amnesia](img/eEaXgPS.png)
---
![Bioshock](img/D7peLxl.png)

### Removing word components

-   [Substract mean from word vectors](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_0)

Similar results.

-   [Remove 1 word component](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_1)

Similar results.

-   [Remove 2 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_2)

Slightly different, albeit unconvincing, results.

-   [Remove 10 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10)

![Payday 2](img/AlqF8IL.png)
---
![Portal 2](img/mjwFivw.png)
---
![HL2](img/8AIZo4B.png)
---
![Killing Floor](img/eEPa0PM.jpg)

### Removing both sentence and word components

-   [Remove 10 sentence components and 10 word components](sif_embedding_glove_toggle_preprocess_word_vectors_num_comp_10_sent_comp_10)

Good results overall.

![Sekiro](img/fuUtQ5Z.jpg)
---
A few weird results:
![Celeste](img/a36DnFu.jpg)

-   [Ditto, and replace Tf-Idf weights](sif_embedding_glove_toggle_use_idf_weights_toggle_preprocess_word_vectors_num_comp_10_sent_comp_10)

Good results overall, similar to the results just above, with slight differences here and there.

![Sekiro](img/LNG7O4t.png)
---
![Civilization](img/QeFugLh.jpg)
---
![Neverwinter](img/ZHhJtQM.png)
---

Physics:
![Half-Life 2](img/DMjMPzS.png)
---

A few weird results:
![Rocket League](img/yi4re9Z.png)
---
![Celeste](img/4s9edXp.jpg)

### Tweaks

-   [Replace Tf-Idf weights](sif_embedding_glove_toggle_use_idf_weights)

Unconvincing results.

![Age of Empires 2](img/ewF9lnG.jpg)
---
![Fallout 4](img/SRZxmZQ.png)
---
![Celeste](img/G6qnwXJ.png)

-   [Unit vectors](sif_embedding_glove_toggle_use_unit_vectors)

Similar results.

-   [Non-weighted average](sif_embedding_glove_with_non_weighted_average)

Similar resuts, but with a few Weirder matches.

![LIMBO](img/K33a8lM.png)
---
![Celeste](img/qzcHajh.jpg)
---
![Portal 2](img/4gVL3Ef.jpg)
---
![Portal](img/h2BHTEU.png)

-   [Without counting words out of vocabulary](sif_embedding_glove_toggle_count_words_out_of_vocabulary)

Similar results.

## Word2Vec

### Main results

-   [Cosine similarity](sif_embedding_cosine_sent_comp_0)

Unconvincing results.

![Garry's mod](img/V4zXpB2.jpg)
---
![Portal 2](img/VEEpnnF.png)
---
![Portal](img/O7ViZCH.png)
---
![Skyrim](img/A5Tuq9L.png)
---
![Killing Floor](img/YynZmra.png)
---
![Celeste](img/27tvk9u.png)

-   [Minkowski distance](sif_embedding_minkowski_sent_comp_0)

Unconvincing results.

![Portal](img/8EQ6cr6.jpg)
---
![Smite](img/MFoflYR.png)
---
![Tomb Raider](img/OWXMC2Z.png)
---
![Slay the Spire](img/pOLPNSX.jpg)

### Cosine: removing sentence components

-   [Cosine: remove 1 sentence component](sif_embedding_cosine_sent_comp_1)

Similar results.

-   [Cosine: remove 2 sentence components](sif_embedding_cosine_sent_comp_2)

Similar results.

-   [Cosine: remove 10 sentence components](sif_embedding_cosine_sent_comp_10)

![Hitman 2](img/gfvnW1G.jpg)
---
![L4D](img/inGK9qs.png)
---

Weird match:
![Saints Row](img/VMcsuby.jpg)

### Minkowski: removing sentence components

-   [Minkowski: remove 1 sentence component](sif_embedding_minkowski_sent_comp_1)

Similar matches.

Weird match:
![CS GO](img/d50ltgT.png)
---
![Portal](img/vchlXuG.jpg)
---
![Hitman 2](img/jgXtSmf.png)
---

RPG?
![Neverwinter](img/TvCaTys.png)

-   [Minkowski: remove 2 sentence components](sif_embedding_minkowski_sent_comp_2)

Weirder matches.

![Portal](img/lPSBuyD.jpg)
---
![HL](img/MkSjUra.jpg)
---
![L4D](img/29Q7vxx.png)
---
![Tomb Raider](img/SCZ8bRC.png)
---

Dragons?
![Witcher 2](img/EoO1pYA.png)

-   [Minkowski: remove 10 sentence components](sif_embedding_minkowski_sent_comp_10)

Unconvincing matches.

![Basketball](img/XGXpvRN.jpg)
---

Weird match:
![GTA 4](img/3X5wu59.jpg)
