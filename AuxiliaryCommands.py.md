## AuxiliaryCommands.py

### timing(fnk) fonksiyonu:

Fonksiyonların süresini ölçmek için kullanıyorum.
Süresi ölçülecek fonksiyonun bir satır üzerine '@timing' yazmanız yeterli.
> I use it to measure the duration of the functions.  
> Just type '@timing' on a line of the function to be measured.

### unrepeated_list(lst) fonksiyonu:

Listeyi tekrarsız yapar.

> Makes the list irreversible.  

### nth_replace(string, old, new, n=1) fonksiyonu:

replace komutu tüm eşleşmeleri değiştirir. nth_replace sadece n ile belirtilen konumdaki karakteri yenisi ile değiştirir.

Örneğin:

> The replace command changes all matches. nth_replace replaces only the character at position n with new.  
> For example:

```python
yazi = 'deneme'
nth_replace(yazi, 'e', 'a', 2)
```

dename

### print_list_item(_list: list) fonksiyonu:

Listedeki her bir elemanı ayrı satıra yazdırır.

> Each item on the list prints a separate line.  

### tr_sozluk_yukle() fonksiyonu:

Veritabanından sözlüğü yükler.

> Loads the dictionary from the database.  

### lddistance(fword, sword) fonksiyonu:

Levenshtein Distance hesaplamasını yapar. İki kelimenin birbirine olan yakınlığını bulmak için hızlı bir algoritma.

> Levenshtein calculates the Distance. A fast algorithm to find the closeness of two lambs to each other.