# KOD OKUMA DOSYASI

## Budak Atölye — HTML & CSS Kod Okuma ve Hata Avı

Bu soruları düzeltmeleri yapmadan önce cevaplamış bulunmaktayım.

### 1. Sayfa iskeleti

**1.** `index.html` içindeki `<head>` bölümünde hangi etiketler var? Her birinin görevini bir cümleyle yaz.

- `<meta charset="">`: Sayfanın hangi karakter kodlamasıyla okunması gerektiğini belirtir.
- `<title></title>`: Web sitesinin adının yazıldığı etikettir.
- `<link rel="" href="">`: Bağlanan dosyanın türünü belirtir ve URL veya dosya yolu üzerinden bağlantı kurmamızı sağlar.

**2.** `<meta charset="UTF-8">` olmasaydı Türkçe karakterlerde ne olurdu?

- Noktalı Türkçe karakterler bozuk görünebilirdi.

**3.** `iletisim.html` dosyasının `<head>` bölümünü `index.html` ile karşılaştır. İki dosya arasında `head` içinde hangi farkları görüyorsun?

- İletişim sayfasında sitenin responsive görünmesini sağlayan bir etiket bulunuyor:
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`

**4.** `<meta name="viewport">` etiketi ne işe yarar? Bu etiket olmadan telefonda sayfa nasıl görünür?

- Site mobil cihazlarda masaüstü görünümündeymiş gibi açılabilir ve kullanım zorluğu oluşturabilir. Ayrıca yazdığımız media query kodlarının beklediğimiz şekilde uygulanmasını etkileyebilir.

**5.** Sayfanın ana bölümlerini sırasıyla yaz (`header`, `main` içindeki `section`’lar, `footer`). Her `section`’ın amacını tek cümleyle açıkla.

- **Header:** Sayfanın üst bölümüdür. Markanın logosu ve gezinme menüsü burada bulunur.
- **Main:** Sayfanın ana içeriğini oluşturur ve `section` etiketleriyle bölümlere ayrılır.
- **Section:** Hero section, ziyaretçileri karşılayan bölümdür. Hizmetler bölümünde müşterilere sunulan hizmetlerden bahsedilir. Ürünler bölümünde ise ürün kartları oluşturulur.
- **Footer:** Sayfanın alt bölümüdür. İletişim bilgileri ve copyright bilgisi burada bulunur.

### 2. Linkler ve id’ler

**1.** Menüdeki her linkin `href` değerini ve gittiği bölümün `id` değerini bir tabloya yaz. Eşleşmeyen var mı?

| Link metni | href | Hedef bölümün id’si | Eşleşiyor mu? |
|---|---|---|---|
| Hizmetler | #hizmetler | hizmetler | Evet |
| Ürünler | #urunler | urunler | Evet |
| Nasıl Çalışırız? | #nasil-calisiriz | surec | Hayır |
| Yorumlar | #yorumlar | yorumlar | Evet |
| İletişim | iletisim.html | iletisim.html | Evet |

**2.** `iletisim.html` içindeki menüde linkler neden `#urunler` değil de `index.html#urunler` şeklinde yazılmış?

- Çünkü ana sayfamız `index.html` dosyasıdır. Bu nedenle bağlantının önce ana sayfaya yönlendirilmesi, ardından ilgili bölüme gitmesi gerekir.

**3.** Menüdeki `<li>` etiketlerini incele. Her `<a>` etiketi kapatılmış mı?

- Hayır, bazı `<a>` etiketleri kapatılmamış.

### 3. Görseller ve dosya yolları

**1.** `img/` klasöründe hangi dosyalar var? Dosya adlarını ve uzantılarını yaz.

- duvar-rafi.svg
- hero.svg
- kesme-tahtasi.svg
- kitaplik.svg
- logo.svg
- masa.svg
- sandalye.svg
- sehpa.svg

**2.** `index.html` içindeki her `<img>` etiketinin `src` değerini bu dosya listesiyle karşılaştır. Klasör adı ya da uzantısı tutmayan var mı?

- Evet, `sandalye.svg` dosyasının uzantısı HTML içerisinde PNG olarak girilmiş.

**3.** `alt` özniteliği ne işe yarar? Kimler için önemlidir? `alt`’ı eksik olan bir görsel var mı?

- Evet, `kesme-tahtasi.svg` görseline `alt` değeri eklenmemiş. Görsel yüklenmediğinde `alt` kısmındaki açıklama görüntülenir. Ayrıca ekran okuyucu kullanan kişilerin görselin ne olduğunu anlamasına yardımcı olur.

**4.** CSS dosyasında hero arka planı `url("../img/hero.svg")` şeklinde yazılmış. Buradaki `../` ne anlama geliyor? Neden `img/hero.svg` yazılmamış?

- Çünkü `../` ifadesi, CSS dosyasının bulunduğu klasörden bir üst klasöre çıkmamızı sağlar. Böylece CSS klasöründen çıkıp `img` klasöründeki görsele ulaşabiliriz.

**5.** `iletisim.html` CSS dosyasını hangi yolla çağırıyor? Bu yol doğru klasörü gösteriyor mu?

- `<link rel="" href="">` etiketi kullanılmış ve doğru klasörü gösteriyor.

### 4. Başlıklar, listeler ve tablo

**1.** `index.html` içindeki bütün başlıkları (`h1`–`h6`) sırasıyla listele. Kaç tane `h1` var? Başlık seviyesi atlanan bir yer var mı?

- h1: 2 adet
- h2: 2 adet
- h3: 12 adet
- h4: Yok
- h5: 1 adet (h3 olması gerekiyordu.)
- h6: Yok

**2.** Süreç bölümünde neden `<ul>` değil de `<ol>` kullanılmış?

- Çünkü adımların numaralandırılarak ve belirli bir sırayla gösterilmesi istenmiş.

**3.** `<ol>` ve `<ul>` etiketlerinin içine doğrudan hangi etiket yazılabilir? Süreç bölümündeki 4. adım bu kurala uyuyor mu?

- `<li></li>` etiketi kullanılmalıdır. Süreç bölümündeki 4. adım bu kurala uymuyor.

**4.** Çalışma saatleri tablosundaki `thead`, `tbody`, `tr`, `th` ve `td` etiketlerinin görevini yaz.

- `<thead>`: Tablonun başlık kısmını gösterir.
- `<tbody>`: Tablonun ana veri bölümüdür. Saatler burada gösterilir.
- `<tr>`: Tablodaki satırları oluşturur ve satırdaki hücreleri gruplar.
- `<th>`: Başlık hücresidir ve genellikle başlık kısmında kullanılır.
- `<td>`: Veri hücresidir.

**5.** Tablonun her satırını incele. Hepsi aynı yapıda mı?

- Evet, bütün satırlar aynı yapıda görünüyor.

### 5. Form

**1.** `label` etiketindeki `for` özniteliği ile `input` etiketindeki `id` arasında nasıl bir bağ var? Bu bağ kurulduğunda kullanıcı ne kazanır?

- `for` ve `id` değerleri aynı olmalıdır. Böylece yazı ile giriş kutusu birbirine bağlanır ve kullanıcı etikete tıkladığında doğrudan ilgili kutuya geçebilir.

**2.** Formdaki her `label` için `for` değerini, karşısındaki `input`'un `id` değerini yaz. Eşleşmeyen var mı?

- adsoyad = adsoyad
- email = eposta (Eşleşmiyor.)
- telefon = telefon
- hizmet = hizmet
- mesaj = mesaj

**3.** `type="email"` ile `type="text"` arasındaki fark ne? Telefon alanı için hangi `type` kullanılmış?

- `type="email"`: E-posta adresi girebilmek için kullanılır.
- `type="text"`: Genel metin girişleri için kullanılır.
- Telefon alanında `type="tel"` kullanılmıştır.

**4.** `name` özniteliği olmayan bir input form gönderildiğinde ne olur?

- Sunucu, `name` özniteliği olmayan input alanının değerini form verisi olarak alamaz. Yani kullanıcı isim girse bile bu veri form gönderiminde iletilmez.

**5.** Radyo butonlarında `name` değeri neden hepsinde aynı olmalı? Kodda öyle mi?

- Tek seçenekli sorularda radio butonlarının `name` değerleri aynı olmalıdır. Böylece kullanıcı birden fazla seçenek yerine yalnızca bir seçenek işaretleyebilir. Kodda ise `name` değerleri farklı yazılmış.

**6.** `required` özniteliği ne işe yarar? Hangi alanların zorunlu olması mantıklı?

- Doldurulması zorunlu olan alanlarda kullanılır. Örneğin, alışveriş sitelerinde müşteriye ulaşılabilmesi için e-posta ve telefon alanlarının zorunlu olması mantıklıdır.

**7.** `<button type="submit">` ile `<button type="button">` arasındaki fark ne?

- `submit`, formu göndermek için kullanılır. `button` ise genel amaçlı bir butondur. Örneğin, menü veya karanlık mod butonlarında kullanılabilir.

### 6. CSS okuma

**1.** `:root` içinde tanımlanan değişkenleri listele. `var(--color-primary)` yazımı ne anlama gelir?

```css
:root {
  --color-primary: #b07a45;
  --color-primary-dark: #7a4f2a;
  --color-bg: #fbf7f1;
  --color-bg-alt: #f3e9dc;
  --color-text: #2e2219;
  --color-muted: #6f6257;
  --color-white: #ffffff;
  --font-heading: "Playfair Display", Georgia, serif;
  --font-body: "Inter", Arial, sans-serif;
  --radius: 14px;
  --shadow: 0 10px 30px rgba(46, 34, 25, 0.08);
}
```

- `var(--color-primary)` yazarak `:root` içerisinde tanımlanan bu değeri kullanabiliriz. Böylece değişkeni çağırmış oluruz.

**2.** CSS dosyasında kullanılan her `var(--...)` ifadesinin `:root` içinde tanımlı olup olmadığını kontrol et. Tanımsız olan var mı?

- Hepsi tanımlanmış.

**3.** `.header-inner` içinde `justify-content` ve `align-items` kullanılmış. Bu iki özellik hangi `display` değeriyle birlikte çalışır?

- `display: flex` ile çalışırlar.

**4.** Bir CSS satırının sonunda noktalı virgül unutulursa ne olur? Sadece o satır mı bozulur?

- Genellikle noktalı virgülün unutulduğu satırdaki CSS bildirimi ile sonraki bildirim etkilenebilir. Ancak her zaman süslü parantez içindeki tüm kodlar bozulmaz.

**5.** `padding: 20 22 24;` gibi bir tanım neden çalışmaz? `0` değeri için birim yazmak gerekir mi?

- Çünkü 0 dışındaki sayılara birim eklemek gerekir. Ancak 0 değerine birim eklemesek de olur.

**6.** `#b07a4` geçerli bir renk kodu mu? HEX renk kodları kaç karakterli olabilir?

- Hayır, geçerli bir renk kodu değildir. HEX renk kodları 3 veya 6 karakterli olabilir.

**7.** `repeat(3, 1fr)` ifadesinde `3` ve `1fr` ne anlama geliyor?

- CSS Grid sisteminde kullanılır. Üç tane eşit genişlikte sütun oluşturmak için kullanılmıştır.

**8.** `.badge` sınıfı `position: absolute` kullanıyor. Absolute bir eleman konumunu neye göre belirler? Rozetlerin kartın köşesinde durması için kartın kendisinde ne olmalı?

- Kartta `position: relative` olmalıdır. Böylece `absolute` ile konumlandırılan rozet, kartı referans alarak kartın içinde istenilen konuma yerleştirilebilir.

**9.** Media query’lerde `max-width: 900px` ne demek? Birim yazılmazsa ne olur?

- Ekran genişliği 900px veya daha düşük olduğunda belirtilen CSS değerlerinin uygulanacağını ifade eder. Birim yazılmazsa değer geçersiz olur.

**10.** HTML’deki hero başlığının `class` değerini, CSS’teki seçiciyle karşılaştır. Aynı mı?

- Hayır, `hero-title` kısmında bir hata yapılmış.

### 7. Kendi testlerin

Siteyi düzeltmeden önce aşağıdaki testleri yap ve sonucu yaz:

| Test | Şu anki sonuç | Olması gereken |
|---|---|---|
| Menüde “Nasıl Çalışırız?” linkine tıkla | Bir şey olmadı. | Beni Nasıl Çalışırız? alanına götürmesi gerekiyordu. |
| Ürünler bölümündeki görselleri say | 6 ürün var, ancak 2'sinin görseli gözükmüyor. | Tüm görsellerin görünmesi gerekiyor. |
| İletişim sayfasını aç | Media query uygulanmamış. | Telefonlarda kullanılabilir olması için gerekli değerler girilmeli. |
| Formda “E-posta” yazısına tıkla | Yazı kutuyla bağlantılı değildi. | Tıkladığımda doğrudan kutuya yazabilmem gerekiyordu. |
| Boş formu gönder | Herhangi bir şey olmadı. | Sanırım butonun `type` değeri `submit` olarak girilmemişti. |
| İki farklı ahşap türünü aynı anda seçmeye çalış | İki seçeneği de seçebiliyorum. | Tek seçenekli olması gerektiği için ikisini aynı anda seçememeliydim. |
| Sayfayı 390px genişlikte aç | Sağ taraftaki yazılar görünmedi. | Sayfanın responsive olması gerekiyordu. |

### 8. Kısa değerlendirme

**1. En çok zorlandığın hata hangisiydi? Neden?**

- CSS hatalarında zorlandığım oldu. Özellikle `position: absolute` ve `position: relative` özelliklerinin birbirleriyle olan bağlantısını bilmiyordum. Bu yüzden konuyu hatayı bulmakta zorlandım.

**2. Geliştirici Araçları’nın hangi sekmesi sana en çok yardım etti? Bir örnek ver.**

- Console kısmı bana çok yardımcı oldu. Hatalarımı kırmızı renkte gösterdiği için bunları görüp düzeltme fırsatım oldu.

**3. Bir sonraki projende bu hatalardan hangilerini baştan yapmamaya dikkat edeceksin?**

- Özellikle CSS kısmında hangi kodların birbiriyle bağlantılı olduğunu unutmamaya dikkat edeceğim. Böylece kodlarımı çok daha rahat düzenleyebileceğim.
