# Catboost---Mushrooms---Classification
Membangun model klasifikasi dengan algoritma Categorical Boosting (CatBoost) untuk membedakan jamur beracun (*poisonous*) dan tidak beracun (*edible*) berdasarkan karakteristik morfologinya.

## Dataset
- Mushroom Dataset, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/73/mushroom
- 8.124 observasi, 22 variabel prediktor kategorik, 1 variabel respon (beracun / tidak beracun)

## Langkah Analisis
1. Preprocessing: pemeriksaan *missing value*, data duplikat, dan imbalance kelas
2. Pembagian data latih dan data uji dengan rasio 80:20
3. Pembangunan model CatBoost menggunakan Python google collab dengan library catboost
4. Evaluasi dengan confusion matrix, accuracy, precision, recall, dan F1-score
