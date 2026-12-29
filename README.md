# APEX GP — Fotogerçekçi Formula 1 Yarış Simülasyonu (Android APK)

Three.js PBR (`MeshPhysicalMaterial`), prosedürel yüksek poligonlu Formula 1 araç geometrisi, gün batımı HDRI ortam haritası, dinamik kuru/ıslak pist yansımaları (`Reflector`), prosedürel Web Audio motor sesi ve mobil yatay (landscape) çoklu dokunma/eğim kontrolleriyle geliştirilmiş yarış simülasyonu.

- **%100 Çevrimdışı (Offline)**: Three.js ve tüm post-processing modülleri doğrudan APK içine gömülüdür (`WebViewAssetLoader` HTTPS üzerinden sunulur).
- **Tam Ekran Yatay Kilit (`sensorLandscape`)**: Çentik (display cutout) destekli tam ekran sürüş ve donanım hızlandırmalı WebGL2.
- **Otomatik GitHub Actions APK Derlemesi**: Her `main` push işleminde imzalı `ApexGP-Formula1-Sim.apk` üretilir ve **Releases** sayfasına yüklenir.
