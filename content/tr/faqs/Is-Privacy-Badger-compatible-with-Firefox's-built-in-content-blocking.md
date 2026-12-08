---
category: compatibility
question: "Privacy Badger, Firefox'un yerleşik gizlilik korumalarıyla uyumlu mu?"
weight: 250
---

Firefox'un yerleşik içerik engellemesini ([Geliştirilmiş İzlenme Koruması](https://blog.mozilla.org/en/products/firefox/firefox-now-available-with-enhanced-tracking-protection-by-default/) veya ETP) ve Privacy Badger'ı birlikte kullanmakta sakınca yoktur. Firefox'un takipçi listeleri ile Privacy Badger arasında örtüşme olsa da Privacy Badger takipçileri davranışlarına göre engellemeyi otomatik olarak öğrenir. Bu, Privacy Badger'ın otomatik olarak oluşturulan ve düzenli olarak güncellenen engelleme listesinin Firefox'un insanlar tarafından oluşturulan listelerinde bulunmayan takipçiler içerdiği anlamına gelir. Ayrıca [Firefox varsayılan olarak normal (gizli olmayan) pencerelerde "takip içeriğini" tamamen engellemez](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_what-enhanced-tracking-protection-blocks).

Peki Firefox'un [Toplam Çerez Koruması](https://blog.mozilla.org/en/products/firefox/firefox-rolls-out-total-cookie-protection-by-default-to-all-users-worldwide/) (dinamik Birinci Parti Yalıtımı veya dFPI)? Toplam Çerez Koruması, üçüncü parti çerezleri ayarlandıkları siteyle sınırlı tutarak çalışır. Ancak engellenmeyen takipçiler [birinci parti çerez senkronizasyonu](https://arxiv.org/abs/2208.12370) ve [tarayıcı parmak izi](https://web.archive.org/web/20250720175524/https://securehomes.esat.kuleuven.be/~gacar/persistent/) gibi teknikleri yine de kullanabilir. IP adresinizi takip edebilir veya bu tekniklerin bir birleşimini kullanabilirler. Takipçiler [hassas bilgiler toplar](https://freedom-to-tinker.com/2020/07/14/can-the-exfiltration-of-personal-data-by-web-trackers-be-stopped/) ve [kötü amaçlı yazılım taşıyıcısı olarak işlev görür](https://en.wikipedia.org/wiki/Malvertising). Üstelik engellenmeyen takipçiler web sitelerini yavaşlatır ve bant genişliğinizi boşa harcar.

Privacy Badger'ın [yalnızca bir takipçi engelleyici olmadığını](#How-is-Privacy-Badger-different-from-Disconnect%2c-Adblock-Plus%2c-Ghostery%2c-and-other-blocking-extensions) unutmayın.
