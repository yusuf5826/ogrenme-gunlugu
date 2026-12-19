# HTTP Durum Kodları

## Nerede karşılaştım?
Tarayıcıda kırık bir bağlantıya tıkladığımda veya API isteği test ederken sayfanın yüklenmediğini gördüğümde karşılaştım.

## Ne öğrendim?
HTTP durum kodları ilk basamağına göre gruplanır; 4xx kodları istek veya yetki kaynaklı sorunları, 5xx kodları ise sunucu tarafındaki arızaları gösterir.

## Örnek
```text
GET /notlar.md -> 200 OK
GET /olmayan-dosya.md -> 404 Not Found
```

## Kaynak
[MDN HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
