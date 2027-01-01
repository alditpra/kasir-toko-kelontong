# Kasir Toko Kelontong (prototipe): catatan untuk AI

## 0. Cara bekerja dengan pemilik proyek
- Bahasa Indonesia. Desain: sleek, minimalis, sedikit teks, mobile first, responsif.
- Ikuti prinsip design engineering Emil Kowalski (skill `emil-design-eng`).
- Kalau diminta **saran**, beri saran dulu dan jangan langsung mengimplementasi.
- Jujur soal yang belum diuji dan jangan merusak kode yang sudah bersih.

## 1. Berkas
- Satu berkas `kasir.html` (~157 KB; HTML, CSS, JS vanilla, tanpa framework dan build). Font Geist dari Google Fonts.
- Data mockup default: **Toko BozeMart**, `Jl. Depan rumah pak Ayep RT 08 RW 03`, kasir **Ronaldo**.

## 2. Halaman & Navigasi
Rute hash: `#kasir`, `#riwayat`, `#member`, `#barang`, `#laporan`, `#pengaturan`.
- **≥900px (tablet landscape / desktop):** navigation rail 72px dengan **6 ikon langsung** (Kasir, Riwayat, Member, Barang, Laporan, Pengaturan).
  - **Kasir:** katalog + keranjang tetap.
  - **Riwayat / Member / Barang:** master-detail (`.pg:has(.split)`), panel detail membentang dari baris 1–2 sehingga tepi atasnya sejajar dengan judul halaman. Halaman tidak menggulir; daftar dan detail menggulir terpisah.
  - **Laporan / Pengaturan:** satu kolom rata tengah (`max-width: 560px; margin: 0 auto`, `overflow-y: auto`).
- **<900px (HP / tablet portrait):** bottom tab bar tetap **5 menu** (**Kasir · Riwayat · Member · Barang · Lainnya**).
  - Tab **`Lainnya`** membuka bottom sheet `#panel.compact` berisi **Laporan** dan **Pengaturan** (otomatis tertutup saat layar diputar ke ≥900px).
  - Detail, form, dan keranjang berupa bottom sheet (bisa ditarik tutup).
  - Selektor navigasi wajib memakai spesifisitas `.nav .nav-desk` dan `.nav .nav-mob` agar menang atas `.nav button`.
- Tombol aksi cepat (**Tersimpan** di Kasir, **+** di Member, **Label rak / Markup massal / +** di Barang) berada di `<header>` sejajar judul, sehingga kolom cari tampil penuh 100% lebar.

## 3. Data (`items`, `members`, `hist`)
**Barang** `{id,n,c,code,u,t,modal,stok,min,arsip,rnd,lbl,pa,promo,log}`
- `u=[{l,n}]`: indeks 0 = satuan terkecil (`n=1`), sisanya kemasan (mis. Renceng 10, Dus 120).
- `t=[[minQty,hargaPerSatuan]]`: harga bertingkat berdasarkan **total satuan gabungan** (7 pcs + 1 renceng = 17 pcs).
- `promo={price,until}`, `lbl` = terakhir label dicetak, `pa` = terakhir harga berubah, `log` = pergerakan stok.

**Member** `{id,n,debt,wa,del}`

**Riwayat** `kind`: `jual`, `hutang` (bayar), `retur`, `batal`, `pulih`. Status `jual`: `ok`, `batal`, `sebagian`, `retur`.

**Invarian:** `id` = indeks array. Barang dan member **tidak pernah dihapus** (`arsip`/`del`). Riwayat tidak diubah, koreksi jadi entri baru. Stok, harga, dan qty selalu dalam satuan terkecil.

## 4. Aturan bisnis
- **Keranjang:** satu baris per barang. Kemasan hanya jalan pintas penambah qty, dikonversi otomatis (10 pcs = 1 renceng).
- **Harga:** `price(p,qty)` = `baseTier(p,qty)` dibatasi promo bila aktif. Boleh desimal (per gram), total baris dibulatkan ke rupiah.
- **Pembulatan bayar:** hanya tunai, ke Rp100 terdekat (50 naik). `#barTotal`, `#payAmt`, dan layar bayar QRIS menampilkan `rp(total)` apa adanya; pembulatan baru muncul di layar Tunai (`need()` → `#ptot` + baris `pembulatan ±Rp`). Jadi satu transaksi selalu satu angka dari keranjang sampai lunas.
- **Donasi:** sisa kembalian < Rp1.000 bisa didonasikan, default mati. Fisik donasi tetap masuk laci tunai dan diberi label jelas di Laporan.
- **Kurang bayar:** member → sisanya jadi hutang. Umum → tidak bisa konfirmasi.
- **Retur:** refund sesuai harga saat beli, mengurangi hutang transaksi itu dulu. Stok kembali hanya bila alasan "Salah beli".
- **Batalkan:** hanya hari ini dan belum ada retur, tanpa PIN. Bisa dipulihkan.
- **Member** berhutang tidak bisa dihapus. Pembayaran hutang di detail Member memotong `debtLeft` transaksi `jual` lama secara **FIFO** (paling lama dulu), tautan **`Lihat nota hutang`** melompat ke **Riwayat → Hutang** berdasarkan `lf.cust` (ID), dan form `medit` memberi peringatan halus bila ada nama kembar, serta konfirmasi perubahan belum disimpan (`#mdc`) seperti `#bdc`.
- **Barang:** harga jual = sumber kebenaran, markup = turunan dari modal. Pembulatan harga: Pas/50/100.
- **Satuan:** Pcs, Gram, Botol, Liter, Kustom.
- **Barcode:** opsional, unik, 1 barang = 1 barcode. Scan = +1 satuan terkecil. **Pencarian Kasir** mencocokkan nama maupun barcode saat mengetik. **Scan global** bekerja di halaman Kasir meski kolom cari tidak fokus (keyboard wedge: jeda ≤80 ms, diakhiri `Enter`, minimal 4 karakter, nonaktif saat sedang mengetik di input atau dialog terbuka).
- **Scan kamera (HP):** tombol ikon kamera di dalam `#q` (`.sw` + `.scanb`), **hanya muncul** bila `scanSupported()`: konteks aman (`isSecureContext`, jadi `file://`/`https`/`localhost`; `http://` LAN → tombol hilang), `'BarcodeDetector' in window`, `navigator.mediaDevices.getUserMedia`, dan `(pointer:coarse)`. Tanpa pustaka — `BarcodeDetector` native; Safari/iOS belum mendukungnya, jadi di sana tombol juga tidak tampil (dan tidak ada fallback lib). Sheet `#scanv` (`.sheet.has`, `#scrim4`) berisi `<video playsinline muted autoplay>` + bingkai `.sfrm` + baris pesan `.smsg`. `scanTick()` mendeteksi tiap 160 ms; `scanFound()` memakai `change(id,1,true)` (+ haptic 15 ms) dan **tidak** menutup sheet; kode yang sama diabaikan sampai hilang dari bingkai >500 ms (`sLast`/`sSeen`); kode tak dikenal → pesan `--warn` dan lanjut scan. Kamera ditolak/gagal → `#scanv.off` (kotak kamera disembunyikan) + pesan. `scanClose()` wajib `track.stop()` + `srcObject=null`; dipanggil dari `Selesai`, scrim, `Escape`, drag, dan `visibilitychange`; fokus balik ke `#qscan`. `activeDlg()` mengembalikan `#scanv` saat `sOn`.
- Stok boleh dijual melebihi catatan (hanya peringatan).
- **Edit stok** wajib pilih alasan.

## 5. Keputusan UX & Tampilan
- **Kasir:** tap kartu = tambah (tanpa ikon plus/minus). Lencana jumlah tampil per chip kemasan. Barang satuan `Gram` menampilkan akhiran `/g` saat mode gram dipilih.
  - **Chip kemasan (`pick`) tidak boleh nyangkut:** `clearPick()` di `finish()` dan `#clear`, `delete pick[id]` + `drawGrid()` saat baris keluar keranjang (`change` n≤0, `removeLine`), `delete pick[id]` saat item disimpan, `clearPick()` di `afterData()`. Kalau tidak, pilih `Karung` sekali → tap berikutnya menambah 5 kg.
  - **Kartu tanpa kemasan** menampilkan baris `.vs .vu` (`per kg`, `per pcs`) — kartu tetap setinggi kartu ber-chip, tidak ada rongga kosong.
  - **Placeholder `#q`:** `Cari atau scan barang` bila scan kamera didukung **atau** bukan `(pointer:coarse)` (desktop pakai barcode scanner HID/keyboard wedge, jadi kata scan tetap benar); di layar sentuh tanpa kamera → `Cari nama atau kode`.
  - **Chip nominal cepat di layar bayar:** `sug.slice(0,3)` + `.qk.fill button{flex:1 1 0}` → selalu satu baris 3 chip.
  - **Tinggi bottom sheet mengikuti isi** (`.sheet` tanpa `min-height`, `#panel` tanpa `height` tetap). Saat `.payv.show` / `.done.show` tampil di `#sheet` (atau `.done` di `#panel`), `@media (max-width:899px)` memasang `min-height:min(640px,88dvh)` lagi — tanpa itu layar bayar terpotong. `#scanv` tetap `height:88dvh`.
  - **Keranjang:** angka qty bisa diklik/diketik langsung (`.qi-c`, `min-width: 44px`, tanpa label satuan kecil di bawahnya karena `brk()` sudah tampil di baris kiri); `Enter`/`blur` menyimpan (nilai `0`/kosong menghapus + toast **Urungkan**), `Escape` membatalkan ketikan tanpa menutup sheet, peringatan stok muncul saat `focusout`. Khusus desktop (`@media (hover:hover) and (pointer:fine)`), tombol hapus cepat `×` (`.rm`) muncul saat hover/fokus tanpa menggeser layout; di HP tetap pakai *swipe left*. Petunjuk grosir proporsional (`nextTierHint`) tampil di `.sv` saat qty mencapai **`≥ 70%`** tier berikutnya dan harga tier tersebut lebih murah dari harga aktif (aman terhadap promo); saat sudah hemat (`pr < p0`), baris `Hemat` ikut menampilkan `(@Rp ...)`.
  - Chip **`Laris`** (di sebelah `Semua`): 12 barang aktif teratas berdasarkan **frekuensi muncul di transaksi `jual` non-`batal` dalam 30 hari terakhir** (bukan jumlah pcs). Urutan kartu di `Semua` dan kategori lain tetap stabil untuk memori otot.
  - **Promo & stok di kartu:** harga promo tampil berwarna token `--promo` (#C2410C terang / #FB923C gelap; `--accent` khusus link, fokus, dan aksi) dengan harga normal dicoret tipis (`<s>`). Harga normal di kartu memakai `--ink` 13px — hierarki lewat ukuran, bukan warna. Stok habis meredupkan kartu (`.card.out:not(.sel)`) + label `Habis`; stok menipis menampilkan `sisa N`.
- **Pilih member** di keranjang, bukan di layar bayar.
- **Tahan untuk aksi berisiko** (`holdBtn`, durasi bar tersinkron via `--hold-ms`, tanpa toast saat dilepas cepat): **`1,2 dtk`** (`HOLD`) untuk hapus member, batal, retur, arsip barang, dan markup massal; **`2 dtk`** (`HOLD_WIPE`) untuk kosongkan data contoh. Sisanya pakai toast "Urungkan".
- **Barang:** ketuk = detail (lihat saja), lalu Edit info / harga / stok terpisah. Barang baru = form bertab. Ada peringatan perubahan belum disimpan (`#bdc` otomatis tertutup saat input kembali diubah; tombol **Buang** memakai `.dng` + `.stat .sbtn:not(.pri)` berlatar `--surface` & garis `--line` agar jelas kontras, sekaligus merapikan tombol **Batal** impor JSON). Input promo memakai grid 2 kolom `.sg` dengan label visual **`Harga promo`** dan **`Berlaku sampai`**.
- **Riwayat:** cari + `Hari ini · Kemarin · Semua · Tanggal · Hutang`, tanpa sort. Chip `Hutang` menampilkan semua nota `jual` non-`batal` dengan `debtLeft > 0` lintas periode (ringkasan berubah menjadi `N nota belum lunas · Rp ...`). Mendukung filter `lf.cust` (ID member, bebas bentrok nama kembar) dengan tombol lepas `Nama ×`. Baris ringkasan `#lsum` menampilkan pecahan kas `Tunai · QRIS · Hutang · Donasi` sesuai filter aktif. Transaksi `jual` non-`batal` yang masih punya sisa hutang (`debtLeft > 0`) menampilkan **`−Rp ...`** berwarna `--warn` inline di sub-teks daftar.
- **Struk & Kirim WA:** `strukText(x)` menyusun nota teks polos (termasuk `Ref QRIS` bila ada, tanda minus `−` seragam) dan `waHref(x)` membuka `wa.me` langsung ke nomor member bila valid atau pemilih kontak bila Umum/tanpa nomor. Baris struk memakai `itRow()`: qty kemasan + total, lalu baris kecil `40 pcs @3.000` bila qty memuat kemasan (harga `@` selalu per satuan terkecil, jangan pernah ditempel ke string `1 dus`). `strukText` tetap tanpa `@`. Layar Struk menampilkan 2 kolom (`Kirim WA` | `Cetak`); detail Riwayat (`txd`) menampilkan `Kirim WA` | `Cetak ulang` sejajar di bawah tombol aksi.
- **Laporan:** filter `Hari ini · Kemarin · 7 hari · Bulan ini · Semua · Tanggal` (helper `inRange` bersama Riwayat; `max` tanggal diperbarui saat chip `Tanggal` diketuk). Menampilkan:
  - Omzet bersih & jumlah transaksi.
  - Estimasi laba kotor + margin % (berdasarkan `modal` saat ini; baris tanpa modal diberi catatan).
  - Rincian kas dari `sumTx()` (Tunai termasuk donasi bila ada, QRIS, bayar hutang diterima, hutang baru belum lunas, donasi receh, selisih pembulatan, retur, batal).
  - Posisi toko saat ini: total piutang aktif & nilai stok (modal).
  - 5 barang terlaris (berdasarkan omzet, klik baris ke detail barang `bdet`) + tombol **`Lihat semua (N)`** membuka panel `bestUI` (kolom cari `.search` + segmen **`Omzet · Transaksi`**). Daftar **Perlu kulakan** (`stok <= min`) punya tautan langsung ke **Barang → Menipis**.
  - Tombol **Salin ringkasan** (teks polos siap tempel ke WhatsApp).
- **Pengaturan:** poros tengah `max-width: 560px` di semua layar >560px (HP, iPad portrait, desktop). Kontrol langsung di atas `--bg` (`#pg-pengaturan .seg`, `.big`, `.sbtn:not(.pri)`, dan `#pg-laporan .sbtn:not(.pri)`) memakai latar `--surface` + garis tipis `--line`.
  - **Tampilan:** `Otomatis · Terang · Gelap` (`cfg.theme`, `data-theme`, token `--seg-on`, anti-flash `<script>` di `<head>`).
  - **Token terang bukan cerminan gelap:** `--bg #EAEDF2`, `--line rgba(26,29,38,.13)`, `--muted #5A6172`, `--accent #2F3FDA`, `--fill #E6E9F0` (latar semua kontrol inset: `.vs button`, `.seg`, `.step button`, `.stat`, `.big`, `.qi`, `.qi-c`, `.cust`, `.qk button`, `.sbtn`, `.fld`, `.pl`, `.amtbox input`, `.lunas`), `--sh: 0 1px 2px rgba(16,20,32,.05)` (dipakai `.card` & `.ph2` di depan ring: `box-shadow: var(--sh), 0 0 0 1px var(--line)`). Di gelap `--fill` = `--bg` dan `--sh` transparan, jadi tampilan gelap tidak berubah. Jangan kembali memakai `--bg` untuk kontrol di dalam `--surface` — di terang sumurnya 1.12:1 dan chip jadi tak terlihat.
  - **Ukuran font:** `Normal · Besar · Ekstra` (`cfg.font`, `data-font="lg|xl"`, `--fs: 1 | 1.13 | 1.25`). Struk dan label rak dikecualikan agar ukuran cetak tetap presisi.
  - **Toko:** Nama toko, Alamat (muncul di struk), Nama kasir (`cfg.store`, `cfg.addr`, `cfg.cashier`).
  - **Struk & Data:** Cetak otomatis, Ukuran kertas 58/80 mm, Ekspor/Impor JSON, Kosongkan data contoh (saat semua data kosong, otomatis berganti menjadi tombol **Muat data contoh** `#dld` yang menghapus kunci `kasir.v1.*` dan memuat ulang).
- **Label rak:** A4 Kecil/Sedang/Besar, roll 50×30 dan 40×30, Code 128. Grosir ditulis "Beli N+ pcs @harga". Harga coret **hanya** untuk promo.
- **Gerak:** ease-out kustom (`--out`, `--drawer`), tanpa ease-in, durasi pendek, aksi sering tanpa animasi masuk, dukung `prefers-reduced-motion`. Exit lebih cepat dari enter: `.payv` mobile keluar 160/180ms, masuk 200/260ms (desktop sudah 150/200 sejak awal). `.mrow .m:active{transform:scale(.99);background:var(--fill)}` — `button:active scale(.97)` bawaan terlalu berat untuk baris lebar; `prefers-reduced-motion` mematikan keduanya dan memakai `transform:translate(-50%,0)` untuk `.toast` (jangan `none`, toast lepas dari tengah). Feedback tambah qty = `pop()`: kelas `.bump` + `transition: transform 150ms` ke `scale(1.08)` lalu dilepas 150ms (transisi, bukan keyframe, supaya retarget saat tap beruntun) dan hanya di badge kartu — bukan `#count` di bar.
- **Ukuran & sentuh:** token `--tap: 44px` untuk `.chip`, `.seg button`, `.qk button`, `.x` (varian `:root[data-font]` memakai `min-height: var(--tap)`). Chip kemasan `.vs button` **bentuknya 36px** (label 12,5px) dan hit area 44px lewat `.vs button::after{top:0;bottom:-8px;left/right:-2px}` — di bawah 44px komposisinya berat murah, chip solid jadi lebih berat dari harga. `::after` tidak boleh pakai `top` negatif supaya tidak nabrak `.add`. Semua `<input>` ≥ 16px agar iOS tidak auto-zoom (`.qi-c`, `.qi`, `.dr input`). `--fs` ikut menskalakan badge angka (`.q`, `.cn`, `.dot`). `aria-modal` di `#panel` di-set per mode di `openPanel` (`false` saat `inpane`).

## 6. Penyimpanan
`localStorage` kunci `kasir.v1.{items,members,hist,holds,cart,lq,misc,meta}`, autosave 1,5 dtk. `Date` disimpan `{__d:iso}`. Ekspor/impor JSON `{app:'kasir',v:1,...}`.
- `cfg` di dalam `misc`: `{auto, paper, theme, font, store, addr, cashier}` (field baru wajib aman bila tidak ada di data lama).
- Data contoh di-seed di kode (**36 barang**, **12 member**, **36 riwayat** lintas 30 hari, **2 pesanan tersimpan**, `m.debt` disinkronkan persis dari jumlah `debtLeft` nota aktifnya, `holdBadge()` dipanggil saat startup), lalu ditimpa data tersimpan.

## 7. Peta kode utama
- `esc` (escape XSS) · `applyTheme` / `applyFont` / `applyStoreUI`
- `baseTier` / `price` / `cardPriceHTML` / `nextTierHint` / `brk` / `cnt` / `hotIds` (harga, kemasan, label kartu, Laris)
- `change` / `update` / `lines` / `finish` (keranjang)
- `confirmPay` (bayar)
- `openPanel` / `render` (satu `#panel` untuk semua detail & menu `more`; di desktop dipindah ke `.ph2`, mode `more` memakai `.compact`)
- `inRange` / `sumTx` / `logFilter` / `logUI` / `lapUI` / `bestUI` / `bestRowHTML` (Riwayat & Laporan)
- `strukText` / `waHref` / `strukHTML` (nota WA & struk) · `holdBtn` (`HOLD` / `HOLD_WIPE`) · `scanSupported` / `scanOpen` / `scanTick` / `scanFound` / `scanClose` (scan kamera)
- `cancelTx` / `applyRet`
- `bdetUI` / `beditUI` / `bvalid` / `bcalc` (barang)
- `lblHTML` / `lblPreview` (label rak)
- `show` (rute) · `flush` / `loadAll` / `applyData` / `afterData` (simpan)

## 8. Jebakan yang sudah pernah terjadi & perbaikan penting
- Variabel global `top` bentrok dengan `window.top` → seluruh script mati.
- `id` ganda (`bar`) menimpa tombol keranjang. Cek selalu ID statis unik.
- Margin negatif di daftar yang menggulir → bisa digeser horizontal di iPad.
- Grid tanpa `minmax(0,1fr)` → sheet meluber di HP.
- Flex menyusutkan nama di label (`flex:none`).
- Spesifisitas `.nav-desk`/`.nav-mob` kalah oleh `.nav button` → ketujuh menu sempat tampil semua (sudah diperbaiki ke `.nav .nav-desk` / `.nav .nav-mob`).
- Kontrol berlatar `--bg` di `#pg-pengaturan` / `#pg-laporan` menyatu tak terlihat di mode gelap → sudah dialihkan ke `--surface` + `--line` dan token `--seg-on`.
- Pembayaran hutang sempat membaca `#pseg2` (layar kasir) → sudah diperbaiki ke `#pseg`.
- Dead code sudah dibersihkan (`.sr`, `uPrice`, duplikasi `.lbp.roll .lb`, `.srow.stheme` → `.srow.s3`).
- `esc()` sudah diterapkan di seluruh render `innerHTML` dinamis.
- Focus trap `FOC` kini menyertakan `a[href]` agar tautan **Kirim WA** ikut dalam siklus fokus `Tab` di dialog.
- `.rm` ikut masuk ke `transform: none` pada `prefers-reduced-motion: reduce`.
- Listener `popstate` ditambahkan di sebelah `hashchange` agar tombol **Back** browser sinkron saat navigasi memakai `history.pushState` (dari Laporan/Member).
- Tombol Back Android dulu tidak menutup sheet/payv. Sekarang: `ovSync()` (dipanggil di `setOpen`, `setP`, `dlgSync`, `scanOpen`, `scanClose`) push `{ov:1}` selama `ovLive()` = `(isOpen&&!mq.matches)||(pOpen&&pModal)||payv.show||done.show||sOn`, lalu `history.back()` saat overlay tutup; `popstate` → `if(ovBack){ovBack=false;return} if(ovLive()){closeOverlays();ovSync();return} show(hash)`. `closeOverlays()` urut: scan → panel modal (`pOpen&&pModal`) → payv/done → sheet → panel pane. Jangan lupa `ovSync()` di fungsi tutup/buka overlay baru.
- **Entri `{ov}` basi** (gejala: Laporan/Pengaturan suka balik ke Kasir sendiri): `openPanel` mendorong entri `{ov}`, lalu `go()` mendorong entri `#laporan` di atasnya — entri `{ov}` lama tertinggal di stack. Saat overlay berikutnya ditutup, `history.back()` mendarat di entri lama itu (URL halaman sebelumnya) → `hashchange` → `show()` pindah halaman. Perbaikan: `ovClear()` (`history.replaceState(null,'')` bila `history.state.ov`) dipanggil di `go()` dan sebelum `history.pushState` pada navigasi `#riwayat`/`#barang`.
- **Balapan `history.back()` yang tertunda**: menutup overlay menjadwalkan `history.back()`, jadi `go()` yang dipanggil sesaat setelahnya (tap cepat: tutup sheet → Lainnya → Laporan) bisa keduluan `back()` yang mendarat setelah hash push → halaman balik. Perbaikan: `go()` menunda navigasi ke `ovGo` selama `ovBack` masih true; `popstate` yang menghabiskan `ovBack` menjalankan `go(ovGo)` (atau `ovSync()` bila tidak ada).
- `setP(false); go(d.mg)` di sheet **Lainnya** memicu `history.back()` dari `ovSync()` tepat sebelum hash push → halaman balik lagi ke asal. Urutan wajib: `go(d.mg); setP(false);` (hash push bikin `history.state` null sehingga `ovSync` tidak memanggil `back()`).
- **Batalkan transaksi wajib diblok bila `debtLeft < debt`** (member sudah mencicil hutang nota itu): `note().back = total - debt` cuma mengembalikan uang saat checkout, cicilan setelahnya hilang dan `m.debt` ikut 0. Guard di `canB` + hint `Hutang nota ini sudah dicicil — tidak bisa dibatalkan`, dan di awal `cancelTx()`.
- **Jangan biarkan state pointer nyangkut:** `sw` (swipe hapus baris) di-reset oleh `pointerup`/`pointercancel` di `window`, bukan di `<ul>` — kalau jari lepas di luar daftar, `pointerup` di `<ul>` tak pernah datang dan guard `if(sw)return` berikutnya mematikan swipe untuk selamanya. `drag()`/`holdBtn` aman karena `setPointerCapture` di `pointerdown`.
- **Panel pane tablet → layar <900:** `#panel` tinggal di dalam `.ph2` yang `display:none` di HP → detail hilang tapi `pOpen` masih true. `mq` change sekarang melepas `.inpane`, memindah `#panel` ke `body`, set `pModal=true`, lalu `setP(true)`.
- **State yang menunjuk data lama setelah impor/`wipe`:** `afterData()` membuang `lf.cust` bila member-nya tak ada (dulu: filter member nyangkut tanpa chip `×` → Riwayat kosong selamanya); `applyData()` meng-`null`-kan `holds[].cust` dan membuang `recents` yang member-nya hilang, serta `cart.clear()`/`lq.clear()` bila kunci itu tidak ada di berkas impor.
- Gesture: `drag()` wajib `if(d) return` + simpan/cek `e.pointerId` + damping `raw<0?raw*.15:raw` (tarik ke atas jadi karet). `sw` cek `e.pointerId` di `pointermove`/`swEnd`, dan `pointerdown` diabaikan bila `sw` masih hidup. Sheet scan pakai `drag(..., true)` supaya bisa ditarik juga di tablet ≥900px.
- `#sheet` bukan dialog di desktop: `sync()` mengatur `role` `dialog` (mobile, <900) ↔ `region` (desktop) selain `inert`; ditambah `addEventListener('resize', sync)` karena event media query bisa terlewat.
- Toast: timer berhenti saat `document.hidden` (sisa waktu disimpan di `tLeft`/`tEnd`) supaya undo 4 dtk tidak kedaluwarsa saat kasir pindah aplikasi.
- Robustness impor: `chooseImport` menolak berkas bila `items[i].id !== i` atau `members[i].id !== i` (`Berkas ditolak: id barang/member tidak sama dengan urutannya`); `bmkCalc`/markup massal melewati barang dengan `t[0][1] <= 0` (hindari `Infinity`); `doExport` memanggil `URL.revokeObjectURL` setelah 1 dtk.
- Menghapus `min-height` sheet sempat memotong `#payv` (`position:absolute;inset:0` di dalam `#sheet` yang `overflow:hidden`): layar bayar jadi 282px dan input uang hilang. Kembalikan tinggi saat `.payv.show`/`.done.show` lewat `:has()` di media <900px.
- Semua jenis entri `hist` (`jual`, `hutang`, `retur`, `batal`, `pulih`) menyimpan `cust` agar `waHref` dan filter tidak bergantung pada pencocokan nama.
- Modifier coret dulu bernama `.am.x` — bentrok dengan tombol ikon `.x` (40×40, `font-size: 22px`) sehingga nominal transaksi `batal` patah 2 baris. Sekarang `.am.canc`; `.x` hanya untuk tombol ikon.
- `#lsum`/Laporan: `tunai` dari `sumTx()` tidak memuat donasi — `lapUI` memakai `tunaiAll = tunai + don` untuk label `Tunai (termasuk donasi)`, dan baris `Donasi receh (bagian tunai)` adalah rinciannya (jangan dijumlah lagi).
- Chip filter yang aktif harus `scrollIntoView({inline:'center',block:'nearest'})` setelah lompatan terprogram (mis. `Lihat nota hutang`), kalau tidak chip `Hutang` tersembunyi di ujung baris.
- `#scrim3` onclick kini juga menutup `.done` (memanggil `finish()`), bukan cuma `payv`.
