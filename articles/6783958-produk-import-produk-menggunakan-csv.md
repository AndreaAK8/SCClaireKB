# Produk: Import Produk menggunakan CSV

## Article metadata

| Field | Value |
|---|---|
| Article ID | `6783958` |
| Public URL | https://care.storehub.com/en/articles/6783958-produk-import-produk-menggunakan-csv |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-11-30 09:14 UTC |
| Last updated in Intercom | 2026-03-11 05:45 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **35** |
| Share of all FIN citations | 0.11% |
| Resolution rate (FIN resolved on own) | **74.3%** |
| Routing rate (FIN routed to human) | 8.6% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 26 |
| Routed count | 3 |
| Abandoned count | 0 |
| Rated by customer | 6 convs |
| Average rating | 4.33 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 5 |
| Avg FIN messages per conv | 12.7 |
| Avg customer messages per conv | 6.5 |
| First cited | 2026-03-12 03:54 UTC |
| Last cited | 2026-05-11 07:53 UTC |

## Description

Import produk ke dalam BackOffice anda menggunakan fail CSV.

## Body

```html
<h1 id="h_ebcf351811"><b>Apa yang Akan Anda Pelajari dari Artikel ini</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Panduan untuk anda memasukkan produk anda dengan menggunakan templat import CSV StoreHub.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5eca155034"><b>Nota Penting</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Mengimbas berbagai kod bar produk sama kini disokong.</p></li><li><p class="no-margin">Ciri-ciri berikut tidak disokong oleh import inventori:</p><ul><li><p class="no-margin">Inventori Komposit (Composite Inventory)</p></li><li><p class="no-margin">Pengubahsuai Pilihan Tunggal &amp; Pelbagai (Single &amp; Multiple Choice Modifier)</p></li><li><p class="no-margin">Produk yang tidak Menjejak Tahap Stok (Tracking Stock Level); varian yang tidak ditetapkan</p></li><li><p class="no-margin">Status Jejak Inventori (Status of Track Inventory); mesti dikemas kini langsung dari BackOffice anda.</p></li></ul></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e702969bd3"><b>Pautan Pantas</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin"><a href="#h_560078fade" target="_blank" class="intercom-content-link">Tetapan</a></p></li><li><p class="no-margin"><a href="#h_fe2900bdf7" target="_blank" class="intercom-content-link">Mengimport Produk Anda</a></p></li><li><p class="no-margin"><a href="#h_b1a38ddbc5" target="_blank" class="intercom-content-link">Menambah Produk Anda</a></p></li><li><p class="no-margin"><a href="#h_0424f5c135" target="_blank" class="intercom-content-link">Soalan-soalan Lazim</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_560078fade"><b>Tetapan</b></h1><p class="no-margin"></p>
<p class="no-margin">Sebelum anda memulakan proses pengimportan, anda perlu menyediakan beberapa maklumat:</p><p class="no-margin"></p>
<p class="no-margin"><b>Maklumat 1:</b></p><p class="no-margin"></p>
<p class="no-margin">Tetapkan produk anda sebagai salah satu daripada tiga jenis ini; Standard, Variant atau Komposit.</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Jenis Produk</b></p></td><td><p class="no-margin"><b>Klarifikasi</b></p></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Standard</p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<ul><li><p class="no-margin">Produk tanpa jenis yang berbeza.</p></li></ul><p class="no-margin"></p>
</td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Variant</p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<ul><li><p class="no-margin">Produk dengan variasi yang berbeza; saiz atau warna.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Produk utama dipanggil <b>"Produk Induk (Parent Product)".</b></p><p class="no-margin"></p>
</li><li><p class="no-margin">Variasi untuk produk dipanggil <b>"Anak Produk (Child Produk).</b></p></li></ul><p class="no-margin"></p>
</td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Komposit</p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<ul><li><p class="no-margin">Produk yang menjejaki penggunaan item lain di kedai.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Komponen produk ini mesti dipautkan secara manual di dalam BackOffice selepas ia diimport.</p></li></ul></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"><b>Maklumat 2:</b></p><p class="no-margin"></p>
<p class="no-margin">Nama produk anda dan variasinya yang pelbagai/berbeza seperti saiz atau warna.</p><p class="no-margin"></p>
<p class="no-margin"><b>Maklumat 3:</b></p><p class="no-margin"></p>
<p class="no-margin">Harga produk tidak termasuk cukai.</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Nota:</i></b></p><ul><li><p class="no-margin"><i>Jika anda mengenakan GST sebanyak 6%, dan harga runcit anda adalah termasuk cukai, anda boleh membahagikan harga termasuk cukai 1.06 untuk mendapatkan harga tidak termasuk cukai.</i></p></li><li><p class="no-margin"><i>Simpan semua nombor perpuluhan.</i></p></li></ul><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_ebcf351811" target="_blank" class="intercom-content-link">(Kembali ke atas)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_fe2900bdf7"><b>Mengimport Produk Anda</b></h1><p class="no-margin"></p>
<p class="no-margin"><i>Langkah 1:</i></p><p class="no-margin"></p>
<p class="no-margin">Muat turun temolat CSV import StoreHub di BackOffice anda dengan pergi ke "<b>Products</b>"<b> &gt; </b>"<b>Manage Products</b>"<b> &gt; </b>"<b>Import CSV</b>".</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/663510716/0e776d87b440d1c95e66cb2a/import.png?expires=1779472800&amp;signature=91eb9af016045d3efcba8477db442d219e641d1585ccd683663731390b5559c8&amp;req=ciYkE8h%2BmoBZFb4V1XW4gSuOmUtQgPn1XZuehWbk6VtQNvnnqJZ1G9CRkbKd%0A7BPBorbLA0DWYuzz1bpauQidnw%3D%3D%0A" width="3135" height="1801" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i>Langkah 2:</i></p><p class="no-margin"></p>
<p class="no-margin">Klik <b>"download a CSV template".</b></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/663510780/0a5316fa4e08ad30180f28e1/import1.png?expires=1779472800&amp;signature=0e704a43e432472fb3f244bd30f4997c34adcf8408ddf5a4fdf38fbd53fbab04&amp;req=ciYkE8h%2BmolfFb4V1XW4gQRcsRA1Ktotuv3KtNPHTUbQOyy6RMSoHruIOkTE%0AX6n5jMyYZK9VxDw9YeNT2TvYzw%3D%3D%0A" width="2818" height="1274" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i>Langkah 3:</i></p><p class="no-margin"></p>
<p class="no-margin">Buka fail CSV menggunakan Microsoft Excel atau perisian <b>spreadsheet </b>percuma seperti Open Office atau Google Drive.</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Nota: </i></b><i>Kami mengesyorkan anda untuk menggunakan Google Drive untuk mengurangkan isu pemformatan yang mungkin disebabkan oleh Excel.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>Langkah 4:</i></p><p class="no-margin"></p>
<p class="no-margin">Tambahkan produk-produk anda pada fail CSV dan simpan fail tersebut.</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Nota: </i></b><i>Rujuk bahagian <a href="#h_b1a38ddbc5" target="_blank" class="intercom-content-link">Menambah Produk</a> anda untuk maklumat lebih lanjut.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>Langkah 5:</i></p><p class="no-margin"></p>
<p class="no-margin">Setelah anda melengkapkan fail CSV anda, muat naik ke BackOffice anda dengan pergi ke "<b>Products</b>"<b> &gt; </b>"<b>Manage Products</b>"<b> &gt; </b>"<b>Import CSV</b>"<b> &gt; </b>"<b>Select File</b>"<b> &gt; </b>pilih fail CSV anda yang disimpan <b>&gt; </b>"<b>Import</b>".</p><p class="no-margin"></p>
<p class="no-margin">Nyahtanda pilihan "<b>Update inventory</b>" dan "<b>Update description</b>" jika anda tidak mahu mengemas kini inventori &amp; penerangan produk.</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Nota: </i></b><i>Anda akan dapat melihat status import di "<b>Import Tasks</b>"<b> </b>selepas mengimport fail CSV anda.</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/660580501/de8b697faff3545ed0bab0ad/image.png?expires=1779472800&amp;signature=ea1fafc7ea83ae2ba10d18d86bfd76c74a710d4ff75dbef3bdf2ce7e316f62eb&amp;req=ciYnE8F%2BmIFeFb4V1XW4gYO8N2jnMn5zq13x1SaXKNESl0J2OsznjTJyEFbW%0A0VzJsmyKfhe9MKcO0S6j%2BwRV%2BA%3D%3D%0A" width="1232" height="722" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_ebcf351811" target="_blank" class="intercom-content-link">(Kembali ke atas)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b1a38ddbc5"><b>Menambah Produk Anda</b></h1><p class="no-margin"></p>
<p class="no-margin">Di bawah ialah panduan pada setiap medan dalam templat CSV:</p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="intercom-align-center no-margin"><b>Medan</b></p></td><td><p class="intercom-align-center no-margin"><b>Keperluan</b></p></td><td><p class="intercom-align-center no-margin"><b>Penerangan</b></p></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">SKU</p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Diwajibkan</p></td><td><ul><li><p class="no-margin">Unit penyimpanan stok untuk produk anda.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Gunakan nombor kod bar sedia ada untuk produk anda di sini jika anda mempunyainya.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Jika tidak, adalah idea yang baik untuk mulakan pengiraan pada 10,000.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Pastikan ia hanya mempunyai huruf dan nombor; <b>TIDAK </b>boleh mengandungi <b>ruang </b>atau <b>simbol.</b></p><p class="no-margin"></p>
</li><li><p class="no-margin">Setiap produk mesti mempunyai SKU yang unik.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">SKU Produk Induk</p><p class="no-margin"><i>(Parent Product SKU)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Hanya gunakan jika terdapat variasi dalam produk anda.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Nama Produk</p><p class="no-margin"><i>(Product Name)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Diwajibkan</p></td><td><ul><li><p class="no-margin">Anda <b>BOLEH </b>memasukkan huruf, nombor dan simbol; <b>KECUALI </b>simbol <b>#, $, </b>dan <b>&amp;.</b></p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Kategori</p><p class="no-margin"><i>(Category)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Kumpulan produk anda; cth aksesori, pakaian.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Jenis Harga</p><p class="no-margin"><i>(Price Type)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Diwajibkan</p></td><td><ul><li><p class="no-margin">Sama ada <b>tetap (fixed) </b>atau <b>berubah (variable).</b></p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Harga</p><p class="no-margin"><i>(Price)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Diwajibkan</p></td><td><ul><li><p class="no-margin">Harga jualan produk anda tidak termasuk cukai.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Jangan letak tanda mata wang.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Kos</p><p class="no-margin"><i>(Cost)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Kos produk anda tidak termasuk cukai.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Jangan letak tanda mata wang.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Tag Produk</p><p class="no-margin"><i>(Product Tags)</i></p></td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Kategori peringkat rendah yang dimiliki oleh produk anda; santai; lelaki.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Jarakkan setiap tag dengan koma bertitik [;].</p><p class="no-margin"></p>
</li><li><p class="no-margin">Jejak Tahap Stok memerlukan anda untuk menetapkan sebagai satu jika anda tahapnya.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Penggunaan kod bar memerlukan anda untuk menjejaki inventori.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Kod Bar</p><p class="no-margin"><i>(Barcode)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Nyatakan nombor kod bar produk anda.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Nama Varian</p><p class="no-margin"><i>(Variant Name)</i></p></td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Pilihan untuk produk varian; spt saiz, warna, atau rasa.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Nilai Varian</p><p class="no-margin"><i>(Variant Value)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Nilai pilihan varian; spt besar, oren atau vanila.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Kuantiti</p><p class="no-margin"><i>(Quantity)</i></p></td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Kuantiti semasa produk anda.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Untuk berbilang kedai, tambah lebih banyak lajur dan tukar setiap pengepala (header) kenapa "Nama kedai_Kuantiti".</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Nama kedai adalah nama yang dimasukkan pada BackOffice anda; mestilah sama.</p></li></ul></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Tahap Amaran Stok</p><p class="no-margin"><i>(Warning Stock Level)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Tetapkan ini untuk kekal dimaklumkan jika kuantiti produk anda mencapai di bawah paras stok.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Untuk berbilang kedai, tambah lebih banyak lajur dan tukar setiap pengepala (header) kenapa "Nama kedai_Peringkat Amaran Stok".</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Nama kedai adalah nama yang dimasukkan pada BackOffice anda; mestilah sama.</p></li></ul></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Tahap Ideal Stok</p><p class="no-margin"><i>(Ideal Stock Level)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Apabila membuat pesanan semula, sistem akan mengira secara automatik jumlah pesanan berdasarkan tetapan ini.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Untuk berbilang kedai, tambah lebih banyak lajur dan tukar setiap pengepala (header) kenapa "Nama kedai_Tahap Ideal Stok".</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Nama kedai adalah nama yang dimasukkan pada BackOffice anda; mestilah sama.</p></li></ul></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Pembekal</p><p class="no-margin"><i>(Supplier)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Penjual produk.</p></li></ul></td></tr><tr><td><p class="no-margin"></p>
<p class="no-margin">Nama Tax</p><p class="no-margin"><i>(Tax Name)</i></p><p class="no-margin"></p>
</td><td><p class="no-margin"></p>
<p class="no-margin">Tidak diwajibkan</p></td><td><ul><li><p class="no-margin">Nama kadar cukai yang anda ingin gunakan untuk produk anda; spt SR dan ZRL.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Pastikan nama cukai sepadan dengan BackOffice</p><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>Settings</b> <b>&gt;</b> <b>Tax</b></p></li></ul></li></ul></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">Di bawah ialah contoh jenis fail CSV produk:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Produk Standard (Standard Product)</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/587137155/fd445b78d7d1559a3b86eb02/image.png?expires=1779472800&amp;signature=e4f9265766d1a3bbc0671ee815b96c785729d44e3fac0033c0819012b3bb3919&amp;req=cSggF8p5nIRaFb4V1XW4gdS%2BjJh%2FnK2Ox5j5skxhc3mH0SXMUWo36F%2FmuBl2%0AKuFHa6O3Pahp9raGExePLZI0YQ%3D%3D%0A"></div><p class="no-margin"></p>
</li><li><p class="no-margin">Produk Varian (Variant Product)</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/587137586/53d23da41504299b5a4806c2/image.png?expires=1779472800&amp;signature=aea5dda23de5e08347c86366252bc409b80f490f57e6c81f9f7c08f5f14496c3&amp;req=cSggF8p5mIlZFb4V1XW4gY1iDFZyEfnLQ3ahu4DU1bNI9TVGX0sKqkUdHOut%0AfoA%2Bez87r35y8vPTlg0XWRjhaw%3D%3D%0A"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/587137715/bde4bd6ac47e1790d4d279d7/image.png?expires=1779472800&amp;signature=7bec91f345e4bcdda0dfdcae5fe26468a95fd4237af4d497553d0f71fb1fc277&amp;req=cSggF8p5moBaFb4V1XW4gbLeq2IWgpm3vCPU2M%2BZsC09TqyZtVHyQFHRbQ7K%0AdAMFTtwNc8cZHVtmmF9wryoqPA%3D%3D%0A"></div><p class="no-margin"></p>
</li></ul><p class="no-margin"><i><a href="#h_ebcf351811" target="_blank" class="intercom-content-link">(Kembali ke atas)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0424f5c135"><b>Soalan-soalan Lazim</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>1. Bolehkah saya mengemas kini produk dengan mengimport CSV?</b></p><p class="no-margin"></p>
<p class="no-margin"><i>Ya, anda boleh! Jika anda telah memuat naik CSV dengan SKU yang sepadan dengan SKU yang sudah ada dalam sistem, SKU sedia ada dalam BackOffice anda akan dikemas kini dengan SKU baharu yang anda muat naik.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>Jika anda mempunyai kuantiti stok yang berbeza-beza di seluruh cawangan anda dan tidak mahu dikemas kini secara automatik, anda boleh memadamkan keseluruhan lajur Kuantiti (Quantity) dalam templat CSV; berbuat demikian akan mengekalkan tahap kuantiti semasa anda.</i></p><p class="no-margin"></p>
<p class="no-margin"><b>2. Apakah yang akan berlaku jika SKU adalah baharu dan pada masa ini tidak diletakkan kepada mana-mana produk dalam BackOffice?</b></p><p class="no-margin"></p>
<p class="no-margin"><i>Memuat naik SKU baharu akan menghasilkan produk baharu. Jika anda tidak mahu menambah produk baharu, pastikan SKU yang anda muat naik sepadan dengan SKU yang terdapat dalam BackOffice.</i></p><p class="no-margin"></p>
<p class="no-margin"><b>3. Jika produk sedia ada saya yang mempunyai varian pelbagai pilihan dan gambar semasa mengeksport fail CSV produk untuk meminda harga, adakah varian yang pelbagai dan gambar saya akan dipadamkan?</b></p><p class="no-margin"></p>
<p class="no-margin"><i>Tidak. Varian yang pelbagai dan gambar anda masih kekal. Hanya data daripada fail CSV akan mengemas kini data sedia ada. Cth: Harga, Varian Pilihan Tunggal (Single-Choice Variants), dsb.</i></p><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_ebcf351811" target="_blank" class="intercom-content-link">(Kembali ke atas)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin">Anda telah belajar mengimport produk anda ke BackOffice anda menggunakan CSV, mari lihat beberapa perkara lain yang boleh anda lakukan dengan produk anda menggunakan fail CSV:</p><ul><li><p class="no-margin"><a href="https://care.storehub.com/ms/articles/5726798-products-import-serial-numbers-using-csv" target="_blank" class="intercom-content-link">Produk: Import Nombor Siri Menggunakan CSV</a></p></li><li><p class="no-margin"><a href="https://care.storehub.com/ms/articles/5726869-products-export-products-to-csv" target="_blank" class="intercom-content-link">Produk: Eksport Produk Ke CSV</a></p></li><li><p class="no-margin"><a href="https://care.storehub.com/ms/articles/5726818-manage-purchase-orders-with-csv-files" target="_blank" class="intercom-content-link">Urus Pesanan Belian Dengan Fail CSV</a></p></li></ul>
```
