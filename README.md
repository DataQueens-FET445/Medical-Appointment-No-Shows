# Medical Appointment No-Shows — Randevuya Gelmeme Tahmini (FET445)

Bu depo, **FET445 Veri Madenciliği** dersi kapsamında **DataQueens** grubu tarafından geliştirilen **Medical Appointment No-Shows** sınıflandırma projesini içerir. Projenin amacı; demografik bilgiler, randevu zamanlaması ve geçmiş randevu örüntülerini kullanarak hastaların tıbbi randevularına gelmeme (`No-show`) durumunu tahmin etmektir.

## Ekip Bilgileri

- **Grup Adı:** DataQueens
- **Üyeler:**
  - Hayrunnida Şahin — `23040301077`
  - Ayşenur Küçükaslan — `23040301084`

---

## Veri Seti

- **Kaynak:** [Kaggle — Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
- **Göreli Veri Yolu:** Ham veri seti depo içinde `data/raw/KaggleV2-May-2016.csv` konumunda yer alır. Tüm not defterleri mutlak dosya yolu yerine proje köküne göre **göreli yollar** (`../data/...`) kullanır.
- **Hedef Değişken:** `No-show` (ikili sınıflandırma)
- **Veri Sızıntısını Önleme:** Aynı hastaya ait tekrarlı randevular bulunduğu için eğitim/test ve çapraz doğrulama bölmeleri `PatientId` bazında **StratifiedGroupKFold** ile gerçekleştirilmiştir; `PatientId` sütunu model girdisi olarak kullanılmaz.

---

## Depo Yapısı

```text
Medical-Appointment-No-Shows/
├── data/
│   ├── raw/
│   │   └── KaggleV2-May-2016.csv
│   └── processed/
│       ├── train.csv
│       ├── test.csv
│       ├── train_fe.csv
│       └── test_fe.csv
├── notebooks/
│   ├── HayrunnidaSahin_23040301077_DataQueens_FET445_1.ipynb
│   ├── AysenurKucukaslan_23040301084_DataQueens_FET445_2.ipynb
│   ├── HayrunnidaSahin_23040301077_DataQueens_FET445_3.ipynb
│   ├── AysenurKucukaslan_23040301084_DataQueens_FET445_3.1.ipynb
│   ├── HayrunnidaSahin_23040301077_DataQueens_FET445_3.2.ipynb
│   ├── HayrunnidaSahin_23040301077_DataQueens_FET445_4.ipynb
│   └── AysenurKucukaslan_23040301084_DataQueens_FET445_5.ipynb
├── requirements.txt
└── README.md
```

---

## Kurulum

Proje **Python 3.13** ortamında geliştirilmiştir. Temiz bir sanal ortamda kurulum için:

```bash
# 1. Depoyu klonlayın
git clone [https://github.com/DataQueens-FET445/Medical-Appointment-No-Shows.git](https://github.com/DataQueens-FET445/Medical-Appointment-No-Shows.git)
cd Medical-Appointment-No-Shows

# 2. Sanal ortam oluşturun ve etkinleştirin
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows (PowerShell):
# .venv\Scripts\Activate.ps1

# 3. Gerekli kütüphaneleri yükleyin
pip install -r requirements.txt
```

---

## Çalıştırma Sırası

Not defterleri baştan sona (`Restart & Run All`) hatasız çalışacak şekilde tasarlanmıştır. Ara veri dosyalarının (`data/processed/`) doğru sırada üretilebilmesi için aşağıdaki sıra takip edilmelidir:

1. **Keşifsel Veri Analizi (EDA)**
   - `notebooks/HayrunnidaSahin_23040301077_DataQueens_FET445_1.ipynb`
   - Veri seti incelemesi, dağılım analizleri, eksik/aykırı değer tespiti ve hedef değişken ilişkileri.
2. **Veri Ön İşleme (Preprocessing)**
   - `notebooks/AysenurKucukaslan_23040301084_DataQueens_FET445_2.ipynb`
   - Hatalı/aykırı kayıt temizliği, veri tipi düzenlemeleri ve `PatientId` bazlı grup bölmesi (`data/processed/train.csv` ve `test.csv` çıktıları).
3. **Ortak Öznitelik Mühendisliği (Common Feature Engineering)**
   - `notebooks/HayrunnidaSahin_23040301077_DataQueens_FET445_3.ipynb`
   - Tüm modellerin ortak kullanacağı özniteliklerin üretilmesi (`data/processed/train_fe.csv` ve `test_fe.csv` çıktıları).
4. **Bireysel Öznitelik Seçimi (Feature Selection)**
   - `notebooks/AysenurKucukaslan_23040301084_DataQueens_FET445_3.1.ipynb` — Gömülü (Embedded) öznitelik seçimi.
   - `notebooks/HayrunnidaSahin_23040301077_DataQueens_FET445_3.2.ipynb` — Filtre tabanlı Karşılıklı Bilgi (Mutual Information, `k=80`) seçimi ve 5 katlı kararlılık analizi.
5. **Modelleme ve Hiperparametre Optimizasyonu**
   - `notebooks/HayrunnidaSahin_23040301077_DataQueens_FET445_4.ipynb`
     - **Baseline:** DummyClassifier
     - **Temel Modeller:** Logistic Regression, k-NN
     - **Topluluk Modelleri:** XGBoost, LightGBM
   - `notebooks/AysenurKucukaslan_23040301084_DataQueens_FET445_5.ipynb`
     - **Baseline:** DummyClassifier
     - **Temel Modeller:** Decision Tree, Gaussian Naive Bayes
     - **Topluluk Modelleri:** Random Forest, Gradient Boosting

---

## Yeniden Üretilebilirlik ve Değerlendirme

- **Sabit Tohum (Random Seed):** Tüm bölme, çapraz doğrulama ve model eğitim adımlarında sabit tohum değeri (`RANDOM_STATE = 42`) kullanılmıştır.
- **Sızıntısız Pipeline:** Ölçekleme, kodlama ve öznitelik seçimi adımları çapraz doğrulama içinde `scikit-learn` `Pipeline` yapısıyla uygulanmıştır.
- **Ortak Değerlendirme Metrikleri:** Sınıf dengesizliği göz önünde bulundurularak tüm modeller **ROC-AUC**, **PR-AUC** ve **F1** metrikleriyle değerlendirilmiştir.
