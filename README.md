# Hermes AI Mang Awi

Client Android (HP/TV) buat Hermes Agent. Agent aslinya jalan di server/Termux/VPS; APK ini client-nya.

## Fitur v1.0
- 💬 Chat ke provider OpenAI-compatible (OpenRouter / Nous Portal / Custom endpoint + API key + model)
- 🧠 Memory & riwayat chat lokal (memory dikirim sebagai konteks)
- 🛠 Skills & Tools list dengan toggle aktif/nonaktif
- 🔌 MCP server config list (tambah/hapus, tersimpan lokal)
- 📡 Status gateway/provider + tes koneksi
- 🔄 Update checker GitHub Releases (Gurita4Cyber/hermes-ai-mang-awi)

Package `id.mangawi.hermesai`, minSdk 24, targetSdk 34.
Build: `./build.sh` (Kotlin + aapt2/d8/apksigner, keystore lokal tidak dipublikasikan).
