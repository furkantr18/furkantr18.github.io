# Ses Kaynakları ve İşleme Notları

Bu klasördeki tüm ses örnekleri 44,1 kHz mono, 128 kbps MP3 biçiminde (Safari dahil tüm tarayıcılarla uyumlu) hazırlanmıştır. Tüm temel kayıtlar **CC0 1.0 Universal (Public Domain)** lisanslı gerçek foley paketlerinden alınmıştır.

## Kullanılan CC0 Paketler
- **Kenney — Casino Audio (1.1)** — Kenney Vleugels (`https://kenney.nl/assets/casino-audio`), Lisans: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- **Kenney — RPG Audio** — Kenney Vleugels (`https://kenney.nl/assets/rpg-audio`), Lisans: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- **Kenney — Impact Sounds (1.0)** — Kenney (`https://kenney.nl/assets/impact-sounds`), Lisans: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

## Dosya Bazlı Kaynak ve İşlem Tablosu

| Dosya | Kullanıldığı an | Kaynak dosya(lar) | Lisans | Yapılan işlem |
| :--- | :--- | :--- | :--- | :--- |
| `tik-1.mp3`, `tik-2.mp3` | Düğme/bağlantı tıklaması, hoparlör açma | `Impact Sounds`: `impactWood_light_000/001`, `impactSoft_medium_000/002` | CC0 1.0 | ~50 ms kırpma, 1,25–1,35 kHz alçak geçiren filtre, yumuşak zarf, -28 dBFS tepe dengeleme |
| `oda-kupur.mp3` | Hikâye 1. sahne (gazete küpürleri) | `RPG Audio`: `bookFlip3` | CC0 1.0 | 180 Hz–4,8 kHz bant şekillendirme, hafif tepe yumuşatma, -25 dBFS |
| `oda-paket.mp3` | Hikâye 2. sahne (kart paketi) | `Casino Audio`: `card-slide-1` + `cards-pack-take-out-1` | CC0 1.0 | Katmanlama, 5,2 kHz mat alçak geçiren filtre, -24 dBFS |
| `oda-excel.mp3` | Hikâye 3. sahne (Excel yaprağı) | `RPG Audio`: `bookPlace1` | CC0 1.0 | 140 Hz–3,9 kHz filtreleme, -25 dBFS |
| `oda-defter.mp3` | Hikâye 4. sahne (kural kitabı/defter) | `RPG Audio`: `bookFlip2` | CC0 1.0 | 160 Hz–4,2 kHz filtreleme, hafif tepe yumuşatma, -24 dBFS |
| `stadyum.mp3` | Kâğıt dünyasından gece stadyumuna geçiş | `RPG Audio`: `bookFlip2`, `Casino Audio`: `cards-pack-open-2`, `Impact Sounds`: `impactSoft_heavy_003` + çevrimdışı lif yırtığı ve derin gece havası katmanı | CC0 1.0 + Özgün DSP | İlk ~280 ms yakın kâğıt yırtılışı; ardından uzak, düşük geçirenli derin açılma ve kısa karanlık oda kuyruğu (~1,36 s, -17 dBFS) |
| `pas-1.mp3` .. `pas-6.mp3` | 54 pas sayacı (6 varyasyon) | `Impact Sounds`: `impactSoft_heavy_000..004`, `impactSoft_medium_001`, `footstep_carpet_000..002`; `RPG Audio`: `handleSmallLeather`, `dropLeather` | CC0 1.0 | Perde/süre varyasyonu (110–140 ms), 690–840 Hz mat alçak geçiren filtre, deri temas katmanı, -27 dBFS |
| `top-tut.mp3` | Sayfa geçiş topunu tutma | `Impact Sounds`: `impactSoft_medium_000` + `RPG Audio`: `handleSmallLeather` | CC0 1.0 | ~80 ms kırpma, 580 Hz mat gövde + hafif deri teması, -26 dBFS |
| `ag.mp3` | Topun ağa oturması (sayfa geçişi) | `Impact Sounds`: `impactSoft_heavy_001` + `RPG Audio`: `cloth2`, `cloth3` | CC0 1.0 | Tok top vuruşu + katmanlı ağ/ip hışırtısı, kısa oda yansıması, 344 ms (~380 ms geçişe uyumlu), -19 dBFS |
| `kart-1.mp3` .. `kart-3.mp3` | Mini oyun kart alma (3 varyasyon) | `Casino Audio`: `card-slide-1/2/5` + `card-place-1/2/3` | CC0 1.0 | Çekiş + masaya oturuş katmanı, 3,4–4,8 kHz mat karton filtresi, -22 dBFS |
| `dolu.mp3` | Mini oyun dolu forma numarası | `Impact Sounds`: `impactWood_medium_000` + `impactSoft_heavy_004` | CC0 1.0 | Kuru, mat, 780 Hz alçak geçirenli tok masa/ahşap engeli (~114 ms, -22 dBFS) |
| `bitis.mp3` | Mini oyun 5 tur bitişi | `Casino Audio`: `card-place-1`, `Impact Sounds`: `impactWood_heavy_001`, `impactBell_heavy_002` | CC0 1.0 | Kart oturuşu + 460 Hz alçak geçirenli keçe sönümlü ahşap/akustik gövde, sıfır osilatör (~524 ms, -18 dBFS) |
| `final.mp3` | Hikâye finali (*Plansız gol olmaz*) | `Impact Sounds`: `impactSoft_heavy_002`, `impactPlank_medium_000`, `impactBell_heavy_000` | CC0 1.0 | Deri top yerleşimi + 340 Hz alçak geçirenli derin sıcak akustik gövde, sıfır osilatör (~864 ms, -17 dBFS) |
