### sozluk_tekli.txt

Yazılımın alt yapısını oluşturan sözlük dosyasıdır. Her satır bir kelimeyi ve bu kelimenin özelliklerini barındırır. Her özellik tab ile ayrılmıştır. Her ****tab**** ile ayrılmış kısmı bir ****sütun**** olarak düşünürsek;

1. Sütun: Kelimeyi
2. Sütun: Kelimenin türünü (isim,sıfat,fiil vs...)
3. Sütun: Eğer kelimede ses olayı varsa bunu belirten açıklamayı
4. Sütun: Kelimenin hangi alanda kullanıldığını
5. Sütun: Eğer yabancı bir kelime ise kelimenin kökenini

gösterir. 1. sütundaki kelimelerin içinde sık kullanılan bazı kelimelerin yapım eki almış hali de mevcuttur. Eğer bir kelime birden fazla kelime türünü içinde barındırıyorsa her biri ayrı satıra yazılır. Örneğin 'al' kelimesi hem ****isim**** hem ****sıfat**** hem de ****fiil**** olabilir. Bunların her biri ****ayrı satıra**** yazılır.

Üçüncü sütundaki ses olayları da bir ****bayrak ifade**** ve ****parantez içinde**** kelimenin ses olayından sonraki hali şeklinde tutulur. Örneğin ****'akışkanlık'**** kelimesinde ünsüz yumuşaması özelliği ****'YUM'**** ifadesi ile belirtilirken hemen yanına parantez içinde ****'akışkanlığ'**** şeklinde ses olayından sonraki hali belirtilmiştir.

* hafızlık	isim	YUM(hafızlığ)	0	0
* hak	isim	UZT(hakk)	din b.	0

gibi...

Sözlükte kullanılan bayrak ifadeler:

* YUM : Ünsüz Yumuşaması
* UZT : Ünsüz Türemesi
* SZD : Ünlü Düşmesi

Sözlük dosyasında __yanlışlar__ yada __eksikler__ olabilir. Zaman içerisinde yanlışların düzeltileceğini ve eksiklerin tamamlanacağını düşünüyorum.