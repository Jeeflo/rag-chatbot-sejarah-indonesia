# 🇮🇩 Mini Chatbot RAG — Sejarah Kemerdekaan Indonesia

Chatbot berbasis **Retrieval Augmented Generation (RAG)** yang menjawab pertanyaan seputar Sejarah Kemerdekaan Indonesia, dibangun menggunakan LangChain dan Groq API.

---

## 📋 Deskripsi

Project ini merupakan implementasi RAG chatbot untuk keperluan Data Science & Machine Learning Bootcamp. Chatbot mampu menjawab pertanyaan berdasarkan knowledge base sejarah Indonesia yang dapat diperbarui kapan saja.

## 🛠️ Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| LLM | Llama 3.1-8b-instant via Groq |
| Embedding | all-MiniLM-L6-v2 (SentenceTransformers) |
| Vector Database | ChromaDB |
| Framework | LangChain LCEL |
| Environment | Google Colab / Jupyter Notebook |

## 📁 Struktur Folder

```
rag-chatbot-sejarah-indonesia/
│
├── notebook/
│   └── RAG_Mini_Chatbot.ipynb       # Notebook utama
│
├── knowledge_base/
│   └── sejarah_indonesia.txt        # Teks knowledge base
│
├── docs/
│   └── reflection.pdf               # Jawaban reflection questions
│
├── requirements.txt                 # Daftar library
├── .gitignore                       # File yang diabaikan Git
└── README.md                        # Dokumentasi project
```

## 🚀 Cara Menjalankan

**1. Clone repository ini**
```bash
git clone https://github.com/username/rag-chatbot-sejarah-indonesia.git
```

**2. Dapatkan Groq API Key gratis**
- Daftar di [console.groq.com](https://console.groq.com)
- Buat API Key baru

**3. Buka notebook di Google Colab**
- Upload file `notebook/RAG_Mini_Chatbot.ipynb` ke Google Colab
- Tambahkan API Key di Colab Secrets dengan nama `GROQ_API_KEY`

**4. Jalankan semua cell dari atas ke bawah**
```
Runtime → Run all
```

## 💡 Fitur

- Menjawab pertanyaan seputar sejarah kemerdekaan Indonesia
- Knowledge base dapat diperbarui (tambah, ganti, hapus dokumen)
- Sistem jujur mengakui keterbatasan saat pertanyaan di luar scope
- Demo interaktif via input langsung di notebook

## 📚 Topik Knowledge Base

- Masa Penjajahan Belanda
- Pendudukan Jepang (1942–1945)
- Peristiwa Rengasdengklok
- Proklamasi Kemerdekaan 17 Agustus 1945
- Perjuangan Mempertahankan Kemerdekaan (NICA, Agresi Militer, KMB)
- Tokoh-tokoh Penting
- Sumpah Pemuda

## ⚠️ Keterbatasan

- Embedding model kurang optimal untuk Bahasa Indonesia
- Tidak ada memory percakapan antar pertanyaan
- Bergantung pada koneksi internet dan quota Groq API

---

**Data Science & Machine Learning Bootcamp**
