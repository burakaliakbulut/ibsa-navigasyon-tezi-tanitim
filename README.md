# Neuroevolution ile Otonom Labirent Navigasyonu

**Lisans bitirme tezi** · GPU üzerinde 30.000 ajan · Sinir ağı + genetik algoritma · Gradyan yok

<p align="center">
  <img src="assets/demo.gif" width="480" alt="Eğitilmiş ajan, daha önce görmediği bir labirentte sensör ışınlarıyla duvarlardan kaçınarak hedefe ilerliyor">
</p>

> *English summary:* Thirty thousand small neural-network controllers are simulated in parallel on a single GPU and evolved, without backpropagation or reinforcement learning, purely by a genetic algorithm, to drive a noisy, delayed unicycle robot through randomly generated mazes. Combined with a map that the robot builds from its own range sensors, the evolved driver reached the goal in **99.0%** of 7×7, **97.9%** of 11×11 and **96.9%** of 15×15 never-seen test mazes (one-time final test, 2,000 episodes per size), although it was trained only on 7×7 mazes. In a second experiment with unknown, per-maze corridor widths, the driver estimated the wall lattice from its own sensors and reached the goal in **93.2%** of 7×7 and **68.0%** of 100×100 test mazes; a hand-coded driver on the same map did better at every size, but needed about twice as many steps. Re-selecting the drivers on 50×50 mazes, without retraining, raised the 100×100 result to **76.9%** on a fresh test set.

---

## Proje ne yapıyor?

Her ajan, 9 mesafe sensörü (LIDAR benzeri ışın) olan, yalnızca ileri gidebilen ve
direksiyonla dönen küçük bir robottur. Robotu, girdisi sensörler ve hedef bilgisi
olan küçük bir ileri beslemeli sinir ağı (FNN) sürer. Ağlar **hiç gradyan
hesaplanmadan** eğitilir:

1. 30.000 ajan aynı rastgele labirentlerde, tek bir GPU'da aynı anda simüle edilir.
2. Her ajan hedefe ne kadar ilerlediğine, ulaşıp ulaşmadığına ve ne kadar
   verimli/güvenli sürdüğüne göre puanlanır.
3. İyi ajanlar seçilir, ağırlıkları çaprazlanır ve mutasyona uğratılır; yeni nesil
   yeni labirentlerde tekrar test edilir.

300 nesil sonunda ajanlar, daha önce hiç görmedikleri labirentlerde hedefe
gitmeyi öğrenir.

## Ana sonuç: haritayı bilmeden labirentte gezinme

Robot labirentin haritasını baştan bilmez. Gezerken sensör ışınlarıyla gördüğü
duvarları kendi haritasına işler. Görmediği geçitleri açık sayan bir **flood fill**
planlayıcısı bu harita üzerinde sıradaki ara hedefi seçer. Evrimle eğitilmiş sürücü
de robotu o ara hedefe götürür. Sürücü yalnızca 7×7 labirentlerde eğitildi. 11×11 ve
15×15 labirentleri ilk kez testte gördü.

Değerlendirme, seçimde hiç kullanılmamış bir test setinde **tek sefer** yapıldı.
Her boyutta 500 labirent, her labirentte 4 bağımsız gürültü örneği var. Bu, her
satırda boyut başına 2.000 bölüm demek.

| Nihai test, hedefe ulaşma | 7×7 | 11×11 | 15×15 |
|---|---:|---:|---:|
| **Keşfedilen harita + evrimleşmiş sürücü** | **%99,0** | **%97,9** | **%96,9** |
| Keşfedilen harita + elle yazılmış sürücü | %99,7 | %99,2 | %99,6 |
| Tam harita yön bilgisi + evrimleşmiş sürücü (harita olmadan) | %83,5 | %81,7 | %76,6 |
| Yalnız hedef yönü + evrimleşmiş sürücü | %0,1 | %0,0 | %0,0 |

<p align="center">
  <img src="assets/rq9_nihai_test.png" width="760" alt="Nihai testte labirent boyutuna göre başarı ve çarpma oranları: keşfedilen harita ile çalışan sürücüler her boyutta yüzde 97-100 arasında, tam harita yön bilgisi yüzde 77-84, yalnız hedef yönü yüzde 0">
</p>

Robotun kendi konumunu ve yönünü bildiği varsayılmıştır. Elle yazılmış sürücü
daha güvenli ama daha yavaştır. 15×15'te başarılı bölümlerde evrimleşmiş sürücü
ortalama 533 adım, elle yazılmış sürücü 1.071 adım kullandı (doğrulama setinde).

## Ayrık ızgara dünyasında çok tohumlu deneyler

Aynı fikir, hızlı ve ayrık bir ızgara dünyasında 10 bağımsız eğitim koşusuyla
istatistiksel olarak sınandı. Evrimleşmiş ajan 7×7'de %98,0, eğitimde görmediği
15×15'te %91,4 başarıya ulaştı. Aynı sensörleri kullanan klasik bir keşif kuralının
(Trémaux) ise %1,8–4,6 puan gerisinde kaldı. Bu olumsuz sonuç da ön kayıtlı
hipoteze göre raporlanır.

## Bilinmeyen koridor genişliği ve 100×100'e kadar labirentler

İkinci deneyde koridor genişliği her labirentte 0,7–1,4 m arasında değişir ve robot
bunu bilmez. Labirentin ne kadar büyük olduğunu da bilmez. Bildiği tek şey duvarların
düzgün bir kare kafes üzerinde durmasıdır. Kafesin aralığını kendi gürültülü sensör
ölçümlerinden tahmin eder, keşfettiği harita üzerinde flood fill ile ara hedef seçer.
Sürücü yalnızca 7×7 labirentlerde eğitildi. Büyük labirentleri ilk kez testte gördü.

Test, seçimde hiç kullanılmamış bir labirent setinde **tek sefer** yapıldı. Labirent
sayısı 7×7'de 500, 15×15 ve 20×20'de 300, 50×50'de 200, 100×100'de 100. Her
labirentte 2 gürültü örneği var. Evrimleşmiş sürücülü satırlar 5 bağımsız eğitim
tohumunun ortalamasıdır.

| Nihai test, hedefe ulaşma | 7×7 | 15×15 | 20×20 | 50×50 | 100×100 |
|---|---:|---:|---:|---:|---:|
| **Kafes tahmini + evrimleşmiş sürücü** | **%93,2** | **%88,6** | **%86,0** | **%77,8** | **%68,0** |
| Gerçek kafes bilgisi + evrimleşmiş sürücü | %93,3 | %88,9 | %86,6 | %79,2 | %64,6 |
| Kafes tahmini + elle yazılmış sürücü | %99,1 | %98,2 | %98,5 | %98,5 | %95,5 |
| Doluluk haritası (kafes bilgisi yok) + evrimleşmiş sürücü | %86,2 | %77,8 | %68,4 | %54,9 | %36,1 |
| Bu dünyada eğitilmemiş önceki sürücü | %62,8 | %45,2 | %42,7 | %28,9 | %17,7 |
| TangentBug (haritasız klasik yöntem) | %44,6 | %28,7 | %21,2 | %7,5 | %2,5 |

<p align="center">
  <img src="assets/rq10_nihai_test.png" width="760" alt="Nihai testte labirent boyutuna göre başarı: kafes tahminli evrimleşmiş sürücü 7×7'de yüzde 93'ten 100×100'de yüzde 68'e iniyor, elle yazılmış sürücü her boyutta yüzde 95'in üstünde, doluluk haritası ve klasik yöntemler büyük labirentlerde daha hızlı düşüyor">
</p>

Ön kayıtlı hipotezlerin dördü de desteklendi. Kafesi ölçümlerden tahmin etmenin
bedeli yok denecek kadar küçük. Gerçek kafes bilgisiyle fark 7×7'de 0,1 puan.
Sıfırdan eğitilen sürücülerle 7×7'de anlamlı bir fark görülmedi. Elle yazılmış sürücü ise her
boyutta evrimleşmiş sürücüden daha başarılı oldu ve aradaki fark labirent
büyüdükçe açıldı. Bu olumsuz sonuç da raporlanır. Evrimleşmiş sürücünün üstünlüğü
hızda: iki sürücünün de başardığı bölümlerde hedefe yaklaşık yarı sayıda adımda vardı.

### Takip testi: sürücüyü büyük labirentte seçmek

Her eğitim koşusu çok sayıda aday sürücü üretir. İlk testte adaylar 7×7 labirentlerde
seçilmişti. Bu kez aynı adaylar **yeniden eğitilmeden** 50×50 labirentlerde seçildi ve
yepyeni bir labirent setinde bir kez test edildi.

| Takip testi, hedefe ulaşma | 7×7 | 20×20 | 50×50 | 100×100 |
|---|---:|---:|---:|---:|
| **50×50'de seçilen sürücüler** | **%93,6** | **%90,5** | **%84,2** | **%76,9** |
| 7×7'de seçilen sürücüler | %92,7 | %87,4 | %77,4 | %67,4 |
| Elle yazılmış sürücü | %98,8 | %98,2 | %97,5 | %95,0 |

<p align="center">
  <img src="assets/rq10_takip_testi.png" width="700" alt="Takip testinde labirent boyutuna göre başarı: 50×50'de seçilen sürücüler 100×100'de yüzde 76,9, 7×7'de seçilenler yüzde 67,4, elle yazılmış sürücü yüzde 95">
</p>

Yalnız seçim yerini değiştirmek 100×100 başarısını 9,5 puan artırdı (%95 güven
aralığı 3,4–16,2), hız ise aynı kaldı. Önceden konan hedefe yine de ulaşılamadı:
100×100 başarısının güven aralığı 71,4–82,2 oldu, alt sınırın en az 75 olması
hedeflenmişti.

## GPU mu, algoritma mı?

İkisi farklı işe yarar: GPU **süreyi** kısaltır, algoritma **davranışı** belirler.
Aynı kod ve aynı ağlar iki donanımda çalıştırılarak ölçüldü (RTX 4060 Laptop ve
Core i7-13700H, sabit genişlikli eğitim ayarı).

| Bir simülasyon adımı | GPU | CPU (14 iş parçacığı) | Hızlanma |
|---|---:|---:|---:|
| 1.000 ajan | 5,4 ms | 5,3 ms | 1,0 kat |
| 10.000 ajan | 5,5 ms | 21,7 ms | 3,9 kat |
| **30.000 ajan** | **7,8 ms** | **59,6 ms** | **7,7 kat** |

- **Donanım sonucu değiştirmedi.** Gürültü kapalıyken 1.500 ağ 20 labirentte iki
  donanımda da çalıştırıldı. 30.000 bölümün hiçbirinde varış sonucu farklı çıkmadı.
- **Algoritma değiştirdi.** Aynı GPU ve aynı 30.000 ajanla v3'ten v4'e geçiş, en iyi
  ajanın başarısını %55,5'ten %76,2'ye çıkardı (aşağıdaki tablo, tek eğitim tohumu).
- **Ölçülmeyen kısım.** Ajan sayısını artırmanın başarıya tek başına etkisi ayrıca
  sınanmadı.

## Erken sürümler

Her eğitim koşusunun en iyi ajanı, eğitimde **hiç kullanılmamış 100 sabit labirentte**
test edildi. Tüm koşular aynı test setini kullanır. Bu sürümlerde robot hedefe
giden yolun yönünü doğrudan alıyordu.

| Sürüm | Ne değişti? | Başarı (gürültülü ortam) |
|---|---|---|
| v1 | Temel FNN (12 girdi), 10.000 ajan | %42.5 |
| v2 | + ölçülen hız ve son 3 komut girdisi (19 girdi), 10.000 ajan | %40.3 |
| v3 | 30.000 ajan, + ileri bakış noktası (21 girdi) | %55.5 |
| v3-GRU | + bölüm içi hafıza (GRU, 16 birim) | %69.0 |
| **v4** | **Kademeli değerlendirme + çıkmaz sokak kuralı** | **%76.2** |

"Gürültülü ortam": %5 sensör gürültüsü, sensör kayıpları, direksiyon ve hız
hataları ile 1–3 adım kontrol gecikmesi. DR açıkken her ajan 4 bağımsız gürültü
örneğiyle test edildi. Her satır tek ajan ve tek eğitim tohumudur.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/egitim_egrisi_dark.svg">
  <img src="assets/egitim_egrisi_light.svg" alt="Eğitim boyunca popülasyon başarısı: v4 yaklaşık %73'e, v3 FNN ve v3 GRU yaklaşık %58-59'a yerleşiyor" width="760">
</picture>

Kademeli değerlendirme (v4), popülasyonun yalnızca en iyi %15'ini 3 ek labirentte
daha test eder. Böylece kolay bir labirente denk gelen "şanslı" ajanlar seçilimde
öne geçemez. Ek maliyeti yaklaşık 1.7 kat hesaplamadır.

<p align="center">
  <img src="assets/elitler8_tohum1.png" width="420" alt="Son neslin en iyi 8 ajanı aynı labirentte; 5'i hedefe ulaşıyor, 3'ü yol üzerinde duvara çarpıyor">
  <img src="assets/tek_ajan_tohum9.png" width="420" alt="En iyi ajanın başka bir görülmemiş labirentte hedefe ulaşan yolu">
</p>
<p align="center"><sub>
Solda: son neslin en iyi 8 ajanı aynı labirentte (5/8 ulaştı; kırmızı halkalar çarpma noktaları).
Sağda: en iyi ajan başka bir görülmemiş labirentte. Arka plandaki renk, hedefe olan yol mesafesidir.
</sub></p>

## Teknik öne çıkanlar

- **Tamamen GPU'da, tek süreçte simülasyon.** 30.000 ajanın fiziği, 9'ar sensör
  ışını, çarpışma testi ve sinir ağı çıkarımı, ajan başına hiç döngü olmadan toplu
  tensör işlemleriyle yapılır. 30.000 farklı ağ tek bir batched matris çarpımıyla
  çalışır. Dizüstü bir RTX 4060'ta saniyede ~4 milyon ajan-adımı işlenir.
- **Jeodezik mesafe alanı.** Hedefe uzaklık kuş uçuşu değil, labirentteki yol
  boyunca ölçülür. Duvara fazla yaklaşan yollar engellenir; böylece ödül ajanı
  köşeleri sıyırmaya teşvik etmez.
- **Gerçekçi gürültü (domain randomization).** Sensör gürültüsü, sensör kaybı,
  direksiyon kayması, hız hatası ve kontrol gecikmesi eğitimde rastgele uygulanır.
  Amaç, simülasyonda öğrenilen davranışın gerçek bir robota aktarılabilmesidir.
- **Tensörleştirilmiş genetik algoritma.** Elitizm, turnuva seçimi, nöron bazlı
  çaprazlama (bir nöronun tüm bağlantıları birlikte aktarılır), Gauss mutasyonu ve
  çeşitlilik için rastgele göçmenler kullanılır.
- **Ödül mühendisliği.** İlerleme, hedefe ulaşma ve verimlilik ödüllendirilir;
  çarpma, sıkışma, kendi etrafında dönme ve duvara aşırı yaklaşma cezalandırılır.
  Geri vitesi olmayan robotun çıkmaz sokaktan dönebilmesi için ayrı bir kural vardır.
- **Keşfedilen harita üzerinde planlama.** Robot duvarları sensörleriyle görerek
  kendi haritasını kurar. Flood fill planlayıcısı bu harita üzerinde ara hedef seçer,
  evrimleşmiş ağ da robotu oraya sürer.
- **Adil değerlendirme.** Geliştirme, doğrulama ve test için ayrı labirent setleri
  kullanılır. Hipotezler ve test protokolü sonuçlardan önce yazılır. Test seti
  yalnızca bir kez çalıştırılır.

## Kullanılan teknolojiler

Python · PyTorch (CUDA) · NumPy · pygame (görselleştirme)

## Kaynak kod

Kaynak kod, tez süreci tamamlanana kadar **private** bir depoda tutulmaktadır.
Akademik veya profesyonel amaçlı erişim için GitHub üzerinden iletişime
geçebilirsiniz.

---

<sub>Görseller, eğitilmiş ajanların eğitimde kullanılmamış labirentlerdeki gerçek çalıştırmalarıdır (gürültülü ortam). Başarılı örnekler seçilmiştir; genel başarı oranı yukarıdaki tablodadır.</sub>
