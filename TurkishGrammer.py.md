## TurkishGrammer.py

(English translation made by google translate.)

### wordtoten(word) fonksiyonu:

Gelen kelimeyi, sesli harfler "1", sessiz harfler "0" olmak üzere sayıya çevirir. String olarak geri döndürür.

The incoming word is converted to numbers with vowel letters "1" and quiet letters "0". Returns it as a String.

### to_lower(word) fonksiyonu:

Gelen string(yazı) veriyi küçük harfe çevirir.  

Converts incoming string(text) to lowercase.  

### to_upper(word) fonksiyonu:  

Gelen string(yazı) veriyi büyük harfe çevirir.  

The incoming string(text) is converted to upper case.  

### char_gram(word, n=2) fonksiyonu:

Kelimenin harflerinin n'li durumunu çıkarır.  
Örneğin;  

__Indicates the n-state of the word letters.__  
__For example;__  

``` python
char_gram('deneme', 2)  
```
['de', 'en', 'ne', 'em', 'me']

### word_gram(word_list: list, n=2) fonksiyonu:

Kelimelerin n'li durumunu çıkarır. Kelimeler liste olarak verilmelidir. Bir yazı içerisindeki kelimelerin listesini elde etme için TextStatistic'teki wordlist komutu kullanılabilir.

### spellword(word: str) fonksiyonu:

Türkçe heceleme algoritması. Heceleme sonucunda elde edilen hece sayısı, kelime içerisindeki sesli harf sayısına eşit değilse False döndürür. Heceleme doğru şekilde tamamlandıysa heceleri bir liste içerisinde geri döndürür.

### trmi_ksucontrol(word) fonksiyonu:

Küçük sesli uyumu kontrolü. True yada False döndürür.

### trmi_bsucontrol(word) fonksiyonu:

Büyük sesli uyumu kontrolü. True yada False döndürür.

### trmi_nb_uyumu(word) fonksiyonu:

Türkçe’de birleşik sözcük ve yer adları dışında n ve b sessizleri yan yana bulunmaz. True yada False döndürür.

### trmi_son_sessiz_uyumu(word) fonksiyonu:

Türkçe bir sözcüğün sonunda süreksiz yumuşak sessiz (b, c, d, g) bulunmaz, böyle sesler süreksiz sert sessizlere (p, ç, t, k) dönüşür. True yada False döndürür.

### trmi_ilk2_sessiz_uyumu(word) fonksiyonu:

Türkçe’de sözcük iki sessiz harf ile başlayamaz. True yada False döndürür.

### trmi_son3_sessiz_uyumu(word) fonksiyonu:

Türkçe’de sözcük üç sessiz harf ile bitemez. True yada False döndürür.

### trmi_son2_sessiz_uyumu(word) fonksiyonu:

Sözcük ya da hece sonunda belirli ünsüz çiftleri bulunabilir. True yada False döndürür.

### sessiz_uyumu(word) fonksiyonu:

Bu kurala göre, sert sessizlerden sonra sert sessiz veya sert karşılığı bulunmayan yumuşak sessiz gelebilir. “ç - f - h - k - p - s - ş – t” harflerinden sonra “ç - f - h - k - p - s - ş - t - l - m - n - r – y” harfleri gelmelidir. Sert karşılığı bulunmayan yumuşak sessizlerden sonra tüm sessizler gelebilir. “l - m - n - r – y” harflerinden sonra bütün sessiz harfler gelebilir. Sert karşılığı bulunan yumuşak sessizlerden sonra yumuşak sessizler gelebilir. “b - c - d - g - ğ - j - v – z” harflerinden sonra “b - c - d - g - ğ - j - v - z - l - m - n - r – y” harfleri gelmelidir. True yada False döndürür.