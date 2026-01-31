# Gemini AI API Project - Sesi 4 (Kode.id)

Repositori ini adalah hasil pengerjaan tugas **Sesi 4: AI Productivity and AI API Integration for Developers** dari [Kode.id](https://www.kode.id/). Proyek ini mendemonstrasikan cara membangun RESTful API menggunakan **ExpressJS** yang terintegrasi dengan **Gemini 2.5 Flash** untuk memproses berbagai input multimodal.

## 🚀 Key Takeaways & Hasil Pembelajaran

Dalam sesi ini, saya telah berhasil membangun fondasi untuk:

- **Integrasi Gemini AI**: Menggabungkan Gemini 2.5 Flash ke dalam API RESTful menggunakan ExpressJS.
- **Keamanan API Key**: Mengimplementasikan penanganan aman `API_KEY` menggunakan library `dotenv`.
- **Pemrosesan Multimodal**: Membangun endpoint yang mampu berinteraksi dengan tipe input teks, gambar, dokumen, dan audio.
- **Manajemen File**: Menggunakan `multer` untuk menangani unggahan file dan mengonversinya menjadi format yang kompatibel dengan Gemini (`inlineData`).
- **Efisiensi Server**: Memastikan pembersihan file server yang aman setelah pemrosesan selesai.

## 🛠️ Daftar Endpoint

Proyek ini menyediakan endpoint-endpoint berikut:

1. **POST `/generate-text`**: Untuk prompt berbasis teks saja.
2. **POST `/generate-from-image`**: Prompt teks dengan file gambar (Base64-encoded).
3. **POST `/generate-from-document`**: Prompt teks dengan file dokumen (PDF/Lainnya).
4. **POST `/generate-from-audio`**: Prompt teks dengan file rekaman audio.

## ⚙️ Cara Instalasi

1. Clone repositori ini:
   ```bash
   git clone [https://github.com/mrhdayat/-gemini-ai-api-project.git](https://github.com/mrhdayat/-gemini-ai-api-project.git)
   ```
