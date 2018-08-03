## FileOperation.py

### open_txt_file(txt_file_path: str) fonksiyonu:

txt_file_path ile belirtilen .txt uzantılı yazı dosyasını olduğu gibi açar. Str olarak geri döndürür.  
örnek: open_txt_file('deneme.txt')

> It opens the text file with the .txt extension specified by txt_file_path. Returns to Str.
> example: open_txt_file ('deneme.txt')

### open_all_txt(folder_path: str) fonksiyonu:

folder_path ile belirtilen klasör içerisindeki tüm .txt uzantılı yazı dosyalarını hafızaya alır. Tüm alt klasörleri de tarar. Str olarak geri döndürür.

> It memorizes all text files with extension .txt in folder specified by folder_path. All subfolders are also scanned. > Returns to Str.

### huddle_txt_files(folder_path: str, target_path: str, n_type=500000) fonksiyonu:

Bu fonksiyon folder_path ile belirtilen klasörü tüm alt klasörleri ile beraber tarayarak .txt uzantılı tüm dosyaları okur. n_type ile belirtilen satır sayısına ulaşıldığında target_path yolu ile belirtilen klasör içerisine 1.txt, 2.txt... şeklinde kaydeder. Özellikle büyük datalar ile uğraşırken yazıları bu şekilde dosyalamak büyük hız kazancı sağlıyor.  

> This function searches all folders with the .txt extension by scanning the folder specified by folder_path with all its subfolders. When the number of lines specified by n_type is reached, it stores 1.txt, 2.txt ... in the folder specified by target_path. Especially when you are dealing with big files, filing them in this way gives you great speed gains.

### open_and_count_all_txt(folder_path, nth=499999) fonksiyonu:

Bu fonksiyon folder_path ile belirtilen klasörü tüm alt klasörleri ile beraber tarayarak .txt uzantılı tüm dosyaları okur. nth ile belirlenen sınıra ulaştığında kelimeleri sayar ve döngüye devam eder. Sonuç olarak yazı içerisindeki tüm kelimeler sayılmış ve büyükten küçüğe doğru sıralanmış şekilde kelime listesi olarak döndürür.  

> This function searches all folders with the .txt extension by scanning the folder specified by folder_path with all its subfolders. When reaching the limit determined by nth, the words count and the loop continues. As a result, all the words in the text are counted and returned as a word list, sorted by size.

[('bir', 15),('iki', 12),('üç',8)]