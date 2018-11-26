# Diyot
Diyot; akımı tek yönlü geçiren, yarı iletkenden oluşan devre elemanıdır. Diyodun anot(+) ve katot(-) olarka iki ucu vardır. Diyodun + ucuna gerilim kaynağının + ucu, - ucuna gerilim kaynağının - ucu gelecek şekilde bağlantı yapıldığında diyot iletime geçer. Bu tarz bağlantıya doğru bağlantı tam tersi bağlantıya da ters bağlantı denir. Diyotun bu tek yönde akım geçirme özelliği ile özellikle ac - dc çevirimi doğrultucu devrelerde kullanılmasını sağlar.

![Diyot Gösterimi](https://github.com/Bisbiliroglu/Proteus_Simulasyonlar/blob/master/Diyot/wiki_pics/Circuit-symbol-and-examples-of-standard-diode-300x242.png)


diyot aşağıdaki amaçlar için kullanılabilir.
1. Dalgaların doğrultulması
2. Dalgaların kırpılması
3. Filtreleme işlemleri
4. Gerilim regülasyon devreleri
5. Koruma devreleri
6. Işıklandırma ve kullanıcı uyarı işlemleri 

![Diyot Çeşitleri](https://github.com/Bisbiliroglu/Proteus_Simulasyonlar/blob/master/Diyot/wiki_pics/diode-symbol.jpg)

Yukarıdaki kullanım işlemlerine göre farklı çeşitte diyotlar vardır. Bunlar;
1. Zener diyot
2. Tünel diyot
3. Işık yayan diyot (LED)
4. Foto diyot
5. Varaktör - Varikap diyot
6. Schottky diyot
7. Pin diyot
8. IMPATT diyot 

### Zener diyot

 Devreye ters yönde bağlanan ve uçlarına uygulanan gerilimi sabit tutmaya yarayan diyotlardır. Zener diyotlar belli bir gerilim değerine kadar akım geçirmezler. Bu gerilime kırılma ya da zener gerilimi (Vz) adı verilir. Devreye doğru yönde bağlandığı zaman normal bir diyot gibi çalışır. Ters yönde bağlandığı zaman ise kırılma gerilimine (zener gerilimine) kadar iletime geçmez, kırılma gerilimi aşıldığında ise çığ etkisi şeklinde akım geçirir ve iletime geçer. Ters gerilim kalkınca, zener diyot da normal haline döner. Zener diyotlar ters polarlamada çalıştıkları için devreye ters bağlanırlar. Zener noktası (kırılma gerilimi) değeri üretim aşamasında katkı maddesi miktarı ayarlanarak belirlenir. Piyasada değişik gerilim değerlerine sahip zener diyotlar bulunmaktadır. Zener diyodu yüksek akıma karşı korumak için direnç ile seri bağlamak gerekir.

### Tünel diyot

Tünel diyotlar, özellikle mikro dalga alanında yükselteç ve osilatör olarak yararlanılmak üzere üretilmektedir. P-N birleşme yüzeyi çok ince olup, küçük gerilim uygulamalarında bile çok hızlı ve yoğun bir elektron geçişi sağlanmaktadır. Bu nedenledir ki Tünel Diyot, 10.000 MHz 'e kadarki çok yüksek frekans devrelerinde en çok yükselteç ve osilatör elemanı olarak kullanılır.
 Yükselteç olarak: Tünel diyot, negatif direnci nedeniyle, uygun bir bağlantı devresinde kaynaktan çekilen akımı arttırmakta, dolayısıyla bu akımın harcandığı devredeki gücün yükselmesini sağlamaktadır.

### LED

Doğru yönde gerilim uygulandığı zaman ışıyan, diğer bir deyimle elektriksel enerjiyi ışık enerjisi haline dönüştüren özel katkı maddeli PN diyotlardır. Uygulamada aşırı akım geçirerek yanmaması için genelde direnç ile beraber kullanılmaktadır. 

### Foto Diyot

Üzerine ışık düştüğünde iletken olarak - ucundan + ucuna doğru akım geçiren elemanlardır. Üzerine düşen ışığın şiddeti ile iletkenliği değişmektedir. Işık şiddetini ölçmek ve ışıkla kontrol gibi devrelerde kullanılmak üzere devreye ters yönde bağlanılır.

### Varaktör 

Devreye ters bağlanarak uçlarına düşen gerilime göre kapasite üreten elemandır. Günlük yaşamda Değişken Kapasiteli Diyot olarak da bilinen bu elemana gerilime bağlı olarak kapasitesi değiştiğinden varaktör veya varikap adı verilmiştir. 0 - 100 Volt arasındaki gerilimlerde çalışabilen varaktörler 200 GHz gibi yüksek frekans değerlerine kadar kullanılır. 3 - 100 pikoFarad arasında kapasite değerleri alırlar ve telekomünikasyon alanında frekans kontrolünde kullanılırlar.

### Schottky diyot

Alman fizikçi Walter H. Schottky tarafından yarı iletken teknolojisi ile birlikte bulunan Schottky diyodu, güç elektroniği elemanı olarak bilinirken aynı zamanda sıcaklık taşıyıcı diyot olarak da bilinir. Düşük seviyede ileri gerilim düşümü ve çok hızlı anahtarlama gibi kabiliyetleri bu tür diyodu diğer diyotlardan ayırıcı bir özellik haline getirir. Silikon diyotlarda üzerinden akım geçerken diyot üzerine düşen gerilim 0.6V - 1.7V arasında değişirken, Schottky diyotlarda ise bu gerilim değeri yaklaşık olarak 0.15V - 0.45V arasında değişir. Bu sayede çok daha hızlı bir anahtarlama sağlanırken sistemin verimi de aynı oranda bir artış gösterir. Bu elemanlar doğru polarmada 0.25 volt değeriyle bile iletime geçebilirler. Çalışma prensipleri genel olarak normal diyotlar ile büyük oranda benzerlik gösterir. Güç kayıpları çok az olmasına rağmen gerilim ve akım değerleri normal ve hızlı diyotlara göre daha düşüktür. Dezavantaj olarak ise normal diyotlardan daha fazla ters yönde akım geçirmesi söylenebilir.

### Pin diyot

Pin diyot, P+-I-N+ yapıya sahip diyotlardır. P+ ve N+ bölgelerinin katkı maddesi oranları yüksek ve I bölgesi büyük dirençlidir.
Alçak frekanslarda diyot bir p-n doğrultucu gibi çalışır. Frekans yükseldikçe I bölgesi de etkinliğini gösterir. Yüksek frekanslarda I bölgesinin doğru yöndeki direnci küçük, ters yöndeki direnci ise büyüktür.
Diyodun direnci uygulama yerine göre iki limit arasında sürekli olarak veya kademeli olarak değiştirilebilmektedir.
Pin diyotlar değişken dirençli eleman olarak, mikrodalga devrelerinde, zayıflatıcı, faz kaydırıcı, modülatör, anahtar, limitör gibi çeşitli amaçlar için kullanılmaktadır.

### IMPATT diyot 

Yüksek frekanslarda negatif direnç, düşük frekanslarda da sığaç gibi davranan bir diyot türü.


