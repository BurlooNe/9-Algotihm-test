# ⬡ Telco Churn — ML Analiz Arayüzü

> **9 makine öğrenmesi algoritmasını tek bir arayüzde karşılaştır.**  
> Kaggle'ın Telco Müşteri Kaybı veri seti üzerinde eğitim, değerlendirme ve görselleştirme — hepsi birkaç tıkla.

---

## 📸 Ekran Görüntüleri

| ROC Eğrisi | Confusion Matrix | Feature Importance | Performans Özeti |
|:---:|:---:|:---:|:---:|
| 9 modelin TPR/FPR eğrileri | 3×3 grid hücre açıklamalarıyla | Scrollable bar grafikleri | AUC sıralamalı özet tablo |

---

## 🚀 Özellikler

- **9 Algoritma** — tek çalıştırmada eğitim ve karşılaştırma
- **4 Görsel Sekme** — ROC, Confusion Matrix, Feature Importance, Performans Özeti
- **Otomatik veri indirme** — `kagglehub` ile Kaggle API entegrasyonu
- **Thread-safe eğitim** — arayüz donmadan arka planda çalışır
- **Kaydırmalı paneller** — büyük içerik için özel ScrollableFrame
- **Karanlık tema** — özenle tasarlanmış renk paleti

---

## 🤖 Desteklenen Algoritmalar

| # | Algoritma | Renk | Ölçekleme |
|---|-----------|------|-----------|
| 1 | Lojistik Regresyon | 🟢 Yeşil | Ham veri |
| 2 | Random Forest | 🔵 Mavi | Ham veri |
| 3 | KNN (k=5) | 🟠 Turuncu | Ham veri |
| 4 | Gradient Boosting | 🟣 Mor | Ham veri |
| 5 | Hist Gradient Boost | 🟡 Sarı | Ham veri |
| 6 | SVM (RBF kernel) | 🩷 Pembe | **StandardScaler** |
| 7 | Naive Bayes | 🩵 Cyan | Ham veri |
| 8 | Decision Tree | 🔴 Kırmızı | Ham veri |
| 9 | Extra Trees | 🍏 Açık Yeşil | Ham veri |

---

## 📊 Değerlendirme Metrikleri

Her model için şu metrikler hesaplanır:

| Metrik | Açıklama |
|--------|----------|
| **Doğruluk** | `(TP + TN) / toplam` — genel başarı oranı |
| **AUC** | ROC eğrisi altındaki alan — eşikten bağımsız ayırt gücü |
| **Hassasiyet** | `TP / (TP + FP)` — yanlış alarm oranı düşük mü? |
| **Recall** | `TP / (TP + FN)` — kaçan kayıp var mı? |
| **F1** | Hassasiyet ve Recall'ün harmonik ortalaması |

---

## 🛠️ Kurulum

### Gereksinimler

- Python 3.9+
- Kaggle hesabı ve API anahtarı

### Adımlar

```bash
# 1. Repoyu klonla
git clone https://github.com/kullanici-adi/telco-churn-ml.git
cd telco-churn-ml

# 2. Bağımlılıkları yükle
pip install pandas scikit-learn matplotlib kagglehub

# 3. Kaggle API anahtarını yapılandır
#    https://www.kaggle.com/settings/account → "Create New Token"
#    İndirilen kaggle.json dosyasını şuraya koy:
#      Linux/macOS: ~/.kaggle/kaggle.json
#      Windows:     C:\Users\<kullanici>\.kaggle\kaggle.json

# 4. Çalıştır
python churn_app.py
```

---

## ▶️ Kullanım

1. Uygulamayı başlat — karanlık tema arayüzü açılır
2. Sağ üstteki **"▶ Modeli Çalıştır"** butonuna tıkla
3. Sol paneldeki **Konsol**'dan ilerlemeyi takip et
4. Eğitim tamamlanınca sekmeler arası gezilebilir:

```
📈 ROC Eğrisi       → 9 modelin AUC karşılaştırması
🔲 Confusion Matrix → TP / TN / FP / FN detayları
📊 Feature Önem     → Hangi özellik ne kadar etkili?
🏆 Performans Özeti → AUC sıralamalı tablo + metrik sözlüğü
```

---

## 📁 Proje Yapısı

```
telco-churn-ml/
│
├── churn_app.py        # Ana uygulama dosyası
└── README.md
```

Veri seti `kagglehub` tarafından otomatik indirilir ve önbelleğe alınır:
```
~/.cache/kagglehub/datasets/blastchar/telco-customer-churn/
```

---

## 🗂️ Veri Seti

**[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)** — Kaggle  

- **7.043** müşteri kaydı
- **21** özellik (sözleşme türü, aylık ücret, hizmet seçenekleri…)
- **Hedef değişken:** `Churn` (Evet / Hayır)
- Ön işleme: `TotalCharges` sayısallaştırma · NaN temizleme · Label Encoding · %80/%20 train/test split

---

## 🏗️ Mimari

```
App (tk.Tk)
├── Header              — başlık + Çalıştır butonu
├── Sol Panel           — konsol (ScrolledText)
└── Notebook (ttk)
    ├── ROC Sekmesi     → _draw_roc()
    ├── CM Sekmesi      → _draw_cm()
    ├── FI Sekmesi      → _draw_fi()  [ScrollableFrame]
    └── Perf Sekmesi    → _draw_perf() [ScrollableFrame]

load_and_train()        — ayrı thread'de çalışır
ScrollableFrame         — özel kaydırılabilir widget
```

---

## ⚙️ Bağımlılıklar

| Paket | Versiyon | Amaç |
|-------|----------|------|
| `pandas` | ≥ 1.5 | Veri işleme |
| `scikit-learn` | ≥ 1.2 | ML algoritmaları |
| `matplotlib` | ≥ 3.6 | Grafik çizimi (TkAgg backend) |
| `kagglehub` | ≥ 0.2 | Kaggle veri seti indirme |
| `tkinter` | stdlib | GUI (Python ile birlikte gelir) |

---

## 📄 Lisans

MIT License — dilediğiniz gibi kullanabilir, değiştirebilir ve dağıtabilirsiniz.

---

<div align="center">

**sklearn** · **tkinter** · **matplotlib** · **kagglehub**  
*Telco Churn ML Analiz Arayüzü*

</div>
