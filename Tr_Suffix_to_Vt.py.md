### Tr_Suffix_to_Vt.py

Tüm ekleri, ek tablolarında verilen kurallar çerçevesinde permutasyon yapılarak olası tüm ek dizilimlerini veritabanına yazar. (Bu kısım iptal edildi. Daha hızlı olduğu için ekler direkt olarak listelerden okunuyor.)

Yapım ekleri kısmı devre dışı bırakıldı çünkü nihai amacım cümle analizi yapabilmek olduğundan kelimenin gövdesine ulaşmak şu anda benim için yeterli.

Yeni ek listesi eklenir ise ek_tipleri ve ek_max_per sözlüğüne ekleme yapılmalıdır.

Ek tablolarındaki sütunların açıklamaları;

> All suffixes are permutated within the rules given in the append tables, and all possible suffixes are written to the database.(This section has been canceled because it is faster, so the attachments are read directly from the lists.)  
> The buildups have been disabled because my ultimate goal is to be able to do sentence analysis so it's enough for me to reach the belly of the sheep.  
> If a new addition list is added, it must be added to the additional_extensions and ek_max_per_prices.  
> Explanations of columns on supplementary tables;  

***
0. sütun : Ekin numarası
1. sütun : Ekin grup numarası (Şu anda kullanılmıyor.)
2. sütun : Ekin adı/tanımı (Bu kısım veri olarak kullanılmıyor. Sadece anlaşılırlık daha iyi olsun diye bu sütun var.)
3. sütun : Ekin tanımı
4. sütun : Ekin regex kodu
5. sütun : Bu ekten sonra gelebilecek eklerin numaraları. -1 ise kökü/gövdeyi ifade eder. 0 ise son ektir.
6. sütun : Ekten önce gelebilecek harfin türü. 0 ise sessiz harf, 1 ise sesli harf, 2 ise her ikisi de gelebilir. (Şu anda bu değişken kullanılmıyor.)

***

0. column: suffix number
1. column: suffix group number (not used at present)
2. column: suffix name / description (This section is not used as data, it is just for clarity.
3. column: suffix definition
4. column: suffix regex code
5. column: Numbers of attachments that may come after this line. -1 means root / body. 0 is the last.
6. column: suffix the type of harfin that can come first. 0 is a quiet letter, 1 is a vowel, 2 is both. (Currently, this variable is not used.)

***

İlk başta eklerin alabilecekleri tüm olasılıkları veri tabanına yazarak tek tek denemek mantıklı gelmişti fakat sonrasında bu şekilde ek bulmanın çok uzun sürdüğünü anladım. Bu yüzden sistemi değiştirdim. Şu anda ekleri direkt listelerden okuyorum ve 5. sütundaki kurallara bağlı olarak arka arkaya sıralıyorum. Yani aslında şu anda 
```python
if __name__ == '__main__':
```
kodunun altındaki kodlar işlevsel değil. Belki ileride lazım olur düşüncesi ile bu kodları silmedim.

> The codes below the code are not functional. Maybe I'll need these codes in the future I did not delete the code.
