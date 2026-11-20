# Model Kebocoran Hidrogen & Efektivitas Detektor Gas di H2 Plant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ekoenviroits/ADKP_eko/blob/main/H2_leak_dispersion_detector_placement.ipynb)

> Tugas UAS: Pemodelan

## Ringkasan

Repositori ini memodelkan kebocoran hidrogen di **H2 plant pendingin generator di sebuah PLTGU**. Plant terdiri dari elektroliser alkali (KOH) ±5,6 Nm³/jam, dryer, buffer tank, dan kompresor diafragma 2 tahap di dalam *Hydrogen Generation Room*, serta *charging manifold* dan tabung H₂ di *storage area* beratap di sebelahnya.

Masukan model diambil dari **data plant**, yaitu riwayat work order 2021–2026 dan data teknis vendor (tekanan operasi, ukuran peralatan, layout ruangan, setelan detektor gas). Nilai yang dipakai dirangkum secara umum. Dokumen asli bersifat internal dan **tidak** disertakan di repositori ini.

**Pertanyaan utama:** jika terjadi kebocoran H₂, apakah terbentuk campuran mudah terbakar (≥ 4 %vol, LFL), apakah detektor gas mendeteksinya, dan apakah alarm berbunyi cukup lama sebelum campuran menjadi mudah terbakar?

| | A. Drain buffer tank | B. Tubing keluaran kompresor | C. Charging manifold |
|---|---|---|---|
| Lokasi | Dalam gedung | Dalam gedung | Luar gedung (storage area) |
| Dasar | **Kejadian nyata** (work order 2024) | Kejadian kredibel (What-If) | Kejadian kredibel (What-If) |
| Tekanan | ± 9,7 bar | ± 165 bar | ± 165 bar |
| Model HyRAM+ | Akumulasi lapisan H₂ di plafon | Akumulasi lapisan H₂ di plafon | Jet/plume udara terbuka |
| Detektor | Terpasang di plafon, alarm 25 % LEL | Terpasang di plafon, alarm 25 % LEL | Belum ada → analisis penempatan |

## Metode

| Langkah | Isi | Sumber |
|---|---|---|
| Model fisis | Model *indoor release* (jet → plume → lapisan bercampur di plafon, ventilasi, blowdown) dan model jet/plume buoyant | **HyRAM+ v6.1**, Sandia National Laboratories, dipakai sebagai library |
| Data masukan | Tekanan operasi, volume buffer tank, ukuran drain dan tubing, ukuran ruangan, setelan alarm detektor | Data plant (dirangkum) |
| Monte Carlo A & B | 100 sampel per skenario; ukuran lubang, tekanan, inventori, bukaan ventilasi, arah semburan | **Kontribusi tugas ini** |
| Waktu peringatan detektor | Selisih waktu antara alarm detektor plafon (1 %vol) dan saat lapisan mencapai LFL (4 %vol) | **Kontribusi tugas ini** |
| Konsentrasi di titik detektor (3D) | Fungsi baru dari profil Gaussian HyRAM+, divalidasi identik dengan `Jet._radial_profile` | **Kontribusi tugas ini** |
| Monte Carlo C & penempatan detektor | 300 sampel; 132 kandidat lokasi detektor; pemilihan kombinasi dengan algoritma *greedy* | **Kontribusi tugas ini** |

### Data plant vs asumsi

| Parameter | Nilai | Sumber |
|---|---|---|
| Tekanan buffer tank | 9,7 bar (regulator 9–11 bar) | data plant |
| Volume buffer tank | 0,91 m³ (240 galon) | data plant |
| Drain buffer tank | 3/4" (ID 20,9 mm) | data plant |
| Tekanan keluaran kompresor | ±165 bar | data plant |
| Tubing tekanan tinggi | 1/4" × 0,035" (ID 4,57 mm) | data plant |
| Ukuran Hydrogen Generation Room | 6,8 × 5,6 m | data plant (layout) |
| Alarm detektor gas | 25 % LEL (1 %vol), dipasang di plafon | data plant |
| Tinggi plafon | 4,0 m | **asumsi** |
| Bukaan ventilasi | 0,1–0,5 m² atas & bawah | **asumsi** |
| Inventori tekanan tinggi | 0,1–0,4 m³ (2–8 tabung 50 L) | **asumsi** |

### Modifikasi terhadap kode asli HyRAM+
- Batas integrasi jet `Ymin` diturunkan dari 7×10⁻⁴ (default, ≈ 1 %vol) ke 1×10⁻⁴ (≈ 0,14 %vol). Dengan nilai default, konsentrasi di sekitar ambang alarm detektor terpotong.
- Model jet HyRAM+ hanya menghasilkan medan konsentrasi 2D pada bidang jet. Tugas ini menambahkan perhitungan konsentrasi di titik 3D sembarang, sehingga arah kebocoran dan posisi detektor bisa divariasikan.
- Kode HyRAM+ sendiri tidak diubah. Semua tambahan berada di dalam notebook.

## Hasil utama

| | A. Buffer tank (dalam) | B. Kompresor (dalam) | C. Manifold (luar) |
|---|---|---|---|
| Kasus dasar, lubang 1 mm | Lapisan maks. 1,9 %vol; alarm 38 s; **tidak** mencapai LFL | Alarm 2 s; LFL tercapai 120 s; waktu peringatan 118 s | Laju 7,8 g/s; zona LFL 3,0 m |
| Monte Carlo: terdeteksi | 100 % | 100 % | 7 % (1 detektor terbaik), 17 % (6 detektor) |
| Monte Carlo: lapisan/zona ≥ LFL | 42 % kasus (lubang ≥ 1,8 mm) | 76 % kasus (lubang ≥ 0,3 mm) | Zona LFL median 2,1 m, P95 10,8 m |
| Median waktu peringatan | 120 s | **44 s** (55 % kasus < 60 s) | – |
| Overpressure jika menyala (median) | 127 kPa | 395 kPa | – |

**Sebaran H₂ di penampang ruangan (Skenario B, bocor 1 mm):** jet dari titik bocor, lalu lapisan yang menebal di bawah plafon.
![Sebaran B di ruangan](figures/B_sebaran_penampang_ruangan.png)
![Skenario B](figures/B_kompresor_dalam_gedung.png)
![Monte Carlo dalam gedung](figures/AB_monte_carlo_dalam_gedung.png)

**Luar gedung (Skenario C):** sebaran zona mudah terbakar, tata letak detektor terpilih, dan kebocoran yang terdeteksi vs lolos.
![Kontur C](figures/C_kontur_charging_manifold.png)
![Sebaran dan detektor C](figures/C_sebaran_dan_tata_letak_detektor.png)

### Interpretasi
- **Di dalam gedung, detektor plafon andal untuk mendeteksi.** H₂ naik dan terkumpul di plafon, sehingga semua kebocoran terdeteksi.
- **Masalahnya adalah waktu.** Pada sisi tekanan tinggi (B), lapisan mudah terbakar terbentuk rata-rata kurang dari 1 menit setelah alarm. Respons manual operator kemungkinan terlambat, jadi alarm perlu terhubung **otomatis** ke shutdown kompresor dan elektroliser, isolasi sumber, dan ventilasi darurat.
- **Kebocoran nyata di buffer tank (A)** hanya mencapai LFL jika lubangnya cukup besar (≥ ±1,8 mm). Kebocoran sambungan kecil seperti di work order 2024 terdeteksi tanpa membentuk campuran mudah terbakar.
- **Di luar gedung (C), detektor titik hampir tidak efektif.** Jet tekanan tinggi itu sempit dan mudah lolos. Pertimbangkan detektor ultrasonik atau open-path.
- **Implikasi untuk HAZOP/What-If:** "gas detector" baru layak diklaim sebagai safeguard jika dihubungkan dengan aksi otomatis, dan efektivitasnya berbeda antara dalam dan luar gedung.

## Cara menjalankan

**Google Colab (disarankan)**
1. Klik tombol *Open in Colab* di atas.
2. Jalankan sel instalasi (`pip install "hyram==6.1" "scipy<1.15"`). Pesan merah `pip dependency resolver ... jax requires scipy>=1.15` aman diabaikan.
3. Pilih *Runtime → Restart session*, lalu *Runtime → Run all*.
4. Waktu jalan total sekitar 10–15 menit di Colab, karena Monte Carlo model ruangan sekitar 1 s per sampel.

**Lokal**
```bash
pip install -r requirements.txt
jupyter notebook H2_leak_dispersion_detector_placement.ipynb
```

> ⚠️ HyRAM+ 6.1 menghasilkan error `dopri5._solout() takes 3 positional arguments but 7 were given` dengan SciPy ≥ 1.15, sehingga versi SciPy harus < 1.15.

**Mengganti data:** ubah tabel `PLANT` di Bagian 2 (tekanan, volume, ukuran ruangan, setelan alarm) serta distribusi Monte Carlo di masing-masing skenario.

## Struktur repositori

```
├── H2_leak_dispersion_detector_placement.ipynb   # notebook utama (sudah berisi output)
├── requirements.txt
├── figures/                                      # grafik hasil untuk README
└── README.md
```

## Keterbatasan

- Tinggi plafon, ventilasi, dan inventori tekanan tinggi adalah asumsi.
- Model dalam gedung menganggap lapisan tercampur merata, sehingga konsentrasi lokal dekat jet bisa lebih tinggi. Ventilasi mekanis/HVAC tidak dimodelkan.
- Model luar gedung: udara diam, atap storage area tidak dimodelkan, dan laju bocor konstan.
- Detektor dianggap ideal. Waktu respons dan keandalan (PFD) belum dimasukkan, dan bisa dikembangkan lewat LOPA.
- Overpressure adalah nilai maksimum HyRAM+ jika lapisan menyala pada saat terburuk, bukan prediksi pasti.
- Work order "kebocoran tahap 2 kompresor" (2025) kemungkinan merujuk ke kebocoran diafragma internal. Skenario B dianalisis sebagai kejadian What-If, bukan rekonstruksi kejadian tersebut.

## Penggunaan alat bantu AI

Kode dan README disusun dengan bantuan asisten AI (Claude), lalu telah dibaca, dijalankan, dan diperiksa oleh penulis. Penulis bertanggung jawab atas isi dan interpretasi model.

## Referensi

1. Ehrhart, B. D., Hecht, E. S., & Devin, M. C. (2025). *Hydrogen Plus Other Alternative Fuels Risk Assessment Models (HyRAM+) Version 6.0 Technical Reference Manual* (SAND2025-04942). Sandia National Laboratories.
2. Sandia National Laboratories (2025). *HyRAM+ v6.1* [Computer software]. https://github.com/sandialabs/hyram. doi:10.11578/dc.20251106.9
3. Data plant: riwayat work order dan data teknis vendor H2 plant (internal, tidak dipublikasikan).

## Lisensi

HyRAM+ dirilis dengan lisensi **GPL-3.0**. Karena notebook ini memakai HyRAM+ sebagai library, kode di repositori ini juga dibagikan di bawah GPL-3.0.
