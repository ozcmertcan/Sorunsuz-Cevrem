# Sorunsuz Çevrem

**Vatandaşın bildirdiği çevre sorununu belediyenin çözüm süreciyle buluşturan harita tabanlı web uygulaması.**

Mertcan Özcan · Gülüç Belediyesi · [Canlı uygulama](https://sorunsuzcevrem.com)

![Sorunsuz Çevrem giriş ekranı ve Gülüç manzarası](gorseller/giris-ekrani.jpg)

## Bildirimden çözüme

Mahallede taşan bir çöp konteyneri, bozuk sokak aydınlatması veya su kaçağı gören vatandaş, sorunun yerini haritada işaretleyip açıklama ve isteğe bağlı fotoğraf ekleyebiliyor. Belediye personeli aynı bildirimi haritada ve bildirim listesinde görüyor, ayrıntısını inceleyip çözüm tamamlandığında kaydı kapatabiliyor. Vatandaş da açık ve çözülen bildirimleri uygulamadan takip edebiliyor.

![Sorunsuz Çevrem vatandaş ekranında Gülüç haritası ve sorun bildirme düğmesi](gorseller/vatandas-haritasi.jpg)

| Vatandaşın bildirim formu | Belediye personelinin paneli |
| --- | --- |
| ![Konum, sorun türü, açıklama ve fotoğraf alanları](gorseller/bildirim-formu.jpg) | ![Harita, bildirim ayrıntısı ve açık ve çözülen kayıt listeleri](gorseller/belediye-paneli.jpg) |
| Konumu seçer, sorun türünü belirtir ve bildirimi gönderir. | Bildirimi inceler, açık ve çözülen kayıtları takip eder. |

## Yapay zekâ destekli içerik denetimi

Bildirim gönderilirken arka planda çalışan yapay zeka modeli, bildirim metnini ve eklenen fotoğrafları içerik kuralları açısından değerlendiriyor. Bu kontrol, bildirim kaydedilmeden önce sunucu tarafında yapılıyor.

## Projede ne yaptım ?

- Vatandaşın bildirim oluşturduğu ve belediye personelinin bildirimi yönettiği ekranları geliştirdim.

- Kayıt akışına e-posta kodu ve belediyenin Corvass SMS hizmetiyle telefon doğrulamasını entegre ettim.

- Uygulamayı Cloudflare üzerinden yayımladım ve Supabase altyapısını kullanarak belediyenin kendi sunucularında veritabanını devreye aldım.

## Teknik yapı

| Bileşen | Projedeki görevi |
| --- | --- |
| JavaScript, HTML ve CSS | Harita, bildirim formu ve rol bazlı ekranlar |
| Supabase ve TypeScript Edge Functions | Veri, kimlik doğrulama ve sunucu tarafı işlemler |
| Corvass ve e-posta | Kayıt sırasında telefon ve e-posta doğrulaması |
| Google Gemini | Bildirim metni ve fotoğraflarında içerik denetimi |
| Cloudflare | Web arayüzünün yayını ve belediye ortamındaki servise bağlantı |

**Geliştirici:** Mertcan Özcan

## Basında ve kurum duyurularında

22 Aralık 2026’da Gülüç Belediyesi projeyi duyurdu ve vatandaşlar için bir kullanım rehberi yayımladı.

- **Gülüç Belediyesi** · [Projenin yayına çıkışı ve geliştirme ekibi](https://www.guluc.bel.tr/portal/sorunsuz-cevrem-projesi-yayinda)
- **Karadeniz Ereğli Meslek Yüksekokulu** · [Yapay Zekâ Destekli Dijital Belediyecilik Uygulaması Hayata Geçti!](https://emyo.beun.edu.tr/haberler/yapay-zek-destekli-dijital-belediyecilik-uygulamasi-hayata-gecti.html)
- **Ereğli Haber Hayat** · [Gülüç’te mahalle sorunları dijital ortamda bildirilecek](https://haberhayat.net/gulucte-mahalle-sorunlari-dijital-ortamda-bildirilecek/)
- **Gündem Gazetesi** · [Gülüç Belediyesi’nden dijital belediyecilikte yeni adım!](https://www.gundem67.com.tr/kdz-eregli/guluc-belediyesi-nden-dijital-belediyecilikte-yeni-adim-125609)
