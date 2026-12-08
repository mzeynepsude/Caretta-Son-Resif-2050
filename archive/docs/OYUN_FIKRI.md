# OYUN FİKRİ VE KONSEPT DOKÜMANI (GDD - Aşama 1)

## 1. Oyunun Kimliği ve Künyesi
- **Oyun Adı:** *CARETTA: SON RESİF 2050*
- **Tür:** 3D Sualtı Hayatta Kalma / Macera / İklim Distopyası Simülasyonu
- **Hedef Kitle:** Gençler, Oyuncular ve İklim / Deniz Biyolojisi Farkındalığı Arayan Herkes
- **Tema & İlham Kaynağı:** COP31 Zirvesi, 2050 İklim Senaryoları (+2.5°C Eşiği), Akdeniz Biyoçeşitliliği, Sualtı Gözlem İstasyonları ve "Son Resif" İklim Sığınağı
- **Platform:** Web (HTML5 / Tarayıcı Uyumlu) veya PC (Windows)

---

## 2. Hikâye ve Evren (Kâşiflerin Misyonu ve "Son Resif")
Yıl 2050... Küresel iklim krizi durdurulamayan sıcaklık artışları sonucunda **+2.5°C eşiğini aşmış**, kutuplar erimiş ve okyanus seviyeleri metrelerce yükselmiştir. Akdeniz kıyı kentleri, gökdelenleri ve caddeleriyle bütünüyle sular altında kalarak batık bir sualtı harabesine dönüşmüştür. Yüzey suyu sıcaklığı 31.8°C'yi aşarak sığ sulardaki tüm mercanları ve resifleri ağartarak (öldürerek) yok etmiştir.

**Okyanus Kâşifleri** ekibi batık şehre sıradan bir keşif için gelmemiştir:  
Tüm dünyada mercanların yok olduğu bu distopyada, Akdeniz'in derin batık kanyonunun dibinde direnen **son biyolojik vahayı ("SON RESİF")** korumak, genetik tohumları muhafaza etmek ve ekosistemi yeniden canlandırmak için **İleri Araştırma İstasyonu'nu** kurmuşlardır.

Ancak patlayan tarihi bir Akdeniz fırtınası kahramanımız **Caretta**'yı kâşiflerden koparmış; kâşifler istasyonun sualtı hava kilidine sığınmıştır. Caretta, batık sokaklardaki yerli canlılarla (Sarı Yengeç, Deniz Tavşanı, Taş Kestanesi vb.) konuşup kâşiflerin izini sürmeli, ekosistemi boğan atıkları dönüştürmeli ve istasyona ulaşmalıdır. Caretta'nın istasyon kapısını açması; **tüm Akdeniz'in geleceğini taşıyan Son Resif'in kapısını açmak ve yaşamı kurtarmak anlamına gelir.**

---

## 3. Temel Mekanikler ve Oynanış (Core Mechanics)

### 3.1. Envanter Kabuk Sistemi (Sayısal Sayaç & HUD Envanter Mekaniği)
Caretta bir deniz kaplumbağası olduğu için sırtındaki kabuk tematik bir **envanter çantası** işlevi görür; ancak fiziksel olarak çöpler kaplumbağanın üstüne yapıştırılmaz. Oynanış akıcılığı ve temizliği için sistem **tamamen sayısal ve arayüz (HUD) odaklıdır**:
- **Temasla Toplama (Sayısal Dönüşüm):** Caretta deniz tabanındaki bir plastik, cam veya metal atığa dokunduğunda, nesne dünyadan kaybolur (`queue_free`) ve HUD'daki envanter sayacına anında eklenir (+1 Plastik, +1 Cam vb.).
- **Taşıma Kapasitesi (Slotlar):** Caretta'nın kabuğu başlangıçta maksimum 5 atık taşıyabilir (`Toplanan Atıklar: X / 5`).
- **Teslim Etme & Eksilme:** Kabuklu canlılara (Pina, Yengeç vb.) veya geri dönüşüm noktalarına gidildiğinde atıklar sayısal olarak envanterden düşer (-1) ve karşılığında ödüller, rozetler ve geçitler açılır.
- **Envanter Menüsü & Denize Bırakma ([I] Tuşu):** Oyuncu `I` (veya `ı`) tuşuna basarak kabuk envanter panelini açabilir. Açılan menüde toplanan tüm atıklar türlerine göre ikonlarıyla (🧴 Plastik, 🍾 Cam, 🥫 Alüminyum) listelenir. Oyuncu dilediği atığın yanındaki *"Denize Bırak"* butonuna basarak atığı envanterden çıkarıp denize geri bırakabilir. Bırakılan atık anında Caretta'nın önüne 3D olarak spawn edilir ve 1.5 saniyelik toplama korumasıyla denizde yüzmeye başlar.
- **Sürtünme & Taktik:** Çanta doldukça oyuncu taktiksel karar verir: *"Elimdeki atıkları hemen geri dönüşümcüye teslim edip hafiflemeli miyim, yoksa foka yakalanmadan hızla kaçabilir miyim?"*

### 3.2. Geri Dönüşüm Renk Kodlu Kabuklular Mekaniği (Sıfır Atık & Akdeniz Biyoçeşitliliği)
Denizin dibindeki batık binalarda yaşayan yerli Akdeniz kabukluları ve omurgasızları, Caretta'dan kendilerini korumak veya sığınaklarını güçlendirmek için çöpleri getirmesini ister. Canlılar ve rolleri, evrensel **Geri Dönüşüm Renk Kodları** ve Akdeniz/Antalya deniz ekolojisiyle birebir eşleşmiştir:

#### 🌊 Akdeniz ve Antalya Ekolojisine Birebir Uyarlanan Türler

| Geri Dönüşüm Grubu | Evrensel Renk | Akdeniz / Antalya Türü | Neden Akdeniz İçin Birebir Uygun? (Ekolojik Gerekçe & Rol) |
| :--- | :--- | :--- | :--- |
| **Plastik Kabuklular** | 🟡 **Sarı** | **Akdeniz Sarı Taş Yengeci**<br>*(Xantho poressa)*<br>& **Altın Mağara Süngeri**<br>*(Aplysina aerophoba)* | • **Doğal Sarı Renk:** *Xantho poressa*, adını Antik Yunanca "Xanthos" (Sarı) kelimesinden alan, Antalya sığ falez ve kayalıklarında yaşayan parlak sarı/hardal renkli yerli yengeçtir.<br>• **Plastik Kesici Kıskaçlar:** Güçlü sarı kıskaçlarıyla batık sokaklardaki pet şişe, poşet ve hayalet ağları parçalar; Caretta'nın yüzme sürtünmesini azaltarak hız bonusu verir. |
| **Cam Kabuklular** | 🟢 **Yeşil** | **Akdeniz Taş Kestanesi**<br>*(Paracentrotus lividus)*<br>& **Akdeniz Yassı İstiridyesi**<br>*(Ostrea edulis)* | • **Doğal Koyu Yeşil:** *Paracentrotus lividus*, Antalya falezlerinin en yaygın koyu yeşil/zeytuni kestanesidir. Sırtına deniz tabanındaki parlak camları takarak kamuflaj zırhı yapması biyolojik olarak gerçektir.<br>• **Berraklaştırma:** İstiridye günde onlarca litre suyu filtreleyerek suyu kristal berraklığına kavuşturur, karanlık mağaraları açar. |
| **Metal Kabuklular** | 🔘 **Gri / Gümüş** | **Akdeniz Zırhlı Böceği / Dikenli Istakoz**<br>*(Palinurus elephas)*<br>*(Alternatif: Ayı Istakozu - Scyllarides latus)* | • **Batıkların Gümüş/Gri Muhafızı:** Kaş-Kekova ve Antalya falezlerindeki derin batık mağaralarında yaşayan, kalın kitin ve kireçli dikenlerle kaplı dev zırhlı kabukludur.<br>• **Ağır Kuvvet:** Metal parçalarından aldığı güçle kilitli batık çelik kapılarını ve demir ızgaraları parçalayarak yeni gizli yollar açar. |
| **Kağıt / Organik** | 🔵 **Mavi** | **Akdeniz Boyalı Deniz Tavşanı**<br>*(Felimare picta / Nudibranch)*<br>& **Akdeniz Yastık Mercanı**<br>*(Cladocora caespitosa)* | • **Doğal Safir Mavisi:** *Felimare picta*, Antalya ve Kaş falezlerinin en göz alıcı, parlak safir mavisi gövdeli ve sarı çizgili yerli deniz tavşanıdır (kabuksuz deniz salyangozu).<br>• **Selüloz Ayrıştırma & Şifa:** Törpü diliyle (radula) batık kütüphanelerin kağıt ve lifli atıklarını ayrıştırarak resifi oksijen çöküşünden kurtarır; Caretta'ya can/direnç (HP) yenilenmesi sağlar. |

* **Oynanış Döngüsü:** Caretta haritadan atığı alır, sırtındaki envanterine yükler. Doğru renkteki kabukluya ulaştığında `[E]` tuşuna basarak atığı teslim eder. Atık teslim edildiğinde kabuklu sadece ödül vermekle kalmaz; küresel ısınma gerçekleştikten sonra o atık türünün denizlerde nelere yol açtığını anlatan çarpıcı bilimsel gerçekleri aktarır.

#### 3.2.1. Okyanus Kâşifleri Görev Döngüsü & Kabukluların Çift Aşamalı Diyalog Yapısı
Caretta'nın temel amacı kayıp araştırma ekibini ve **Okyanus Kâşifleri İleri Araştırma İstasyonu**'nu bulmaktır. Bu nedenle Caretta, karşılaştığı kabuklu canlılara istasyonun yerini, caddesini ve giriş şifrelerini sorar. 

> [!NOTE]
> **Kadim Pina** ve **Deri Sırtlı Dev** doğrudan iklim hafızası ve çevre felaketlerinin kadim tanıklarıdır; onlara şifre sorulmaz. İstasyonun izini süren ipuçları yalnızca sokaklardaki atıkları toplayıp geri dönüştüren bu 4 yerel kabukludan takas yoluyla elde edilir.

Her kabuklu ile diyalog iki aşamalı, biyolojik olarak tutarlı ve organik bir takas mantığına dayanır:
1. **İstek & Tehdit Aşaması (Atık Getirilmeden Önce - Idle):**
   - Caretta yalnızca Okyanus Kâşifleri'ni sorar (istasyon adı geçmez, henüz bilmiyordur): *"Hey, bakar mısın? Okyanus Kâşifleri'ni gördün mü? Fırtınada onlardan ayrı düştüm..."*
   - Kabuklu bedavaya bilgi vermeyi reddeder; biyolojik savunma refleksini sergiler ve atık talep eder. Örneğin **Sarı Yengeç**, iri kıskaçlarını öne uzatıp: *"Bana plastik şişe getirirsen konuşurum. Eğer boş dönersen o yumuşak yüzgeçlerini kıskaçlarımla kıstırır, kabuğunu çatlatırım ha! Hadi, git bana plastik şişe bul!"* diyerek Caretta'yı gönderir.
2. **Bilgi Aşaması & Beceri Gelişimi (Atık Teslim Edildiğinde - Delivery):**
   - **500 Yıllık Gerçek:** Yengeç plastiği çatırdatır: *"Ver şunu! Hah... 500 yıl boyunca çürümeyen saf polimer. Bu kaynayan asitli suda kabuğuma zırh yapacağım, sonsuza kadar erimez."*
   - **Sert ve Distopik İpucu:** Kâşiflerin batık gökdelen kanyonuna kaçtıklarını söyler: *"Batık binaların arasındaki karanlık kanyona kaçtılar. Arkalarına bile bakmıyorlardı; buradaki herkes gibi onlar da can derdindeydi. Alacağını aldın, şimdi kovuğumun önünden çekil!"*
   - **Bilgi Temelli Oyunlaştırma ("Bilgi Güçtür"):** Yengeç yapay eşya veya öğüt vermez. Kanyon rotası netleşen Caretta'nın kanyon yönelimi gelişir; sistem bu kazanımı **"Kâşif Bilgisi: Batık Kanyon / Hız Becerisi (1.25x)"** olarak yansıtır.

#### 3.2.2. COP31 İklim Hedefleri ve Oynanış Güçleri Eşleşme Matrisi
Her kabuklunun takas karşılığı Caretta'ya kazandırdığı beceri ve oynanış katkısı, **COP31 (Antalya 2026)** zirvesinin resmi iklim eylemi sütunları (*Climate Action Pillars*) ve deniz ekolojisi ilkeleriyle doğrudan bağlantılıdır:

| Kabuklu & Atık Türü | Kazandırdığı Oynanış Gücü | Eşleştiği COP31 İklim Hedefi | İklimle Gerçek Bağlantısı (Neden Bu Özellik?) |
| :--- | :--- | :--- | :--- |
| 🟡 **Sarı Yengeç**<br>*(Plastik Atık)* | ⚡ **Yüzme Hızı Bonusu**<br>*(Sürtünmenin Azalması)* | **Döngüsel Ekonomi & Enerji Verimliliği**<br>*(Energy Efficiency & Drag Reduction)* | Denizdeki plastik poşet ve hayalet ağlar kaplumbağaların gövdesine dolanarak hidrodinamik sürtünme yaratır ve yüzme enerjilerini tüketir. Yengeç bu plastik yükü temizlediğinde Caretta minimum enerjiyle maksimum hız ve verim kazanır. |
| 🟢 **Taş Kestanesi**<br>*(Cam Atık)* | 💡 **Biyolüminesans Işık**<br>*(Görüş Alanının Açılması)* | **İklim Şeffaflığı & Okyanus Asitlenmesi Takibi**<br>*(Early Warning & Climate Transparency)* | Aşırı CO2 denizleri asitleştirip ısınma fitoplankton patlaması yarattığında sular zifiri karanlığa bürünür. Cam, asitte erimeyen tek malzemedir. Kestanenin Caretta'ya taktığı prizma ışığı; karanlık derinlikleri aydınlatmayı, erken uyarıyı ve iklim şeffaflığını simgeler. |
| 🔘 **Zırhlı Istakoz**<br>*(Metal Atık)* | 🛡️ **Batık Yarma Gücü**<br>*(Wreck Breaker)* | **İklim Dayanıklılığı & Altyapı Adaptasyonu**<br>*(Climate Resilience & Disaster Adaptation)* | İklim krizinin doğurduğu fırtına ve kasırgalar batık binaları yıkar, demir ızgaralarla yolları kilitler. Istakoz'un verdiği metal takviyeli zırh; Caretta'ya iklim felaketlerinin yıktığı altyapı enkazlarını devirme ve aşırı koşullara direnme gücü (Resilience) kazandırır. |
| 🔵 **Boyalı Deniz Tavşanı**<br>*(Kağıt & Lifli Atık)* | ❤️ **Can Barı (HP) Yenileme**<br>*(Direnç Kazanımı)* | **Mavi Karbon & Doğa Temelli Çözümler**<br>*(Blue Carbon & Ecosystem Restoration)* | Suda çürüyen kontrolsüz kağıt ve organik atıklar dipteki oksijeni tüketip "hipoksi (ölü bölgeler)" yaratır. Deniz tavşanı törpü diliyle bu lifleri ayrıştırarak resifi oksijensizlikten kurtarır ve saf oksijen pompalanmasını sağlar. Caretta'nın canının dolması, doğanın kendini onarmasını (Restorasyon) temsil eder. |

### 3.3. Sıcak Su Kaçınma Mekaniği (Termal Stres & Okyanus Isınması)
- Haritanın bazı kısımlarında sular aşırı derecede sıcaktır (Görsel olarak turuncu/kırmızı dalgalanmalar ve buhar kabarcıkları ile belli edilir).
- **Termal Stres Barı:** Caretta sıcak suya girdiğinde ekran kenarları kızarır ve sıcaklık göstergesi hızla dolar.
- **Kaçınma Taktikleri:** Oyuncu derin soğuk su akıntılarına (Mavi soğuk kanallar) dalmalı veya gölgelik batık binalarda serinleyerek barı düşürmelidir. Bar dolarsa Caretta bayılır ve son kontrol noktasına döner.

---

### 3.4. İzci Fuları ve Başarım Rozetleri Sistemi (Merit Badges)
Caretta'nın boynundaki **Uluslararası İzci Fuları**, oyunda kazanılan başarımların işlendiği sembolik bir kuşak/arayüz işlevi görür. Tıpkı geleneksel izcilikte uzmanlık kazandıkça takılan **Liyakat Rozetleri (Merit Badges)** gibi, oyuncu çevre dostu eylemleri tamamladıkça rozetler kazanır ve bu rozetler Caretta'ya kalıcı pasif avantajlar sağlar:

| Rozet Adı | Kazanma Şartı | Verilen Pasif Avantaj / Unvan |
| :--- | :--- | :--- |
| 🎖️ **Plastik Avcısı** | 10 Plastik atık toplayıp Akdeniz Sarı Taş Yengeci'ne (*Xantho poressa*) teslim etme. | Caretta'nın yüzme sürtünmesi azalır, %10 daha hızlı yüzer. |
| 🎖️ **Cam Ustası / Berrak Sular** | 10 Cam atığı Akdeniz Taş Kestanesi & İstiridye'ye (*Paracentrotus lividus* / *Ostrea edulis*) teslim etme. | Caretta'nın etrafındaki görüş menzili (aydınlık çemberi) genişler. |
| 🎖️ **Metal Dönüştürücü** | 10 Metal kutuyu Zırhlı Akdeniz Böceği'ne (*Palinurus elephas*) teslim etme. | Kabuk dayanıklılığı artar, envanterde +1 ek slot açılır. |
| 🎖️ **Resif Şifacısı** | 10 Kağıt/Organik atığı Akdeniz Boyalı Deniz Tavşanı'na (*Felimare picta*) teslim etme. | Caretta'nın can (HP) yenilenme hızı %25 artar. |
| 🎖️ **Termal Kâşif / Sıcaklık Direnci** | Sıcak su bölgelerinde yanmadan 30 saniye hayatta kalma. | Termal stres barı %20 daha yavaş dolar. |
| 🎖️ **Sıfır Atık Öncüsü** | Tüm atık türlerinden en az 5'er adet ayrıştırma. | "Usta Geri Dönüşümcü" unvanı ve özel ışıma efekti. |
| 🎖️ **Sahanda Yumurta Ziyafeti** | İlk kez yerli Sahanda Yumurta Denizanası (*Cotylorhiza tuberculata*) tüketme. | Doğal Akdeniz besini & şifa bilinci (+25 Can). |
| 🎖️ **İklim Elçisi (En Büyük Rozet)** | Tüm görevleri bitirip Okyanus Kâşifleri üssünü uyandırma. | Oyunu bitirme başarımı ve COP31 resmi katılım belgesi rozeti. |

---

### 3.5. Doğal Tehdit Mekaniği: Akdeniz Foku Devriyesi & Sprint Kaçış
Ekosistemin gerçekçi bir yırtıcısı olarak **Akdeniz Foku (*Monachus monachus*)** haritada bağımsız bir tehdit unsuru olarak yer alır:
- **Devriye Durumu (PATROL):** Fok kendi mağarası ve açık resif civarında serbestçe süzülür.
- **Kovalama (CHASE):** Caretta fokun algılama alanına (11.5 metre) fazla yaklaştığında fok saldırganlaşır; HUD üzerinde *"🚨 DİKKAT: AKDENİZ FOKU PEŞİNDE! [SHIFT] İLE HIZLA KAÇ!"* uyarısı yanıp söner ve fok hızla Caretta'yı kovalamaya başlar.
- **Hemen Bırakma & Yuvaya Dönüş (RETURN):** Oyuncu `Shift` tuşuna basarak aradaki mesafeyi çok az açtığı anda (14.5 metre) VEYA fok kendi yuva noktasından 18 metreden fazla uzaklaştığında, fok anında takibi bırakır, HUD uyarısı söner ve fok doğrudan orijinal devriye noktasına geri döner (`RETURN`). Geri dönerken 4 saniyelik de-aggro soğuma süresi devreye girerek oyuncuyu tekrar rahatsız etmesi önlenir.
- **Hasar & Isırık:** Fok Caretta'ya yetişirse can barından 20 birim hasar verir ve kaplumbağayı geriye savurur.

### 3.6. Biyoçeşitlilik & İklim Anlatıcıları (Bilimsel İkili Denge)
Oyundaki iklim krizi mesajı iki farklı deniz canlısının gerçek biyolojisine dayandırılmıştır:
1. **Kadim Pina (*Pinna nobilis* - Akdeniz'in Yerleşik Hafızası):**
   - Akdeniz'e endemik, deniz tabanına kök salmış dev midye.
   - **Anlattığı Kriz:** Yerel Akdeniz sıcak dalgaları (*marine heatwaves*), deniz suyunun 30°C'yi aşarak ekosistemi kırıp geçirmesi ve kitlesel ölümler.
2. **Deri Sırtlı Bilge Dev (*Dermochelys coriacea* - Kutuplardan Gelen Göçebe):**
   - 80-90 yıla kadar yaşayabilen, kutup ve buz gibi dondurucu sulara girebilen tek sürüngen; okyanuslar arası göç ederken Akdeniz ve Antalya'ya da uğrar.
   - **Anlattığı Kriz & Buzul Diyaloğu:** Caretta ile karşılaştığında serinlemek için bir parça buz ister, sonra acı bir tebessümle *"Aa, unuttum... Artık buzlar yoktu değil mi? Yaşlandım artık, aklım hep o serin gençliğime gidiyor..."* diyerek gençliğinde gördüğü devasa mavi buz dağlarını, üzerlerindeki beyaz kutup ayılarını ve penguenleri anlatır. Ardından küresel ısınmayla okyanusların nasıl ısındığını, devasa buzulların inleyerek çatlayıp gürültüyle eridiğini Caretta'ya birinci ağızdan aktarır. Oyuncuya *"Kutup Gezgini"* rozetini kazandırır.

### 3.7. Kıyı Jeolojisi & Dalgalı Kum Tabanı (Fiziksel Çarpışma ve Harita Sınırları)
- **Akdeniz Kum Tepeleri (Subaqueous Dunes):** Deniz tabanı dümdüz bir levha yerine, dip akıntıları ve dalga hareketlerinin şekillendirdiği doğal dalgalı kum tepelerinden (*megaripples / sandbanks*) oluşur.
- **Katı Taban Çarpışması (No-Clipping):** Kum zemine birebir oturan 3D trimesh çarpışma gövdesi (`ConcavePolygonShape3D`) eklenmiştir. Caretta kumun içine veya altına asla batamaz; kum tepelerinin kıvrımları boyunca kayarak yüzer.
- **Doğal ve Görünmez Sınırlar (Sanctuary Bounds):** Harita dışına kontrolsüz çıkışı ve su yüzeyinden göğe uçmayı engelleyen tavan ($Y = 18$) ve çevre ($X, Z = \pm 85$) görünmez sınır kutuları eklenmiştir. Böylece oyuncu korunaklı, tutarlı bir resif alanında kalır.
- **Batık Binaların Katı Çarpışma Gövdesi (Building Collisions):** Haritadaki tüm batık gökdelenlere (`Building1`, `Building2`, `Building3`) birebir boyutlu `StaticBody3D` ve `BoxShape3D` çarpışma sınırları entegre edilmiştir. Caretta ve Akdeniz Foku binaların duvarlarından içeri geçemez, duvarlara çarparak etraflarından süzülür.

### 3.8. Okyanus Kâşifleri İleri Araştırma İstasyonu (Nihai Hedef & Modüler Su Altı Üssü)
- **Ana Hikâye Amacı:** Caretta'nın temel amacı; şiddetli fırtınalar ve termal akıntılar yüzünden koptuğu insan araştırmacıları ve diğer "Okyanus Kâşifleri" ekibinin sular altındaki yüksek teknolojili üssünü bulmaktır. Batık caddelerdeki atıkları toplayıp yerli Akdeniz kabuklularına teslim ederek güçlenen Caretta, haritanın en derin noktasındaki bu üsse ulaşır.
- **Modüler Silindirik 3D Mimari:**
  - **Merkez Komuta & Yaşam Modülü:** Dikey ana silindir, üzerinde yüksek basınçlı gözlem kubbesi ve turkuaz ışık yayan panoramik pencereler.
  - **Yan Silindirler (Kanat Modülleri):** Basınçlı geçit tüpleriyle bağlanan sol ve sağ yatay silindirik laboratuvarlar (Oksijen üretim ünitesi ve batarya/enerji deposu).
  - **Arka Reaktör Modülü:** Jeotermal soğutma ve filtrasyon sağlayan arka silindirik pod.
  - **Hava Kilidi (Airlock Docking Port) & İletişim Kulesi:** Caretta'nın yanaşabileceği sarı ikaz çerçeveli giriş kapısı ve tepe noktasında su altı sisini delip yanıp sönen kılavuz sinyal feneri (`OmniLight3D`).
- **İstasyona Ulaşma & Final Etkisi:**
  - Caretta istasyonun hava kilidine ulaştığında `[E]` ile telsiz bağlantısı kurar.
  - İstasyon yapay zekası (A.T.L.A.S.) ve Okyanus Kâşifleri ekibi Caretta'yı karşılar.
  - İstasyonun ana soğutma ve oksijen türbinleri çalışmaya başlar, istasyonun dış ışıkları kutlama turkuazına döner ve oyuncuya en yüksek başarı unvanı olan 🎖️ **"İklim Elçisi"** rozeti verilir.

---

## 4. Bölüm Tasarımı (Seviye Akışı)
1. **Seviye 1: Batık Caddeler (Plastik Tehlikesi)**  
   - Oyuncu temel yüzme kontrollerini ve Akdeniz Sarı Taş Yengeci (*Xantho poressa*) ile plastik ayrıştırmayı öğrenir.
2. **Seviye 2: Termal Kanyon (Isınan Akıntılar)**  
   - Sıcak su bölgelerinden kaçınma mekaniği devreye girer. Akdeniz Taş Kestaneleri (*Paracentrotus lividus*) ve Yassı İstiridyeler (*Ostrea edulis*) için cam toplanarak karanlık kanyon aydınlatılır.
3. **Seviye 3: Kâşifler Sığınağı (Final)**  
   - Metal kutularla Zırhlı Akdeniz Böceği'nin (*Palinurus elephas*) yardımı alınarak ÖÇK Okyanus Kâşifleri İleri Araştırma İstasyonu'nun kapısı açılır. Akdeniz Çalı Mercanı (*Cladocora caespitosa*) kolonilerine hayat verilir, "Okyanus Kâşifleri" ile buluşulur ve denizlere temiz oksijen pompalanarak bölüm tamamlanır.

---

## 5. Hackathon ve Tema Uyumu Değerlendirmesi
- **COP31 Uyumu:** Resmi maskot Caretta ve resmi gençlik projesi olan *Okyanus Kâşifleri* doğrudan ana karakter ve amaç haline getirilmiştir.
- **Sıfır Atık Farkındalığı:** Geri dönüşüm kutu renkleri (Sarı: Plastik, Yeşil: Cam, Gri: Metal, Mavi: Kağıt) interaktif bir oyun mekaniğiyle oyuncuya ezberletilir.
- **Okyanus ve Denizler / İklim:** İklim krizinin deniz sıcaklıklarını artırması ve ekosistemi tehdit etmesi doğrudan oynanış riski olarak entegre edilmiştir.

