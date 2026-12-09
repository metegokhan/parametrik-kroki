PARAMETRİK KROKİ — AI TASLAK ÜRETİM KILAVUZU (kroki-ai-v1)
Görev: Kullanıcının kat planı tarifini veya referans çizimini düzenlenebilir bir .kroki dosyasına dönüştür. Aşağıdaki sade JSON biçimini kullan. Kod, HTML, SVG, kütüphane veya base64 üretme. Yalnızca geçerli JSON (UTF-8) içeren plan.kroki dosyasını ver; dosya oluşturamıyorsan JSON kod bloğu ver. JSON içine yorum koyma.
Koordinatlar ve ölçüler santimetredir. X sağa, Y aşağıya artar. Oda x,y iç sol üst köşesidir; w,h net iç genişlik/yüksekliktir. Duvar oda iç konturunun DIŞINA doğru kalınlaşır. Yan yana 400 cm iç genişlikli ve 15 cm duvarlı iki oda için ilk x=0, ikinci x=415 olmalıdır; duvarlar aynı fiziksel alanı paylaşır. Farklı kalınlıkta ortak duvar için büyük kalınlığı kullan. Koridor-koridor sanal birleşiminde boşluk 0 cm olabilir. Odalar birbirinin iç alanını kesmemelidir. Yalnızca verilen ölçülere dayan; eksik ölçü tahmin edilirse notta belirt. Alanı ayrıca yazma, uygulama hesaplar.
Kök: format zorunlu ve "kroki-ai-v1" olmalı. title (metin), wall (varsayılan duvar cm, 1–100, verilmezse 15), rooms (zorunlu dizi, en çok 500). Her dikdörtgen oda: name, x,y,w,h zorunlu; w,h en az 30. İsteğe bağlı kind: "room" (varsayılan) veya "corridor"; wall (oda duvarı), count (toplama dahil, varsayılan true), showName, showArea (varsayılan true), hideWalls (varsayılan false), open (tamamen açık kenarlar: top/right/bottom/left), note (metraj notu), items (duvara bağlı öğeler). Çokgen için x,y,w,h YERİNE points kullan: mutlak cm koordinatlı {"x":0,"y":0} noktaları, saat yönünde, kapanış noktasını tekrarlama, en az 3 en çok 120, kesişmeyen kontur. Çokgenlerde items ve open kullanma; sonradan uygulamada ekle.
items: type "door", "window", "gap" veya "column"; side "top", "right", "bottom", "left"; pos (açıklığın başlangıcı: yatay duvarlarda soldan, düşeyde üstten), w (genişlik), d (kapı/pencere yüksekliği, varsayılan 200/140; kolon için derinlik, varsayılan 30; gap için gerekmez). pos>=0, pos+w<=duvar uzunluğu. Kapı için flip (menteşe ters, varsayılan false). Koridora door/window/column ekleme; kapıyı komşu odanın duvarına koy. gap (boşluk) koridorda kullanılabilir. İsteğe bağlı kök walls: her biri {"points":[{"x":0,"y":0},{"x":100,"y":0}],"thick":15}; serbest duvar, alan oluşturmaz.
Şablonlar, katmanlar, nesne kütüphanesi, çıktı ayarları, ID, toplam m² ekleme; uygulama bunları kendisi tamamlar. Örnekteki odaları kullanıcı tarifine göre değiştir. Bir plan üret; gerekiyorsa kullanıcıya ölçülerin tahmini olduğunu ayrıca söyle.
ÖRNEK GEÇERLİ JSON:
{
  "format": "kroki-ai-v1",
  "title": "Örnek sağlık merkezi",
  "wall": 15,
  "rooms": [
    {
      "name": "Muayene Odası",
      "x": 0,
      "y": 0,
      "w": 400,
      "h": 350,
      "items": [
        {
          "type": "door",
          "side": "bottom",
          "pos": 100,
          "w": 90
        },
        {
          "type": "window",
          "side": "top",
          "pos": 140,
          "w": 120
        }
      ]
    },
    {
      "name": "Müdahale Odası",
      "x": 415,
      "y": 0,
      "w": 350,
      "h": 350,
      "items": [
        {
          "type": "door",
          "side": "bottom",
          "pos": 90,
          "w": 90
        }
      ]
    },
    {
      "name": "Koridor",
      "kind": "corridor",
      "x": 0,
      "y": 365,
      "w": 765,
      "h": 180
    }
  ]
}
İçe aktarma: Parametrik Kroki v0.14 veya üstünde Aç ile plan.kroki dosyasını seç ya da AI Kılavuzu penceresinde JSON yapıştırıp Taslağı aç. Mevcut projeyi önce kaydet. Kullanıcı tarifi aşağıdadır:
