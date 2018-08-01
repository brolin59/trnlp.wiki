### TextStatistic.py

## Statistic klası:

Yazı içerisindeki bazı istatistiksel bilgilerin hesaplandığı klastır. Klas içerisindeki fonksiyonlar ve kullanım şekilleri aşağıda gösterilmiştir.

``` python
yazi = 'Her hangi bir yazı str olarak tanımlanacaktır.'
ist = Statistic(yazi)
```

Sonrasında klas içerisindeki herhangi bir fonsiyon çağırılabilir.

Örneğin;

``` python
print(ist.wordlist())
```

## wordlist(self):

Yazı içerisindeki kelimelerin listesini verir. Liste olarak geri döndürür.

## count_lines(self):

Yazı içerisindeki satırları sayar.

## count_blank_lines(self):

Yazı içerisindeki boş satırları sayar.

## count_space(self):

Yazı içerisindeki boşluk karakterini sayar.

## count_points(self):

Yazı içerisindeki noktaları sayar.

## text_statistic(self):

30 farklı veriyi hesaplayarak ekrana yazdırır.

Kod içerisinde burada yer almayan tüm fonksiyonların açıklamaları bulunmaktadır. text_statistic fonksiyonuna ait örnek çıktı aşağıdaki gibidir.

``` python
    Yazının İstatistiksel Bilgileri :
    ------------------------------------------
    Toplam Satır Sayısı .....................: 5
    Toplam Boş Satır Sayısı .................: 3 / frq : %60.0 (Toplam Satır Sayısına Göre)
    Toplam Yazılı Satır Sayısı ..............: 2 / frq : %40.0 (Toplam Satır Sayısına Göre)
    ------------------------------------------
    Toplam Kelime Sayısı ....................: 127
    Tekrarsız Kelime Sayısı..................: 106
    En Çok Tekrarlanan ilk 5 Kelime .........: [('bir', 4, 3.1496062992125986), ('bu', 4, 3.1496062992125986), ('de', 2, 1.5748031496062993), ('olarak', 2, 1.5748031496062993), ('Python', 2, 1.5748031496062993)]
    ------------------------------------------
    Tüm Karakterin Sayısı ...................: 919
    Boşluk Karakteri Sayısı .................: 125 / frq : %13.601741022850925 (Tüm Karakterin Sayısına Göre)
    Toplam Rakam Sayısı .....................: 0 / frq : %0.0 (Tüm Karakterin Sayısına Göre)
    Rakamların Listesi ......................: []
    Özel Karakterlerin Sayısı ...............: 11 / frq : %1.1969532100108813 (Tüm Karakterin Sayısına Göre)
    Özel Karakterlerin Listesi...............: [('.', 11, 1.1969532100108813)]
    ------------------------------------------
    Tüm Harflerin Sayısı ....................: 775 / frq : %84.33079434167574 (Tüm Karakterin Sayısına Göre)
    Sesli Harflerin Sayısı ..................: 332 / frq : %42.83870967741935 (Tüm Harflerin Sayısına Göre)
    Sesli Harflerin Listesi .................: [('a', 94, 10.228509249183896), ('i', 83, 9.031556039173013), ('e', 60, 6.528835690968444), ('ı', 38, 4.134929270946682), ('o', 26, 2.8291621327529923), ('u', 15, 1.632208922742111), ('ö', 7, 0.7616974972796517), ('ü', 5, 0.544069640914037), ('A', 3, 0.3264417845484222), ('E', 1, 0.1088139281828074)]
    Sessiz Harflerin Sayısı .................: 443 / frq : %57.16129032258065 (Tüm Harflerin Sayısına Göre)
    Sessiz Harflerin Listesi ................: [('l', 58, 6.311207834602829), ('r', 49, 5.331882480957563), ('n', 46, 5.00544069640914), ('m', 42, 4.570184983677911), ('k', 32, 3.4820457018498367), ('d', 32, 3.4820457018498367), ('b', 28, 3.046789989118607), ('y', 25, 2.720348204570185), ('s', 21, 2.2850924918389555), ('ş', 18, 1.9586507072905333), ('t', 14, 1.5233949945593035), ('ğ', 13, 1.4145810663764962), ('ç', 11, 1.1969532100108813), ('z', 9, 0.9793253536452666), ('p', 6, 0.6528835690968444), ('f', 5, 0.544069640914037), ('g', 5, 0.544069640914037), ('c', 5, 0.544069640914037), ('v', 4, 0.4352557127312296), ('h', 4, 0.4352557127312296), ('D', 3, 0.3264417845484222), ('T', 2, 0.2176278563656148), ('Y', 2, 0.2176278563656148), ('P', 2, 0.2176278563656148), ('j', 2, 0.2176278563656148), ('B', 1, 0.1088139281828074), ('W', 1, 0.1088139281828074), ('K', 1, 0.1088139281828074), ('N', 1, 0.1088139281828074), ('H', 1, 0.1088139281828074)]
    ------------------------------------------
    Büyük Harflerin Sayısı ..................: 18 / frq : %2.3225806451612905 (Tüm Harflerin Sayısına Göre)
    Büyük Harfle Başlayan Kelimelerin Sayısı : 18 / frq : %14.173228346456693 (Toplam Kelime Sayısına Göre)
    Büyük Harfli ilk 5 Kelime ...............: [('Türkçe', 2, 11.11111111111111), ('Aslında', 2, 11.11111111111111), ('Doğal', 2, 11.11111111111111), ('Python', 2, 11.11111111111111), ('Az', 1, 5.555555555555555)]
    Küçük Harflerin Sayısı ..................: 757 / frq : %97.6774193548387 (Tüm Harflerin Sayısına Göre)
```