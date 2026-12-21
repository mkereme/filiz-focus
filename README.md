# Filiz – odak bahçesi

Bilgisayar için bir odak zamanlayıcısı. Bir süre seçip fidan dikersin; odaklandıkça büyür ve ağaç olur. Bu pencereden izin süresinden uzun ayrılırsan fidan kurur. Yetişen ve kuruyan bütün fidanlar bahçende birikir.

![Filiz: odak sırasında büyüyen kiraz fidanı, günlük istatistikler ve bahçe](docs/screenshot.png)

*Ekran görüntüsündeki oturumlar örnek veridir.*

## Özellikler

- 10–120 dakika arası süre (25 / 45 / 60 / 90 hazır seçenekler)
- Dört bitki: meşe ve çam baştan açık; kiraz 120, kaktüs 300 toplam dakikada açılır
- Konu etiketi: Ders, İş, Okuma, Kodlama, Diğer
- Pencereden ayrılma izni: 5 sn (katı), 15 sn (normal), 1 dk (esnek)
- Oturum sonrası 5 dakikalık mola
- Bugün, son 7 gün, seri ve başarı oranı; günlere ve konulara göre çubuk grafikler
- Bahçe görünümü: bugün / bu hafta / tümü

## Çalıştırma

Tek bir dosyadır, kurulum gerektirmez: `index.html` dosyasını tarayıcıda açman yeterli. GitHub Pages ile de yayınlanabilir.

Tarayıcıda açıldığında oturumlar o tarayıcının `localStorage` alanında tutulur. Claude içinde artifact olarak açıldığında oturumlar Claude hesabına kaydedilir; Claude masaüstü uygulamasından "Install as app" ile kurulduğunda Windows bildirimleri ve sistem tepsisinde kalan süre de çalışır.

## Sınırlar

Uygulama yalnızca kendi penceresinden (ya da sekmesinden) ayrıldığını algılayabilir; hangi uygulamaya geçtiğini bilemez, bu yüzden izinli uygulama listesi yoktur.
