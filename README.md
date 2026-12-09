# Skrip Video Presentasi & Storyboard (8 Pembicara)

**Judul Penelitian:** Verifikasi Mandiri Hibrida Berbasis Dekomposisi Klaim dan Eskalasi Ketidakpastian untuk Mitigasi Halusinasi RAG pada Dokumen Berbahasa Indonesia  
**Durasi Total:** ~07:15 (8 segmen, ±45–60 detik per orang, kecepatan tutur ~2,1 kata/detik)  
**Aset Diagram Utama:** [arsitektur_rag_hibrida_v3.png](file:///d:/Kuliah/Semester%205/Metopen/Skripsi/pdf1/docs/01_Proposal_Burhan_RAG/Aset_Diagram/arsitektur_rag_hibrida_v3.png)

---

## 1. Tulang Punggung Cerita (*One Core Idea & Analogy*)

- **Satu Kalimat Inti (*Core Idea*):** Sistem verifikasi dua lapis (pemeriksa NLI lokal cepat untuk fakta jelas dan LLM eksternal hanya untuk klaim ragu) membuat jawaban RAG berbahasa Indonesia setia pada dokumen tanpa memboroskan token.
- **Satu Metafora Tunggal:** **Pos Pemeriksaan Bandara**, yaitu setiap klaim diibaratkan penumpang: penumpang yang jelas lolos atau jelas salah langsung diputuskan pemindai lokal di tempat, dan hanya kasus mencurigakan atau rumit yang dikirim ke ruangan inspektur ahli.
- **Sistem Gaya Visual (*Style System*, Mengikuti Diagram v3):**
  - *Latar & Warna:* Warm paper `#f5f5f5`, teks utama `#2d3142`, aksen *focal* coral `#bf4520` (NLI lokal & Gerbang), warna komunikasi API `#2e5aa8`.
  - *Aturan Layar:* Maksimal ~6 kata kunci besar per *beat* di sebelah visual; tanpa nomor langkah di pojok layar; takarir (*caption*) ≤2 baris, ≤42 karakter per baris.

---

## 2. Pembagian Peran & Alokasi Waktu (8 Orang)

| Pembicara | Segmen & Peran Narasi | Timecode | Target Kata | Estimasi Durasi |
| :--- | :--- | :--- | :---: | :---: |
| **Orang 1** | *Hook*, Konteks SOP/Regulasi ID, & Judul | `00:00 – 00:50` | ~105 kata | 50 dtk |
| **Orang 2** | Masalah Halusinasi RAG (*RAGTruth* & *FActScore*) | `00:50 – 01:45` | ~112 kata | 55 dtk |
| **Orang 3** | Kelemahan Metode Lama & Bias Konfirmasi Diri | `01:45 – 02:45` | ~122 kata | 60 dtk |
| **Orang 4** | Solusi Hibrida Bag. 1: Retriever, Dekomposisi, & *Fast-Path* NLI | `02:45 – 03:45` | ~120 kata | 60 dtk |
| **Orang 5** | Solusi Hibrida Bag. 2: Gerbang Ketidakpastian & *Slow-Path* Judge | `03:45 – 04:40` | ~112 kata | 55 dtk |
| **Orang 6** | Revisi Bedah (PURR) & Metrik Evaluasi (RAGAs & Token) | `04:40 – 05:35` | ~112 kata | 55 dtk |
| **Orang 7** | Skenario Uji, Efisiensi Laptop 20 GB RAM, & Jadwal 4 Bulan | `05:35 – 06:30` | ~112 kata | 55 dtk |
| **Orang 8** | Ringkasan Dampak & Penutup (*Payoff & CTA*) | `06:30 – 07:15` | ~92 kata | 45 dtk |

---

## 3. Storyboard & Naskah Lengkap (Scene 01 sampai Scene 08)

### SCENE 01 | `00:00 – 00:50` (50s) | **Orang 1: Hook & Masalah**
- **Teks Layar:** `1 Angka Salah = Masalah Operasional`
- **Visual & Gerakan:** Layar penuh menampilkan halaman PDF SOP/regulasi berbahasa Indonesia. Kamera *zoom-in* ke satu angka syarat (misal: *"minimal 7 hari kerja"*), lalu muncul antarmuka tanya-jawab AI yang menuliskan *"paling lambat 5 hari kerja"* dengan sorotan merah coral. Di detik `00:32`, layar bersih menampilkan judul riset.
- **Transisi (*Cut*):** *Hard cut* ke Orang 2 tepat setelah kata *"berbahasa Indonesia"*.
- **Naskah VO (Orang 1):**
  > "Bayangkan seorang staf bertanya ke asisten AI tentang prosedur cuti di SOP kantor. Jawabannya rapi, bahasanya meyakinkan, tapi satu angka di dalamnya bergeser, dari tujuh hari kerja menjadi lima hari. Pada dokumen regulasi, SOP, atau pedoman akademik berbahasa Indonesia, satu detail yang meleset berarti pelanggaran prosedur.
  >
  > Banyak sistem memakai *Retrieval-Augmented Generation* atau RAG agar AI membaca dokumen resmi dulu sebelum menjawab. Masalahnya, membaca dokumen saja tidak menjamin AI setia pada isinya.
  >
  > Saya bersama tim memperkenalkan rancangan riset **Verifikasi Mandiri Hibrida Berbasis Dekomposisi Klaim dan Eskalasi Ketidakpastian untuk Mitigasi Halusinasi RAG pada Dokumen Berbahasa Indonesia**."
- **Takarir (*Caption*) Contoh:**
  ```text
  00:00.400 --> 00:04.200
  Satu angka yang bergeser di SOP
  bisa memicu pelanggaran prosedur.
  ```

---

### SCENE 02 | `00:50 – 01:45` (55s) | **Orang 2: Anatomi Halusinasi RAG**
- **Teks Layar:** `Tampak Meyakinkan ≠ Setia Dokumen`
- **Visual & Gerakan:** Menampilkan satu paragraf jawaban RAG berisi empat kalimat. Tiga kalimat bersinar abu-abu netral (valid), satu kalimat di tengah berkedip merah coral (*unfaithful*). Kalimat panjang itu lalu terpecah menjadi empat kartu klaim atomik kecil (ilustrasi *FActScore*).
- **Transisi (*Cut*):** *Match-cut* kartu klaim ke Orang 3 saat menyebut *"memeriksanya kembali"*.
- **Naskah VO (Orang 2):**
  > "Kenapa hal ini masih sering terjadi? Menurut survei Huang dan rekan-rekan tahun 2025, sistem RAG tetap rentan mengalami *unfaithfulness*, yaitu kondisi ketika model menyisipkan pengetahuan luar yang bertentangan dengan dokumen sumber.
  >
  > Studi pada korpus *RAGTruth* oleh Niu dan tim juga membuktikan bahwa mayoritas kesalahan RAG justru berupa klaim tak terdukung yang dibungkus bahasa sangat meyakinkan.
  >
  > Lebih menyulitkan lagi, pada jawaban panjang, AI sering mencampur satu fakta palsu di antara sepuluh fakta benar. Karena itu, Min dan tim lewat *FActScore* menunjukkan bahwa verifikasi tidak cukup dilakukan pada tingkat paragraf, melainkan harus dipecah menjadi klaim-klaim atomik kecil sebelum diperiksa."
- **Takarir (*Caption*) Contoh:**
  ```text
  00:50.500 --> 00:54.500
  RAG tetap rentan menyisipkan fakta
  yang bertentangan dengan sumber.
  ```

---

### SCENE 03 | `01:45 – 02:45` (60s) | **Orang 3: Mengapa Metode Lama Belum Cukup**
- **Teks Layar:** `Boros Token · Bias Konfirmasi Diri`
- **Visual & Gerakan:** Tiga ikon metode muncul berjejer di panggung `#f5f5f5`: (1) *CRAG* berhenti di dokumen hulu, (2) *CoVe* & *SelfCheckGPT* memunculkan penghitung token yang melonjak `4×`, (3) *Self-RAG* & koreksi diri LLM menampilkan cermin melingkar (*self-confirmation bias*). Semua mengarah ke tanda tanya besar.
- **Transisi (*Cut*):** Geser kamera (*pan*) ke kiri masuk ke zona lokal diagram `arsitektur_rag_hibrida_v3.png` saat Orang 4 mulai bicara.
- **Naskah VO (Orang 3):**
  > "Selama ini ada empat pendekatan populer, tapi masing-masing menyisakan celah. Metode seperti *CRAG* fokus memperbaiki pencarian dokumen di awal, namun belum memeriksa tiap klaim di jawaban akhir.
  >
  > Sementara metode verifikasi berbasis LLM penuh, seperti *CoVe* dan *SelfCheckGPT*, memang menekan halusinasi, tetapi boros sekali karena LLM dipanggil berulang kali sehingga konsumsi token dan waktu tunggu membengkak. Di sisi lain, *Self-RAG* mewajibkan pelatihan ulang model besar, sehingga tidak praktis dipakai dengan layanan API modern.
  >
  > Masalah terbesarnya dibuktikan oleh Huang dan tim di ICLR 2024: saat LLM disuruh mengoreksi drafnya sendiri tanpa pemeriksa independen, akurasinya justru turun karena bias konfirmasi diri. Ditambah lagi, hampir semua alat verifikasi modern dibuat khusus untuk Bahasa Inggris, bukan struktur dokumen formal Indonesia."
- **Takarir (*Caption*) Contoh:**
  ```text
  02:18.000 --> 02:22.200
  LLM gagal mengoreksi diri sendiri
  karena bias konfirmasi internal.
  ```

---

### SCENE 04 | `02:45 – 03:45` (60s) | **Orang 4: Arsitektur Hibrida Bag. 1 (Lokal & Fast-Path NLI)**
- **Teks Layar:** `Fast-Path Lokal · 0 Token API`
- **Visual & Gerakan:** Tampilkan **Zona Kiri** diagram [arsitektur_rag_hibrida_v3.png](file:///d:/Kuliah/Semester%205/Metopen/Skripsi/pdf1/docs/01_Proposal_Burhan_RAG/Aset_Diagram/arsitektur_rag_hibrida_v3.png). Sorot bergerak berurutan dari blok **01 (Korpus & Retriever)** → garis biru ke **02 (Generator LLM)** → kembali ke **03 (Dekomposisi Klaim)** → masuk ke blok coral **04 (Fast-Path NLI Lokal)**.
- **Transisi (*Cut*):** *Zoom-in* dari blok **04** turun ke blok coral **05 (Gerbang Ketidakpastian)** saat menyerahkan giliran ke Orang 5.
- **Naskah VO (Orang 4):**
  > "Untuk menjawab keterbatasan tadi, kami merancang arsitektur verifikasi hibrida dengan metafora pos pemeriksaan bandara.
  >
  > Pertama, dokumen regulasi atau SOP diekstrak dengan *Docling*, diindeks menggunakan *embedding* multibahasa *BGE-M3* dan *pgvector*, lalu dikirim ke generator LLM melalui HTTPS REST API untuk menyusun draf awal.
  >
  > Kedua, draf jawaban dikembalikan ke komputer lokal dan dipecah oleh modul dekomposisi klaim atomik beserta penyelarasan kata ganti.
  >
  > Ketiga, setiap klaim diperiksa di jalur cepat (*fast-path*) menggunakan model *Natural Language Inference* atau NLI berukuran ringan, yakni *IndoBERT* atau *mDeBERTa* yang diadaptasi dengan dataset *IndoNLI*. Karena berjalan murni di komputer lokal dan terpisah dari generator, pemeriksaan ini memutus bias konfirmasi diri dengan nol biaya token API."
- **Takarir (*Caption*) Contoh:**
  ```text
  03:25.000 --> 03:29.500
  IndoBERT-NLI memeriksa klaim di lokal
  tanpa bias dan 0 token API.
  ```

---

### SCENE 05 | `03:45 – 04:40` (55s) | **Orang 5: Arsitektur Hibrida Bag. 2 (Gerbang & Slow-Path)**
- **Teks Layar:** `Eskalasi Selektif Berbasis Ketidakpastian`
- **Visual & Gerakan:** Kamera fokus penuh pada blok **05 (Gerbang Ketidakpastian)**. Tampilkan tiga jalur cabang keluar menyala bergantian sesuai ucapan: panah coral turun ke **Pertahankan Klaim (`PASS`)**, panah abu-abu ke kanan-bawah menuju **Revisi Bedah (`EDIT`)**, dan panah putus-putus biru ke kanan menembus zona **Cloud LLM API** menuju **06 (`Slow-Path: LLM Judge`)**.
- **Transisi (*Cut*):** Ikuti panah *feedback* biru dari **06** kembali masuk ke blok **`EDIT`** saat Orang 6 mengambil alih.
- **Naskah VO (Orang 5):**
  > "Tentu ada batasnya: model NLI kecil seperti *IndoBERT* sangat cepat untuk fakta langsung, tetapi bisa ragu saat bertemu klaim implisit atau penalaran lintas pasal yang rumit.
  >
  > Di sinilah **Gerbang Ketidakpastian** bekerja sebagai petugas pemilah. Gerbang ini menghitung skor entropi atau selisih keyakinan probabilitas dari NLI lokal terhadap ambang batas tau ($\tau$).
  >
  > Jika NLI sangat yakin klaim sesuai dokumen, klaim langsung lolos. Jika sangat yakin bertentangan, klaim langsung dikirim ke modul perbaikan. Hanya sebagian kecil klaim yang nilainya nanggung atau ambigu yang dieskalasikan secara selektif ke *Slow-Path LLM Judge* melalui REST API. Hasilnya, biaya mahal LLM hanya dipakai saat benar-benar dibutuhkan."
- **Takarir (*Caption*) Contoh:**
  ```text
  04:20.000 --> 04:24.500
  Hanya klaim ambigu yang dieskalasikan
  ke Slow-Path LLM Judge.
  ```

---

### SCENE 06 | `04:40 – 05:35` (55s) | **Orang 6: Revisi Bedah & Metrik Evaluasi**
- **Teks Layar:** `Sunting Klaim Salah · Pertahankan yang Benar`
- **Visual & Gerakan:** Fokus pada blok **`EDIT` (Revisi Bedah Tingkat Klaim)** → **`OUT` (Respons Akhir)**. Di sebelah kiri tampil contoh teks: kata `"120 SKS"` tercoret halus dan diganti menjadi `"110 SKS"` sementara kalimat lain diam tak tersentuh. Di sebelah kanan muncul 4 indikator metrik: `F1-Score`, `Faithfulness`, `FActScore`, dan `Token & Latensi`.
- **Transisi (*Cut*):** *Dissolve* metrik ke tabel skenario eksperimen saat Orang 7 masuk.
- **Naskah VO (Orang 6):**
  > "Setelah sebuah klaim terbukti salah atau tak terdukung, sistem tidak menulis ulang seluruh paragraf dari nol, karena penulisan ulang total justru berisiko memunculkan halusinasi baru.
  >
  > Mengadopsi konsep *PURR*, modul **Revisi Bedah Tingkat Klaim** hanya menyunting atau menghapus potongan klaim yang gagal verifikasi, sehingga kalimat lain yang sudah benar tetap utuh hingga menjadi respons akhir.
  >
  > Untuk membuktikan kinerjanya secara objektif, sistem diukur memakai empat kelompok metrik: *F1-Score* untuk ketepatan deteksi, skor *Faithfulness* dari kerangka *RAGAs* dan *FActScore* untuk menguji kesetiaan pada dokumen, serta total konsumsi token API dan latensi *end-to-end*."
- **Takarir (*Caption*) Contoh:**
  ```text
  04:55.000 --> 04:59.500
  Revisi bedah hanya menyunting klaim salah
  tanpa merusak kalimat yang benar.
  ```

---

### SCENE 07 | `05:35 – 06:30` (55s) | **Orang 7: Metode Uji, Infrastruktur, & Jadwal**
- **Teks Layar:** `4 Skenario Uji · 4 Bulan Riset`
- **Visual & Gerakan:** Tampilkan 4 kartu perbandingan horizontal (`RAG Standar`, `LLM Self-Verification`, `NLI Lokal Murni`, dan `Hibrida Usulan`), diikuti ikon laptop 20 GB RAM + Google Colab T4 gratis, lalu garis waktu ringkas 4 bulan.
- **Transisi (*Cut*):** *Cut* ke Orang 8 saat garis waktu mencapai Bulan 4.
- **Naskah VO (Orang 7):**
  > "Dari sisi metodologi, kami menjalankan enam tahap riset mulai dari studi literatur 23 referensi terkini hingga uji komparatif. Kami membandingkan empat konfigurasi secara langsung pada himpunan dokumen regulasi, SOP, dan pedoman berbahasa Indonesia: *RAG standar*, *verifikasi mandiri LLM*, *NLI lokal murni* sebagai uji ablasi, serta *arsitektur hibrida usulan* pada berbagai variasi ambang tau.
  >
  > Menariknya, eksperimen ini dirancang sangat hemat infrastruktur. Pelatihan awal *IndoBERT* pada *IndoNLI* cukup dijalankan di Google Colab GPU gratis, sedangkan seluruh alur verifikasi *fast-path* harian berjalan ringan di laptop berkapasitas RAM 20 gigabyte tanpa kartu grafis. Semua tahap ditargetkan tuntas dalam empat bulan."
- **Takarir (*Caption*) Contoh:**
  ```text
  06:10.000 --> 06:14.200
  Fast-path NLI berjalan ringan di CPU
  laptop 20 GB RAM tanpa GPU khusus.
  ```

---

### SCENE 08 | `06:30 – 07:15` (45s) | **Orang 8: Ringkasan Dampak & Penutup**
- **Teks Layar:** `Setia Dokumen · Bebas Bias · Hemat Token`
- **Visual & Gerakan:** Diagram penuh [arsitektur_rag_hibrida_v3.png](file:///d:/Kuliah/Semester%205/Metopen/Skripsi/pdf1/docs/01_Proposal_Burhan_RAG/Aset_Diagram/arsitektur_rag_hibrida_v3.png) muncul utuh di tengah layar selama 4 detik, lalu meredup ke *end card* bersih `#f5f5f5` berisi tiga poin keunggulan dan identitas tim/peneliti.
- **Naskah VO (Orang 8):**
  > "Arsitektur verifikasi mandiri hibrida ini menawarkan tiga nilai tambah nyata bagi sistem tanya-jawab dokumen berbahasa Indonesia.
  >
  > Pertama, akurasi faktual terjaga hingga tingkat klaim atomik. Kedua, pemisahan verifikator lokal dari generator memutus bias konfirmasi diri. Ketiga, gerbang ketidakpastian memangkas pemborosan token dan latensi API karena hanya klaim ambigu yang dieskalasikan.
  >
  > Dengan rancangan ini, AI merangkai jawaban yang meyakinkan sekaligus dapat dipertanggungjawabkan terhadap dokumen sumbernya. Terima kasih atas perhatian Anda, mari kita lanjutkan ke sesi diskusi dan tanya jawab."
- **Takarir (*Caption*) Contoh:**
  ```text
  07:03.000 --> 07:07.500
  AI merangkai jawaban meyakinkan
  dan setia pada dokumen sumbernya.
  ```

---

## 4. Panduan Praktis Rekaman untuk 8 Orang
1. **Tempo Bicara:** Baca santai di kecepatan **~125–135 kata/menit** (~2,1 kata/detik) agar istilah asing seperti *unfaithfulness*, *fast-path*, dan *IndoBERT-NLI* terdengar jelas dan sinkron dengan takarir.
2. **Penyambutan Transisi:** Setiap pembicara menahan senyum/pose diam ±0,5 detik di awal dan akhir rekaman agar editor mudah memotong tanpa audio terpotong.
3. **Konsistensi Tampilan:** Jika merekam dari tempat masing-masing, pakai latar belakang polos/rapi dan mikrofon dekat (headset/clip-on) supaya volume 8 pembicara seragam.
