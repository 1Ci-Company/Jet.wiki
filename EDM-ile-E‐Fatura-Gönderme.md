# 1. Giriş
Bu belgede **1C:Jet**'in **EDM** ile birlikte kullanımı anlatılmaktadır. EDM **E-fatura** ve **E-arşiv fatura** gönderimi için Türkiye'de faaliyet gösteren resmi e-belge entegratörüdür.
E-faturaları kullanmaya yeni başlayanlara yönelik olan bu eğitimde temel kavramlar, gereksinimler, kurulum prosedürleri ve entegrasyon kullanımı açıklanmaktadır.
---
## E-fatura nedir?
**E-fatura**, kağıda basılı faturanın elektronik eşdeğeridir. Türkiye'de, ticari işlemler için yasal olarak geçerli bir belgedir.
Önemli noktalar:
- E-faturalar **Gelir İdaresi Başkanlığı (GİB)** sistemi yoluyla işlenir.
- Hem gönderen hem de alan taraf E-fatura sistemine kayıtlı olmalıdır.
- Basılı faturalarla aynı yasal statüye sahip olan e-faturalar verimlilik, güvenlik ve maliyet avantajları sunar.
---  
## E-arşiv fatura nedir?
**E-arşiv fatura** da bir elektronik fatura türü olmakla birlikte **E-fatura** ile bazı önemli farkları bulunur:
- E-faturalar e-fatura sistemine kayıtlı işletmelere yöneliktir. E-arşiv fatura ise küçük şirketler veya son tüketiciler gibi **kayıtlı olmayanlara** yöneliktir.
- E-faturalar Gelir İdaresi (GİB) portalından doğrudan alıcıya gönderilir. E-arşiv için GİB'e günlük rapor gönderilir, genellikle entegratör tarafından yönetilir.
- E-faturalar sadece dijitaldir, bazılı formda olamaz. E-arşiv faturalar elektroniktir, fakat müşteriye basılı halde de verilebilir ve bir **zaman damgası** içermelidir.
---  
## EDM nedir?
**EDM**, Türkiye'de faaliyet gösteren yetkili bir **entegratör şirkettir**. Muhasebe sisteminiz (**1C:Jet**) ile resmi platform (**GİB**) arasında aracı görevi görür.
- Faturalar **1C:Jet**'te oluşturulup EDM'ye aktarılır.
- EDM, faturaları **GİB**'e ve sonrasında müşteriye iletir.
- Bu süreç birçok platforma giriş yapma ihtiyacını ortadan kaldırır ve iş akışını merkezileştirir.
---  
## 1C:Jet, EDM entegrasyonunu nasıl destekler?
1C:Jet'in yerleşik EDM entegrasyonu sayesinde kullanıcılar:
- Doğrudan sistemde fatura hazırlayabilir.
- Faturaları tek bir işlemle EDM'e gönderebilir.
- Her bir faturanın aktarımını ve durumunu takip edebilir.

Bu entegrasyon işleri kolaylaştırırken yasal mevzuata uyumluluğu da sağlar.

```
╭────────╮      ╭───────╮      ╭───────╮
│ 1C:Jet │ <══> │  EDM  │ <══> │  GİB  │
╰────────╯      ╰───────╯      ╰───────╯
```

---  
## Bu kılavuzun kapsamı
Bu belgede açıklananlar:
1. **1C:Jet**'te EDM bağlantısını yapılandırma.
2. **E-fatura** ve **E-arşiv** gönderme.
3. Belgelerin aktarım durumunu kontrol etme.

# 2. Başlamadan önce
E-fatura ve E-arşiv fatura göndermek için **1C:Jet** ile **EDM**'yi kullanmadan önce bazı ön koşullar karşılanmalıdır. Bu bölümde bu gereksinimler ve gerekli hazırlıklar anlatılmaktadır.
---
## 2.1 Ön koşullar
Başlamadan önce aşağıdaki koşulların sağlandığından emin olun:
- **E-fatura / E-arşiv fatura kaydı**
  - İş yeriniz E-fatura ve/veya E-arşiv fatura kullanımı için Gelir İdaresi Başkanlığı'na (**GİB**) kayıtlı olmalıdır.
  - Kayıt işlemi GİB portalından veya yetkili bir entegratör yoluyla tamamlanabilir.
- **EDM hesabı**
  - Entegratör **EDM**'de aktif bir hesap gereklidir.
  - Giriş bilgileri (kullanıcı adı ve parola) EDM'den alınmalıdır.
- **XSLT şablon dosyası**
  - **XSLT dosyası** fatura gönderimi için faturanın yerleşim düzenini (görsel şablonu) tanımlar.
  - Bu dosya **EDM portalı** yoluyla hazırlanabilir ve indirilebilir.
  - Faturaların doğru şekilde formatlanması için kurulum sırasında 1C:Jet'e yüklenmelidir.
---  
## 2.2 Gerekli bilgiler ve belgeler
Sistemi yapılandırmadan önce aşağıdaki bilgileri hazır bulundurun:
- İş yerinin **yasal ünvanı** (GİB'e kayıtlı olduğu şekilde).
- İş yerinin **yasal adresi** (GİB'e kayıtlı olduğu şekilde).
- Vergi Kimlik Numarası (**VKN**) veya bireysel vergi mükellefleri için T. C. Kimlik Numarası (**TCKN**).
- Kayıtlı E-fatura ve/veya E-arşiv fatura durumu.
- EDM hesabı bilgileri (kullanıcı adı ve parola).
- **Entegratör URL'si** (bağlantı için EDM tarafından verilir).
- **URN formatında EDI e-posta adresi** (örneğin: "urn:mail:test@edmbilisim.com.tr").
- **XSLT şablon dosyası** (EDM portalında hazırlanır).

# 3. 1C:Jet'te ilk kurulum
Bu bölümde, **1C:Jet** ile **EDM** arasında bağlantı kurmak için gereken yapılandırma süreci açıklanmaktadır. Kurulum tamamlandığında sistem E-fatura ve E-arşiv fatura gönderimine ve takibine hazır hale gelir.
---
## 3.1. İş Yeri Bilgilerini Yapılandırma

- **İş Yeri Bilgileri**
  - Resmi **İş Yeri Adını** (GİB'de kayıtlı olduğu haliyle) girin.
  - **Vergi Kimlik Numarası (VKN)** veya **T. C. Kimlik Numarası (TCKN)** girin.
  - İş yerinin **Yasal Adresini** (GİB'de kayıtlı olduğu haliyle) girin.
  - İş yerinin kayıtlı **E-fatura / E-arşiv fatura durumunu** kontrol edin.
  - İsteğe bağlı olarak, aşağıdaki bilgileri de doldurabilirsiniz:
    - **Ticari Sicil Numarası**: İş yerinin resmi ticari sicil numarası.
    - **Kayıt Ülkesi**: İş yerinin yasal olarak kayıtlı olduğu ülke.
    - **Kayıt Tarihi**: İş yerinin resmi kayıt tarihi.
    - **MERSİS Numarası**: İş yerinin Merkezi Sicil Kayıt Sistemi'ndeki (MERSİS) benzersiz numarası.
    - **Vergi Dairesi**: İş yerinin kayıtlı olduğu vergi dairesinin adı.

  Bu alanlar isteğe bağlı olmakla birlikte, doldurulduklarında, EDM ve GİB'e aktarılan EDI belgelerine otomatik olarak eklenirler.  

    ![company_details_1](https://github.com/user-attachments/assets/2ae42c2f-c90d-4297-914b-ba1c8e4cbdec)
    ![company_details_2](https://github.com/user-attachments/assets/c0c9ee0e-023a-413b-9495-41f68ee05cf9)
    ![company_details_3](https://github.com/user-attachments/assets/7582a24e-5d03-4ddf-aac4-0c1b09e4eca7)

- **Vergi Ayarları**
  - İş yeri **KDV Tevkifatı**'na tabiyse bu seçeneği etkinleştirin.

  Bu pencerelerde ayarların doğru yapılması, oluşturulan faturalarda iş yeri ve vergi verilerinin mevzuata uygun olmasını sağlar. Ayarların eksik veya yanlış olması faturaların GİB tarafından reddedilmesine neden olabilir.
    ![tax_settings_1](https://github.com/user-attachments/assets/ca29d48d-f78e-47be-bc3a-bb19b6ce45dc)
    ![tax_settings_2](https://github.com/user-attachments/assets/f9fa55e5-d6cd-4d8d-be77-660d2ec6aed7)
---  
## 3.2 XSLT şablonlarını yükleme
Faturaların doğru formatta oluşturulması için:
1. **EDM Portalına** giriş yapın.
2. Portaldaki aracı kullanarak gerekli **XSLT dosyalarını** hazırlayın ve indirin.
3. **1C:Jet**'te **EDI** bölümünü açıp **XSLT şablonları**'na gidin.
4. XSLT dosyasını sisteme yükleyin.
5. Şablonun kaydedilip kaydedilmediğini kontrol edin.

Bu şablon daha sonra EDI profili yapılandırması sırasında gerekli olacak.

![xslt_1](https://github.com/user-attachments/assets/179be157-32b0-4d8d-b47d-bafce58c9d54)
![xslt_2](https://github.com/user-attachments/assets/76e20791-9dfb-490e-9436-cd034d28a05b)
![xslt_3](https://github.com/user-attachments/assets/25f4d4f5-997e-4f0b-9d5a-17b2bffab70b)
![xslt_4](https://github.com/user-attachments/assets/c26fb4e1-96ed-4e86-830f-06e50ff2bb7e)

> **İpucu:** XSLT şablonunu düzenlemeniz veya özelleştirmeniz gerekirse GitHub'dan erişebileceğiniz açık kaynaklı aracı kullanabilirsiniz: [XSLT Template Editor](https://github.com/sefasenlik/xslt-template-editor).
---  
## 3.3 EDI profili oluşturma ve yapılandırma
EDM ile bağlantı kurmak için 1C:Jet'te **EDI profili** oluşturulmalıdır. Bu profil hem iş yeri seviyesindeki tercihleri hem de entegratör bağlantı parametrelerini içerir.

Aşağıdaki adımları takip edin:
1. **EDI** bölümünü açıp **EDI profilleri**'ne gidin.
2. **Yeni EDI profili** oluşturun. Profil düzenleme penceresi açılır.

![edi_1](https://github.com/user-attachments/assets/6a9df316-81d1-467a-a504-afc244d1415a)
![edi_2](https://github.com/user-attachments/assets/b958be79-563b-4371-bc5e-bd4d7e34ca59)

### Genel sekmesinin ayarları
3. Profil için bir **Tanım** girin. Buraya kolay hatırlanacak herhangi bir şey girebilirsiniz.
4. İş yeri **E-fatura** da gönderecekse (sadece E-arşiv fatura değil), **E-fatura kullan** onay kutusunu işaretleyin.
5. **E-fatura gönderici etiketi**'ni **URN formatında girin** (örneğin: "urn:mail:test@edmbilisim.com.tr").
6. **E-fatura kullan** etkinleştirilmişse:
    - **E-fatura başlangıç tarihi**'ni belirtin.
    - **E-fatura senaryosu**'nu seçin:
      - **Temel fatura**
      - **Ticari fatura**

    ![edi_3](https://github.com/user-attachments/assets/ff44ce7e-b589-4eca-ad92-775169bb7df1)

### Ayarlar sekmesinin yapılandırılması
7. **Ayarlar** sekmesine gidin.
![edi_4](https://github.com/user-attachments/assets/a02efaf9-2517-4a71-bd83-7b536ddb7a72)

#### Entegratör grubu
8. **Entegratör** grubunda mevcut satırı değiştirin veya **yeni entegratör** oluşturun.
9. Entegratör düzenleme penceresinde aşağıdakileri doldurun:
    - **Entegratör**: *EDM* seçin.
    - **Tanım**: Herhangi bir uygun tanım girin.
    - **Giriş bilgileri**: **Kullanıcı adı**, **Parola** ve EDM tarafından sağlanan **Entegratör URL'si**.
10. Entegratör bilgilerini kaydetmek için **Ekle ve Kapat**'a tıklayın.
![edi_5](https://github.com/user-attachments/assets/8fb9e29d-b754-474e-b0f7-c428bb7a84e8)
#### Belgeler grubu
11. **Belgeler** grubunda, aktarılacak her belge türü (sadece E-arşiv veya E-fatura + E-arşiv) için yeni satır ekleyin.
12. **Belge** sütununda **Satış faturası**'nı seçin.
13. **XSLT** sütununda, önceki adımda (Bölüm 3.2) hazırlanan şablonu seçin.

Bu adımlardan sonra EDI profili kullanıma hazırdır.

![edi_6](https://github.com/user-attachments/assets/a6fe069e-f81b-4ea2-b2f8-a2ede9feee0f)
---
## 3.4 Bağlantı Testi
Ayarları tamamladıktan sonra:
1. Ayarlar penceresinde **Sakla**'ya tıklayın.
2. Ayarlar penceresinde **Bağlantıyı kontrol et**'e tıklayın.
3. Bir doğrulama mesajı ekrana gelir.
4. Bağlantı kurulamazsa, girilen bilgileri (kullanıcı adı, parola, entegratör URL'si, URN e-posta, XSLT dosyası) tekrar kontrol edin.

> **Uyarı:** Test başarılı olmadan sistem fatura aktarımı için kullanılmamalıdır.

![edi_7](https://github.com/user-attachments/assets/937a629a-cc26-4f8a-9cc8-54281f77f55e)
---
## 3.5 Sıkça Yapılan Ayar Hataları
Başlangıç ayarları sırasında aşağıdaki hatalara sıkça rastlanmaktadır:

- **Yasal ünvan boş bırakılmış**
  - 1C:Jet bireyler ve işletmeleri tanımlamak için **Ünvan** ve **Yasal ünvan** değerlerini kullanır. **Ünvan** sadece uygulama içi kullanıma yöneliktir.
  - Elektronik belge aktarımını kolaylaştırmak için hem iş yerinin hem de müşterinin **Yasal ünvan** alanının doldurulduğundan emin olun.
- **Yanlış URN formatı**
  - Geçerli olan örnek format: "urn:mail:[test@edmbilisim.com](test@edmbilisim.com).tr".
  - "urn:mail:" önekini kullanmayı unutmayın.
- **Yanlış Entegratör URL'si**
  - Yanlış veya eski URL kullanılması durumunda EDM ile bağlantı kurulamaz.
  - EDM'nin destek servisinden URL'yi daima kontrol edin.
- **Kullanıcı adı ve parola giriş hataları**
  - EDM'nin sağladığı giriş bilgilerini birebir aynı şekilde girin.
  - Büyük/küçük harflere ve boşluklara dikkat edin.

Bu hususlara dikkat ederek ayarlarla ilgili çoğu sorunun önüne geçebilirsiniz.

## 3.6 Ekstra Ayarlar

Standart profil ayarlarının yanı sıra isteğe bağlı bazı ayarlar da uygulanarak e-belgelere daha fazla bilgi girilebilir.

### 1. E-belgenin Alt Bilgi Bölümüne Banka Bilgileri Ekleme

E-faturanın alt bilgi bölümüne otomatik olarak banka hesabı bilgileri eklenebilir.

1. EDI profilinde **Banka** sekmesini açın.
2. Aşağıdaki parametreleri belirtin:
   - **E-belge senaryosu**: Banka bilgilerinin uygulanması gereken senaryoyu seçin.
   - **Cari hesap**: Banka bilgileri kullanılacak müşteriyi seçin.
   - **Banka**: Eklenecek banka hesabını seçin.
3. Seçilen senaryoyu ve cari hesabı içeren bir fatura düzenlendiğinde, belirtilen banka bilgileri e-belgeye otomatik olarak girilir.

![edi_8](https://github.com/user-attachments/assets/550d158e-3a8d-40a0-a1fd-3d3f64f30595)

### 2. Belgeler İçin Özel Önek Ayarlama

1C:Jet, EDM yoluyla oluşturulan ve gönderilen faturalar için **özel önek** tanımlama olanağı sunar.

1. EDI profilinin **Belge önekleri** sekmesinde:
   - Tüm faturalar için **tek bir ortak önek** belirleyin veya
   - Belge türüne veya ürünlerin satıldığı ambara göre **farklı önekler** atayın.

Özel önekler kullanmak aşağıdakiler için faydalı olabilir:
- **EDM portalında** 1C:Jet'ten gönderilen faturaları diğer belgelerden kolayca ayırt etmek.
- Farklı şubelerden veya ambarlardan düzenlenen faturaları ayırt etmek.

![edi_9](https://github.com/user-attachments/assets/5869967d-a47d-41a6-8ec7-3dc868a3f4af)

# 4. E-fatura ve E-arşiv Fatura Gönderme

3'üncü bölümde açıklanan ayarlar tamamlandığında 1C:Jet, EDM yoluyla e-fatura düzenlemeye ve göndermeye hazır hale gelir. Bu bölümde hem E-faturaların hem de E-arşiv faturaları oluşturma, kontrol etme, gönderme ve doğrulama süreçleri açıklanmaktadır.

---

## 4.1 Müşteri ve Fatura Oluşturma

Satış faturası oluşturmadan önce müşteri sisteme kaydedilmelidir.

1. **Müşteriler** kataloğunu açıp **yeni müşteri** oluşturun.
2. Aşağıdaki bilgileri doldurun:
   - İş yerinin veya bireyin **Yasal Ünvanı**.
   - **Vergi Kimlik Numarası (VKN/TCKN)**.
   - İş yerinin veya bireyin **Vergi Dairesi**.
   - İş yerinin veya bireyin **Yasal Adresi**.
   - İş yerinin veya bireyin **E-postası**.
3. Müşterinin E-fatura kullanımı için GİB sistemine kayıtlı olup olmadığını kontrol etmek için **E-fatura kayıt kontrolü** butonunu kullanın.
   - Kayıtlıysa **E-Devlet** sekmesi GİB'den alınan resmi bilgilerle otomatik olarak doldurulur.
   - Müşteri kayıtlı değilse **E-arşiv faturaları** alabilir.
4. **E-Devlet** sekmesinde, bu müşteriye gönderilecek faturaların **Ticari** mi yoksa **Temel** mi olacağını seçebilirsiniz.
   - "Varsayılan" seçilirse sistem, EDI profilindeki değeri uygular (bkz. Bölüm 3.3).
   - Seçim yapılırsa bu ayar müşterinin profil ayarlarındaki seçimin yerine geçer.

  ![customer_1](https://github.com/user-attachments/assets/dac20dab-ab08-46cc-a400-acc52ceb37d9)
  ![customer_3](https://github.com/user-attachments/assets/036e9a7b-f43d-4a19-aba8-265aa626a761)
  ![customer_2](https://github.com/user-attachments/assets/bf0e4bcc-07ab-4b5b-ab3f-8a71680652ce)

Müşteri oluşturulup doğrulandıktan sonra:

5. **Satış faturaları** bölümünü açın.
6. Yeni **Satış faturası** belgesi oluşturun ve müşteriyi seçin.
7. Zorunlu bilgileri girin:
   - **Fatura tarihi**.
   - Miktar, birim fiyat ve KDV oranı bilgilerini içeren **Ürünler ve hizmetler**.
   - İşlem **KDV tevkifatı**'na tabiyse her fatura satırı için tevkifat seçeneğini seçin.
   - 0 KDV oranlı her fatura satırı için **Vergi Muafiyeti Sebebi Kodu** belirtin.
8. Faturayı kaydedin.

  ![invoice_1](https://github.com/user-attachments/assets/e9a51829-c090-486c-90a3-8c1d245b1554)
  ![invoice_2](https://github.com/user-attachments/assets/a56e0e10-abc1-4003-957c-a83b0f6f1fa5)
  ![invoice_3](https://github.com/user-attachments/assets/4ca8c238-16f5-4f5c-ad8b-4ab58c64c149)
---

## 4.2 E-belge Oluşturma ve Kontrol Etme

1. Kaydedilen Satış faturasını açıp **EDI** > **E-belge oluştur**'a tıklayın.
2. Sistem yapılandırılmış XSLT şablonunu kullanarak faturanın XML dosyasını oluşturur.
3. Oluşturma hatasız tamamlanırsa, fatura doğru doldurulmuş ve aktarıma hazırdır.
4. Faturanın önizlemesini görmek için **EDI** > **Yazdır**'ı seçin. Sistem, tamamlanmış XSLT şablonunu alıcıya gönderileceği şekliyle gösterir.
5. Hata tespit ederseniz **oluşturulan E-belgeyi silebilir (EDI > Sil)**, fatura bilgilerini düzeltebilir ve yeniden oluşturabilirsiniz.

Belgenin mevcut EDI durumunu dilediğiniz zaman **E-fatura** sekmesinde görebilirsiniz.  
Bu sekme aşağıdaki bilgileri içerir:
- **Numara**: Oluşturulan E-belgenin benzersiz numarası.
- **Tür**: E-fatura veya E-arşiv.
- **Senaryo**: EDI sisteminde aktarılacak belgenin türü. Olası değerler:
   - TEMELFATURA – Temel fatura. Standart faturalama amacıyla kullanılır.
   - TICARIFATURA – Ticari fatura. Genellikle ticaret ve satış işlemlerinde kullanılır.
   - IHRACAT – İhracat belgesi. Yurt dışına gönderilen mallar için kullanılır.
   - TEMELIRSALIYE – Temel irsaliye. Sevk ürünlerin ve teslimatların takibi için kullanılır.
   - KAMU – Kamu sektörü belgesi. Kamu kurumlarına düzenlenen e-belgeler için uygundur.
   - HKS – Hal Kayıt Sistemi faturası. HKS'ye kayıtlı olup sebze-meyve alım satımı yapan tüccarlar ve simsarlar için gereklidir.
- **Tanımlayıcı** – Müşterinin benzersiz EDI tanımlayıcısı (gelen kutusu).
- **Teslim tipi** – Aktarım yöntemi.
- **Mevcut durum** – Belgenin gerçek zamanlı durumu (örneğin: Değişim için hazır, Gönderildi - İşleniyor, Başarıyla gönderildi, Reddedildi).

![invoice_4](https://github.com/user-attachments/assets/dbb0cd56-77a2-45a2-a53b-44bf847c92e0)
![invoice_5](https://github.com/user-attachments/assets/19032573-06c6-4d44-8382-5ca55303d9b8)
![invoice_6](https://github.com/user-attachments/assets/bf2a5c93-cdcb-4817-9cec-ab8c20aa0a72)
![invoice_7](https://github.com/user-attachments/assets/6cf0e6f2-00ad-4d88-ac11-7eb0478e3967)
---

## 4.3 EDM yoluyla gönderme

1. Kontrol edilen faturayı açın.
2. **EDI > Gönder**'e tıklayın.
3. Sistem hazırlanan XML dosyasını EDM'ye gönderir.

![invoice_8](https://github.com/user-attachments/assets/a7520e71-9d5f-4400-935d-58a24e053105)

---

## 4.4 Aktarım Durumu Kontrolü

1. Gönderimin ardından sistem belgeye bir **durum** atar.
   - **Değişim için hazır** – Fatura başarıyla oluşturuldu.
   - **Gönderildi - İşleniyor** – Fatura başarıyla EDM'ye aktarıldı.
   - **Başarıyla gönderildi** – Fatura GİB'e (E-fatura) veya müşteriye (E-arşiv) aktarıldı.
   - **Reddedildi** – Fatura reddedildi (bkz. Bölüm 4.5).
2. Durumlar hem belge kartından hem de EDM portalından kontrol edilebilir.

---

## 4.5 Red Sorunlarını Giderme

Fatura reddedilirse belgeyi açıp hata mesajını inceleyin. Olası yaygın nedenler:

- Eksik veya yanlış müşteri VKN/TCKN.
- Gerekli olduğu durumlarda yanlış vergi oranları veya eksik **KDV tevkifatı**.
- Geçerli bir **Vergi muafiyeti sebebi kodu** belirtmeden **KDV'den muaf** seçeneğini seçmek.
- Yanlış veya eksik XSLT şablonu nedeniyle geçersiz XML yapısı.
- GİB sisteminde uygun kayıt olmadan E-fatura göndermeye çalışmak.

Hatayı giderdikten sonra **E-belge gönderimini iptal edin**, **E-belgeyi silin**, doğru verilerle tekrar oluşturun ve EDM yoluyla tekrar gönderin.

---

## 4.6 EDM'de Kontrol

1. **EDM portalına** giriş yapın.
2. Fatura listesini açın, belgenin doğru numara ve tarihle görünüp görünmediğini kontrol edin.
3. Faturanın **GİB'e iletildi** (E-faturalar için) veya **müşteriye iletildi** (E-arşiv faturaları için) olarak işaretlendiğinden emin olun.

![edm_2](https://github.com/user-attachments/assets/5697539e-72b6-4da6-b6f4-468ed4e99c36)
![edm_3](https://github.com/user-attachments/assets/c5094f50-fe21-4eae-baab-b1e198a764bc)
---

## 4.7 E-fatura veya E-arşiv Belirleme

1C:Jet aşağıdaki koşullara bağlı olarak faturayı E-fatura veya E-arşiv olarak göndermeye otomatik olarak karar verir:

| **Gönderen**, GİB E-fatura sisteminde kayıtlı | **Alıcı**, GİB E-fatura sisteminde kayıtlı | Belge türü |
|------------------------------------------------------|--------------------------------------------------------|---------------|
| Evet | Evet | E-fatura |
| Evet | Hayır | E-arşiv |
| Hayır | Evet | E-arşiv |
| Hayır | Hayır | E-arşiv |

  Bu sistem, faturaların daima yasal mevzuata ve müşteri kayıt durumuna uygun şekilde gönderilmesini sağlar. Sistem verilerinde uyuşmazlık olursa veya ayarlar yanlış yapılırsa ilgili hatalar kullanıcıya iletilir.

  # 5. İpuçları ve En İyi Uygulamalar

E-fatura veya E-arşiv göndermek ilk başta zor görünebilir fakat birkaç küçük alışkanlıkla iş akışınıza kolayca entegre edilebilir. 1C:Jet + EDM'i kolayca ve güvenle kullanmaya yönelik birkaç ipucu sunuyoruz.

---

## 1. Ticari faturaları ilk önce ilişkilerinizin iyi olduğu bir şirkete gönderin
- Gerçek faturalar göndermeden önce, faturayı reddetmesini isteyebileceğiniz bir **şirkete** deneme faturası göndermeyi deneyin.
- Böylece, herhangi bir risk olmadan **sürecin işleyişini** görebilir ve EDM yanıtlarının nasıl çalıştığını öğrenebilirsiniz.

---

## 2. Gönderilen belgeleri takip edin
- Gönderilen tüm faturaları ve e-arşivleri görmek için 1C:Jet'in "geçmiş" özelliğini kullanın.
- 1C:Jet'in otomatik olarak tuttuğu **EDI - Vergi mükellefi Listesi** tüm resmi e-belge alıcılarını ve doğrulanmış verilerini içerir.

---

## 3. Sıkça yapılan hatalara dikkat edin

Yeni başlayanların e-fatura ve e-arşiv gönderirken en sık yaptıkları hatalar ve bunları önleme yolları:

1. **Yasal adres formatı**
   - Yasal adres tek bir satıra değil, **satır satır** doldurulmalıdır.
   - Tüm adresi tek bir satıra girerseniz EDM tarafından reddedilme ihtimali yüksektir.
   - Tüm adres alanlarını 1C:Jet'ten otomatik doldurmanız önerilir.

2. **Yasal adreste ülke kodu**
   - Daima **alfa-2 ülke kodunu** kullanın (Türkiye için "TR").
   - Boş bırakılması hatalara yol açabilir.

3. **Fatura birim kodları**
   - Birimler (ör. "kg" veya "litre") için resmi listeden doğru **birim kodunu** kullanın.
   - Referans: [EDI XML Birim Kodları](https://ticaret.gov.tr/gumruk-islemleri/dijital-gumruk-uygulamalari/edi-xml-referans-mesajlari/olcu-birimleri-kodlari)
   - Standart dışı birim kodu kullanmak EDM'nin faturayı reddetmesine yol açabilir.

4. **KDV tevkifatı kodu**
   - Faturanız KDV tevkifatı içeriyorsa kodun doğru doldurulduğundan emin olun.
   - Yanlış kod, faturanın reddedilmesine yol açacaktır.

5. **Vergi muafiyeti sebebi**
   - Vergi muafiyeti olan faturalar için **muafiyet sebebi doğru doldurulmalıdır**.
   - Sebebin boş bırakılması veya yanlış doldurulması belgeyi geçersiz kılabilir.

6. **Benzersiz e-belge numarası**
   - Her bir e-faturanın ve e-arşiv faturanın **numarası benzersiz** olmalıdır.
   - Tekrarlayan numaralar EDM tarafından reddedilir. Bu nedenle, numaralandırmanızı dikkatlice kontrol edin.

6. **Cari hesap e-postası doldurulmamış**
   - E-posta boş bırakılırsa EDM, faturayı reddeder.

---

## 4. Güvenlik ve erişim ipuçları
- 1C:Jet + EDM giriş bilgilerini sadece güvenilir ekip üyeleriyle paylaşın.

---

## 5. Şüphelendiğiniz durumlarda yardım isteyin
- Destek iletişim bilgilerini erişilebilir tutun. EDM veya [1C:Jet destek ekibi](https://t.me/jet1ci) durumu netleştirmenize yardımcı olabilir.