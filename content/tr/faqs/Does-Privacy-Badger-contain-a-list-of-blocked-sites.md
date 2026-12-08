---
category: technicalDetails
question: 'Privacy Badger engellenen sitelerin bir listesini içeriyor mu?'
weight: 90
---

Diğer engelleme araçlarının aksine, hangi sitelerin engelleneceğine değil, hangi davranışın kabul edilemez olduğuna karar verdik. Alan adları yalnızca, kendisine Do Not Track ve Global Privacy Control sinyalleri gönderildikten sonra Privacy Badger alan adının benzersiz tanımlayıcılar topladığını gözlemlerse engellenir.

Privacy Badger, temel üçüncü parti kaynaklar sağladığı bilinen bazı sitelerden oluşan bir "[sarı liste](https://github.com/EFForg/privacybadger/blob/master/src/data/pbconfig.json)" _içerir_; bu siteler sarı görünür ve tamamen engellenmek yerine çerezleri engellenir. Bu, pratiklikle yapılmış bir uzlaşmadır ve uzun vadede bu üçüncü taraflar [Do Not Track'e saygı göstermeyi açıkça taahhüt etmeye](https://www.eff.org/dnt-policy) başladıkça sarı listeyi aşamalı olarak kaldırmayı umuyoruz. Bir alan adının sarı listeye alınma kriterlerini [burada bulabilirsiniz](https://github.com/EFForg/privacybadger/blob/master/doc/yellowlist-criteria.md).
