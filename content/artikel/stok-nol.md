---
id: L71
slug: stok-nol
judul: "Stok Nol Berarti Gagal? Kapan Stok Kosong Wajar dan Kapan Jadi Masalah"
seo_title: "Stok Nol Berarti Gagal? Kapan Stok Kosong Jadi Masalah"
deskripsi: "Stok nol tidak selalu berarti perencanaan gagal. Pahami kapan stok kosong disengaja, kapan jadi masalah, dan cara menilainya dengan stockout rate."
kategori: salah-kaprah-logistik
kata_kunci: ["stok nol", "stok kosong", "stockout adalah", "stok habis apakah gagal", "stockout rate", "biaya kehabisan stok", "out of stock rate", "stok nol disengaja"]
terbit: 2026-12-28
intinya: "**Stok nol tidak otomatis berarti gagal.** Yang menentukan adalah apakah kosongnya disengaja dan berapa biayanya. Stok kosong menjadi masalah bila barangnya laku, sering dicari, dan tidak ada rencana isi ulang. Ukur **seberapa sering** kosong dan **berapa penjualan yang hilang**, lalu bandingkan dengan biaya menyimpan stok."
faq:
  - q: "Apakah stok nol selalu berarti manajemen stok gagal?"
    a: "Tidak selalu. Salah satu sumber yang kami baca menyebut kondisi stockout bisa disengaja, misalnya oleh penjual bermodal terbatas atau perusahaan yang tidak mau menanam modal besar untuk lonjakan permintaan yang jarang. Stok nol baru jadi masalah bila terjadi tanpa rencana pada barang yang laku."
  - q: "Apa itu stockout?"
    a: "Stockout terjadi ketika pesanan pelanggan melebihi jumlah stok yang ada. Akibatnya penjualan bisa hilang atau pengiriman tertunda, tergantung apakah pelanggan mau menunggu."
  - q: "Bagaimana cara menghitung stockout rate?"
    a: "Dua sumber yang kami baca memakai definisi berbeda. Satu menghitung per pesanan: jumlah pesanan yang tidak terpenuhi dibagi total pesanan, dikali 100%. Satu lagi menghitung per SKU: jumlah SKU kosong dibagi total SKU aktif, dikali 100%. Pilih satu definisi dan pakai konsisten supaya tren bisa dibandingkan."
  - q: "Apa dampak terbesar dari stok kosong?"
    a: "Menurut salah satu sumber, biaya terbesar bisa berupa hilangnya nilai pelanggan jangka panjang, yaitu pelanggan yang pindah ke tempat lain dan tidak kembali. Biaya lain berupa margin yang hilang, biaya backorder, dan biaya pengadaan darurat."
  - q: "Bagaimana mencegah stok kosong pada barang penting?"
    a: "Sumber yang kami baca menyebut penyebab umum berupa peramalan yang meleset, catatan stok yang tidak sesuai fisik, lead time yang tidak stabil, dan tidak adanya safety stock. Karena itu, hitung titik pesan ulang dan stok pengaman untuk barang penting, dan jaga akurasi data stok."
sumber:
  - judul: "Stockout definition (AccountingTools)"
    url: "https://www.accountingtools.com/articles/stockout"
    catatan: "Stockout terjadi ketika pesanan pelanggan melebihi stok yang ada; penyebab antara lain permintaan lebih tinggi dari perkiraan, stok pengaman terlalu rendah, keterlambatan rantai pasok, dan produksi terhenti; dampak berupa penjualan hilang dan pelanggan pindah; biaya hilangnya nilai pelanggan jangka panjang disebut bisa menjadi biaya terbesar; artikel menyatakan stockout bisa disengaja, misalnya oleh penjual bermodal terbatas atau perusahaan yang tidak mau menanam modal besar untuk lonjakan permintaan sesekali; stockout menghentikan penjualan sepenuhnya, sedangkan backorder mempertahankan permintaan dengan pengiriman tertunda."
  - judul: "Stockout Cost dan Cara Menekannya dengan KPI yang Terukur (HashMicro)"
    url: "https://www.hashmicro.com/id/blog/stockout-cost/"
    catatan: "Stockout cost adalah total kerugian saat permintaan datang tetapi stok tidak tersedia; rumus CS = (ND x AUS x P) + CC dengan ND jumlah hari kosong, AUS rata-rata unit terjual per hari, P harga atau margin per unit, CC biaya konsekuensi tambahan; OOS rate per SKU = SKU kosong dibagi total SKU aktif x 100% dengan target umum di bawah 5%; penyebab: forecast meleset, data stok tidak sesuai fisik, suplai dan lead time tidak stabil, prioritas SKU tidak jelas; peringatan risiko overstock dan biaya simpan tinggi; safety stock tidak bisa menghilangkan stockout 100%."
  - judul: "Bagaimana Cara Menghindari Kekurangan Stok di Gudang (Jurnal.id)"
    url: "https://www.jurnal.id/id/blog/bagaimana-cara-menghindari-kekurangan-stok-di-gudang/"
    catatan: "Stockout rate per pesanan = pesanan yang tidak dapat dipenuhi dibagi total pesanan x 100%; penyebab: peramalan tidak akurat, kesalahan pencatatan inventaris, gangguan rantai pasok, lead time tidak konsisten, tidak ada safety stock; artikel menyatakan sebagian besar kasus kehabisan stok disebabkan faktor internal yang dapat dikendalikan; dampak: penjualan hilang, kepuasan dan loyalitas turun, biaya pengadaan darurat."
---
Stok nol tidak selalu berarti perencanaan gagal. Stok nol adalah kondisi ketika barang di gudang habis, dan nilainya baru bisa dinilai setelah Anda tahu alasannya: disengaja atau kebetulan. Kalau barangnya laku dan tidak ada rencana isi ulang, stok nol memang masalah. Kalau memang keputusan yang dihitung, stok nol bisa wajar.

Artikel ini versi lengkap dari video 60 detik Ngerti Logistik tentang salah kaprah "stok nol berarti gagal". Tujuannya bukan membenarkan stok kosong, tetapi membantu Anda membedakan stok kosong yang direncanakan dari stok kosong yang merugikan.

![Ilustrasi ringkasan: stok nol sebagai keputusan yang wajar atau kebetulan yang jadi masalah](/img/ilustrasi/stok-nol/1-keputusan.webp){width="960" height="522" loading="lazy" style="border-radius:16px"}

## Kenapa orang mengira stok nol itu gagal?

Wajar bila stok kosong terasa seperti kegagalan. Di istilah umum, kondisi ini disebut stockout: pesanan pelanggan melebihi stok yang tersedia. Dampaknya nyata. Penjualan bisa hilang, pelanggan mencari di tempat lain, dan menurut salah satu sumber yang kami baca, hubungan jangka panjang dengan pelanggan bisa terganggu.

Sumber yang sama menyebut biaya terbesar justru bisa berupa hilangnya nilai pelanggan jangka panjang, bukan hanya satu penjualan yang gagal. Jadi kekhawatiran itu ada dasarnya. Masalahnya, anggapan "stok nol pasti gagal" terlalu kaku, karena tidak semua stok kosong lahir dari perencanaan yang buruk.

## Kapan stok nol itu wajar?

Ada beberapa situasi di mana stok kosong masuk akal.

- **Sengaja tidak distok.** Salah satu sumber menyatakan stockout bisa disengaja. Contohnya penjual dengan modal terbatas, atau perusahaan yang tidak mau menanam modal besar hanya untuk melayani lonjakan permintaan yang jarang terjadi.
- **Barang musiman di akhir musim.** Dalam praktik, barang musiman sering memang dihabiskan menjelang musim berakhir, supaya tidak tersisa saat permintaan turun. Ini sudut pandang praktik, bukan angka dari sumber.
- **Barang jarang laku.** Menyimpan stok untuk barang yang jarang dicari membuat uang dan ruang tertahan. Topik ini dibahas di [dead stock dan slow moving](L39).

Dalam ketiga kasus itu, stok nol adalah akibat dari keputusan, bukan kecelakaan.

## Kapan stok nol jadi masalah?

Stok nol menjadi masalah ketika tiga hal terjadi bersamaan: barangnya laku, sering dicari, dan tidak ada rencana isi ulang. Penyebab yang paling sering disebut sumber yang kami baca adalah:

1. Peramalan permintaan meleset, termasuk saat promo dan musim ramai.
2. Catatan stok tidak sesuai stok fisik, sehingga sistem mengira barang masih ada. Hal ini berkaitan dengan [selisih stok gudang](L14).
3. Pasokan dan lead time tidak stabil.
4. Tidak ada stok pengaman atau prioritas barang yang jelas.

Salah satu sumber bahkan menyatakan bahwa sebagian besar kasus kehabisan stok disebabkan faktor internal yang bisa dikendalikan perusahaan. Artinya, banyak stok kosong yang bisa dicegah dengan perencanaan yang lebih baik, misalnya lewat [safety stock](L19) dan [reorder point](L21).

## Cara menilai: jangan lihat angka nolnya, lihat dampaknya

Daripada bertanya "kenapa stok nol?", ajukan tiga pertanyaan berikut.

![Tiga pertanyaan sebelum menilai stok nol: seberapa sering kosong, berapa pesanan hilang, berapa biaya kalau distok](/img/ilustrasi/stok-nol/2-tiga-pertanyaan.webp){width="960" height="567" loading="lazy" style="border-radius:16px"}

### 1. Seberapa sering stok kosong?

Hitung kejadiannya dengan stockout rate. Sumber yang kami baca memakai dua definisi. Yang pertama per pesanan: jumlah pesanan yang tidak terpenuhi dibagi total pesanan, dikali 100%. Yang kedua per SKU: jumlah SKU kosong dibagi total SKU aktif, dikali 100%. Satu sumber menyebut target umum di bawah 5% untuk versi per SKU, sedangkan sumber lain menyebut banyak perusahaan menjaga stockout di bawah 1 sampai 2% untuk versi per pesanan. Angka itu hanya acuan umum. Pilih satu definisi, lalu pakai konsisten. Indikator layanan seperti fill rate dibahas di [OTIF dan fill rate](L41).

### 2. Berapa penjualan yang hilang?

Satu sumber menawarkan rumus sederhana untuk biaya stok kosong: jumlah hari kosong dikali rata-rata unit terjual per hari dikali margin per unit, lalu ditambah biaya konsekuensi lain seperti pengadaan darurat. Perlu diingat, stok kosong tidak selalu berarti penjualan hilang. Bila pelanggan mau menunggu, itu menjadi [backorder](L57): penjualan selamat, tetapi biaya tambahan muncul.

### 3. Berapa biaya kalau barang itu distok?

Ini bagian yang sering terlupa. Menyimpan stok berlebih punya biaya sendiri, yang dibahas di [dampak overstock](L11). Satu sumber memperingatkan risiko penumpukan barang dan dead stock sebagai sisi lain dari upaya menghindari stok kosong. Bahkan dengan stok pengaman, sumber itu menegaskan stok kosong tidak bisa dihilangkan 100%.

> **CONTOH** (angka fiktif untuk ilustrasi) Barang X laku 30 unit per hari dengan margin Rp15.000 per unit. Stoknya kosong 4 hari. Margin yang hilang: 30 x 4 x Rp15.000 = Rp1.800.000. Ditambah biaya pengadaan darurat Rp400.000, totalnya Rp2.200.000. Barang Y laku 1 unit per hari dengan margin Rp10.000 per unit. Kosong 4 hari berarti margin hilang 1 x 4 x Rp10.000 = Rp40.000, sedangkan menyimpan stok ekstra memakan biaya Rp100.000 per bulan. Untuk barang X, stok nol adalah masalah yang perlu dicegah. Untuk barang Y, stok minimal sudah cukup masuk akal.

![Contoh hitungan fiktif: barang X rugi Rp2.200.000 saat kosong 4 hari, barang Y cukup stok minimal](/img/ilustrasi/stok-nol/3-contoh-hitungan.webp){width="960" height="588" loading="lazy" style="border-radius:16px"}

## Satu kebijakan untuk semua barang itu keliru

Dari contoh di atas terlihat bahwa tidak ada satu aturan stok untuk semua barang. Cara praktis memisahkannya adalah mengelompokkan barang menurut perannya, misalnya dengan [analisis ABC](L55). Barang yang penting dan laju jualnya tinggi layak dijaga ketat. Barang yang kurang penting boleh dijaga lebih longgar. Sebagian perusahaan bahkan sengaja mengatur persediaan setipis mungkin seperti pada [just in time](L53), dengan syarat pemasoknya andal.

Keputusan terbaik sering berada di tengah: stok cukup untuk barang penting, minimal untuk barang lain.

## Daftar periksa saat menemukan stok nol

- Apakah barang ini laku dan sering dicari?
- Apakah kosongnya disengaja, atau tanpa rencana isi ulang?
- Apakah catatan stok sistem sudah cocok dengan stok fisik?
- Berapa kali dan berapa hari barang ini kosong dalam periode tertentu?
- Berapa pesanan atau margin yang hilang, dan berapa biaya bila distok lebih banyak?
- Apakah safety stock dan titik pesan ulang barang ini sudah dihitung?

## Ringkasan

- Stok nol bukan otomatis gagal. Yang dinilai adalah alasan dan dampaknya.
- Stok nol wajar bila disengaja: sengaja tidak distok, barang musiman di akhir musim, atau barang jarang laku.
- Stok nol jadi masalah bila barang laku, sering dicari, dan tanpa rencana isi ulang.
- Ukur seberapa sering kosong (stockout rate) dan berapa penjualan yang hilang, lalu bandingkan dengan biaya simpan.
- Perlakukan barang menurut perannya: jaga ketat yang penting, minimal untuk yang lain. Stok nol bukan selalu gagal, tetapi harus menjadi keputusan, bukan kebetulan.
