## FileOperation.py

### open_txt_file(txt_file_path: str) fonksiyonu:

txt_file_path ile belirtilen .txt uzantılı yazı dosyasını olduğu gibi açar. Str olarak geri döndürür.  
örnek: open_txt_file('deneme.txt')

### open_all_txt(folder_path: str) fonksiyonu:

folder_path ile belirtilen klasör içerisindeki tüm .txt uzantılı yazı dosyalarını hafızaya alır. Tüm alt klasörleri de tarar. Str olarak geri döndürür.

### huddle_txt_files(folder_path: str, target_path: str, n_type=500000) fonksiyonu:

Bu fonksiyon folder_path ile belirtilen klasörü tüm alt klasörleri ile beraber tarayarak .txt uzantılı tüm dosyaları okur. n_type ile belirtilen satır sayısına ulaşıldığında target_path yolu ile belirtilen klasör içerisine 1.txt, 2.txt... şeklinde kaydeder. Özellikle büyük datalar ile uğraşırken yazıları bu şekilde dosyalamak büyük hız kazancı sağlıyor.  

### open_and_count_all_txt(folder_path, nth=499999) fonksiyonu:

Bu fonksiyon folder_path ile belirtilen klasörü tüm alt klasörleri ile beraber tarayarak .txt uzantılı tüm dosyaları okur. nth ile belirlenen sınıra ulaştığında kelimeleri sayar ve döngüye devam eder. Sonuç olarak yazı içerisindeki tüm kelimeler sayılmış ve büyükten küçüğe doğru sıralanmış şekilde kelime listesi olarak döndürür.  

[('bir', 15),('iki', 12),('üç',8)]