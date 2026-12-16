<div align="center">

<img src="docs/icon.svg" width="120" alt="YouTube Hide Ads">

# YouTube Hide Ads

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · **Bahasa Melayu**

**Modul Xposed yang membuang iklan daripada YouTube, dengan setiap keputusan ditulis dalam Brainfuck dan selebihnya dalam XAX.**

[![Release](https://img.shields.io/github/v/release/MrxSiN/YouTubeHideAds?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Downloads](https://img.shields.io/github/downloads/MrxSiN/YouTubeHideAds/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Android](https://img.shields.io/badge/Android-9.0%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](README.md#install)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=fff&style=for-the-badge)](https://github.com/sponsors/MrxSiN)

<img src="docs/images/settings-pages.png" width="720" alt="Menu tetapan, halaman pemain dan papan pemuka statistik">

</div>

## Ciri

- **Iklan dibuang sebelum dipaparkan:** iklan video dan Shorts, iklan suapan dan carian, promosi Premium dan skrin penuh (termasuk rak Premium dalam suapan Laman Utama). Tiada ruang kosong.
- **SponsorBlock terbina dalam**, dengan segmen berwarna pada bar kemajuan dan butang dalam pemain untuk langkau manual, mengundi dan menghantar segmen.
- **Pemain:** kelajuan dan kualiti lalai, bahasa sari kata pilihan, main di latar belakang, audio asal, ingat kedudukan siaran langsung, ketik untuk melompat ke kedudukan lain, ulang, butang kelajuan, dan kiraan Return YouTube Dislike.
- **Gerak isyarat:** leret untuk kecerahan di kiri dan kelantangan di kanan dalam skrin penuh, tidak pernah di atas sembang langsung, panel atau helaian Video lagi. Penunjuknya diletakkan seperti pada skrin 16:9, jauh daripada kamera lubang tebuk.
- **Suapan:** sembunyikan bahagian Shorts, siaran, pratonton, Playables dan saluran AI, senarai hitam saluran dan kata kunci, serta imej kecil DeArrow.
- **Shorts:** sembunyikan butang dan panel tertentu, sembunyikan siaran komuniti dalam pemain Shorts, dan langkau Shorts siaran langsung.
- **Tetapan gaya YouTube** di bawah **Anda → Tetapan → YouTube Hide Ads**, dalam bahasa YouTube (10 bahasa): rupanya sama seperti Tetapan YouTube sendiri, dengan satu halaman bagi setiap bahagian.
- **Statistik:** papan pemuka setempat bagi iklan yang dibuang (7 hari terakhir, mengikut jenis) dan masa yang dijimatkan oleh SponsorBlock. Tiada akaun, sejarah, ID video atau rangkaian.
- **Muat turun:** pilih kualiti (sehingga 4K) dan simpan terus ke `Download/YouTube`, atau serahkan kepada pengurus muat turun seperti 1DM bersama bunyi. Dalam YouTube Music, muat turun lagu dari menunya dan album dari halamannya, dalam apl atau sebagai M4A. Lihat [muat turun](docs/DOWNLOADS.md).

Tambahan baharu dimatikan secara lalai. Semua tetapan dan nilai lalainya disenaraikan dalam [dokumentasi](docs/README.md#settings-and-defaults).

**YouTube Music** (sejak 1.4.0), dengan halaman tetapannya sendiri di bawah **Akaun → Tetapan → YouTube Hide Ads**: menyembunyikan iklan, promosi Premium, [main balik latar belakang](docs/MUSIC_BACKGROUND_PLAYBACK.md), serta [audio eksklusif dan suis Audio/Video pilihan](docs/MUSIC_AUDIO_PLAYBACK.md). Kedua-dua apl juga ada [muat turun dalam apl dan luaran, dengan eksport](docs/DOWNLOADS.md) pilihan, dimatikan secara lalai. SponsorBlock untuk YouTube sahaja.

## Pemasangan

1. Dapatkan APK daripada [Releases](https://github.com/MrxSiN/YouTubeHideAds/releases) atau [modules.lsposed.org](https://modules.lsposed.org/module/io.github.mrxsin.youtubehideads).
2. Dayakan dalam [Vector](https://github.com/JingMatrix/Vector) atau LSPosed (libxposed API 102) dengan YouTube, dan YouTube Music jika mahu, dalam skop.
3. Paksa henti apl itu dan buka semula.

Memerlukan Android 9 atau lebih baharu pada arm64, dan root untuk rangka kerja. Modul itu sendiri tidak meminta sebarang kebenaran.

## Keserasian

| YouTube | Modul | Status |
|---|---|---|
| 21.49.127, YouTube Music 9.50.51 | 1.5.1 (build 171) | ✅ Berfungsi |
| 21.49.127, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Berfungsi |
| 21.47.483, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Berfungsi |
| 21.47.483, YouTube Music 9.47.52 | 1.4.4 (build 169) | ✅ Berfungsi |
| 21.47.483, YouTube Music 9.47.52 | 1.4.3 (build 168) | ✅ Berfungsi |
| 21.47.483, YouTube Music 9.47.52 | 1.4.2 (build 167) | ✅ Berfungsi |
| 21.45.88, YouTube Music 9.47.52 | 1.4.1 (build 166) | ✅ Berfungsi (pasang semula: kunci tandatangan baharu) |
| 21.45.88, YouTube Music 9.46.51 | 1.4.0 (build 165) | ✅ Berfungsi |
| 21.45.88 | 1.3.0 (build 157) | ✅ Berfungsi |
| 21.43.523 | 1.2.0 | ✅ Berfungsi |
| 21.42.243 | 1.1.0 | ✅ Berfungsi |

Diuji pada Pixel 8 Pro dan Pixel 11 Pro dengan Android 17 dan Vector 2.2. YouTube 21.49 tidak lagi mempunyai paparan tawaran Premium, jadi Keserasian & diagnostik memaparkan satu suis itu sebagai Tidak dikesan. YouTube menukar nama kelas dalamannya dalam kebanyakan
kemas kini. Modul menemui semula sasarannya mengikut strukturnya, dan mematikan sesuatu ciri daripada meneka
apabila tidak dapat. Sejarah: [log perubahan](CHANGELOG.md) · butiran: [keserasian](docs/COMPATIBILITY.md).

## Had yang diketahui

- Aplikasi penapis HTTPS seperti AdGuard boleh menyekat SponsorBlock, semakan kemas kini, kiraan dislike dan DeArrow; lihat [di bawah](README.md#sponsorblock-or-update-check-never-connects).
- DeArrow menggantikan imej kecil, bukan tajuk. Menu kelajuan YouTube sendiri masih menunjukkan 1x selepas kelajuan lalai dikenakan.
- Kualiti lalai pada data mudah alih, Shorts siaran langsung dan sekatan sari kata automatik belum diuji pada telefon.
- Disemak dalam tema gelap pada satu telefon sahaja.
- Free Download Manager menyimpan fail daripada **Muat turun dengan apl lain** sebagai `untitled.mp4`; 1DM dan **Simpan pada telefon** menggunakan tajuk video.

Semua yang diuji dan belum diuji: [liputan ciri](docs/FEATURE_COVERAGE.md).

## Penyelesaian masalah

| Masalah | Cuba |
|---|---|
| Tiada baris `YouTubeHideAds:` dalam log rangka kerja | Pastikan YouTube berada dalam skop, kemudian paksa hentikannya. |
| Suis suapan nampaknya diabaikan | Muat semula suapan. |
| Rosak selepas kemas kini YouTube | Gunakan **Perihal → Keserasian & diagnostik → Laporkan masalah**. |

### SponsorBlock atau semakan kemas kini tidak pernah bersambung

Ini juga meliputi kiraan dislike dan DeArrow. Log menunjukkan `NOT_ENOUGH_SCTS`. Aplikasi penapis HTTPS menandatangani semula sambungan, dan
semakan ketelusan sijil YouTube menolaknya. Dalam AdGuard, tambahkan ini pada **Penapisan HTTPS → Pengecualian**:
`sponsor.ajay.app`, `github.com`, `returnyoutubedislikeapi.com`, `dearrow-thumb.ajay.app`. Kemudian mulakan semula YouTube.

## Cara ia berfungsi

Brainfuck memutuskan dan XAX bertindak. Sembilan dasar Brainfuck memutuskan, sebagai contoh, sama ada sesuatu komponen ialah
iklan, sama ada sesuatu pencarian boleh melangkau segmen, atau sama ada sesuatu sentuhan ialah leretan. Dasar itu dikompil lebih awal ke
AArch64 oleh [BBC](https://github.com/MrxSiN/BBC). Cangkuk, penemuan, tetapan dan rangkaian ialah satu
stor [XAX](https://github.com/MrxSiN/XAX), dikompil ke DEX. Repositori ini tiada kod sumber aplikasi Java, Kotlin atau C.

[Seni bina](docs/ARCHITECTURE_BRAINFUCK_XAX.md) · [binaan](docs/BUILD.md) · [semua dokumentasi](docs/README.md) · [bukti](evidence/README.md)

## Sokongan

Jika modul ini berguna kepada anda, anda boleh [menaja pembangunannya](https://github.com/sponsors/MrxSiN).

## Penghargaan dan lesen

[DexKit](https://github.com/LuckyPray/DexKit), [libxposed](https://github.com/libxposed/api),
[Vector](https://github.com/JingMatrix/Vector), [SponsorBlock](https://sponsor.ajay.app),
[Return YouTube Dislike](https://returnyoutubedislike.com), [DeArrow](https://dearrow.ajay.app),
[AiSList](https://github.com/Override92/AiSList) (CC BY-NC 4.0, tidak disertakan), dan
[Morphe Patches](https://github.com/MorpheApp/morphe-patches), digunakan sebagai rujukan tingkah laku
([notis](LICENSES/Morphe-NOTICE.txt)).

GPL-3.0-or-later. Lihat [NOTICE](NOTICE) dan [asal usul upstream](docs/UPSTREAM_PROVENANCE.md).
Projek ini tidak berkaitan dengan Google atau YouTube.
