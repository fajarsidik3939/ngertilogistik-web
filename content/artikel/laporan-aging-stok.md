---
id: L66
slug: laporan-aging-stok
judul: "Cara Membaca Laporan Aging Stok: Dari Kelompok Umur sampai Keputusan"
seo_title: "Laporan Aging Stok: Cara Membaca dan Mengambil Keputusan"
deskripsi: "Laporan aging stok mengelompokkan barang menurut lama tersimpan di gudang. Pahami cara membaca kelompok umur, nilai, dan tindakan untuk stok yang menua."
kategori: karier-logistik
kata_kunci: ["laporan aging stok", "aging stok adalah", "inventory aging report", "cara membaca aging stok", "umur persediaan", "age bucket stok", "stok tua di gudang", "keputusan stok slow moving"]
terbit: 2026-12-23
intinya: "**Aging stok** adalah umur barang sejak diterima sampai tanggal laporan. Laporannya mengelompokkan stok ke **kelompok umur**, lalu Anda membaca **jumlah dan nilainya** untuk memutuskan promo, retur, atau penghapusan."
faq:
  - q: "Apa itu laporan aging stok?"
    a: "Laporan aging stok adalah laporan yang mengelompokkan persediaan menurut lama barang tersimpan di gudang. Barang dibagi ke kelompok umur, misalnya 0 sampai 30 hari dan di atas 90 hari. Dari sana terlihat mana stok yang masih muda dan mana yang menua."
  - q: "Bagaimana cara menghitung umur stok?"
    a: "Umur stok dihitung dari tanggal laporan dikurangi tanggal dasar. Tanggal dasar umumnya tanggal barang diterima di gudang. Contohnya, barang yang diterima 1 Oktober dan dilaporkan per 31 Desember berumur 91 hari."
  - q: "Berapa hari kelompok umur yang ideal?"
    a: "Tidak ada rentang yang cocok untuk semua barang. Contoh yang umum adalah 30, 60, 90, dan lebih dari 90 atau 120 hari. Sesuaikan dengan siklus produk, karena umur 90 hari bisa wajar untuk barang tertentu dan terlalu lama untuk barang lain."
  - q: "Kenapa nilai stok perlu dibaca selain jumlah?"
    a: "Jumlah unit bisa terlihat kecil, padahal nilainya besar. Barang tua dengan nilai besar menahan modal paling banyak, sehingga layak diputuskan lebih dulu. Karena itu laporan aging sebaiknya dibaca dari jumlah sekaligus nilainya."
  - q: "Apa yang dilakukan pada stok yang sudah tua?"
    a: "Pilihan yang disebut sumber antara lain mengatur harga atau promo, membundel dengan barang laris, menjual lewat kanal lain, dan meninjau ulang pembelian berikutnya. Untuk stok yang sangat tua, tinjau juga nilai yang masih bisa direalisasikan bersama bagian keuangan."
sumber:
  - judul: "Jurnal.id, Inventory Aging: Pengertian, Tujuan, dan Tips Pengelolaannya"
    url: "https://www.jurnal.id/id/blog/inventory-aging/"
    catatan: "Definisi sebagai lamanya barang tersimpan sejak diterima hingga tanggal laporan; tanggal dasar (umumnya tanggal penerimaan) dan tanggal laporan; rumus umur persediaan = tanggal laporan dikurangi tanggal dasar dengan contoh 1 Oktober ke 31 Desember = 91 hari; contoh kelompok umur 0 sampai 30, 31 sampai 60, 61 sampai 90, dan di atas 90 hari; rentang disesuaikan dengan siklus produk; anjuran memprioritaskan nilai rupiah; manfaat (modal kerja tertahan, biaya penyimpanan, risiko penurunan nilai); tindakan seperti promosi, bundling, atau diskon."
  - judul: "Microsoft Learn, Inventory aging report examples and logic"
    url: "https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/inventory-aging-report"
    catatan: "Laporan aging mengelompokkan kuantitas dan nilai stok untuk item atau grup item ke dalam beberapa kelompok periode; kuantitas tersisa per kelompok dihitung dengan prinsip FIFO."
  - judul: "ShipBob, Inventory Aging Reports: A Guide to Monitoring and Managing Older Stock"
    url: "https://www.shipbob.com/uk/blog/inventory-aging-report/"
    catatan: "Laporan aging melacak berapa lama stok tersimpan tanpa terjual; kelompok umur umum 30, 60, 90, dan 120 hari ke atas, dapat disesuaikan; tindakan untuk stok tua (atur harga atau promo, bundel dengan barang laris, likuidasi atau donasi, tinjau ulang pembelian); metrik terkait (persentase stok per kelompok, total nilai stok tua, rata-rata umur stok)."
---
Laporan aging stok adalah laporan yang mengelompokkan barang di gudang menurut **berapa lama barang itu tersimpan**. Dengan laporan ini Anda bisa menjawab pertanyaan sederhana: barang mana yang masih segar, dan barang mana yang menua diam-diam? Cara membacanya: lihat kelompok umur, bandingkan jumlah dan nilainya, lalu putuskan tindakan.

Artikel ini versi lengkap dari video 60 detik Ngerti Logistik tentang cara membaca laporan aging stok.

![Ringkasan alur membaca laporan aging stok dari tanggal terima, kelompok umur, nilai, sampai keputusan](/img/ilustrasi/laporan-aging-stok/1-ringkasan.webp){width="960" height="603" loading="lazy" style="border-radius:16px"}

## Apa itu aging stok?

*Aging* berarti umur. **Aging stok** atau *inventory aging* adalah lamanya barang tersimpan di gudang sejak diterima sampai tanggal laporan. Sumber yang kami buka menjelaskannya sebagai pengukuran lamanya barang tersimpan sejak diterima hingga tanggal laporan.

Dua tanggal menentukan hasilnya:

- **Tanggal dasar**, yaitu awal penghitungan umur. Umumnya ini tanggal barang diterima. Untuk barang yang dibuat sendiri, tanggal selesai produksi bisa dipakai.
- **Tanggal laporan**, yaitu posisi stok yang dianalisis, biasanya akhir bulan atau akhir periode pembukuan.

Rumusnya: **umur stok = tanggal laporan dikurangi tanggal dasar**. Contoh dari sumber: barang diterima 1 Oktober dan dilaporkan per 31 Desember berumur 91 hari.

Laporan ini berbeda dari [laporan stok harian](L52). Laporan harian mencatat stok awal, mutasi, dan stok akhir. Laporan aging menambahkan satu pertanyaan: sudah berapa lama barang itu ada di sana?

## Bagaimana struktur laporannya?

Laporan aging membagi stok ke beberapa **kelompok umur** (*age bucket*). Menurut dokumentasi sebuah perangkat lunak akuntansi rantai pasok, laporan semacam ini mengelompokkan jumlah dan nilai stok per barang atau per kelompok barang ke dalam beberapa kelompok periode.

Contoh kelompok yang umum disebut sumber adalah 30, 60, 90, dan lebih dari 90 atau 120 hari. Sumber lain menegaskan bahwa rentangnya sebaiknya disesuaikan dengan siklus produk. Barang yang cepat berputar mungkin butuh kelompok yang lebih pendek.

Satu laporan biasanya memuat kolom seperti ini:

| Kolom | Isinya |
|---|---|
| Kode dan nama barang | Identitas barang |
| 0 sampai 30 hari | Jumlah dan nilai stok yang masih muda |
| 31 sampai 60 hari | Jumlah dan nilai stok yang mulai menua |
| 61 sampai 90 hari | Jumlah dan nilai stok yang perlu dicermati |
| Di atas 90 hari | Jumlah dan nilai stok tua |
| Total | Jumlah dan nilai seluruh stok barang itu |

Rentang di atas hanyalah contoh. Gunakan rentang yang masuk akal untuk jenis barang Anda.

## Cara membaca laporan aging stok, langkah demi langkah

1. **Pastikan tanggal laporan dan tanggal dasarnya.** Dua laporan dengan tanggal dasar berbeda tidak bisa dibandingkan begitu saja.
2. **Lihat sebaran per kelompok umur.** Stok yang menumpuk di kelompok muda umumnya tanda aliran barang yang sehat. Stok yang menumpuk di kelompok tua perlu perhatian.
3. **Baca jumlah dan nilainya, jangan salah satu.** Sumber yang kami buka menganjurkan memprioritaskan nilai rupiah. Barang tua bernilai besar menahan modal paling banyak.
4. **Bandingkan dengan laporan bulan lalu.** Barang yang berpindah ke kelompok lebih tua tanpa berkurang jumlahnya berarti belum terjual.
5. **Tandai barang untuk diputuskan.** Beri catatan: pantau, promosikan, atau tinjau lebih lanjut.

![Contoh laporan aging stok yang membandingkan jumlah unit dan nilai stok per kelompok umur](/img/ilustrasi/laporan-aging-stok/2-jumlah-vs-nilai.webp){width="960" height="604" loading="lazy" style="border-radius:16px"}

> **CONTOH** Angka berikut fiktif. Gudang menyimpan dua barang yang sudah lebih dari 90 hari.
>
> - **Barang A:** 400 unit, nilai Rp10.000 per unit, total Rp4.000.000.
> - **Barang B:** 20 unit, nilai Rp1.500.000 per unit, total Rp30.000.000.
>
> Jumlah unit barang A jauh lebih banyak. Namun, barang B menahan nilai tujuh setengah kali lebih besar. Barang B layak diputuskan lebih dulu.

## Kenapa stok yang menua perlu diperhatikan?

Semakin lama barang diam, semakin besar kemungkinan masalah muncul. Sumber yang kami buka menyebut tiga manfaat utama membaca aging: mengetahui **modal kerja yang tertahan**, mengendalikan **biaya penyimpanan**, dan menilai **risiko penurunan nilai** persediaan.

Untuk barang tertentu, umur juga berkaitan dengan kedaluwarsa atau barang yang tidak lagi diminati. Aging memberi peringatan dini sebelum barang itu berubah menjadi [dead stock](L39), yaitu barang yang kecil peluangnya laku.

Aging juga membantu memeriksa urutan pengeluaran barang. Dokumentasi yang kami buka menjelaskan bahwa sisa stok per kelompok dihitung dengan prinsip FIFO, yaitu yang masuk lebih dulu dianggap keluar lebih dulu. Jika barang tua tetap menumpuk padahal barang baru terus keluar, periksa apakah pengambilan di rak benar-benar mengikuti urutan itu.

## Apa keputusan yang bisa diambil?

Laporan aging bukan tujuan akhir. Nilainya ada pada keputusan sesudahnya. Beberapa pilihan yang disebut sumber:

- **Atur harga atau buat promosi** untuk mendorong penjualan.
- **Bundel** barang lambat dengan barang laris.
- **Jual lewat kanal lain**, atau likuidasi dan donasi untuk kelebihan stok. Donasi sebaiknya dikonsultasikan dengan bagian keuangan atau pajak.
- **Tinjau ulang pembelian berikutnya** untuk barang yang lambat, misalnya dengan memeriksa kembali [reorder point](L21) dan jumlah pesanan.
- **Hubungi bagian keuangan** untuk stok yang sangat tua, karena nilainya mungkin perlu dinilai ulang.

Makin tua kelompoknya, makin mendesak keputusannya. Satu sumber memberi contoh tindakan bertahap: kelompok muda cukup dipantau, kelompok menengah dievaluasi harga dan promosinya, kelompok tua diprioritaskan untuk dijual atau dinilai ulang.

## Kesalahan yang sering terjadi

- **Hanya melihat jumlah unit.** Barang kecil bernilai besar bisa terlewat.
- **Memakai satu rentang untuk semua barang.** Sesuaikan dengan siklus produk.
- **Tanggal dasar tidak konsisten.** Sebagian barang dihitung dari tanggal terima, sebagian dari tanggal faktur.
- **Data stok belum akurat.** Jika stok sistem berbeda dari rak, laporan aging ikut meleset. Lakukan [cycle count](L23) secara berkala.
- **Laporan dibuat tapi tidak ditindaklanjuti.** Tunjuk penanggung jawab dan jadwal tinjauan, misalnya tiap bulan.

![Peta keputusan dari kelompok umur muda sampai tua dengan tindakan pantau, promosi, dan tinjau nilai](/img/ilustrasi/laporan-aging-stok/3-keputusan.webp){width="960" height="497" loading="lazy" style="border-radius:16px"}

## Ringkasan

- Aging stok adalah umur barang sejak tanggal dasar (umumnya tanggal terima) sampai tanggal laporan.
- Laporan aging mengelompokkan stok ke kelompok umur, seperti 30, 60, 90, dan lebih dari 90 hari.
- Baca jumlah dan nilai sekaligus. Barang tua bernilai besar diputuskan lebih dulu.
- Tindakan bisa berupa pantau, promosi, bundling, kanal lain, atau penilaian ulang bersama keuangan.
- Tinjau rutin dan pastikan data stok akurat, supaya barang tidak menua diam-diam.
