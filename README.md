dari data Brain Stroke dengan memiliki berbagai macam data lalu di cari perbandingan tingkat akurasi 
perbandingan performa (train vs test) dari berbagai algoritma ensemble.
Model yang dipakai:
Bagging (clf) → Bootstrap Aggregating, biasanya pakai Decision Tree sebagai base estimator.
Random Forest (rf) → ensemble decision tree dengan random feature selection.
AdaBoost (adb) → Adaptive Boosting, memberi bobot lebih pada data yang salah diklasifikasi.
Gradient Boost (gb) → boosting berbasis gradient descent.
XGB (xgb) → Extreme Gradient Boosting, versi optimized dari gradient boosting.
Stacking (sc) → menggabungkan prediksi beberapa model (base learners) lalu dikombinasi dengan meta-model.
