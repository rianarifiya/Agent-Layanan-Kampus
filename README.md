# 🎓 Agent Layanan Kampus (NLP Agent)

Aplikasi web interaktif berbasis **Streamlit** yang mengimplementasikan **NLP Agent** untuk membantu mengklasifikasikan pertanyaan mahasiswa dan menganalisis sentimen pesan terkait layanan kampus dalam Bahasa Indonesia.

## ✨ Fitur Utama
- **Deteksi Intent Otomatis (*Zero-Shot Classification*):** Mengelompokkan pesan mahasiswa ke dalam kategori layanan kampus tanpa perlu *training* ulang model.
- **Analisis Sentimen Bahasa Indonesia:** Mengidentifikasi sentimen pesan (`positive`, `neutral`, `negative`) beserta skor keyakinannya.
- **Sentiment-Aware Routing & Eskalasi:** Mengarahkan pesan dengan *intent* keluhan atau kendala teknis yang terdeteksi bersentimen **`negative`** ke alur eskalasi prioritas.
- **Antarmuka Chat Interaktif:** Dilengkapi riwayat percakapan, *sidebar* informasi layanan, tombol hapus riwayat chat, serta panel *expander* untuk melihat hasil analisis NLP (intent, confidence, sentimen, dan skor).
- **Optimasi Performa:** Model dimuat sekali menggunakan `@st.cache_resource` agar interaksi berikutnya berjalan lebih cepat.

## 📂 Kategori Layanan (Intent)
1. Informasi KRS dan jadwal kuliah
2. Pembayaran UKT dan keuangan
3. Pengajuan surat dan administrasi akademik
4. Informasi beasiswa dan kemahasiswaan
5. Kendala login SIAKAD, LMS, atau fasilitas IT
6. Keluhan layanan kampus
7. Sapaan umum

## 🧠 Model yang Digunakan

Aplikasi ini memanfaatkan dua model *pre-trained* dari [Hugging Face](https://huggingface.co/) melalui *pipeline* `transformers`:

| Tugas | Model | Bahasa / Basis Dataset | Peran dalam Agen |
| :--- | :--- | :--- | :--- |
| **Deteksi Intent** (*Zero-Shot Classification*) | `StevenLimcorn/indo-roberta-indonli` | Bahasa Indonesia (IndoNLI) / Multilingual (MNLI & XNLI) | Mengklasifikasikan pesan mahasiswa ke dalam kategori layanan kampus tanpa perlu *training* ulang |
| **Analisis Sentimen** (*Sentiment Analysis*) | `w11wo/indonesian-roberta-base-sentiment-classifier` | Bahasa Indonesia (IndoNLU – SmSA) | Mendeteksi sentimen (`positive`, `neutral`, `negative`) untuk menentukan prioritas dan eskalasi keluhan |

### Catatan Teknis
- **Zero-Shot Intent Classification:** Memungkinkan penambahan atau pengubahan kategori *intent* langsung dari daftar `candidate_intents` di `agent.py` tanpa melatih ulang model.
- **Sentiment-Aware Routing:** Respons untuk keluhan dan kendala teknis dibedakan otomatis berdasarkan hasil sentimen pengguna.
- **Caching Model:** Menggunakan `@st.cache_resource` di `app.py` agar model tidak diunduh dan dimuat ulang pada setiap interaksi.

## 🗂️ Struktur Proyek
```text
agent-layanan-kampus/
├── agent.py            # Logika utama NLP Agent (model, intent routing, dan tools)
├── app.py              # Antarmuka web Streamlit
├── requirements.txt    # Daftar dependensi Python
└── README.md           # Dokumentasi proyek
```

## 🛠️ Teknologi & Dependensi
- Python
- [Streamlit](https://streamlit.io/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index)
- [PyTorch](https://pytorch.org/)
- SentencePiece

## 🚀 Cara Menjalankan Secara Lokal

1. **Clone repositori**
   ```bash
   git clone [https://github.com/rianarifiya/agent-layanan-kampus.git](https://github.com/rianarifiya/agent-layanan-kampus.git)
   cd agent-layanan-kampus
   ```

2. **Instal dependensi**
   ```bash
   pip install -r requirements.txt
   ```

3. **Jalankan aplikasi Streamlit**
   ```bash
   streamlit run app.py
   ```
   Aplikasi akan terbuka otomatis di browser pada alamat `http://localhost:8501`.

## ☁️ Deployment (Streamlit Community Cloud)
1. Pastikan file `agent.py`, `app.py`, dan `requirements.txt` sudah di-*push* ke repositori GitHub.
2. Buka [share.streamlit.io](https://share.streamlit.io) dan login menggunakan akun GitHub.
3. Klik **Create app**, lalu pilih repositori `rianarifiya/agent-layanan-kampus`.
4. Atur **Branch** ke `main` dan **Main file path** ke `app.py`.
5. Klik **Deploy!** dan tunggu hingga proses instalasi selesai.

## 💬 Contoh Pesan Uji Coba
- *"Kapan jadwal pengisian KRS semester genap dibuka?"*
- *"Bagaimana cara cek nomor virtual account dan batas akhir pembayaran UKT?"*
- *"Saya mau mengurus surat keterangan aktif kuliah untuk beasiswa."*
- *"Password akun LMS saya lupa, bagaimana cara resetnya?"*
- *"Sudah 2 minggu surat pengantar riset saya belum selesai juga, pelayanannya lambat sekali dan mengecewakan."*
- *"Halo, selamat siang!"*
