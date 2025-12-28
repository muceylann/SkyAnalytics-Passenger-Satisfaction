[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muceylann/SkyAnalytics-Passenger-Satisfaction/blob/main/SkyAnalytics.ipynb)

# ✈️ SkyAnalytics: Passenger Satisfaction Prediction

Bu proje, bir havayolu şirketinin yolcu memnuniyetini etkileyen faktörleri analiz etmek ve derin öğrenme ile memnuniyet tahmini yapmak amacıyla geliştirilmiştir.

## 🚀 Öne Çıkanlar
- **Veri Seti:** 130,000+ yolcu kaydı.
- **Boyut İndirgeme:** 14 farklı anket sorusu PCA (Principal Component Analysis) ile optimize edildi.
- **Modelleme:** Logistic Regression, KNN, SVM, Naive Bayes ve Yapay Sinir Ağları (NN).
- **Optimizasyon:** Keras Tuner (Hyperband) ile en iyi NN mimarisi belirlendi.

## 📊 Sonuçlar
Projedeki en başarılı model, **Keras Tuner** ile optimize edilen **Yapay Sinir Ağı** modelidir.
- **Accuracy:** %91
- **F1-Score:** %91 (Weighted Avg)

## 🛠️ Kullanılan Teknolojiler
- Python (Pandas, NumPy, Scikit-Learn)
- TensorFlow & Keras
- Keras Tuner
- Matplotlib & Seaborn
