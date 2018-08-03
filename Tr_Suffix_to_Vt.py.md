### Tr_Suffix_to_Vt.py

Tüm ekleri, ek tablolarında verilen kurallar çerçevesinde permutasyon yapılarak olası tüm ek dizilimlerini veritabanına yazar.

Yapım ekleri kısmı devre dışı bırakıldı çünkü nihai amacım cümle analizi yapabilmek olduğundan kelimenin gövdesine ulaşmak şu anda benim için yeterli.

Yeni ek listesi eklenir ise ek_tipleri ve ek_max_per sözlüğüne ekleme yapılmalıdır.

Ek tablolarındaki sütunların açıklamaları;

> All suffixes are permutated within the rules given in the append tables, and all possible suffixes are written to the database.

> The buildups have been disabled because my ultimate goal is to be able to do sentence analysis so it's enough for me to reach the belly of the sheep.

> If a new addition list is added, it must be added to the additional_extensions and ek_max_per_prices.

> Explanations of columns on supplementary tables;

***
0. sütun : Ekin numarası
1. sütun : Ekin grup numarası (Şu anda kullanılmıyor.)
2. sütun : Ekin adı/tanımı (Bu kısım veri olarak kullanılmıyor. Sadece anlaşılırlık daha iyi olsun diye bu sütun var.)
3. sütun : Ekin tanımı
4. sütun : Ekin regex kodu
5. sütun : Bu ekten önce gelebilecek eklerin numaraları. -1 ise kökü/gövdeyi ifade eder.
6. sütun : Ekten önce gelebilecek harfin türü. 0 ise sessiz harf, 1 ise sesli harf, 2 ise her ikisi de gelebilir. (Şu anda bu değişken kullanılmıyor.)

***

İlk başta eklerin alabilecekleri tüm olasılıkları veri tabanına yazarak tek tek denemek mantıklı gelmişti fakat sonrasında bu şekilde ek bulmanın çok uzun sürdüğünü anladım. Bu yüzden sistemi değiştirdim. Şu anda ekleri direkt listelerden okuyorum ve 5. sütundaki kurallara bağlı olarak arka arkaya sıralıyorum. Yani aslında şu anda 
```python
if __name__ == '__main__':
```
kodunun altındaki kodlar işlevsel değil. Belki ileride lazım olur düşüncesi ile bu kodları silmedim.
