# UXONIS Website

UXONIS icin HTML5, CSS3 ve vanilla JavaScript ile hazirlanmis statik kurumsal web sitesi.

## Lokal calistirma

Proje build adimi gerektirmez. `index.html` dosyasini tarayicida acabilirsiniz. Daha tutarli bir lokal sunucu icin proje klasorunde su komutu calistirin:

```bash
python3 -m http.server 8000
```

Ardindan `http://localhost:8000` adresini acin.

## Hosting'e yukleme

Tum proje klasorunu standart hosting'in public root dizinine yukleyin. `index.html`, `about.html`, `products.html`, `support.html` ve `contact.html` dosyalari ile `css/` ve `js/` klasorlerinin ayni yapida kalmasi yeterlidir.

## Logo

Header, footer ve favicon projeye eklenen `images/logo.png` dosyasini kullanir. Logo degistirilecekse ayni dosya adi ve konumu korunabilir; baska bir dosya kullanilacaksa bes HTML sayfasindaki `src="images/logo.png"` ve favicon referanslarini guncelleyin.

PetPlus urun adi, aciklamasi, verilen temel ozellikler ve `images/product/petplus-logo.jpeg` logosu sayfalara eklenmistir. Sirket adresi contact sayfasina eklenmistir.
