<p align="center"><img src="resimler/logo.png" alt="AirRivals" width="320"></p>

<p align="center">Flysis oyuncuları için boss saati takibi ve wiki programı.</p>

<p align="center"><a href="https://github.com/ercansezdi/airrivals-update-repo/releases/latest/download/AirRivals.exe"><b>AirRivals'ı indir (Windows, 64 bit)</b></a></p>

![Boss takibi ekranı: bosslar, son kesilme saatleri ve kalan süreler](resimler/takip.png)

## Ne yapar?

- **Boss takibi:** Bossun son kesilme saatini tutar, ne zaman doğabileceğini hesaplar ve geri sayar. Saatler ortaktır: birinin girdiği kaydı herkes görür.
- **Bildirim:** Boss doğmadan 5 dakika önce ve doğabileceği anda haber verir.
- **Küçük pencere:** Seçtiğin bossların süresini oyunun üstünde gösterir.
- **Wiki:** Bosslar, ekler ve istatistikler program içinde açılır.

## Kurulum

1. Yukarıdaki bağlantıdan `AirRivals.exe` dosyasını indir ve Masaüstü gibi bir klasöre koy. Ayrıca kurulum yoktur.
2. Dosyayı aç. Program imzalı olmadığı için Windows "bilinmeyen yayıncı" uyarısı gösterebilir. Dosyayı bu sayfadan indirdiysen **Ek bilgi > Yine de çalıştır** ile açabilirsin.
3. Görünen adını yaz, sonra oyunu seç. Şimdilik yalnızca Flysis açık.

İlk açılışta wiki verisi iner, bu biraz sürebilir.

![Giriş ekranı: görünen ad sorulur](resimler/giris.png)

## Boss saati nasıl girilir?

| Düğme | Ne yapar? |
|---|---|
| **Kesildi** | Boss şimdi kesildi diye kaydeder |
| **Saat gir** | Daha önce kesilen bossun saatini kaydeder |
| **Geri al** | O bossun son kaydını bir adım geri alır |
| **Sessiz** | O boss için bildirim göstermez |
| **Üstte** | Bossu küçük pencerede gösterir |

- **"Kaldı"** bossun en erken doğabileceği ana kalan süredir. **"Doğmuş olabilir"** doğuş aralığına girildiğini gösterir.
- Saatler tahminidir. Harita nüfusu ve sunucunun yeniden açılması doğuşu değiştirebilir.
- Kayıtlar ortak olduğu için yalnızca emin olduğun saatleri gir.

## Oyunun üstünde küçük pencere

**Üstte tut** düğmesine bas. Hangi bossların görüneceğini listedeki **Üstte** kutularından seçersin; **Tümü** hepsini, **Büyüt** ana pencereyi getirir. Saat girmek veya geri almak için satıra sağ tıkla.

![Küçük pencere: dört bossun kalan süresi](resimler/kucuk.png)

Tam ekran oyunun üstünde görünmeyebilir. Oyunu pencere modunda çalıştır.

## Bosslar ve ekler

**Bosslar** sekmesinde bossun yerini, doğuş süresini, ödüllerini ve özelliklerini bulursun. **Ekler** sekmesinde silah ve zırh eklerini özelliğe göre süzebilirsin.

![Bosslar sekmesi](resimler/bosslar.png)

![Ekler sekmesi](resimler/ekler.png)

## Güncelleme

Yeni sürüm çıkınca programın üstünde **Güncelle** düğmesi görünür. Basınca program yeni sürümü indirir ve yeniden açılır. Ayarların kalır.

## Sık sorulanlar

**Pencereyi kapattım ama program hâlâ açık.**
Bildirim verebilmek için saatin yanında çalışmaya devam eder. Kapatmak için oradaki simgeye sağ tıklayıp **Çıkış**'ı seç.

**Kalan süreyi saniye olarak görebilir miyim?**
Evet, **Ayarlar > Zaman gösterimi** bölümünden seç.

**"Güncellenemedi: klasöre yazılamıyor" diyor.**
`AirRivals.exe` dosyasını Masaüstü'ne taşıyıp yeniden dene.

**Her şeyi baştan ayarlamak istiyorum.**
**Ayarlar > Ayarları sıfırla** adını ve seçimlerini siler. Ortak boss saatlerine dokunmaz.

## Hangi bilgiler tutulur?

- Boss saati kaydettiğinde görünen adın, saat ve IP adresin sunucuya yazılır. Adını ve saati herkes görür, IP adresini yalnızca yönetici görür.
- Kimin hangi IP'den kayıt yaptığı kötüye kullanımı önlemek için 30 gün saklanır. Uygunsuz ad kullanan veya yanlış kayıt giren kişinin erişimi kapatılabilir; engellenen IP adresi engel kalkana kadar tutulur.
- Ayarların ve wiki verisi yalnızca kendi bilgisayarında durur.

---

Boss, ek ve istatistik bilgilerinin kaynağı: [Flysis Wiki](https://wiki.flysis.com.tr/) ve [Flysis istatistikleri](https://flysis.com.tr/istatistikler).
