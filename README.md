<div align="center">

# 🌍 Metaverse Rang Geographical Maps
### Open-Source Geospatial Data & 3D Structural Polygons for Metaverse Rang

[![GitHub Repository](https://img.shields.io/badge/GitHub-iranpsc-181717?style=for-the-badge&logo=github)](https://github.com/iranpsc/Metaverse-Rang-Geographical-Maps)
[![Format](https://img.shields.io/badge/Format-GeoJSON%20%7C%20QMD-2ea44f?style=for-the-badge)](https://geojson.org/)
[![License](https://img.shields.io/github/license/iranpsc/Metaverse-Rang-Geographical-Maps?style=for-the-badge)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](https://github.com/iranpsc/Metaverse-Rang-Geographical-Maps/pulls)

**[English](#-english)** | **[فارسی](#-فارسی)**

</div>

---

<a name="-english"></a>
## 🇬🇧 English

### 📖 Overview
**Metaverse Rang Geographical Maps** is the official open-source repository by the **IranPSC** organization, dedicated to publishing, organizing, and managing the geographical and parcel-level maps of liberated regions in **Metaverse Rang**.

Our mission is to provide accurate, accessible, and developer-friendly geospatial datasets (`.geojson` and `.qmd` metadata files) covering land-use categories—including residential, commercial, educational, green spaces, airports, and multi-story 3D tower floor plans.

---

### 📂 Repository Structure
The repository follows a hierarchical geographical architecture starting from the planet level down to specific regions, land-use zones, and individual tower floors:

```text
Metaverse-Rang-Geographical-Maps/
├── .github/
│   └── workflows/
│       └── add-to-project.yml      # Automated GitHub Project workflow
├── Earh/                           # Root geographical directory
│   └── AryanaIsland/               # Ariana Island (ar-)
│       ├── Airport/                # airport.geojson & airport.qmd
│       ├── ArianaTower/            # Floors F1 to F40 (ArianaTower_F1..F40)
│       ├── MiddleTower/            # Floors F1 to F7 (MiddleTower_F1..F7)
│       ├── OneTower/               # Floors F0 to F51 (TowerOne_F0..F51)
│       ├── Park/                   # park.geojson & park.qmd
│       ├── Tejari/                 # Commercial zones (tejari.geojson & tejari.qmd)
│       └── ZeroTower/              # Floors F1 to F12 (ZeroTower_F1..F12)
├── LICENSE                         # Open-source license
└── README.md                       # Bilingual documentation
```

---

### 🗺️ Current Map Coverage
Currently, **Ariana Island** is fully structured and deployed with the following datasets:

| Category / Structure | Directory | Details & Coverage |
| :--- | :--- | :--- |
| **Ariana Tower** | `AryanaIsland/ArianaTower/` | 40 Floors (`F1` – `F40`), separate polygon files per floor |
| **One Tower** | `AryanaIsland/OneTower/` | 52 Floors (`F0` – `F51`), separate polygon files per floor |
| **Zero Tower** | `AryanaIsland/ZeroTower/` | 12 Floors (`F1` – `F12`), separate polygon files per floor |
| **Middle Tower** | `AryanaIsland/MiddleTower/` | 7 Floors (`F1` – `F7`), separate polygon files per floor |
| **Commercial (Tejari)** | `AryanaIsland/Tejari/` | Commercial parcels and surrounding retail polygons |
| **Airport** | `AryanaIsland/Airport/` | Island airport boundary and infrastructure polygons |
| **Park & Green Space** | `AryanaIsland/Park/` | Public parks and recreational green zones |

> **Upcoming Regions:** Qazvin District 3 (`qa31`) and Greater Tunb Island (`to11`) will be added under the same standardized hierarchy.

---

### 🏷️ Naming Conventions & Standards
To maintain consistency across all regions and automated pipelines, all parcels and polygons adhere to a unified identification system:

* **Region Codes:**
  * `ar-` : Ariana Island
  * `qa31` : Qazvin – District 3 – 1st Liberation (e.g., parcel ID: `qa31-1001`)
  * `to11` : Greater Tunb Island – District 1 – 1st Liberation (e.g., parcel ID: `to11-1001`)
* **Tower Floor Naming:**
  * `[TowerName]_F[FloorNumber].geojson` (e.g., `ArianaTower_F12.geojson`, `TowerOne_F0.geojson`)
* **Supported Formats:**
  * **`.geojson`**: Standard RFC 7946 GeoJSON files containing polygon geometries and parcel properties.
  * **`.qmd`**: QGIS Metadata files preserving coordinate reference systems (CRS), attributes, and layer metadata.

---

### 🚀 How to Use

#### 1. Clone the Repository
```bash
git clone https://github.com/iranpsc/Metaverse-Rang-Geographical-Maps.git
cd Metaverse-Rang-Geographical-Maps
```

#### 2. Load in QGIS
1. Open **QGIS**.
2. Drag and drop any `.geojson` file (e.g., `Earh/AryanaIsland/Park/park.geojson`) directly into the map canvas.
3. The accompanying `.qmd` file will automatically provide layer metadata.

#### 3. Use in Web Applications (Leaflet / Mapbox)
```javascript
fetch('./Earh/AryanaIsland/Airport/airport.geojson')
  .then(response => response.json())
  .then(data => {
    L.geoJSON(data).addTo(map);
  });
```

---

### 🤝 Contributing
We welcome contributions from GIS specialists, developers, and the Metaverse Rang community!
1. **Fork** the repository.
2. Create a feature branch (`git checkout -b feature/add-region-qa31`).
3. Ensure all `.geojson` files are valid and follow the official **Naming Conventions**.
4. Commit your changes (`git commit -m "feat: add Qazvin qa31 residential polygons"`).
5. Open a **Pull Request** linked to the corresponding GitHub Issue.

---

### 📄 License
This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.

---
---

<div dir="rtl">

<a name="-فارسی"></a>
## 🇮🇷 فارسی

### 📖 معرفی پروژه
مخزن **نقشه‌های جغرافیایی متاورس رنگ (Metaverse Rang Geographical Maps)** مخزن رسمی و متن‌باز سازمان **IranPSC** است که با هدف انتشار عمومی، مدیریت حرفه‌ای و دسترسی آسان به نقشه‌های دقیق مناطق و آبادی‌های آزادشده در **متاورس رنگ** ایجاد شده است.

تمامی داده‌های این مخزن در قالب استانداردهای مکانی (`.geojson` و فایل‌های متادیتای `.qmd`) منتشر می‌شوند و شامل دسته‌بندی‌های دقیق کاربری اراضی (مسکونی، تجاری، آموزشی، فضای سبز، فرودگاه) و همچنین پالیگان‌های تفکیک‌شده طبقات و واحدهای برج‌ها هستند.

---

### 📂 ساختار دایرکتوری مخزن
معماری پوشه‌بندی مخزن به صورت سلسله‌مراتبی از سطح کره زمین آغاز شده و به مناطق، کاربری‌ها و طبقات برج‌ها تفکیک می‌شود:

```text
Metaverse-Rang-Geographical-Maps/
├── .github/
│   └── workflows/
│       └── add-to-project.yml      # ورک‌فلو خودکار مدیریت پروژه در گیت‌هاب
├── Earh/                           # دایرکتوری اصلی کره زمین
│   └── AryanaIsland/               # جزیره آریانا (ar-)
│       ├── Airport/                # نقشه فرودگاه (airport.geojson & airport.qmd)
│       ├── ArianaTower/            # برج آریایی - طبقات ۱ تا ۴۰
│       ├── MiddleTower/            # برج میانی - طبقات ۱ تا ۷
│       ├── OneTower/               # برج یک - طبقات ۰ تا ۵۱
│       ├── Park/                   # فضاهای سبز و پارک‌ها (park.geojson & park.qmd)
│       ├── Tejari/                 # املاک تجاری (tejari.geojson & tejari.qmd)
│       └── ZeroTower/              # برج صفر - طبقات ۱ تا ۱۲
├── LICENSE                         # مجوز انتشار متن‌باز
└── README.md                       # مستندات دوزبانه مخزن
```

---

### 🗺️ پوشش فعلی نقشه‌ها
در حال حاضر نقشه‌های **جزیره آریانا** به صورت کامل و تفکیک‌شده در مخزن مستقر شده‌اند:

| بخش / سازه | مسیر دایرکتوری | جزئیات و پوشش داده‌ها |
| :--- | :--- | :--- |
| **برج آریایی (Ariana Tower)** | `AryanaIsland/ArianaTower/` | ۴۰ طبقه (`F1` تا `F40`) با فایل پالیگان مجزا برای هر طبقه |
| **برج یک (One Tower)** | `AryanaIsland/OneTower/` | ۵۲ طبقه (`F0` تا `F51`) با فایل پالیگان مجزا برای هر طبقه |
| **برج صفر (Zero Tower)** | `AryanaIsland/ZeroTower/` | ۱۲ طبقه (`F1` تا `F12`) با فایل پالیگان مجزا برای هر طبقه |
| **برج میانی (Middle Tower)** | `AryanaIsland/MiddleTower/` | ۷ طبقه (`F1` تا `F7`) با فایل پالیگان مجزا برای هر طبقه |
| **املاک تجاری (Tejari)** | `AryanaIsland/Tejari/` | پالیگان‌های کاربری تجاری |
| **فرودگاه (Airport)** | `AryanaIsland/Airport/` | محدوده و پالیگان‌های فرودگاه جزیره |
| **فضای سبز (Park)** | `AryanaIsland/Park/` | پارک‌ها و فضاهای سبز عمومی |

> **مناطق در حال آماده‌سازی:** نقشه‌های **قزوین منطقه ۳ (`qa31`)** و **جزیره تنب بزرگ (`to11`)** نیز مطابق همین استاندارد به مخزن اضافه خواهند شد.

---

### 🏷️ استاندارد نام‌گذاری و فرمت فایل‌ها
جهت حفظ یکپارچگی داده‌ها و امکان پردازش خودکار، تمامی شناسه‌ها و فایل‌ها از قوانین زیر پیروی می‌کنند:

* **کدهای شناسایی مناطق:**
  * `ar-` : جزیره آریانا
  * `qa31` : قزوین – منطقه ۳ – اولین آزادسازی (مثال شناسه زمین: `qa31-1001`)
  * `to11` : جزیره تنب بزرگ – منطقه ۱ – اولین آزادسازی (مثال شناسه زمین: `to11-1001`)
* **نام‌گذاری طبقات برج‌ها:**
  * `[TowerName]_F[FloorNumber].geojson` (مانند `ArianaTower_F12.geojson` یا `TowerOne_F0.geojson`)
* **فرمت فایل‌ها:**
  * **`.geojson`**: فایل‌های استاندارد مکانی شامل مختصات پالیگان‌ها و ویژگی‌های هر ملک یا واحد.
  * **`.qmd`**: فایل‌های متادیتای نرم‌افزار QGIS جهت حفظ سیستم مختصات (CRS) و اطلاعات توصیفی لایه‌ها.

---

### 🚀 راهنمای استفاده

#### ۱. کلون کردن مخزن
```bash
git clone https://github.com/iranpsc/Metaverse-Rang-Geographical-Maps.git
cd Metaverse-Rang-Geographical-Maps
```

#### ۲. مشاهده در نرم‌افزار QGIS
۱. نرم‌افزار **QGIS** را باز کنید.  
۲. هر یک از فایل‌های `.geojson` را به داخل محیط نقشه بکشید و رها کنید (Drag & Drop).  
۳. فایل `.qmd` هم‌نام آن به صورت خودکار متادیتای لایه را بارگذاری می‌کند.

#### ۳. استفاده در وب (Leaflet / Mapbox)
```javascript
fetch('./Earh/AryanaIsland/Airport/airport.geojson')
  .then(response => response.json())
  .then(data => {
    L.geoJSON(data).addTo(map);
  });
```

---

### 🤝 مشارکت در توسعه (Contributing)
از مشارکت متخصصین GIS، توسعه‌دهندگان و جامعه متاورس رنگ استقبال می‌کنیم:
۱. مخزن را **Fork** کنید.  
۲. یک شاخه (Branch) جدید برای تغییرات خود بسازید (`git checkout -b feature/add-region-qa31`).  
۳. از معتبر بودن ساختار GeoJSON و رعایت **استاندارد نام‌گذاری** اطمینان حاصل کنید.  
۴. تغییرات را کامیت کرده و یک **Pull Request** مرتبط با Issue مربوطه ثبت نمایید.

---

### 📄 مجوز انتشار (License)
این پروژه به صورت متن‌باز و تحت شرایط درج‌شده در فایل [LICENSE](./LICENSE) منتشر شده است.

</div>
