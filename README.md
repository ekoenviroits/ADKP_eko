# Model Dispersi Kebocoran Hidrogen & Penempatan Detektor Gas di Green Hydrogen Plant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/ghp-h2-leak-detection/blob/main/H2_leak_dispersion_detector_placement.ipynb)

> Tugas pengganti UAS: pemodelan keselamatan proses.
> Ganti `USERNAME` pada tautan di atas dengan username GitHub Anda.

## Ringkasan

Repositori ini memodelkan **kebocoran gas hidrogen bertekanan dari tangki penyimpanan H₂ (350 bar) di Green Hydrogen Plant (GHP)**. Hasilnya dipakai untuk menjawab tiga pertanyaan:

1. Seberapa jauh zona mudah terbakar (≥ 4 %vol, LFL) terbentuk saat terjadi kebocoran?
2. Bagaimana sebaran jarak tersebut bila ukuran lubang, tekanan, dan arah kebocoran tidak pasti?
3. Di mana detektor gas sebaiknya dipasang, dan berapa persen kebocoran yang benar-benar akan terdeteksi?

Model ini dirancang untuk melengkapi **HAZOP / What-If Analysis**. Kolom *konsekuensi* dan *safeguard (gas detector)* di worksheet yang biasanya diisi berdasarkan penilaian tim kini diberi dasar kuantitatif.

## Metode

| Langkah | Isi | Sumber |
|---|---|---|
| 1. Model jet/plume H₂ | Model integral jet/plume buoyant (choked flow + notional nozzle + persamaan konservasi sepanjang jet) | **HyRAM+ v6.1**, Sandia National Laboratories, dipakai sebagai library |
| 2. Kasus GHP | Tangki 350 bar, 30 °C (iklim tropis), titik bocor 1,5 m di atas tanah, lubang 3 mm | Asumsi tugas ini |
| 3. Sensitivitas | Diameter lubang 0,5–10 mm × tekanan 30/100/350/500 bar (electrolyzer → tangki tekanan tinggi) | Tugas ini |
| 4. Konsentrasi di titik detektor (3D) | Fungsi baru yang merotasi koordinat detektor ke bidang jet, lalu memakai profil Gaussian HyRAM+. Divalidasi identik dengan `Jet._radial_profile` | **Kontribusi tugas ini** |
| 5. Monte Carlo (1000 sampel) | *d* log-uniform 0,2–6,2 mm; *P* segitiga (250, 350, 375) bar; elevasi −30°…90°; azimut 0–360° | **Kontribusi tugas ini** |
| 6. Penempatan detektor | 164 kandidat lokasi; alarm 10 % LFL (0,4 %vol); pemilihan kombinasi detektor dengan algoritma *greedy* | **Kontribusi tugas ini** |

### Modifikasi terhadap kode asli HyRAM+
- Batas integrasi jet `Ymin` diturunkan dari 7×10⁻⁴ (default, ≈ 1 %vol) ke 1×10⁻⁴ (≈ 0,14 %vol). Dengan nilai default, konsentrasi di ambang alarm detektor (0,4 %vol) terpotong.
- Model HyRAM+ hanya menghasilkan medan konsentrasi 2D pada bidang jet. Tugas ini menambahkan perhitungan konsentrasi di titik 3D sembarang, sehingga arah kebocoran dan posisi detektor bisa divariasikan.
- Kode HyRAM+ sendiri tidak diubah. Semua tambahan berada di dalam notebook.

## Hasil utama

| Hasil | Nilai |
|---|---|
| Kasus dasar (3 mm, 350 bar, horizontal): laju bocor | 146 g/s |
| Kasus dasar: jarak ke LFL 4 % / 1 % / 0,4 % | 12,9 m / 49,8 m / 96,2 m |
| Monte Carlo: jarak LFL median / P90 / P95 | 4,5 m / 18,0 m / 21,4 m |
| Lokasi detektor tunggal terbaik | tepat di atas sumber, tinggi 2 m → P(deteksi) ≈ 10 % |
| Cakupan 4 / 10 detektor terpilih | ≈ 18 % / ≈ 26 % kebocoran signifikan |

![Kontur kasus dasar](figures/kontur_kasus_dasar.png)
![Sebaran jarak LFL](figures/monte_carlo_jarak_LFL.png)
![Penempatan detektor](figures/penempatan_detektor.png)

### Interpretasi
- **Ukuran lubang adalah faktor paling dominan.** Jarak LFL hampir sebanding lurus dengan diameter lubang. Karena itu zona bahaya sebaiknya ditetapkan dari nilai P90/P95 Monte Carlo, bukan dari satu kasus.
- **Plume H₂ naik (buoyant).** Detektor di atas sumber jauh lebih efektif daripada detektor rendah (0,5 m), yang hampir tidak pernah mendeteksi.
- **Cakupan detektor titik di area terbuka rendah.** Jet H₂ bertekanan tinggi itu sempit dan bermomentum besar. Semburan mendatar atau ke bawah lewat di antara detektor, sehingga yang terdeteksi didominasi semburan ke atas.
- **Implikasi untuk HAZOP/What-If:** "gas detector" tidak bisa begitu saja diklaim sebagai safeguard efektif untuk skenario kebocoran jet di area terbuka. Rekomendasi: kanopi/hood pengumpul gas di atas titik bocor potensial, detektor ultrasonik, atau detektor open-path.

## Cara menjalankan

**Google Colab (disarankan)**
1. Klik tombol *Open in Colab* di atas, atau di Colab pilih *File → Open notebook → GitHub* lalu tempel URL repositori ini.
2. Jalankan sel instalasi (`pip install "hyram==6.1" "scipy<1.15"`).
3. Jika Colab meminta restart, pilih *Runtime → Restart session*, lalu jalankan semua sel mulai Bagian 2.
4. Waktu jalan total sekitar 2–3 menit (Monte Carlo 1000 sampel ≈ 0,1 s per sampel).

**Lokal**
```bash
pip install -r requirements.txt
jupyter notebook H2_leak_dispersion_detector_placement.ipynb
```

> ⚠️ HyRAM+ 6.1 menghasilkan error `dopri5._solout() takes 3 positional arguments but 7 were given` dengan SciPy ≥ 1.15, sehingga versi SciPy harus < 1.15.

**Mengganti skenario:** ubah dictionary `SKENARIO` di Bagian 2 (tekanan, suhu, tinggi titik bocor, diameter lubang) dan distribusi Monte Carlo di Bagian 6 sesuai worksheet HAZOP/What-If.

## Struktur repositori

```
├── H2_leak_dispersion_detector_placement.ipynb   # notebook utama (sudah berisi output)
├── requirements.txt
├── figures/                                      # grafik hasil untuk README
└── README.md
```

## Keterbatasan

- Udara diam (tanpa angin). Angin akan membelokkan plume dan mengubah lokasi detektor optimal.
- Ruang terbuka tanpa halangan. Akumulasi di bawah atap/kanopi atau di dalam enclosure tidak dimodelkan.
- Kebocoran tunak. Penurunan tekanan tangki selama kebocoran diabaikan (konservatif).
- Semburan yang langsung menghantam tanah tidak dimodelkan.
- Detektor dianggap ideal. Waktu respons dan keandalan (PFD) belum dimasukkan, dan bisa dikembangkan lewat LOPA.
- Distribusi Monte Carlo adalah asumsi. Sebaiknya diganti dengan data frekuensi kebocoran komponen.

## Penggunaan alat bantu AI

Kode dan README disusun dengan bantuan asisten AI (Claude), lalu telah dibaca, dijalankan, dan diperiksa oleh penulis. Penulis bertanggung jawab atas isi dan interpretasi model.

## Referensi

1. Ehrhart, B. D., Hecht, E. S., & Devin, M. C. (2025). *Hydrogen Plus Other Alternative Fuels Risk Assessment Models (HyRAM+) Version 6.0 Technical Reference Manual* (SAND2025-04942). Sandia National Laboratories.
2. Sandia National Laboratories (2025). *HyRAM+ v6.1* [Computer software]. https://github.com/sandialabs/hyram. doi:10.11578/dc.20251106.9
3. CCPS (2001). *Layer of Protection Analysis: Simplified Process Risk Assessment*. AIChE.

## Lisensi

HyRAM+ dirilis dengan lisensi **GPL-3.0**. Karena notebook ini memakai HyRAM+ sebagai library, kode di repositori ini juga dibagikan di bawah GPL-3.0.
