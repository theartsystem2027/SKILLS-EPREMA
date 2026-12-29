# Peta menu ePREMA (akaun guru, versi SK)

URL relatif kepada `https://www.eprema.com.my/SK/`. Semuanya memerlukan sesi log masuk.

## Bar atas

| Menu | Halaman | Kegunaan |
|---|---|---|
| Laman Utama | `Default.asp` | Ringkasan RPH, senarai subjek untuk tambah RPH, buletin, takwim |
| Kalendar | `CalenderYear.asp` | Kalendar ikut bulan dan tahun |
| Jadual Waktu | `TimeTableList.asp` | Jadual waktu guru ikut sesi dan status |
| Kata Laluan | `ChangePass.asp` | Tukar kata laluan (pengguna isi sendiri) |
| Selenggaraan | `GeneralPara.asp?menuflt=0` | Tetapan dan data sekolah |
| Keluar | `Logoff.asp` | Log keluar |

## Rekod Pengajaran & Lain-lain

**Pendaftaran Subjek**

| Menu | Halaman |
|---|---|
| Daftar Subjek | `ListMaster.asp?menuFlt=0&sFile=10` |

**Pengajaran Harian**

| Menu | Halaman |
|---|---|
| Tambah - RPH | `Default.asp` |
| Tambah - RPH Cuti dan Lain-Lain | `TeachingRecCommon.asp?MenuFlt=1` |
| Edit/Cetak | `ListMaster.asp?menuFlt=1&sFile=2&ListType=1` |
| Rekod Belum Dihantar | `ListMaster.asp?menuFlt=1&sFile=2&ListType=2` |
| Rekod Belum Disahkan | `ListMaster.asp?menuFlt=1&sFile=2&ListType=3` |
| Impak/Refleksi Belum Disediakan | `ListMaster.asp?menuFlt=1&sFile=12` |
| Tambah baik RPH | `ListMaster.asp?menuFlt=1&sFile=13` |
| Kongsi RPH Untuk Guru Relief | `ListMaster.asp?menuFlt=1&sFile=14` |
| Rekod Pencerapan | `ListMaster.asp?menuFlt=1&sFile=2&ListType=5` |
| Cetak Senarai Rekod | `TeachingRecReport.asp?menuFlt=1&Task=1` |
| Cetak Rekod - Sehari | `TeachingRecPrintDaily.asp?menuFlt=1&Task=1` |
| Cetak Rekod - Seminggu | `TeachingRecPrintWeekly.asp?menuFlt=1&Task=1` |
| Std Kandungan & Pembelajaran | `ListMaster.asp?menuFlt=1&sFile=7&Task=1` |
| Tambah Templet | `AddTemplate.asp?menuFlt=1` |
| Senarai Templet | `ListMaster.asp?menuFlt=1&sFile=3` |
| RPH Sekolah Lama: Cari Rekod | `ListMaster.asp?menuFlt=1&sFile=16` |

**Rekod Aktiviti Perhimpunan**

| Menu | Halaman |
|---|---|
| Tambah/Edit/Cetak Rekod | `ListMaster.asp?menuFlt=2&sFile=68&ListType=1` |
| Rekod Belum Dihantar | `ListMaster.asp?menuFlt=2&sFile=68&ListType=2` |
| Rekod Belum Disahkan | `ListMaster.asp?menuFlt=2&sFile=68&ListType=3` |
| Cari Rekod | `ListMaster.asp?menuFlt=2&sFile=8&RPHType=5&SearchType=5` |

**Rekod Aktiviti / Program / Tugasan**

| Menu | Halaman |
|---|---|
| Tambah/Edit/Cetak Rekod | `ListMaster.asp?menuFlt=3&sFile=62&ListType=1` |
| Rekod Belum Dihantar | `ListMaster.asp?menuFlt=3&sFile=62&ListType=2` |
| Rekod Belum Disahkan | `ListMaster.asp?menuFlt=3&sFile=62&ListType=3` |
| Cetakan Bulanan | `TeacherActivityRecMonthly.asp?Task=1&menuFlt=3` |

**Rekod Kelas Relief**

| Menu | Halaman |
|---|---|
| Tambah/Edit/Cetak Rekod | `ListMaster.asp?menuFlt=4&sFile=72&ListType=1` |
| Rekod Belum Dihantar | `ListMaster.asp?menuFlt=4&sFile=72&ListType=2` |
| Rekod Belum Disahkan | `ListMaster.asp?menuFlt=4&sFile=72&ListType=3` |
| RPH Kelas Relief | `ListMaster.asp?menuFlt=4&sFile=15` |
| Cetakan Senarai Rekod | `ReliefRecReport.asp?menuFlt=4` |

## Lain-lain Maklumat

| Menu | Halaman |
|---|---|
| Dokumen Umum | `CommonDoc.asp?menuFlt=6&ListTask=0` |
| Surat Pekeliling | `CommonDoc.asp?menuFlt=6&ListTask=1` |
| Lain-lain Dokumen | `CommonDoc.asp?menuFlt=6&ListTask=2` |
| Fail Sekolah | `ShareLinkList.asp?menuFlt=7&Task=3&ListType=3` |
| Fail Guru | `ShareLinkList.asp?menuFlt=7&Task=4&ListType=4` |
| Fail Saya | `ShareLinkList.asp?menuFlt=7&Task=1&ListType=1` |

## Selenggaraan

| Kumpulan | Menu | Halaman |
|---|---|---|
| Selenggara Data Umum | Maklumat Sekolah | `GeneralPara.asp?menuFlt=0` |
| | Takwim | `YearlyPlanList.asp?menuFlt=0` |
| | Pengumuman | `Announcement.asp?menuFlt=0` |
| | Buletin | `BulletinList.asp?menuFlt=0` |
| | Logo Sekolah | `ScUploadFiles.asp?menuFlt=0&Task=10&EditTask=YES` |
| Rancangan Pengajaran Tahunan | Muat Naik RPT - Aliran Perdana | `YPUploadList.asp?menuFlt=1` |
| | Muat Naik RPT - Prasekolah | `YpUploadListPS.asp?menuFlt=1` |
| Muat Naik & Muat Turun Fail | Perkongsian Fail Sekolah | `ShareLinkList.asp?menuFlt=2&Task=2&ListType=2` |
| | Fail Meja Bantuan | `ShareLinkListAdmin.asp?menuFlt=2` |
| | Arkib RPH (html) | `RPHArchiveWeekly.asp?menuFlt=2` |
| | Lain-lain Fail | `DownloadFile.asp?menuFlt=2` |

Menu "Bina Masa Jadual Waktu" disebut dalam makluman log masuk untuk penyelaras, tetapi tidak kelihatan pada akaun guru yang dikaji.
