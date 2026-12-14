# Hücre Çekirdeği Morfolojisi ile Meme Kanseri Tümör Sınıflandırması (ML & Derin Öğrenme)

**Hazırlayan:** Bilge Nur ÖZMERMER  
**Proje:** Makine ve Derin Öğrenme Uygulamaları — Proje 4  
**Veri Seti:** [Breast Cancer Wisconsin (Diagnostic) — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17) (`sklearn.datasets.load_breast_cancer`)

---

## Proje Özeti

Bu çalışma, ince iğne aspirasyonu (FNA) görüntülerinden elde edilen **30 sayısal hücre çekirdeği morfoloji özelliğini** kullanarak tümörlerin **İyi Huylu (Benign = 0)** veya **Kötü Huylu (Malignant = 1)** olarak sınıflandırılmasını amaçlar. Üç klasik makine öğrenmesi modeli (**Logistic Regression, Random Forest, SVM-RBF**) ile bir derin öğrenme mimarisi (**PyTorch MLP**) aynı katmanlı test seti ($n = 114$) üzerinde karşılaştırılmış, özellikle kötü huylu vakaları kaçırmayan (**yüksek Recall / düşük False Negative**) bir klinik karar destek yaklaşımı geliştirilmiştir.

---

## Veri Seti ve Ön İşleme

* **Örneklem:** 569 hasta örneği, 30 sürekli sayısal (`float64`) değişken, 0 eksik değer, 0 tekrar eden satır.
* **Sınıf Dağılımı:** 357 İyi Huylu (%62,74) ve 212 Kötü Huylu (%37,26) — oran `1 : 1,68`.
* **Veri Bölme:** %80 Eğitim (`455`) / %20 Test (`114`: 42 Kötü Huylu, 72 İyi Huylu) — `stratify=y`, `random_state=42`.
* **Ölçeklendirme & Sızıntı Önleme:** `StandardScaler`, klasik ML modellerinde `scikit-learn Pipeline` içinde, PyTorch MLP modelinde ise yalnızca eğitim alt kümesi (`n = 364`) üzerinde `fit` edilmiştir.

---

## Test Seti Performans Karşılaştırması (n = 114)

| Model | Accuracy | Precision | Recall | Specificity | F1-Skoru | ROC-AUC | TN / FP / FN / TP |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression ★** | **%99,12** | **%100,00** | **%97,62** | **%100,00** | **0,9880** | **0,9977** | **72 / 0 / 1 / 41** |
| **Random Forest** | %97,37 | %100,00 | %92,86 | %100,00 | 0,9630 | 0,9954 | 72 / 0 / 3 / 39 |
| **SVM (RBF)** | %97,37 | %100,00 | %92,86 | %100,00 | 0,9630 | 0,9947 | 72 / 0 / 3 / 39 |
| **MLP (PyTorch — DL)** | %96,49 | %97,50 | %92,86 | %98,61 | 0,9512 | 0,9931 | 71 / 1 / 3 / 39 |

### Öne Çıkan Bulgular
* **En İyi Model:** L2 düzenlileştirmeli ve sınıf ağırlıklı **Logistic Regression** (`C=0.1`, `class_weight='balanced'`), küçük-orta ölçekli ve yüksek çoklu doğrusallığa sahip tablolu biyomedikal veride derin ağa (MLP) kıyasla daha düşük varyansla en yüksek genelleme başarısını sunmuştur.
* **Hata Analizi:** Test setinde modellerin kaçırdığı 6 kötü huylu vakanın tamamı (`%100`) morfolojik örtüşme bölgesinde (`worst radius: 15,74–17,77`) yer almaktadır. 4 modelin ortak kaçırdığı tek vaka (`#73`), klinik tarama eşiği `0,50` → `0,21` çekildiğinde yakalanarak **%100 Recall (`0 FN`, `7 FP`)** elde edilmektedir.

---

## Depo İçeriği

* `Meme_Kanseri_Siniflandirma_Proje4.ipynb` — Veri keşfi, ön işleme, 4 modelin eğitimi, değerlendirme, hata analizi ve eşik ayarı kodlarını içeren tam çalışır Jupyter / Google Colab defteri.
* `requirements.txt` — Yeniden üretilebilirlik için gerekli Python kütüphaneleri.

---

## Nasıl Çalıştırılır?

### 1. Google Colab Üzerinden (Önerilen)
1. [Google Colab](https://colab.research.google.com/) adresini açın.
2. **GitHub** sekmesine bu deponun bağlantısını yapıştırıp `Meme_Kanseri_Siniflandirma_Proje4.ipynb` dosyasını açın.
3. Üst menüden **Çalışma Zamanı → Tümünü Çalıştır** seçeneğine tıklayın.

### 2. Yerel Ortamda
```bash
pip install -r requirements.txt
jupyter notebook Meme_Kanseri_Siniflandirma_Proje4.ipynb
```
