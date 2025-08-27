**1C:Jet kullanmaya hazırlık: Yeni kullanıcılar için adım adım kılavuz**

# 1\. 1C:Jet tabanınızı açmak için kısayol oluşturun

1C:Jet'i belirli bir veritabanıyla açmayı kolaylaştırmak için önceden doldurulmuş başlatma parametreleriyle bir kısayol oluşturun. Böylece hem zaman kazanabilir hem de deneyimsiz kullanıcıların yapabileceği hataların önüne geçmiş olursunuz.

Bu adım **isteğe bağlıdır** fakat kullanım kolaylığı bakımından önerilir.

## **Kısayol oluşturma:**

1. Masaüstünüzde **New → Shortcut**'a (Yeni → Kısayol) tıklayın.

2. Kısayol adresinde, kurulumunuza bağlı olarak uygun komutu girin.

   ## **Dosya bazlı veritabanı için:**

"C:\\Program Files\\1cv8\\\<version\>\\bin\\1cv8.exe" enterprise /F"E:\\base\\Jet"

`"C:\Program Files\1cv8\<version>\bin\1cv8.exe"` 1C platformunuzun yoludur.  
`F` dosya bazlı erişim anlamına gelir.  
`E:\base\Jet` 1C infobase'inizin yoludur.

Kullanıcı adı ve şifre de ekleyebilirsiniz:

"C:\\Program Files\\1cv8\\\<version\>\\bin\\1cv8.exe" enterprise /F"E:\\base\\Jet" /N"Administrator" /P""

`N` kullanıcı adıdır.  
`P` şifredir (gerekli değilse boş bırakın).

## **Sunucu bazlı veritabanı için:**

"C:\\Program Files\\1cv8\\\<version\>\\bin\\1cv8.exe" enterprise /S"Srv\\JetBase"

`"C:\Program Files\1cv8\<version>\bin\1cv8.exe"` 1C platformunuzun yoludur.  
`S` sunucu bağlantısı anlamına gelir.  
`Srv` 1C sunucusunun yüklü olduğu bilgisayarın adıdır.  
`JetBase` infobase'in adıdır.

## **Son adım:**

3. Kısayolunuza bir ad verin (ör. **1C-Jet**).

4. Tabanınızı önceden ayarlanmış bilgilerle doğrudan açmak için bu kısayola çift tıklayın.

**Bunun önemi**: Kısayol kullanmak hem işinizi hızlandırır hem de sizin ve ekibinizin daima doğru tabanı açmasını sağlar.

![][image1]  
![][image2]  
![][image3]

![][image4]  
---

# 2\. Panelleri ve bölümleri ayarlayın, çalışma alanınızı özelleştirin

1C:Jet'te 1C veritabanınıza bağlandıktan sonra uygulama arayüzünü kendi rolünüze ve günlük görevlerinize göre ayarlamanız önemlidir. Arayüzde nelerin görüneceğini, belgelerle ve raporlarla nasıl çalışacağınızı ayarlayabilirsiniz.

Bu adım **isteğe bağlıdır** fakat kullanım kolaylığı bakımından önerilir.

## **Panelleri özelleştirin**

* **Ayarlar → Panel ayarları** menüsünü açın.

* En çok kullandıklarınıza kolayca erişmek için panel ayarlarınızı yapın.

  ![][image5]

  ![][image6]

## **Bölümleri (alt sistemleri) özelleştirin**

Çalışma alanınızı daha kullanışlı hale getirmek için:

* **Ayarlar → Bölüm paneli ayarları** **menüsünü açın.**

* **Kullanmadığınız alt sistemleri gizleyin** (ör. Yönetim, İş yeri, Ambarlar).

* Sadece ihtiyacınız olanları tutun: Satış, Satın alma, Finans vb.

Böylece görsel karmaşa azaltılarak kullanıcıların sık kullandıkları özelliklere odaklanmaları sağlanır.

Daha sonra rolünüz veya görevleriniz değişirse, gizlediğiniz bölümleri tekrar etkinleştirebilirsiniz.

![][image7]

## **Öğeleri favorilere ekleyin / geçmiş panelini kullanın**

Sık kullandığınız raporlar veya belgeler varsa:

* **`Öğe adının yanındaki ⭐ yıldız simgesine tıklayın`** (listede veya açık sekmede).

* Öğe **Sık kullanılanlar** paneline eklenir ve tek tıklamayla erişilebilir.

Bu şekilde, ihtiyaç duyduğunuz araçlarla size özel bir çalışma alanı oluşturabilirsiniz.

En son kullanılan belgeleri ve raporları takip edebileceğiniz **Geçmiş** panelinde yapabilecekleriniz:

* Daha önce kullandığınız öğelere kolayca dönebilmek

* Tekrar tekrar arama ve filtre ayarlama işlerinden kurtulmak

Bu özellikle de gün içinde birçok kez döndüğünüz görevler için kullanışlıdır.

## **Formları özelleştirin**

Formların görünümünü ve hangi alanların görülebileceğini belirleyebilirsiniz.

### "Formu değiştir" komutunun kullanımı:

* Açık olan herhangi bir belgede veya katalogda **Daha fazla → Formu değiştir**'e tıklayın.

* Yapabilecekleriniz:

  * Alan eklemek veya çıkarmak

  * Alanların sırasını değiştirmek

  * Kullanılmayan alanları gizlemek

  * **Özel form yerleşiminizi** ileride kullanmak üzere kaydetmek

Bu özellik sadece birkaç belirli alan kullanmak istediğinizde faydalıdır.

![][image8]

![][image9]

### Liste formlarında (ör. belge günlüklerinde):

* **Daha fazla → Liste ayarla**'ya tıklayın. Yapabilecekleriniz:

  * Filtre uygulamak (ör. tarihe, kullanıcıya, belge türüne göre)

  * Cari hesap veya ambar gibi özniteliklere göre öğeleri gruplandırmak

  * Sıralamayı ve görünümü değiştirmek

![][image10]

![][image11]

![][image12]

![][image13]

![][image14]

Böylece, uygulamayı ihtiyaçlarınız doğrultusunda özelleştirebilir, örneğin tüm yöneticilerin satışlarını veya sadece bu ayın faturalarını görüntüleyebilirsiniz.

---

# 3\. Satın alma kaydı girin: Satın alma faturası

Tedarikçiden ürün teslim aldığınızda:

* **Satın alma → Satın alma faturaları**'na gidin.

* **“Oluştur”** butonuna tıklayıp aşağıdakileri doldurun:  
  * Tedarikçi  
  * Fatura tarihi  
  * Faturanın para birimi  
  * Ambar  
  * **Alınan ürünleri** (ürün listesinden seçin veya yeni ürünler oluşturun)  
  * Miktarlar, fiyatlar ve varsa KDV

Bu işlemle, tedarikçiye olan borç kaydedilir ve ürünler stoğa eklenir.

---

# 4\. Avans mahsubu \- avans ödemeyi faturaya bağlayın

Tedarikçiye avans ödeme yaptıysanız:

* Oluşturduğunuz **Satın alma faturası**'nı açın. 

* **Avans mahsubu** sekmesinde **Seç**'e tıklayın.

* Daha önce düzenlenen **avans ödeme** belgesini (Banka ödemesi veya Nakit ödeme) seçin.

* Avans tutarı fatura toplamından mahsup edilir.

**Bunun önemi:** Tedarikçi bakiyelerinin ve nakit akışı kayıtlarının doğru olmasını sağlar.

---

# 5\. Raporları kontrol edin: satın alma, stok durumu ve tedarikçi bakiyeleri

**Satın alma → Satın alma** bölümünde şunları görüntüleyin:

* Tedarikçiye veya ürüne göre toplam satın alma

* Gelen stok miktarları ve tutarları

Ardından, **Ambar → Stok durumu**'nu açarak mevcut ürün stoğunu kontrol edin. Borcunuzu ve ödenen tutarları kontrol etmek için **Satın alma → Tedarikçi bakiyesi**'ni kullanın.

Bu raporlar sayesinde stok ve borç durumlarını verimli bir şekilde kontrol edebilirsiniz.

---

# 6\. Kalan ödemeyi gönderin \- nakit ödeme

Avans ödemeyi uyguladıktan sonraki bakiyeyi tedarikçiye ödemek için:

* Ödemek istediğiniz **Satın alma faturası**'nı açın.

* **Yeni evraka aktar → Nakit ödeme**'ye tıklayın.

* Ödeme tutarını ve tarihini girin.

Sistem hem tedarikçi bakiyesini hem de sizin nakit/kasa hesaplarınızı günceller.

---

# 7\. Ürünleri transfer edin \- Stok transferi

Ürünleri ambarlar arasında taşımak için:

* **Ambar → Stok transferleri**'ni açın.

* Şunları belirtin:

  * Kaynak ve hedef konumlar

  * Taşınan ürünler ve miktarları

Böylece, konumlarınızdaki stok kayıtlarının doğru kalması sağlanır.

---

# 8\. Satış kaydı girin: Satış faturası

Ürün satıldığında:

* **Satış → Satış faturaları**'na gidin.

* Şunları doldurun:  
  * Müşteri  
  * Belge tarihi  
  * Satış para birimi  
  * Ambar   
  * Satılan ürünler  
  * Miktarlar, fiyatlar, KDV

Ürünler stoktan düşülür ve alacak eklenir.

---

# 9\. Satış ve kar raporlarını kontrol edin

Performansı analiz etmek için:

* Ürüne, müşteriye veya döneme göre ayrıntılı satışı görmek için **Satış** **→ Satış**'ı açın.

* **Satış** **→ Satış karı** ile görebilecekleriniz:

  * Gelir

  * Satılan malların maliyeti

En çok kar getiren ürünleri ve müşterileri görmenizi sağlar.

---

# 10\. Alınan ödeme kaydı girin: Banka tahsilatı (fazla ödeme senaryosu)

Müşteri beklenenden daha fazla ödeme yaparsa:

* **Finans → Banka tahsilatları**'na gidin.

* **Oluştur**'a tıklayıp ödeme bilgilerini girin:

  * Müşteri

  * Alınan tam **tutar**

  * **Ödeme bilgileri** tablosunda:

* Satır 1: Ödemeyi ilgili **Satış faturası**'na bağlayın ve tam fatura tutarını girin.

* Satır 2: Fazla tutar için bir satır daha ekleyin.

  * Belge alanını boş bırakın: Bu durum, sisteme tutarın avans olduğunu söyler.

Sistem bu sayede:

* Mevcut faturayı kapatır

* Kalan tutarı **avans ödeme (ön ödeme)** olarak kaydeder

**Satış → Müşteri bakiyesi'ne gidin**

* Şunları görüntüleyin:

  * Kapatılmamış borçlar

  * Kaydedilen avanslar

Böylece, mutabakat ve gelecekteki fatura işlemlerinin sorunsuz olması sağlanır.

---

# Son

Bu 10 adımı tamamladıktan sonra 1C:Jet'i kullanmaya başlayabilirsiniz. Uygulama ve platform, ilk satın alma faturanızı kaydetmekten satış karlılığını kontrol etmeye kadar tüm muhasebe iş akışınızı daha hızlı ve şeffaf hale getirmek üzere tasarlanmıştır.

[image1]: https://github.com/user-attachments/assets/d92f82f6-f7c4-4798-99d7-8d361a0a5fd0
[image2]: https://github.com/user-attachments/assets/d9e18307-77f3-4697-9325-a9ca8447e0ea
[image3]: https://github.com/user-attachments/assets/f1d2a36b-b62a-43e7-a488-d23e3dfa3510
[image4]: https://github.com/user-attachments/assets/91f64984-7a15-4f64-b0dc-5ce39d52054e
[image5]: https://github.com/user-attachments/assets/1a047438-9a1a-48d0-9269-b784bf31b147
[image6]: https://github.com/user-attachments/assets/0c3ab1d5-b760-47fa-86f3-04e94eb85637
[image7]: https://github.com/user-attachments/assets/2aa4ab2f-e7f1-441e-b1eb-44a55e2b900e
[image8]: https://github.com/user-attachments/assets/08d082a6-f8c7-44e6-ada7-86d4a9a18a91
[image9]: https://github.com/user-attachments/assets/28a01d8a-d5a5-44d0-a51d-81edc47683cb
[image10]: https://github.com/user-attachments/assets/52ba3889-4610-466f-8c7b-7648562a14dc
[image11]: https://github.com/user-attachments/assets/00dc067d-40d7-4926-bccf-7efd46996ab7
[image12]: https://github.com/user-attachments/assets/00ced4b4-29cb-482d-9599-53e7f374c0dc
[image13]: https://github.com/user-attachments/assets/b2ca0d24-f74d-4581-9f84-59c24f810c2a
[image14]: https://github.com/user-attachments/assets/380c5ce4-2273-409d-a104-9cd3921de279