# KaiserExpedition 1.0.0 — Paper 1.21.1

Minecadia'nın açık expedition açıklamalarından esinlenen, kendi kodu ve kendi otomatik ada haritaları olan bir Paper eklentisi. Minecadia'nın kapalı kaynak eklentisi, özgün modelleri, haritaları veya kaynak paketi değildir. Araştırma ve kaynaklar `research/MINECADIA-EXPEDITIONS-ARASTIRMA-TR.md` içindedir.

## Kurulum

1. **Java 21** ve **Paper 1.21.1** kullanın. Çalışan sunucuyu konsoldan `stop` ile kapatın; eklentiyi canlı yüklemek için `/reload` veya PlugMan kullanmayın.
2. Sunucu/dünyalar ve oyuncu verilerinin yedeğini alın.
3. Paketteki yalnızca `KaiserExpedition-1.0.0.jar` dosyasını sunucunun `plugins/` klasörüne koyun. Kaynak kodu ve test araçlarını kopyalamayın.
4. Para aktarımı için **Vault + gerçek bir ekonomi sağlayıcısı** gerekir; mevcut EssentialsX ekonominiz kullanılabilir. MythicMobs, ModelEngine, özel kaynak paketi ve ücretli eklenti zorunlu değildir.
5. Sunucuyu başlatın. Eklenti kendi `plugins/KaiserExpedition/` veri klasörünü ve `kaiser_expeditions` isimli ayrı boşluk dünyasını oluşturur. Altı ada tick bütçesine yayılmış şekilde hazırlanır.
6. Konsolda `expedition admin status` ile altı adanın `HAZIR` olmasını kontrol edin. Oyuncular `/expedition` ile menüyü açar.

**Mevcut, eklentiye ait olmayan dünyayı aynı isim altında devralmaz.** Böyle bir çakışma varsa isim/sahiplik hatasını düzeltmeden devam etmeyin. `world-name` sadece `kaiser_` önekli doğrulanan isim kabul eder. Bir kez kurulmuş dünyanın adını değiştirerek oyuncuların kaydedilmiş dönüş yerlerini bozmayın.

Bu geliştirme canlı sunucuya otomatik kurulmadı. Kullanıcının canlı `plugins/` klasörüne JAR kopyalanmadı; geliştirme ve çalışma testleri ayrı dizindedir.

## Oyuncunun oynayışı

```text
/expedition                 Ada ve ödül menüsü
/expedition island 1        Birinci adaya git
/expedition start           Seferi başlat / uygun aktif sefere katıl
/expedition stats           Kendi seviyen, XP, banka ve bekleme bilgisi
/expedition claim           Bankadaki para ve eşyaları al
/expedition leave           Kaydedilmiş güvenli dönüş yerine dön
/expedition help            Komutlar
```

Komutun `/exp` ve `/expeditions` kısaltmaları da vardır. Normal oyuncular yönetici komutlarını kullanamaz.

| Ada | Açılma seviyesi | Boss | Temel özel beceri |
|---|---:|---|---|
| Mercan Kıyısı | 1 | Mercan Muhafızı | Gelgit şok dalgası |
| Kadim Orman | 20 | Köklerin Hükümdarı | Orman muhafızları / kök darbesi |
| Kum Mezarlığı | 40 | Kum Celladı | Kum mızrağı |
| Buz Hisarı | 60 | Buz Kraliçesi | Buz patlaması |
| Kül Yanardağı | 80 | Kül İmparatoru | Kor ateşi |
| Hiçlik Tapınağı | 100 | Hiçlik Bekçisi | Hiçlik çekimi |

Her adada varsayılan üç dalga, dalga başına altı özel yaratık ve sonrasında boss vardır. Bossun uyarısından sonra tehlikeli alandan çıkmak için 1,5 saniye vardır; düşük canında öfkelenir. Grup büyüdükçe yaratıkların canı yükselir. Görünümler Minecraft'ın yerleşik mob modelleridir; özel isim/can/hasar, beceriler, parçacıklar, boss bar ve davranış kontrolü eklentiye aittir.

Survival/adventure oyuncuları oynar. Creative, uçuş/süzülme, uygun adada olmama ve katılımcı olmayan saldırganlar ödül kaynağı değildir. Seferden/dünyadan ayrılmak, ölmek veya savaş yarıçapını aşmak katılımı düşürür; katılım bekleme süresi kendiliğinden silinmez. Bossun geri itişlerine karşı sınırda beklemeyin.

Ödül için gerçek katkı gerekir: normal yaratıkta en az iki, bossta en az üç geçerli hasar vuruşu ve yapılandırılan asgari katkı. Çevresel son hasar (ör. boşluk/yanma) veya yetkisiz son vuruş para üretmez. Sabit XP/para havuzu uygun oyuncular arasında hasara göre bölünür, oyuncu sayısıyla çoğaltılmaz. Boss eşyası havuzu varsayılan üç ekmek ve bir demir külçedir; her oyuncuya ayrı bir tam set basılmaz.

## Zor ekonomi

- Para önce kalıcı expedition bankasına yazılır, **öldürür öldürmez cüzdana basılmaz**.
- Varsayılan günlük limit: oyuncu başına **200** ana para birimi. Gün hesabı UTC'dir.
- Varsayılan global sefer bekleme süresi: **300 saniye**. Başka adaya geçmek beklemeyi silmez.
- Dalga yaratığı sabit ortak havuzu: **0,75**. Ada 1 boss havuzu **15**, her üst ada için **20** artış.
- Boss parası, XP ve düşük değerli eşya ayrı kalemlerdir. Banka ve seviye yeniden başlatmada korunur.
- AFK/katkısız oyuncu ödül almaz. Aşırı son vuruş hasarı, yaratığın kalan canından büyük katkı yazılmaz.
- Kendi yaratıklarının ölümünde standart killer-atfını temizleyerek SimpleJobs avcı mesleğinin ikinci bir Vault ödemesi basması engellenir. Bu ayarı varsayılan açık bırakın.
- Dolu envanterde sığmayan eşyalar bankada kalır. Tekrar `/expedition claim` denemek aynı parayı ikinci kez vermez.

Sayısal tablolar ve daha geniş mevcut ekonomi uyarıları `docs/DENGE-TABLOSU.md` ve `docs/EKONOMI-INCELEMESI.md` içindedir. Mevcut sunucunun eski boss scripti ve diğer para kaynakları değiştirilmedi; bu modül bütün eski ekonomiyi tek başına yeniden dengelemez.

## Yönetici komutları

Konsoldan `/` olmadan; oyundan `kaiserexpedition.admin` yetkisiyle kullanılır:

```text
expedition admin status
expedition admin setup
expedition admin inspect OyuncuAdi
expedition admin setlevel OyuncuAdi 20
expedition admin reset all
expedition admin reset 2
expedition admin reload
expedition admin audit
```

`reset` sadece sefer/yaratıkları temizler; oyuncu bankası, XP ve bekleme silinmez. `setlevel` gerçek oyuncu ilerlemesini değiştirir, yalnızca bilinçli yönetici işlemlerinde kullanılmalıdır. Yeniden yüklemede geçersiz yapılandırma reddedilir, önceki geçerli ayarlar korunur; aktif seferin yakalanmış ayarları değiştirilmez. Dünya adının değişmesi yeniden başlatma gerektirir.

### Belirsiz aktarım — körlemesine tekrar ödeme yapmayın

Vault sağlayıcısının aktarım sonucunu doğrulayamadığı veya eşya tesliminden hemen sonra kesinti olduğu durumda bankada `pending` inceleme kaydı tutulabilir. Bu, “ödülü unutmuş” olmak değil, aynı ödülü iki defa vermemek için bilinçli durdurmadır.

Önce `admin inspect` / `admin audit`, ekonomi kayıtları ve oyuncu verilerini/yedeğini karşılaştırın. **Gerçek teslimin gerçekleştiğini doğruladıysanız**:

```text
expedition admin reconcile OyuncuAdi commit
```

**Gerçek teslimin hiç gerçekleşmediğini doğruladıysanız**:

```text
expedition admin reconcile OyuncuAdi rollback
```

`rollback` kontrol edilmeden kullanılırsa mükerrer ödül riski yaratır. Otomatik bir “her pending kaydı geri aç” döngüsü kurmayın. Normal, doğrulanmış başarılı claim için bu komutlar gerekmez.

## Yedekleme ve uyumluluk sınırı

Sunucuyu düzgün kapatarak `plugins/KaiserExpedition/`, `kaiser_expeditions/` ve ekonomi sağlayıcısının oyuncu verilerini birlikte yedekleyin. Veri dosyasını elle düz metin gibi düzenlemeyin; bozuk kayıt otomatik olarak yeni/sıfır banka ile değiştirilmez. Aynı veri klasörünü iki JVM'ye açmayın. `online-mode` / proxy UUID politikasını değiştirmek oyuncu kimliklerini değiştirebilir; geçişi yedek ve eşleştirme planı olmadan yapmayın.

Testlerin yöntemleri, derleme sayıları, kontrol edilen JAR hash'i ve sınırlamalar `docs/TEST-RAPORU.md` içindedir. Gerçek Paper/Vault/Essentials/SimpleJobs testleri, 49 üçüncü taraf eklentinin her kombinasyonuna veya her yük/disk kesintisine hatasızlık garantisi değildir. Canlıya kurmadan önce yedekli staging ve kısa oyuncu testi yapın. Mevcut EssentialsX 2.21.2, Paper 1.21.1 başlangıcında sürüm desteği uyarısı verdi; test edilen ekonomi işlemleri çalıştı. Paper 1.21.1 ile uyumlu ekonomi sağlayıcısı kullanılması önerilir.

## Kaynaktan derleme

Java 21 + Maven 3.9 ile kaynak klasöründe:

```text
mvn clean verify
```

Paper API derleme bağımlılığıdır, üretim JAR'ına gömülmez. Test bağımlılıkları yalnızca test kapsamındadır. Vault API ayrı compile bağımlılığı değildir; çalışma sırasında gerçek Vault servisinden bağlantı kurulur. Paper Maven SNAPSHOT erişimi internet/cache gerektirebilir. Test amaçlı `runtime-tests/probe` eklentisini canlıya kurmayın.
