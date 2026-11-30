# Pemodelan dan Simulasi Dinamika Kendaraan Bermotor Roda Empat di Kabupaten Bandung

Tugas Pemodelan dan Simulasi (Dynamic System Modelling) menggunakan Python.

- Nama: Daegal Fauzan Kadafi
- NIM: 301240005
- Kelas: 5A

## Deskripsi
Model logistik dengan sinyal kontrol kebijakan untuk memprediksi jumlah kendaraan bermotor roda empat dan indeks kemacetan di Kabupaten Bandung:

dV/dt = (1 - u) * r * V * (1 - V/K)

- V(t): jumlah kendaraan (unit)
- K: daya tampung jalan (asumsi 2 x V tahun 2024 = 344.112)
- r: laju pertumbuhan (hasil fitting = 0,06256 per tahun)
- u: kebijakan pengendalian (0 = tanpa kebijakan, 0,3 = kebijakan mulai tahun ke-10)

Simulasi diselesaikan dengan SciPy (odeint) dan GEKKO, serta dihitung manual dengan metode Euler.

## Sumber Data
Dinas Perhubungan Kabupaten Bandung, Jumlah kendaraan bermotor (DISHUB/010), Satu Data Kabupaten Bandung:
https://satudata.bandungkab.go.id/dataset/DISHUB/jumlah-kendaraan-bermotor

## Isi Repositori
- `pemodelan_kendaraan.ipynb` : notebook (Google Colab)
- `kendaraan_kab_bandung.csv` : data yang sudah dibersihkan
- `gambar1_data_vs_model.png`, `gambar2_simulasi.png`, `gambar3_odeint_vs_gekko.png` : hasil grafik
- `requirements.txt` : pustaka yang dibutuhkan

## Cara Menjalankan
1. Buka notebook di Google Colab: [isi link Colab]
2. Jalankan semua sel (Runtime > Run all). Data dibuat otomatis oleh Sel 2.

Atau secara lokal: `pip install -r requirements.txt`, lalu buka notebook dengan Jupyter.

## Video Tutorial
[isi link YouTube]
