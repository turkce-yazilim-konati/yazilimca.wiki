İngilizce dilinde **if** sözcüğünün anlamı Türkiye Türkçesinde "**eğer, ise**", "else" ise "değilse" gibi sözcüklere denk gelir. Örnek olarak şu kodları inceleyebilirsiniz.

# Sözcükler

if = (söz başında) **eğer**, (söz sonunda) **ise**

elif = (söz başında) **değilse ****eğer**, **değili **-------- **ise**

else = **değilse**

# Türler
```python
//PYTHON
if a > b:
   print("a büyüktür b")
elif a == b:
   print("a eşittir b")
else:
   print("a küçüktür b")
```
```php
<?php
if ($a > $b) {
    echo "a büyüktür b";
} elseif ($a == $b) {
    echo "a eşittir b";
} else {
    echo "a küçüktür b";
}
?>
```
```php
<?php
if ($a > $b):
    echo "a büyüktür b";
elseif ($a == $b): // Sözcüklerin birleşik oluşuna dikkat!
    echo "a eşittir b";
else:
    echo "a küçüktür b";
endif;
?>
```
```c++
//C++
if (a > b) {
  cout << "a büyüktür b";
} else if (a == b) {
  cout << "a eşittir b";
} else {
  cout << "a küçüktür b";
}
```
# Türkçe Öneriler
```
eğer koşul:
   yaz("İşlem başladı!")
değilse:
   yaz("Kapalı!")
```

```
koşul ise:
   ("İşlem başladı!")yaz
değilse:
   ("Kapalı!")yaz
```
.