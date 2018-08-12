## MorphologicalLR.py

### replace_cap_letter(word):

Şapkalı harfleri normale çeviriyoruz.
('â', 'a'), ('ê', 'e'), ('î', 'i'), ('ô', 'o'), ('û', 'u')

> We are translating the hat letters to normal.

### son_sesli_bul(kelimecik):

Fonksiyona gelen yazının son sesli harfini bulur.

> Finds the last vowel of the text in the function.

### ClsEkBul(word):

MorphologicalLR sözlük ve kural tabanlı çalışan kök/gövde ve kelimenin eklerini bulmak için hazırladığım bir algoritmadır. Halen test aşamasında olduğum için eksikleri yada hataları olabilir. Henüz işin başındayız diyebiliriz.

Şu an için yapım eklerini tanımlamadım. Sözlüğü oluşturmak baya bir meşakkatli oldu ve çok zamanımı aldı. Halen eksikleri ve yanlışları olmasına rağmen yine de iş görür durumda sözlük dosyası. Sözlük dosyasını Data/tr_NLP.sqlite içinde bulabilirsiniz.

Kelime kök/gövde ve eklerini bulmak için yazdığım algoritmanın örnek kullanımı şu şekildedir:

> MorphologicalLR is an algorithm I have prepared to find dictionary and rule-based root / stem and camel inserts. Since I am still in the test phase, there may be some mistakes. We can still say we're at work.

> I have not identified the construction inserts for the moment. Creating the dictionary was a bit of a hassle and took a lot of time. The dictionary file is still in the works if it is still missing and there are mistakes. You can find the dictionary file in Data / tr_NLP.sqlite.

> The example usage of the algorithm I wrote to find the word stem / body and its attachments is as follows:

```python
from Morphological.MorphologicalLR import ClsEkBul as cb
kelime = cb.('oğlumun')
print('Kelime kök/gövdesi : ', kelime.stems)
print('Eklere ayrılmış hali : ', kelime.result)
  
Kelime kök/gövdesi : ['oğl{oğul}(isim)']
Eklere ayrılmış hali : ['oğl{oğul}(isim)+um(1. Tekil Kişi İyelik Eki){içe-2}+un(İlgi Hal Eki/Tamlayan Eki){içe-17}']
```

Kelime ve kural tabanlı bir yapı oluşturduğumuz için çoğu zaman birden fazla sonuç dönecektir. Örneğin;

> Since we are building a structure based on words and rules, we will often have more than one result. For example;

```python
from Morphological.MorphologicalLR import ClsEkBul as cb
kelime = cb.('aldım')
print('Kelime kök/gövdesi : ', kelime.stems)
print('Eklere ayrılmış hali : ', kelime.result)
  
Kelime kök/gövdesi : ['al(isim)', 'al(sıfat)', 'al(fiil)']
Eklere ayrılmış hali : ['al(isim)+dı(Hikaye){iefe-2}+m(1. Tekil Kişi){iefe-9}', 'al(sıfat)+dı(Hikaye){iefe-2}+m(1. Tekil Kişi){iefe-9}', 'al(fiil)+dı(Bilinen Geçmiş Zaman){fçe-1}+m(1. tekil kişi){fçe-24}']
```