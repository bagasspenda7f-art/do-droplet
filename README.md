# DigitalOcean Droplet Limit Checker

Cek batas droplet akun DigitalOcean (**3** atau **10**) hanya dengan API token, tanpa login.

Skrip memanggil `GET /v2/account` dan membaca field `droplet_limit`, lalu menghitung droplet yang sedang aktif lewat `GET /v2/droplets`.

## Fitur

- Tanpa dependensi, hanya Python 3.7+ (library bawaan)
- Cek banyak token sekaligus (multi-thread)
- Output tabel di terminal, opsional ekspor ke CSV
- Token dimasking di output

## Pemakaian

```bash
git clone https://github.com/bagasspenda7f-art/do-droplet-checker.git
cd do-droplet-checker

# satu atau beberapa token
python do_check.py dop_v1_xxxxxxxx

# dari environment variable
DO_TOKEN=dop_v1_xxxxxxxx python do_check.py

# dari file (satu token per baris)
cp tokens.example.txt tokens.txt
python do_check.py -f tokens.txt

# simpan ke CSV
python do_check.py -f tokens.txt -o hasil.csv
```

Opsi: `-f/--file`, `-o/--out`, `-t/--threads` (default 5).

## Contoh output

```
TOKEN           KATEGORI        LIMIT  AKTIF  STATUS    EMAIL / ERROR
--------------------------------------------------------------------------------
dop_v1...a1b2   10 DROPLETS     10     2      active    user@mail.com
dop_v1...c3d4   3 DROPLETS      3      0      active    foo@mail.com
dop_v1...e5f6   -               -             token tidak valid / dicabut
```

## Membuat API token

DigitalOcean Control Panel → API → Generate New Token. Scope **read** sudah cukup.

## Keamanan

- Jangan commit token. `tokens.txt`, `.env`, dan `*.csv` sudah ada di `.gitignore`.
- Gunakan hanya untuk akun dan token milik Anda sendiri atau yang Anda berwenang mengaksesnya.
- Error `429` berarti rate limit, kurangi dengan `-t 2`.

## Lisensi

MIT

## Versi Website (GitHub Pages)

Repo ini juga berisi `index.html` — halaman web statis yang bisa langsung diaktifkan lewat GitHub Pages, tanpa server.

**Cara mengaktifkan:**
1. Push repo ini ke GitHub (lihat langkah di atas).
2. Buka repo di GitHub → **Settings** → **Pages**.
3. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit, lalu situs akan aktif di:
   `https://bagasspenda7f-art.github.io/do-droplet-checker/`

**Cara pakai:**
- Buka situsnya, tempel API token di kotak teks (satu token per baris untuk cek banyak akun sekaligus).
- Klik **Cek Sekarang**.
- Token dikirim langsung dari browser Anda ke `api.digitalocean.com` — tidak melewati atau tersimpan di server mana pun.

**Jika muncul error CORS:**
DigitalOcean API mungkin tidak mengizinkan permintaan langsung dari browser. Jika ini terjadi, halaman akan menampilkan pesan "Gagal menghubungi API (kemungkinan diblokir CORS)". Solusinya perlu proxy kecil (misalnya Cloudflare Worker gratis) yang meneruskan permintaan ke DigitalOcean API — beri tahu saya jika ini terjadi dan saya bantu buatkan proxy-nya.

**Peringatan keamanan:** halaman ini murni berjalan di browser (client-side). Siapa pun yang membuka situs publik ini bisa memasukkan token mereka sendiri dengan aman (token tidak terkirim ke Anda), tapi jangan pernah membagikan token Anda sendiri ke orang lain atau menempelkannya di situs milik orang lain.
