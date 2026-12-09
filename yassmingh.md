# Skrip Video Presentasi: Estimasi Denyut Jantung dari Sinyal PPG (8 Orang)

- **Mata Kuliah:** Sinyal dan Sistem
- **Program Studi:** Mekatronika dan Kecerdasan Buatan — Universitas Pendidikan Indonesia
- **Total Slide:** 17 Halaman (+ Screen Recording Demo Program sesuai Section 25 Panduan)
- **Estimasi Durasi Total:** ± 10–12 menit (± 30–45 detik per slide)

---

## Pembagian Pembicara (8 Anggota Kelompok)

| Pembicara | Nama Anggota | Bagian Slide | Pokok Bahasan | Demo Program (Screen Recording) | Estimasi |
| :---: | :--- | :---: | :--- | :--- | :---: |
| **Pembicara 1** | **Burhan Abdur Rahman** | Slide 1–3 | Pembukaan, Daftar Isi, Latar Belakang, Permasalahan & Tujuan | — (Tampilan Slide 1–3) | ~1:25 |
| **Pembicara 2** | **Muhammad Riyu Saputra** | Slide 4–5 | Dataset, Pipeline & Sinyal Raw PPG (Tahap 1–2) | `tahap01_load_dataset.m` & `tahap02_visualisasi_raw.m` (atau `analisis_ppg.py`) | ~1:15 |
| **Pembicara 3** | **Yasmin Tia Nizarini** | Slide 6–7 | Segmen 0–10 Detik & Preprocessing (Tahap 3–4) | `tahap03_segmen_0_10s.m` & `tahap04_preprocessing.m` | ~1:05 |
| **Pembicara 4** | **Farraz Firdaus** | Slide 8–9 | Desain Filter & Raw vs Filtered (Tahap 5 & 11) | Potongan kode `butter` + `zp2sos` + `filtfilt` (`tahap05`) | ~1:15 |
| **Pembicara 5** | **Ariel Dwika** | Slide 10–11 | Evaluasi Filtering & Peak Detection (Tahap 12, 13–14 & 22) | Output tabel SNR (`tahap05`) & `tahap06_peak_detection_bpm.m` | ~1:20 |
| **Pembicara 6** | **Iqbal Imanudin** | Slide 12–13 | Estimasi Heart Rate & Analisis FFT (Tahap 15–19) | Grafik BPM (`tahap06`) & `tahap07_fft_dan_perbandingan.m` | ~1:15 |
| **Pembicara 7** | **Mehtar Raditya** | Slide 14–15 | Perbandingan Dua Metode & Motion Artifact (Tahap 20–21) | Output komparasi BPM (`tahap07`) & `tahap08_motion_artifact_dan_fitur.m` | ~1:15 |
| **Pembicara 8** | **Rafli Maulana** | Slide 16–17 | Kesimpulan & Penutup | Ringkasan eksekusi penuh `main_analisis_ppg.m` / `analisis_ppg.py` | ~0:55 |

> **Catatan:** Urutan nama di atas bisa ditukar bebas antar pembicara 1–8 sesuai kesepakatan kelompok—tinggal sesuaikan nama pada kalimat transisi estafet di akhir tiap bagian.

---

## PEMBICARA 1 — Burhan Abdur Rahman (Slide 1–3)

### Slide 1 — Judul
*(Estimasi: 25 detik | Visual: Slide 1)*

"Assalamu'alaikum warahmatullahi wabarakatuh, selamat pagi/siang/sore semuanya. Yang terhormat Bapak/Ibu dosen pengampu mata kuliah Sinyal dan Sistem, serta rekan-rekan sekalian.

Pada kesempatan kali ini, kami dari kelompok yang beranggotakan **Burhan Abdur Rahman**, **Muhammad Riyu Saputra**, **Yasmin Tia Nizarini**, **Farraz Firdaus**, **Ariel Dwika**, **Iqbal Imanudin**, **Mehtar Raditya**, dan **Rafli Maulana** akan mempresentasikan proyek Sinyal dan Sistem kami yang berjudul **Estimasi Denyut Jantung dari Sinyal PPG**."

### Slide 2 — Daftar Isi
*(Estimasi: 20 detik | Visual: Slide 2)*

"Presentasi hari ini akan kami bagi menjadi delapan pokok bahasan utama: dimulai dari pengenalan dataset dan tampilan sinyal raw, dilanjutkan ke tahap *preprocessing* dan desain *filtering*, kemudian deteksi puncak untuk estimasi BPM, analisis domain frekuensi menggunakan FFT, hingga evaluasi *motion artifact* dan kesimpulan."

### Slide 3 — Latar Belakang, Permasalahan & Tujuan
*(Estimasi: 40 detik | Visual: Slide 3)*

"Pertama, apa itu PPG? **Photoplethysmography** adalah metode optik untuk mengukur denyut jantung—caranya dengan menyinari kulit menggunakan LED, lalu fotodetektor menangkap perubahan intensitas cahaya akibat aliran darah di pembuluh kapiler. Teknologi ini sangat dekat dengan keseharian kita, misalnya di *smartwatch* dan *pulse oximeter*.

Namun, permasalahannya adalah sinyal mentah yang direkam sensor tidak pernah benar-benar bersih. Di dalamnya bercampur *DC offset*, *baseline drift*, *noise* frekuensi tinggi, serta *motion artifact* akibat gerakan—yang pada data kami muncul di rentang detik ke-25 sampai 30. Karena itu, sinyal mentah tidak bisa langsung dihitung denyutnya.

Tujuan proyek ini ada tiga: mengolah sinyal dari mentah hingga menghasilkan estimasi BPM, membandingkan metode *peak detection* di domain waktu dengan FFT di domain frekuensi, serta menginterpretasikan hasilnya dengan konsep Sinyal dan Sistem.

Selanjutnya, mengenai dataset, pipeline, dan sinyal raw PPG akan dijelaskan oleh rekan saya, **Muhammad Riyu Saputra**."

---

## PEMBICARA 2 — Muhammad Riyu Saputra (Slide 4–5)

### Slide 4 — Dataset & Pipeline (Tahap 1)
*(Estimasi: 35 detik | Visual: Slide 4 + sisipkan screen recording singkat Load CSV di Python/MATLAB)*

"Terima kasih Burhan. Masuk ke tahap pertama, yaitu dataset dan *pipeline* pengolahan sinyal. Dataset yang kami gunakan adalah `raw_ppg_signal_60s_100Hz.csv` dengan tiga kolom: `sample`, `time_s`, dan `ppg_raw`.

Seperti yang terlihat saat data dibaca oleh program, data ini berisi **6.000 sampel** dengan jarak antar sampel $T_s = 0{,}01\text{ detik}$, sehingga frekuensi samplingnya $f_s = 1 / 0{,}01 = \mathbf{100\text{ Hz}}$—dengan frekuensi Nyquist `50 Hz` yang sangat aman dari *aliasing*—dan total durasi rekaman $6000 / 100 = \mathbf{60\text{ detik}}$.

Di bagian bawah dapat dilihat delapan tahapan *pipeline* kami: mulai dari *load data*, visualisasi raw, *pre-processing*, *filtering*, *peak detection*, estimasi BPM, analisis FFT, hingga evaluasi dan interpretasi."

### Slide 5 — Sinyal Raw PPG (Tahap 1–2)
*(Estimasi: 40 detik | Visual: Slide 5 + grafik Raw PPG dari program)*

"Ini adalah visualisasi sinyal raw PPG selama 60 detik penuh. Dari tabel statistik, nilai minimumnya **0,0701**, maksimumnya **2,0422**, rata-ratanya **1,0057**, dan standar deviasinya **0,4207** a.u.

Ada beberapa temuan penting dari sinyal mentah ini:
- Pertama, terlihat pola periodik sekitar **1,2 denyut per detik** dengan bentuk gelombang pulsatil berulang.
- Kedua, nilai rata-ratanya mendekati 1, yang menandakan adanya **DC offset**—sinyal tidak berpusat di nol.
- Ketiga, terlihat gerigi *noise* frekuensi tinggi dan sedikit *baseline drift*, sehingga garis dasarnya belum stabil dan amplitudo tiap denyut tidak seragam.
- Keempat, nilai minimum dan maksimum ekstrem ternyata jatuh tepat di zona *motion artifact* pada detik ke-25 sampai 30.

Selanjutnya, analisis segmen 0 sampai 10 detik dan tahap *preprocessing* akan dijelaskan oleh rekan saya, **Yasmin Tia Nizarini**."

---

## PEMBICARA 3 — Yasmin Tia Nizarini (Slide 6–7)

### Slide 6 — Segmen 0–10 Detik (Tahap 3)
*(Estimasi: 30 detik | Visual: Slide 6 + demo grafik segmen 0–10 s)*

"Terima kasih Riyu. Agar tiap denyut terlihat lebih jelas, kami memperbesar segmen 10 detik pertama, yaitu detik ke-0 sampai 10.

Di segmen ini terlihat **13 puncak denyut** yang polanya teratur atau *quasi-periodik*, dengan rata-rata jarak antar puncak **0,812 detik**. Jika kita hitung kasar secara manual, $60 / 0{,}812$ menghasilkan sekitar **73,9 BPM**. Tinggi puncaknya relatif seragam di kisaran 1,75 sampai 1,90 a.u., tetapi gerigi *noise* masih tampak jelas di sekitar puncak maupun lembahnya."

### Slide 7 — Preprocessing (Tahap 4)
*(Estimasi: 35 detik | Visual: Slide 7 + demo Before vs After Preprocessing)*

"Sebelum masuk ke tahap *filtering*, kami melakukan *preprocessing* yang terdiri dari dua langkah:

Pertama, **DC removal**, yaitu mengurangi setiap sampel dengan nilai rata-ratanya sebesar **1,0057**, sehingga sinyal bergeser dan berpusat tepat di nol.

Kedua, **linear detrending**, untuk menghilangkan kemiringan garis lurus pada sinyal—meskipun pada data ini kemiringannya kecil, hanya turun sekitar 0,05 sepanjang 60 detik. Langkah ini mencegah transien besar saat masuk ke filter IIR dan membersihkan lonjakan DC pada FFT.

Perlu dicatat, *preprocessing* ini belum menghilangkan *noise* frekuensi tinggi, *drift* yang bergelombang, maupun *motion artifact*. Untuk itu, kita memerlukan *filtering* yang akan dijelaskan oleh **Farraz Firdaus**."

---

## PEMBICARA 4 — Farraz Firdaus (Slide 8–9)

### Slide 8 — Desain Filter (Tahap 5)
*(Estimasi: 40 detik | Visual: Slide 8 + tampilkan potongan kode desain filter `butter` + `zp2sos` + `filtfilt`)*

"Terima kasih Yasmin. Untuk tahap *filtering*, kami merancang filter **Butterworth band-pass** orde 4 dengan metode **zero-phase (`filtfilt`)**.

Kenapa spesifikasi ini yang dipilih?
- **Butterworth** memiliki *passband* yang datar (*maximally flat*), sehingga bentuk gelombang pulsa PPG tidak terdistorsi.
- **Cutoff 0,7 sampai 3 Hz** dipilih karena setara dengan **42 hingga 180 BPM**, yaitu rentang denyut jantung manusia yang wajar. Pada grafik respons frekuensi, titik cutoff adalah batas saat amplitudo teredam `-3 dB` atau sekitar `70,7%`. Komponen di bawah 0,7 Hz dianggap *baseline drift*, dan di atas 3 Hz dianggap *noise*.
- **Orde 4** per arah—atau efektif orde 8 saat dijalankan maju-mundur dengan `filtfilt`—memberikan transisi yang tajam namun tetap stabil.
- Metode **`filtfilt`** menghasilkan respons *zero-phase*, artinya posisi waktu setiap puncak tidak bergeser sama sekali."

### Slide 9 — Raw vs Filtered (Tahap 5 & 11)
*(Estimasi: 35 detik | Visual: Slide 9 + demo Grafik A, B, C)*

"Di slide ini kita bisa melihat langsung perbandingan sinyal sebelum dan sesudah *filtering*, baik sepanjang 60 detik maupun pada detail 0 sampai 12 detik.

Perbedaannya sangat jelas: gerigi *noise* frekuensi tinggi di atas 3 Hz berhasil diredam sehingga kurva jauh lebih mulus; *baseline drift* lambat di bawah 0,7 Hz hilang sehingga sinyal stabil di sekitar nol; puncak pulsa menjadi jauh lebih tegas dan seragam; dan berkat *zero-phase filtering*, posisi waktu puncaknya tidak bergeser dari sinyal asli.

Selanjutnya, bukti evaluasi kuantitatif *filtering* dan proses *peak detection* akan dijelaskan oleh **Ariel Dwika**."

---

## PEMBICARA 5 — Ariel Dwika (Slide 10–11)

### Slide 10 — Evaluasi Filtering (Tahap 12 & 22)
*(Estimasi: 45 detik | Visual: Slide 10 + tampilkan output statistik & SNR di terminal)*

"Terima kasih Farraz. Secara kuantitatif, efektivitas filter dapat kita lihat pada tabel evaluasi 6 fitur sinyal ini.

Nilai *mean* turun dari 1,0057 menjadi **0,0020**, membuktikan DC offset sudah hilang. Standar deviasi turun 2,9%, *peak-to-peak* menyusut 27,2%, serta nilai maksimum dan minimum menjadi lebih simetris di sekitar nol dengan lonjakan ekstrem yang ikut teredam.

Tiga metrik kunci yang paling menonjol di sini:
- **RMS turun 62,5%** (dari 1,0901 menjadi 0,4086), karena energi DC dan komponen di luar pita frekuensi sudah dibuang.
- **SNR meningkat sebesar +11,52 dB**, dari 12,62 dB menjadi 24,14 dB.
- Konsentrasi energi di pita 0,7–3 Hz naik dari 94,81% menjadi **99,62%**. Ini menunjukkan filter bekerja sangat selektif."

### Slide 11 — Peak Detection (Tahap 13–14)
*(Estimasi: 35 detik | Visual: Slide 11 + demo grafik Peak Detection)*

"Setelah sinyal bersih, kami melakukan deteksi puncak sistolik (*peak detection*) di domain waktu menggunakan pencarian *local maxima* dengan tiga batasan parameter:
- Jarak minimum antar puncak **0,45 detik** (45 sampel) untuk mencegah deteksi ganda dalam satu detak,
- Ambang tinggi minimum sebesar $\mu + 0{,}15\sigma = 0{,}063$, dan
- Prominensi minimum sebesar $0{,}35\sigma$.

Hasilnya sangat akurat: terdeteksi tepat **73 puncak** dalam 60 detik, dengan **0 false peak** dan **0 missed peak**. Tanpa *filtering*, *noise* pada sinyal raw akan memicu banyak puncak palsu.

Selanjutnya, estimasi *heart rate* dan analisis domain frekuensi FFT akan dijelaskan oleh **Iqbal Imanudin**."

---

## PEMBICARA 6 — Iqbal Imanudin (Slide 12–13)

### Slide 12 — Estimasi Heart Rate (Tahap 15–17)
*(Estimasi: 35 detik | Visual: Slide 12 + demo grafik Time vs Estimated BPM)*

"Terima kasih Ariel. Dari 73 puncak tersebut, kita mendapatkan dua ukuran *heart rate*:
- **BPM global** sebesar **73,00 BPM**, dihitung dari 73 puncak dibagi 60 detik dikali 60.
- **BPM rata-rata sesaat** sebesar **72,39 BPM**, dihitung dari $60 / \Delta t$ tiap pasangan puncak yang berurutan.

Sepanjang 60 detik, BPM sesaat berada pada rentang **67,4 hingga 79,0 BPM** dengan standar deviasi **± 2,36 BPM**. Secara umum sangat stabil di kisaran 70–75 BPM; hanya ada sedikit fluktuasi zig-zag di detik 25–30 akibat *artifact*, serta sedikit lonjakan di ujung rekaman karena efek tepi filter."

### Slide 13 — Analisis Domain Frekuensi (Tahap 18–19)
*(Estimasi: 40 detik | Visual: Slide 13 + demo grafik Spektrum FFT 0–5 Hz)*

"Selanjutnya kita berpindah ke domain frekuensi menggunakan **Fast Fourier Transform (FFT)** pada rentang 0 sampai 5 Hz.

Dari spektrum frekuensi, terlihat jelas satu puncak dominan pada **1,2167 Hz**. Karena `1 Hz` setara `60 denyut per menit`, jika kita kalikan 60, hasilnya tepat **73,00 BPM**.

Hasil ini sangat konsisten dengan domain waktu: rata-rata jarak antar puncak $\Delta t \approx 0{,}83\text{ detik}$ berkorespondensi dengan $f \approx 1 / 0{,}83 \approx 1{,}21\text{ Hz}$. Menariknya, terlihat juga puncak kecil di sekitar **2,4 Hz**—itu adalah **harmonik ke-2**, yang wajar muncul karena bentuk gelombang PPG bukan gelombang sinus murni.

Selanjutnya, perbandingan dua metode estimasi BPM dan analisis *motion artifact* akan disampaikan oleh **Mehtar Raditya**."

---

## PEMBICARA 7 — Mehtar Raditya (Slide 14–15)

### Slide 14 — Perbandingan Dua Metode (Tahap 20)
*(Estimasi: 40 detik | Visual: Slide 14 + tampilkan tabel komparasi output program)*

"Terima kasih Iqbal. Jika kita bandingkan kedua metode: *peak detection* global dan FFT sama-sama menghasilkan **73,00 BPM** dengan selisih **0%**. Sedangkan rata-rata *peak-to-peak* sesaat menghasilkan **72,39 BPM**, hanya berselisih **0,61 BPM** atau **0,84%** terhadap FFT.

Kenapa bisa ada sedikit perbedaan? Ada tiga penyebab utama:
1. **Resolusi frekuensi FFT:** Dengan durasi 60 detik, $\Delta f = 1/60\text{ Hz}$ yang setara 1 BPM per *bin*, sehingga FFT hanya bisa memilih kelipatan bulat 1 BPM.
2. **Variasi detak jantung:** Detak jantung secara alami bervariasi antara 67–79 BPM, sehingga puncak spektrum tidak selalu persis sama dengan rata-rata interval waktu.
3. **Efek tepi jendela:** Posisi awal dan akhir rekaman memengaruhi jumlah puncak utuh yang ikut terhitung."

### Slide 15 — Analisis Motion Artifact (Tahap 21)
*(Estimasi: 35 detik | Visual: Slide 15 + demo grafik Motion Artifact 23–32 s)*

"Terakhir, kami mengevaluasi secara khusus segmen *motion artifact* di detik ke-25 sampai 30.

Pada sinyal raw bersih di detik 0–10, nilai *peak-to-peak*-nya **1,44 a.u.**, sedangkan di zona *artifact* bentuk gelombang rusak dan melonjak ke **1,97 a.u.** (+37%). Setelah melewati filter, *peak-to-peak* di zona *artifact* berhasil ditekan kembali ke **1,42 a.u.**—hampir sama dengan segmen bersih.

Meski begitu, *artifact* tidak hilang 100% karena sebagian komponen frekuensinya tumpang tindih dengan pita denyut jantung (0,7–3 Hz). Akibatnya, 6 puncak di zona ini tetap terdeteksi tanpa *false peak*, namun memunculkan sedikit pola zig-zag di kisaran 69–73 BPM.

Selanjutnya, kesimpulan dan penutup akan disampaikan oleh rekan saya, **Rafli Maulana**."

---

## PEMBICARA 8 — Rafli Maulana (Slide 16–17)

### Slide 16 — Kesimpulan
*(Estimasi: 35 detik | Visual: Slide 16 + opsional cuplikan singkat eksekusi penuh `analisis_ppg.py` / `main_analisis_ppg.m`)*

"Terima kasih Mehtar. Sebagai penutup, ada empat kesimpulan utama dari proyek ini:
1. **Pipeline lengkap** berhasil mengolah 6.000 sampel sinyal PPG (100 Hz, 60 detik) dari mentah hingga estimasi BPM dan spektrum FFT.
2. **Filter sangat efektif:** kombinasi *DC removal*, *detrending*, dan Butterworth *band-pass* 0,7–3 Hz menstabilkan *baseline* di nol dan menaikkan SNR sebesar **+11,52 dB**.
3. **Estimasi BPM konsisten:** *peak detection* menghasilkan 73,00 BPM (rata-rata sesaat 72,39 BPM), sejalan dengan FFT di 1,2167 Hz atau 73,00 BPM.
4. **Batasan filter linier:** *motion artifact* pada detik 25–30 berhasil diredam secara signifikan, tetapi tidak bisa hilang total karena tumpang tindih frekuensi dengan sinyal denyut jantung."

### Slide 17 — Terima Kasih
*(Estimasi: 15 detik | Visual: Slide 17)*

"Sekian presentasi dari kelompok kami mengenai estimasi denyut jantung menggunakan sinyal PPG. Terima kasih atas perhatian Bapak/Ibu dosen dan rekan-rekan sekalian. Selanjutnya, kami membuka sesi tanya jawab. Wassalamu'alaikum warahmatullahi wabarakatuh."

---

## Bonus: Antisipasi Pertanyaan Sesi Tanya Jawab (Q&A)

| Pertanyaan yang Sering Muncul | Jawaban Singkat |
| :--- | :--- |
| **Kenapa pakai `filtfilt` bukan `lfilter` biasa?** | Karena `lfilter` bersifat kausal dan menimbulkan *phase shift* (pergeseran waktu puncak). `filtfilt` memfilter maju-mundur sehingga menghasilkan *zero-phase* (posisi waktu puncak akurat) dan respons magnitudo lebih tajam (efektif orde 8). |
| **Kenapa batas filter 0,7–3 Hz?** | $0{,}7\text{ Hz} \times 60 = 42\text{ BPM}$ dan $3\text{ Hz} \times 60 = 180\text{ BPM}$, mencakup rentang denyut jantung manusia normal hingga saat aktivitas, sekaligus membuang *baseline drift* (< 0,7 Hz) dan *noise* frekuensi tinggi (> 3 Hz). |
| **Kenapa muncul puncak kecil di ~2,4 Hz pada FFT?** | Itu adalah **harmonik ke-2** ($2 \times 1{,}2167 \approx 2{,}43\text{ Hz}$). Gelombang PPG bersifat periodik tetapi bukan sinus murni (punya puncak tajam dan *dicrotic notch*), sehingga deret Fourier-nya otomatis memiliki komponen harmonik. |
| **Kenapa *motion artifact* tidak bisa hilang 100% dengan *band-pass filter*?** | Karena spektrum frekuensi gerakan tangan/tubuh sebagian berada di dalam rentang 0,7–3 Hz (tumpang tindih dengan denyut jantung). Untuk menghilangkannya lebih lanjut dibutuhkan metode adaptif, misalnya *adaptive filtering* dengan sensor akselerometer sebagai referensi. |

> **Tip:** Untuk daftar lengkap **16 Pertanyaan Wajib Presentasi** dari Panduan, lihat bagian Lampiran pada laporan Word atau bagian paling bawah [`README.md`](../../README.md).

