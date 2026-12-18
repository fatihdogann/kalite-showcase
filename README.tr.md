# Kalite

[English](README.md) · **Türkçe**

**Akreditasyon kanıtlarını, hesaplamaları ve program çıktılarını aynı çalışma alanında birleştir.**

Kalite; MÜDEK/FEDEK akreditasyon hazırlığında ders öğrenme çıktıları, program çıktıları,
ölçme araçları ve sürekli iyileştirme kanıtlarını izlenebilir bir rapor zincirine dönüştürür.
Hizmetin arkasındaki Öğretim Eşleştirme uygulaması, bölüm ve program düzeyindeki
veriyi işler ve denetlenebilir rapor paketleri üretir.

| Bağlantı | Kullanım |
| --- | --- |
| [Tanıtım sitesi ve ekran galerisi](https://kalite.mehmetfatihdogan.com.tr/) | Hizmet, özellikler ve örnek verili arayüzler |
| [Canlı uygulama](https://kalite-app.mehmetfatihdogan.com.tr/) | Yetkili kurum/operatör hesabıyla giriş |

![Kalite: program genel bakışı, müfredat eşikleri ve iyileştirme kanıtları](assets/program.webp)

## Özellikler

- **Çıktı eşleştirme:** ders öğrenme çıktıları (ÖÇ) ile program çıktıları (PÇ) arasında matrisler.
- **Ölçme ve değerlendirme:** soru bazlı öğrenci puanları, sınavlar ve çıktı başarı hesapları; rubrik, tasarım projesi ve seminer sonuçları PÇ hesabına kendi ağırlığıyla katılır; öğrenci bazlı PÇ erişim karnesi ve ders izlencesi.
- **Program görünümü:** müfredat kapsamı, kredi/AKTS eşikleri, yıllar arası trendler ve program raporları; MÜDEK, FEDEK ve TYYÇ çerçeve matrisleri.
- **Eğitim amaçları ve paydaşlar:** Program Eğitim Amaçları (PEA), PEA–PÇ tabloları, paydaş listesi, anket sonuçları ve gözden geçirme çevrimi.
- **Sürekli iyileştirme:** kalite döngüsü, kararlar, eylemler ve kanıt bağlantıları.
- **Denetlenebilir raporlar:** hesaplama dayanaklarıyla PDF/Excel çıktıları ve program kanıt paketi; ders ve program rapor sürümleri değişmez ve hash'lidir.
- **Yetki ayrımı:** kurum, bölüm ve kullanıcı rolleri üzerinden erişim.

![Kalite: program kanıt paketi](assets/kanit-paketi.webp)

Ekran görüntülerindeki kurum, kişi ve öğrenci verileri kurgusal demo verileridir.
Canlı uygulama hesap gerektirir; açık tanıtım galerisi hesap olmadan incelenebilir.

## Teknoloji

| Katman | Teknoloji ve görevi |
| --- | --- |
| Web arayüzü | React, TypeScript, Vite |
| API | NestJS, REST ve OpenAPI |
| Veri erişimi | Prisma ORM ve migration'lar |
| Veritabanı | PostgreSQL; ilişkisel model ve hesaplama kayıtları |
| Oturum | Argon2id parola doğrulama ve HttpOnly oturum çerezleri |
| Raporlama | PDF ve Excel üretimi |
| Dağıtım / kontroller | Docker; birim, PostgreSQL entegrasyon ve derleme kontrolleri |

## Mimari

```mermaid
flowchart LR
    User[Kurum / operatör] --> Web[React / TypeScript arayüz]
    Web --> API[NestJS REST API]
    API --> Access[Oturum ve rol kontrolleri]
    API --> Calculation[ÖÇ - PÇ ve değerlendirme hesapları]
    API --> ORM[Prisma]
    ORM --> DB[(PostgreSQL)]
    Calculation --> Reports[PDF / Excel / kanıt paketi]
```

Ölçme verileri, çıktı ilişkileri ve rapor dayanakları aynı ilişkisel modelde tutulur.
Hesaplamalar tekrar üretilebilir; program raporları kaynak veriye kadar izlenebilir.
Tanıtım sitesi, uygulamanın veri ve oturum servisinden ayrı çalışır.

## Geliştirici

**Mehmet Fatih Doğan** — gereksinim/model tasarımı, web ve API geliştirme,
çıktı hesaplamaları, raporlama, yetki sınırları, testler ve dağıtım.

[Portfolyo ve iletişim](https://mehmetfatihdogan.com.tr/) · [GitHub](https://github.com/fatihdogann)

Bu depo hizmetin ürün ve teknik tanıtımını içerir. Hizmet kapsamı ve iletişim
bilgileri tanıtım sitesindedir.
