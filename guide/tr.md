# GOTime kullanım kılavuzu

Bu kılavuz RDCPartner'ın iki GOTime eklentisini anlatır: **GOTime** (ücretsiz listeleme, `RDCPartner.gotime-extension`) ve **GOTime Pro** (ücretli listeleme, `RDCPartner.gotime-pro`). İki eklentinin sayfaları ve özellikleri aynıdır. [[new]] ile işaretlenen özellikler GOTime 2.0 ve GOTime Pro 1.3.29 ile gelen yeniliklerdir.

Ekran adları ve düğmeler arayüzdeki gibi İngilizce yazılmıştır.

## Genel bakış

GOTime, Azure DevOps iş öğelerinde harcadığınız saatleri kaydeder; bu saatleri takvimde ve raporlarda gösterir. Azure DevOps'un içinde çalışır, ayrı bir araç gerekmez.

GOTime'ı şu yerlerde bulursunuz:

| Yer | İçerik |
|---|---|
| Proje menüsü → **GOTime** → **GOTime Activity** | Girdiğiniz saatlerin ısı haritalı takvimi |
| Proje menüsü → **GOTime** → **GOTime Report** | Raporlar, PDF ve Excel'e aktarma |
| Proje menüsü → **GOTime** → **GOTime Guide** | Bu kılavuz [[new]] |
| İş öğesi formu → **Time Logs** sekmesi | Bu iş öğesindeki kayıtlarınız ve **+ Efor ekle** düğmesi |
| İş öğesi araç çubuğu → **⋯** → **Log Time** | Bu iş öğesi için efor penceresini açar |
| Organization settings → **GOTime Settings** | Lisans, kurallar, yönetici kullanıcılar, veri dışa ve içe aktarma |

Yenilikler:

- [[new]] Efor penceresinde **Activity alanı**. Değerler sürecinizden gelir; seçilen activity Time Logs sekmesinde, raporlarda ve Excel dosyasında görünür.
- [[new]] **İş öğesi eşitlemesi**: kayıt girildiğinde iş öğesindeki **Completed Work** artar, **Remaining Work** azalır; kayıt silinince bu değişiklik geri alınır.
- [[new]] Time Logs sekmesinde **+ Efor ekle** düğmesi: açık iş öğesinden çıkmadan efor girersiniz.
- [[new]] **Takvim**: her iş öğesi için **Total** sütunu ve günlük kapasitenizi aşan günlerde fazla mesai göstergesi.
- [[new]] Dışa aktarılan dosyaların adı `gotime-export-YYYY-MM-DD` biçimindedir (JSON, Excel ve PDF).
- [[new]] GOTime 2.0 (ücretsiz listeleme): 1.x verileriniz olduğu gibi kalır, lisans durumunuz lisans sunucusundan alınır ve bunu anlatan hoş geldiniz penceresi bir kez gösterilir.
- [[new]] İngilizce ve Türkçe ürün içi kılavuz.
- [[new]] **Lisans zorlaması** (GOTime 2.0.6, GOTime Pro 1.3.33): deneme ve Free Tier dahil her kullanım GOTime lisans sunucusunun verdiği bir lisans gerektirir. Lisansın süresi bittiğinde ya da kuruluştaki kullanıcı sayısı lisanstaki sayıyı aştığında GOTime, geçerli bir lisans etkinleştirilene kadar engellenir; veriler korunur ve yöneticiler verileri dışa aktarabilir.

## Kurulum ve lisans

### Kurulum

1. Visual Studio Marketplace'te **GOTime** ya da **GOTime Pro** sayfasını açın ve kurulumu başlatın.
2. Azure DevOps kuruluşunuzu seçip eklentiyi kurun. Kuruluşa eklenti kurma yetkiniz olmalıdır.
3. Kurulumdan sonra her projede **GOTime** menüsü, Organization settings altında **GOTime Settings** sayfası görünür.

### Lisans ve deneme süresi

[[new]] GOTime yalnız GOTime lisans sunucusunun verdiği geçerli bir lisansla çalışır. 30 günlük deneme ve Free Tier da bu kurala dahildir; kurulumla birlikte kendiliğinden lisans oluşmaz. Geçerli lisans yoksa GOTime Activity, GOTime Report, iş öğelerindeki **Time Logs** sekmesi ve **Log Time** penceresi engellenir, efor girilemez. Bu yüzeyler aşağıdaki ekranlardan birini, yapılacak işi ve GOTime Settings sayfasını açan **Go to Settings** düğmesini gösterir:

- **License required**: kuruluşun henüz lisansı yok.
- **License expired**: lisansın bitiş tarihi geçti. Lisans bitiş günü dahil geçerlidir.
- **User limit exceeded**: kuruluştaki kullanıcı sayısı lisansın izin verdiği sayıyı aştı.
- **License invalid**: lisans anahtarı doğrulanamadı ya da başka bir kuruluş veya sunucu için verildi.

GOTime engelliyken verileriniz silinmez. Yöneticiler GOTime Settings sayfasını açıp yeni lisans anahtarını etkinleştirebilir ve **Export All Data** ile verileri indirebilir; bu kılavuz da okunabilir kalır. GOTime, 30 günlük deneme lisansı istenebileceğini kısa bir bildirimle de hatırlatabilir.

![License Required iletisi](images/license-required.png)

Lisansı kuruluş yöneticisi **Organization settings → GOTime Settings → License Management** bölümünden etkinleştirir:

- **Get 30 Day Demo License**, kuruluşunuz için GOTime lisans sunucusundan 30 günlük deneme lisansı ister.
- Lisans anahtarınız varsa kutuya yapıştırıp **Activate License** düğmesine tıklayın.

![Lisansın etkinleştirilmesi](images/settings-activate-license.png)

Lisans etkinse bölümde **License Active** yazar; kuruluş, kullanıcı sayısı, bitiş tarihi ve lisans sürümü görünür. [[new]] **Users in Organization** satırı lisans için sayılan kullanıcı sayısını ve sayımın zamanını gösterir. Uyarılar da burada çıkar; örneğin "License expires in 23 days" ya da lisanstaki sayıyı aşan kullanıcı sayısı. Lisansın süresi bittiyse, kullanıcı sınırı aşıldıysa ya da lisans geçersizse bölümde **License Expired**, **User Limit Exceeded** ya da **License Invalid** yazar ve yenilenmiş ya da yükseltilmiş lisans anahtarını yapıştıracağınız bir kutu görünür. **Remove License** lisansı kuruluştan kaldırır.

![Etkin lisansla License Management bölümü](images/settings-license.png)

Bilinmesi gerekenler:

- Deneme lisansı her kuruluşa bir kez verilir.
- Yönetici GOTime Settings sayfasını açtığında kuruluşun lisansı yoksa ya da yalnız deneme lisansı varsa GOTime, arka planda ve günde en çok bir kez lisans sunucusundan lisans ister.
- [[new]] **GOTime 2.0 (ücretsiz listeleme)**: kuruluşunuza daha önce lisans verildiyse (1.x'te başlamış deneme ya da ücretli lisans) GOTime bu lisansı aynı bitiş tarihiyle lisans sunucusundan alır. Yeni deneme başlamaz. **Get 30 Day Demo License** de bu mevcut lisansı geri yükler.
- **GOTime Pro**: sunucu, kuruluşa daha önce deneme lisansı verildiğini bildirirse lisans anahtarı için support@rdcpartner.com adresine yazın.
- Aynı sayfadaki **Pricing & Plans** bölümü planları ve deneme koşullarını listeler.
- [[new]] **Kullanıcı**, kuruluştaki bütün projelerin bütün takımlarının tekil üyeleridir; takıma eklenmiş gruplar sayılmaz. GOTime kullanıcıları her tarayıcıda en çok 6 saatte bir sayar. Sayım başarısız olursa (örneğin ağ hatasında) son bilinen sayı kullanılır; henüz bilinen bir sayı yoksa bir sonraki başarılı sayıma kadar kullanıcı sınırı denetlenmez.

### Planlar ve fiyatlar

[[new]] Her plan bir kullanıcı aralığını tek bir sabit yıllık fiyatla (USD) kapsar; kullanıcı başına fiyat yoktur. Lisans anahtarındaki kullanıcı sayısı planın üst sınırıdır. Enterprise+ lisanslarında sözleşmede belirlenen kullanıcı sayısı yer alır. Aşağıdaki fiyatlar Türkiye'deki kuruluşlar içindir.

| Plan | Kullanıcı | Yıllık fiyat (USD) |
|---|---|---|
| Free Tier | En çok 5 | Ücretsiz (istek üzerine lisans) |
| Starter | 6–20 | 1 $ + KDV |
| Professional | 21–50 | 50 $ + KDV |
| Business | 51–100 | 200 $ + KDV |
| Enterprise | 101–200 | 500 $ + KDV |
| Enterprise+ | 201 ve üzeri | 4.000 $ + KDV |

Fiyatlara KDV dahil değildir.

- 30 günlük deneme, en çok 100 kullanıcı için bütün özellikleri içerir ve her kuruluşa bir kez verilir.
- Free Tier en çok 5 kullanıcı için ücretsizdir ama yine de GOTime lisans sunucusunun verdiği bir lisanstır: support@rdcpartner.com adresinden isteyin.
- Bu kılavuzdaki fiyatlar Türkiye yerel pazar fiyatlarıdır. Yerel pazar fiyatı, Türkiye'de faturalanan (Türkiye adresi ve vergi numarası olan) kuruluşlara uygulanır; uygunluk satın almada doğrulanır.
- Öteki kuruluşlar için standart fiyatlar geçerlidir; GOTime Settings sayfasındaki **Standard** fiyat listesi ve kılavuzun İngilizce sürümü bu fiyatları gösterir.
- Lisans satın almak, yenilemek ya da yükseltmek için support@rdcpartner.com adresine yazın.

[[new]] GOTime 2.0'a yükseltmeden sonra, daha önce GOTime 1.x kullanan kuruluşların kullanıcıları hoş geldiniz penceresini bir kez görür. Pencere verilerin korunduğunu bildirir, lisans türünü ve bitiş tarihini gösterir. Pencere tarayıcı diline göre Türkçe ya da İngilizce açılır.

![GOTime 2.0 hoş geldiniz penceresi](images/welcome-2-0.png)

## Efor girme

Efor üç yoldan girilir. Üçü de aynı efor penceresini açar.

1. **Takvim**: **GOTime Activity** sayfasında bir iş öğesi satırındaki hücreye tıklayın. Pencere o iş öğesi ve o gün için açılır.
2. **Time Logs sekmesi** [[new]]: iş öğesini açın, **Time Logs** sekmesine geçip **+ Efor ekle** düğmesine tıklayın. Pencere bu iş öğesi ve bugün için açılır.
3. **İş öğesi araç çubuğu**: iş öğesini açın, **⋯** menüsünden **Log Time** komutunu seçin. Pencere başlığında "Log Time - #" ve iş öğesi numarası yazar.

![Efor penceresi](images/effort-dialog.png)

Penceredeki alanlar:

| Alan | Açıklama |
|---|---|
| **Date** | Çalışılan gün. Varsayılan değer bugün ya da takvimde tıkladığınız gündür. |
| **Hours** | Çalışılan saat; 0,5'lik adımlarla girilir (örneğin 1,5). Varsayılan değer 1'dir. |
| **Activity** [[new]] | İşin türü (örneğin Development ya da Testing). Yalnız sürecinizde Activity alanı varsa görünür. Alanın değerleri tanımlıysa seçim zorunludur (* ile işaretlidir). |
| **Note** | İsteğe bağlı, en çok 50 karakter. |

Alanların altında seçilen gün için **Project daily capacity** ve **Remaining** saatleri görünür. Kaydı girmek için **Save**, pencereyi kapatmak için **Cancel** düğmesine tıklayın.

Kaydettiğinizde:

- Kayıt GOTime'a yazılır; takvimde, Time Logs sekmesinde ve raporlarda görünür.
- [[new]] İş öğesindeki **Completed Work** girilen saat kadar artar, **Remaining Work** aynı miktarda azalır. Remaining Work 0'ın altına inmez ve yalnız bir değeri varsa değişir. İş öğesi türünde bulunmayan alanlar atlanır.
- [[new]] İş öğesinde henüz Activity değeri yoksa seçtiğiniz activity iş öğesine yazılır.

### Efor girilemeyen durumlar

Şu durumlarda pencere kaydı engeller ve bir ileti gösterir:

- **İş öğesi engelli bir durumda** (örneğin Closed). Pencerede "This work item is in "Closed" state. Time entry is blocked in this state." iletisi çıkar. Bu durumları yönetici GOTime Settings sayfasında tanımlar.
- **İş öğesi başka bir kullanıcıya atanmış.** Size atanmış ya da kimseye atanmamış iş öğelerine efor girebilirsiniz.
- **Tarih geçmişte** ve proje için geçmiş tarihe efor girme izni yok.
- **Saat, günlük kalan kapasitenizi aşıyor**: "Limit exceeded. Project daily remaining: …h". Günlük kapasiteniz, projenin varsayılan takımının güncel sprint'indeki *Capacity per day* değerlerinizin toplamıdır. Sprint'te kapasiteniz yoksa, yönetici **Allow effort logging without capacity/activity** ayarını açmadıkça her kayıt engellenir.
- **Hours** 0 ya da daha küçük, not 50 karakterden uzun ya da Activity listesinde değer varken activity seçilmemiş.

![Engelli durumdaki iş öğesi](images/effort-dialog-blocked.png)

## Time Logs sekmesi

Her iş öğesi formunda bir **Time Logs** sekmesi bulunur. Sekme bu iş öğesindeki **kendi** kayıtlarınızı gösterir: iş öğesinin oluşturulduğu ayın ilk gününden bugüne kadar.

![Time Logs sekmesi](images/time-logs-tab.png)

- Üst bölümde iş öğesi numarası, toplam saatiniz ve **+ Efor ekle** düğmesi [[new]] yer alır.
- Tabloda her gün için bir satır ve o günün saati vardır. Bir satıra tıklayınca o günün kayıtları açılır: **Created**, **Hours**, **Activity** [[new]], **Note** ve **Action**.
- **Delete** düğmesi yalnız GOTime Settings sayfasında tanımlanan yönetici kullanıcılara görünür. [[new]] Kayıt silinince Completed Work ve Remaining Work üzerindeki etkisi de geri alınır.

## Takvim ve ısı haritası

**GOTime Activity**, girdiğiniz saatleri takvim olarak gösterir: satırlarda iş öğeleri, sütunlarda günler yer alır.

![GOTime Activity takvimi](images/calendar-heatmap.png)

- **Satırlar**: her projenin güncel sprint'inde size atanmış iş öğeleri ve dönem içinde efor girdiğiniz iş öğeleri. **Assigned**, **Logged** ve **Both** düğmeleri bu satırları süzer; varsayılan seçim **Both**'tur.
- **Isı haritası**: saat girilmiş hücreler saat miktarına göre renklenir: 2 saate kadar, 5 saate kadar ve 5 saatten fazla. Hafta sonları ayrı bir zeminle gösterilir.
- [[new]] **Total** sütunu: her iş öğesinin dönem içindeki saati.
- **Daily Total** satırı: her günün toplam saati. [[new]] Günlük kapasitenizi aşan günün hücresi kırmızıya döner ve fazla mesaiyi gösterir; örneğin "9h (+1h)".
- Engelli durumdaki iş öğeleri soluk görünür ve tıklanamaz.
- İş öğesini açmak için başlığına, o güne efor girmek için gün hücresine tıklayın.
- Dönemler arasında **‹** ve **›** düğmeleriyle geçin. Takvim bugünden ileriye gitmez.

### Takvime iş öğesi ekleme

Listede olmayan bir iş öğesine efor girmek için satırların altındaki **+ Add Work Item** alanına tıklayın, iş öğesi numarasını yazıp Enter tuşuna basın (Esc vazgeçer). İş öğesi takvime eklenir ve hücrelerine tıklayabilirsiniz.

![Numarayla iş öğesi ekleme](images/calendar-add-work-item.png)

### Takvim ayarları

Takvimi değiştirmek için **⚙️ Settings** düğmesine tıklayın:

- **Period Days**: takvimde gösterilen gün sayısı (1 ile 365 arası; varsayılan 14). Uygulamak için **Save** düğmesine tıklayın.
- **Total Column Position**: **Left** (iş öğesi adından sonra) ya da **Right** (tarihlerden sonra).

Bu ayarlar tarayıcınızda saklanır ve yalnız sizin için geçerlidir.

![Takvim ayarları](images/calendar-settings.png)

**ℹ️ Show Info** projeleri, güncel sprint'leri, bulunan iş öğesi sayısını, engelli durumları ve dönemi gösteren bir panel açar. **🔍 Hide Info** paneli kapatır.

![Veri yükleme bilgileri](images/calendar-info.png)

## Raporlar ve dışa aktarma

**GOTime Report**, girilen saatleri kullanıcıya, projeye, iş öğesine ve activity'ye göre özetler.

![GOTime Report](images/report.png)

1. **From Date** ve **To Date** tarihlerini seçin. Varsayılan dönem, içinde bulunulan ayın başından bugüne kadardır.
2. İsterseniz **Work Item Types** ve **Projects** ekleyin (yazarak arayın; **📋 All Projects** bütün projeleri ekler).
3. **Users**: GOTime Settings sayfasında tanımlanan yönetici kullanıcılar başka kullanıcıları arayıp ekleyebilir. Diğer kullanıcılar yalnız kendi saatlerini görür.
4. **Run Report** düğmesine tıklayın.

Tabloda **User**, **Project**, **Work Item** (numara ve başlık; tıklayınca açılır), **Type**, **Activity** [[new]] ve **Hours** sütunları bulunur. Saatler kullanıcı, proje, iş öğesi ve activity bazında toplanır. **Summary** paneli **Total Hours** değerini, **Work Items** sayısını ve **By User** altında kullanıcı başına saatleri gösterir. **Selected Items** alanı geçerli süzgeçleri listeler; bir süzgeci kaldırmak için yanındaki × işaretine tıklayın.

Sonucu dışa aktarın:

- **📊 Excel**, iki sayfalı `gotime-export-YYYY-MM-DD.xlsx` dosyasını indirir [[new]]: **Report Data** (User, Project, Work Item ID, Work Item Title, Work Item Type, Activity, Hours) ve **Summary** (toplamlar ve kullanıcı başına saatler).
- **📄 PDF**, sayfadaki tabloyu ve özeti içeren `gotime-export-YYYY-MM-DD.pdf` dosyasını indirir.

## Activity alanı

[[new]] Agile ve Scrum gibi Azure DevOps süreçlerinde görevlerin bir **Activity** alanı (`Microsoft.VSTS.Common.Activity`) vardır. GOTime bu alanı şöyle kullanır:

- Efor penceresi alanın izin verilen değerlerini iş öğesi türünden okur. Adı "Activity" olan özel bir alanı da tanır.
- Alanın değerleri tanımlıysa activity seçmek zorunludur. Boş seçenek "— seçin —" olarak görünür.
- İş öğesi türünde Activity alanı yoksa pencere bu alanı göstermez; kayıtlar activity olmadan kaydedilir.
- Activity her kayıtla birlikte saklanır; Time Logs sekmesinde, rapor tablosunda ve Excel dosyasında görünür.
- İş öğesinde henüz Activity değeri yoksa GOTime seçilen activity'yi iş öğesine yazar. Azure DevOps sprint kapasitesi activity'ye göre gruplandığı için kapasite planı ile girilen efor böylece tutarlı kalır.

Activity listesini değiştirmek için sürecinizin Activity alanını **Organization settings → Process** altında düzenleyin.

## Yönetici ayarları

**Organization settings → GOTime Settings** sayfası bütün kuruluşun ayarlarını tutar. Sayfa Organization settings altında olduğu için sayfayı kimin açabileceğini Azure DevOps belirler. Lisans bölümünün altındaki bütün bölümler yalnız lisans etkinken görünür. [[new]] GOTime lisans nedeniyle engelliyken yalnız **Data Management → Export All Data** kullanılabilir.

### Blocked Task States

Her satıra bir iş öğesi durumu yazın (büyük ve küçük harf fark etmez; örneğin Done, Closed ve Removed), ardından **Save Blocked States** düğmesine tıklayın. Bu durumlardaki iş öğelerine kimse efor giremez; takvim bu iş öğelerini soluk gösterir.

### Effort Logging Settings

- **Allow effort logging without capacity/activity**: kullanıcılar etkin sprint'te kapasiteleri olmasa da efor girebilir. Sprint sınırları kalkar; efor girilen iş öğeleri sprint dışında olsalar da takvimde görünür.
- **Allow logging to past dates**: kullanıcılar geçmiş günlere efor girebilir. Ayar kapalıyken yalnız bugüne ve ileri tarihlere efor girilir.

Uygulamak için **Save Effort Logging Settings** düğmesine tıklayın.

![Engelli durumlar ve efor girme ayarları](images/settings-blocked-effort.png)

### Project Effort Logging Settings

Yukarıdaki iki ayarı bir proje için değiştirmek istiyorsanız projeyi seçin. **Use global setting: …** kutusu işaretliyken kuruluş ayarı geçerlidir; projeye özgü değer vermek için işareti kaldırın. Uygulamak için **Save Project Settings**, baştan başlamak için **Clear Selection** düğmesine tıklayın.

![Projeye özgü efor girme ayarları](images/settings-project.png)

### Admin Users

Kullanıcıları arayıp ekleyin, ardından **Save Admin Users** düğmesine tıklayın. Yönetici kullanıcılar:

- Time Logs sekmesinde efor kayıtlarını silebilir,
- GOTime Report sayfasında başka kullanıcıları seçebilir.

![Yönetici kullanıcılar](images/settings-admin-users.png)

### Data Management

- **Export All Data**, bütün efor kayıtlarını ve genel ayarları `gotime-export-YYYY-MM-DD.json` dosyası olarak indirir. Yedek almak ve verileri GOTime Pro'ya taşımak için kullanılır.
- **Import Data** bu biçimdeki bir JSON dosyasını okur. Aynı kimlikli kayıtlar güncellenir, diğer kayıtlar eklenir, geçersiz kayıtlar atlanır. Ayarlardan yalnız engelli durumlar içe aktarılır. İşlem sonunda sayfa kaç kaydın aktarıldığını ve kaçının atlandığını gösterir.
- **Delete ALL Time Logs**, bütün kullanıcıların ve projelerin efor kayıtlarını kalıcı olarak siler. Bu işlem geri alınamaz; önce verilerinizi dışa aktarın.

![Veri yönetimi](images/settings-data-management.png)

## GOTime'dan GOTime Pro'ya geçiş

Efor kayıtlarınız ücretsiz GOTime'dan GOTime Pro'ya yerleşik dışa ve içe aktarma ile taşınır. İşlemi kuruluş yöneticisi bir kez yapar; kullanıcıların bir şey yapması gerekmez.

1. **GOTime Pro'yu kurun.** Taşıma bitene kadar GOTime'ı kaldırmayın.
2. **GOTime'dan dışa aktarın.** GOTime'ın GOTime Settings sayfasını açın:
   `https://dev.azure.com/<kuruluşunuz>/_settings/RDCPartner.gotime-extension.effort-settings-hub`
   ve **Export All Data** düğmesine tıklayın. Bir JSON dosyası iner.
3. **GOTime Pro'yu etkinleştirin.** GOTime Pro'nun GOTime Settings sayfasını açın:
   `https://dev.azure.com/<kuruluşunuz>/_settings/RDCPartner.gotime-pro.effort-settings-hub`
   ve **License Management** bölümünde lisansı etkinleştirin. Veri bölümleri yalnız lisans etkinken görünür.
4. **GOTime Pro'ya içe aktarın.** Aynı sayfada **Import Data** düğmesine tıklayıp 2. adımdaki dosyayı seçin.
5. **Ayarları yeniden girin.** Yalnız engelli durumlar içe aktarılır. GOTime Pro'da **Admin Users**, **Effort Logging Settings** ve **Project Effort Logging Settings** ayarlarını yeniden girin.
6. GOTime Pro'da takvimi ve raporları **denetleyin**. JSON dosyasını yedek olarak saklayın.
7. Her şey yerindeyse GOTime'ı **Organization settings → Extensions** altından kaldırabilirsiniz.

Notlar:

- İki eklenti de Organization settings altında **GOTime Settings** adıyla görünür. Doğru sayfayı açmak için yukarıdaki adresleri kullanın.
- İçe aktarmayı yeni bir GOTime Pro kurulumunda yapın: aynı kimlikli kayıtların üzerine yazılır.
- İçe aktarma iş öğelerindeki Completed Work ve Remaining Work alanlarını değiştirmez. Bu alanlar efor girildiği sırada zaten güncellenmişti.
- [[new]] **Export All Data**, lisansın süresi bittiğinde ya da kullanıcı sınırı aşıldığında da yöneticiler için açık kalır. İçe aktarma ve silme etkin bir lisans gerektirir.
- Dışa aktarmadan önce GOTime'ı kaldırmayın: eklentiyi kaldırmak verilerini silebilir.

## Sık sorulan sorular

### GOTime Activity ya da GOTime Report sayfasını göremiyorum

Sayfalar proje menüsündeki **GOTime** grubundadır. **License required**, **License expired**, **User limit exceeded** ya da **License invalid** ekranını görüyorsanız yöneticiden GOTime Settings sayfasında geçerli bir lisans etkinleştirmesini isteyin.

### Kaydı neden kaydedemiyorum?

Penceredeki iletiyi okuyun. En sık nedenler engelli iş öğesi durumu, başkasına atanmış iş öğesi, geçmiş tarih ya da günlük kalan kapasiteyi aşan saattir. Ayrıntı için [Efor girilemeyen durumlar](#efor-girilemeyen-durumlar) bölümüne bakın.

### Bu saatleri çalıştığım hâlde neden "Limit exceeded" iletisini görüyorum?

GOTime girdiğiniz saati güncel sprint'teki kapasitenizle karşılaştırır. Takım liderinizden sprint'te *Capacity per day* değerinizi girmesini ya da yöneticiden **Allow effort logging without capacity/activity** ayarını açmasını isteyin.

### Ekip arkadaşlarımın saatlerini görebilir miyim?

Takvim ve Time Logs sekmesi her zaman yalnız sizin kayıtlarınızı gösterir. GOTime Report sayfasında yönetici kullanıcılar başka kullanıcıları seçebilir.

### Kayıtları kim silebilir?

Yalnız GOTime Settings sayfasında tanımlanan yönetici kullanıcılar. Kayıt silinince iş öğesindeki Completed Work ve Remaining Work değişikliği de geri alınır.

### Verilerim nerede saklanır?

GOTime efor kayıtlarını ve ayarları Azure DevOps kuruluşunuzun eklenti veri deposunda saklar. Lisans, GOTime lisans sunucusuyla doğrulanır.

### GOTime iş öğelerimi değiştirir mi?

Evet, efor girdiğinizde ya da sildiğinizde: Completed Work, Remaining Work ve boşsa Activity. GOTime başka alanlara dokunmaz.

### Takvim ayarları ekibimle paylaşılır mı?

Hayır. Period Days ve Total Column Position tarayıcınızda saklanır.

### Nereden yardım alırım?

support@rdcpartner.com adresine yazın.
