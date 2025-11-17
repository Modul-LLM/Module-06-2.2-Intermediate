# Module-06-2.2-Intermediate-
Continued Pretraining

# Hands-on Komdigi: Modul 2.2 - Advanced Training Techniques (CPT & LoRA)

Selamat datang di *repository hands-on* untuk **Modul 2.2 (Intermediate): Continued Pretraining**!

**Tujuan:**
Di modul ini, kita beralih dari sekadar *menggunakan* model menjadi *melatih* model untuk menyerap pengetahuan baru. Notebook ini (`Modul_2_2_Safe_CPT_LoRA.ipynb`) dirancang untuk mempraktikkan teknik-teknik *engineering* agar proses ini efisien dan aman dari kerusakan model.

**Materi Praktik:**
1.  **Data Strategy (2.2.4 & 2.2.6):** Mengimplementasikan **Data Mixing** (mencampur data domain baru dengan data umum) untuk mencegah *Catastrophic Forgetting*.
2.  **Efficient Training (2.2.5):** Mengimplementasikan **LoRA (Low-Rank Adaptation)** untuk melakukan CPT dengan memori yang sangat hemat (hanya melatih <1% parameter).
3.  **Safe Hyperparameters:** Mengatur *Learning Rate* dan *Scheduler* yang tepat untuk adaptasi domain.

**Prasyarat:**
* Akun Google (untuk Google Colab).
* Pemahaman dasar Python dan PyTorch.

---

## Cara Menjalankan Notebook

Klik *badge* di bawah untuk membuka *notebook* langsung di Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1T8bFauYbJHvv5ZExbEFztAHvLbxn020S?usp=sharing)

**Catatan Penting:**
Saat menjalankan notebook, pastikan Anda menggunakan **Runtime GPU** (bahkan GPU gratis T4 di Colab sudah cukup untuk demo LoRA ini).
* Menu: `Runtime` > `Change runtime type` > `T4 GPU`.

Selamat bereksperimen dengan teknik *fine-tuning* modern!
