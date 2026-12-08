# Kalkulator Penyetaraan & Elektrokimia Sel Kering

Repositori ini berisi aplikasi web sederhana berbasis HTML, CSS, dan JavaScript untuk menyetarakan koefisien reaksi sel kering secara otomatis, memverifikasi keseimbangan atom dan muatan, serta menghitung potensial sel standar dan Hukum Faraday.

## Fitur Utama

1. **Penyetaraan Otomatis Koefisien Reaksi Sel Kering**
   Menghitung koefisien reaksi setara berdasarkan faktor pengali stoikiometri yang dipilih (mendukung model reaksi sel kering Leclanché dan reaksi sel alkali sederhana), sekaligus menampilkan ringkasan setengah reaksi oksidasi-reduksi serta jumlah elektron yang dipertukarkan.

2. **Verifikator Keseimbangan Reaksi Sel Kering**
   Memeriksa kesetaraan jumlah atom (`Zn`, `Mn`, `N`, `H`, `O`) dan total muatan di ruas kiri serta ruas kanan untuk koefisien yang dimasukkan secara manual:
   $$\text{Zn} + 2\text{MnO}_2 + 2\text{NH}_4^+ \rightarrow \text{Zn}^{2+} + \text{Mn}_2\text{O}_3 + 2\text{NH}_3 + \text{H}_2\text{O}$$

3. **Kalkulator Potensial Sel Standar ($E^\circ_{\text{sel}}$)**
   Menghitung beda potensial sel menggunakan rumus:
   $$E^\circ_{\text{sel}} = E^\circ_{\text{katode}} - E^\circ_{\text{anode}}$$
   sekaligus menandai apakah reaksi berlangsung spontan ($E^\circ_{\text{sel}} > 0$).

4. **Kalkulator Hukum Faraday**
   Menghitung muatan listrik ($Q = I \cdot t$), jumlah mol elektron, dan perkiraan massa $\text{Zn}$ yang bereaksi:
   $$m = \frac{Ar \cdot I \cdot t}{n \cdot F}$$

## Cara Menjalankan

1. Unduh atau *clone* repositori ini.
2. Buka file `index.html` langsung di *browser* (Chrome, Edge, Firefox, atau Safari). Tidak perlu instalasi paket tambahan.

## Catatan Akademik

Nilai konstanta Faraday pada kalkulator menggunakan pembulatan standar $96.500\text{ C/mol}$. Nilai potensial reduksi standar ($E^\circ$) dapat disesuaikan dengan referensi tabel elektrokimia yang digunakan.
