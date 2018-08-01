## MorphologicalLR.py

### replace_cap_letter(word):

Şapkalı harfleri normale çeviriyoruz.
('â', 'a'), ('ê', 'e'), ('î', 'i'), ('ô', 'o'), ('û', 'u')

### son_sesli_bul(kelimecik):

Fonksiyona gelen yazının son sesli harfini bulur.

### ClsEkBul(word):

MorphologicalLR sözlük ve kural tabanlı çalışan kök/gövde ve kelimenin eklerini bulmak için hazırladığım bir algoritmadır. Halen test aşamasında olduğum için eksikleri yada hataları olabilir. Henüz işin başındayız diyebiliriz.

Şu an için yapım eklerini tanımlamadım. Sözlüğü oluşturmak baya bir meşakkatli oldu ve çok zamanımı aldı. Halen eksikleri ve yanlışları olmasına rağmen yine de iş görür durumda sözlük dosyası. Sözlük dosyasını Data/tr_NLP.sqlite içinde bulabilirsiniz.

Kelime kök/gövde ve eklerini bulmak için yazdığım algoritmanın örnek kullanımı şu şekildedir:

```python
from Morphological.MorphologicalLR import ClsEkBul as cb
kelime = cb.('oğlumun')
print('Kelime kök/gövdesi : ', kelime.stems)
print('Eklere ayrılmış hali : ', kelime.result)
  
Kelime kök/gövdesi : ['oğul(isim)']
Eklere ayrılmış hali : ['oğul(isim)+um(2-1. tekil kişi){içe}+un(17-Tamlama eki){içe}']
```

Kelime ve kural tabanlı bir yapı oluşturduğumuz için çoğu zaman birden fazla sonuç dönecektir. Örneğin;

```python
from Morphological.MorphologicalLR import ClsEkBul as cb
kelime = cb.('aldım')
print('Kelime kök/gövdesi : ', kelime.stems)
print('Eklere ayrılmış hali : ', kelime.result)
  
Kelime kök/gövdesi : ['al(isim)', 'al(fiil)']
Eklere ayrılmış hali : ['al(fiil)+dı(1-Bilinen Geçmiş Zaman){fçe}+m(26-1. tekil kişi){fçe}', 'al(isim)+dı(2-Hikaye){iefe}+m(9-1. tekil kişi){iefe}']
```