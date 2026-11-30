# Pendaftaran Murid Tahun 1 · Sesi 2027

Sistem kaunter pendaftaran Hari Transisi (Kehadiran, Bayaran Transisi, Serahan Dokumen, Bayaran PIBG) dengan dashboard live.

- **Laman web:** GitHub Pages (fail `index.html` dalam repo ini)
- **Data:** Google Sheet milik sekolah, melalui Google Apps Script (Web App)
- Semua kaunter berkongsi Sheet yang sama. Perubahan dari satu kaunter muncul di kaunter lain dalam masa ~3 saat.

> Repo ini **tidak** mengandungi sebarang data murid. Senarai murid hanya ada dalam Google Sheet dan Apps Script sekolah.

## Cara guna

1. Buka laman GitHub Pages.
2. **Guru bertugas:** masukkan nama dan PIN, kemudian pilih kaunter (Kehadiran, Transisi, Dokumen, PIBG).
3. **Tanpa PIN:** tekan *Lihat dashboard sahaja* — paparan live, tidak boleh menanda, nama ibu bapa disembunyikan.

## Persediaan Google Sheet (sekali sahaja)

1. Cipta Google Sheet baharu.
2. **Extensions → Apps Script**, tampal isi `Code.gs` (diberi berasingan, tidak disimpan di GitHub), kemudian **Save**.
3. Pilih fungsi `sediakan` dan klik **Run** (beri kebenaran). Tab **MURID** (71 murid) dan **TETAPAN** akan dicipta.
4. Tetapkan PIN guru bertugas di tab **TETAPAN**, sel **B1**.
5. **Deploy → New deployment → Web app**: *Execute as: Me*, *Who has access: Anyone*. Salin URL `/exec`.

Sebelum hari pendaftaran, jalankan fungsi `resetStatus` untuk mengosongkan semua tanda cubaan. Nombor giliran kekal.

## Bayaran transisi

- Kelas biasa: RM40 (Modul Transisi, Tanda Nama Sementara, Tanda Nama Sulam, Fail Peribadi, Kad ID PSS)
- PPKI: RM45 (Buku Transisi + Bahan Minggu Transisi, Tanda Nama Sementara, Tanda Nama Sulam, Fail Peribadi Murid, Buku Informasi)
- Yuran PIBG RM100 dicatat berasingan.
- Dokumen PPKI: 6 salinan biasa + foto passport (2 keping).

## Cetakan

- **Cetak semua slip** (Pusat Kawalan): 1 slip A4 bagi setiap murid, ikut No. Giliran.
- **Senarai nama (pintu)**: 1 muka A4 bagi setiap kelas.
- **Borang murid tambahan**: borang kosong, 2 borang satu A4 (potong di garisan putus-putus). Ibu bapa isi, guru Kaunter 1 masukkan dalam sistem dan tulis No. Giliran.
- Untuk cetak terus tanpa dialog di komputer kaunter, buka Chrome dengan pilihan `--kiosk-printing`.
