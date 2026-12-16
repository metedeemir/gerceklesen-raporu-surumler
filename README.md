<div align="center">

<img src="gorseller/simge.png" width="96" alt="Gerçekleşen Raporu simgesi">

# Gerçekleşen Raporu

TV reklam yayın verilerinden marka bazlı Excel raporu hazırlayan masaüstü programı.

[![Son sürüm](https://img.shields.io/github/v/release/metedeemir/gerceklesen-raporu-surumler?label=s%C3%BCr%C3%BCm&color=c73a36)](https://github.com/metedeemir/gerceklesen-raporu-surumler/releases/latest)
![macOS 12 ve üstü](https://img.shields.io/badge/macOS-12%2B-3a3d42)
![Windows 10 ve 11](https://img.shields.io/badge/Windows-10%20%7C%2011-3a3d42)

**[Son sürümü indir](https://github.com/metedeemir/gerceklesen-raporu-surumler/releases/latest)** · [Kurulum](#kurulum) · [Sürüm notları](https://github.com/metedeemir/gerceklesen-raporu-surumler/releases)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gorseller/raporlar-koyu.webp">
  <img src="gorseller/raporlar-acik.webp" alt="Yeni rapor ekranı: solda marka listesi, sağda seçili markanın saat ve kanal dağılımı">
</picture>

<sub>Görsellerdeki marka, kanal ve sayılar uydurmadır.</sub>

</div>

## Neler yapar

| Ekran | İşi |
|---|---|
| **Yeni rapor** | Günlük İnfo ve Adex Excel'lerinden seçilen markaların raporunu hazırlar |
| **Güncelle** | Eldeki rapora yalnızca yeni yayınları ekler; eski satırlara ve elle girilen fiyatlara dokunmaz |
| **Analiz** | Yayınları marka, kanal, program, sektör, gün ve saate göre süzer, gruplar |
| **Yeni marka** | Önceki günlerde görülmeyen ve ara verip dönen markaları bulur, Excel'e aktarır |
| **Rating** | 15 Min Report ve Adex'ten kanalların reytinglerini karşılaştırır |

Dosyanın türünü program kendisi anlar. Hazırladığı raporu kaydetmeden önce geri okuyup kaynakla karşılaştırır; fark varsa kaydetmez.

<table>
<tr>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gorseller/analiz-koyu.webp">
  <img src="gorseller/analiz-acik.webp" alt="Analiz ekranı: süzgeçler ve marka tablosu">
</picture>
</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gorseller/yeni-koyu.webp">
  <img src="gorseller/yeni-acik.webp" alt="Yeni marka ekranı: yeni markalar, kanalları ve reklam adetleri">
</picture>
</td>
</tr>
<tr>
<td align="center"><b>Analiz</b></td>
<td align="center"><b>Yeni marka</b></td>
</tr>
</table>

## Kurulum

Dosyalar [son sürüm sayfasının](https://github.com/metedeemir/gerceklesen-raporu-surumler/releases/latest) altındaki **Assets** bölümündedir.

| | İndirilecek dosya | Gereken sistem |
|---|---|---|
| **Mac** | `Gerceklesen-Raporu-…-mac.zip` | macOS 12 ve üstü, Apple çipi veya Intel |
| **Windows** | `Gerceklesen-Raporu-Setup-….exe` | Windows 10 veya 11, 64 bit |

**Mac**
1. Zip dosyasını aç, programı **Uygulamalar** klasörüne taşı.
2. Programı aç. macOS geliştiriciyi doğrulayamadığını söylerse **Sistem Ayarları → Gizlilik ve Güvenlik** bölümünden **Yine de Aç**'a bas.

**Windows**
1. `Setup` dosyasını çalıştır.
2. SmartScreen uyarısı çıkarsa **Ek bilgi → Yine de çalıştır**'a bas.

> [!NOTE]
> Bu uyarılar, programda Apple ve Microsoft'un ücretli geliştirici sertifikası olmadığı için çıkar. Programı yalnızca bu sayfadan indir.

## Güncelleme

Kurulu program yeni sürümü kendisi bulur ve haber verir. Elle bakmak için: **Dosyalar → Güncelleme ara**. İndirilen her güncellemenin imzası kurulmadan önce denetlenir.

## Gizlilik

Excel dosyaları yalnızca kendi bilgisayarında işlenir, hiçbir yere gönderilmez. Program internete yalnızca bu sayfadan güncelleme almak için bağlanır.

<sub>Bu depoda kurulum dosyaları bulunur, kaynak kodu yer almaz.</sub>
