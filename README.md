# Türkçe Konuşma Analizi

Mikrofondan alınan Türkçe konuşmayı metne dönüştüren ve ses ile metni ayrı ayrı analiz eden bir PyQt5 masaüstü prototipi. Arayüz transkripti, kelime sayısını, konu ve duygu sınıflandırmalarını, eğitimdeki kişiler arasından tahmin edilen konuşmacıyı gösterir.

## Nasıl çalışıyor?

| Bileşen | İşlev |
| --- | --- |
| Konuşmadan metne | SpeechRecognition, mikrofon kaydını Google konuşma tanıma servisine Türkçe olarak gönderir. |
| Metin analizi | Türkçe BERT metni duygu açısından sınıflandırır. BART-MNLI, önceden tanımlı konu başlıklarını sıralar. |
| Konuşmacı sınıflandırması | librosa ile MFCC, birinci ve ikinci derece farklar ve ortalama MFCC öznitelikleri çıkarılır. scikit-learn MLP, eğitimdeki konuşmacı sınıflarından birini tahmin eder. |
| Ses görselleştirme | Matplotlib ile dalga biçimi, histogram ve spektrogram gösterilir. |

## Dosyalar

- [final_yazilim_sinama.py](final_yazilim_sinama.py) masaüstü arayüzünü ve analiz akışını içerir.
- [ai_model.py](ai_model.py) MP3 kayıtlarını WAV parçalarına ayırır, ses özniteliklerini çıkarır ve MLP modelini eğitir.
- [tahmin_ayri.py](tahmin_ayri.py) konuşmacı tahminini ayrı bir arayüz eylemi olarak sunan sürümdür.
- [dosya_ile_tahmin.py](dosya_ile_tahmin.py) kayıtlı bir ses dosyası üzerinde konuşmacı tahminini dener.

## Yerel çalıştırma

Python ortamına PyQt5, SpeechRecognition, PyAudio, sounddevice, librosa, NumPy, Matplotlib, Transformers, PyTorch, scikit-learn ve joblib gerekir. Modeli yeniden eğitmek için etiketli konuşmacı kayıtları, pydub ve FFmpeg de gerekir.

Masaüstü uygulaması başlangıçta `mlp_modelv2.pkl` ve `label_encoder.pkl` dosyalarını yükler. Bu dosyalar depoda bulunmadığı için önce uyumlu modeli ve etiket kodlayıcısını hazırlayın, ardından [giriş dosyasındaki](final_yazilim_sinama.py) model yollarını kendi ortamınıza göre düzenleyin. Mikrofon erişimini açtıktan sonra uygulamayı başlatın.

```bash
python final_yazilim_sinama.py
```
