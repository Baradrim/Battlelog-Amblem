## Bir Amblemi Dışa Aktarma

1. [Battlelog](http://battlelog.battlefield.com/bf4/) hesabınıza giriş yapın.
2. [Amblem Özelleştir](http://battlelog.battlefield.com/bf4/emblem/edit/personal) sayfasını ziyaret edin.
3. Dışa aktarmak istediğiniz amblemi seçin.
4. Konsolu açın (Ctrl-Shift-J).
5. Aşağıdaki kod parçasını konsola girerek ham amblem verilerini panoya kopyalayın:  
   `copy('emblem.emblem.load('+JSON.stringify(emblem.emblem.data,null,2)+');');`
6. Kopyaladığınız veriyi kullanışlı bir yere yapıştırın, örneğin bir gist. Ne olursa olsun.
7. Konsolu kapatın (Ctrl-Shift-J).

## Bir Amblemi İçe Aktarma

1. [Battlelog](http://battlelog.battlefield.com/bf4/) hesabınıza giriş yapın.
2. [Amblem Özelleştir](http://battlelog.battlefield.com/bf4/emblem/edit/personal) sayfasını ziyaret edin.
3. Yeni, boş bir amblem oluşturmak için "+ EKLE" düğmesine tıklayın.
4. Konsolu açın (Ctrl-Shift-J).
5. Daha önce dışa aktardığınız bir amblemin içeriğini konsola yapıştırın ve Enter tuşuna basın. `emblem.emblem.load` ile başlayan ve `;` ile biten tüm veriyi aldığınızdan emin olun. (Şimdi tüm katmanlarıyla birlikte amblemi yüklenmiş olarak görmelisiniz.)
6. Konsolu kapatın (Ctrl-Shift-J).
7. Sağ üst köşedeki "KAYDET VE KULLAN" düğmesine tıklayın.

<details>
  <summary>Kodu görmek için tıklayın</summary>
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
</details>

## Notlar

* Premium üyelerin amblemleri için 40 obje sınırı vardır.
* Premium olmayan üyelerin amblemleri için 20 obje sınırı vardır.
* Sadece Chrome tarayıcısında test edilmiştir.

## Örnekler

![BF4 amblem örnekleri](http://benalman.com/grab/b753fb.png)

Keyfini çıkarın!
