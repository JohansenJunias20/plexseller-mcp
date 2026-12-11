# Plex Seller MCP

Hubungkan asisten AI (Claude Code, Cursor, VS Code, Claude Desktop) ke data toko **Plex Seller** Anda: tanya penjualan, pesanan, stok, dan lainnya dengan bahasa biasa. Server MCP-nya sudah berjalan di `https://app.plexseller.com/mcp`; repo ini hanya berisi cara memasangnya. Tidak ada kode server dan tidak ada rahasia di sini.

Dokumentasi lengkap: https://plexseller.com/dokumentasi-mcp.html

## 1. Buat API key
Di aplikasi Plex Seller: **Setting > tab Account > kartu "Hubungkan AI (MCP)" > Buat API key**. Pilih akses *baca saja* (disarankan) atau *baca + tulis terbatas*. Key hanya tampil sekali: salin dan simpan. Key berlaku sesuai hak akses akun Anda, dan bisa dicabut kapan saja dari kartu yang sama.

## 2. Pasang

### Claude Code: plugin (paling singkat)
```
/plugin marketplace add JohansenJunias20/plexseller-mcp
/plugin install plexseller@plexseller
```
Lalu isi key lewat variabel lingkungan sebelum menjalankan Claude Code:
```
export PLEXSELLER_MCP_KEY=plx_mcp_xxx        # Windows PowerShell: $env:PLEXSELLER_MCP_KEY="plx_mcp_xxx"
```

### Claude Code: tanpa plugin
Lihat [`examples/claude-code.sh`](examples/claude-code.sh).

### Cursor
Salin [`examples/cursor.json`](examples/cursor.json) ke `~/.cursor/mcp.json` (atau `.cursor/mcp.json` di proyek).

### VS Code
Salin [`examples/vscode-mcp.json`](examples/vscode-mcp.json) ke `.vscode/mcp.json`. Key akan ditanyakan saat pertama dipakai dan tidak tersimpan di berkas.

### Claude Desktop
Salin [`examples/claude-desktop.json`](examples/claude-desktop.json) ke `claude_desktop_config.json` (butuh Node.js; memakai `mcp-remote`).

### Claude.ai (web) dan ChatGPT
Belum didukung: keduanya mensyaratkan login OAuth, sedangkan Plex Seller MCP memakai API key.

## Keamanan
- **Jaga key seperti password.** Jangan commit, jangan tempel di chat, jangan kirim ke siapa pun. Bila bocor, cabut di kartu MCP lalu buat yang baru.
- Pilih akses **baca saja** kecuali memang perlu mengubah data.
- AI hanya melihat data sesuai hak akses akun pemilik key. Data yang dibaca dikirim ke penyedia AI yang Anda pakai.
- Batas pemakaian: 120 permintaan/menit, 60 aksi tulis/jam, 4 permintaan bersamaan per key.
- Hati-hati dengan teks dari luar (nama pembeli, catatan pesanan) yang bisa memuat instruksi tersembunyi untuk AI (*prompt injection*); tinjau dulu sebelum menyetujui aksi tulis.

Melaporkan celah keamanan: lihat [SECURITY.md](SECURITY.md).

## Video tutorial
https://youtu.be/3rLQxtQ7xeg

Lisensi: MIT (hanya untuk isi repo ini).
