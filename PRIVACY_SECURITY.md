# Navio Gizlilik, Guvenlik ve Telif Bildirimi

**Son inceleme:** 5 Aralik 2026  
**Kapsam:** Bu belge, depodaki Android telefon ve otomotiv uygulama kaynak kodunun incelenmesine dayanir. Derleme sirasinda yapilandirilan servisler ve ucuncu taraf politikalarindaki degisiklikler bu bilgileri etkileyebilir.

Bu belge teknik bir bilgilendirmedir; hukuki danismanlik veya ucuncu taraflarin veri saklama uygulamalarina dair garanti degildir.

## Kisa ozet

- Harita, adres arama, yakin yerler ve rota ozellikleri internet uzerinden ucuncu taraf servislerle calisir. Bu servisler IP adresinizi ve isteklerin icerigini gorebilir.
- Konum, Android/Google Play Hizmetleri konum saglayicisi araciligiyla cihazda kullanilir. Rota hesaplamak veya konuma gore arama yapmak icin ilgili koordinatlar gerekli servise gonderilebilir.
- Navio hesap acmadan da temel harita ve navigasyon ozelliklerini sunar. Supabase hesap ve bulut esitleme ozellikleri istege baglidir.
- Navio kaynak kodunda reklam, analitik veya ucuncu taraf crash-reporting entegrasyonu tespit edilmemistir. Isletim sistemi, harici uygulamalar ve servis saglayicilarinin kendi telemetrisi bu beyanin disindadir.
- Uygulama konum gecmisini surekli bir iz olarak Navio sunucusuna yuklemez. Hesap esitlemesinde kaydedilen yerler, son aramalar ve iki gorunum tercihi yer alir.

## Cihaz izinleri ve erisilen veriler

| Izin / erisim | Amac |
| --- | --- |
| Internet ve ag durumu | Harita kutularini, arama/POI sonuclarini, rotalari ve istege bagli hesap islemlerini almak. |
| Hassas ve yaklasik konum | Haritada kullanici konumunu gostermek, navigasyon ve konuma yakin arama yapmak. Navigasyon sirasinda konum foreground service ile islenir. Manifestte `ACCESS_BACKGROUND_LOCATION` izni bulunmaz. |
| Ses dosyalarini okuma (`READ_MEDIA_AUDIO`; Android 12 ve oncesinde `READ_EXTERNAL_STORAGE`) | Yalnizca cihazdaki yerel muzik kutuphanesinden parca adi, sanatci, album ve oynatma URI'sini okumak. Navio bu muzik dosyalarini sunucuya yuklemez. |
| Bildirim, foreground service, uyanik tutma, titresim ve ses ayarlari | Aktif navigasyon/medya oynatimini bildirmek ve ekran kapaliyken yonlendirmeyi surdurmek. |
| Bluetooth ve Android Auto izinleri | Arac/medya entegrasyonu ve Android Auto navigasyon yuzeyi. Navio kaynak kodunda Bluetooth taramasi veya yakindaki cihazlari listeleme akisi gorulmemistir. |

Uygulama manifestinde mikrofon, kamera veya rehber izni bulunmaz. Navio konumu Google Play Hizmetleri'nin Fused Location Provider API'sinden ister; Android cihaz ureticisi ve Google'in konum saglayici davranisi ayri gizlilik kosullarina tabi olabilir.

Harici `geo:` ve `google.navigation:` intent'leriyle baska bir uygulamadan hedef alindiginda, gelen hedef koordinati/adresi Navio tarafindan islenir. Bekleyen hedef uygulama icinde tuketilince temizlenir.

## Ucuncu taraf sunucular ve gonderilen veriler

Uygulama istekleri asagidaki HTTPS adreslerine yapabilir. Servisler IP adresi, istek zamani, istemci bilgisi ve gonderilen parametreleri kendi isletim ve gizlilik politikalarina gore kaydedebilir. Bu sunucular Navio tarafindan isletilmemektedir.

| Servis | Adres | Gonderilebilecek veri / amac |
| --- | --- | --- |
| OpenFreeMap | `https://tiles.openfreemap.org/styles/positron` | Stil ve harita kutulari. Istenen kutular, goruntulenen harita bolgesini yaklasik olarak ortaya koyabilir. Cevrimdisi harita indirirken secilen alanin kutulari da istenir. |
| Photon (Komoot) | `https://photon.komoot.io/api/`, `https://photon.komoot.io/reverse` | Adres/yer arama metni; yakinlik siralamasi kullanildiginda arama merkezi; ters geokodlamada koordinat. |
| Nominatim (OpenStreetMap) | `https://nominatim.openstreetmap.org/search`, `https://nominatim.openstreetmap.org/reverse` | Arama metni ve arama bolgesi/koordinat ipuclari; ters geokodlamada koordinat. |
| ArcGIS World Geocoding Service (Esri) | `https://geocode.arcgis.com/arcgis/rest/services/World/GeocodeServer/` | Adres aramasi veya ters geokodlama icin arama metni ya da koordinat. |
| Geoapify Places | `https://api.geoapify.com/v2/places` | Yalnizca derlemede Geoapify API anahtari yapilandirilmissa kullanilir. Harita merkezinin koordinati, arama yaricapi, POI kategorileri ve dil gonderilir. API anahtari uygulama paketinde yer alabileceginden gizli kabul edilmemelidir. |
| Overpass API sunuculari | `https://overpass-api.de/api/interpreter`, `https://overpass.kumi.systems/api/interpreter`, `https://overpass.nchc.org.tw/api/interpreter` | Yakin yerleri bulmak icin gorunen harita alaninin genisletilmis sinirlari ve OpenStreetMap etiket sorgusu. Bir sunucu kullanilamazsa diger genel sunucular denenebilir. |
| OSRM genel rota sunucusu | `https://router.project-osrm.org/route/v1/driving/` | Baslangic, hedef ve varsa ara durak koordinatlari. Yerel BRouter servisi rota veremezse bu hizmete basvurulur; rota disina cikinca yeni baslangic koordinati da gonderilebilir. |
| Supabase (hesap/bulut esitleme) | `https://ztvgkcksahpxfmyybvra.supabase.co` | Hesap kullaniliyorsa kimlik dogrulama, profil ve asagida aciklanan esitleme verileri. |
| Google kimlik dogrulama | Google OAuth, Supabase uzerinden tarayici akisiyla | Google ile giris tercih edilirse kullanici Google'a yonlendirilir; OAuth sonucu Supabase'e iletilir. Google web istemci kimligi uygulamada bulunabilir, ancak Google istemci sirri uygulamaya konmamalidir. |
| Google Play Hizmetleri | Cihazdaki Fused Location Provider | Uygulama konum guncellemelerini Android saglayicisindan alir. Konumun hangi cihaz/Google altyapi bilesenlerinden gectigi cihaza ve sistem yapilandirmasina baglidir. |

Photon, Nominatim ve ArcGIS adres arama servisleri kod yoluna ve servis durumuna gore kullanilir. Uygulama, arama metninin veya koordinatin ilgili servise gitmesini onleyemez. Arama metinleri hassas bilgi icerebileceginden kisi, saglik veya ev adresi gibi ozel verileri aramaya yazarken bunu goz onunde bulundurun.

### Rota ve konum isleme

- Canli konum guncellemeleri harita/yonlendirme arayuzunde cihazda islenir; her konum olcumu otomatik olarak rota sunucusuna gonderilmez.
- Ilk rota isteginde, ara durak eklenince veya yeniden rota hesabi gerektiginde baslangic/hedef/ara durak koordinatlari kullanilir.
- `btools.routingapp` paketi kurulu ve erisilebilir durumdaysa Navio once BRouter servisine cihazlar arasi yerel IPC ile rota koordinatlarini iletir. BRouter kullanilamazsa OSRM genel sunucusu yedek olarak kullanilir. BRouter'in kendi ag/veri davranisi Navio tarafindan denetlenmez.
- Yakin POI isteginde harita sinirlari Overpass'e, Geoapify etkinse harita merkezi, yaricap ve kategori bilgileri Geoapify'e gidebilir.
- Harici bir sesli yonlendirme motoru/Android TTS saglayicisi kullaniliyorsa yonlendirme metninin cihazda mi yoksa saglayicinin altyapisinda mi islendigi secilen motora baglidir.

## Cihazda saklanan veriler

Asagidaki veriler uygulamanin Android'e ozel depolama alaninda veya uygulama calisirken bellekte tutulabilir:

| Veri | Saklama yeri ve not |
| --- | --- |
| Kaydedilen yerler ve son aramalar | `SharedPreferences` icinde; en fazla 30 kayitli yer ve 8 arama. Hesapla oturum aciksa buluta da esitlenir. |
| Mesafe birimi ve tema | Uygulama tercihlerinde; oturum aciksa buluta da esitleme kapsamina girer. |
| Son POI onbellegi | Ad, kategori, koordinat ve adres alanlarini icerebilir; en fazla 500 POI, uygulama ici `SharedPreferences`'ta saklanir. |
| Navigasyon hedefi ve ara duraklar | Navigasyonu yeniden baslatabilmek icin hedef etiketi/koordinati ve ara duraklar uygulama tercihinde tutulur. Navigasyonu durdurmak etkinlik bayragini kapatir; saklanmis hedef degerleri hemen silinmeyebilir. |
| Baska uygulamadan gelen bekleyen hedef | Koordinat, etiket veya arama metni uygulama icinde gecici tutulur ve hedef tuketilince temizlenir. |
| Hesap oturumu | Profil alanlari, e-posta ve Supabase erisim/yenileme token'lari AES-GCM ile sifrelenerek Android Keystore anahtari kullanilarak saklanir. Parola yerel olarak kaydedilmez. |
| Cevrimdisi harita | Kullanici tarafindan indirilen harita kutulari, bolge tanimi ve bolge adi MapLibre'in uygulama depolamasinda tutulur; kullanici uygulama icinden bolgeyi silebilir. |
| Rota/arama ve medya arama onbelleginin bir kismi | Bellek ici LRU onbellegidir; uygulama sureci kapandiginda kaybolur. |
| Yerel muzik katalogu | Android MediaStore'dan okunur; parca adi, sanatci ve album bilgisi Navio tarafindan uzak sunucuya gonderilmez. |

Hesap oturumu disindaki uygulama tercihleri ve POI onbellegi uygulama kodunda uygulama-ici `SharedPreferences` ile saklanir; alan bazinda sifreleme uygulanmaz. Android uygulama alani korumasi kullanilir ancak root edilmis/ele gecirilmis cihazdaki erisime karsi sifreleme garantisi degildir. Telefon manifestinde Android otomatik yedeklemesi `allowBackup=false` olarak kapatilmis.

## Hesap ve bulut esitlemesi

Hesap acma/giris, parola sifirlama ve istege bagli Google girisi Supabase Auth kullanir. Parola giris veya kayit sirasinda HTTPS uzerinden Supabase'e iletilir; Navio parolayi cihaza kaydetmez. Profil duzenleme akisinda su bilgiler gonderilebilir: e-posta, gorunen ad, kullanici adi, telefon, dogum tarihi, sehir ve profil fotografi URL'si. Navio fotograf dosyasi yuklemez; profil fotografinin URL'sini saklayabilir. Google girisi kullanildiginda Google tarafindan saglanan profil alanlari da kullanici hesabina aktarilabilir.

Supabase `navio_user_sync` tablosunda hesapla iliskili olarak su bilgiler tutulur:

- Kaydedilen yerler: ad, enlem, boylam ve kategori.
- Son aramalar: en fazla 8 arama metni.
- Mesafe birimi ve tema tercihi.
- Esitleme zamani (`updated_at`).

Bu bulut kayitlari, istemciden Supabase'e uygulama katmaninda sifrelenmeden gonderilir; tasima HTTPS ile korunur. Veritabani Row Level Security politikasi kullanicinin yalnizca kendi satirini okuyup yazmasina izin verecek sekilde tanimlanmistir. Uygulama kaynak kodunda hesap silme istegi/endpoint'i bulunmamistir; oturum kapatma buluttaki hesap veya esitleme satirini silmez. Supabase tarafinda otomatik veri silme suresi tanimlandigina dair kaynakta bilgi yoktur.

E-posta kayit dogrulamasi uygulama kodunda su anda kapali olan bir ozellik bayragina baglidir. Supabase projesinin sunucu ayarlari farkliysa kayit davranisi degisebilir.

## Veriyi kontrol etme ve silme

- Konum veya muzik erisimini Android uygulama izinlerinden kapatabilirsiniz. Konum izni olmadan konum tabanli ozellikler calismaz.
- Kaydedilmis yerleri uygulamadaki kayitli yerler arayuzunden kaldirabilir, indirilmis cevrimdisi harita bolgelerini silebilirsiniz.
- Oturum kapatma yerel sifreli oturum bilgisini kaldirir; bulut esitleme kayitlarini silmez.
- Kaynak kod incelemesinde hesap silme veya tum arama gecmisini/POI onbellegini temizleyen bir kullanici akisi bulunmamistir. Uygulamayi kaldirmak uygulamanin yerel verilerini siler; Supabase hesabini, Supabase esitleme satirini veya ucuncu taraf servis kayitlarini silmez.
- Supabase verisinin silinmesi icin proje yoneticisinin Supabase tarafinda ilgili kullanici ve kayitlari silmesi gerekir. Bu depoda veri silme talepleri icin bir iletisim adresi tanimlanmamistir.

## Guvenlik notlari

- Kaynak kodda tanimli ag servisleri HTTPS kullanir; Supabase istemcisi de HTTPS disindaki URL'yi reddeder. Uygulama kodunda ozel sertifika sabitleme (certificate pinning) yapilandirmasi gorulmemistir.
- Supabase publishable key ve Google web client ID istemci tarafinda kullanilan degerlerdir. Geoapify anahtari derlemeye eklenirse APK'dan cikarilabilir; hicbiri sunucu sirri gibi kabul edilmemelidir. Supabase service-role anahtari, veritabani parolasi veya Google OAuth client secret APK'ya konmamalidir.
- Supabase tablosu icin RLS kullanilmasi guvenlik icin onemlidir; sunucu politikalari ve OAuth saglayici ayarlari yayina cikmadan once ayrica dogrulanmalidir.
- Uygulama Android navigasyon ve medya entegrasyonlari icin Android Auto ve medya servislerini disariya acar. Bu servisler sistem/otomotiv uygulamalariyla entegrasyon amaciyla kullanilir.
- Genel/ucuncu taraf API'ler Navio'nun hizmet seviyesi veya saklama kontrolu altinda degildir. Hassas arama metinleri ve hedef koordinatlari icin ucuncu taraf politikalarini da inceleyin.

## Ucuncu taraf telif, lisans ve atif

- **Navio:** Depo kokunde genel bir `LICENSE` dosyasi bulunmadigi incelemede gorulmustur. Navio'ya ait kaynak kod, marka ve ozgun gorsellerin hak sahipligi ilgili hak sahiplerinde kalir; bu bildirim tek basina kodu acik kaynak yapmaz veya yeniden dagitim izni vermez. Hak sahibi/yazar ve uygulanacak lisans, dagitim oncesinde proje sorumlularinca acikca belirtilmelidir.
- **Harita verisi:** OpenStreetMap verileri icin OpenStreetMap katkida bulunanlarina atif yapilmasi gerekir ve veri Open Database License (ODbL) kosullarina tabidir. Uygun yerde `© OpenStreetMap contributors` atfi ve [OpenStreetMap telif/atif sayfasi](https://www.openstreetmap.org/copyright) sunulmalidir. Harita stili/karo saglayicisinin ek kosullari da gecerlidir; [OpenFreeMap](https://openfreemap.org/) kosullarini da kontrol edin.
- **MapLibre:** Depoda bulunan `maplibre-patch/LICENSE.md`, BSD 2-Clause lisans metnini icerir. Dagitilan MapLibre bilesenleri ve yamalar icin ilgili telif bildirimleri ve lisans kosullari korunmalidir.
- **Photon, Nominatim, Overpass ve OSRM:** Uygulama bu servisleri kullanir; kaynak kodu lisanslari, veri lisanslari ve barindirma/servis kosullari birbirinden farklidir. OpenStreetMap turevi verilerde OSM atif ve ODbL kosullari ayrica goz onunde bulundurulmalidir. Genel sunucularin kullanim kurallarini ve sinirlamalarini kontrol edin.
- **BRouter:** Kurulu BRouter uygulamasina yapilan IPC entegrasyonu, BRouter kodu ve harita/veri lisanslarindan ayri bir kullanimdir. [BRouter projesinin](https://github.com/abrensch/brouter) guncel lisans ve atif kosullarini dagitimdan once inceleyin.
- **Geoapify ve Esri ArcGIS:** API/sonuc kullanimi ilgili saglayicinin guncel ticari, atif ve kullanim kosullarina tabidir. Geoapify icin [kullanim kosullari](https://www.geoapify.com/terms-and-conditions/), Nominatim icin [kullanim politikasi](https://operations.osmfoundation.org/policies/nominatim/) ve Esri icin [hukuki kosullar](https://www.esri.com/en-us/legal/terms/full-master-agreement) incelenmelidir.
- **Supabase ve Google:** Hesap, OAuth ve konum hizmetleri ilgili saglayicilarin guncel kosullarina tabidir: [Supabase gizlilik bildirimi](https://supabase.com/privacy) ve [Google gizlilik politikasi](https://policies.google.com/privacy).
- **Diger bagimliliklar:** AndroidX, Kotlin, OkHttp, Retrofit, Media3, Coil ve Google Play Hizmetleri gibi bagimliliklarin lisanslari kendi dagitim paketleri ve kosullariyla belirlenir. Bu belge tam bir bagimlilik lisans envanteri degildir; ticari dagitim oncesinde tum dogrudan ve gecisli bagimliliklar icin lisans/NOTICE envanteri olusturulmalidir.

Servis URL'leri, lisanslar, veri kaynaklari ve kosullar degisebilir. Yayina cikmadan once aktif derleme yapilandirmasini, harita uzerindeki zorunlu atiflari, saglayici kosullarini ve hesap/veri silme iletisim kanalini yeniden dogrulayin.