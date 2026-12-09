# Script Video Presentasi — Project Mata Kuliah Sinyal dan Sistem (8 Orang)

- **Judul Project:** Analisis dan Pengolahan Sinyal *Photoplethysmography* (PPG) untuk Estimasi Denyut Jantung
- **Dataset:** `raw_ppg_signal_60s_100Hz.csv` (`6.000` sampel, `fs = 100 Hz`, durasi `60` detik)
- **Target Durasi Total:** ±10–12 menit (±1 menit 15 detik – 1 menit 30 detik per orang)
- **Format Rekaman:** Presentasi Slide (Slide 1–17) + Screen Recording Demo Program (`project_ppg/analisis_ppg.py` atau `project_ppg/matlab/tahap01–08.m`)

---

## Ringkasan Pembagian Tugas (8 Orang)

| Pembicara | Nama (Isi Sendiri) | Cakupan Materi (Sesuai Panduan) | Slide | Demo Program | Estimasi Durasi |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **Orang 1** | `[Nama 1]` | Pembukaan, Latar Belakang, Dataset & Pipeline (Tahap 1) | 1–4 | `tahap01_load_dataset.m` / bagian Load Data `analisis_ppg.py` | 1:20 |
| **Orang 2** | `[Nama 2]` | Visualisasi Raw PPG & Analisis Segmen 0–10 Detik (Tahap 2–3) | 5–6 | `tahap02_visualisasi_raw.m` & `tahap03_segmen_0_10s.m` | 1:25 |
| **Orang 3** | `[Nama 3]` | Preprocessing: DC Removal & Linear Detrending (Tahap 4) | 7 | `tahap04_preprocessing.m` | 1:10 |
| **Orang 4** | `[Nama 4]` | Desain Filter Butterworth Band-Pass Zero-Phase (Tahap 5 & 10) | 8 | Potongan kode `butter` + `zp2sos` + `filtfilt` | 1:25 |
| **Orang 5** | `[Nama 5]` | Perbandingan Raw vs Filtered & Evaluasi Kualitas Sinyal (Tahap 11, 12 & 22) | 9–10 | `tahap05_filtering_butterworth.m` (Grafik A, B, C & SNR) | 1:25 |
| **Orang 6** | `[Nama 6]` | Peak Detection & Estimasi Heart Rate BPM (Tahap 13–17) | 11–12 | `tahap06_peak_detection_bpm.m` | 1:30 |
| **Orang 7** | `[Nama 7]` | Analisis Domain Frekuensi FFT & Komparasi 2 Metode (Tahap 18–20) | 13–14 | `tahap07_fft_dan_perbandingan.m` | 1:25 |
| **Orang 8** | `[Nama 8]` | Analisis Motion Artifact (25–30 s), Kesimpulan & Penutup (Tahap 21) | 15–17 | `tahap08_motion_artifact_dan_fitur.m` / `main_analisis_ppg.m` | 1:30 |

---

## Naskah Lengkap per Pembicara

---

### ORANG 1 — Pembukaan, Latar Belakang, Dataset & Pipeline (Tahap 1)
**Visual:** Slide 1 (Cover) → Slide 2 (Daftar Isi) → Slide 3 (Latar Belakang) → Slide 4 (Dataset & Pipeline) → Demo singkat terminal/editor bagian *Load Data* (`raw_ppg_signal_60s_100Hz.csv`).

> **[Slide 1 — Cover]**  
> "Assalamu'alaikum warahmatullahi wabarakatuh, selamat pagi/siang/sore Bapak/Ibu dosen dan teman-teman sekalian. Pada video kali ini, kelompok kami akan mempresentasikan sekaligus mendemonstrasikan Project Mata Kuliah Sinyal dan Sistem dengan judul **Analisis dan Pengolahan Sinyal Photoplethysmography atau PPG untuk Estimasi Denyut Jantung**."
>
> **[Slide 2 — Daftar Isi]**  
> "Saya `[Nama 1]` bersama tujuh rekan saya—`[sebutkan singkat atau tampilkan teks nama di layar]`—akan membahas delapan bagian utama, mulai dari pembacaan dataset, visualisasi sinyal mentah, preprocessing, desain dan evaluasi filtering, deteksi puncak, estimasi BPM, analisis FFT, hingga analisis motion artifact."
>
> **[Slide 3 — Latar Belakang]**  
> "Secara singkat, PPG adalah teknik optik non-invasif yang digunakan di smartwatch dan pulse oximeter. Sensor LED menyinari jaringan kulit dan fotodetektor membaca perubahan intensitas cahaya akibat perubahan volume darah setiap kali jantung memompa. Masalahnya, sinyal PPG mentah tidak pernah murni—selalu tercampur DC offset, baseline drift, noise frekuensi tinggi, dan motion artifact, sehingga tidak bisa langsung dihitung denyut jantungnya. Tujuan project ini adalah mengolah sinyal dari mentah sampai menghasilkan estimasi BPM, membandingkan metode domain waktu dan FFT, serta menginterpretasikannya menggunakan konsep Sinyal dan Sistem."
>
> **[Slide 4 — Dataset & Pipeline + Demo Load Data]**  
> "Dataset resmi yang kami gunakan adalah `raw_ppg_signal_60s_100Hz.csv` yang berisi tiga kolom: `sample`, `time_s`, dan `ppg_raw`. Seperti yang terlihat di layar program saat data dibaca, total terdapat **6.000 sampel** dengan jarak antar-sampel konstan `0,01 detik`. Dari sini diperoleh sampling frequency $f_s = 1 / 0,01 = \mathbf{100\text{ Hz}}$—dengan frekuensi Nyquist `50 Hz`, sangat aman dari aliasing untuk sinyal jantung—dan durasi total `60 detik`. Seluruh data ini akan kami proses mengikuti delapan tahapan pipeline dari Load Data hingga Evaluasi Akhir. Selanjutnya, visualisasi sinyal mentah dan segmen 0–10 detik akan dijelaskan oleh rekan saya, `[Nama 2]`."

---

### ORANG 2 — Visualisasi Raw PPG & Analisis Segmen 0–10 Detik (Tahap 2 & 3)
**Visual:** Slide 5 (Sinyal Raw PPG) → Demo grafik `01_raw_ppg_full.png` / `tahap02_visualisasi_raw.m` → Slide 6 (Segmen 0–10 Detik) → Demo `02_segment_0_10s.png` / `tahap03_segmen_0_10s.m`.

> **[Slide 5 — Sinyal Raw PPG]**  
> "Terima kasih `[Nama 1]`. Saya `[Nama 2]` akan menjelaskan hasil Tahap 2 dan Tahap 3, yaitu visualisasi Raw PPG penuh serta analisis segmen 0 sampai 10 detik.  
> Dari hasil pembacaan dataset sepanjang 60 detik, diperoleh statistik dasar sinyal mentah: nilai **minimum `0,0701 a.u.`**, **maksimum `2,0422 a.u.`**, **mean atau DC offset `1,0057 a.u.`**, dan **standar deviasi `0,4207 a.u.`**.  
> Jika kita amati grafik Amplitudo PPG terhadap Waktu ini, ada enam temuan utama:
> 1. **Bentuk sinyal** berupa deretan gelombang pulsatil berulang dengan sisi naik curam dan sisi turun lebih landai.
> 2. **Pola periodik** terlihat jelas bersifat kuasi-periodik, sekitar `1,2` denyut per detik.
> 3. **Noise** terlihat berupa gerigi-gerigi halus frekuensi tinggi di puncak dan lembah gelombang.
> 4. **Baseline tidak stabil**—selain mengambang di DC offset sekitar `1,006 a.u.`, garis dasarnya ikut berayun perlahan naik-turun akibat baseline drift.
> 5. **Gangguan terbesar** tampak sangat jelas di arsiran merah muda pada rentang **25 hingga 30 detik** akibat motion artifact, tempat nilai minimum dan maksimum ekstrem terjadi.
> 6. **Amplitudo tiap denyut tidak sama**, karena ada modulasi fisiologis ringan dan lonjakan tajam pada zona gangguan."
>
> **[Slide 6 — Segmen 0–10 Detik]**  
> "Agar karakteristik denyut lebih jelas, pada Tahap 3 kami memperbesar segmen **0 sampai 10 detik**. Di jendela ini terlihat **13 puncak denyut sistolik** yang teratur dari detik `0,15` sampai `9,89`. Jarak antar-puncak rata-ratanya adalah **`0,812 detik`** dengan rentang `0,80` hingga `0,84 detik`. Jika kita estimasi cepat, $60 / 0,812$ menghasilkan sekitar **`73,9 BPM`**. Amplitudo puncaknya relatif seragam di kisaran `1,75` sampai `1,90 a.u.`, namun riak noise halus masih jelas terlihat di sekitar lembah dan bahu gelombang. Oleh karena itu, sinyal perlu masuk ke tahap preprocessing yang akan dijelaskan oleh `[Nama 3]`."

---

### ORANG 3 — Preprocessing: DC Removal & Linear Detrending (Tahap 4)
**Visual:** Slide 7 (Preprocessing) → Demo `tahap04_preprocessing.m` / grafik `03_preprocessing_before_after.png` (Before vs After).

> **[Slide 7 — Preprocessing + Demo Before vs After]**  
> "Terima kasih `[Nama 2]`. Saya `[Nama 3]` akan memaparkan Tahap 4, yaitu **Preprocessing**.  
> Pada tahap ini, kami memilih kombinasi dua metode: **DC Removal** dan **Linear Detrending**.  
> Pertama, pada **DC Removal**, setiap sampel sinyal dikurangi dengan nilai rata-ratanya sebesar `1,0057 a.u.` menggunakan rumus `x_dc = x_raw - mean(x_raw)`. Tujuannya agar sinyal bergeser dari posisi mengambang di sekitar angka 1 menjadi tepat berpusat di garis nol (*zero-mean*).  
> Kedua, pada **Linear Detrending**, kami menghilangkan kemiringan garis lurus lambat menggunakan regresi linier orde satu. Meskipun pada dataset ini kemiringan liniernya kecil—hanya turun sekitar `0,05 a.u.` sepanjang 60 detik—langkah ini penting untuk menstabilkan garis dasar sebelum masuk ke filter digital IIR agar tidak memicu efek transien awal yang besar dan tidak menimbulkan lonjakan DC pada spektrum FFT.  
> Seperti terlihat pada grafik **Before vs After Preprocessing** di layar, setelah preprocessing nilai mean sinyal berubah drastis dari **`1,0057 a.u.` menjadi mendekati nol (`7,11 × 10⁻¹⁸ a.u.`)**, dan nilai **RMS langsung turun dari `1,0901` menjadi `0,4205 a.u.`**.  
> Namun perhatikan, preprocessing **belum mengubah bentuk gelombang noise frekuensi tinggi, drift non-linier bergelombang, maupun motion artifact** di detik 25–30. Untuk membersihkan gangguan tersebut, kita masuk ke tahap **Filtering** yang akan dijelaskan oleh `[Nama 4]`."

---

### ORANG 4 — Desain Filter Butterworth Band-Pass Zero-Phase (Tahap 5 & Section 10)
**Visual:** Slide 8 (Desain Filter) → Tunjukkan potongan kode desain filter (`butter_bandpass_sos` + `sosfiltfilt` di Python atau `butter` + `zp2sos` + `filtfilt` di MATLAB).

> **[Slide 8 — Desain Filter + Tampilan Kode Filter]**  
> "Terima kasih `[Nama 3]`. Saya `[Nama 4]` akan menjelaskan perancangan filter pada Tahap 5, sekaligus menjawab seluruh pertanyaan teknis pemilihan filter.  
> 1. **Filter yang kami gunakan** adalah filter digital IIR **Band-Pass Butterworth orde-4** yang dijalankan dengan metode **zero-phase forward-backward filtering (`filtfilt`)**.  
> 2. **Mengapa memilih Butterworth?** Karena filter Butterworth memiliki respons magnitudo yang *maximally flat* atau paling datar di dalam passband—tanpa *ripple*—sehingga bentuk dan perbandingan tinggi puncak sistolik PPG tetap terjaga utuh.  
> 3. **Cutoff frequency** yang digunakan adalah **`0,7 Hz`** sebagai batas bawah (setara `42 BPM`) dan **`3,0 Hz`** sebagai batas atas (setara `180 BPM`). Seperti terlihat pada grafik respons magnitudo di sebelah kiri, cutoff frequency berarti titik batas tempat amplitudo sinyal mulai teredam sebesar `-3 dB` atau sekitar `70,7%`.  
> 4. **Orde filter** yang dipilih adalah **orde 4 per arah**, yang kami susun dalam bentuk *Second-Order Sections (SOS)* agar stabil secara numerik. Karena dilewatkan maju dan mundur dengan `filtfilt`, orde efektifnya menjadi **orde 8** dengan transisi yang tajam sekaligus menghasilkan **pergeseran fasa nol derajat (zero-phase)**—artinya posisi waktu setiap puncak denyut tidak bergeser sama sekali.  
> 5. **Komponen yang dipertahankan** adalah pita pulsatil denyut jantung fisiologis di rentang `0,7–3,0 Hz` beserta harmonik utamanya.  
> 6. **Komponen yang dikurangi** adalah baseline drift dan modulasi respirasi di bawah `0,7 Hz`, serta derau frekuensi tinggi dan sebagian motion artifact di atas `3,0 Hz`.  
> 7. **Pengaruhnya terhadap bentuk sinyal** dan bukti kuantitatifnya akan ditunjukkan oleh rekan saya, `[Nama 5]`."

---

### ORANG 5 — Perbandingan Raw vs Filtered & Evaluasi Kualitas Sinyal (Tahap 11, 12 & 22)
**Visual:** Slide 9 (Raw vs Filtered) → Demo Grafik A, B, C (`tahap05_filtering_butterworth.m`) → Slide 10 (Evaluasi Filtering & Tabel 6 Fitur).

> **[Slide 9 — Raw vs Filtered + Demo Grafik A, B, C]**  
> "Terima kasih `[Nama 4]`. Saya `[Nama 5]` akan menunjukkan bukti visual dan kuantitatif perubahan sinyal sebelum dan sesudah filtering.  
> Pada tampilan program dan Slide 9 ini, kita membandingkan **Raw PPG** dengan **Filtered PPG** baik sepanjang 60 detik maupun pada detail segmen **0 sampai 12 detik**. Secara visual ada empat perbaikan nyata:
> - Pertama, **noise berkurang drastis**: gerigi halus di atas `3 Hz` hilang sepenuhnya sehingga kurva menjadi mulus.
> - Kedua, **baseline menjadi stabil**: drift lambat di bawah `0,7 Hz` teredam dan sinyal berosilasi simetris di sekitar garis nol.
> - Ketiga, **bentuk pulsa lebih jelas dan tegas**, memudahkan algoritma mendeteksi puncak.
> - Keempat, **informasi utama tetap terjaga**: pada grafik overlay 0–12 detik, puncak sinyal terfilter tepat berimpit dengan puncak sinyal mentah tanpa pergeseran fasa."
>
> **[Slide 10 — Evaluasi Filtering & Tabel 6 Fitur Karakteristik Sinyal]**  
> "Secara kuantitatif, kami membandingkan enam fitur utama sepanjang 60 detik pada tabel ini:
> - **Mean** turun dari `1,0057` menjadi `0,0020 a.u.` (DC offset hilang).
> - **Standard Deviation** turun tipis `2,9%` dari `0,4207` menjadi `0,4086 a.u.` karena variansi noise tersaring.
> - **RMS** turun drastis **`62,5%`** dari `1,0901` menjadi `0,4086 a.u.` karena energi DC dan luar pita dibuang sehingga `RMS ≈ SD`.
> - **Maksimum** teredam dari `2,0422` ke `0,8122`, **Minimum** menjadi `-0,6232` yang simetris terhadap nol, dan **Peak-to-Peak** menyusut **`27,2%`** dari `1,9721` menjadi `1,4354 a.u.`.  
> Lebih lanjut, proporsi **energi in-band (`0,7–3,0 Hz`) naik dari `94,81%` menjadi `99,62%`**, dan **Signal-to-Noise Ratio (SNR) meningkat sebesar `+11,52 dB`** dari `12,62 dB` menjadi `24,14 dB`. Ini membuktikan secara objektif bahwa filtering sangat efektif. Selanjutnya, deteksi puncak dan estimasi BPM akan dijelaskan oleh `[Nama 6]`."

---

### ORANG 6 — Peak Detection & Estimasi Heart Rate BPM (Tahap 13–17)
**Visual:** Slide 11 (Peak Detection) → Demo `tahap06_peak_detection_bpm.m` (Grafik 5 & 6) → Slide 12 (Estimasi Heart Rate).

> **[Slide 11 — Peak Detection]**  
> "Terima kasih `[Nama 5]`. Saya `[Nama 6]` akan membahas Tahap 13 sampai 17, yaitu **Peak Detection** dan **Estimasi Heart Rate**.  
> Pada sinyal PPG terfilter, setiap puncak sistolik utama merepresentasikan satu denyut jantung. Agar tidak keliru mendeteksi *dicrotic notch* atau riak kecil sebagai puncak palsu, kami menggabungkan metode **local maxima** dengan tiga parameter terukur:
> 1. **Minimum Peak Distance `0,45 detik` (`45` sampel)**, yang membatasi denyut maksimum sekitar `133 BPM` sehingga osilasi ganda dalam satu siklus tidak terhitung dua kali.
> 2. **Adaptive Height Threshold `μ + 0,15σ = 0,063 a.u.`**, untuk membuang puncak kecil di dekat garis nol.
> 3. **Minimum Prominence `0,35σ` (`0,143 a.u.`)**, agar hanya puncak sistolik yang benar-benar menonjol yang dipilih.  
> Hasilnya, seperti ditandai titik oranye/merah pada grafik 60 detik dan detail 0–15 detik, program berhasil mendeteksi **73 puncak denyut** dengan **`0` false peak** dan **`0` missed peak**—termasuk seluruh denyut di dalam zona artifact 25–30 detik. Tanpa filtering, derau frekuensi tinggi pada sinyal mentah akan memicu puluhan puncak palsu."
>
> **[Slide 12 — Estimasi Heart Rate & Time vs BPM]**  
> "Dari 73 puncak dalam durasi `60 detik`, estimasi **Global BPM** dihitung dengan rumus `(Jumlah Peak / Durasi) × 60`, yaitu `(73 / 60) × 60 =` **`73,00 BPM`**.  
> Kemudian dari selisih waktu antar dua puncak berurutan (*Peak-to-Peak Interval*), kami memperoleh `72` interval dengan rata-rata `0,830 detik` dan menghitung **Instantaneous BPM** dengan `60 / Δt`. Hasilnya:
> - **Mean Instantaneous BPM:** **`72,39 BPM`**
> - **Standard Deviation:** **`±2,36 BPM`**
> - **Minimum BPM:** **`67,42 BPM`** di sekitar detik `39,5` (perlambatan alami *Heart Rate Variability* atau HRV)
> - **Maksimum BPM:** **`78,95 BPM`** di ujung akhir detik `59,5`, yang disebabkan oleh *boundary edge transient* filter `filtfilt` di tepi rekaman.  
> Secara keseluruhan, grafik **Time vs Estimated BPM** menunjukkan denyut jantung stabil di rentang istirahat sehat `70–75 BPM`, dengan sedikit pola zig-zag di detik `25–30` akibat sisa motion artifact. Selanjutnya, analisis domain frekuensi FFT akan dijelaskan oleh `[Nama 7]`."

---

### ORANG 7 — Analisis Domain Frekuensi (FFT) & Perbandingan Dua Metode (Tahap 18–20)
**Visual:** Slide 13 (Analisis Domain Frekuensi) → Demo `tahap07_fft_dan_perbandingan.m` (Grafik 7) → Slide 14 (Perbandingan Dua Metode).

> **[Slide 13 — Analisis Domain Frekuensi FFT]**  
> "Terima kasih `[Nama 6]`. Saya `[Nama 7]` akan menjelaskan analisis domain frekuensi menggunakan **Fast Fourier Transform (FFT)** pada rentang `0 sampai 5 Hz`.  
> Fungsi FFT adalah mengubah sinyal dari domain waktu ke domain frekuensi agar kita bisa melihat sebaran energi tiap frekuensi secara langsung. Pada spektrum **Raw PPG** di grafik atas, masih tampak puncak energi baseline drift di frekuensi sangat rendah (`~0,033 Hz`) serta komponen pengganggu di atas `3 Hz`. Setelah melewati filter Butterworth `0,7–3,0 Hz` di grafik bawah, seluruh energi di luar pita teredam mendekati nol.  
> Hubungan domain waktu dan domain frekuensi terlihat sangat jelas: keteraturan denyut setiap `Δt ≈ 0,83 detik` di domain waktu terpetakan menjadi puncak energi tajam pada frekuensi fundamental $f \approx 1 / 0,83 \approx 1,21\text{ Hz}$ di domain frekuensi. Selain itu tampak **harmonik kedua di sekitar `2,4 Hz`** karena bentuk gelombang PPG bukan gelombang sinus murni.  
> Puncak spektrum tertinggi atau **Dominant Frequency** terukur tepat pada **`1,2167 Hz`**. Karena `1 Hz = 1 siklus/detik = 60 denyut/menit`, konversinya adalah `BPM_FFT = 1,2167 × 60 =` **`73,00 BPM`**."
>
> **[Slide 14 — Perbandingan Dua Metode Estimasi BPM]**  
> "Pada tabel perbandingan Metode 1 (Peak Detection) dan Metode 2 (FFT):
> - **Peak Detection Global** menghasilkan **`73,00 BPM`**—selisih **`0,00 BPM`** alias tepat identik dengan FFT!
> - **Peak-to-Peak Mean Instantaneous** menghasilkan **`72,39 BPM`**—hanya berselisih tipis **`0,61 BPM` (`0,84%`)** terhadap FFT.  
> Mengapa hasil Peak Detection dan FFT secara teori bisa sedikit berbeda? Ada tiga penyebab utama: pertama, **resolusi bin FFT** sebesar $\Delta f = f_s / N = 100 / 6000 = 1/60\text{ Hz}$, yang berarti `1 BPM per bin`, sehingga FFT hanya memilih kelipatan bulat `1 BPM`; kedua, **sifat non-stasioner HRV** karena detak jantung berubah antara `67–79 BPM` sepanjang 60 detik; dan ketiga, **pengaruh tepi jendela rekaman** pada jumlah puncak bulat yang terhitung. Selanjutnya, analisis motion artifact dan kesimpulan akan disampaikan oleh `[Nama 8]`."

---

### ORANG 8 — Analisis Motion Artifact (25–30 Detik), Kesimpulan & Penutup (Tahap 21)
**Visual:** Slide 15 (Analisis Motion Artifact) → Demo `tahap08_motion_artifact_dan_fitur.m` (Grafik 8) → Slide 16 (Kesimpulan) → Slide 17 (Terima Kasih).

> **[Slide 15 — Analisis Motion Artifact 25–30 Detik]**  
> "Terima kasih `[Nama 7]`. Saya `[Nama 8]` akan membahas analisis **Motion Artifact** pada segmen **25 sampai 30 detik** serta menutup presentasi dengan kesimpulan.  
> Jika kita perbesar konteks waktu `23` hingga `32 detik`, terlihat enam hal penting:
> 1. **Apa yang terjadi pada sinyal?** Terjadi gangguan gerak mendadak yang memicu lonjakan tajam hingga `2,04 a.u.` dan lembah ekstrem turun ke `0,07 a.u.`, membuat rentang *peak-to-peak* melebar `37%` menjadi `1,97 a.u.` dibanding segmen bersih 0–10 detik (`1,44 a.u.`).
> 2. **Pengaruh ke bentuk PPG:** Morfologi gelombang terdistorsi berat, puncak menjadi bergerigi multi-puncak, dan garis dasar melesak turun.
> 3. **Apakah filtering mengurangi artifact?** Ya, sangat signifikan—rentang *peak-to-peak* menyusut dari `1,97` kembali pulih ke **`1,42 a.u.`**.
> 4. **Apakah filtering menghilangkan 100% artifact?** Tidak. Secara teori Sinyal dan Sistem, filter band-pass linear tidak dapat memisahkan komponen motion artifact yang spektrum frekuensinya tumpang tindih (*in-band overlap*) di dalam pita `0,7–3,0 Hz`, sehingga masih tersisa sedikit lekukan kecil.
> 5. **Pengaruh ke peak detection:** Seluruh **6 puncak denyut** di dalam zona 25–30 detik tetap berhasil terdeteksi tanpa false peak, namun posisi waktunya sedikit bergeser beberapa puluh milidetik.
> 6. **Pengaruh ke estimasi BPM:** Pergeseran mikro tersebut menimbulkan fluktuasi zig-zag lokal di kisaran **`69–73 BPM`** pada kurva BPM sesaat, meskipun dampaknya ke rata-rata global 60 detik sangat kecil."
>
> **[Slide 16 — Kesimpulan]**  
> "Sebagai kesimpulan dari seluruh percobaan kami:
> 1. **Pipeline lengkap** berhasil dijalankan dari `6.000` sampel sinyal PPG mentah hingga estimasi BPM dan analisis FFT.
> 2. **Filter Butterworth Band-Pass orde-4 zero-phase (`0,7–3,0 Hz`)** sangat efektif menstabilkan baseline di nol, menyusutkan RMS `62,5%`, dan menaikkan SNR sebesar **`+11,52 dB`**.
> 3. **Estimasi BPM sangat konsisten** antara domain waktu (`73,00 BPM` global; `72,39 BPM` rata-rata sesaat) dan domain frekuensi FFT (`1,2167 Hz = 73,00 BPM`).
> 4. **Batas filter linear** terlihat jelas pada motion artifact 25–30 detik: gangguan berkurang besar namun tidak hilang total karena tumpang tindih frekuensi dengan pita denyut jantung."
>
> **[Slide 17 — Terima Kasih]**  
> "Demikian presentasi dan demonstrasi project Sinyal dan Sistem dari kelompok kami. Mohon maaf apabila terdapat kekurangan. Terima kasih atas perhatiannya, wassalamu'alaikum warahmatullahi wabarakatuh."

---

## Tips Produksi Video (Agar Terlihat Rapi & Memenuhi Penilaian Maksimal)
1. **Tunjukkan proses program (Wajib Section 25 Panduan):** Saat Orang 1, 3, 4, 5, 6, 7, atau 8 berbicara, sisipkan *screen recording* singkat (±5–10 detik) saat menjalankan `python project_ppg/analisis_ppg.py` atau skrip MATLAB `tahap01`–`tahap08` sehingga terlihat jelas input CSV, kode algoritma, dan grafik output yang muncul langsung dari program.
2. **Transisi yang rapi:** Jika rekam terpisah per orang, rekam dengan resolusi sama (`1920×1080`, 16:9) dan gunakan mikrofon yang jernih, lalu sambungkan tepat di kalimat estafet *"Selanjutnya akan dijelaskan oleh rekan saya, [Nama]..."*.
3. **Persiapan Tanya Jawab:** Jika ada sesi Q&A langsung setelah video, seluruh jawaban 16 pertanyaan wajib sudah tersedia di bagian Lampiran laporan Word dan bagian bawah `README.md`.
