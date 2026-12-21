# LAST SUMMER — Kafe Sipariş Sistemi

LAST SUMMER, müşterilerin kafe menüsünü inceleyip ürün arayabildiği, kategori filtreleyebildiği, sepet oluşturup sipariş verebildiği örnek web uygulamasıdır. Yönetim alanında sipariş ve ciro istatistikleri ile sipariş durumlarını görüntüleme/güncelleme arayüzü bulunur.

## Teknolojiler
- HTML, CSS ve Vanilla JavaScript
- Vite 6
- Express tabanlı REST API (ayrı depoda)
- Frankfurter döviz kuru servisi
- canvas-confetti
- localStorage (sepet anahtarı: `last-summer-sepet-v1`)

## Yerel çalıştırma
1. Node.js 20 veya üzeri kurun.
2. `npm install` komutunu çalıştırın.
3. API sunucusunu ayrı olarak 3000 portunda başlatın.
4. `npm run dev` komutuyla web arayüzünü açın.

API adresi `src/config.js` içindeki `VITE_API_URL` ortam değişkeniyle ayarlanır. Varsayılan adres `http://localhost:3000`'dir.

## Derleme ve yayınlama
- `npm run build`: Vite üretim derlemesini `docs` klasörüne oluşturur.
- GitHub Actions iş akışı `.github/workflows/pages.yml` dosyasındadır ve başarılı derlemeden sonra çıktıyı GitHub Pages'e yayınlar.
- Yayınlanan web arayüzünün sipariş ve yönetim özelliklerini kullanabilmesi için API'nin ayrıca internete açık bir Node.js sunucusunda çalışması gerekir. GitHub Pages yalnızca statik arayüzü barındırır.
- API dağıtıldıktan sonra GitHub depo ayarlarında `VITE_API_URL` Actions değişkeni olarak tanımlanıp yeni derleme tetiklenmelidir.

## Proje yapısı
- `src/main.js`: Arayüz, ürün filtreleme, sepet, sipariş, takip ve yönetim etkileşimleri.
- `src/api.js`: REST API istekleri.
- `src/config.js`: API adresi ve yerel depolama anahtarı.
- `src/doviz.js`: Frankfurter döviz servisi isteği.
- `src/style.css`: Görsel tasarım ve responsive düzen.
- `rapor/`: Ödev raporu dosyaları.

## Bilinen dağıtım gereksinimi
Web arayüzü GitHub Pages'e dağıtılmıştır. API henüz bir barındırma servisine dağıtılmadıysa canlı ortamda ürün/sipariş istekleri çalışmaz; yerel geliştirmede API'nin 3000 portunda çalışması gerekir.
