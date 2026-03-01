# Modern Todo List Application

Bu proje, temel web teknolojileri kullanılarak geliştirilmiş, verileri tarayıcı hafızasında (LocalStorage) saklayan dinamik bir görev yönetim uygulamasıdır. Proje, hem arayüz tasarımı hem de fonksiyonel kod yapısı ile modern web geliştirme standartlarını örneklemektedir.



## 🛠 Teknik Özellikler ve Yetenekler

Uygulamanın çekirdek yapısı aşağıdaki teknik yetenekler üzerine kurulmuştur:

* **Kalıcı Veri Yönetimi (LocalStorage):** JavaScript `localStorage` API'si kullanılarak verilerin tarayıcı oturumları arasında korunması sağlanmıştır. Sayfa yenilendiğinde veriler `JSON.parse` ile çekilerek DOM'a tekrar basılır.
* **Dinamik DOM Manipülasyonu:** Yeni görev ekleme, silme ve filtreleme işlemleri sayfayı yenilemeden JavaScript ile anlık olarak gerçekleştirilir.
* **Gelişmiş Filtreleme Mantığı:** `keyup` event listener yapısı ile liste içerisindeki görevler arasında metin tabanlı, anlık arama (real-time search) yapılabilmektedir.
* **Event Delegation:** Silme işlemleri gibi dinamik olarak oluşan elementlerin yönetimi, performans odaklı "event delegation" yaklaşımı ile ana kapsayıcı üzerinden kontrol edilir.
* **Responsive UI:** Bootstrap 5 grid sistemi ve özel CSS (Glassmorphism) kullanılarak tüm cihazlarda sorunsuz bir görüntüleme deneyimi sağlanmıştır.

## 💻 Kod Yapısı Hakkında

Projenin JavaScript tarafında kullanılan temel fonksiyonlar ve görevleri:

* **`addTodo`**: Form submit edildiğinde input değerini alır, boşluk kontrolü yapar ve hem arayüze hem de depolama birimine veriyi gönderir.
* **`addTodoToUI`**: Parametre olarak aldığı metni, gerekli HTML elementlerini (`li`, `a`, `i`) oluşturarak dinamik bir şekilde DOM ağacına ekler.
* **`checkTodoFromStorage`**: LocalStorage içerisinde veri olup olmadığını kontrol eder; yoksa boş bir array, varsa mevcut verileri döndürür.
* **`filter`**: Liste içerisindeki elementlerin `textContent` değerlerini kullanıcı girdisi ile karşılaştırarak `display` özelliklerini (block/none) anlık olarak değiştirir.


## 🚀 Kullanılan Teknolojiler

* **Dil:** Vanilla JavaScript (ES6+)
* **CSS Çerçevesi:** Bootstrap 5.3.0
* **İkon Seti:** Font Awesome 6.4.0

![Uygulama Ekran Görüntüsü](screenshot.png)