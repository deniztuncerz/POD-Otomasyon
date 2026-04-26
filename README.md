# 🧠 POD Automation Engine: Trend Analyzer & Otonom Mockup Generator

## 1. Proje Başlığı ve Kısa Açıklama (Executive Summary)
**POD Automation Engine**, Print-on-Demand (POD) sektöründe faaliyet gösteren e-ticaret yapıları için uçtan uca veri analizi, otonom tasarım fikri üretimi ve ürün görselleştirme süreçlerini optimize eden entegre bir sistem mimarisidir. Eş zamanlı çalışan iki ana otonom modülden (Trend Bot ve Mockup Bot) oluşan sistem; global veri kaynaklarından güncel popülerlik metriklerini çeker, bu verilerden niş tasarım fikirleri türetir ve sağlanan grafikleri endüstri standartlarında ürün görsellerine (mockup) dönüştürür. Telegram arayüzü sayesinde operasyonel yük tamamen otonom bir iş akışına devredilmiştir.

## 2. Sektörel Değer ve Öne Çıkan Özellikler
Bu mimari, yoğun e-ticaret operasyonlarındaki zaman ve maliyet darboğazlarını çözmek üzere kurumsal standartlarda tasarlanmıştır. Manuel olarak yürütülen pazar araştırması ve grafik yerleştirme süreçleri algoritmik hale getirilerek operasyonel verimlilik maksimize edilmiştir.
* **Otonom Veri Madenciliği:** Pazar analizi algoritmalarıyla Reddit, Pinterest ve Google Trends gibi platformlardan güncel trend verileri anlık olarak işlenir.
* **Akıllı Tasarım Fikri (Prompt) Üretimi:** Elde edilen popüler veriler Büyük Dil Modelleri (LLM) üzerinden geçirilerek Nano Banana 2 vb. görsel üretim motorlarına uygun hazır promptlar haline getirilir.
* **Bilgisayarlı Görü Bilimi (Computer Vision) Entegrasyonu:** Referans alınan ürün şablonlarındaki (template) baskı alanları, renk ayrıştırma (color thresholding) algoritmalarıyla otomatik tespit edilip kalibre edilir.
* **Yüksek Çözünürlüklü (HD) Render Motoru:** 4500x5400 piksel çözünürlük ve 300 DPI endüstriyel standartlarında; kumaş dokusunu (fabric blend) simüle eden kayıpsız görsel işleme sağlanır.
* **Esnek ve Ölçeklenebilir İletişim Arayüzü:** Telegram API entegrasyonu sayesinde, sistem platform bağımsız bir uç nokta (endpoint) üzerinden asenkron yönetilebilir hale getirilmiştir.

## 3. Kullanılan Teknolojiler (Tech Stack)

| Katman | Teknolojiler | Sorumluluk / İşlev |
| :--- | :--- | :--- |
| **Backend Mimari** | Python 3.10+, `asyncio` | Otonom servislerin asenkron yönetimi ve I/O optimizasyonu |
| **Görüntü İşleme (CV)** | OpenCV, NumPy, Pillow | Renk matrisi hesaplamaları, otonom alan tespiti, blend/karartma filtreleri |
| **Veri Entegrasyonları** | REST API, BeautifulSoup4, RSS | Global trend metriklerinin, tatil verilerinin ve sosyal paylaşımların toplanması |
| **Yapay Zeka (AI/LLM)** | OpenAI API / Gemini API | Dağınık verinin anlamlandırılması ve otonom prompt mühendisliği |
| **Kullanıcı Etkileşimi** | Telegram Bot API (`aiogram`) | Durum takibi, komut yönlendirmesi ve asenkron kuyruk yönetimi |

## 4. Sistem Mimarisi ve İş Akışı (Workflow)

Mimari, **"Veri Keşfi -> Karar Destek -> Görselleştirme"** şeklinde üç ana evreden oluşan kesintisiz bir veri boru hattı (data pipeline) üzerine inşa edilmiştir:

1. **Veri Toplama ve Temizleme (Ingestion):**
   * Zamanlanmış görevler aracılığıyla platformlardan anlık trendler çekilir.
   * Gürültülü veriler Doğal Dil İşleme (NLP) pratikleriyle temizlenerek anlamlı setler haline getirilir.
2. **AI Tabanlı Karar ve Sentez (Synthesis):**
   * Temizlenmiş veri seti LLM motoruna iletilir. Model, hedef kitleye uygun niş fikirler türetir ve metin bazlı görsel üretim (text-to-image) modelleri için endüstriyel promptlar oluşturur.
3. **Akıllı Kalibrasyon (Calibration):**
   * Sisteme beslenen boş ürün görselleri, RGB/HSV uzayında analiz edilerek spesifik kırmızı bölgeler hesaplanır. Baskı sınırları (bounding boxes) otonom olarak sisteme kaydedilir.
4. **Render ve Çıktı Dağıtımı (Rendering & Delivery):**
   * Yüklenen transparan PNG grafikleri, kalibre edilmiş koordinatlara, aspect-ratio (en-boy oranı) bozulmadan yerleştirilir. "Multiply blend" algoritmalarıyla gerçekçi kumaş dokusu sağlanarak print-ready (baskıya hazır) dosyalar kullanıcıya iletilir.

## 5. Kritik Mühendislik Noktaları

* **Dinamik Görüntü İşleme Kalibrasyonu:** Mockup üretim sisteminin statik koordinatlara bağımlılığı ortadan kaldırılmıştır. OpenCV tabanlı algoritma sayesinde (R>150, G<80, B<80) her türlü yeni ürün kalıbı koda dokunmadan sisteme entegre edilebilir yapıdadır.
* **Bellek (Memory) Optimizasyonu:** Eşzamanlı 4500x5400 piksel görsellerin işlenmesi sürecinde oluşabilecek bellek sızıntılarını (memory leak) önlemek adına; agresif çöp toplama (garbage collection) ve I/O tamponu optimizasyonları geliştirilmiştir.
* **Asenkron Mesaj Kuyruğu Yönetimi:** Yüksek dosya boyutlu görsellerin platform üzerinden transferi sırasında yaşanacak rate-limit sorunları; görev kuyruklama (task queueing) ve asenkron I/O bloklaması kaldırılarak çözülmüştür.
* **Hata Tolerans Mimarisi (Fault Tolerance):** Harici trend API'lerinden gelen yapısal olmayan (unstructured) verilere veya sunucu kesintilerine karşı, veri akışını kesintisiz sürdürecek güvenli fallback mekanizmaları (yedekleme protokolleri) entegre edilmiştir.

## 6. Proje Ağacı (Repository Structure)

```tree
POD_Automation_Engine/
├── 📁 core/                         # İş zekası ve LLM entegrasyonu (Business Logic)
│   ├── ai_generator.py              # LLM çağrıları ve prompt mühendisliği
│   ├── analyzer.py                  # Ham veri setini işleyen analitik motor
│   └── dynamic_keywords.py          # Trend bazlı dinamik filtre modülü
├── 📁 fetchers/                     # Otonom veri toplayıcı servisler
│   ├── google_trends.py             # Arama hacmi breakout tespiti
│   ├── pinterest_rss.py             # Görsel estetik takibi
│   └── reddit_trends.py             # Topluluk tartışması ve duygu analizi
├── 📁 mockup/                       # Görüntü işleme ve render motoru
│   ├── calibrator.py                # CV tabanlı otonom şablon kalibratörü
│   ├── generator.py                 # Pillow/NumPy destekli mockup üretim pipeline'ı
│   └── templates/                   # Kalibre edilmiş referans ürün şablonları
├── 📁 utils/                        # Sistemsel yardımcı modüller
│   └── logger.py                    # Merkezi asenkron loglama
├── .env.example                     # Çevresel yapılandırma şablonu
├── config.json                      # Sistem çapında merkezi parametreler
├── main.py                          # Asenkron event-loop ve Telegram router girişi
└── requirements.txt                 # Kütüphane bağımlılıkları (Dependencies)
```

## 7. Gelecek Yol Haritası (Future Roadmap)

* **[ ] Otonom Görsel Üretimi (End-to-End AI):** LLM'den dönen promptların otomatik olarak Stable Diffusion veya Midjourney API'sine gönderilmesiyle, tasarımın da insan müdahalesi olmadan üretilmesi.
* **[ ] API Gateway & Auto-Publishing:** Üretilen nihai mockup ve tasarım dosyalarının Shopify, Etsy veya Printify gibi platformların API'leri üzerinden doğrudan mağazaya listelenmesi.
* **[ ] Kalıcı Veri Mimarisi Geçişi:** İlerleyen dönemdeki büyük veri (big data) analitik ihtiyaçları için mevcut JSON konfigürasyonundan PostgreSQL/MongoDB tabanlı kalıcı veri katmanına geçiş sağlanması.
* **[ ] Merkezi Web Dashboard:** Telegram uç noktasına ek olarak, tüm performans metriklerinin ve logların izlenebileceği React/Next.js tabanlı kapsamlı bir yönetici panelinin inşası.
