# Neuroevolution ile Otonom Labirent Navigasyonu

**Lisans bitirme tezi** · GPU üzerinde 30.000 ajan · Sinir ağı + genetik algoritma · Gradyan yok

<p align="center">
  <img src="assets/demo.gif" width="480" alt="Eğitilmiş ajan, daha önce görmediği bir labirentte sensör ışınlarıyla duvarlardan kaçınarak hedefe ilerliyor">
</p>

> *English summary:* Thirty thousand small neural-network controllers are simulated in parallel on a single GPU and evolved, without backpropagation or reinforcement learning, purely by a genetic algorithm, to drive a noisy, delayed unicycle robot through randomly generated mazes. The best evolved controller reaches the goal in **76%** of 100 never-seen mazes under sensor noise, actuator noise and control delay.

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

## Sonuçlar

Her eğitim koşusunun en iyi ajanı, eğitimde **hiç kullanılmamış 100 sabit labirentte**
test edildi. Tüm koşular aynı test setini kullanır.

| Sürüm | Ne değişti? | Başarı (gürültülü ortam) |
|---|---|---|
| v1 | Temel FNN (12 girdi), 10.000 ajan | %42.5 |
| v2 | + ölçülen hız ve son 3 komut girdisi (19 girdi), 10.000 ajan | %40.3 |
| v3 | 30.000 ajan, + ileri bakış noktası (21 girdi) | %55.5 |
| v3-GRU | + bölüm içi hafıza (GRU, 16 birim) | %69.0 |
| **v4** | **Kademeli değerlendirme + çıkmaz sokak kuralı** | **%76.2** |

"Gürültülü ortam": %5 sensör gürültüsü, sensör kayıpları, direksiyon ve hız
hataları ile 1–3 adım kontrol gecikmesi. DR açıkken her ajan 4 bağımsız gürültü
örneğiyle test edildi. Her satır tek ajan ve tek eğitim tohumudur. Çok tohumlu
tekrar deneyleri sürmektedir.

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
- **Adil değerlendirme.** Koşular, eğitimde görülmemiş ve hepsi için aynı olan sabit
  bir labirent setinde karşılaştırılır.

## Kullanılan teknolojiler

Python · PyTorch (CUDA) · NumPy · pygame (görselleştirme)

## Kaynak kod

Kaynak kod, tez süreci tamamlanana kadar **private** bir depoda tutulmaktadır.
Akademik veya profesyonel amaçlı erişim için GitHub üzerinden iletişime
geçebilirsiniz.

---

<sub>Görseller, eğitilmiş ajanların eğitimde kullanılmamış labirentlerdeki gerçek çalıştırmalarıdır (gürültülü ortam). Başarılı örnekler seçilmiştir; genel başarı oranı yukarıdaki tablodadır.</sub>
