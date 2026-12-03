# Video Animasi: Mekanisme Solusi, Dari Pasif Menjadi Proaktif

Video animasi untuk makalah revisi **Kelompok 2, Hukum Telematika Kelas E**, Fakultas Hukum Universitas Jember:
*Pertanggungjawaban Penyelenggara Sistem Elektronik Publik atas Keputusan Otomatis Penonaktifan Peserta PBI Jaminan Kesehatan pada Aplikasi Mobile JKN*.

Fokus: **mekanisme solusi** (Bagian 3.1 lima unsur perlindungan preventif, Bagian 3.2 jalur pemulihan hak, Bagian 4.2 rekomendasi). Durasi **3:35**.

## Berkas

| Berkas | Isi |
|---|---|
| `output/Video_Mekanisme_Solusi_Mobile_JKN.mp4` | **Video utama**: narasi, subtitle, musik latar (1920×1080, 30 fps) |
| `output/Video_Mekanisme_Solusi_Mobile_JKN_tanpa_suara.mp4` | Versi tanpa audio (subtitle tetap ada), untuk diisi suara sendiri |
| `NASKAH_VIDEO.md` | Narasi dan deskripsi visual per adegan, dengan penanda waktu |
| `src/solusi.html` | Sumber animasi (Canvas). Buka di peramban untuk pratinjau; `?t=60` membekukan pada detik ke-60 |
| `src/narasi.json` | Kalimat narasi: `sub` = subtitle, `tts` = ejaan fonetis untuk suara |
| `src/jadwal.js` | Jadwal adegan dan subtitle hasil `narasi.py` (dipakai pratinjau dan perekaman) |
| `src/narasi.py`, `src/render.js`, `src/musik_loop.py` | Pembuat suara (Piper TTS), perekam frame, dan musik latar sintetis bebas royalti |
| `src/fonts/` | Poppins (SIL Open Font License) |

## Tema visual (mengikuti poster kelompok)

| Unsur | Nilai |
|---|---|
| Latar isi | krem `#F7F9DA` |
| Kartu gelap / teks utama | hijau zaitun `#2F3B24` |
| Aksen | teal `#4C9B94`, kuning `#FFC52E` |
| Pembuka & penutup | gradasi teal-hijau dengan bunga kabur, seperti header poster |
| Huruf | Poppins (tebal untuk judul) |
| Ornamen | bintang kilau kuning, tokoh bergaya gambar garis, mockup ponsel "Mobile JKN" |

## Struktur video

| Waktu | Adegan |
|---|---|
| 0:00 | Pembuka: "Status PBI JK-mu nonaktif?" → "Dari pasif menjadi proaktif" |
| 0:12 | Latar masalah singkat (11 juta peserta, 12.262 pasien cuci darah) |
| 0:37 | Kerangka Hadjon: preventif vs represif + 4 dasar kewajiban pemberitahuan |
| 1:00 | Unsur 1: notifikasi aktif H-30 (pull → push) |
| 1:25 | Unsur 2: kanal alternatif (Mobile JKN, SMS, surat desa/kelurahan) |
| 1:42 | Unsur 3: pengecualian otomatis pasien katastropik via Sistem Penghubung Layanan Pemerintah |
| 2:00 | Unsur 4 & 5: peninjauan manusia, riwayat status & rekam jejak audit |
| 2:23 | Jalur pemulihan hak (reaktivasi → administratif → Ombudsman/KI → litigasi) |
| 3:04 | Empat rekomendasi |
| 3:21 | Penutup |

## Membuat ulang

Model suara: `vits-piper-id_ID-news_tts-medium` (rilis `tts-models` di GitHub k2-fsa/sherpa-onnx).

```bash
pip install piper-tts
python3 src/narasi.py <path>/id_ID-news_tts-medium.onnx kerja/ 0.82
python3 -c "import json;j=json.load(open('kerja/jadwal.json'));s=json.load(open('kerja/subtitle_waktu.json'));open('src/jadwal.js','w').write('window.JADWAL='+json.dumps(j)+';\nwindow.SUBS0='+json.dumps(s)+';\n')"
node src/render.js video output/_video.mp4 30 6
python3 src/musik_loop.py <durasi> kerja/musik.wav
ffmpeg -i output/_video.mp4 -i kerja/narasi.wav -i kerja/musik.wav \
  -filter_complex "[1]aresample=44100,apad[n];[2]volume=0.18[m];[n][m]amix=inputs=2:duration=longest:normalize=0,alimiter=limit=0.95[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -shortest output/Video_Mekanisme_Solusi_Mobile_JKN.mp4
```

Tampilan aplikasi dalam video hanya ilustrasi, bukan tampilan resmi Mobile JKN.
