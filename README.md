# Türkçe Konuşma Analizi

| Başlık | Açıklama |
| --- | --- |
| **Projenin amacı** | Türkçe bir konuşmanın içeriğini ve ses özelliklerini tek masaüstü arayüzünde incelemek. |
| **Ne yapar?** | Mikrofon kaydından transkript, kelime sayısı, konu ve duygu sınıfları, konuşmacı tahmini ve ses grafikleri üretir. |
| **Kullanılan teknolojiler** | Python, PyQt5, SpeechRecognition, librosa, scikit-learn, Hugging Face Transformers, Matplotlib |

## Mimari

Mikrofon kaydı → Google konuşma tanıma → BERT duygu analizi ve BART konu sınıflandırması. Ses verisi ayrıca librosa ile özniteliklere dönüştürülür ve MLP sınıflandırıcısına verilir. PyQt5 iki akışın sonuçlarını aynı pencerede gösterir.

## Nasıl çalışıyor?

| Bileşen | İşlev |
| --- | --- |
| Konuşmadan metne | SpeechRecognition, mikrofon kaydını Google konuşma tanıma servisine Türkçe olarak gönderir. |
| Metin analizi | Türkçe BERT metni duygu açısından sınıflandırır. BART-MNLI, önceden tanımlı konu başlıklarını sıralar. |
| Konuşmacı sınıflandırması | librosa ile MFCC, birinci ve ikinci derece farklar ve ortalama MFCC öznitelikleri çıkarılır. scikit-learn MLP, eğitimdeki konuşmacı sınıflarından birini tahmin eder. |
| Ses görselleştirme | Matplotlib ile dalga biçimi, histogram ve spektrogram gösterilir. |

## Dosyalar

Ana masaüstü uygulaması ve eğitim betiği kök dizinde, bağımsız ses ve metin denemeleri `experiments/` dizininde yer alır. Betikleri repo kökünden çalıştırın.

- [final_yazilim_sinama.py](final_yazilim_sinama.py) masaüstü arayüzünü ve analiz akışını içerir.
- [ai_model.py](ai_model.py) MP3 kayıtlarını WAV parçalarına ayırır, ses özniteliklerini çıkarır ve MLP modelini eğitir.
- [tahmin_ayri.py](tahmin_ayri.py) konuşmacı tahminini ayrı bir arayüz eylemi olarak sunan sürümdür.
- [dosya_ile_tahmin.py](experiments/dosya_ile_tahmin.py) kayıtlı bir ses dosyası üzerinde konuşmacı tahminini dener.

## Uygulama çıktıları

| Arayüz | Gösterilen sonuç |
| --- | --- |
| Konuşma analizi | Transkript, kelime sayısı, tahmin edilen konuşmacı ve metin sınıflandırma skorları |
| Ses analizi | Dalga biçimi sinyalin zamana göre değişimini, histogram genlik dağılımını, spektrogram frekansların zamana göre dağılımını gösterir. |

Bu çıktılar mikrofon kaydı sırasında [masaüstü uygulamasında](final_yazilim_sinama.py) oluşturulur. Depoda kayıtlı bir analiz oturumu bulunmuyor.

## Yerel çalıştırma

Python ortamına PyQt5, SpeechRecognition, PyAudio, sounddevice, librosa, NumPy, Matplotlib, Transformers, PyTorch, scikit-learn ve joblib gerekir. Modeli yeniden eğitmek için etiketli konuşmacı kayıtları, pydub ve FFmpeg de gerekir.

Masaüstü uygulaması başlangıçta `mlp_modelv2.pkl` ve `label_encoder.pkl` dosyalarını yükler. Bu dosyalar depoda bulunmadığı için önce uyumlu modeli ve etiket kodlayıcısını hazırlayın, ardından [giriş dosyasındaki](final_yazilim_sinama.py) model yollarını kendi ortamınıza göre düzenleyin. Mikrofon erişimini açtıktan sonra uygulamayı başlatın.

```bash
python final_yazilim_sinama.py
```
