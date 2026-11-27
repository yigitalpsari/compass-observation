# 🧭 Celestial Navigation & Compass Observation Book
### *Modern Web-Based Navigator Light & Automated Logbook System for Deck Officers*

[![GitHub](https://img.shields.io/badge/GitHub-yigitalpsari-blue?logo=github)](https://github.com/yigitalpsari)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pure Vanilla JS](https://img.shields.io/badge/Vanilla_JS-100%25_Offline-orange.svg)]()
[![Platform: Web](https://img.shields.io/badge/Platform-All_Browsers-lightgrey.svg)]()

> **[🇹🇷 Türkçe Açıklama](#-türkçe-açıklama)** | **[🇬🇧 English Description](#-english-description)**

---

## 🇬🇧 English Description

### 🌟 Overview
**Celestial Navigation & Compass Observation Book** is a standalone, single-file offline web application built specifically for bridge watchkeeping officers and navigators. It serves two essential purposes:
1. Replaces the legacy shipboard software **Navigator Light (Celestial Navigation)** with an accurate, modern astronomical calculation engine.
2. Eliminates manual math by automatically calculating and populating the exact two-page **Compass Observation Book** ledger with instant live updates and native `.xlsx` Excel export.

It runs **100% offline** with zero external dependencies (no frameworks, no CDNs, no external npm packages) — ensuring full operational capability in the middle of any ocean.

---

### ✨ Key Features

- 🛰️ **High-Precision Ephemeris Engine (Jean Meeus Algorithms):**
  - Instant calculations for **Sun**, **Moon**, and **Polaris**.
  - Outputs: **GHA, Declination (Dec), LHA, Right Ascension (RA), Semi-Diameter, Calculated Altitude ($Hc$), and Azimuth ($Az.calc / Z_n$)**.
  - Accurate solar events: **Sunrise, Meridian Passage (Transit GMT), Sunset, Morning & Evening Civil Twilights**.
  
- 📖 **Exact Physical Logbook Replica:**
  - Mirrors the physical two-page Compass Observation Book ledger format used in merchant vessels worldwide.
  - Two-tier column layout: `DATE`, `G.M.T. / LOCAL`, `SHIP'S POSITION` (LAT/LONG), `SHIP'S HEAD` (GYRO/STD/STEER), `BEARING` (TRUE/GYRO/STD), `OBJECT`, `ERROR` (GYRO/STD/STEER), `VARIATION`, `DEVIATION` (STD/STEER), `HEEL`, `REMARKS`, `OBSERVER`.

- 🧠 **Smart Maritime Math & Auto-Fill:**
  - $\text{True Bearing} = Az.calc$
  - $\text{Gyro Bearing} = Az.calc - \text{Gyro Error}$
  - $\text{Compass Error} = \text{Variation} + \text{Deviation (Standard)}$
  - $\text{Standard Bearing} = Az.calc - \text{Compass Error}$
  - $\text{Ship's Head Standard} = \text{Ship's Head Gyro} + \text{Gyro Error} - \text{Compass Error}$
  - **Auto Celestial Object Selection:** Automatically selects `SUN` (04:00–16:00) and `MOON` (16:00–04:00) based on watch time.
  - **Auto Remarks Detection:** Calculates relative bearing between Ship's Head Gyro and $Az.calc$ to automatically assign `STBD RPT` (Starboard) or `PORT RPT` (Port).
  - **Auto Observer Assignment:** Automatically selects the on-duty watch officer based on the custom watch schedule.

- ⚙️ **Dynamic Watch Schedule & Settings Modal (⚙️):**
  - Add, edit, or delete officers and multiple custom shift intervals (e.g. Master, Chief Officer 04-08/16-20, 2nd Officer 00-04/12-16, 3rd Officer 08-12/20-24).
  - Toggle table 2nd column time display between **G.M.T.** and **LOCAL (Watch Time)**.

- 📊 **Pure Client-Side Native OpenXML Excel Export (.xlsx):**
  - Generates genuine Microsoft OpenXML (`.xlsx`) files directly in client-side JavaScript using uncompressed ZIP streams.
  - Zero format mismatch errors, explicit column widths, text formatting (no Excel `####` date overflow bug), and merged dual-level header rows.

- 🖨️ **Print & PDF Optimized (Landscape A4):**
  - One-click print stylesheet that strips away forms and controls, printing solely the clean logbook ledger across landscape A4 paper.

- 🌓 **Dual Themes:**
  - **Night Mode (Gece Modu):** High-contrast dark theme designed for bridge night watches without blinding night vision.
  - **Day Mode (Gündüz Modu):** Classic Windows/Navigator Light aesthetic.

- 🌐 **Full Bilingual Support (EN / TR):**
  - Instant toggle with national flags (`🇬🇧 English` / `🇹🇷 Türkçe`).

- 💾 **Permanent Local Storage:**
  - All log entries, custom officer schedules, theme, and language preferences persist across reloads and browser sessions.

---

### 🚀 Getting Started

No installation, Node.js, or server required!

1. Clone or download this repository:
   ```bash
   git clone https://github.com/yigitalpsari/compass-observation-book.git
   ```
2. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox, Safari, Opera).
3. (Optional) Save it to a USB flash drive or ship's desktop for completely offline use at sea.

---

<br/>

## 🇹🇷 Türkçe Açıklama

### 🌟 Genel Bakış
**Celestial Navigation & Compass Observation Book**, gemi köprüüstü vardiya zabitleri ve kaptanlar için özel olarak geliştirilmiş, tek dosyalık ve çevrimdışı (offline) çalışan modern bir web uygulamasıdır.

İki temel amaca hizmet eder:
1. Gemilerde uzun yıllardır kullanılan emektar **Navigator Light (Celestial Navigation)** programının yaptığı gök cismi rasat hesaplamalarını modern ve hatasız bir astronomik algoritma ile web tarayıcısına taşır.
2. Pusula Rasat Defteri'ne (**Compass Observation Book**) yazılması gereken tüm değerleri otomatik hesaplayarak doğrudan fiziksel defter tablosuna döker; hatasız, resmi standartlarda **Excel (.xlsx)** çıktısı ve **A4 Yatay Yazdır/PDF** alma imkanı sunar.

**Hiçbir harici kütüphane, CDN veya internet bağlantısı gerektirmez; açık denizde, internetin olmadığı koşullarda %100 çevrimdışı çalışır.**

---

### ✨ Öne Çıkan Özellikler

- 🛰️ **Yüksek Hassasiyetli Astronomik Seyir Motoru (Jean Meeus Algoritmaları):**
  - **Güneş (Sun)**, **Ay (Moon)** ve **Demirkazık (Polaris)** için gerçek zamanlı efemeris hesaplamaları.
  - Anlık çıktılar: **GHA, Deklinasyon (Dec), LHA, Sağ Açıklık (RA), Yarıçap (Semi-diameter), Hesaplanan Yükseklik ($Hc$) ve Semt ($Az.calc / Z_n$)**.
  - Güneş olayları: **Doğuş (Rise), Meridyen Geçişi (Transit GMT), Batış (Set), Sabah ve Akşam Alacakaranlıkları (Civil Twilights)**.

- 📖 **Birebir Pusula Rasat Defteri Formatı:**
  - Uluslararası ticaret gemilerinde tutulan fiziksel iki sayfalı resmi **Compass Observation Book** defter formatının birebir aynısıdır.
  - Sütun düzeni: `DATE`, `G.M.T. / LOCAL`, `SHIP'S POSITION` (LAT/LONG), `SHIP'S HEAD` (GYRO/STD/STEER), `BEARING` (TRUE/GYRO/STD), `OBJECT`, `ERROR` (GYRO/STD/STEER), `VARIATION`, `DEVIATION` (STD/STEER), `HEEL`, `REMARKS`, `OBSERVER`.

- 🧠 **Otomatik Pusula Hesaplamaları ve Akıllı Seçimler:**
  - $\text{True Bearing} = Az.calc$
  - $\text{Gyro Bearing} = Az.calc - \text{Gyro Error}$
  - $\text{Pusula Hatası (Compass Error)} = \text{Variation} + \text{Deviation (Standard)}$
  - $\text{Standard Bearing} = Az.calc - \text{Compass Error}$
  - $\text{Ship's Head Standard} = \text{Ship's Head Gyro} + \text{Gyro Error} - \text{Compass Error}$
  - **Otomatik Gök Cismi Seçimi:** Girilen saate göre gündüz saatlerinde (04:00–16:00) otomatik Güneş'i, gece saatlerinde (16:00–04:00) otomatik Ay'ı seçer.
  - **Otomatik Sancak/İskele (Remarks) Tespiti:** Geminin Gyro Pruvası ile gök cisminin semti ($Az.calc$) arasındaki nispi açıyı hesaplayarak `STBD RPT` (Sancak) veya `PORT RPT` (İskele) ibaresini otomatik belirler.
  - **Otomatik Zabit/Gözlemci Seçimi:** Tanımlı vardiya saatlerine göre o anki nöbetçi zabiti otomatik olarak seçer.

- ⚙️ **Dinamik Vardiya & Ayarlar Menüsü (⚙️):**
  - Zabit ekleme, düzenleme ve silme (Master, Ch.Off, 2nd Off, 3rd Off vb.) ve her zabite gün içinde birden fazla vardiya saati atayabilme.
  - Defterin 2. sütunundaki saat gösterimini **G.M.T.** veya **LOCAL (Gemi Saati)** olarak tek tıkla değiştirebilme.

- 📊 **Gerçek ve Hatasız Native OpenXML Excel (.xlsx) Çıktısı:**
  - Üçüncü parti kütüphane olmadan, saf JavaScript ile doğrudan standart ZIP/OpenXML mimarisinde gerçek `.xlsx` dosyası üretir.
  - Excel açılışında "dosya biçimi ve uzantısı eşleşmiyor" uyarısı vermez, sütun genişlikleri optimize edilmiştir, hücre içi taşma (`####`) hatası yapmaz.

- 🖨️ **Yazdırma ve PDF Desteği (A4 Landscape):**
  - Yazdır veya PDF butonuna basıldığında üst kontrolleri ve panelleri gizler, yalnızca resmi defter tablosunu A4 yatay formata tam oturacak şekilde yazdırır.

- 🌓 **İki Ayrı Tema Desteği:**
  - **Gece Modu:** Köprüüstü gece vardiyalarında gözü yormayan yüksek kontrastlı koyu tema.
  - **Gündüz Modu:** Klasik Windows ve Navigator Light nostaljik teması.

- 🌐 **İki Dilli Kullanım (Türkçe / İngilizce):**
  - Bayraklı buton ile (`🇬🇧 English` / `🇹🇷 Türkçe`) tek tıkla tam dil değişimi.

- 💾 **Kalıcı Tarayıcı Hafızası (LocalStorage):**
  - Kaydedilen tüm defter satırları, özel vardiya ayarları, tema ve dil tercihleri sayfayı yenileseniz veya tarayıcıyı kapatsanız dahi korunur.

---

### 💻 Kurulum ve Çalıştırma

Herhangi bir kurulum, sunucu veya paket yöneticisi gerekmez!

1. Depoyu indirin:
   ```bash
   git clone https://github.com/yigitalpsari/compass-observation-book.git
   ```
2. Klasör içerisindeki `index.html` dosyasına çift tıklayarak herhangi bir internet tarayıcısında (Chrome, Edge, Firefox vb.) hemen kullanmaya başlayabilirsiniz.
3. Gemideki bilgisayara bir USB bellek ile aktararak ömür boyu internete ihtiyaç duymadan kullanabilirsiniz.

---

### 👨‍💻 Geliştirici / Developer
- **Yiğit Alp Sarı** - [GitHub Profili](https://github.com/yigitalpsari)

### 📄 Lisans / License
Bu proje [MIT Lisansı](LICENSE) kapsamında özgürce kullanılabilir, geliştirilebilir ve paylaşılabilir.
