# Analisis Sentimen & Pola Interaksi #KaburAjaDulu pada Platform X

Repositori ini menyimpan skrip Python dan berkas dataset untuk proyek analisis sentimen serta interaksi publik terkait tagar **#KaburAjaDulu** pada platform X (periode **21–31 Maret 2025**, sebanyak **1.499 post**). Dataset hasil pembersihan dan pelabelan pada proyek ini selanjutnya divisualisasikan ke dalam dashboard interaktif **Power BI**.

## Alur Kerja Proyek
1. **Pengumpulan Data (*Crawling*):** Mengambil data post terkait `#KaburAjaDulu` dari platform X pada rentang 21–31 Maret 2025.
2. **Pembersihan & Pelabelan:** Membersihkan teks dan melakukan pelabelan sentimen otomatis (Positif, Netral, Negatif) menggunakan Python.
3. **Visualisasi & Insight:** Mengolah dan menyajikan metrik volume post, proporsi sentimen, pola waktu aktif, serta komposisi engagement di Power BI.

## Isi Repositori
* `crawling data.py` — Skrip pengumpulan data post dari X.
* `analisis sentimen.py` — Skrip pembersihan data dan analisis/pelabelan sentimen (sebelumnya sempat dinamai `pembersihan_vis.py`).
* `kaburajadulu_BARU.csv` — Berkas data hasil pengumpulan awal.
* `kaburajadulu_dataset_clean.csv` — Dataset yang telah melalui tahap pembersihan.
* `kaburajadulu_label.csv` — Dataset hasil pelabelan sentimen untuk tahap analisis dan visualisasi.

## Ringkasan Temuan Utama
* **Dominasi Sentimen Positif:** **87,93%** post (1.318 dari 1.499 post) berlabel positif.
* **Volume vs. Engagement:** Kategori negatif memiliki total engagement tertinggi (`~7,3Rb`), menandakan adanya beberapa post tertentu yang mendapat interaksi sangat besar; secara keseluruhan **Like** mendominasi interaksi.
* **Waktu Aktif:** Puncak volume post harian terjadi pada **22 Maret 2025**, dengan aktivitas per jam memuncak pada siang hari dan melandai menjelang malam.

## Catatan Data & Privasi
* Pelabelan sentimen dilakukan secara otomatis menggunakan skrip Python.
* Identitas `username` tidak ditampilkan pada laporan/dashboard demi menjaga privasi, dan informasi lokasi tidak disertakan karena kosong pada data.
