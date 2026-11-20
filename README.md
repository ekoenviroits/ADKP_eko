# Model Kebocoran Hidrogen & Efektivitas Detektor Gas di H2 Plant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ekoenviroits/ADKP_eko/blob/main/H2_leak_dispersion_detector_placement.ipynb)

> Tugas UAS: Pemodelan

## Ringkasan

Repositori ini memodelkan kebocoran hidrogen di **H2 plant pendingin generator di sebuah PLTGU**. Plant terdiri dari elektroliser alkali (KOH) ±5,6 Nm³/jam, dryer, buffer tank, dan kompresor diafragma 2 tahap di dalam *Hydrogen Generation Room*, serta *charging manifold* dan tabung H₂ di *storage area* beratap di sebelahnya.

Masukan model diambil dari **data plant**, yaitu riwayat work order 2021–2026 dan data teknis vendor (tekanan operasi, ukuran peralatan, layout ruangan, setelan detektor gas). Nilai yang dipakai dirangkum secara umum. Dokumen asli bersifat internal dan **tidak** disertakan di repositori ini.

**Pertanyaan utama:** jika terjadi kebocoran H₂, apakah terbentuk campuran mudah terbakar (≥ 4 %vol, LFL), apakah detektor gas mendeteksinya, dan apakah alarm berbunyi cukup lama sebelum campuran menjadi mudah terbakar?

| | A. Drain buffer tank | B1. Tubing kompresor, check valve berfungsi | B2. Tubing kompresor, check valve gagal | C. Charging manifold |
|---|---|---|---|---|
| Lokasi | Dalam gedung | Dalam gedung | Dalam gedung | Luar gedung (storage area) |
| Dasar | **Kejadian nyata** (work order 2024) | What-If | What-If (kegagalan safeguard) | What-If |
| Tekanan | ± 9,7 bar | ± 165 bar | ± 165 bar | ± 165 bar |
| Sumber gas | Isi buffer tank | Isi tubing sisi kompresor saja | + aliran balik dari 1 cradle tabung | Tabung di storage area |
| Model HyRAM+ | Akumulasi di plafon | Akumulasi di plafon | Akumulasi di plafon | Jet/plume udara terbuka |
| Detektor | Plafon, alarm 25 % LEL | Plafon, alarm 25 % LEL | Plafon, alarm 25 % LEL | Belum ada → analisis penempatan |

## Metode

| Langkah | Isi | Sumber |
|---|---|---|
| Model fisis | Model *indoor release* (jet → plume → lapisan bercampur di plafon, ventilasi, blowdown) dan model jet/plume buoyant | **HyRAM+ v6.1**, Sandia National Laboratories, dipakai sebagai library |
| Data masukan | Tekanan operasi, volume buffer tank, ukuran drain dan tubing, ukuran ruangan, setelan alarm detektor | Data plant (dirangkum) |
| Monte Carlo A, B1, B2 | 80 sampel per skenario; ukuran lubang, tekanan, inventori, bukaan ventilasi, arah semburan | **Kontribusi tugas ini** |
| Check valve & excess flow valve | Perbandingan check valve berfungsi vs gagal; ambang EFV 450 Nm³/jam setara lubang 1,2 mm pada 165 bar | **Kontribusi tugas ini** |
| Sebaran gas di penampang ruangan | Jet dari titik bocor dan lapisan di plafon pada beberapa waktu, dari lintasan plume HyRAM+ | **Kontribusi tugas ini** |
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
| Ukuran Hydrogen Generation Room | 6,25 × 5,6 m | data plant (bangunan & layout) |
| Alarm detektor gas | 25 % LEL (1 %vol), sensor menghadap ke bawah 0,3 m di bawah plafon | data plant |
| Check valve & excess flow valve | ada; EFV 450 Nm³/jam | data plant |
| Penyimpanan | 4 cradle × 25 tabung, manifold 168–172 bar | data plant |
| Tinggi plafon | 3,5 m (syarat vendor ≥ 1,85 m panel + 1,52 m = 3,37 m) | diturunkan dari data plant |
| Bukaan ventilasi | 0,1–0,5 m² atas & bawah (vendor hanya mensyaratkan *well-ventilated room*) | **asumsi** |
| Isi tubing sisi kompresor | 2–10 L | **asumsi** |
| Volume per tabung | ±50 L (1 cradle ≈ 1,25 m³) | **asumsi** |

### Modifikasi terhadap kode asli HyRAM+
- Batas integrasi jet `Ymin` diturunkan dari 7×10⁻⁴ (default, ≈ 1 %vol) ke 1×10⁻⁴ (≈ 0,14 %vol). Dengan nilai default, konsentrasi di sekitar ambang alarm detektor terpotong.
- Model jet HyRAM+ hanya menghasilkan medan konsentrasi 2D pada bidang jet. Tugas ini menambahkan perhitungan konsentrasi di titik 3D sembarang, sehingga arah kebocoran dan posisi detektor bisa divariasikan.
- Kode HyRAM+ sendiri tidak diubah. Semua tambahan berada di dalam notebook.

## Hasil utama

| | A. Buffer tank (dalam) | B1. Check valve berfungsi | B2. Check valve gagal | C. Manifold (luar) |
|---|---|---|---|---|
| Kasus dasar, lubang 1 mm | Lapisan maks. 2,1 %vol; alarm 34 s; **tidak** mencapai LFL | Lapisan maks. 1,8 %vol; alarm 2 s; **tidak** mencapai LFL | Lapisan maks. 6,2 %vol; alarm 2 s; LFL 75 s | Laju 7,8 g/s; zona LFL 3,0 m |
| Monte Carlo: terdeteksi | 100 % | 100 % | 100 % | 7 % (1 detektor terbaik), 17 % (6 detektor) |
| Monte Carlo: ≥ LFL | 58 % kasus (lubang ≥ 1,4 mm) | **3 %** kasus (lubang ≥ 2,7 mm) | **69 %** kasus (lubang ≥ 0,25 mm) | Zona LFL median 2,1 m, P95 10,8 m |
| Median waktu alarm → LFL | 114 s (26 % kasus < 60 s) | – | 223 s (15 % kasus < 60 s) | – |
| Overpressure jika menyala (median) | 140 kPa | – | 258 kPa | – |

**Sebaran H₂ di penampang ruangan (Skenario B2, bocor 1 mm):** jet dari titik bocor, lalu lapisan yang menebal di bawah plafon.
![Sebaran B2 di ruangan](figures/B2_sebaran_penampang_ruangan.png)
![Skenario B1](figures/B1_check_valve_berfungsi.png)
![Skenario B2](figures/B2_check_valve_gagal.png)
![Monte Carlo dalam gedung](figures/AB_monte_carlo_dalam_gedung.png)

**Luar gedung (Skenario C):** sebaran zona mudah terbakar, tata letak detektor terpilih, dan kebocoran yang terdeteksi vs lolos.
![Kontur C](figures/C_kontur_charging_manifold.png)
![Sebaran dan detektor C](figures/C_sebaran_dan_tata_letak_detektor.png)

### Interpretasi
- **Di dalam gedung, detektor plafon andal untuk mendeteksi.** H₂ naik dan terkumpul di plafon, sehingga semua kebocoran terdeteksi.
- **Check valve adalah safeguard kunci di sisi tekanan tinggi.** Jika berfungsi (B1), isi tubing sisi kompresor terlalu sedikit untuk membuat ruangan mudah terbakar, kecuali lubangnya besar. Jika gagal (B2), aliran balik dari tabung membuat 69 % kebocoran mencapai LFL.
- **Excess flow valve tidak menutup celah itu.** EFV hanya memutus aliran di atas 450 Nm³/jam (setara lubang ±1,2 mm). Padahal kebocoran sekecil 0,25 mm sudah cukup untuk membentuk lapisan mudah terbakar jika check valve gagal.
- **Waktu peringatan bervariasi** dari beberapa detik sampai beberapa menit. Sebagian kasus kurang dari 1 menit, jadi alarm sebaiknya terhubung **otomatis** ke shutdown kompresor dan elektroliser, isolasi sumber, dan ventilasi darurat.
- **Kebocoran nyata di buffer tank (A)** hanya mencapai LFL jika lubangnya cukup besar (≥ ±1,4 mm). Kebocoran sambungan kecil seperti di work order 2024 terdeteksi tanpa membentuk campuran mudah terbakar.
- **Di luar gedung (C), detektor titik hampir tidak efektif.** Jet tekanan tinggi itu sempit dan mudah lolos. Pertimbangkan detektor ultrasonik atau open-path.
- **Implikasi untuk HAZOP/What-If:** "gas detector" baru layak diklaim sebagai safeguard jika dihubungkan dengan aksi otomatis, dan efektivitasnya berbeda antara dalam dan luar gedung. Keandalan check valve perlu dijamin (uji berkala atau check valve ganda) dan dinilai dalam LOPA.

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

- Ventilasi, isi tubing sisi kompresor, dan volume per tabung adalah asumsi. Tinggi plafon diturunkan dari syarat minimum vendor.
- Skenario B2 memakai satu cradle. Jika beberapa cradle terhubung, inventori lebih besar dan hasilnya lebih buruk.
- Model dalam gedung menganggap lapisan tercampur merata, sehingga konsentrasi lokal dekat jet bisa lebih tinggi. Ventilasi mekanis/HVAC tidak dimodelkan.
- Model luar gedung: udara diam, atap storage area tidak dimodelkan, dan laju bocor konstan.
- Detektor dianggap ideal. Waktu respons dan keandalan (PFD) belum dimasukkan, dan bisa dikembangkan lewat LOPA.
- Overpressure adalah nilai maksimum HyRAM+ jika lapisan menyala pada saat terburuk, bukan prediksi pasti.
- Work order "kebocoran tahap 2 kompresor" (2025) kemungkinan merujuk ke kebocoran diafragma internal. Skenario B1/B2 dianalisis sebagai kejadian What-If, bukan rekonstruksi kejadian tersebut.

## Penggunaan alat bantu AI

Kode dan README disusun dengan bantuan asisten AI (Claude), lalu telah dibaca, dijalankan, dan diperiksa oleh penulis. Penulis bertanggung jawab atas isi dan interpretasi model.

## Referensi

1. Ehrhart, B. D., Hecht, E. S., & Devin, M. C. (2025). *Hydrogen Plus Other Alternative Fuels Risk Assessment Models (HyRAM+) Version 6.0 Technical Reference Manual* (SAND2025-04942). Sandia National Laboratories.
2. Sandia National Laboratories (2025). *HyRAM+ v6.1* [Computer software]. https://github.com/sandialabs/hyram. doi:10.11578/dc.20251106.9
3. Data plant: riwayat work order dan data teknis vendor H2 plant (internal, tidak dipublikasikan).

## Lisensi

HyRAM+ dirilis dengan lisensi **GPL-3.0**. Karena notebook ini memakai HyRAM+ sebagai library, kode di repositori ini juga dibagikan di bawah GPL-3.0.
