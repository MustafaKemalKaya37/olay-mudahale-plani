# olay-mudahale-plani
NIST SP 800-61 tabanlı kurgusal veri ihlali olay müdahale planı ve akış şeması
# Olay Müdahale Planı — Kurgusal Veri İhlali Vakası

Bu proje, **NIST SP 800-61** (*Computer Security Incident Handling Guide*) yaşam döngüsü esas alınarak kurgusal bir veri ihlali vakasına yönelik müdahale aşamalarını tanımlamak ve süreci karar mekanizmalı bir akış şemasıyla modellemek amacıyla hazırlanmıştır.

---

## 1. Kurgusal Veri İhlali Senaryosu

Bir üniversitenin öğrenci bilgi sistemine (veya kurumsal müşteri veritabanına) gönderilen hedefli kimlik avı (phishing) e-postası sonucu bir personelin oturum bilgileri ele geçirilmiştir. Saldırganın yetkisiz erişim sağlayarak kullanıcı kayıtlarını dışarı sızdırmaya (data exfiltration) çalıştığı, güvenlik izleme (SIEM/IDS) sistemlerinde oluşan olağandışı veri aktarımı ve anormal oturum alarmlarıyla tespit edilmiştir.

---

## 2. NIST SP 800-61 Müdahale Aşamaları

* **Hazırlık (Preparation):** Olay müdahale ekibi (CSIRT) rollerinin belirlenmesi, acil iletişim kanallarının kurulması, sistem ve ağ loglarının merkezi olarak toplanması ve düzenli yedekleme politikalarının işletilmesi.
* **Tespit ve Analiz (Detection & Analysis):** SIEM ve güvenlik duvarı alarmlarının incelenmesi, yanlış pozitif (false positive) elemesi yapılması, ihlalin doğrulanması, etkilenen sistem/kayıt kapsamının ve sızıntı ihtimalinin belirlenmesi.
* **Sınırlama (Containment):** Etkilenen hesapların oturumlarının sonlandırılması ve parolalarının sıfırlanması, saldırgan IP adreslerinin engellenmesi ve tehlikeli sunucu/ağ segmentinin izole edilmesi.
* **Ortadan Kaldırma (Eradication):** Zararlı betiklerin ve arka kapıların (backdoor) temizlenmesi, sızma yolundaki güvenlik açığının kapatılması ve tehdit tamamen temizlenene kadar kontrol/tekrar döngüsünün sürdürülmesi.
* **Kurtarma (Recovery):** Sistemlerin temiz yedeklerden geri yüklenmesi, güvenlik yamalarının doğrulanması ve servislerin kademeli, izlemeli şekilde tekrar devreye alınması.
* **Olay Sonrası Aktivite (Post-Incident Activity):** Kişisel veri sızıntısı varsa KVKK ve ilgili yasal bildirim süreçlerinin başlatılması, kök neden analizi (RCA) yapılması ve olay müdahale raporunun hazırlanması.

---

## 3. Olay Müdahale Akış Şeması

Flowgorithm üzerinde oluşturulan çalıştırılabilir olay müdahale akış şeması aşağıdadır:

![Olay Müdahale Akış Şeması](./MustafaKemalKaya264410024.png)

* **Akış Şeması Dosyası:** `MustafaKemalKaya264410024.fprg`
* **Şema Görseli:** `MustafaKemalKaya264410024.png`

---

## 4. Sonuç ve Değerlendirme

### Bulguların Beklenen Davranışla Karşılaştırılması
Tasarlanan akış şeması, NIST SP 800-61 müdahale mantığına uygun olarak Flowgorithm üzerinde test edilmiştir. Yanlış alarm (`false positive`) durumlarında sürecin gereksiz müdahale adımlarına girmeden sonlandırıldığı, doğrulanmış ihlallerde ise tehdit tamamen ortadan kalkana kadar temizleme döngüsünün tekrarlandığı görülmüştür. Süreç sonunda veri sızıntısı varlığına göre yalnızca iç raporlama ya da KVKK/yasal bildirim yolunun seçilmesi beklenen davranışla örtüşmektedir.

### Sınırlılıklar
* **Simülasyon ve Manuel Girdi:** Model canlı bir SIEM, EDR veya güvenlik duvarı otomasyonuna entegre değildir; karar noktaları manuel `true/false` girdileriyle temsil edilmektedir.
* **Tekil ve Ardışık Akış:** Gerçek olaylarda eşzamanlı gelişebilecek çoklu saldırı vektörleri veya paralel ekipler yerine tek bir karar akışı modellenmiştir.
* **Süre ve SLA Kısıtlarının Eksikliği:** Yasal bildirim süreleri (örneğin 72 saat sınırı) veya müdahale ekibi müdahale süreleri (SLA) şema içinde zamanlayıcı olarak yer almamaktadır.

### Çıkarımlar
1. **Erken Eleme ve Odaklanma:** Yanlış alarmların akışın başında ayrıştırılması, müdahale ekibinin zamanını ve kaynağını gerçek güvenlik ihlallerine yoğunlaştırmasını sağlar.
2. **Doğrulama Döngüsünün Zorunluluğu:** Temizleme adımı tamamlandıktan sonra tehdidin kalıp kalmadığının döngüsel olarak kontrol edilmesi, kalıcı erişim (persistence) veya arka kapılar nedeniyle ihlalin yeniden başlamasını önler.
3. **Veri Sızıntısına Göre Yasal Ayrım:** Müdahale sonunda kişisel veri sızıntısının netleştirilmesi, yasal bildirim yükümlülüklerinin zamanında ve doğru kapsamda yerine getirilmesini sağlar.
