<p align="center">
  <picture>
    <source media="(max-width: 650px)" srcset="assets/mesh-z-tr-phone.svg">
    <img src="assets/mesh-z-tr.svg" width="100%" alt="Mesh-Z: şirketiniz için hesap veren bir yapay zekâ ekibi. Her ajanın bir adı, her sonucun bir kanıtı var.">
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <b>Türkçe</b> &nbsp;·&nbsp;
  <a href="#bir-iş-nasıl-kapanır">Bir iş nasıl kapanır</a> &nbsp;·&nbsp;
  <a href="#kovan-z-mi-mesh-z-mi">Kovan-Z mi, Mesh-Z mi?</a> &nbsp;·&nbsp;
  <a href="mailto:kacarumit.phd@gmail.com?subject=Mesh-Z">Bize yazın</a>
</p>

# Yaptığı işin hesabını veren şirket yapay zekâsı

Mesh-Z, Claude Code ve Codex gibi yapay zekâ ajanlarını şirketinizde tek bir ekip olarak çalıştırır. Her ajanın bir adı ve bir görevi vardır. İnsanlar ne istediklerini söyler, ajanlar işi yapar, başka ajanlar da iş bitmiş sayılmadan önce onu denetler.

Şirket yapay zekâsını iki şirkette kurduk.

> Bu sayfa Mesh-Z'yi anlatır. Ürün ticaridir ve kodu kapalıdır, bu yüzden kodu burada bulamazsınız.

## Sorun ne

Bir yapay zekâ ajanını başlatmak bir dakika sürer. On ajan olunca sorular başlar. Bu işle kim uğraşıyor? Kim hiçbir şey göstermeden "bitti" dedi? O dosyayı kim değiştirdi, kim kontrol etti?

Bir şirketin bu soruların her birine cevabı olmalı. Mesh-Z bu cevabı vermek için yapıldı.

## Bir iş nasıl kapanır

<p>
<picture>
  <source media="(max-width: 650px)" srcset="assets/loop-tr-phone.svg">
  <img src="assets/loop-tr.svg" width="100%" alt="İnsan ister, ajan çalışır, kanıt sunar, öteki ajan denetler. İlkinde iş geri döner. İkincisinde kanıt tutar ve iş kapanır.">
</picture>
</p>

Ajan kendi işini kapatamaz. Kanıtını teslim eder, başka bir ajan kontrol eder. Kanıt tutmazsa iş geri döner.

## Ne kazanırsınız

- **Adı belli ajanlar.** Her ajanın kendi adı ve kendi görevi var. Kimin çalıştığı, kimin beklediği tek panoda görünür.
- **İmzalı mesajlar.** Ajanlar birbirlerine yazdıklarını imzalar. Tanınmayan göndericinin mesajı reddedilir.
- **"Bitti"den önce kanıt.** Her iş bütün hikâyesini saklar: kim aldı, ne teslim edildi, kim kontrol etti.
- **Kararı insan verir.** Dosya silme, bir insan onaylayana kadar bekler.
- **Cebinizde.** iPhone ve Android uygulaması yalnız şirketinizin kendi bilgisayarına bağlanır. Henüz herkese açık uygulama mağazalarında değil.

<p align="center">
  <img src="assets/team-tr.png" width="48%" alt="Katalogdan bir sayfa: örnek olarak bir satış raporu. Görev, işlem, kanıt, denetim, karar, kapanış.">
  <img src="assets/phone-tr.png" width="48%" alt="Katalogdan bir sayfa: telefonda temsili bir sohbet. Bir çizim gönderilir, ajan malzeme listesiyle yanıtlar.">
</p>
<p align="center"><sub>Katalogdan iki sayfa. Rapor ve sohbet örnektir.</sub></p>

**Ürün kataloğu**, sekiz sayfa: [Türkçe (PDF)](catalogue/Kovan-Z-Mesh-Z-TR.pdf) · [English (PDF)](catalogue/Hive-Z-Mesh-Z-EN.pdf)

## Nasıl kurulur

Mesh-Z her şirkete ayrı, talep üzerine kurulur. Buradan indirilecek bir şey yoktur.

1. **Konuşuruz.** Sürekli tekrarlanan bir işinizi ve o işte kararı kimin verdiğini söylersiniz.
2. **Verileriniz için bir kural.** Ajanların okuduğu bilgi Anthropic'e ya da OpenAI'a gider. Neyle çalışabileceklerini ve onlara neyin hiç verilmeyeceğini birlikte yazarız.
3. **Sizin bir bilgisayarınızda.** Mesh-Z, Ubuntu 24.04 ya da macOS'a kurulur. Claude Code, Codex ya da ikisi orada şirketinizin kendi hesaplarıyla çalışır.
4. **Telefonlar.** Her telefon bir QR koduyla eşleştirilir. Bir telefonun neler yapabileceğine yöneticiniz karar verir.
5. **İlk iş.** Bugünkü yönteminizin yanında yürür; böylece ikisini karşılaştırırsınız.

**Sizden gerekenler:** açık kalan bir bilgisayar, Claude Code, Codex ya da ikisi için hesaplar ve karar verecek bir kişi.

## Nerede çalışır

- **Kendi bilgisayarlarınızda.** Mesh-Z, Ubuntu 24.04 ve macOS'ta çalışır.
- **Claude Code ve Codex ile.** İkisi de bulut hizmetidir: ajanların okuduğu ve yazdığı bilgi, kendi koşulları ve ücretleriyle Anthropic'e ya da OpenAI'a gider.
- **Telefonda.** Uygulama bilgisayarınıza şifreli bağlantıyla (TLS 1.3) ulaşır. Uygulama için sunucu işletmiyoruz, mesajlarınızı görmüyoruz. [Gizlilik politikası](https://umitkacar.github.io/mesh-z/gizlilik)

## Kovan-Z mi, Mesh-Z mi?

| | [Kovan-Z](https://github.com/umitkacar/kovan-z/blob/main/README.tr.md) | Mesh-Z |
|---|---|---|
| **Kimin için** | bir kişi | bir şirket |
| **Asıl soru** | hangi ajan beni bekliyor? | bunu kim yaptı, kim kontrol etti? |
| **Kod** | herkese açık, Apache 2.0 | kapalı, ticari |
| **Telefon** | iPhone, Android yolda | iPhone ve Android |
| **Nasıl alınır** | kendiniz kurarsınız, ücretsiz | bizimle konuşun |

## Bizimle konuşun

Şirketinizin ne yaptığını ve bir ajana ilk hangi işi vereceğinizi yazın.

<p align="center">
  <a href="mailto:kacarumit.phd@gmail.com?subject=Mesh-Z"><img src="assets/button-us-tr.svg" height="46" alt="Bize yazın"></a>
</p>

<p align="center"><sub>Mesh-Z'yi <a href="https://github.com/umitkacar">Ümit Kaçar</a> geliştiriyor. © 2026, bütün hakları saklıdır. <a href="LICENSE">Bu sayfanın koşulları</a></sub></p>
