## **TRNLP - TÜRKÇE DOĞAL DİL İŞLEME ARAÇLARI**

TRNLP ile Türkçe doğal dil işleme(ddi) için yardımcı yazılımlar geliştirmeyi hedefledim. Umarım çalışmalarınızda sizlere yardımcı olabilirim. TRNLP için bir kütüphaneden ziyade ddi araçları demek daha doğru olur. Kısaca TRNLP ile yapılabilecekleri listelersek;

* Kelime kök ve gövdesi bulma (Base, stem)
* Kelime ve kural tabanlı morfolojik analiz (Lemmatization)
* Yanlış yada Ascii karakterler kullanılarak yazılan kelimeler için öneri listesi (Spelling Corrector)
* Metin parçalama ve sayma işlemleri (Tokenization)

TRNLP her işlem için bir sözlüğe ihtiyaç duyar. TRNLP'yi indirdiğinizde bu sözlüklerde beraberinde gelmiş olacaktır. Şu an için sözlüklerde bir değişiklik yapma ya da sözlüğe ekleme yapma özelliği bulunmamaktadır. Tüm sözlükler .pickle dosyası olarak kaydedilmiş ve erişime açıktır. Gelecek versiyonda sözlüğe veri ekleme özelliğini de eklemeyi düşünüyorum. Yine de gerekli sözlük formatına bağlı kalmak kaydı ile manuel değişiklikler yapılabilir.

Her bölüm için ayrıntılı anlatımlar ilgili wiki sayfasında mevcuttur.

---
## **Welcome to the TURKISH NLP TOOLS wiki! 

(English translation made by google translate.)

I aimed to develop utilities for Turkish natural language processing (ddi) with TRNLP. I hope I can help you with your project. For TRNLP, it would be better to say ddi tools rather than a library. Briefly, if we list what can be done with TRNLP;

* Finding the word base and stem (Base, stem)
* Word and rule based morphological analysis (Lemmatization)
* Suggestion list for words written using wrong or Ascii characters (Spelling Corrector)
* Text shredding and counting operations (Tokenization)

TRNLP needs a dictionary for each transaction. When you download TRNLP, it will come with these dictionaries. Currently, there is no feature to change or add to dictionaries. All dictionaries are saved as .pickle files and are accessible. I think of adding the data adding feature to the dictionary in the next version. However, manual changes can be made, subject to the required dictionary format.

Detailed descriptions for each section are available on the relevant wiki page.
