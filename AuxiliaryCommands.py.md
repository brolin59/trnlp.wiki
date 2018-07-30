## AuxiliaryCommands.py

### timing(fnk) fonksiyonu:

Fonksiyonların süresini ölçmek için kullanıyorum.
Süresi ölçülecek fonksiyonun bir satır üzerine '@timing' yazmanız yeterli.

### unrepeated_list(lst) fonksiyonu:

Listeyi tekrarsız yapar.

### nth_replace(string, old, new, n=1) fonksiyonu:

replace komutu tüm eşleşmeleri değiştirir. nth_replace sadece n ile belirtilen konumdaki karakteri yenisi ile değiştirir.

Örneğin:

```python
yazi = 'deneme'
nth_replace(yazi, 'e', 'a', 2)
```

dename

### print_list_item(_list: list) fonksiyonu:

Listedeki her bir elemanı ayrı satıra yazdırır.

### tr_sozluk_yukle() fonksiyonu:

Veritabanından sözlüğü yükler.

### lddistance(fword, sword) fonksiyonu:

Levenshtein Distance hesaplamasını yapar. İki kelimenin birbirine olan yakınlığını bulmak için hızlı bir algoritma.
