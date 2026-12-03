# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

Yemek ve elinizin aynı karede olduğu bir fotoğrafı yükleyin; Gemini, el ölçülerinizi kullanarak porsiyon ve besin değerlerini tahmin eder.

## Özellikler

- Profilinize göre günlük kalori ve makro hedeflerini hesaplar
- El uzunluğu ve avuç içi genişliğini ölçek referansı olarak kullanır
- Yemek fotoğraflarını Gemini Vision ile analiz eder
- Öğünleri, günlük toplamları ve takvimi kaydeder
- Firebase yapılandırılmadığında tarayıcı depolamasını kullanır

## Yerelde çalıştırma

Proje klasöründe çalıştırın:

```bash
python3 -m http.server 8080
```

`http://localhost:8080` adresini açın. `index.html` doğrudan da açılabilir ancak yerel sunucu önerilir.

## Ücretsiz Gemini API kurulumu

1. [Google AI Studio](https://aistudio.google.com/app/apikey) üzerinden Gemini API anahtarı oluşturun.
2. Uygulamada **API & Local Setup** bölümünü açıp anahtarı kaydedin.
3. **Profile Setup** bölümünde profilinizi, el uzunluğunuzu ve avuç içi genişliğinizi cm olarak girin.
4. Yemek ve eliniz aynı fotoğraftayken yükleyip analiz edin.

Anahtar yalnızca bu tarayıcının localStorage alanında saklanır. Anahtarı `index.html` veya Git içine koymayın ya da paylaşılan bilgisayarda saklamayın.

## GitHub Pages ile yayımlama

`index.html` ve README dosyalarını varsayılan dala gönderin. **Settings → Pages** altında o dalın kök dizinini seçin. Her ziyaretçi kendi API anahtarını tarayıcısında ekler.

## Veri ve gizlilik

- Yerel modda veriler yalnızca bu tarayıcıda bulunur; site verileri silinirse kaldırılır.
- Ana ortam Firebase sağlarsa uygulama verileri Firebase'e kaydeder.
- Besin ve porsiyon sonuçları yapay zekâ tahminidir; tıbbi ya da profesyonel beslenme tavsiyesi değildir.
