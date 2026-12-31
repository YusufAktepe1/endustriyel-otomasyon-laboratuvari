<h1 align="center">Endüstriyel Otomasyon Laboratuvarı</h1>

<p align="center"><b>Elektrik ve pano işini sıfırdan, elde aletle ve gerçek iş yaparak öğreten 3D simülatör</b></p>

<p align="center">
  <img src="gorsel/tanitim.webp" width="100%" alt="Simülatördeki PLC'li pano, kablolama, kasa ve ölçüm sahnelerinden kısa tanıtım">
</p>

<p align="center"><a href="https://github.com/YusufAktepe1/endustriyel-otomasyon-laboratuvari/raw/main/video/tanitim.mp4"><b>⬇ Videoyu yüksek çözünürlükte indir</b></a> (MP4, 4 MB)</p>

> Bu depo tanıtım amaçlıdır, kaynak kodu içermez. Proje geliştirme ve deneme aşamasındadır.
> Görseller ve video, simülatörün kendi modelleri ve kendi kurduğu sahnelerden Blender'da çekildi; ekran kaydı değildir.

**İçindekiler:** [Neden yaptım?](#neden-yaptım) · [Nasıl çalışıyor?](#nasıl-çalışıyor) · [Bugün neler var?](#bugün-neler-var) · [Arıza bulma](#arıza-bulma) · [Yol haritası](#yol-haritası) · [Teknik yapı](#teknik-yapı)

---

## Neden yaptım?

Elektrik panolarına, donanıma ve otomasyona büyük bir merakım var. Bir panonun kapağı açıldığında her cihazın ne işe yaradığını, her kablonun neden oradan geçtiğini ve bir arızanın nasıl bulunduğunu öğrenmek istiyorum.

Bu işleri gerçek sahada deneyerek öğrenme imkânım olmadı. Ben de beklemek yerine kendi atölyemi yapmak istedim: aleti elime alabileceğim, pano kurup ölçüm yapabileceğim, hata yapınca sonucunu görebileceğim bir simülatör.

Merak ettikçe proje de büyüdü. Bir sigortanın içinde ne olduğu sorusuyla PLC'li bir panonun arızasını aramak artık aynı atölyede. Simülatörün sahanın yerini tutmadığını biliyorum; amacım sahaya hazırlıklı ve doğru soruları sorarak çıkmak.

Bu bir oyun değil. Puan ve seviye yok; **yanlışın sonucu fizikten çıkıyor.** Sigorta atıyor, gevşek uç kayıyor, klemens ısınıyor.

## Nasıl çalışıyor?

<img src="gorsel/atolye.jpg" width="100%" alt="Atölye: çalışma tezgâhı, alet panosu ve malzeme rafı">

1. **Aleti eline al.** Duvarda ve raflarda 70'ten fazla alet var: tornavidadan yalıtım test cihazına kadar.
2. **İşi yap.** Kes, soy, yüksükle, sık, ölç. Rehber sıradaki adımı ve nedenini anlatır.
3. **Sonucu gör.** Devre gerçekten hesaplanır; yanlış bağlantı yanlış sonuç verir.
4. **Arızasını bul.** Gizli arıza verilir, ölçerek yeri bulunur.
5. **Serbest çalış.** Raftan istediğin malzemeyi al, kendi devreni kur.

## Bugün neler var?

### PLC'li pano

24 V besleme, motor koruma şalteri, güvenlik rölesi, PLC, frekans sürücüsü ve motor; acil stop zinciriyle birlikte.

<img src="gorsel/plc_pano.jpg" width="100%" alt="PLC, güvenlik rölesi, frekans sürücüsü, kumanda butonları ve motordan oluşan kablolu pano">

| Kumanda sırası | Cihaz sırası |
|---|---|
| <img src="gorsel/kumanda.jpg" alt="Acil stop, seçici anahtar, stop, start, reset ve sinyal lambası"> | <img src="gorsel/plc_cihaz.jpg" alt="Motor koruma şalteri, güvenlik rölesi, PLC ve frekans sürücüsü"> |

### Pano yapımı ve kablolama

Boş kasadan başlanır: delme, rakor, ray ve kanal kesme, topraklama; ardından yüksük, klemens ve etiketle kablolama.

| Montaj plakası | Kasa |
|---|---|
| <img src="gorsel/plaka.jpg" alt="Kablolanmış montaj plakası, klemensler ve toprak barası"> | <img src="gorsel/kasa.jpg" alt="Plakası takılmış pano kasası ve rakorlar"> |

### Test ve ölçüm

Süreklilik, yalıtım direnci, topraklama, çevrim empedansı, RCD testi, faz sırası ve pens ampermetre; sonunda test raporu.

| Yalıtım direnci testi | Motor akımını ölçme |
|---|---|
| <img src="gorsel/yalitim_testi.jpg" alt="Yalıtım test cihazı ile pano ölçümü"> | <img src="gorsel/pens.jpg" alt="Pens ampermetre ile motor akımı ölçümü"> |

<img src="gorsel/olcu_aletleri.jpg" width="100%" alt="Topraklama ölçer, çevrim ve RCD test cihazı, mikroohmmetre">

### Bütün konular

| Konu | İçerik |
|---|---|
| **Temel elektrik** | 24 V devre kurma, multimetre, şebeke ölçümleri, güvenli çalışma |
| **Alet ve malzeme** | El ve ölçü aletleri; yük, ısı, akım ve pas altında denenen 50 malzeme |
| **Hesap ve şema** | Kablo kesiti, sigorta seçimi, gerilim düşümü, şema okuma ve çizme |
| **Kumanda** | Mühürleme, kilitleme, ileri-geri, yıldız-üçgen |
| **Pano yapımı** | Yerleşim, delme, ray ve kanal kesme, kablolama, etiketleme |
| **PLC ve sürücü** | Giriş/çıkışlar, frekans sürücüsü, STO, acil stop, güvenlik rölesi |
| **Sinyal ve ağ** | 4-20 mA döngüsü, akım trafosu, yumuşak yol verici, ağ kablosu yapımı |
| **Test ve teslim** | Yalıtım direnci, çevrim empedansı, RCD testi, test raporu |
| **Pano tasarımı** | Kısa devre, seçicilik, ısı hesabı, kompanzasyon, malzeme listesi |

## Arıza bulma

Simülatörde **70'ten fazla gizli arıza** var. Sebebi söylenmez; ölçerek bulunur ve kanıtlanır. En zor basamakta belgesiz, etiketleri eksik, yıllanmış bir pano verilir.

<img src="gorsel/eski_pano.jpg" width="100%" alt="Arıza aranan eski ve tozlu kontaktör panosu">

## Yol haritası

**Şimdi:** elektrik ve pano laboratuvarının parça çeşitleri ve dersleri genişletiliyor.

**Sırada 19 laboratuvar var:**

| | | |
|---|---|---|
| Teknik resim | Sensörler ve enstrümantasyon | PLC ve endüstriyel otomasyon |
| Pnömatik ve hidrolik | Motorlar ve sürücüler | Makine güvenliği |
| HMI/SCADA | Endüstriyel haberleşme | Endüstriyel siber güvenlik |
| Elektrik projesi | Kontrol sistemleri | Proses otomasyonu |
| Elektronik | Güç elektroniği | Mikrodenetleyici ve gömülü sistemler |
| Robotik | Görüntü işleme | Kestirimci bakım |
| Devreye alma | | |

## Teknik yapı

- **Simülatör:** JavaScript ve Three.js; tarayıcıda çalışır
- **Modeller:** Blender'da gerçek ölçülerle hazırlandı; marka adı (TEZGAR) kurgusaldır
- **Hesap:** devre, ısınma, kısa devre ve güç kalitesi modülleri
- **Doğrulama:** 645 otomatik test; teknik değerler üretici belgeleri ve standartlardan kontrol ediliyor

Projeyi **yapay zekâ (Claude) desteğiyle** geliştiriyorum. Kod ve modeller bu destekle yazılıyor; neyin, hangi sırayla ve hangi ölçüde yapılacağına ben karar veriyor, simülatörü deneyip düzeltmeleri yönlendiriyorum.
