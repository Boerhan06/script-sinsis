# Skrip Presentasi: Estimasi Denyut Jantung dari Sinyal PPG

**Mata Kuliah:** Sinyal dan Sistem  
**Program Studi:** Mekatronika dan Kecerdasan Buatan — Universitas Pendidikan Indonesia  
**Total Slide:** 17 Halaman  
**Estimasi Durasi:** ± 10–12 menit (± 30–45 detik per slide)

> [!TIP]
> **Saran Pembagian Pembicara (Opsional untuk 8 Anggota):**
> - **Pembicara 1:** Slide 1–3 (Pembukaan, Daftar Isi, Latar Belakang)
> - **Pembicara 2:** Slide 4–5 (Dataset, Pipeline, Sinyal Raw)
> - **Pembicara 3:** Slide 6–7 (Segmen 0–10 Detik, Preprocessing)
> - **Pembicara 4:** Slide 8–9 (Desain Filter, Raw vs Filtered)
> - **Pembicara 5:** Slide 10–11 (Evaluasi Filtering, Peak Detection)
> - **Pembicara 6:** Slide 12–13 (Estimasi Heart Rate, Analisis FFT)
> - **Pembicara 7:** Slide 14–15 (Perbandingan Metode, Motion Artifact)
> - **Pembicara 8:** Slide 16–17 (Kesimpulan & Penutup)

---

## Slide 1 — Judul
*(Estimasi: 25 detik)*

"Assalamu'alaikum warahmatullahi wabarakatuh, selamat pagi/siang/sore semuanya. Yang terhormat Bapak/Ibu dosen pengampu mata kuliah Sinyal dan Sistem, serta rekan-rekan sekalian.

Pada kesempatan kali ini, kami dari kelompok yang beranggotakan Burhan Abdur Rahman, Muhammad Riyu Saputra, Yasmin Tia Nizarini, Farraz Firdaus, Ariel Dwika, Iqbal Imanudin, Mehtar Raditya, dan Rafli Maulana akan mempresentasikan proyek Sinyal dan Sistem kami yang berjudul **Estimasi Denyut Jantung dari Sinyal PPG**."

---

## Slide 2 — Daftar Isi
*(Estimasi: 20 detik)*

"Presentasi hari ini akan kami bagi menjadi delapan pokok bahasan utama: dimulai dari pengenalan dataset dan tampilan sinyal raw, dilanjutkan ke tahap preprocessing dan desain filtering, kemudian deteksi puncak untuk estimasi BPM, analisis domain frekuensi menggunakan FFT, hingga evaluasi motion artifact dan kesimpulan."

---

## Slide 3 — Latar Belakang, Permasalahan & Tujuan
*(Estimasi: 40 detik)*

"Pertama, apa itu PPG? **Photoplethysmography** adalah metode optik untuk mengukur denyut jantung—caranya dengan menyinari kulit menggunakan LED, lalu fotodetektor menangkap perubahan intensitas cahaya akibat aliran darah di pembuluh kapiler. Teknologi ini sangat dekat dengan keseharian kita, misalnya di *smartwatch* dan *pulse oximeter*.

Namun, permasalahannya adalah sinyal mentah yang direkam sensor tidak pernah benar-benar bersih. Di dalamnya bercampur *DC offset*, *baseline drift*, *noise* frekuensi tinggi, serta *motion artifact* akibat gerakan—yang pada data kami muncul di rentang detik ke-25 sampai 30. Karena itu, sinyal mentah tidak bisa langsung dihitung denyutnya.

Tujuan proyek ini ada tiga: mengolah sinyal dari mentah hingga menghasilkan estimasi BPM, membandingkan metode *peak detection* di domain waktu dengan FFT di domain frekuensi, serta menginterpretasikan hasilnya dengan konsep Sinyal dan Sistem."

---

## Slide 4 — Dataset & Pipeline (Tahap 1)
*(Estimasi: 35 detik)*

"Masuk ke tahap pertama, yaitu dataset dan *pipeline* pengolahan sinyal. Dataset yang kami gunakan adalah `raw_ppg_signal_60s_100Hz.csv` dengan tiga kolom: `sample`, `time_s`, dan `ppg_raw`.

Data ini berisi **6.000 sampel** dengan jarak antar sampel $T_s = 0{,}01\text{ detik}$, sehingga frekuensi samplingnya $f_s = 1 / 0{,}01 = 100\text{ Hz}$, dan total durasi rekaman $6000 / 100 = 60\text{ detik}$.

Di bagian bawah dapat dilihat delapan tahapan *pipeline* kami: mulai dari *load data*, visualisasi raw, *pre-processing*, *filtering*, *peak detection*, estimasi BPM, analisis FFT, hingga evaluasi dan interpretasi."

---

## Slide 5 — Sinyal Raw PPG (Tahap 1–2)
*(Estimasi: 40 detik)*

"Ini adalah visualisasi sinyal raw PPG selama 60 detik penuh. Dari tabel statistik, nilai minimumnya **0,0701**, maksimumnya **2,0422**, rata-ratanya **1,0057**, dan standar deviasinya **0,4207** a.u.

Ada beberapa temuan penting dari sinyal mentah ini:
- Pertama, terlihat pola periodik sekitar 1,2 denyut per detik.
- Kedua, nilai rata-ratanya mendekati 1, yang menandakan adanya **DC offset**—sinyal tidak berpusat di nol.
- Ketiga, terlihat gerigi *noise* frekuensi tinggi dan sedikit *baseline drift*.
- Keempat, nilai minimum dan maksimum ekstrem ternyata jatuh tepat di zona *motion artifact* pada detik ke-25 sampai 30."

---

## Slide 6 — Segmen 0–10 Detik (Tahap 3)
*(Estimasi: 30 detik)*

"Agar tiap denyut terlihat lebih jelas, kami memperbesar segmen 10 detik pertama, yaitu detik ke-0 sampai 10.

Di segmen ini terlihat **13 puncak denyut** yang polanya teratur atau *quasi-periodik*, dengan rata-rata jarak antar puncak **0,812 detik**. Jika kita hitung kasar secara manual, $60 / 0{,}812$ menghasilkan sekitar **73,9 BPM**. Tinggi puncaknya relatif seragam di kisaran 1,75 sampai 1,90 a.u., tetapi gerigi *noise* masih tampak jelas di sekitar puncak maupun lembahnya."

---

## Slide 7 — Preprocessing (Tahap 4)
*(Estimasi: 35 detik)*

"Sebelum masuk ke tahap *filtering*, kami melakukan *preprocessing* yang terdiri dari dua langkah:

Pertama, **DC removal**, yaitu mengurangi setiap sampel dengan nilai rata-ratanya sebesar 1,0057, sehingga sinyal bergeser dan berpusat tepat di nol.

Kedua, **linear detrending**, untuk menghilangkan kemiringan garis lurus pada sinyal—meskipun pada data ini kemiringannya kecil, hanya turun sekitar 0,05 sepanjang 60 detik.

Perlu dicatat, *preprocessing* ini belum menghilangkan *noise* frekuensi tinggi, *drift* yang bergelombang, maupun *motion artifact*. Untuk itu, kita memerlukan *filtering*."

---

## Slide 8 — Desain Filter (Tahap 5)
*(Estimasi: 40 detik)*

"Untuk tahap *filtering*, kami merancang filter **Butterworth band-pass** orde 4 dengan metode **zero-phase (`filtfilt`)**.

Kenapa spesifikasi ini yang dipilih?
- **Butterworth** memiliki *passband* yang datar (*maximally flat*), sehingga bentuk gelombang pulsa PPG tidak terdistorsi.
- **Cutoff 0,7 sampai 3 Hz** dipilih karena setara dengan **42 hingga 180 BPM**, yaitu rentang denyut jantung manusia yang wajar. Komponen di bawah 0,7 Hz dianggap *baseline drift*, dan di atas 3 Hz dianggap *noise*.
- **Orde 4** per arah—atau efektif orde 8 saat dijalankan maju-mundur dengan `filtfilt`—memberikan transisi yang tajam namun tetap stabil.
- Metode **`filtfilt`** menghasilkan respons *zero-phase*, artinya posisi waktu setiap puncak tidak bergeser sama sekali."

---

## Slide 9 — Raw vs Filtered (Tahap 5 & 11)
*(Estimasi: 35 detik)*

"Di slide ini kita bisa melihat langsung perbandingan sinyal sebelum dan sesudah *filtering*.

Perbedaannya sangat jelas: gerigi *noise* frekuensi tinggi di atas 3 Hz berhasil diredam sehingga kurva jauh lebih mulus; *baseline drift* lambat di bawah 0,7 Hz hilang sehingga sinyal stabil di sekitar nol; puncak pulsa menjadi jauh lebih tegas dan seragam; dan berkat *zero-phase filtering*, posisi waktu puncaknya tidak bergeser dari sinyal asli."

---

## Slide 10 — Evaluasi Filtering (Tahap 12 & 22)
*(Estimasi: 45 detik)*

"Secara kuantitatif, efektivitas filter dapat kita lihat pada tabel evaluasi ini.

Nilai *mean* turun dari 1,0057 menjadi **0,0020**, membuktikan DC offset sudah hilang. Nilai maksimum dan minimum menjadi lebih simetris di sekitar nol, dengan lonjakan ekstrem yang ikut teredam.

Tiga metrik kunci yang paling menonjol di sini:
- **RMS turun 62,5%** (dari 1,0901 menjadi 0,4086), karena energi DC dan komponen di luar pita frekuensi sudah dibuang.
- **SNR meningkat sebesar +11,52 dB**, dari 12,62 dB menjadi 24,14 dB.
- Konsentrasi energi di pita 0,7–3 Hz naik dari 94,81% menjadi **99,62%**. Ini menunjukkan filter bekerja sangat selektif."

---

## Slide 11 — Peak Detection (Tahap 13–14)
*(Estimasi: 35 detik)*

"Setelah sinyal bersih, kami melakukan deteksi puncak sistolik (*peak detection*) di domain waktu menggunakan pencarian *local maxima* dengan tiga batasan parameter:
- Jarak minimum antar puncak **0,45 detik** (45 sampel) untuk mencegah deteksi ganda dalam satu detak,
- Ambang tinggi minimum sebesar $\mu + 0{,}15\sigma = 0{,}063$, dan
- Prominensi minimum sebesar $0{,}35\sigma$.

Hasilnya sangat akurat: terdeteksi tepat **73 puncak** dalam 60 detik, dengan **0 false peak** dan **0 missed peak**."

---

## Slide 12 — Estimasi Heart Rate (Tahap 15–17)
*(Estimasi: 35 detik)*

"Dari 73 puncak tersebut, kita mendapatkan dua ukuran *heart rate*:
- **BPM global** sebesar **73,00 BPM**, dihitung dari 73 puncak dibagi 60 detik dikali 60.
- **BPM rata-rata sesaat** sebesar **72,39 BPM**, dihitung dari $60 / \Delta t$ tiap pasangan puncak yang berurutan.

Sepanjang 60 detik, BPM sesaat berada pada rentang **67,4 hingga 79,0 BPM** dengan standar deviasi **± 2,36 BPM**. Secara umum sangat stabil di kisaran 70–75 BPM; hanya ada sedikit fluktuasi zig-zag di detik 25–30 akibat *artifact*, serta sedikit lonjakan di ujung rekaman karena efek tepi filter."

---

## Slide 13 — Analisis Domain Frekuensi (Tahap 18–19)
*(Estimasi: 40 detik)*

"Selanjutnya kita berpindah ke domain frekuensi menggunakan **Fast Fourier Transform (FFT)** pada rentang 0 sampai 5 Hz.

Dari spektrum frekuensi, terlihat jelas satu puncak dominan pada **1,2167 Hz**. Jika dikalikan 60, hasilnya tepat **73,00 BPM**.

Hasil ini sangat konsisten dengan domain waktu: rata-rata jarak antar puncak $\Delta t \approx 0{,}83\text{ detik}$ berkorespondensi dengan $f \approx 1 / 0{,}83 \approx 1{,}21\text{ Hz}$. Menariknya, terlihat juga puncak kecil di sekitar **2,4 Hz**—itu adalah **harmonik ke-2**, yang wajar muncul karena bentuk gelombang PPG bukan gelombang sinus murni."

---

## Slide 14 — Perbandingan Dua Metode (Tahap 20)
*(Estimasi: 40 detik)*

"Jika kita bandingkan kedua metode: *peak detection* global dan FFT sama-sama menghasilkan **73,00 BPM** dengan selisih 0%. Sedangkan rata-rata *peak-to-peak* sesaat menghasilkan **72,39 BPM**, hanya berselisih **0,61 BPM** atau **0,84%** terhadap FFT.

Kenapa bisa ada sedikit perbedaan? Ada tiga penyebab utama:
1. **Resolusi frekuensi FFT:** Dengan durasi 60 detik, $\Delta f = 1/60\text{ Hz}$ yang setara 1 BPM per *bin*, sehingga FFT hanya bisa memilih kelipatan bulat 1 BPM.
2. **Variasi detak jantung:** Detak jantung secara alami bervariasi antara 67–79 BPM, sehingga puncak spektrum tidak selalu persis sama dengan rata-rata interval waktu.
3. **Efek tepi jendela:** Posisi awal dan akhir rekaman memengaruhi jumlah puncak utuh yang ikut terhitung."

---

## Slide 15 — Analisis Motion Artifact (Tahap 21)
*(Estimasi: 35 detik)*

"Terakhir, kami mengevaluasi secara khusus segmen *motion artifact* di detik ke-25 sampai 30.

Pada sinyal raw bersih di detik 0–10, nilai *peak-to-peak*-nya 1,44 a.u., sedangkan di zona *artifact* melonjak ke **1,97 a.u.**. Setelah melewati filter, *peak-to-peak* di zona *artifact* berhasil ditekan kembali ke **1,42 a.u.**—hampir sama dengan segmen bersih.

Meski begitu, *artifact* tidak hilang 100% karena sebagian komponen frekuensinya tumpang tindih dengan pita denyut jantung (0,7–3 Hz). Akibatnya, 6 puncak di zona ini tetap terdeteksi dengan sedikit pola zig-zag di 69–73 BPM."

---

## Slide 16 — Kesimpulan
*(Estimasi: 35 detik)*

"Sebagai penutup, ada empat kesimpulan utama dari proyek ini:
1. **Pipeline lengkap** berhasil mengolah 6.000 sampel sinyal PPG (100 Hz, 60 detik) dari mentah hingga estimasi BPM dan spektrum FFT.
2. **Filter sangat efektif:** kombinasi *DC removal*, *detrending*, dan Butterworth *band-pass* 0,7–3 Hz menstabilkan *baseline* di nol dan menaikkan SNR sebesar **+11,52 dB**.
3. **Estimasi BPM konsisten:** *peak detection* menghasilkan 73,00 BPM (rata-rata sesaat 72,39 BPM), sejalan dengan FFT di 1,2167 Hz atau 73,00 BPM.
4. **Batasan filter linier:** *motion artifact* pada detik 25–30 berhasil diredam secara signifikan, tetapi tidak bisa hilang total karena tumpang tindih frekuensi dengan sinyal denyut jantung."

---

## Slide 17 — Terima Kasih
*(Estimasi: 15 detik)*

"Sekian presentasi dari kelompok kami mengenai estimasi denyut jantung menggunakan sinyal PPG. Terima kasih atas perhatian Bapak/Ibu dosen dan rekan-rekan sekalian. Selanjutnya, kami membuka sesi tanya jawab. Wassalamu'alaikum warahmatullahi wabarakatuh."

---

## Bonus: Antisipasi Pertanyaan Sesi Tanya Jawab (Q&A)

| Pertanyaan yang Sering Muncul | Jawaban Singkat |
| :--- | :--- |
| **Kenapa pakai `filtfilt` bukan `lfilter` biasa?** | Karena `lfilter` bersifat kausal dan menimbulkan *phase shift* (pergeseran waktu puncak). `filtfilt` memfilter maju-mundur sehingga menghasilkan *zero-phase* (posisi waktu puncak akurat) dan respons magnitudo lebih tajam (efektif orde 8). |
| **Kenapa batas filter 0,7–3 Hz?** | $0{,}7\text{ Hz} \times 60 = 42\text{ BPM}$ dan $3\text{ Hz} \times 60 = 180\text{ BPM}$, mencakup rentang denyut jantung manusia normal hingga saat aktivitas, sekaligus membuang *baseline drift* (< 0,7 Hz) dan *noise* frekuensi tinggi (> 3 Hz). |
| **Kenapa muncul puncak kecil di ~2,4 Hz pada FFT?** | Itu adalah **harmonik ke-2** ($2 \times 1{,}2167 \approx 2{,}43\text{ Hz}$). Gelombang PPG bersifat periodik tetapi bukan sinus murni (punya puncak tajam dan *dicrotic notch*), sehingga deret Fourier-nya otomatis memiliki komponen harmonik. |
| **Kenapa *motion artifact* tidak bisa hilang 100% dengan *band-pass filter*?** | Karena spektrum frekuensi gerakan tangan/tubuh sebagian berada di dalam rentang 0,7–3 Hz (tumpang tindih dengan denyut jantung). Untuk menghilangkannya lebih lanjut dibutuhkan metode adaptif, misalnya *adaptive filtering* dengan sensor akselerometer sebagai referensi. |
