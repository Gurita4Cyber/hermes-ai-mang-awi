# Hermes AI Mang Awi

Client Android (HP/TV) buat Hermes Agent. Agent aslinya jalan di server/Termux/VPS; APK ini client-nya.

## Fitur v1.5
- 💬 Chat ke provider OpenAI-compatible (OpenRouter / Nous Portal / Custom endpoint + API key + model)
- 🧠 Memory & riwayat chat lokal (memory dikirim sebagai konteks)
- 🛠 Skills & Tools list dengan toggle aktif/nonaktif
- 🔌 MCP server config list (tambah/hapus, tersimpan lokal)
- 📡 Status gateway/provider + tes koneksi
- 🔄 Update checker GitHub Releases (Gurita4Cyber/hermes-ai-mang-awi)

Package `id.mangawi.hermesai`, minSdk 24, targetSdk 34.
Build: `./build.sh` (Kotlin + aapt2/d8/apksigner, keystore lokal tidak dipublikasikan).

### v1.1
- Tombol ☕ Saweria (header + Setting) dan dialog dukungan sekali per versi ke https://saweria.co/mangawi
- Avatar lingkaran Hermes 🪽 di samping bubble asisten, avatar user 🧑, indikator "Hermes lagi ngetik •••"
- Avatar animasi ala Muse: bobbing + pulse + kedip (✨) saat Hermes lagi mikir/ngetik; avatar header bergerak lembut
- Peringatan update: cek GitHub Releases saat dibuka, dialog minta update kalau ada versi baru

### v1.2
- Setelah isi URL + API key: tombol "🔍 Ambil Daftar Model" fetch `GET {baseUrl}/models`, daftar tersimpan lokal
- Picker model dengan pencarian di Setting (✅ tanda model aktif)
- Selector model di header Chat (🤖 nama model ▾) + tombol 🔄 ambil ulang daftar; pilihan tersimpan dan langsung dipakai chat

### v1.3
- 📎 Attach/upload file di Chat: tombol 📎, chip preview (thumbnail gambar) + tombol ✕ batal
- File teks (txt/md/csv/json/log/kode) & .docx: isinya ikut dikirim buat diteliti Hermes (maks 30000 karakter)
- Gambar: dikirim base64 (resize maks 1280px) sebagai vision — butuh model yang mendukung gambar
- PDF/.doc: belum dibaca langsung, Hermes dikasih catatan buat minta screenshot/teks/.docx

### v1.4
- 🔓 Setting centang akses root (opsional, HP sendiri yang sudah di-root): dialog peringatan risiko, minta izin `su`, status root ditampilkan
- 📱 Baca info HP + daftar file read-only (model/Android/fingerprint/storage, isi /sdcard & Download terbatas) jadi snapshot lokal
- Centang terpisah buat menyertakan snapshot sebagai konteks chat Hermes (default mati, maks 4000 karakter)

### v1.5
- UI chat clean ala WhatsApp: header kecil (avatar + nama + status online), chip model kecil, bubble WA (masuk abu gelap / keluar hijau), input pill + 📎 di dalam + tombol kirim bulat, bottom nav ikon kecil
- Banner info & tombol besar "Hapus riwayat chat" dihilangkan dari layar chat (hapus riwayat pindah ke menu ⋮ dengan konfirmasi)
- Markdown kasar (** / ##) dibersihkan saat ditampilkan di bubble
