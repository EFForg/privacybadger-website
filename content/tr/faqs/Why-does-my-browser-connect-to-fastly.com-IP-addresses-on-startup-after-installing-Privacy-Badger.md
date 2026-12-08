---
category: technicalDetails
question: "Privacy Badger'ı yükledikten sonra tarayıcım neden başlangıçta fastly.com IP adreslerine bağlanıyor?"
weight: 260
---

EFF, Web kaynaklarını barındırmak için Fastly'yi kullanır: Fastly, EFF'nin CDN'idir. Privacy Badger, uzun süredir yeni bir Privacy Badger sürümü yayımlanmamış olsa bile içerdikleri bilgilerin güncel olmasını sağlamak için aşağıdaki kaynaklar için CDN'e istek gönderir:

* https://www.eff.org/files/pbconfig.json

EFF bu istekler için çerez ayarlamaz veya IP adreslerini saklamaz.
