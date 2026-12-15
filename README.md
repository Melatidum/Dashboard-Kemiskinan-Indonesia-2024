# Dashboard Kemiskinan Indonesia 2024

Dashboard interaktif analisis kemiskinan kabupaten/kota di Indonesia menggunakan 12 variabel prediktor dan membandingkan OLS, Ridge, Lasso, serta SVR (RBF).

## Menjalankan secara lokal

1. Buat virtual environment (opsional tetapi disarankan).
2. Instal dependensi:

   ```bash
   pip install -r requirements.txt
   ```

3. Pastikan `app.py`, `Data_Kemiskinan.csv`, `logo_statistika.png`, dan `logo_itk.png` berada dalam folder yang sama.
4. Jalankan aplikasi:

   ```bash
   streamlit run app.py
   ```

## File utama

- `app.py`: kode aplikasi Streamlit.
- `Data_Kemiskinan.csv`: dataset 484 baris dan 15 kolom (Provinsi, Kab/Kota, Y, X1-X12).
- `requirements.txt`: pustaka Python yang dibutuhkan.
- `logo_statistika.png` dan `logo_itk.png`: logo pendukung tampilan.
