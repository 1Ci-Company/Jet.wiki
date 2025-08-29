Küçük işletmeler için tasarlanan basit ve esnek muhasebe uygulaması olan **1C:Jet**'e hoş geldiniz. Bu kılavuz, sisteminizin kurulumundan çalıştırılmasına kadar her adımda size eşlik edecek.

Uygulamanın en son sürümünü buradan indirebilirsiniz  
👉 [https://jet.1ci.com/\#download](https://jet.1ci.com/#download)   
👉 [https://github.com/1Ci-Company/Jet](https://github.com/1Ci-Company/Jet)

---

# 1\. Nasıl çalışmak istediğinizi seçin

1C:Jet ayarlarını yaparken ilk olarak verilerinizi nasıl saklamak istediğinize karar verin:

* **Dosya modu**: Tek kullanıcı ve test amaçlı kullanım için idealdir. Tüm verileriniz tek bir yerel dosyada saklanır.

* **Sunucu modu**: Birçok kullanıcınız varsa ve daha iyi performans ve güvenlik için önerilir.

💡 **Not**: Sunucu modunu seçerseniz aşağıdakiler gibi bazı ek bileşenler yüklemeniz gerekebilir:

* Veritabanı sunucusu (ör. PostgreSQL veya MS SQL Server)

* Sunucu çalışmasını destekleyen 1C platform bileşenleri

Seçtiğiniz kurulum için sisteminizin hazır olduğundan emin olun. Teknik gereksinimler ve kurulum talimatları için bkz. [1C:Enterprise. Yönetici Kılavuzu](https://kb.1ci.com/1C_Enterprise_Platform/Guides/Administrator_Guides/1C_Enterprise_8.3.24_Administrator_Guide._Client_Server_Mode/?language=tr).

![][image1]

![][image2]

![][image3]

![][image4]

![][image5]

---

# 2\. Yöneticiyi ekleyin

Başka bir şey yapmadan önce 1C:Jet tabanınızı **Enterprise Modu**'nda açın (Designer Modu'nda değil). Sistemi kullanacağınız ve günlük işleriniz için ayarlayacağınız mod budur.

✅ Enterprise Modu kullanıcıların normal çalışma modudur. Tasarımcı modu ise geliştiricilere yönelik olup teknik düzeltmeler için kullanılır. 

![][image6]

Ardından, **Yönetici yetkilerine** sahip bir kullanıcı ekleyin. Bu kullanıcının tüm ayarlara ve özelliklere erişimi vardır ve işletmeniz için tüm ayarların yapılmasında yardımcı olabilir.

![][image7]  
![][image8]  
![][image9]  
![][image10]

Yöneticiyi oluşturduktan sonra **1C:Jet'i tekrar açıp bu kullanıcı hesabıyla giriş yapın**. Böylece, kurulum boyunca tüm ayarlara ve özelliklere erişebilirsiniz.

---

# 3\. Faydalı özellikleri etkinleştirin

1C:Jet'te birçok yararlı araç bulunur. İhtiyaçlarınız doğrultusunda bunları etkinleştirebilir veya devre dışı bırakabilirsiniz. Bu araçlar:

* Özellikler ve etiketler

![][image11]

![][image12]

* İş süreçleri ve görevler

* Notlar ve hatırlatıcılar

* E-posta entegrasyonu

* İleti şablonları 

* İş süreçleri ve görevler

![][image13]

![][image14]

* Ek raporlar ve veri işlemcileri

![][image15]

![][image16]

---

# 4\. İş yeri bilgilerinizi girin

Aşağıdaki iş yeri bilgilerini doldurun:

* Yasal ad ve ünvan

* Vergi Kimlik Numarası (VKN)

* İletişim bilgileri

Böylece faturalarda, raporlarda ve yazdırma belgelerinde her şeyin doğru görünmesi sağlanır.

Bu adımda, **finansal tablo para biriminizi** seçmelisiniz. Bu, raporlarınızın ve finansal verilerinizin gösterileceği para birimidir.

Diğer para birimlerinde yapılan tüm işlemler otomatik olarak bu para biriminde yeniden hesaplanır. İhtiyacınız olan para birimi sistemde yoksa kolayca ekleyebilirsiniz.

![][image17]

![][image18]

![][image19]

![][image20]

---

✅ **Başlangıç ayarları bu kadar\!**  
İş yeri bilgileriniz ve ayarlarınız hazır olduğuna göre bir sonraki adıma geçebilirsiniz. Belge girmeye başlamak için gerekli verileri doldurun: ürünler, müşteriler, fiyatlar vb.

---

# 5\. Ürünlerinizi ve hizmetlerinizi ekleyin

📌 **Ürünleri eklemeden önce**, ürünlerin bağlı olduğu **ilgili katalogları** doldurmalısınız. Bu, satış ve satın alımlar girilirken her şeyin sorunsuz çalışması için gereklidir. Kataloglar şunları içerir:

* Ölçü birimi \- Örneğin: adet, kutu, saat.

* KDV oranları (iş yeriniz vergiye tabiyse)

* Ürün grupları \- Ürünleri sınıflandırmanıza yardımcı olur (ör. Kitaplar, Hizmetler, Kırtasiye)

🧩 Ayrıca, veritabanınıza hangi **ürün özniteliklerini** tutmak istediğinize karar verin.  
 Ürün verilerinizi nasıl kullanmak ve analiz etmek istediğiniz düşünün. Böylece, hangi alanların önemli olduğunu anlayabilirsiniz:

* **Satış raporlarınızda hangi filtreleri kullanmak istiyorsunuz?** (ör. boy, renk, oluşturan)

* Satın alma veya satış belgeleri oluştururken ürün seçimi için hangi alanları kullanmak istiyorsunuz?

* Varyantlara veya başka özelliklere (ör. boy, marka vb.) göre ürün takibi yapmak istiyor musunuz?

Varsayılan olarak kullanılabilir olmayan ek bilgiler saklamanız gerekiyorsa **"Ek öznitelikler" aracını kullanarak özel alanlar ekleyebilirsiniz**. Bu sayede, sistemi işletmenizin ihtiyaçları doğrultusunda özelleştirebilirsiniz.

![][image21]

![][image22]

![][image23]

![][image24]

![][image25]

🛠️ Bu öneri **diğer kataloglar** (ör. Müşteriler ve Ambarlar) ve hatta **belgeler** için de geçerlidir. Özel alanlar ekleyerek, herhangi bir geliştirme yapmadan Jet'i kendi iş akışınıza ve raporlama ihtiyaçlarınıza uygun hale getirebilirsiniz.

Nelere ihtiyacınız olduğunu belirledikten sonra ürünlerinizi ve hizmetlerinizi eklemeye başlayabilirsiniz:

* Bunları manuel olarak girin

* Yerleşik içe aktarım aracını kullanarak dosyadan içe aktarın

  ⚠️ **Not:** İçe aktarım aracının bazı kısıtlamaları bulunmaktadır. **Bağlantılı katalog öğeleri** (ör. KDV oranları, ölçü birimleri, ürün grupları) içe aktarılmadan önce veritabanında yer almalıdır.

  Örneğin, bir ürünün KDV oranı "%20" ise, bu KDV oranı sistemde oluşturulmalıdır. Aksi takdirde, içe aktarımda doğru şekilde atanamaz.

* Standart içe aktarım aracı ihtiyacınızı karşılamıyorsa 1C'de basit bir programlama yaparak kendi veri yükleme veri işlemcinizi oluşturabilirsiniz.

![][image26]

![][image27]

![][image28]

![][image29]

![][image30]

---

# 6\. Fiyatları belirleyin

Fiyat listeleri kullanıyorsanız bunları şimdi girebilirsiniz. Bu, satış belgeleri oluştururken yardımcı olur.

Fiyatları ürünlere atamadan önce, gerekli **fiyat türlerini oluşturmalısınız**. Örneğin:

* Perakende Fiyat

* Toptan Fiyat

* Özel Teklif

Birden fazla fiyat türü ayarlamak farklı müşteri grupları için farklı fiyatlandırma stratejileri uygulamanızı sağlar.

Fiyat türleri hazır olduğunda fiyatları ürünlere atayabilirsiniz:

* Fiyat ayarlarında fiyatları manuel olarak belirleyin

* Yerleşik içe aktarım aracını kullanarak **dosyadan içe aktarın**

![][image31]

![][image32]

![][image33]

![][image34]

💡 **İpucu:** Mevcut fiyat listelerini kullanarak yenilerini kolaylıkla oluşturabilirsiniz. Örneğin, geçerli fiyatları belirli bir oranda veya sabit bir tutarda artırabilir veya azaltabilirsiniz. Böylece indirimlere, sezonluk değişimlere ve enflasyona göre fiyatları kolayca değiştirebilirsiniz.

---

# 7\. Müşterilerinizi ve tedarikçilerinizi ekleyin

1C:Jet'te **müşteriler ve tedarikçiler** **Cari hesaplar** adı verilen tek bir katalogda yönetilir.

Başlamadan önce iki önemli adımı göz önünde bulundurun:

1. İlgili kişi, bölge, ödeme şartları veya müşteri kategorisi gibi **ek özniteliklere ihtiyacınız olup olmadığına karar verin**.  
    Gerekirse, işletmenizin ihtiyaçlarını karşılamak ve raporlamayı ve filtrelemeyi iyileştirmek için **"Ek öznitelikler" aracını kullanarak özel alanlar ekleyebilirsiniz**.

2. **Cari hesapları nasıl ekleyeceğinizi seçin**:

   * Tek tek **manuel olarak** girin

   * İçe aktarım aracını kullanarak **dosyadan yükleyin**

🔄 İçe aktarırken verileri doğrudan **Cari hesaplar** kataloğuna yükleyin. Hem müşteriler hem de tedarikçiler burada yer alır  
 Bunları daha sonra, iş yerinizle ilişkilerine göre **Müşteri**, **Tedarikçi** veya her ikisi olarak işaretleyebilirsiniz.

İşiniz basitse, tek bir "Müşteri" veya "Tedarikçi" ile başlayıp daha sonra istediğiniz gibi genişletebilirsiniz.

![][image35]  
---

# 8\. Ambarları ayarlayın

Stok takibi yapıyorsanız bu adımda ambar(lar)ı ayarlayın. Sistem; satış, satın alma ve stok işlemleri sırasında ürün müsaitliğini kontrol etmek için ambarları kullanır.

Başlamadan önce iki önemli adımı göz önünde bulundurun:

1. Ambarlarda takip etmek istediğiniz konum, sorumlu kişi, depolama türü gibi bilgiler varsa **"Ek öznitelikler"** aracını kullanarak özel alanlar ekleyebilirsiniz. Böylece kataloğu ihtiyaçlarınız doğrultusunda özelleştirebilir, filtreleme ve raporlama özelliklerini geliştirebilirsiniz.  
2. Ambar ekleme:

   * Tek tek **manuel olarak** girin

   * İçe aktarım aracını kullanarak **dosyadan yükleyin**

Ayrı saklama alanlarınız yoksa tüm stok hareketlerinde kullanmak için tek bir ortak ambar oluşturun. Böylece, gereksiz karışıklık yaratmadan stoğu doğru şekilde takip edebilirsiniz.

---

# 9\. Para birimlerini ve banka hesaplarını ekleyin

* İşletmenizin kullandığı **para birimlerini** ekleyin (ör. TRY, USD)

💱 **Not:**

* 1C:Jet **otomatik döviz kuru yükleme aracı içermez**. Döviz kurlarını harici bir kaynaktan almanız gerekiyorsa 1C dili kullanarak özel bir entegrasyon oluşturmalısınız.  
* İş yeri bilgilerinizde belirttiğiniz (bkz. 4\. bölüm) **temel (finansal tablo) para biriminden farklı** para birimleri için **döviz kurlarını manuel olarak girmelisiniz**. Bu, sistemin tutarları temel para biriminize çevirebilmesi için gereklidir.

  → Sistem varsayılan olarak kuru **1** olarak belirler. Bu da düzeltilmediği takdirde raporlarda hatalara neden olabilir.

![][image36]

![][image37]

* Ödemeleri ve tahsilatları kaydedebilmek için **kasa ve banka hesaplarınızı** ayarlayın

Her hesabın **ciro ve bakiye** bilgilerini aşağıdaki detaylarla görebilirsiniz:

* İşlem türü

  * Belge referansı (ve içindeki tüm veriler)

  * Tarih ve tutar

  * Para birimi

İş yerinizin nakit akışını ayrıntılı olarak görebilir, mutabakat ve denetleme süreçlerini kolaylaştırabilirsiniz.

![][image38]

![][image39]

---

# 10\. Başlangıç tarihi seçin

Muhasebe için **1C:Jet'i resmen kullanmaya başlayacağınız tarihi** belirleyin.

🔔 **Bu adım çok önemlidir.**

* Uygun *açılış bakiyesi belgeleri* (bkz. bir sonraki adım) kullanılarak, bu tarih itibarıyla tüm **açılış bakiyeleri** (stok, borç, alacak vs.) girilmelidir.

* **Bu tarihten sonra** **tüm iş belgeleri** (satış, satın alma, ödemeler, vb.) 1C:Jet'e girilmelidir.  
   → Bu, kayıtlarınızın **eksiksiz ve doğru**, finans ve stok verilerinizin de güncel olmasını sağlar.

Seçilen tarihten itibaren tüm belgelerin girilmemesi hatalı raporlara ve bakiyelere yol açabilir.

---

# 11\. Açılış bakiyelerini girin

Günlük işlerinize başlamadan önce, seçilen başlangıç tarihi itibarıyla mevcut bakiyelerinizi ekleyin:

* **Stok**: **Stok artırma** belgesi kullanın (her ambar için bir tane)

  📥 Stok verilerini dosyadan içe aktarmak için yerleşik içe aktarım aracını kullanabilirsiniz. Çok sayıda ürününüz veya ambarınız varsa bu seçenek oldukça kullanışlıdır. İlgili katalogların (ürünler, ambarlar, ölçü birimleri) önceden oluşturulduğundan emin olun

Stok artırma belgesindeki **Fiyat** alanı **ürünün maliyetini** yansıtır. Bu maliyet:

* Ürün satıldığında **karın hesaplanması** için kullanılır

* **Stok durumu** raporunda görünür ve stok değerlemesini etkiler

  .

  ![][image40]

  ![][image41]


* **Kasa ve banka**: Hesaplarda ne kadar para olduğunu girin

  Banka hesabı bakiyelerinizi girmek için işlem türü **Diğer** olan **Banka tahsilatı** belgesi kullanın

  Nakit bakiyelerinizi girmek için işlem türü **Diğer** olan **Nakit tahsilat** belgesi kullanın  
   

  Bu belge türleri, para girişlerini herhangi bir müşteriyle veya satışla ilişkilendirmeden kaydetmenize olanak tanır.


  ![][image42]

  ![][image43]

* Alacaklar ve borçlar

1C:Jet'te alacak ve borç hesapları için **ayrı bir açılış bakiyesi belgesi yoktur**. Bunun yerine:

* **Alacak**  
   kaydetmek için **Satış faturası** kullanın  
  * **Borç**  
     kaydetmek için **Satın alma faturası** kullanın  
  * Hizmet türünde göstermelik bir ürün oluşturun (ör. `"Açılış bakiyesi girişi"`) ve bu belgelerde bu ürünü kullanın

  * Gerçek satış ve satın alma raporlarını etkilememesi için **belge tarihini Başlangıç tarihinden önceki bir tarihe** ayarlayın.

  ![][image44]

  ![][image45]

* Müşteri/tedarikçi avansları

  Müşterilerden alınan veya tedarikçilere yapılan avansları kaydetmek için şunları kullanın:

* **Banka tahsilatı** veya **Nakit tahsilat** — **müşterilerden alınan avanslar için**

* **Banka ödemesi** veya **Nakit ödeme** — **tedarikçilere ödenen avanslar için**

  📝 Belge alanını boş bırakın: Bu durumda sistem bunun bir avans olduğunu, mevcut bir faturaya bağlı ödeme olmadığını anlar.

  ![][image46]

Her şeyin doğru olup olmadığını kontrol etmek için yerleşik raporları kullanın. Borç ve alacakları kontrol etmek için **Tedarikçi bakiyesi** ve **Müşteri bakiyesi** raporlarını kullanabilirsiniz.

---

# 12\. Kullanıcıları infobase'e ekleyin

Ayarlarımız ve açılış bakiyelerimiz hazır olduğuna göre, sistemde çalışacak kullanıcıları ekleyebiliriz.

👥 **Kullanıcı eklemek için:**

* Infobase'i **Enterprise Modunda açın**

* **Yönetim → Kullanıcılar** bölümüne gidin  
    
* Erişime ihtiyacı olan her kişi için yeni kullanıcı oluşturun

---

# 13\. Temel süreçleri öğrenin

Kurulumunuz tamamlandığında 1C:Jet'in temel özelliklerini keşfedebilirsiniz:

* Mal veya hizmet satın alma

* Satış yapma

* Ödeme yapma ve alma

* Ambarlar arasında ürün transfer etme

* Raporları görüntüleme

* Maliyet hesaplama

---

# 14\. Özelleştirme

1C:Jet esnek bir uygulamadır. Yapabilecekleriniz:

* Faturalar için kendi yazdırma şablonlarınızı ekleyin

* Düzenli olarak kullanacağınız raporları seçin

* Hatırlatıcılar ayarlayın

* Test verilerini silme ve listeleri özelleştirme gibi gelişmiş özellikler hakkında bilgi edinin

---

# Bu kadar\!

Artık işletmenizi yönetmek için 1C:Jet kullanmaya hazırsınız. Kısa sürede tamamlanacak kurulumun ardından satış, satın alma, stok ve nakit akışı süreçlerini tek bir yerden yönetebileceksiniz.

Herhangi bir adımda takılırsanız veya daha fazla bilgi edinmek isterseniz GitHub sayfamızı ziyaret edebilir veya topluluğumuzdan yardım isteyebilirsiniz.

[image1]: https://github.com/user-attachments/assets/2b4f0f5a-1219-4aef-962d-5a315141f847
[image2]: https://github.com/user-attachments/assets/f7254f89-94d9-4fd4-b8c0-97a7867d140a
[image3]: https://github.com/user-attachments/assets/cbbd8cf5-21ae-42a3-9c60-b3c603103f55
[image4]: https://github.com/user-attachments/assets/5daae29d-0fee-4401-b424-31ca7b4c4a75
[image5]: https://github.com/user-attachments/assets/0ec07d87-1169-47c0-b079-0aeb4a067f2f
[image6]: https://github.com/user-attachments/assets/665e191f-571a-4fc7-b896-5b1e2fe1837d
[image7]: https://github.com/user-attachments/assets/1e40c89f-84a4-45d1-95ce-26f4253e0c46
[image8]: https://github.com/user-attachments/assets/64565d0b-99ab-45b1-bbe2-c8abaccecd14
[image9]: https://github.com/user-attachments/assets/c2613e73-cb8b-4af4-991f-10f07c2b97e8
[image10]: https://github.com/user-attachments/assets/0c23f5a0-c19e-45a2-979e-90b4837e1ee9
[image11]: https://github.com/user-attachments/assets/375b3c2c-99e5-4e7f-a800-1780e3323f77
[image12]: https://github.com/user-attachments/assets/64624306-97c8-4817-8b59-ecdae9e0a5ae
[image13]: https://github.com/user-attachments/assets/99d0d992-8766-448f-930a-c152a3dd421f
[image14]: https://github.com/user-attachments/assets/3062709e-4dae-49b4-96a0-3541f86a6b82
[image15]: https://github.com/user-attachments/assets/5f7d8881-b5bb-45f0-83b6-abf556578618
[image16]: https://github.com/user-attachments/assets/17c6ba32-faf9-40af-979e-fe83a7e41613
[image17]: https://github.com/user-attachments/assets/72bdbccd-7eca-4eea-ab11-f23c74be9928
[image18]: https://github.com/user-attachments/assets/c272552c-a6f7-4e72-a43d-604bda4f5c4e
[image19]: https://github.com/user-attachments/assets/83828f9c-0e8a-418e-b801-8a9a921e0d4c
[image20]: https://github.com/user-attachments/assets/c16cd80f-5ae4-43ba-84f5-d43ea1256900
[image21]: https://github.com/user-attachments/assets/d74f55fd-e738-4213-a6ca-6c838c465854
[image22]: https://github.com/user-attachments/assets/ab86d630-d8e9-4315-b05b-ad35c68db597
[image23]: https://github.com/user-attachments/assets/ec67b619-4407-4f8b-a4ad-d2e215d45c84
[image24]: https://github.com/user-attachments/assets/aec7d942-cd09-4f04-a996-35238c0b5f72
[image25]: https://github.com/user-attachments/assets/08988149-f2b0-4188-bbf3-dbf755b58bad
[image26]: https://github.com/user-attachments/assets/5cede81e-0233-4392-922c-b80ddccb8080
[image27]: https://github.com/user-attachments/assets/60dd02a4-bbd9-49e1-8ba8-b28eefd84fc8
[image28]: https://github.com/user-attachments/assets/1e00c306-6802-4778-a72d-0b37dc435804
[image29]: https://github.com/user-attachments/assets/bdbbeaf2-f720-442c-aa5a-7070be2f7528
[image30]: https://github.com/user-attachments/assets/888875f2-b3a7-4f40-9c0c-47e0ae4ed4a0
[image31]: https://github.com/user-attachments/assets/e8efd380-065d-49dd-8fa4-ee356ba7eb5f
[image32]: https://github.com/user-attachments/assets/80e97c37-8255-4821-872c-835b26480f1a
[image33]: https://github.com/user-attachments/assets/bc78fb2a-b334-4052-8240-821ffa68f943
[image34]: https://github.com/user-attachments/assets/85c4f639-d7b0-4d10-a077-5832aaccf1fe
[image35]: https://github.com/user-attachments/assets/aca3dfab-9d72-47c6-8b8c-2e123d7b61a3
[image36]: https://github.com/user-attachments/assets/1173c8f5-bddb-4a9a-8285-c8d1938558a4
[image37]: https://github.com/user-attachments/assets/f918a0aa-d3c3-4e6e-b042-a78981d98736
[image38]: https://github.com/user-attachments/assets/b162aa2a-f796-446c-b5b1-327258ffd772
[image39]: https://github.com/user-attachments/assets/ebbdcb1b-fa2b-4622-af1e-a151ed58ecc5
[image40]: https://github.com/user-attachments/assets/23fb9c92-95f2-4371-a2ae-1d09b823bae8
[image41]: https://github.com/user-attachments/assets/0b54025e-d733-4d35-a375-e50ded99044c
[image42]: https://github.com/user-attachments/assets/a209b33a-5b79-445d-b7e8-5d692ba82289
[image43]: https://github.com/user-attachments/assets/240b66fd-c7ba-45e4-8520-3645378828d5
[image44]: https://github.com/user-attachments/assets/6a00dee2-6532-4cb8-b531-e1db4ec7862a
[image45]: https://github.com/user-attachments/assets/7acc7e16-2c84-411b-aa92-d1d85daffae0
[image46]: https://github.com/user-attachments/assets/35df342b-7421-47dd-81c6-58f0d755ff6a
