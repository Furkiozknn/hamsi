# Değişiklik günlüğü

## v2.4 · Aralık 2026

- **Çekim sonrası geri bildirim:** Halka ağı temiz kapanmadığında açıklıktan kaçan balık sayısı, ağın derinliğinin altında kalan balık sayısı ya da «çok az balık çevrildi» bilgisi bildirim olarak gösterilir. Yalnızca yazıdır; puanlama ve simülasyon değişmedi.
- **Halka tekniği ipuçları:** Üç yeni ipucu (sürünün önüne at, çemberi kapat, ağ derinliği) ilgili hata olunca birer kez gösterilir; mevcut «İpuçları» ayarıyla (`arena.hamsi.tips`) kapatılır.
- **Sürü şekilleri (renk körü desteği):** Ayarlar → Sürü şekilleri (`arena.hamsi.shapes`, varsayılan kapalı). Açıkken sonar noktaları, harita noktaları ve harita açıklaması türü renge ek olarak şekille gösterir (hamsi daire, istavrit kare, palamut üçgen, lüfer elmas); sonar temas halkalarının çizgi deseni de türe göre değişir.
- Hepsi TR/EN; `?auto` ve sessiz kiplerde kayıt yazılmaz.

## v2.3 · Aralık 2026

- **Kişisel rekorlar:** En büyük çekim, bir günde en çok av, bir günde en çok satış ve en uzun temiz kapanış serisi ile toplam çekim/av sayıları `arena.hamsi.records` anahtarında tutulur; Yenilikler penceresinde listelenir, rekor kırılınca bildirim ve gün özetinde «Yeni rekor» satırı çıkar. İlk değer yalnızca çıtayı belirler.
- **Temiz çekim geri bildirimi:** Halka ağı iyi kapatıldığında (açıklık < 7 m, 3'ten fazla balık) «Temiz kapanış!» ve seri sayacı bildirimi gösterilir. Yalnızca görsel/yazı geri bildirimidir; puanlama, hedef ve denge değişmedi.
- **İlk dakika ipuçları:** Sonar, sürüye yaklaşma ve satış için birer kez gösterilen kısa ipuçları (`arena.hamsi.tips`); Ayarlar → İpuçları ile kapatılır, tekrar açınca yeniden gösterilir.
- Hepsi TR/EN; `?auto` ve sessiz kiplerde hiçbiri çalışmaz ve kayıt yazmaz.

## v2.2 · Aralık 2026

- **3D kamera ve ağ görselleri:** `resize()` içindeki `camera.updateProjectionMatrix()` çağrısı düzeltildi (ekran oranına göre gerçek en-boy oranı ve portrede `76°` FOV çalışıyor); yükseltilmiş uzun ağlarda 3D kırpılmayı önlemek için ağ tamponu `512` noktaya çıkarıldı; düz ağın (`gill`) suda bırakılma (`soak`) ve toplanma (`haul`) fazlarındaki hatalı bağlantı/kapanma çizimi düzeltildi.
- **Kayıt bütünlüğü ve ayar kalıcılığı:** Gün içi kayıtlar artık saat (`tmin`), gün içi istatistik (`today`) ve hedef (`goal`) verisini v1/v2 kayıtlarıyla geriye dönük uyumlu biçimde korur; sessiz düğmesi (`musicOn`/`sfxOn`) `arena.hamsi.settings` içinde hatırlanır; `?auto` ve sessiz (`Arena.quiet`) kipleri oyuncu kaydını, rekorunu ve ayarlarını ezmez.
- **Mobil ve erişilebilirlik:** Portre telefonda `#toasts` konumu `#sonar` altına taşındı; `user-scalable=no` kaldırıldı; dar masaüstü pencerelerinde yanlışlıkla dokunmatik kip açılması engellendi; gaz/dümen ve kamera kontrolleri `pointerId` ile çoklu dokunmaya uyumlu hale getirildi; `--arena-text-scale` ve `Arena.settings.reducedMotion` bağlantıları tamamlandı; liman/özet/son/duraklat/ayarlar/harita ekranlarına modal ARIA öznitelikleri, odak yönetimi, odak tuzağı ve TR/EN düğme `aria-label` desteği eklendi; dil değişiminde tüm açık ekranlar anında yenilenir.
- **Performans ve kararlılık:** Kalite değişiminde parçacık materyal/geometrileri `dispose()` ediliyor; sonar 2D çiziminde gradient'ler önbelleklenip ~30 Hz ile sınırlandı ve ölü kod temizlendi; duraklatma/liman ekranlarında şimşek efekti susturuldu; sis bankaları kare hızından bağımsızlaştırıldı; müzik kapalıyken gereksiz Web Audio osilatör üretimi durduruldu; `?noassets` kipinde 3D `.webp` doku yüklemesi atlanıyor.

## v2.1 · Kasım 2026

- **Yenilikler penceresi:** ana menüde sürüm etiketi (v2.1 · Kasım 2026); tıklayınca bu güncellemenin maddeleri açılır (Türkçe ve İngilizce).
- **Son sezonlar kaydı:** bitirdiğin son 8 sezonun sonucu (reis/banka, yıldız, net değer, gün) yerelde, `arena.hamsi.history` anahtarında tutulur ve Yenilikler penceresinde listelenir. Mevcut kayıt anahtarlarına dokunulmadı.
- **Yeni rozetler:** «İlk sürü» (ilk başarılı ağ çekimi) ve «Fırtınadan sağ çıktın» (fırtınalı bir günü tamamlama).
- **Düzeltme:** ana menü altındaki `furkiozknn.github.io` bağlantısı GitHub profiline gidiyordu; artık «Başka oyun» adıyla oyunlar sayfasına gidiyor.
- **Sayfa:** `<title>`, açıklama, Open Graph ve Twitter kartı Türkçeleştirildi (sayfa dili `tr` iken İngilizce kalmıştı); `canonical` ve `og:locale` eklendi; Türkçe 404 sayfası eklendi.
- **Test:** `test/duman.mjs` duman testi eklendi (sayfa açılışı, konsol hatası, oyun başlangıcı, duraklatma, telefonda taşma, bot sezonu).

## v2.0 · Kasım 2026

Koyu çelik gösterge arayüzü, sonar yeşili vurgular, sisli liman; ayrıntı için README.
