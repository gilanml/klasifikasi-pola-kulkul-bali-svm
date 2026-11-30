# Klasifikasi Pola Ketukan Kulkul Bali

Model klasifikasi tiga pola ketukan Kulkul Bali, yaitu **bulus** (tanda bahaya), **ngayah** (rapat atau gotong royong), dan **seda** (berita duka), menggunakan MFCC dan *Support Vector Machine* (SVM). Model diuji lintas daerah, yaitu setiap kabupaten/kota diuji oleh model yang tidak dilatih dengan data dari daerah tersebut.

## Hasil pengujian lintas daerah

Data: 1.663 rekaman dari 69 desa adat di sembilan kabupaten/kota, durasi 20 detik.

| Representasi | Accuracy | Precision | Recall | F1-score macro | F1 antarfold | F1 terendah |
|---|---|---|---|---|---|---|
| Waveform | 0,675 | 0,675 | 0,676 | 0,672 | 0,719 ± 0,090 | 0,591 (Gianyar) |
| STFT | 0,768 | 0,777 | 0,770 | 0,772 | 0,822 ± 0,072 | 0,680 (Gianyar) |
| Mel-spectrogram | 0,768 | 0,775 | 0,770 | 0,772 | 0,823 ± 0,094 | 0,674 (Gianyar) |
| MFCC | 0,780 | 0,786 | 0,782 | 0,784 | 0,818 ± 0,075 | 0,683 (Gianyar) |

*Waveform* berbeda signifikan dari ketiga representasi lainnya (uji Friedman dan Nemenyi), sedangkan STFT, *Mel-spectrogram*, dan MFCC tidak berbeda signifikan.

| Percobaan (F1-score macro) | Waveform | STFT | Mel-spectrogram | MFCC |
|---|---|---|---|---|
| Pengujian utama, 20 detik | 0,672 | 0,772 | 0,772 | 0,784 |
| Pengujian fitur ritme, 20 detik | 0,746 | 0,774 | 0,799 | 0,781 |
| 16 detik | 0,671 | 0,764 | 0,752 | 0,769 |
| 30 detik | 0,668 | 0,770 | 0,765 | 0,779 |
| Setelan SVM bawaan, sama pada semua kabupaten/kota | 0,679 | 0,698 | 0,723 | 0,772 |
| Satu setelan SVM terpilih, sama pada semua kabupaten/kota | 0,670 | 0,777 | 0,774 | 0,790 |

## Model yang disertakan

| Bagian | Keterangan |
|---|---|
| Berkas | `model/kulkul_mfcc_svm.joblib` (`Pipeline` berisi `StandardScaler` dan `SVC`) |
| Fitur | MFCC, 78 fitur (13 koefisien, delta, delta-delta; rata-rata dan simpangan baku) |
| Parameter SVM | kernel rbf, C = 100, gamma = 0,001 |
| Data latih | seluruh 1.663 rekaman |
| Rincian | `model/info_model.json` |

Nilai kinerja pada README ini berasal dari pengujian lintas daerah (kabupaten/kota yang diuji tidak ikut dilatih), **bukan** skor model akhir pada data latihnya.

## Isi folder

| Berkas | Isi |
|---|---|
| `fungsi.ipynb` | Pengaturan dan fungsi bersama (dipanggil notebook lain dengan `%run`) |
| `prapemrosesan_dan_ekstraksi_fitur.ipynb` | Prapemrosesan dan ekstraksi *waveform*, STFT, *Mel-spectrogram*, MFCC, dan fitur ritme |
| `pelatihan_dan_pengujian.ipynb` | Pelatihan dan pengujian utama serta fitur ritme, waktu pelatihan, dan *confusion matrix* |
| `percobaan_durasi.ipynb` | Percobaan durasi 16 dan 30 detik |
| `percobaan_parameter_sama.ipynb` | Satu setelan SVM untuk semua kabupaten/kota dibandingkan setelan per *fold* |
| `uji_statistik.ipynb` | Uji Friedman, Nemenyi, Wilcoxon, dan McNemar |
| `visualisasi_pelatihan.ipynb` | Peta *grid search*, kurva *precision*, *recall*, F1, dan *loss*, garis pemisah SVM |
| `model_akhir.ipynb` | Pelatihan dan penyimpanan model akhir |
| `split_data_acak.ipynb` | SVM dengan *split data* acak 80/20 sebagai pembanding |
| `data_uji_akhir.ipynb` | 20% data disisihkan, *nested cross-validation* pada 80% data, lalu pengujian pada data yang disisihkan |
| `prediksi.ipynb` | Prediksi rekaman baru |
| `hasil/` | Ringkasan hasil, prediksi, log pelatihan, dan gambar |
| `model/` | Model akhir |

## Menjalankan

1. Pasang Python 3.12 dan pustaka: `pip install -r requirements.txt`
2. Susun data seperti `dataset/<kabupaten>/<desa>/<kelas>/<berkas>.wav`, atau atur lokasi data lewat variabel lingkungan `KULKUL_DATA`.
3. Jalankan notebook sesuai urutan pada tabel di atas. `uji_statistik`, `visualisasi_pelatihan`, dan `model_akhir` memakai hasil `pelatihan_dan_pengujian` dan `percobaan_durasi`.

## Memprediksi rekaman baru

Data latih tidak diperlukan. Buka `prediksi.ipynb`, isi `BERKAS` dengan lokasi berkas `.wav`, lalu jalankan seluruh sel.

## Batasan

- Rekaman audio tidak disertakan.
- Model hanya mengenali tiga pola dan selalu memberikan salah satu dari ketiganya, termasuk untuk suara yang bukan Kulkul.
- Kinerja berbeda antardaerah. F1 terendah MFCC adalah 0,683 (Gianyar) dan rata-ratanya 0,818.
- *Ngayah* dan *seda* paling sering tertukar karena jumlah ketukannya berdekatan.
