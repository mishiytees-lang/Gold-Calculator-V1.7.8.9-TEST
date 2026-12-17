GOLD CALCULATOR V1.7.8.9 TEST

Asas: V1.7.8.7 TEST. Susun atur pratonton dikekalkan.

Perubahan: 
- Butang Padam Gambar pada setiap thumbnail bagi lampiran Fizikal dan setiap tiket Surat Pajak sebelum transaksi disimpan.
- Reset Fizikal membersihkan nama, telefon, lokasi, IC, alamat, lookup pelanggan, berat, jumlah akhir, gambar terpilih dan pratonton; sejarah, database pelanggan dan tetapan tidak dipadam.
- Reset Surat Pajak membersihkan butiran pelanggan, semua tiket/barang/lampiran borang dan teks OCR; sejarah, database pelanggan dan tetapan tidak dipadam.
- Dashboard memaparkan setiap tiket Surat Pajak belum ditebus, anggaran nilai kilang semasa berbanding kos tebus, lebihan/kekurangan dan status follow-up. Status “Teruskan walaupun negatif / top up” dibenarkan. Tiket belum ditebus tidak dimasukkan dalam stok.
- OCR menerima beberapa imej dalam satu sesi dan mencadangkan medan yang dikenal pasti untuk tiket pertama yang sedang dibuka. Ia tidak mengisi Tarikh Tebus dan tidak menimpa nilai manual yang sudah diisi. Senarai teks OCR kekal untuk semakan.

Had OCR yang perlu diketahui: pengenalpastian automatik masih eksperimen/berasaskan corak teks; ia belum boleh membezakan secara pasti beberapa tiket berlainan dalam satu kelompok atau mengesan semua format surat. Semak setiap medan sebelum simpan. PDF masih perlu ditukar kepada imej. Tesseract.js dimuat turun dari CDN; pengecaman dijalankan pada peranti/pelayar.

Ujian teknikal: JavaScript syntax check lulus. Ujian sebenar pada iPhone, pemilihan/padam foto, pengiraan nilai dashboard dan OCR untuk dokumen sebenar masih perlu dibuat oleh pengguna selepas deploy.
