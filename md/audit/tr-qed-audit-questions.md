# QED ile denetim

İzleyen denetim çizelgesi, bir dijital projeyi 8+1 Yasanın süzgecinden geçirir. Her Yasa burada birkaç tanı sorusu sorar ve kaldıraçlarını önerir: bunlar kontrol panelinin ayarları değil, eylem yollarıdır. Elinizdeki zamana göre 2 kullanım var: yalnızca soruları okumak, ki bu kimsenin bakmadığı şeyi ortaya çıkarmaya yeter, ve her Yasaya 0'dan 5'e puan vermek, ki bu projenin profilini verir ve onu 6 ay sonra kendisiyle karşılaştırmaya olanak tanır.

Çizelge, bu kitabın savunduğu kullanıma da elverişlidir: metnini, projeniz hakkında bildiklerinizle birlikte bir asistana verin ve kendiniz yanıtladıktan sonra, onun ne bulduğunu görmek için sırayla onun da yanıtlamasını isteyin. Karar sizde kalır, listeyi o tutar. Projenizi ona vermeden önce içindeki adları çıkarın: “[Bu kitabı bir AI ile sorgulamak](https://github.com/remirosinski/qed/blob/main/md/tr-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” bölümü neyi kendinizde tutmanız gerektiğini söyler.

## Yasa 0: önce niyet
*Her şey, en küçük ekrandan önce bir niyetle başlar. Güven daha kökende tasarlanır.*

Sorular
- Niyet ilk maketten önce yazılmış mı?
- Çözüm seçilmeden önce ürünün neden ve kimin için var olduğu biliniyor mu?
- Güven en baştan tasarlanıyor mu?

Kaldıraçlar
- Niyeti ve sorunu her türlü arayüzden önce ifade etmek.
- Bilineni varsayılandan ayırmak.

## Yasa 1: içerik ve biçim, birlikte
*İçerik ve biçim ayrılmazdır. Tasarım ve kod da öyle.*

Sorular
- Tasarım ve kod birlikte mi düşünülüyor?
- Bir arayüz kararı üretim maliyetini, bir kod seçimi de arayüz üzerindeki etkisini biliyor mu?
- Deneyim borcu adlandırılmış ve bilerek seçilmiş mi?

Kaldıraçlar
- Tasarım ↔ geliştirme ortak dili (token'lar, paylaşılan sistem).
- Borca bilerek karar vermek, onu her yinelemede geri ödemek.
- Reddetmeyi, abonelikten çıkmayı ve sözleşmeyi feshetmeyi kabul etmek, kaydolmak ve abone olmak kadar basit kılmak.

## Yasa 2: bağlamın etkisi
*Bağlam, bir arayüzden yaşadığımız her şeyi değiştirir. İyi bir deneyim uyum sağlar ve koşullar kötüleştiğinde kullanılabilir kalır.*

Sorular
- Deneyim, ortalama bir kullanıcı yerine gözlemlenebilir bağlama (yer, an, cihaz, ağ, kültür) yanıt veriyor mu?
- Ağ yavaşken ya da dikkat başka yerdeyken ürün kullanılabilir kalıyor mu?
- Ürün, içsel bir durumu tahmin etmeden, gözlemleyebildiği bağlamla yetiniyor mu?

Kaldıraçlar
- Gerilemiş durumları birincil durumlar olarak tasarlamak.
- Kırılgan çıkarıma değil, gözlemlenebilir olana dayanmak.

## Yasa 3: her ölçekte tutarlılık
*Aynı motifler ayrıntıdan sisteme yinelenir. Bazı katmanlar hızlı, bazıları yavaş evrilir.*

Sorular
- Motifler bileşenden tüm sisteme kadar tutarlı mı?
- Neyin hızla değişebileceği ve neyin sabit kalması gerektiği biliniyor mu?
- Yerel bir değişiklik tüm sisteme saygı gösteriyor mu?

Kaldıraçlar
- Yeniden kullanılabilir motiflerle tutarlılık.
- Hızlı katmanları yavaş katmanlardan ayırmak, her ritme saygı göstermek.

## Yasa 4: herkes için erişim
*Deneyim çok çeşitli insanlara, artık makinelere de seslenir. Önce insanlar.*

Sorular
- Bu tasarımın kimi dışarıda bıraktığı (engellilik, bağlam, kültür) biliniyor mu?
- Arama motorları, asistanlar ve ajanlar ürünü okuyabiliyor, alıntılayabiliyor ve kullanabiliyor mu?
- Bir AI harekete geçtiğinde kimin karar verdiği ve kimin sorumlu olduğu biliniyor mu?

Kaldıraçlar
- Ürünü önce insanlar için erişilebilir kılın. Sonra makineler için yapacaklarınız onlara da yarar.
- Sorumluluk mimarisi: geri alınabilirlik, izlenebilirlik, AI'ın rolüne göre izinler.

## Yasa 5: anı
*Akılda doruk anı ve son kalır. Belleği duygu yapar.*

Sorular
- Deneyimin zirvesi ve sonu tasarlanmış mı?
- Aranan rezonans, kullanıcıyı çıkarına aykırı biçimde alıkoymadan ona hizmet ediyor mu?
- Makine, pohpohlamak ya da uydurmak yerine bilmediğini itiraf ediyor mu?

Kaldıraçlar
- Dönüm anlarına özen göstermek (onboarding, son, başarı).
- Sınırlarını üstlenmek, molalar bırakmak, başka yerlere de bakmaya davet etmek.
- Her ikna yöntemini cam testinden geçirmek: kişi onu görseydi yine işe yarar mıydı ve o zaman ona direnebilir miydi?

## Yasa 6: sürekli uyum
*Canlı bir ürün açık kalır. Onu kullananı asla şaşırtmadan öğrenir ve yenilenir.*

Sorular
- Ürün, onu kullananın yönünü şaşırtmadan öğreniyor mu?
- Uyum, ekibin hâkim olduğu kurallara uyuyor mu?
- Çevresinde her şey değişirken kullanıcı yolunu bulmaya devam ediyor mu?

Kaldıraçlar
- Yönetilen uyarlanma: açık kurallar, sabit yön bulma noktaları.
- Kullanıcının zihinsel haritasını bozmadan evrilmek.

## Yasa 7: canlı ağ
*Hiçbir ürün tek başına var olmaz. Tutumluluk bir tasarım edimidir.*

Sorular
- Ürünün kendi ekosistemi ve diğer ürünler üzerindeki etkileri biliniyor mu?
- Enerji maliyeti, özellikle ajan işlemleri için, tartılıp karara bağlanıyor mu?
- İş döngülerinde kazanılan, harcadığı enerjiyle karşılaştırılıyor mu?

Kaldıraçlar
- Ağ etkilerini ve dışsallıkları çıktının bir parçası olarak düşünmek.
- Enerji maliyetine açıkça karar vermek.

## Yasa 8: geri çekilen arayüz
*Sanatının doruğunda arayüz geri çekilir. Ama görünmez olan anlaşılır ve kontrol altında kalmalıdır.*

Sorular
- Geri çekilen şey kullanıcı için anlaşılır kalıyor mu?
- Kullanıcı, onsuz verilen kararlar üzerinde kontrolü elinde tutuyor mu?
- Geri çekilme, kararı gizlemeden yürütmeyi hafifletiyor mu?

Kaldıraçlar
- Perde arkasında işleyenin özünü görünür kılmak.
- Denetimi ve kontrolü yeniden ele alma olanağını korumak.

---

## 8+1 Yasanın radar grafiği

Bir Yasaya puan vermek, onu 8+1 Yasanın hepsi için aynı olan 0'dan 5'e bir ölçeğe yerleştirmektir. Her puan, ekibin gerçekte ne yaptığını anlatır:

- 0: kimse bunu düşünmedi.
- 1: konuşuluyor, hiçbir şey yapılmıyor.
- 2: yapılıyor, ara sıra.
- 3: yapıldı ve bir kez doğrulandı.
- 4: zaman içinde sürdürülüyor.
- 5: sürdürülüyor, ölçülüyor ve ölçüm şimdiden bir kararı değiştirdi.

Puan, yanıtın iyi olup olmadığını söylemez. Ekibin soruyla ne ölçüde ilgilendiğini söyler. Bir Yasaya puan vermek için 3 sorusunu tek tek ele alın. Her biri için onu kimin sorduğunu, ne yapıldığını ve bunu neyin kanıtladığını arayın: bir belge, bir ekran, bir rakam. Sonra onu ölçeğe yerleştirin. Yasa, en zayıf sorusunun puanını alır. Ortalama alınmaz: 1 alan bir soru, 5 alan 2 soruyla telafi edilmez. Birkaç şey soran bir soru, en zayıf kısmının puanını alır. Ürününüz için konu dışı kalan bir soru üstü çizilir ve sayılmaz.

**Bir örnek, salon rezervasyon portalının Yasa 0'ı** (radarın ve karar sayfasının örneği). Niyet ilk maketten önce yazılmış mı? Evet, tarihli bir çerçeveleme notu var ve her sürümde yeniden okunuyor: zaman içinde sürdürülüyor, 4. Çözüm seçilmeden önce ürünün neden ve kimin için var olduğu biliniyor mu? Resepsiyonun şikâyetleri her ay sayılıyor ve bu rakam şimdiden bir işlevden vazgeçilmesine yol açtı: 5. Güven en baştan tasarlanıyor mu? Saklanan veriler en başından beri listeleniyor ve liste her sürümde gözden geçiriliyor: 4. Dolayısıyla Yasa 0, en zayıf sorusunun puanı olan 4'ü alır. Bu puan radarda Yasa 0'ın eksenine işlenir.

İkinci bir örnek, aynı portalın Yasa 4'ü. Portalın kimi dışarıda bıraktığı biliniyor mu? Klavyeyle yapılan bir rezervasyon başarısız oldu, konuşuluyor, hiçbir şey düzeltilmedi, dolayısıyla 1. Asistanlar portalı okuyabiliyor mu? Etiketler temiz, bir kez doğrulandı, dolayısıyla 3. Portalda hiçbir AI eylemiyor ve üçüncü sorunun üstü çiziliyor. Yasa 4, 1 alır.

Son bir kural ölçeği dürüst tutar. Gösteremeden varsaydığınız şey bir varsayım olarak kalır ve puan orada durur. Gözlemsiz bir puan 2'yi geçmez.

**Dışarıdan mı denetliyorsunuz?** Uygulamada kendi başınıza yapabildiğiniz ve görebildiğiniz şeyler gözlem sayılır: başarılı ya da başarısız bir eylem, süresi ölçülmüş bir bekleme, ekran görüntüsü alınmış bir ekran. Ekibi gerektiren şey varsayım olarak kalır ve 2'yi geçmez. Radar o zaman ekibin amaçladığını değil, kullanıcının yaşadığını söyler. “[Ekip olmadan denetim (dışarıdan)](https://github.com/remirosinski/qed/blob/main/md/tr-quantum-expansive-design-qed.md#ekip-olmadan-denetim-dışarıdan)” bölümündeki 9 adım, her Yasa için bir deneme ve ölçeği ekip olmadan okumanın yolunu verir.

Ardından 9 puanı aktarın. Radarda her Yasanın kendi ekseni vardır: puanı eksen üzerinde işaretleyin, sonra 9 noktayı birleştirin. Ortaya çıkan biçim projenin imzasını çizer, çukurlar da önce nerede harekete geçmek gerektiğini gösterir. Bir AI projeyi açıp kendi tarafında puan verdiyse, onun çizgisini başka bir renkle çizin: 2 puan ya da daha fazla bir fark tartışılır ve gidip bakılmadığı sürece verilen 2 puanın düşük olanı geçerli sayılır. Yalnızca sizin anlattıklarınızı aldıysa, çizgisini değil itirazlarını tutun. Yazdırılacak sayfalardaki örnekte AI, portalın kodunu ve ekranlarını açmış bir ajandır.

Radar genel bir puan değildir: toplamları yakın 2 proje birbirine zıt güçlü ve zayıf yönlere sahip olabilir. Ortalama değil, çukurlar okunur. Her yerde 5'i hedeflemek bir amaç değildir. Bir ürün, kitlesine, maliyetine, takvimine ya da mevzuata göre kendisi için önemli olan Yasaları seçer: 10 uzmanın kullandığı bir iç araç, bir kamu hizmetinin gereklilikleriyle karşı karşıya değildir. Önemli olan, bir puanın neden düşük kaldığını bilmek ve bunu seçmiş olmaktır. Kitaptaki diğer ölçekler bununla karıştırılmamalıdır. Kontrol panelinin kaldıraçları, ajan AI pratiğiniz gibi, adı konmuş bir kademede yer alır: sınıflandırılırlar, puanlanmazlar. 100 üzerinden Erdem İndeksi bir ayar değil, ölçülen bir göstergedir.

### **Bu kitap, tüm formatlarıyla**

Bu Türkçe baskı, insanlar için olduğu kadar asistanları için de özgürce erişilebilir. En hafifi Markdown'dır. İşte 3 format:

* **PDF** (17 MB): https://github.com/remirosinski/qed/blob/main/pdf/tr-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/tr-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), okumak ve bir AI'a sorgulatmak için: https://github.com/remirosinski/qed/blob/main/md/tr-quantum-expansive-design-qed.md

Kitabın kuantum referansı: **UFE-R-202612292005-QED**

Bu, bu sürümün numarasıdır: kitabın denkleminin kısaltması, tarih ve saat, ardından yöntemin kısaltması.
