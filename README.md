# Simulasi Aliran Fluida pada Pipa Venturi

## 1. Deskripsi Proyek

Repository ini berisi naskah ilmiah dan berkas visual pendukung untuk kajian **hubungan kecepatan dan tekanan fluida pada pipa Venturi berdasarkan persamaan kontinuitas dan Bernoulli**.

Kajian dilakukan melalui pemodelan aliran air tunak pada pipa mendatar yang memiliki bagian penyempitan (*throat*) dan pelebaran (*diffuser*). Model digunakan untuk menganalisis perubahan kecepatan dan tekanan statis, beda tekanan sebagai fungsi debit dan rasio diameter, koefisien discharge, batas kavitasi, serta pengaruh ketelitian sensor tekanan terhadap pengukuran debit.

Naskah membahas penggunaan Python untuk perhitungan numerik dan Gnuplot untuk visualisasi data. Diagram dan grafik pendukung disertakan pada folder `figures/`, sedangkan `main.tex` merupakan berkas utama untuk menghasilkan dokumen PDF melalui LaTeX.

## 2. Identitas Penulis

1. **Saskara Athalla Rasendriya** — NRP 2042261058
2. **M. Diaz Altair** — NRP 2042261098

Program Studi Teknologi Rekayasa Instrumentasi  
Institut Teknologi Sepuluh Nopember  
Surabaya, Indonesia

Email korespondensi: 2042261058@student.its.ac.id

## 3. Struktur Repository

```text
.
├── README.md
├── main.tex
├── main.pdf
└── figures/
    ├── cavitation_limit.png
    ├── convergence_error.png
    ├── discharge_coefficient.png
    ├── dp_vs_beta.png
    ├── dp_vs_flow_beta.png
    ├── flow_measurement_error.png
    ├── measurement_chain.png
    ├── pressure_profile.png
    ├── velocity_profile.png
    └── venturi_diagram.png
```

Keterangan berkas pada folder `figures/`:

- `venturi_diagram.png` — skema geometri pipa Venturi dan titik pengukuran tekanan.
- `velocity_profile.png` — profil kecepatan fluida sepanjang pipa.
- `pressure_profile.png` — profil tekanan statis sepanjang pipa.
- `convergence_error.png` — grafik galat terhadap jumlah sel pada uji konvergensi.
- `discharge_coefficient.png` — hubungan koefisien discharge dengan bilangan Reynolds.
- `dp_vs_flow_beta.png` — hubungan beda tekanan dengan debit untuk beberapa rasio diameter.
- `dp_vs_beta.png` — pengaruh rasio diameter terhadap beda tekanan.
- `cavitation_limit.png` — perubahan tekanan throat dan batas kavitasi.
- `measurement_chain.png` — diagram rantai pengukuran debit menggunakan sensor beda tekanan.
- `flow_measurement_error.png` — pengaruh galat sensor tekanan terhadap galat pengukuran debit.

## 4. Metode dan Asumsi Model

Fluida yang digunakan adalah air pada suhu 20 °C. Pipa dimodelkan sebagai pipa mendatar dengan aliran tunak dan tidak termampatkan. Model menggunakan asumsi berikut:

- Massa jenis air dianggap tetap, yaitu 998,2 kg/m³.
- Diameter pipa masuk adalah 50 mm.
- Rasio diameter throat terhadap diameter masuk dinyatakan dengan \(\beta=d/D_1\).
- Nilai acuan rasio diameter adalah 0,5 dan divariasikan pada rentang 0,3–0,7.
- Pengaruh ketinggian diabaikan karena pipa dianggap horizontal.
- Model ideal menggunakan persamaan kontinuitas dan Bernoulli tanpa rugi energi.
- Model pembanding memperhitungkan rugi aliran melalui koefisien discharge.

Parameter geometri, tekanan, dan debit digunakan sebagai masukan model untuk mengamati perubahan kecepatan serta tekanan pada setiap bagian pipa.

## 5. Persamaan Dasar

Persamaan kontinuitas menyatakan bahwa debit aliran tetap pada setiap penampang:

\[
Q=A_1v_1=A_2v_2,\qquad A=\frac{\pi D^2}{4}.
\]

Untuk aliran tunak pada pipa horizontal, persamaan Bernoulli dituliskan sebagai:

\[
p_1+\frac{1}{2}\rho v_1^2
=
p_2+\frac{1}{2}\rho v_2^2.
\]

Dengan rasio diameter \(\beta=d/D_1\), hubungan beda tekanan dan debit ideal menjadi:

\[
\Delta p
=
\frac{1}{2}\rho(1-\beta^4)v_2^2,
\]

\[
Q=A_2\sqrt{\frac{2\Delta p}{\rho(1-\beta^4)}}.
\]

Persamaan tersebut menunjukkan bahwa penyempitan penampang meningkatkan kecepatan fluida dan menurunkan tekanan statis pada bagian throat.

## 6. Parameter dan Ringkasan Hasil

Parameter acuan yang digunakan dalam simulasi adalah:

| Parameter | Nilai |
|---|---:|
| Fluida | Air pada 20 °C |
| Massa jenis air | 998,2 kg/m³ |
| Tekanan uap air | 2339 Pa |
| Diameter pipa masuk | 0,050 m |
| Diameter throat | 0,025 m |
| Rasio diameter \(\beta\) | 0,5 |
| Debit acuan | 3 L/s |
| Tekanan masuk | 200 kPa |

Pada debit 3 L/s dan rasio diameter \(\beta=0,5\), kecepatan aliran meningkat dari sekitar 1,53 m/s pada bagian masuk menjadi 6,11 m/s pada throat. Beda tekanan ideal yang dihasilkan adalah sekitar 17,48 kPa.

Hasil perhitungan numerik dibandingkan dengan persamaan Bernoulli. Selisih maksimum yang dilaporkan adalah sekitar 0,76 Pa. Uji konvergensi menunjukkan orde ketelitian sekitar 1,99. Model dengan rugi menghasilkan koefisien discharge sekitar 0,98–0,99 pada aliran yang cukup deras.

## 7. Analisis Eksperimen Numerik

Eksperimen numerik pada naskah meliputi beberapa variasi berikut:

- **Variasi debit:** mengamati perubahan beda tekanan ketika debit aliran berubah.
- **Variasi rasio diameter:** mengamati pengaruh penyempitan throat terhadap kecepatan dan beda tekanan.
- **Batas kavitasi:** membandingkan tekanan pada throat dengan tekanan uap air.
- **Koefisien discharge:** membandingkan nilai model dengan data pembanding dari pustaka.
- **Ketelitian pengukuran:** memperkirakan pengaruh akurasi sensor beda tekanan terhadap galat pengukuran debit.

Hasil analisis menunjukkan bahwa beda tekanan meningkat seiring kenaikan debit dan menjadi lebih besar ketika rasio diameter diperkecil. Pada debit rendah, beda tekanan yang terukur semakin kecil sehingga galat relatif pengukuran debit cenderung meningkat.

## 8. Kaitan dengan Instrumentasi

Pengukuran debit menggunakan pipa Venturi dilakukan melalui rantai pengukuran berikut:

1. Aliran melewati bagian masuk dan throat pipa Venturi.
2. Perbedaan tekanan antara kedua titik diukur menggunakan sensor beda tekanan (*differential pressure transmitter*).
3. Sinyal keluaran sensor dibaca melalui pengubah analog-ke-digital (ADC).
4. Komputer atau sistem akuisisi data mengolah nilai beda tekanan untuk menghitung debit.

Pada kasus acuan, galat pengukuran debit diperkirakan sekitar 0,36% pada debit 3 L/s dan meningkat menjadi sekitar 12,9% pada debit 0,5 L/s untuk akurasi sensor ±0,25%.

## 9. Kompilasi Naskah LaTeX

Berkas utama naskah adalah `main.tex`, sedangkan hasil kompilasi tersedia pada `main.pdf`. Untuk membuka proyek pada Overleaf:

1. Masuk ke Overleaf.
2. Pilih **New Project → Upload Project**.
3. Unggah ZIP repository.
4. Pastikan `main.tex` dipilih sebagai dokumen utama.
5. Pilih compiler **pdfLaTeX**.
6. Klik **Recompile**.

Untuk kompilasi secara lokal, gunakan distribusi LaTeX yang telah dilengkapi paket-paket yang diperlukan, kemudian jalankan:

```bash
pdflatex main.tex
pdflatex main.tex
```

Folder `figures/` harus tetap berada pada direktori yang sama dengan `main.tex` agar seluruh diagram dan grafik dapat ditemukan saat kompilasi.

## 10. Referensi

Naskah menggunakan lima referensi yang mencakup dasar mekanika fluida, standar pengukuran debit menggunakan pipa Venturi, koefisien discharge pada flow meter, serta kajian kavitasi. Rincian bibliografi dan sitasi dapat dilihat pada bagian daftar pustaka di `main.tex`.

## 11. Batasan dan Tujuan Repository

Model yang digunakan merupakan model satu dimensi dengan sejumlah asumsi penyederhanaan. Pengaruh lapisan batas, turbulensi terperinci, dan distribusi kecepatan tiga dimensi tidak dimodelkan secara penuh. Parameter rugi aliran dan sensor digunakan sebagai pendekatan untuk analisis numerik.

Repository ini disusun untuk mendokumentasikan naskah, model fisika, parameter simulasi, dan visualisasi hasil dalam satu tempat agar proses peninjauan serta kompilasi laporan dapat dilakukan secara terstruktur.
