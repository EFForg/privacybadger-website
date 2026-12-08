---
category: troubleshooting
question: "Çerez veya başka takip yöntemleri kullanan bir alan adı işletiyorum. Privacy Badger'ın beni engellemesini nasıl durdurabilirim?"
weight: 170
---

Bir yol, Global Privacy Control veya Do Not Track sinyallerini açmış kullanıcıları takip etmeyi bırakmaktır (yani onlardan çerez, süper çerez veya parmak izi toplamayı bırakmak). Privacy Badger bu alan adını engellemeyi öğrenmeyi bırakır. Güncellenmiş önceden eğitilmiş listeyle gelen bir sonraki Privacy Badger sürümünde bu alan adı listede yer almaz. Ardından Privacy Badger kullanıcılarının çoğu bu listeye güncellenir.

Do Not Track sinyaline anlamlı bir şekilde saygı göstereceğinizi taahhüt ederek kendi engelinizi de kaldırabilirsiniz. Bunun için [EFF'nin Do Not Track politikasının](https://www.eff.org/dnt-policy) _birebir_ kopyasını https://example.com/.well-known/dnt-policy.txt adresinde yayımlayın; burada "example.com" yerine kendi alan adınızı yazın. EFF'nin DNT politikasını bir alan adında yayımlamak, o alan adının EFF'nin DNT Politikasına uyacağına dair bir taahhüttür.

Alan adınız EFF'nin DNT politikasına uyuyor ve bu uyumu beyan ediyorsa, çoğu Privacy Badger alan adınızla bir sonraki karşılaşmasında bu beyanı görür. Ayrıca güncellenmiş önceden eğitilmiş listeyle gelen bir sonraki Privacy Badger sürümü büyük olasılıkla uyum beyanınızı listeye dahil eder.

Ağ saldırganlarının kurcalamasına karşı korunmak için alan adının HTTPS desteklemesi gerektiğini unutmayın. Yol, [RFC 5785](https://tools.ietf.org/html/rfc5785) gereğince ".well-known" içerir. Ayrıca politikanın bir kopyasını kontrol ettiğiniz ve uyumlu olan her alt alan adında yayımlamanız gerektiğini de unutmayın. Örneğin hem sub1.example.com hem de sub2.example.com için uyum beyan etmek istiyorsanız EFF'nin DNT politikasını her iki alan adında da yayımlamanız gerekir.
