[README.md](https://github.com/user-attachments/files/35741588/README.md)
# Sözün İnceliği · Uygulayalım: Editör Masası

**9. Sınıf Türk Dili ve Edebiyatı** dersi **"Sözün İnceliği"** teması için hazırlanmış, EBA yayın standartlarına ve görme engelli erişilebilirliğine (WCAG 2.1 AA/AAA) uygun, oyunlaştırma temelli etkileşimli web uygulaması.

---

## Projenin Amacı

Bu etkinlik, ders kitabındaki **"Duygularımı Betimliyorum"** performans göreviyle doğrudan ilişkilidir. Öğrenci, **Söz Atlası Okul Dergisi**'nin stajyer editörü rolünü üstlenerek Faruk Nafiz Çamlıbel'in *San’at* şiirinden hareketle oluşturulmuş bir betimleme paragrafını baskıya hazırlar.

Uygulamada puan veya süre baskısı kullanılmaz; her adımda pedagojik **"Editör Notu"** geri bildirimleri sunulur ve kişisel veri toplanmaz.

### İlişkili Öğrenme Çıktısı ve Süreç Bileşenleri
- **TDE4.3.** Edebî söyleyişin inceliğini yansıttığı yazısında kural uygulayabilme
  - **TDE4.3.4.** İletileri açık ve örtük biçimde ifade eder.
  - **TDE4.3.5.** Türkçe dil yapılarını uygular.
  - **TDE4.3.6.** Bağdaşıklık ögelerini kullanır.
  - **TDE4.3.7.** Yazım kurallarını uygular.
  - **TDE4.3.8.** Noktalama kurallarını uygular.

---

## Etkinlik Akışı (11 Görünüm)

1. **Giriş:** Suluboya (aquarelle) editör masası sahnesi ve Genel Yayın Yönetmeni'nden gelen acil düzelti e-postası.
2. **Editör Masası · Yazım (Sınıflandırma):** Paragraftaki 11 koyu sözcüğün *Doğru yazılmış* ve *Yanlış yazılmış* kutularına ayrılması.
3. **Editör Masası · Yazım (Düzeltme):** Kırmızı düzelti kalemiyle işaretlenen 7 sözcüğün doğru yazılışlarıyla eşleştirilmesi ve kural notlarının incelenmesi.
4. **Editör Masası · Söz Varlığı:** İlk taslaktaki 4 yabancı sözcüğün Türkçe karşılıklarıyla değiştirilmesi.
5. **Editör Masası · Bağdaşıklık:** Metindeki 3 boşluğa cümleler arası anlam bağını kuran ögelerin yerleştirilmesi.
6. **Editör Masası · Noktalama:** Dizgide düşen 5 noktalama işaretinin uygun yerlere yerleştirilmesi ve kural pekiştirmesi.
7. **Editör Masası · Üslup:** Yazardan gelen 5 son cümle sürümü arasından metnin şiirsel ruhuna ve örtük iletiye en uygun olanın seçilmesi.
8. **Editör Masası · Son Dokunuş:** Öğrencinin *San’at* şiirindeki imgelerden hareketle kendi cümlesini paragrafa eklemesi, kontrol listesiyle öz değerlendirme yapması ve örnek cevabı incelemesi.
9. **Baskı:** Düzeltilmiş paragrafın öğrencinin eklediği cümleyle birlikte *Söz Atlası* dergi sayfasında görüntülenmesi ve cümle vurgulu Türkçe seslendirilmesi.
10. **Editör Raporu:** 31 madde üzerinden ilk deneme sonuçları, otomatik unvan kaşesi (*Kıdemli Editör*, *Editör*, *Editör Yardımcısı*) ve yalnızca ilk denemede hata yapılan kuralların tekrar listesi.
11. **Tebrikler:** Tüm görevlerin tamamlanma kontrolü, EBA'ya tamamlama gönderimi ve sağ alt yeşil **Tamamlandı** rozeti.

---

## Öne Çıkan Teknik ve Erişilebilirlik Özellikleri

- **Edebî ve Dokunsal Arayüz:** Krem, gri ve lacivert ağırlıklı (kırmızı yalnızca düzelti kalemi için) sade tasarım; dokunsal kelime/işaret kartları, 11 aşamalı ilerleme çubuğu ve yan **Etkinlik Listesi** menüsü.
- **Tam Responsive Tasarım:** Masaüstü, akıllı tahta, tablet ve mobil cihazlara uyumlu, taşmasız alt gezinme çubuğu.
- **EBA / SCORM ve Oturum Devamlılığı:**
  - Çalışma yarım bırakılıp yeniden açıldığında en son kalınan sahneden tüm yanıtlar korunarak devam eder (`localStorage` + SCORM `suspend_data`).
  - Tüm aşamalar tamamlanıp gönderildiğinde SCORM 1.2 / 2004 ve `postMessage` üzerinden tamamlama bildirimi iletilir, sağ alt köşede yeşil **Tamamlandı** rozeti görünür.
- **Görme Engelliler İçin Erişilebilirlik (`Alt + A`):**
  - **Odaklı Erişilebilirlik Modu:** Gereksiz dekoratif görsel ve butonları gizleyerek yalın çalışma ekranı sunar.
  - **Otomatik Odak Akışı:** Sürüklenebilir öğe seçildiğinde odak otomatik olarak ilk uygun bırakma alanına geçer; yerleştirmeden sonra odak sıradaki nesneye geri döner.
  - **Görsel ve İşitsel Destek:** Yüksek Kontrast Modu, `%100–%145` yazı boyutu, Kolay Okuma yazı tipi, Hareketi Azalt, Türkçe sesli okuma (`Alt + R`), eş zamanlı Alt Yazı şeridi ve tam klavye desteği.

---

## Dosya Yapısı ve Kullanım

```text
├── 9.01_Sozun_Inceligi_Editor_Masasi.html   # Etkileşimli ana uygulama (harici JS bağımlılığı yoktur)
├── editor_masasi_giris.jpg                  # Giriş sahnesi suluboya (aquarelle) illüstrasyonu
└── README.md                                # Proje tanıtım belgesi
```

### Çalıştırma
Kurulum veya derleme gerektirmez. `9.01_Sozun_Inceligi_Editor_Masasi.html` ve `editor_masasi_giris.jpg` dosyalarının aynı klasörde bulunması yeterlidir; HTML dosyasına çift tıklayarak modern herhangi bir tarayıcıda (Chrome, Edge, Firefox, Safari) doğrudan açabilirsiniz.

