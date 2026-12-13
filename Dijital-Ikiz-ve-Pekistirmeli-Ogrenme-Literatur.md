# Dijital İkiz (Digital Twin) ve Pekiştirmeli Öğrenme (Reinforcement Learning): Elsevier ve Springer Literatür Taraması

Bu dosya, **Elsevier** ve **Springer Nature** tarafından yayımlanmış, dijital ikiz (DT) ile pekiştirmeli öğrenmeyi (RL / derin pekiştirmeli öğrenme, DRL) birlikte ele alan hakemli dergi makalelerini derler. Her makale için künye, DOI, erişim durumu, çalışılan problem, kullanılan yöntem ve önemli bulgular verilmiştir.

> **Hazırlanma tarihi:** 13 Aralık 2026
> 
> **Kapsam:** 2021–2026 arası, 23 makale özetli + 3 makale yalnızca künye ile (toplam 26)

---

## 1. Yöntem ve doğrulama

Listedeki hiçbir makale bellekten yazılmamıştır. Her kayıt aşağıdaki adımlarla doğrulanmıştır:

1. **Arama:** Crossref veritabanında başlığında hem "digital twin" hem "reinforcement learning" geçen dergi makaleleri, yayıncı filtresiyle (Elsevier = Crossref üye no. 78, Springer Nature = üye no. 297) tarandı; web aramalarıyla desteklendi.
2. **Künye doğrulama:** Başlık, yazarlar, dergi, yıl, cilt, sayfa ve yayıncı bilgisi her DOI için doğrudan Crossref kaydından (`api.crossref.org/works/<DOI>`) alındı.
3. **Geri çekilme kontrolü:** Crossref'te "RETRACTED" olarak işaretlenen makaleler (ör. Wireless Personal Communications, 2021, DOI 10.1007/s11277-021-09072-0) listeye **alınmadı**.
4. **Bulgular:** "Önemli bulgular" bölümleri yalnızca makalenin yayımlanmış özetine (abstract) dayanır. Özetler Crossref, OpenAlex, Semantic Scholar, yayıncı sayfası (link.springer.com) veya yazarların kurumsal arşivlerinden alındı. Özetinde olmayan rakam veya iddia eklenmedi.
5. Özeti güvenilir bir kaynaktan doğrulanamayan 3 makale **Bölüm 5**'te yalnızca künye bilgisiyle verilmiştir.

Atıf sayıları (Crossref "is-referenced-by-count") 13.12.2026 tarihlidir ve zamanla değişir.

---

## 2. Özet tablo

| # | Yıl | Makale (kısa) | Dergi | Yayıncı | Uygulama alanı | RL yöntemi | Atıf |
|---|-----|---------------|-------|---------|----------------|------------|------|
| E1 | 2021 | DT ile DRL ajanı eğitimi – akıllı üretim | Journal of Manufacturing Systems | Elsevier | Üretim hücresi kontrolü | Deep Q-Learning | 334 |
| E2 | 2021 | Robot kolu dijital ikizi | Computers & Graphics | Elsevier | Robotik | RL (Unity) | 183 |
| E3 | 2022 | Robotik inşaatta adaptif görev atama | Advanced Engineering Informatics | Elsevier | İnşaat robotiği | PPO | 129 |
| E4 | 2024 | AGV sevk ve rotalama entegrasyonu | Journal of Manufacturing Systems | Elsevier | Üretim lojistiği | DRL + DDPG | 87 |
| E5 | 2023 | Hane talep yanıtı enerji yönetimi | Solar Energy | Elsevier | Enerji / akıllı ev | RL + bulanık çıkarım | 61 |
| E6 | 2024 | Elektrikli araç enerji yönetimi | Energy | Elsevier | Elektrikli araç | Q-learning | 51 |
| E7 | 2024 | Reinforcement Twinning | Journal of Computational Science | Elsevier | Mühendislik sistemleri kontrolü | Model tabanlı + model-free RL | 47 |
| E8 | 2024 | Akıllı enerji sistemlerinde optimal yönetim | Smart Energy | Elsevier | Bölgesel ısıtma-soğutma | Actor-critic DRL | 46 |
| E9 | 2023 | Güvenilir öneri modeli (karar destek) | Computers in Industry | Elsevier | Üretim karar desteği | RL + benzerlik ölçüleri | 43 |
| E10 | 2023 | Sim-to-real otonom sürüş | IFAC-PapersOnLine | Elsevier | Otonom araç | RL + transfer öğrenme | 30 |
| E11 | 2022 | Gerçek zamanlı çizelgeleme ("twins learning") | IFAC-PapersOnLine | Elsevier | Akıllı üretim | RL (MDP) | 27 |
| E12 | 2026 | Robot kolu manipülasyonu – kapsamlı derleme | Robotics and Computer-Integrated Manufacturing | Elsevier | Robotik (derleme) | DQN, PPO vb. | 6 |
| S1 | 2023 | Demiryolu bakım verimliliği | Scientific Reports | Springer Nature | Demiryolu bakımı | A2C | 116 |
| S2 | 2023 | İnsan-makine iş birlikli atölyede esnek çizelgeleme | Flexible Services and Manufacturing Journal | Springer | Üretim çizelgeleme | Hiyerarşik RL | 39 |
| S3 | 2024 | Güç şebekesi DT görevlerinin bulutta çizelgelenmesi | Journal of Cloud Computing | Springer | Bulut bilişim / enerji | DRL (GD-DRL) | 28 |
| S4 | 2024 | Nükleer santralde robotik otomasyon | Int. J. Precision Eng. & Manuf.-Green Tech. | Springer | Nükleer / mobil manipülatör | PPO | 28 |
| S5 | 2025 | Otonom deniz araçlarında DT senkronizasyonu | Scientific Reports | Springer Nature | Denizcilik | DRL + NMPC | 26 |
| S6 | 2023 | DT tabanlı adaptif çizelgeleme | Science China Technological Sciences | Springer | Atölye çizelgeleme | PPO türevi (E2APPO) | 23 |
| S7 | 2024 | Askılı atölyede akıllı çizelgeleme | Flexible Services and Manufacturing Journal | Springer | Esnek atölye çizelgeleme | GNN + PPO | 16 |
| S8 | 2025 | Robot kolunda gerçek zamanlı kontrol | Journal of Intelligent Manufacturing | Springer | Robotik üretim | Soft Actor-Critic | 14 |
| S9 | 2024 | UAV haberleşmesinde toplam hız maksimizasyonu | EURASIP J. Wireless Comm. & Networking | Springer | Kablosuz haberleşme | DDPG | 14 |
| S10 | 2024 | Digital Model Playground (DMPG) | Discover Internet of Things | Springer | Üretim çizelgeleme | RL | 13 |
| S11 | 2024 | Esnek montaj sistemlerinin optimizasyonu | Journal of Intelligent Manufacturing | Springer | Esnek montaj | RL + genetik algoritma | 11 |

---

## 3. Literatür sentezi

### 3.1 Dijital ikiz RL'ye ne katıyor?
Taranan çalışmalarda dijital ikizin RL için üç temel rolü öne çıkıyor:

- **Güvenli ve ucuz eğitim ortamı.** RL ajanı deneme-yanılma ile öğrenir; bunu gerçek bir fabrikada, araçta ya da nükleer santralde yapmak pahalı ve tehlikelidir. Ajan dijital ikizde eğitilip doğrulandıktan sonra fiziksel sisteme aktarılıyor (E1, E2, E8, E10, S4, S5).
- **Simülasyon-gerçeklik farkını (sim-to-real gap) kapatma.** Dijital ikiz, gerçek sistemden gelen verilerle sürekli güncellendiği için klasik simülatörlere göre gerçeğe daha yakın bir ortam sunuyor. E10'da sanal ve gerçek veriler aşamalı olarak birleştirilmiş, S5'te ise DRL ile ikizin modeli fiziksel gemiyle senkron tutulmuş.
- **Gerçek zamanlı karar verme.** Eğitilmiş bir ajan, her karar anında optimizasyonu baştan çözmeye gerek kalmadan hızlı karar üretebiliyor (E8, S3, S6, S7).

### 3.2 Uygulama alanlarının dağılımı
- **Üretim çizelgeleme ve lojistik** en yoğun alan: E1, E4, E11, S2, S6, S7, S10, S11.
- **Robotik** (manipülasyon, sim-to-real, inşaat robotları): E2, E3, E12, S4, S8.
- **Enerji sistemleri** (akıllı ev, bölgesel enerji, elektrikli araç, şebeke): E5, E6, E8, S3.
- **Ulaşım ve altyapı** (otonom araç, demiryolu, deniz aracı): E10, S1, S5.
- **Haberleşme ve karar destek**: S9, E9.

### 3.3 Kullanılan RL algoritmaları
- **Politika gradyanı / actor-critic yöntemleri baskın:** PPO (E3, S4, S7, S6'da geliştirilmiş PPO), A2C (S1), SAC (S8), DDPG (E4, S9) ve actor-critic (E8).
- **Değer tabanlı yöntemler:** Deep Q-Learning / Q-learning (E1, E6).
- **Hibrit yaklaşımlar:** RL + genetik algoritma (S11), RL + bulanık çıkarım (E5), DRL + model öngörülü kontrol (S5), model tabanlı optimal kontrol + model-free RL (E7), grafik sinir ağı + DRL (S7), hiyerarşik RL (S2).

### 3.4 Raporlanan nicel bulgulardan örnekler
| Çalışma | Bulgu (makale özetine göre) |
|---------|------------------------------|
| S1 – Demiryolu bakımı | Bakım faaliyetlerinde %21, oluşan kusurlarda %68 azalma |
| E6 – Elektrikli araç | Enerji verimliliğinde %7,08 artış, batarya bozulmasında %25,28 azalma |
| E3 – Robotik inşaat | Kural tabanlı modele göre inşaat süresinde %36 kısalma (3 dinamik test ortamında) |
| E8 – Akıllı enerji sistemi | Kural tabanlı stratejiye göre yıllık maliyette en az %5 düşüş |
| S4 – Nükleer santral robotu | Dijital ikizde %92,0 görev başarı oranı |

### 3.5 Açık sorunlar ve araştırma boşlukları
- **Gerçek sistemde doğrulama sınırlı.** Çalışmaların önemli kısmı sonuçlarını yalnızca dijital ikiz veya simülasyon içinde raporluyor. E6, literatürün çoğunun saf simülasyonda kaldığını açıkça vurguluyor. S11 de tam ölçekli endüstriyel uygulamaya geçiş için ek çalışma gerektiğini belirtiyor.
- **İkiz-gerçek senkronizasyonu.** İkizin fiziksel sistemle güncel kalması başlı başına bir problem (S5, S8, E7).
- **Veri ve hesaplama yükü.** Büyük ölçekli ikizlerin ürettiği veri, bulut tabanlı ve DRL destekli görev çizelgelemeyi gerektirebiliyor (S3).
- **Güven ve açıklanabilirlik.** Karar destek sistemlerinde RL önerilerinin güvenilirliği ayrı bir araştırma konusu (E9).

---

## 4. Makale kartları

### Elsevier

#### E1. A digital twin to train deep reinforcement learning agent for smart manufacturing plants: Environment, interfaces and intelligence
- **Yazarlar:** Kaishu Xia, Christopher Sacco, Max Kirkpatrick, Clint Saidy, Lam Nguyen, Anil Kircaliali, Ramy Harik
- **Dergi:** Journal of Manufacturing Systems, 58, 210–230 (2021) — Elsevier
- **DOI:** [10.1016/j.jmsy.2020.06.012](https://doi.org/10.1016/j.jmsy.2020.06.012) · Erişim: abonelik
- **Problem:** Akıllı üretim hücrelerinin otomatik ve adaptif kontrolü.
- **Yöntem:** Üretim hücresinin dijital ikizi; CAD/PLM ve otomasyon kontrol platformları arasında arayüz ağı; Deep Q-Learning ile eğitilen ve "Digital Engine" adı verilen kontrol yaklaşımı.
- **Önemli bulgular:** Akıllı ajanın endüstriyel platforma eklenmesi, sistem seviyesindeki dijital ikizin kullanım alanını genişletiyor. Kontrol algoritmaları fiziksel sisteme aktarılmadan önce ikizde eğitilip doğrulanabiliyor.

#### E2. A robot arm digital twin utilising reinforcement learning
- **Yazarlar:** Marius Matulis, Carlo Harvey
- **Dergi:** Computers & Graphics, 95, 106–114 (2021) — Elsevier
- **DOI:** [10.1016/j.cag.2021.01.011](https://doi.org/10.1016/j.cag.2021.01.011) · Erişim: yazar kabul sürümü açık ([MMU e-space](https://e-space.mmu.ac.uk/638591), CC BY-NC-ND) · **PDF repoda (yazar kabul sürümü):** `CAG_RL_accepted_version (1).pdf`
- **Problem:** Yapay zekâ destekli robot kolunun güvenli biçimde eğitilmesi.
- **Yöntem:** Unity oyun motorunda sanal robot kolu ile fiziksel robot kolu birbirine bağlanmış. Ajan RL ile sanal ortamda eğitilmiş ve öğrenilen davranış fiziksel ikize aktarılmış.
- **Önemli bulgular:** Sanal ortamda öğrenilen davranışın fiziksel robota nasıl aktarılacağına dair bir vaka çalışması ve yaklaşım sunuyor. İkizin iki yarısı arasındaki bağlantıları gösteriyor.

#### E3. Digital twin-driven deep reinforcement learning for adaptive task allocation in robotic construction
- **Yazarlar:** Dongmin Lee, SangHyun Lee, Neda Masoud, M.S. Krishnan, Victor C. Li
- **Dergi:** Advanced Engineering Informatics, 53, 101710 (2022) — Elsevier
- **DOI:** [10.1016/j.aei.2022.101710](https://doi.org/10.1016/j.aei.2022.101710) · Erişim: abonelik
- **Problem:** Dinamik inşaat sahasında robotlara adaptif görev atanması.
- **Yöntem:** Fiziksel varlıklardan gelen sensör verisini birleştiren dijital ikiz, çeşitli saha koşullarını simüle ediyor. Bu ortamda PPO ile bir DRL ajanı eğitiliyor.
- **Önemli bulgular:** DRL modeli, üç dinamik test ortamında kural tabanlı modele göre inşaat süresini **%36** kısaltmış.

#### E4. Automated guided vehicle dispatching and routing integration via digital twin with deep reinforcement learning
- **Yazarlar:** Lixiang Zhang, Chen Yang, Yan Yan, Ze Cai, Yaoguang Hu
- **Dergi:** Journal of Manufacturing Systems, 72, 492–503 (2024) — Elsevier
- **DOI:** [10.1016/j.jmsy.2023.12.008](https://doi.org/10.1016/j.jmsy.2023.12.008) · Erişim: abonelik
- **Problem:** Uzay-zaman ve kinematik kısıtlar altında AGV sevkinin ve rotalamanın birlikte optimizasyonu.
- **Yöntem:** Atölye dijital ikizi simülasyon ortamı olarak kullanılıyor. Sevk ve rotalama, DRL tabanlı bir çerçevede yatay ve dikey düzeyde entegre ediliyor. Sıkışma ve kilitlenmeyi önlemek için DDPG ile eğitilmiş bir çarpışma önleme ajanı var.
- **Önemli bulgular:** Yazarlar, yöntemin üretim süreçlerinde karar verme ve optimizasyon için dijital ikiz ile RL'yi kullanma konusunda önemli bir potansiyel sunduğunu belirtiyor.

#### E5. An effective energy management Layout-Based reinforcement learning for household demand response in digital twin simulation
- **Yazarlar:** Huafeng Liu, Qine Liu, Chaoping Rao, Fei Wang, Fahad Alsokhiry, Alexey V. Shvetsov, Mohamed A. Mohamed
- **Dergi:** Solar Energy, 258, 95–105 (2023) — Elsevier
- **DOI:** [10.1016/j.solener.2023.04.051](https://doi.org/10.1016/j.solener.2023.04.051) · Erişim: abonelik
- **Problem:** Hanelerde talep yanıtı (demand response) için cihaz planlaması.
- **Yöntem:** RL ve bulanık çıkarımı birleştiren bir enerji yönetim düzeni. Simülasyonlar akıllı cihazlar, fiyat sinyalleri, güneş paneli, batarya, elektrikli araç ve şebekeyi içeren bir dijital ikiz ortamında yapılmış.
- **Önemli bulgular:** Önerilen planlama, tüketici memnuniyetini gözeterek enerji kullanımını dengeliyor ve enerji maliyetini düşürüyor.

#### E6. Deep reinforcement learning-based energy management system enhancement using digital twin for electric vehicles
- **Yazarlar:** Yiming Ye, Bin Xu, Hanchen Wang, Jiangfeng Zhang, Benjamin Lawler, Beshah Ayalew
- **Dergi:** Energy, 312, 133384 (2024) — Elsevier
- **DOI:** [10.1016/j.energy.2024.133384](https://doi.org/10.1016/j.energy.2024.133384) · Erişim: abonelik
- **Problem:** Batarya + ultrakapasitörlü elektrikli araçlarda enerji yönetimi. Literatürün çoğu saf simülasyonda kalıyor, donanımda uygulama sınırlı.
- **Yöntem:** Dijital ikizle güçlendirilmiş Q-learning tabanlı enerji yönetim sistemi.
- **Önemli bulgular:** Enerji verimliliği **%7,08** arttı, batarya bozulması **%25,28** azaldı.

#### E7. Reinforcement Twinning: From digital twins to model-based reinforcement learning
- **Yazarlar:** Lorenzo Schena, Pedro A. Marques, Romain Poletti, Samuel Ahizi, Jan Van den Berghe, Miguel A. Mendez
- **Dergi:** Journal of Computational Science, 82, 102421 (2024) — Elsevier
- **DOI:** [10.1016/j.jocs.2024.102421](https://doi.org/10.1016/j.jocs.2024.102421) · Erişim: açık sürüm var ([arXiv:2311.03628](https://arxiv.org/abs/2311.03628))
- **Problem:** Bir mühendislik sisteminin dijital ikizini ve kontrol ajanını aynı anda eğitmek.
- **Yöntem:** İkiz, adjoint tabanlı veri asimilasyonu ve sistem tanımlama ile eğitiliyor. Kontrol ajanı iki ayrı yoldan gelişiyor: model tabanlı optimal kontrol ve model-free RL. İkiz bu iki yolun karşılaştırıldığı bir "oyun alanı" işlevi görüyor; en iyi politika gerçek sisteme uygulanıyor. Çerçevenin adı Reinforcement Twinning (RT).
- **Önemli bulgular:** Adjoint tabanlı ikiz eğitiminin örnek verimliliği (sample efficiency) yüksek. Yöntem üç farklı mühendislik sisteminde test edilmiş (bunlardan biri kriyojenik depolama tankları).

#### E8. Optimal energy management in smart energy systems: A deep reinforcement learning approach and a digital twin case-study
- **Yazarlar:** Dhekra Bousnina, Gilles Guerassimoff
- **Dergi:** Smart Energy, 16, 100163 (2024) — Elsevier
- **DOI:** [10.1016/j.segy.2024.100163](https://doi.org/10.1016/j.segy.2024.100163) · Erişim: **açık erişim** (CC BY-NC-ND) · **PDF repoda:** `1-s2.0-S2666955224000339-main.pdf`
- **Problem:** Isıtma, soğutma, elektrik depolama ve bölgesel ısıtma-soğutma sistemlerinin birlikte yönetimi.
- **Yöntem:** Fransız demonstrasyon projesi Meridia Smart Energy için geliştirilmiş Modelica tabanlı dijital ikizde actor-critic DRL ajanı eğitilmiş ve kural tabanlı yaklaşımla karşılaştırılmış.
- **Önemli bulgular:** Yıllık maliyette **en az %5** düşüş sağlanmış. Eğitilmiş ajan, her kararda yeniden hesaplama gerektiren klasik optimizasyona göre neredeyse gerçek zamanlı karar verebiliyor.

#### E9. Reinforcement learning based trustworthy recommendation model for digital twin-driven decision-support in manufacturing systems
- **Yazarlar:** Flávia Pires, Paulo Leitão, António Paulo Moreira, Bilal Ahmad
- **Dergi:** Computers in Industry, 148, 103884 (2023) — Elsevier
- **DOI:** [10.1016/j.compind.2023.103884](https://doi.org/10.1016/j.compind.2023.103884) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `1-s2.0-S0166361523000349-main.pdf`
- **Problem:** Dijital ikizle "what-if" analizinde her senaryoyu tek tek simüle etmek zaman ve hesaplama açısından pahalı.
- **Yöntem:** Güven ve benzerlik ölçülerini RL ile birleştiren bir öneri modeli, dijital ikiz tabanlı karar destek sistemine entegre edilmiş.
- **Önemli bulgular:** Batarya paketi montaj hattı vaka çalışmasında, kullanıcı puanı tahmininde mevcut öneri yöntemlerinden daha doğru sonuç vermiş. İyileşme özellikle soğuk başlangıç (cold-start) ve veri seyrekliği durumlarında belirgin.

#### E10. Reinforcement Learning from Simulation to Real World Autonomous Driving using Digital Twin
- **Yazarlar:** Kevin L. Voogd, Jean Pierre Allamaa, Javier Alonso-Mora, Tong Duy Son
- **Dergi:** IFAC-PapersOnLine, 56, 1510–1515 (2023) — Elsevier
- **DOI:** [10.1016/j.ifacol.2023.10.1846](https://doi.org/10.1016/j.ifacol.2023.10.1846) · Erişim: **açık erişim** (CC BY-NC-ND) · **PDF repoda:** `1-s2.0-S2405896323022553-main (2).pdf`
- **Problem:** Simülasyonda eğitilen RL kontrolcüsünün gerçek araçta performans kaybı yaşaması (sim2real).
- **Yöntem:** Dijital ikiz destekli transfer öğrenme. Model → donanım → araç döngüde testi → test pisti aşamalarıyla ilerleniyor; domain randomization ve domain adaptation ile sanal ve gerçek veri kademeli olarak birleştiriliyor.
- **Önemli bulgular:** Elektrikli otonom araçta yol takibi için geliştirilen RL direksiyon kontrolcüsü, gerçek araçta ilk denemeden itibaren tatmin edici ve güvenli performans göstermiş.

#### E11. Reinforcement learning and digital twin-based real-time scheduling method in intelligent manufacturing systems
- **Yazarlar:** Lixiang Zhang, Yan Yan, Yaoguang Hu, Weibo Ren
- **Dergi:** IFAC-PapersOnLine, 55 (2022) — Elsevier (10th IFAC MIM 2022 konferansı)
- **DOI:** [10.1016/j.ifacol.2022.09.413](https://doi.org/10.1016/j.ifacol.2022.09.413) · Erişim: abonelik
- **Problem:** Akıllı üretim sistemlerinde birden çok hedefi aynı anda karşılayan gerçek zamanlı çizelgeleme.
- **Yöntem:** "Twins learning" adlı yaklaşımda çizelgeleme problemi Markov karar süreci olarak modellenmiş ve RL algoritmaları ile daha iyi çizelgeleme politikaları öğrenilmiş.
- **Önemli bulgular:** Vaka çalışmasında yöntemin adaptasyon ve öğrenme kapasitesinin yüksek olduğu gösterilmiş.

#### E12. Digital twin-empowered robotic arm manipulation with reinforcement learning: A comprehensive survey
- **Yazarlar:** Yichen Wang, Shuai Zheng, Ze Yang, Yingnan Zhu, Sen Zhang, Jiewu Leng, Jun Hong
- **Dergi:** Robotics and Computer-Integrated Manufacturing, 98, 103151 (2026) — Elsevier
- **DOI:** [10.1016/j.rcim.2025.103151](https://doi.org/10.1016/j.rcim.2025.103151) · Erişim: abonelik
- **Tür:** Derleme (survey). Konuya giriş için başlangıç kaynağı olarak önerilir.
- **İçerik:** Dijital ikizin, robot kolu algoritmalarını yalnızca simülasyonda test etmeye göre sağladığı avantajları tartışıyor. Robot kolu yol planlama algoritmalarının gelişimini, özellikle Deep Q-learning ve PPO gibi RL yöntemleri üzerinden inceliyor.

### Springer Nature

#### S1. Railway infrastructure maintenance efficiency improvement using deep reinforcement learning integrated with digital twin based on track geometry and component defects
- **Yazarlar:** Jessada Sresakoolchai, Sakdirat Kaewunruen
- **Dergi:** Scientific Reports, 13, 2439 (2023) — Springer Nature
- **DOI:** [10.1038/s41598-023-29526-8](https://doi.org/10.1038/s41598-023-29526-8) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s41598-023-29526-8.pdf`
- **Problem:** Demiryolu bakımının düzeltici ve önleyici yaklaşımlardan kestirimci (predictive) bakıma taşınması.
- **Yöntem:** A2C (Advantage Actor-Critic) ve dijital ikiz. Model, 30 km hat üzerinde dört yıllık gerçek saha verisiyle geliştirilmiş: hat geometrisi parametreleri, bileşen kusurları ve bakım faaliyetleri. Ödül, bakım maliyeti ve oluşan kusurlara göre hesaplanıyor. Modelde yedi bağımsız eylem var.
- **Önemli bulgular:** Bakım faaliyetleri **%21**, oluşan kusurlar **%68** azaldı. Yazarlara göre A2C, DQN gibi geleneksel tekniklerden daha hızlı ve daha iyi sonuç veriyor.

#### S2. A digital twin-driven flexible scheduling method in a human–machine collaborative workshop based on hierarchical reinforcement learning
- **Yazarlar:** Rong Zhang, Jianhao Lv, Jinsong Bao, Yu Zheng
- **Dergi:** Flexible Services and Manufacturing Journal, 35, 1116–1138 (2023) — Springer
- **DOI:** [10.1007/s10696-023-09498-7](https://doi.org/10.1007/s10696-023-09498-7) · Erişim: **açık sürüm** ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10189229/))
- **Problem:** COVID-19 sonrası tıbbi ekipman talebindeki ani değişimlere esnek biçimde uyum sağlayabilen insan-makine iş birlikli üretim hatları.
- **Yöntem:** Paralel üretim hatlarından oluşan bir "dijital ikiz topluluğu" modeli. Toplam üretim verimliliği ve yük dengesi hedefiyle, insan ve robot katılım oranlarını optimize eden hiyerarşik RL tabanlı süreç optimizasyonu.
- **Önemli bulgular:** Solunum cihazı montajı örneğinde önerilen strateji, dinamik talebe ve hat değişikliklerine daha güçlü uyum sağlamış.

#### S3. Real-time scheduling of power grid digital twin tasks in cloud via deep reinforcement learning
- **Yazarlar:** Daokun Qi, Xiaojuan Xi, Yake Tang, Yuesong Zheng, Zhengwei Guo
- **Dergi:** Journal of Cloud Computing, 13, 121 (2024) — Springer (SpringerOpen)
- **DOI:** [10.1186/s13677-024-00683-z](https://doi.org/10.1186/s13677-024-00683-z) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s13677-024-00683-z.pdf`
- **Problem:** Büyüyen güç şebekesi ve dijital ikiz sisteminin ürettiği büyük veriyi işleyecek hesaplama görevlerinin buluta dağıtılması.
- **Yöntem:** GD-DRL: görevleri farklı hesaplama düğümlerine gerçek zamanlı atayan, işlem süresi ve maliyeti optimize eden DRL ajanı.
- **Önemli bulgular:** DQN dahil mevcut gerçek zamanlı çizelgeleme yöntemlerine göre yanıt süresi ve maliyet düşük, başarı oranı yüksek.

#### S4. Digital Twin and Deep Reinforcement Learning-Driven Robotic Automation System for Confined Workspaces: A Nozzle Dam Replacement Case Study in Nuclear Power Plants
- **Yazarlar:** Su-Young Park, Cheonghwa Lee, Suhwan Jeong, Junghyuk Lee, Dohyeon Kim, Youhyun Jang, Woojin Seol, Hyungjung Kim, Sung-Hoon Ahn
- **Dergi:** International Journal of Precision Engineering and Manufacturing-Green Technology, 11, 939–962 (2024) — Springer
- **DOI:** [10.1007/s40684-023-00593-6](https://doi.org/10.1007/s40684-023-00593-6) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s40684-023-00593-6.pdf`
- **Problem:** Nükleer santrallerde dar ve tehlikeli alanlarda yapılan nozzle dam değişimi görevinin robotla otomasyonu.
- **Yöntem:** Test düzeneğinin yüksek doğruluklu dijital ikizi; derin poz tahmini ve ICP algoritmasını birleştiren görsel algı; ters erişilebilirlik haritası ve ağırlık merkezi ara nokta stratejisiyle PPO; otonom mobil manipülatör.
- **Önemli bulgular:** Dijital ikizde **%92,0** başarı oranı. Gerçek test düzeneğinde poz tahmini, navigasyon, kavrama ve çarpışmasız hareket başarıyla gerçekleştirilmiş.

#### S5. Digital twin syncing for autonomous surface vessels using reinforcement learning and nonlinear model predictive control
- **Yazarlar:** Henrik Stokland Berg, Daniel Menges, Trym Tengesdal, Adil Rasheed
- **Dergi:** Scientific Reports, 15, 9344 (2025) — Springer Nature
- **DOI:** [10.1038/s41598-025-93635-9](https://doi.org/10.1038/s41598-025-93635-9) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s41598-025-93635-9.pdf`
- **Problem:** Otonom deniz araçlarının kontrolünde model belirsizlikleri ve değişen parametreler. Dijital ikizin fiziksel gemiyle senkron kalması gerekiyor.
- **Yöntem:** DRL, doğrusal olmayan model öngörülü kontrolün (NMPC) parametrelerini ayarlıyor ve bilinmeyen model parametrelerini gerçek zamanlı tanımlıyor.
- **Önemli bulgular:** Kapsamlı simülasyonlar, yaklaşımın güvenliği, verimliliği ve güvenilirliği artırdığını gösteriyor. Ajanlar riskli ortamlara girmeden ikiz içinde eğitilebiliyor.

#### S6. Digital twin-enabled adaptive scheduling strategy based on deep reinforcement learning
- **Yazarlar:** XueMei Gan, Ying Zuo, AnSi Zhang, ShaoBo Li, Fei Tao
- **Dergi:** Science China Technological Sciences, 66, 1937–1951 (2023) — Springer
- **DOI:** [10.1007/s11431-022-2413-5](https://doi.org/10.1007/s11431-022-2413-5) · Erişim: abonelik
- **Problem:** Geleneksel çizelgeleme yöntemleri katı olduğundan, kendini düzenleme ve kendi kendine öğrenme yeteneği gerektiren akıllı üretimde yetersiz kalıyor.
- **Yöntem:** Dijital ikizin sanal-fiziksel eşleştirmesiyle kendini düzenleme; PPO'nun geliştirilmiş bir sürümü olan E2APPO (açık keşif ve asenkron güncelleme) ile kendi kendine öğrenme.
- **Önemli bulgular:** Bilinen çizelgeleme kuralları, genetik algoritmalar ve diğer RL tabanlı yöntemlerle yapılan karşılaştırmalarda önerilen stratejinin etkin ve üstün olduğu gösterilmiş.

#### S7. Smart scheduling of hanging workshop via digital twin and deep reinforcement learning
- **Yazarlar:** Jianguo Pan, Ruirui Zhong, Bingtao Hu, Yixiong Feng, Zhifeng Zhang, Jianrong Tan
- **Dergi:** Flexible Services and Manufacturing Journal, 37, 157–178 (2025, çevrimiçi 2024) — Springer
- **DOI:** [10.1007/s10696-024-09543-z](https://doi.org/10.1007/s10696-024-09543-z) · Erişim: abonelik
- **Problem:** Askılı (hanging) atölyelerde esnek iş-atölye (flexible job-shop) çizelgelemesinin dinamik yapısı.
- **Yöntem:** Gerçek zamanlı izleme, durum izleme ve akıllı çizelgelemeyi birleştiren dijital ikiz yönetim çerçevesi. Belirsizlikler MDP ile modelleniyor; operasyonlar ve makineler grafik gömme ağı ile temsil ediliyor; ajan PPO ile eğitiliyor.
- **Önemli bulgular:** Deneyler, çerçevenin iş-atölye çizelgeleme performansını iyileştirdiğini gösteriyor.

#### S8. Digital twin-enabled real-time control for robot arm-based manufacturing via reinforcement learning
- **Yazarlar:** Matsive Ali, Sandesh Giri, Qin Yang, Sen Liu
- **Dergi:** Journal of Intelligent Manufacturing, 37, 4345–4361 (2025) — Springer
- **DOI:** [10.1007/s10845-025-02728-9](https://doi.org/10.1007/s10845-025-02728-9) · Erişim: abonelik (ön baskı: [arXiv:2501.18016](https://arxiv.org/abs/2501.18016))
- **Problem:** Robotik üretimde gerçek zamanlı adaptif kontrol.
- **Yöntem:** Soft Actor-Critic (SAC); Unity tabanlı dijital ikiz ROS2 üzerinden fiziksel ViperX 300 S robot koluna bağlı. Hiyerarşik ödül yapısı ve görevler arası transfer öğrenme kullanılıyor.
- **Önemli bulgular:** Statik hedefe ulaşma ve hareketli hedef takibi senaryolarında politika hızla yakınsamış. İkiz ile fiziksel robot arasında yaklaşık 20 ms eklem seviyesinde senkronizasyon sağlanmış.

#### S9. Digital twin based DDPG reinforcement learning for sum-rate maximization of AI-UAV communications
- **Yazarlar:** Jeongyoon Lee, Taeje Park, Wonjin Sung
- **Dergi:** EURASIP Journal on Wireless Communications and Networking, 2024, 57 (2024) — Springer (SpringerOpen)
- **DOI:** [10.1186/s13638-024-02386-0](https://doi.org/10.1186/s13638-024-02386-0) · Erişim: **açık erişim**
- **Problem:** Hava baz istasyonu olarak kullanılan İHA'ların hareketliliği nedeniyle kanalın sürekli değişmesi.
- **Yöntem:** Bina ve arazi bilgisini içeren ışın izleme (ray-tracing) kanal modelleriyle hedef bölgenin dijital ikizi. İHA konumu DDPG ile optimize ediliyor.
- **Önemli bulgular:** Algoritmanın yörünge öğrenme yeteneği gösterilmiş. Yer baz istasyonlarına göre gölge alanı azalmış ve performans artmış.

#### S10. Reinforcement learning and digital twin-driven optimization of production scheduling with the digital model playground
- **Yazarlar:** Arne Seipolt, Ralf Buschermöhle, Vladislav Haag, Wilhelm Hasselbring, Maximilian Höfinghoff, Marcel Schumacher, Henrik Wilbers
- **Dergi:** Discover Internet of Things, 4, 34 (2024) — Springer
- **DOI:** [10.1007/s43926-024-00087-0](https://doi.org/10.1007/s43926-024-00087-0) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s43926-024-00087-0.pdf`
- **Problem:** Dijital ikizleri RL ile optimize etmek için RL ile entegre edilebilen bir simülasyon ortamına ihtiyaç var.
- **Yöntem:** Açık kaynaklı Digital Model Playground (DMPG): ayrık olay simülasyonu ile RL'yi birleştiren çerçeve.
- **Önemli bulgular:** DMPG, simülasyon hızında ticari ayrık olay simülasyonu yazılımlarıyla karşılaştırılabilir düzeyde. Yüksek performanslı kümeye dağıtılabiliyor ve Unreal ile 2D/3D görselleştirme destekliyor.

#### S11. Optimizing operations of flexible assembly systems: demonstration of a digital twin concept with optimized planning and control, sensors and visualization
- **Yazarlar:** Thomas Sobottka, Christoph Halbwidl, Alexander Gaal, Matthias Nausch, Benedikt Fuchs, Philipp Hold, Leonhard Czarnetzki
- **Dergi:** Journal of Intelligent Manufacturing, 36, 5375–5395 (2024) — Springer
- **DOI:** [10.1007/s10845-024-02537-6](https://doi.org/10.1007/s10845-024-02537-6) · Erişim: **açık erişim** (CC BY) · **PDF repoda:** `s10845-024-02537-6.pdf`
- **Problem:** Esnek üretim ve montaj sistemlerinin karmaşıklığı nedeniyle optimal planlanıp kontrol edilmesinin zorluğu.
- **Yöntem:** Dört modüllü dijital ikiz: (1) RL ve genetik algoritma ile modül yapılandırması ve iş rotalaması optimizasyonu, (2) fiziksel ve sanal sistem senkronizasyonu, (3) sensör modülü, (4) atölye personeli için görselleştirme. Öğrenme fabrikasında gösterim.
- **Önemli bulgular:** Bileşenlerin dijital ikiz içinde başarıyla birlikte çalıştığı gösterilmiş. Tam ölçekli endüstriyel uygulamaya geçiş için gereken teknoloji olgunluğu ve gelecek çalışmalar tartışılmış.

---

## 5. Ek okuma (künye doğrulandı, özet doğrulanamadı)

Aşağıdaki makalelerin künyesi Crossref'ten doğrulandı. Ancak özetlerine güvenilir açık bir kaynaktan erişilemediği için bulgu yazılmadı. İncelemek isteyenler DOI bağlantısından okuyabilir.

| Makale | Dergi | DOI | Atıf |
|--------|-------|-----|------|
| Liu Y., Xu H., Liu D., Wang L. — *A digital twin-based sim-to-real transfer for deep reinforcement learning-enabled industrial robot grasping* | Robotics and Computer-Integrated Manufacturing, 78, 102365 (2022) | [10.1016/j.rcim.2022.102365](https://doi.org/10.1016/j.rcim.2022.102365) | 136 |
| Kim D., Choi M., Um J. — *Digital twin for autonomous collaborative robot by using synthetic data and reinforcement learning* | Robotics and Computer-Integrated Manufacturing, 85, 102632 (2024) | [10.1016/j.rcim.2023.102632](https://doi.org/10.1016/j.rcim.2023.102632) | 44 |
| Wang J., Yan Y., Hu Y., Yang X., Zhang L. — *A transfer reinforcement learning and digital-twin based task allocation method for human-robot collaboration assembly* | Engineering Applications of Artificial Intelligence, 144, 110064 (2025) | [10.1016/j.engappai.2025.110064](https://doi.org/10.1016/j.engappai.2025.110064) | 33 |

---

## 6. Kaynakça (APA 7)

### Elsevier
- Bousnina, D., & Guerassimoff, G. (2024). Optimal energy management in smart energy systems: A deep reinforcement learning approach and a digital twin case-study. *Smart Energy, 16*, 100163. https://doi.org/10.1016/j.segy.2024.100163
- Lee, D., Lee, S., Masoud, N., Krishnan, M. S., & Li, V. C. (2022). Digital twin-driven deep reinforcement learning for adaptive task allocation in robotic construction. *Advanced Engineering Informatics, 53*, 101710. https://doi.org/10.1016/j.aei.2022.101710
- Liu, H., Liu, Q., Rao, C., Wang, F., Alsokhiry, F., Shvetsov, A. V., & Mohamed, M. A. (2023). An effective energy management Layout-Based reinforcement learning for household demand response in digital twin simulation. *Solar Energy, 258*, 95–105. https://doi.org/10.1016/j.solener.2023.04.051
- Liu, Y., Xu, H., Liu, D., & Wang, L. (2022). A digital twin-based sim-to-real transfer for deep reinforcement learning-enabled industrial robot grasping. *Robotics and Computer-Integrated Manufacturing, 78*, 102365. https://doi.org/10.1016/j.rcim.2022.102365
- Kim, D., Choi, M., & Um, J. (2024). Digital twin for autonomous collaborative robot by using synthetic data and reinforcement learning. *Robotics and Computer-Integrated Manufacturing, 85*, 102632. https://doi.org/10.1016/j.rcim.2023.102632
- Matulis, M., & Harvey, C. (2021). A robot arm digital twin utilising reinforcement learning. *Computers & Graphics, 95*, 106–114. https://doi.org/10.1016/j.cag.2021.01.011
- Pires, F., Leitão, P., Moreira, A. P., & Ahmad, B. (2023). Reinforcement learning based trustworthy recommendation model for digital twin-driven decision-support in manufacturing systems. *Computers in Industry, 148*, 103884. https://doi.org/10.1016/j.compind.2023.103884
- Schena, L., Marques, P. A., Poletti, R., Ahizi, S., Van den Berghe, J., & Mendez, M. A. (2024). Reinforcement Twinning: From digital twins to model-based reinforcement learning. *Journal of Computational Science, 82*, 102421. https://doi.org/10.1016/j.jocs.2024.102421
- Voogd, K. L., Allamaa, J. P., Alonso-Mora, J., & Son, T. D. (2023). Reinforcement learning from simulation to real world autonomous driving using digital twin. *IFAC-PapersOnLine, 56*, 1510–1515. https://doi.org/10.1016/j.ifacol.2023.10.1846
- Wang, J., Yan, Y., Hu, Y., Yang, X., & Zhang, L. (2025). A transfer reinforcement learning and digital-twin based task allocation method for human-robot collaboration assembly. *Engineering Applications of Artificial Intelligence, 144*, 110064. https://doi.org/10.1016/j.engappai.2025.110064
- Wang, Y., Zheng, S., Yang, Z., Zhu, Y., Zhang, S., Leng, J., & Hong, J. (2026). Digital twin-empowered robotic arm manipulation with reinforcement learning: A comprehensive survey. *Robotics and Computer-Integrated Manufacturing, 98*, 103151. https://doi.org/10.1016/j.rcim.2025.103151
- Xia, K., Sacco, C., Kirkpatrick, M., Saidy, C., Nguyen, L., Kircaliali, A., & Harik, R. (2021). A digital twin to train deep reinforcement learning agent for smart manufacturing plants: Environment, interfaces and intelligence. *Journal of Manufacturing Systems, 58*, 210–230. https://doi.org/10.1016/j.jmsy.2020.06.012
- Ye, Y., Xu, B., Wang, H., Zhang, J., Lawler, B., & Ayalew, B. (2024). Deep reinforcement learning-based energy management system enhancement using digital twin for electric vehicles. *Energy, 312*, 133384. https://doi.org/10.1016/j.energy.2024.133384
- Zhang, L., Yan, Y., Hu, Y., & Ren, W. (2022). Reinforcement learning and digital twin-based real-time scheduling method in intelligent manufacturing systems. *IFAC-PapersOnLine, 55*. https://doi.org/10.1016/j.ifacol.2022.09.413
- Zhang, L., Yang, C., Yan, Y., Cai, Z., & Hu, Y. (2024). Automated guided vehicle dispatching and routing integration via digital twin with deep reinforcement learning. *Journal of Manufacturing Systems, 72*, 492–503. https://doi.org/10.1016/j.jmsy.2023.12.008

### Springer Nature
- Ali, M., Giri, S., Yang, Q., & Liu, S. (2025). Digital twin-enabled real-time control for robot arm-based manufacturing via reinforcement learning. *Journal of Intelligent Manufacturing, 37*, 4345–4361. https://doi.org/10.1007/s10845-025-02728-9
- Berg, H. S., Menges, D., Tengesdal, T., & Rasheed, A. (2025). Digital twin syncing for autonomous surface vessels using reinforcement learning and nonlinear model predictive control. *Scientific Reports, 15*, 9344. https://doi.org/10.1038/s41598-025-93635-9
- Gan, X., Zuo, Y., Zhang, A., Li, S., & Tao, F. (2023). Digital twin-enabled adaptive scheduling strategy based on deep reinforcement learning. *Science China Technological Sciences, 66*, 1937–1951. https://doi.org/10.1007/s11431-022-2413-5
- Lee, J., Park, T., & Sung, W. (2024). Digital twin based DDPG reinforcement learning for sum-rate maximization of AI-UAV communications. *EURASIP Journal on Wireless Communications and Networking, 2024*, 57. https://doi.org/10.1186/s13638-024-02386-0
- Pan, J., Zhong, R., Hu, B., Feng, Y., Zhang, Z., & Tan, J. (2025). Smart scheduling of hanging workshop via digital twin and deep reinforcement learning. *Flexible Services and Manufacturing Journal, 37*, 157–178. https://doi.org/10.1007/s10696-024-09543-z
- Park, S.-Y., Lee, C., Jeong, S., Lee, J., Kim, D., Jang, Y., Seol, W., Kim, H., & Ahn, S.-H. (2024). Digital twin and deep reinforcement learning-driven robotic automation system for confined workspaces: A nozzle dam replacement case study in nuclear power plants. *International Journal of Precision Engineering and Manufacturing-Green Technology, 11*, 939–962. https://doi.org/10.1007/s40684-023-00593-6
- Qi, D., Xi, X., Tang, Y., Zheng, Y., & Guo, Z. (2024). Real-time scheduling of power grid digital twin tasks in cloud via deep reinforcement learning. *Journal of Cloud Computing, 13*, 121. https://doi.org/10.1186/s13677-024-00683-z
- Seipolt, A., Buschermöhle, R., Haag, V., Hasselbring, W., Höfinghoff, M., Schumacher, M., & Wilbers, H. (2024). Reinforcement learning and digital twin-driven optimization of production scheduling with the digital model playground. *Discover Internet of Things, 4*, 34. https://doi.org/10.1007/s43926-024-00087-0
- Sobottka, T., Halbwidl, C., Gaal, A., Nausch, M., Fuchs, B., Hold, P., & Czarnetzki, L. (2024). Optimizing operations of flexible assembly systems: Demonstration of a digital twin concept with optimized planning and control, sensors and visualization. *Journal of Intelligent Manufacturing, 36*, 5375–5395. https://doi.org/10.1007/s10845-024-02537-6
- Sresakoolchai, J., & Kaewunruen, S. (2023). Railway infrastructure maintenance efficiency improvement using deep reinforcement learning integrated with digital twin based on track geometry and component defects. *Scientific Reports, 13*, 2439. https://doi.org/10.1038/s41598-023-29526-8
- Zhang, R., Lv, J., Bao, J., & Zheng, Y. (2023). A digital twin-driven flexible scheduling method in a human–machine collaborative workshop based on hierarchical reinforcement learning. *Flexible Services and Manufacturing Journal, 35*, 1116–1138. https://doi.org/10.1007/s10696-023-09498-7

---

*Not: Açık lisanslı (CC BY / CC BY-NC-ND) 10 makalenin PDF'i repoya eklenmiştir; ilgili kartlarda "PDF repoda" olarak işaretlidir. Lisansları Crossref kayıtlarından kontrol edilmiştir. Abonelikli makalelerin PDF'leri telif hakkı nedeniyle eklenmemiştir; DOI bağlantılarından erişilebilir.*
