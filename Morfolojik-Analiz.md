## trnlp.morphology.TrnlpWord

***TrnlpWord klası sözlük ve kural tabanlı*** çalışan, kelimenin kök/gövde ve eklerini bulmak için hazırladığım bir algoritmadır.

trnlp bir kelimeyi analiz edebilmek için öncelikle sözlük yardımıyla  kelimenin muhtemel köklerini bulur. Muhtemel köklerden geri kalan kısım, ekler olarak ayrılır. Sırasıyla eklerden yapım ekleri ve çekim ekleri türetilmeye çalışılır. Eğer tüm harfler kullanılarak bir sonuca ulaşılmışsa bir sözlük şeklinde sonuç listesine eklenir. Eğer sonuç bulunamadıysa boş liste döndürür.

TrnlpWord klasından bir obje türetildikten sonra .setword komutu ile ***yeni kelime analizi*** yapılmalıdır. Her bir yeni obje türetildiğinde obje ile birlikte birçok sözlük dosyası da oluşturulduğundan sürekli yeni obje tanımlanması aşırı bellek tüketimine yol açacaktır. Bu yüzden tek bir örnek üzerinden yeni kelimelerin analizinin yapılması daha sağlıklı olacaktır.

Benim bilgisayarımda (İntel i5-2450M işlemci 4GB Bellek) kelime uzunluklarına bağlı olarak 1 saniyede yapılabilen analiz sayısı 2250 ile 3000 arasında değişmektedir.
  
***Kelime kök/gövde ve eklerini*** bulmak için yazdığım algoritmanın örnek kullanımı şu şekildedir:

``` python
from trnlp import TrnlpWord

obj = TrnlpWord()
obj.setword("arkadaşlar")
print(obj)

>> "arka(isim,sıfat)+daş{İi}[4_26]+lar{Çe}[1_1]"

obj.setword("Muvaffakiyetsizleştiricileştiriveremeyebileceklerimizdenmişsiniz")
print(obj)

>> muvaffakiyet(isim)+siz{İi}[4_4]+leş{İf}[5_5]+tir{Ff}[6_11]+ici{Fi}[7_3]+leş{İf}[5_5]+tir{Ff}[6_11]+iver{BfVer}[3_4]+eme{Ytsz}[3_19]+yebil{BfBil}[3_1]+ecek{Fs}[8_9]+ler{Çe}[1_1]+imiz{İe1ç}[1_4]+den{HeUzk}[1_23]+miş{EfGçMiş}[1_38]+siniz{EfKe2ç}[1_50]

```

Morfolojik analizde temel olarak üç sözlük tipi kullanılır. Bunlar;

1. Ana Sözlük:
    Temel kelimelerin bulunduğu sözlüktür. Özel isimleri ve kısaltmaları içermez. İsim, sıfat, fiil vb. türdeki kelimeleri içerir. 
2. Özel İsimler Sözlüğü:
    Özel isimlerin bulunduğu sözlüktür. Kişi adları, şehir isimleri, ülke isimleri vb. türdeki kelimeleri içerir. 
3. Kısaltmalar Sözlüğü:
    Kısaltmaların bulunduğu sözlüktür.

Ön tanımlı olarak "Ana Sözlük" ve "Özel İsimler Sözlüğü" aktif, "Kısaltmalar Sözlüğü" pasif durumdadır. Sözlükler istenildiği zaman aktif yada pasif duruma getirilebilir. Tüm sözlükler pasif duruma getirilirse "Ana Sözlük" otomatik olarak aktifleştirilir. Sözlüklerin kullanımını bir örnek ile açıklayalım;

``` python
from trnlp import TrnlpWord

obj = TrnlpWord()
obj.setword("esat")
print(obj)

>> "Esat(özel)"

obj.usepron = False
obj.setword("esat")
print(obj)

>> ""
```

Sözlük kullanımının aktif yada pasif seçiminin ***kelime girişinden önce*** yapılması gerekmektedir.

### ***.usemain***
Özel isimler sözlüğünün kullanımını aktif/pasif duruma getirir. True yada False boolen değerlerine eşitlenebilir.

### ***.usepron***
Özel isimler sözlüğünün kullanımını aktif/pasif duruma getirir. True yada False boolen değerlerine eşitlenebilir.

### ***.useabbr***
Kısaltmalar sözlüğünün kullanımını aktif/pasif duruma getirir. True yada False boolen değerlerine eşitlenebilir.

Sözlük dosyalarının ayrıntıları için wiki sayfasının ***Sözlükler*** bölümünü inceleyebilirsiniz.

### ***.get_base, .get_base_type***
Kelimenin bulunan muhtemel kökünü, ve türünü döndürür. 

``` python
from trnlp import TrnlpWord

obj = TrnlpWord()
obj.setword("arkadaşlar")
print(obj.get_base)

>> "arka"

print(obj.get_base_type)

>> "isim,sıfat"
```

### ***.get_stem, .get_stem_type***
Kelimenin bulunan muhtemel gövdesini, ve türünü döndürür. 

``` python
from trnlp import TrnlpWord

obj = TrnlpWord()
obj.setword("arkadaşlar")
print(obj.get_stem)

>> "arkadaş"

print(obj.get_stem_type)

>> "isim"
```

### ***.spelling()***
Kelimenin hecelerini liste içerisinde döndürür. Kelime hecelenemiyorsa boş liste döndürür.

``` python
from trnlp import TrnlpWord

obj = TrnlpWord()
obj.setword("arkadaşlar")
print(obj.spelling())

>> ['ar', 'ka', 'daş', 'lar']

```