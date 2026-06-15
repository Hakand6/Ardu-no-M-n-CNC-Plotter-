# 2D Pen Plotter (Çizim Robotu) 🤖✍️

Bu proje, bilgisayar ortamında hazırlanan vektörel çizimleri (SVG) G-Code formatına dönüştürerek hassas bir şekilde kağıda aktaran, Arduino tabanlı bir **2D Çizim Makinesi (Pen Plotter)** projesidir. Proje, hem gömülü yazılım (embedded systems) hem de hassas mekanik kalibrasyon süreçlerini içermektedir.

---

 Donanım Bileşenleri

* **Kontrolcü:** Arduino Uno
* **Genişletme Kartı:** CNC Shield V3
* **Motorlar:** 2 adet 28BYJ-48 Step Motor ($X$ ve $Y$ eksenleri için)
* **Aksiyoner:** 1 adet SG90 Servo Motor (Kalem kaldırma/indirme mekanizması için)
* **Güç Kaynağı:** 5V / 12V Harici Güç Kaynağı
* **Mekanik Yapı:** GT2 Kayış-Kasnak sistemi, Miller ve 3D yazıcı ile basılmış özel mekanik parçalar.

---

Yazılım Altyapısı ve İş Akışı

1. **Tasarım & Dönüşüm:** Çizimler **Inkscape** programı kullanılarak hazırlanır ve G-Code biçimine dönüştürülür.
2. **Veri İletimi:** Üretilen G-Code dosyaları, **Universal Gcode Sender (UGS)** veya **LaserGRBL** yazılımları aracılığıyla satır satır Arduino'ya gönderilir.
3. **Yorumlama (Firmware):** Arduino içerisindeki modifiye edilmiş GRBL yazılımı, gelen koordinatları step motorların adım sinyallerine dönüştürür.

---

 Projenin Öne Çıkan Teknik Detayları

Standart GRBL yazılımları endüstriyel (bipolar) step motorlar için tasarlanmıştır ve piyasada sıkça bulunan ucuz, unipolar (tek kutuplu) **28BYJ-48** motorları doğrudan desteklemez. 

Bu projede, tekerleği yeniden icat etmek yerine açık kaynak dünyasının gücünden yararlanılmıştır. Donanımda 28BYJ-48 motorları sorunsuz çalıştırabilmek ve servo motor entegrasyonunu sağlamak adına modifiye edilmiş özel bir GRBL kütüphanesi entegre edilmiştir. Süreç boyunca motorların adım kaçırma (step skipping) problemleri ve akım/voltaj kararlılıkları optimize edilmiştir.

---

 Teşekkür ve Atıf )

Bu projenin firmware altyapısı oluşturulurken, standart GRBL yazılımını 28BYJ-48 motorlarına uyumlu hale getiren aşağıdaki açık kaynaklı projeden faydalanılmıştır. Geliştiriciye açık kaynağa sunduğu katkıdan dolayı teşekkür ederim:

* **Faydalanılan Yazılım Altyapısı:** [TGit-Tech / GRBL-28byj-48](https://github.com/TGit-Tech/GRBL-28byj-48)

---

 Nasıl Çalıştırılır?

1. Bu repoyu bilgisayarınıza indirin.
2. `grbl` klasörünü Arduino IDE'nizin `libraries` dizinine ekleyin.
3. Örnek kodlar arasında yer alan GRBL yükleme şablonunu Arduino Uno'nuza yükleyin.
4. CNC Shield üzerindeki motor ve servo bağlantılarını şemalara uygun şekilde tamamlayın.
5. UGS programını açarak G-Code göndermeye başlayın!
