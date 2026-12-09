# Parametrik Kroki

[![Uygulamayı Başlat](https://img.shields.io/badge/Uygulamayı_Başlat-GitHub_Pages-146b8c?style=for-the-badge)](https://metegokhan.github.io/parametrik-kroki/)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**[Kroki çizmeye başla — doğrudan tarayıcıda aç](https://metegokhan.github.io/parametrik-kroki/)**

**v0.14** — Kurulum gerektirmeyen, Türkçe, çevrimdışı çalışabilen parametrik kat planı editörü.

Parametrik Kroki, mimari CAD deneyimi gerektirmeden oda ve koridor planları hazırlamak, ölçüleri düzenlemek ve metraj raporları oluşturmak için geliştirilmiştir.

## Kullanım

1. [Uygulamayı açın](https://metegokhan.github.io/parametrik-kroki/) veya çevrimdışı kullanım için `index.html` dosyasını indirip güncel bir tarayıcıda (Chrome, Edge veya Chromium) açın.
2. Oda ve koridorları çizin; ölçüleri, kapıları, pencereleri ve diğer öğeleri düzenleyin.
3. Projeyi `.kroki` olarak kaydedin. Çıktı sekmesinden görünürlüğü ve kâğıt ayarlarını belirleyin.

Sunucu, kurulum veya harici JavaScript kütüphanesi gerekmez.

## Özellikler

- Parametrik oda/koridor geometrisi, çokgenler, daireler, yaylar ve serbest duvarlar
- Kapı, pencere, açıklık, kolon ve mobilya şablonları
- Net alan hesabı, pasif alanlar ve metraj raporu (CSV/XLSX)
- Otomatik hizalama, snap öncelikleri, çoklu seçim, eşit dağıtma ve aynalı çoğaltma
- Katman kilitleme ve gizleme, serbest metin, ok ve sanal ölçüler
- PDF (tarayıcı yazdırma), PNG ve SVG çıktı; A3/A4 ve grafik ölçek
- Yerel otomatik kayıt, yedek geçmişi ve isimli proje sürüm noktaları
- AI tarafından oluşturulan sade JSON taslaklarının içe aktarımı

## AI ajanlarıyla kullanım

Uygulamadaki **AI Kılavuzu** menüsünden kılavuzu kopyalayın ya da [AI kılavuzunu](docs/AI_GUIDE.md) kullanın. Ajan `kroki-ai-v1` biçiminde bir JSON taslağı üretebilir. [Örnek taslak](examples/ornek.kroki) uygulamaya doğrudan aktarılabilir. API anahtarı veya AI servisi gerekmez.

## Kayıt ve sınırlamalar

Otomatik yedekler tarayıcının yerel depolamasındadır. Tarayıcı verileri silinirse kayıtlar kaybolabilir; düzenli olarak bağımsız `.kroki` dosyası kaydedin. Dosya konumu veya web adresi değiştiğinde eski yerel kayıtlar otomatik taşınmayabilir.

Bina tabanı modu gerçek brüt bina alanının tüm dış duvar kalınlıklarını hesaba katmaz. Karmaşık geometrilerde çakışma ve parametrik bağlantı davranışları sınırlı olabilir. Çıktı ölçeğini gerçek baskıda doğrulayın. Uygulama, onaylı mimari proje veya profesyonel ölçümün yerine geçmez.

## Geliştirme

Uygulama tek HTML dosyası içerisinde HTML, CSS ve JavaScript kullanır. Sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.

## Lisans

MIT lisansı ile yayımlanmıştır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
