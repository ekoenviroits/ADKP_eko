# Model Kebocoran Hidrogen & Efektivitas Detektor Gas di H2 Plant

**Model first principles (HyRAM+) dan Monte Carlo untuk menilai kebocoran H₂ dan efektivitas safeguard di H2 plant pendingin generator**

| | |
|---|---|
| **Nama** | Eko Purwanto |
| **NPM** | 2506564090 |
| **Program** | Magister Teknik Kimia, Peminatan Manajemen Keselamatan Proses, Universitas Indonesia |
| **Mata kuliah** | Analisis Data dalam Keselamatan Proses 2026 |
| **Dosen** | Ir. Riezqa Andika, Ph.D. |
| **Tugas** | Tugas Pengganti UAS: Pemodelan Berbasis Python di Google Colab |
| **Versi** | v3 (4 Desember 2026) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ekoenviroits/ADKP_eko/blob/main/H2_leak_dispersion_detector_placement.ipynb)

---

## Ringkasan

Repositori ini memodelkan kebocoran hidrogen di **H2 plant pendingin generator di sebuah PLTGU** dengan model fisis HyRAM+ (Ehrhart dkk., 2025; Sandia National Laboratories, 2025) dan simulasi Monte Carlo. Masukannya berasal dari data plant: riwayat work order 2021–2026 dan data teknis vendor (Data internal H2 plant, 2026).

**Temuan utama:**

- **Di dalam gedung, detektor plafon mendeteksi 100 % kebocoran**, karena H₂ naik dan terkumpul di plafon.
- **Check valve adalah safeguard kunci di sisi tekanan tinggi (165 bar).** Jika berfungsi, hanya **2,5 %** kebocoran yang membuat ruangan mudah terbakar. Jika gagal, angkanya naik menjadi **69 %**.
- **Excess flow valve (450 Nm³/jam) tidak menutup celah itu.** EFV baru menutup untuk lubang di atas ±1,2 mm, padahal lubang 0,25 mm sudah cukup berbahaya jika check valve gagal.
- **Waktu dari alarm sampai ruangan mudah terbakar** bervariasi dari beberapa detik sampai beberapa menit, dan 15–26 % kasus kurang dari 1 menit. Alarm sebaiknya terhubung otomatis ke shutdown.
- **Di luar gedung, detektor titik hanya menangkap 7–17 %** kebocoran jet bertekanan tinggi.

> Nilai dari data plant dirangkum secara umum. Dokumen asli bersifat internal dan **tidak** disertakan di repositori ini.

---

## Daftar isi

1. [Latar belakang](#1-latar-belakang)
2. [Pertanyaan yang dijawab](#2-pertanyaan-yang-dijawab)
3. [Cara kerja model](#3-cara-kerja-model)
4. [Data plant dan asumsi](#4-data-plant-dan-asumsi)
5. [Hasil](#5-hasil)
6. [Tutorial menjalankan model](#6-tutorial-menjalankan-model)
7. [Panduan membaca kode](#7-panduan-membaca-kode)
8. [Struktur repo](#8-struktur-repo)
9. [Asumsi dan keterbatasan](#9-asumsi-dan-keterbatasan)
10. [Referensi](#10-referensi)
11. [Pernyataan penggunaan AI](#11-pernyataan-penggunaan-ai)
12. [Lisensi](#12-lisensi)

---

## 1. Latar belakang

Generator besar di PLTGU didinginkan dengan gas hidrogen. Hidrogen untuk keperluan ini diproduksi di lokasi oleh H2 plant: elektroliser alkali (KOH) ±5,6 Nm³/jam, dryer, buffer tank, dan kompresor diafragma 2 tahap di dalam *Hydrogen Generation Room*, lalu disimpan dalam tabung bertekanan ±165 bar di *storage area* beratap di sebelahnya.

Hidrogen sangat mudah terbakar (LFL 4 %vol), sangat ringan sehingga naik dan menumpuk di bawah plafon, dan mudah bocor dari sambungan (International Organization for Standardization [ISO], 2015; Molkov, 2012a). Karena itu pembangkitan, penyimpanan, dan perpipaan hidrogen diatur secara khusus (National Fire Protection Association [NFPA], 2023). Riwayat work order plant mencatat kebocoran nyata di sambungan drain buffer tank (2024). Dalam analisis HAZOP atau What-If, kebocoran seperti ini biasanya dianggap terkendali oleh *safeguard* seperti detektor gas, check valve, dan excess flow valve, tetapi efektivitasnya jarang diuji secara kuantitatif. Padahal suatu safeguard baru dapat diklaim sebagai lapisan proteksi jika efektivitas dan keandalannya terbukti (Center for Chemical Process Safety [CCPS], 2001). Model ini mengisi celah tersebut.

## 2. Pertanyaan yang dijawab

> Jika terjadi kebocoran H₂, apakah terbentuk campuran mudah terbakar (≥ 4 %vol, LFL), apakah detektor gas mendeteksinya, dan apakah alarm berbunyi cukup lama sebelum campuran menjadi mudah terbakar?

| | A. Drain buffer tank | B1. Tubing kompresor, check valve berfungsi | B2. Tubing kompresor, check valve gagal | C. Charging manifold |
|---|---|---|---|---|
| Lokasi | Dalam gedung | Dalam gedung | Dalam gedung | Luar gedung (storage area) |
| Dasar | **Kejadian nyata** (work order 2024) | What-If | What-If (kegagalan safeguard) | What-If |
| Tekanan | ± 9,7 bar | ± 165 bar | ± 165 bar | ± 165 bar |
| Sumber gas | Isi buffer tank | Isi tubing sisi kompresor saja | + aliran balik dari 1 cradle tabung | Tabung di storage area |
| Model HyRAM+ | Akumulasi di plafon | Akumulasi di plafon | Akumulasi di plafon | Jet/plume udara terbuka |
| Detektor | Plafon, alarm 25 % LEL | Plafon, alarm 25 % LEL | Plafon, alarm 25 % LEL | Belum ada → analisis penempatan |

## 3. Cara kerja model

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

Model jet di Skenario C mengikuti model jet buoyant H₂ dari Houf dan Schefer (2008). Model di dalam gedung memakai konsep lapisan gas ringan di bawah plafon yang keluar-masuk lewat bukaan atas dan bawah, sejalan dengan teori ventilasi alami Linden dkk. (1990); perilaku kebocoran H₂ di ruang tertutup juga telah dipelajari secara eksperimental, misalnya oleh Merilo dkk. (2011). Komputasi memakai NumPy (Harris dkk., 2020), pandas (McKinney, 2010), Matplotlib (Hunter, 2007), dan SciPy (Virtanen dkk., 2020).

**Modifikasi terhadap kode asli HyRAM+**
- Batas integrasi jet `Ymin` diturunkan dari 7×10⁻⁴ (default, ≈ 1 %vol) ke 1×10⁻⁴ (≈ 0,14 %vol). Dengan nilai default, konsentrasi di sekitar ambang alarm detektor terpotong.
- Model jet HyRAM+ hanya menghasilkan medan konsentrasi 2D pada bidang jet. Tugas ini menambahkan perhitungan konsentrasi di titik 3D sembarang, sehingga arah kebocoran dan posisi detektor bisa divariasikan.
- Kode HyRAM+ sendiri tidak diubah. Semua tambahan berada di dalam notebook.

## 4. Data plant dan asumsi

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
| Bukaan ventilasi | 0,1–0,5 m² atas & bawah (vendor hanya mensyaratkan *well-ventilated room*); divariasikan karena desain bukaan sangat memengaruhi akumulasi H₂ (Ghatauray dkk., 2019) | **asumsi** |
| Isi tubing sisi kompresor | 2–10 L | **asumsi** |
| Volume per tabung | ±50 L (1 cradle ≈ 1,25 m³) | **asumsi** |

## 5. Hasil

| | A. Buffer tank (dalam) | B1. Check valve berfungsi | B2. Check valve gagal | C. Manifold (luar) |
|---|---|---|---|---|
| Kasus dasar, lubang 1 mm | Lapisan maks. 2,1 %vol; alarm 34 s; **tidak** mencapai LFL | Lapisan maks. 1,8 %vol; alarm 2 s; **tidak** mencapai LFL | Lapisan maks. 6,2 %vol; alarm 2 s; LFL 75 s | Laju 7,8 g/s; zona LFL 3,0 m |
| Monte Carlo: terdeteksi | 100 % | 100 % | 100 % | 7 % (1 detektor terbaik), 17 % (6 detektor) |
| Monte Carlo: ≥ LFL | 57,5 % kasus (lubang ≥ 1,4 mm) | **2,5 %** kasus (lubang ≥ 2,7 mm) | **69 %** kasus (lubang ≥ 0,25 mm) | Zona LFL median 2,1 m, P95 10,8 m |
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

**Interpretasi**
- **Di dalam gedung, detektor plafon andal untuk mendeteksi.** H₂ naik dan terkumpul di plafon, sehingga semua kebocoran terdeteksi.
- **Check valve adalah safeguard kunci di sisi tekanan tinggi.** Jika berfungsi (B1), isi tubing sisi kompresor terlalu sedikit untuk membuat ruangan mudah terbakar, kecuali lubangnya besar. Jika gagal (B2), aliran balik dari tabung membuat 69 % kebocoran mencapai LFL.
- **Excess flow valve tidak menutup celah itu.** EFV hanya memutus aliran di atas 450 Nm³/jam (setara lubang ±1,2 mm). Padahal kebocoran sekecil 0,25 mm sudah cukup untuk membentuk lapisan mudah terbakar jika check valve gagal.
- **Waktu peringatan bervariasi** dari beberapa detik sampai beberapa menit. Sebagian kasus kurang dari 1 menit, jadi alarm sebaiknya terhubung **otomatis** ke shutdown kompresor dan elektroliser, isolasi sumber, dan ventilasi darurat.
- **Kebocoran nyata di buffer tank (A)** hanya mencapai LFL jika lubangnya cukup besar (≥ ±1,4 mm). Kebocoran sambungan kecil seperti di work order 2024 terdeteksi tanpa membentuk campuran mudah terbakar.
- **Di luar gedung (C), detektor titik hampir tidak efektif.** Jet tekanan tinggi itu sempit dan mudah lolos. Pertimbangkan detektor ultrasonik atau open-path. Pemilihan dan penempatan detektor perlu mengikuti IEC 60079-29-2 (International Electrotechnical Commission [IEC], 2015), dan penempatan sensor H₂ masih menjadi topik riset aktif (Tchouvelev dkk., 2020).
- **Implikasi untuk HAZOP/What-If:** "gas detector" baru layak diklaim sebagai safeguard jika dihubungkan dengan aksi otomatis, dan efektivitasnya berbeda antara dalam dan luar gedung. Keandalan check valve perlu dijamin (uji berkala atau check valve ganda) dan dinilai dalam LOPA (CCPS, 2001).

## 6. Tutorial menjalankan model

**Google Colab (disarankan)**
1. Klik tombol *Open in Colab* di atas.
2. Klik **Runtime → Run all**. Notebook berjalan dari atas ke bawah tanpa langkah manual, tanpa file lokal, dan tanpa unggahan data: semua masukan sudah ada di dalam notebook (Bagian 2). Waktu jalan sekitar 10–15 menit, karena Monte Carlo model ruangan sekitar 1 s per sampel.
3. Pesan merah `pip dependency resolver ... jax requires scipy>=1.15` di sel instalasi **aman diabaikan**.
4. Jika Colab sudah memuat SciPy versi baru sebelum instalasi, sel instalasi me-restart runtime secara otomatis dan menampilkan pesan. Setelah itu cukup klik **Run all** sekali lagi. Pastikan Bagian 2 menampilkan `SciPy : 1.14.x`.

**Reproducible:** semua simulasi Monte Carlo memakai *random seed* tetap (`SEED = 42`), sehingga setiap Run all menghasilkan angka yang sama persis dengan yang tercantum di README ini.

**Lokal**
```bash
pip install -r requirements.txt
jupyter notebook H2_leak_dispersion_detector_placement.ipynb
```

> ⚠️ HyRAM+ 6.1 menghasilkan error `dopri5._solout() takes 3 positional arguments but 7 were given` dengan SciPy ≥ 1.15, sehingga versi SciPy harus < 1.15.

**Mengganti data:** ubah tabel `PLANT` di Bagian 2 (tekanan, volume, ukuran ruangan, setelan alarm) serta distribusi Monte Carlo di masing-masing skenario. Nilai yang sama juga tersedia sebagai contoh input di `data/parameter_input.csv`.

## 7. Panduan membaca kode

| Bagian notebook | Isi | Fungsi utama |
|---|---|---|
| 1. Instalasi | Memasang HyRAM+ dan SciPy versi yang cocok, dengan restart otomatis bila perlu | – |
| 2. Impor & data plant | Tabel `PLANT` berisi semua masukan, ditandai [plant] atau [asumsi] | `h2()` membuat fluida H₂ pada tekanan tertentu |
| Model dalam gedung | Simulasi kebocoran di Hydrogen Generation Room | `bocor_dalam()` menjalankan model *indoor release* dan menghitung waktu alarm dan waktu LFL; `plot_waktu()` dan `gambar_ruang()` menggambar hasilnya |
| Skenario A | Drain buffer tank, 9,7 bar | `bocor_dalam()` |
| Skenario B | Tubing kompresor 165 bar, check valve berfungsi (B1) vs gagal (B2), ambang EFV | `bocor_dalam()` |
| Monte Carlo A, B1, B2 | 80 sampel acak per skenario dan ringkasannya | `mc_dalam()` |
| Skenario C | Charging manifold di luar gedung, model jet | `buat_jet()` |
| C.1 Sensitivitas | Jarak LFL untuk berbagai tekanan dan diameter lubang | `buat_jet()` |
| C.2 Fungsi baru | Konsentrasi H₂ di titik 3D (posisi detektor), dengan validasi terhadap HyRAM+ | `fraksi_mol_di_titik()` |
| C.3 Monte Carlo & penempatan detektor | 300 sampel, 132 kandidat lokasi, pemilihan detektor terbaik | `pilih_detektor()` (algoritma greedy) |
| Kesimpulan otomatis | Ringkasan angka dan implikasi untuk HAZOP/What-If | – |

## 8. Struktur repo

```
├── H2_leak_dispersion_detector_placement.ipynb   # notebook utama (sudah berisi output)
├── requirements.txt                              # daftar library untuk menjalankan di luar Colab
├── data/
│   └── parameter_input.csv                       # contoh input: parameter plant & asumsi (sama dengan tabel PLANT)
├── figures/                                      # grafik hasil untuk README
└── README.md
```

## 9. Asumsi dan keterbatasan

- Ventilasi, isi tubing sisi kompresor, dan volume per tabung adalah asumsi. Tinggi plafon diturunkan dari syarat minimum vendor.
- Skenario B2 memakai satu cradle. Jika beberapa cradle terhubung, inventori lebih besar dan hasilnya lebih buruk.
- Model dalam gedung menganggap lapisan tercampur merata, sehingga konsentrasi lokal dekat jet bisa lebih tinggi. Ventilasi mekanis/HVAC tidak dimodelkan.
- Model luar gedung: udara diam, atap storage area tidak dimodelkan, dan laju bocor konstan.
- Detektor dianggap ideal. Waktu respons dan keandalan (PFD) belum dimasukkan, dan bisa dikembangkan lewat LOPA.
- Overpressure adalah nilai maksimum HyRAM+ jika lapisan menyala pada saat terburuk, bukan prediksi pasti. Perilaku deflagrasi H₂ di ruang tertutup jauh lebih kompleks (Molkov, 2012b).
- Work order "kebocoran tahap 2 kompresor" (2025) kemungkinan merujuk ke kebocoran diafragma internal. Skenario B1/B2 dianalisis sebagai kejadian What-If, bukan rekonstruksi kejadian tersebut.

## 10. Referensi

Daftar pustaka ditulis dengan gaya APA edisi ke-7, diurutkan alfabetis.

Center for Chemical Process Safety. (2001). *Layer of protection analysis: Simplified process risk assessment*. American Institute of Chemical Engineers.

Data internal H2 plant. (2026). *Riwayat work order 2021–2026 dan data teknis vendor H2 plant pendingin generator* [Dokumen internal tidak dipublikasikan].

Ehrhart, B. D., Hecht, E. S., & Devin, M. C. (2025). *Hydrogen Plus Other Alternative Fuels Risk Assessment Models (HyRAM+) version 6.0 technical reference manual* (Report No. SAND2025-04942). Sandia National Laboratories.

Ghatauray, T. S., Ingram, J. M., & Holborn, P. G. (2019). A comparison study into low leak rate buoyant gas dispersion in a small fuel cell enclosure using plain and louvre vent passive ventilation schemes. *International Journal of Hydrogen Energy, 44*(17), 8904–8913. https://doi.org/10.1016/j.ijhydene.2018.08.065

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., … Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

Houf, W., & Schefer, R. (2008). Analytical and experimental investigation of small-scale unintended releases of hydrogen. *International Journal of Hydrogen Energy, 33*(4), 1435–1444.

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

International Electrotechnical Commission. (2015). *Explosive atmospheres – Part 29-2: Gas detectors – Selection, installation, use and maintenance of detectors for flammable gases and oxygen* (IEC 60079-29-2:2015).

International Organization for Standardization. (2015). *Basic considerations for the safety of hydrogen systems* (ISO/TR 15916:2015).

Linden, P. F., Lane-Serff, G. F., & Smeed, D. A. (1990). Emptying filling boxes: The fluid mechanics of natural ventilation. *Journal of Fluid Mechanics, 212*, 309–335. https://doi.org/10.1017/S0022112090001987

McKinney, W. (2010). Data structures for statistical computing in Python. In S. van der Walt & J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Merilo, E. G., Groethe, M. A., Colton, J. D., & Chiba, S. (2011). Experimental study of hydrogen release accidents in a vehicle garage. *International Journal of Hydrogen Energy, 36*(3), 2436–2444.

Molkov, V. (2012a). *Fundamentals of hydrogen safety engineering I*. bookboon.com.

Molkov, V. (2012b). *Fundamentals of hydrogen safety engineering II*. bookboon.com.

National Fire Protection Association. (2023). *NFPA 2: Hydrogen technologies code* (2023 ed.).

Sandia National Laboratories. (2025). *HyRAM+: Hydrogen Plus Other Alternative Fuels Risk Assessment Models* (Version 6.1) [Computer software]. https://github.com/sandialabs/hyram. https://doi.org/10.11578/dc.20251106.9

Tchouvelev, A. V., Buttner, W. J., Melideo, D., Baraldi, D., & Angers, B. (2020). Development of risk mitigation guidance for sensor placement inside mechanically ventilated enclosures – Phase 1. *International Journal of Hydrogen Energy*. https://doi.org/10.1016/j.ijhydene.2020.09.108

Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., … SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*(3), 261–272. https://doi.org/10.1038/s41592-019-0686-2

## 11. Pernyataan penggunaan AI

Kode dan README disusun dengan bantuan asisten AI (Claude), lalu telah dibaca, dijalankan, dan diperiksa oleh penulis. Penulis bertanggung jawab atas isi dan interpretasi model.

## 12. Lisensi

HyRAM+ dirilis dengan lisensi **GPL-3.0**. Karena notebook ini memakai HyRAM+ sebagai library, kode di repositori ini juga dibagikan di bawah GPL-3.0.
