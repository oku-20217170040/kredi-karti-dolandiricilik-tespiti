# Kredi Kartı Dolandırıcılığı Tespiti (Fraud Detection)

Makine öğrenmesi yöntemleriyle kredi kartı işlemlerindeki dolandırıcılıkları tespit etmeyi amaçlayan bir sınıflandırma projesidir.

## Veri Seti

[Kaggle — Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- 284.807 işlem, 31 özellik
- `V1`–`V28`: PCA ile elde edilmiş anonim bileşenler
- `Amount`: İşlem tutarı
- `Time`: İlk işlemden bu yana geçen saniye
- `Class`: 0 = Normal, 1 = Fraud (%0.17 fraud oranı — ciddi sınıf dengesizliği)

## Proje Adımları

| Adım | Konu |
|------|------|
| 1 | Veri yükleme ve ilk keşif |
| 2 | Hedef değişken (Class) analizi |
| 3 | Temel istatistikler ve korelasyon |
| 4 | Eksik veri ve duplicate kontrolü |
| 5 | Özellik ölçeklendirme (StandardScaler) |
| 6 | Train/Test split (Stratified, 80/20) |
| 7 | Baseline model — Logistic Regression |
| 8 | Sınıf dengesizliği — class_weight analizi |
| 9 | Gelişmiş modeller — Random Forest & XGBoost |
| 10 | Model karşılaştırması ve final değerlendirme |

## Model Sonuçları

| Model | Recall | Precision | F1 | ROC-AUC | Yakalanan Fraud |
|---|---|---|---|---|---|
| Logistic Regression | 0.59 | 0.85 | 0.70 | 0.958 | 56/95 |
| Logistic (Balanced) | 0.87 | 0.06 | 0.11 | 0.966 | 83/95 |
| Random Forest | 0.73 | 0.99 | 0.84 | 0.914 | 69/95 |
| XGBoost | 0.79 | 0.79 | 0.79 | **0.968** | 75/95 |

**Seçilen model: Random Forest** — Yalnızca 1 yanlış alarm (FP) üretirken 69/95 fraud tespit etmesi, bankacılık uygulamaları için en güvenli dengeyi sağlamaktadır.

## Kullanılan Görseller

| Grafik | Açıklama |
|--------|----------|
| ![](figures/adim3_sinif_dagilimi.png) | Sınıf dağılımı |
| ![](figures/adim8_balanced.png) | class_weight etkisi |
| ![](figures/adim10_final_karsilastirma.png) | Final model karşılaştırması |

## Proje Yapısı

```
FraudDetection/
├── data/
│   ├── creditcard.csv          # Ham veri (Kaggle)
│   ├── creditcard_clean.csv    # Temizlenmiş veri
│   ├── X_train.npy / X_test.npy
│   └── y_train.npy / y_test.npy
├── figures/                    # Tüm grafikler
├── models/
│   ├── random_forest.pkl
│   └── xgboost.pkl
└── README.md
```

## Kullanılan Kütüphaneler

```
pandas, numpy, matplotlib, seaborn
scikit-learn, xgboost, joblib
```

## Önemli Bulgular

- Veri setinde **eksik değer yoktur**, ancak **1.081 duplicate satır** temizlenmiştir.
- Sınıf dengesizliği (%99.83 normal / %0.17 fraud) modeli yanıltabildiğinden `class_weight` ve `scale_pos_weight` parametreleri kullanılmıştır.
- En önemli özellik **V14**'tür (hem Random Forest hem XGBoost'ta).
- Doğruluk (accuracy) yerine **Recall, Precision ve F1** metrikleri esas alınmıştır.
