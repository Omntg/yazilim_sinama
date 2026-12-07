# Türkçe Konuşma Analizi

Mikrofondan alınan Türkçe konuşmayı üç açıdan inceleyen bir PyQt5 masaüstü uygulaması. Konuşmanın metnini, metindeki konu ve duygu skorlarını ve eğitimde yer alan konuşmacılar arasından modelin tahminini gösterir.

**Teknolojiler** · Python · PyQt5 · SpeechRecognition · librosa · scikit-learn · Transformers · Matplotlib

## Mimari

```mermaid
flowchart LR
    mic["Mikrofon"] --> stt["Türkçe konuşma tanıma"]
    mic --> mfcc["librosa · MFCC"]
    stt --> nlp["BERT ve BART · metin analizi"]
    mfcc --> mlp["MLP · konuşmacı tahmini"]
    nlp --> ui["PyQt5 · sonuç ekranı"]
    mlp --> ui
```

Metin hattı transkripti ve sınıflandırma skorlarını üretir. Ses hattı, MFCC özniteliklerinden konuşmacı tahmini yapar. Dalga biçimi, histogram ve spektrogram ayrı bir arayüz eyleminden açılır.

## Kayıt ve analiz ne zaman çalışır?

- **Konuşmayı Kaydet** seçildiğinde uygulama mikrofondan bir konuşma alır. Google konuşma tanıma yanıtından transkript gelir. Aynı işlemde metinden kelime sayısı, konu ve duygu skorları çıkarılır. Ses kaydı, önceden eğitilmiş MLP’ye konuşmacı tahmini için verilir.
- **Histogram Göster** seçildiğinde uygulama ayrı bir ses kaydı alır. Matplotlib, bu kaydın dalga biçimini, genlik dağılımını ve spektrogramını açar.
- **Model eğitimi** ayrı çalışır. Etiketli kayıtlar değiştiğinde `ai_model.py` ile sınıflandırıcı yeniden eğitilebilir. Arayüz açılırken kayıtlı model ve etiket kodlayıcı yüklenir.

### Analiz bileşenleri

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

### Google Cloud deneyi

`experiments/sesMetinDegisimi.py` Google Application Default Credentials (ADC) kullanır. Yerel geliştirmede `gcloud auth application-default login` ile oturum açın veya Git dışında saklanan kimlik bilgisi dosyasının yolunu `GOOGLE_APPLICATION_CREDENTIALS` ortam değişkenine verin.
