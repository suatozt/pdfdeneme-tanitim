# PDFDeneme Sürüm Geçmişi (Changelog)

Bu sayfada **PDFDeneme** platformuna eklenen tüm yeni özellikler ve iyileştirmeler tarih sırasıyla yayınlanır.

---

## [v2.16.0] — 29.12.2026
**Sadeleştirilmiş Yeni Üyelik & Sonradan Kurum Bilgisi Girişi**
- İlk kayıt formu "Yeni Üyelik" olarak sadeleştirildi; yalnızca Ad Soyad, Kullanıcı Adı, E-posta ve Şifre ile hızlıca üyelik oluşturulabilir.
- Üyelik tamamlandığında doğrudan Okul & Kurum Bilgileri (Genel Ayarlar) ekranı açılır; kullanıcı isterse okul adını ve kurum kodunu buradan girebilir.

---

## [v2.15.3] — 29.12.2026
**Baskı Dizgisi İkonu Yazıcı Simgesiyle Değiştirildi**
- Sınav Listesindeki "Baskı Dizgisini Aç" butonunun göz ikonu daha anlaşılır olan yazıcı (Printer) ikonu ile değiştirildi.

---

## [v2.15.2] — 29.12.2026
**Yeni Sınav Oluşturma Sonrası Doğrudan Soru Ekleme Ekranı**
- Sözel, Sayısal ve Sözel + Sayısal sınavlar da dahil olmak üzere yeni bir sınav oluşturulduğunda doğrudan soru ekleme ekranına yönlendirme sağlandı.

---

## [v2.15.1] — 29.12.2026
**Tek Adımda Hızlı Yazılı Oluşturma**
- "Yazılı Oluştur (Tek Ders)" seçildiğinde ikinci adıma geçmeden doğrudan "Sınavı Oluştur ve Soru Eklemeye Geç" butonuyla sınav oluşturulur ve otomatik olarak soru ekleme ekranı açılır.

---

## [v2.15.0] — 29.12.2026
**Yazılı Oluştur (Tek Ders) & Sadeleştirilmiş Genel Ayarlar**
- Yeni Sınav Oluştur ekranına "Yazılı Oluştur (Tek Ders)" seçeneği eklendi; herhangi bir ders veya özel ders seçilerek doğrudan tek derslik yazılı kağıdı oluşturulabilir.
- Genel Ayarlar bölümünden kullanılmayan "1. Dönem / 2. Dönem" seçimi ve "Mevcut kayıtlı tüm sınavları da bu bilgilerle güncelle" seçeneği kaldırıldı.

---

## [v2.14.7] — 28.12.2026
**Cevap Kontrolünde "Doğru Cevap Şıklarda Yok" Uyarısı**
- Yapay zeka modelleri ve çözüm altyapısı korunarak, çözülen doğru cevabın şıklarda bulunmadığı sorular için "Şıklarda Yok (!)" uyarısı ve bulunan sonucun açıklaması eklendi.

---

## [v2.14.6] — 28.12.2026
**PDF İndirme Dosya Adı Türkçe Karakter & Kısa İsim Düzeltmesi**
- PDF indirirken dosya adındaki Türkçe karakterlerin "_" olarak bozulması ve okul adının dosya adını uzatması giderildi.
- Dosya adı artık kısa ve temiz şekilde "<Deneme Adı> - <A/B> Kitapçığı.pdf" olarak indirilir.

---

## [v2.14.5] — 26.12.2026
**Oturum Sütununda Sözel / Sayısal / Sözel + Sayısal Gösterimi**
- Sınav Listesindeki Oturum sütunu artık "Genel Deneme" yerine seçilen oturum türüne göre Sözel, Sayısal, Özel veya Sözel + Sayısal olarak gösterilir.

---

## [v2.14.4] — 26.12.2026
**Sınav Listesi Tablosu Tam Ekrana Sığdırıldı**
- Sınav Listesi tablosundaki sütun boşlukları ve başlık genişliği optimize edilerek sağdaki "İşlemler" ve "Sınavı Sil" ikonunun taşması/kesilmesi giderildi.

---

## [v2.14.3] — 21.12.2026
**Tüm Dersler Görünümünde Soru Sıralama Hatası Düzeltildi**
- Öğretmen Soru Panelinde "Tüm Dersler" görünümündeyken farklı bir dersin sorusu sürüklendiğinde yanlış dersin sıralanması hatası giderildi.
- Soruların kendi dersi dışındaki başka bir dersin kartına bırakılması da engellendi.

---

## [v2.14.2] — 21.12.2026
**Dizgide Farklı Derse Soru Taşıma Engellendi**
- Kitapçık Stüdyosunda soruları sürükle-bırak veya yukarı/aşağı oklarıyla taşırken farklı bir derse geçiş yapılması tamamen engellendi; sorular yalnızca kendi dersleri içinde sıralanabilir.

---

## [v2.14.1] — 21.12.2026
**Yapay Zeka Zaman Aşımı & Yoğun Saat Dayanıklılığı Artırıldı**
- Model ve çözüm algoritması korunarak sunucu zaman aşımı süresi 18 sn’den 35 sn’ye çıkarıldı ve zaman aşımı 503 yerine gerçek 504 koduyla ayrıştırıldı.
- Yoğun saatlerdeki 503/429 yanıtları için otomatik kademeli yeniden deneme (2 sn / 4 sn) eklendi.

---

## [v2.14.0] — 19.12.2026
**Büyük Sınıf & Kitapçık Rozetleri (Başlık, Alt Bilgi ve Orta Çizgi)**
- Tüm kitapçık başlık şablonları (Yayınevi, MEB Antetli, Modern, Minimal) büyük sınıf numarası (8, 7, 6, 5 SINIF) ve büyük kitapçık türü (A / B KİTAPÇIK) rozetleriyle yeniden tasarlandı.
- İç sayfa üst bilgisine, her sayfanın alt kısmına ve sütun ortasındaki dikey çizgi yazısının yanına sınıf ve kitapçık bilgisi eklendi.

---

## [v2.13.9] — 18.12.2026
**Excel Cevap Anahtarı Ders İsimleri Kısaltıldı**
- Excel cevap anahtarı aktarımında "T.C. İnkılap Tarihi ve Atatürkçülük" dersi "İnkılap", "Din Kültürü ve Ahlak Bilgisi" dersi "Din.Kül.ve Ahl.Bil", "İngilizce (Yabancı Dil)" dersi ise "İngilizce" olarak kaydedilir.

---

## [v2.13.8] — 17.12.2026
**Cevap Kontrol Raporunda "Cevabı Biliyorum, Bana Güven" Onayı**
- Cevap Kontrol Raporu penceresine "Cevabı Biliyorum, Bana Güven" butonu eklendi; öğretmen mevcut cevabı onayladığında ders yeniden "Kontrol Edildi" (Kontrol ✓) durumuna geçer.

---

## [v2.13.7] — 17.12.2026
**Sınav Raporunda Cevap Kontrolü Durum Tiki**
- Sınav Listesindeki "Sınav Raporu" açılır penceresine her ders için yapay zeka cevap kontrolü durumu (Kontrol ✓ / Kontrol: X Uyarı / Kontrol —) eklendi.
- Kontrol edilen derslerin durumu sınav ayarlarına kaydedilerek sayfa yenilense de kalıcı hale getirildi.

---

## [v2.13.6] — 17.12.2026
**Cevap Kontrol Edildi Rozeti & Hover Özeti**
- Cevapları Kontrol Et butonunun yanına kontrol edilen dersler için "Kontrol Edildi" / uyarı rozeti eklendi.
- Rozetin üzerine gelindiğinde kontrol sonucunu (doğru ve olası hatalı soru özetini) gösterir; tıklandığında detaylı raporu yeniden açar.

---

## [v2.13.5] — 17.12.2026
**Cevap Kontrolünde Yüksek Düşünme (HIGH Thinking) Aktif Edildi**
- gemini-3.5-flash-lite modelinde ThinkingLevel.HIGH derin düşünme modu aktif edilerek matematik ve mantık çözüm doğruluğu artırıldı (~3.7 sn/grup).
- 1050px yüksek görsel netliği ve 2’şerli × 2 paralel tarama ile hem hız hem doğruluk dengelendi.

---

## [v2.13.4] — 17.12.2026
**Cevap Kontrolü Bekleme Sorunu Giderildi (1.3 sn Yanıt)**
- Zaman aşımına takılan modeller yerine 1.3 sn içinde yanıt veren gemini-3.5-flash-lite modeli ilk sıraya alındı.
- Kör adım adım çözüm özeti (solutionSummary) korunarak 10 sorunun birkaç saniyede kontrol edilmesi sağlandı.

---

## [v2.13.3] — 17.12.2026
**Cevap Kontrolü 2.5x Hızlandırıldı**
- Cevap kontrolü 3’erli gruplar ve 2 paralel istek havuzuyla çalışacak şekilde hızlandırıldı.
- Soru görselleri 900px / %76 JPEG optimizasyonu ile daha hızlı iletilip analiz edilir.

---

## [v2.13.2] — 17.12.2026
**Cevap Kontrolü Zaman Aşımı (504) Giderildi**
- Cevap kontrolünde hızlı Gemini 3.8 Flash modeli önceliklendirildi ve model başına 18 sn zaman aşımı koruması eklendi.
- Sorular 2’şerli gruplar halinde çözülerek Vercel 504 zaman aşımı hatası önlendi.

---

## [v2.13.1] — 17.12.2026
**Cevap Kontrolü Çözüm Kalitesi Güçlendirildi**
- Cevap kontrolü ücretsiz Gemini 4 Hydrogen ve Gemini 3.8 Flash akıl yürütme modellerine yükseltildi.
- Sorular işaretli şık gösterilmeden (kör çözüm) adım adım işlem özetiyle çözülüp karşılaştırılır; görsel netliği artırıldı ve 3’erli gruplarla doğruluk yükseltildi.

---

## [v2.13.0] — 17.12.2026
**Yapay Zeka ile Hızlı Cevap Kontrolü**
- Öğretmen Soru Panelindeki "Kazanımları Getir" butonunun yanına "Cevapları Kontrol Et" butonu eklendi.
- Seçili dersteki çoktan seçmeli sorular düşük token tüketimli ücretsiz Gemini Flash Lite modeliyle çözülüp işaretli cevaplarla karşılaştırılır; olası hatalı cevaplar tek tıkla düzeltme seçeneğiyle raporlanır.

---

## [v2.12.1] — 15.12.2026
**Ders Başlığı Altındaki İlk Soru Boşluğu Sabitlendi**
- Ayarlardan sorular arası boşluk artırıldığında tek sütunlu ders başlık şeritlerinin hemen altındaki ilk sorunun üst boşluğunun artması engellendi; ilk soru her zaman varsayılan kompakt boşlukta kalır.

---

## [v2.12.0] — 15.12.2026
**Dar Sorularda Tek Sütunlu Ders Başlık Şeridi & Sütun Devamı**
- İki sütunlu kitapçıklarda bir dersin ilk sorusu dar (tek sütunluk) ise ders başlık şeridi iki sütunu birden kaplamak yerine tek sütunun içine kompakt şekilde yerleştirilir.
- Önceki ders bittiğinde sağdaki boş sütun boşa kalmaz; yeni dersin başlık şeridi ve soruları doğrudan mevcut sütundan / sağ sütundan devam eder.

---

## [v2.11.0] — 15.12.2026
**Sözel ve Sayısal Ayrı Sayfa Numaralandırma (Ayrı Kitapçık Baskısı)**
- Kitapçık Stüdyosu > Kitapçık sekmesine "Sayfa Numarasını Sözel ve Sayısal Ayrı Hesapla" seçeneği eklendi.
- İşaretlendiğinde Sözel ve Sayısal bölümleri ayrı kitapçık olarak basılabilmesi için kendi içinde 1. sayfadan ve kitapçık başlığıyla başlar (ör. Sözel 1/5..5/5, Sayısal 1/4..4/4).

---

## [v2.10.2] — 15.12.2026
**Sınav Listesi Sadeleştirmesi**
- Sınav Listesi altındaki ek raporlama bölümü kaldırıldı; detaylı cevap ve kazanım eksik raporu doğrudan DURUM / SORU DURUMU üzerine gelince açılan pop-up üzerinden sunulur.

---

## [v2.10.1] — 15.12.2026
**Varsayılan "Tümü A" Cevapları Raporlama Kontrolü**
- Bir dersteki tüm soruların cevabı varsayılan olarak "A" kaldığında raporlama bölümünde ve durum pop-up ekranında cevabı girilmemiş soru olarak sayılması sağlandı.

---

## [v2.10.0] — 15.12.2026
**Aktif Sınavlar Raporlama & Durum Hover Pop-up Raporu**
- Sınav Listesinin altına aktif (tamamlanmamış) sınavlar için "Aktif Sınavlar Raporlama" bölümü eklendi: cevabı girilmemiş ders ve soru sayıları ile kazanımı girilmemiş ders ve soru sayıları listelenir.
- DURUM ve SORU DURUMU sütunlarının üzerine gelindiğinde açılan pop-up rapor ekranı güncellenerek her ders için soru durumu, cevapsız soru sayısı ve kazanımsız soru sayısı detaylarını gösterecek hale getirildi.

---

## [v2.9.6] — 15.12.2026
**503 Yoğunluk Koruması Genişletildi**
- Yapay zeka kazanım analizinde 5 yedekli model zinciri (3.5 Flash Lite, 3.1 Flash Lite, 3.8 Flash, 3 Flash, 4 Hydrogen) ve 503 yoğunlukta otomatik bekle-tekrarla mekanizması eklendi.

---

## [v2.9.5] — 15.12.2026
**T.C. İnkılap Tarihi Kazanım Eşleştirme Düzeltmesi**
- "T.C. İnkılap Tarihi ve Atatürkçülük" ders adındaki "Atatürkçülük" kelimesi içinde "turk" geçtiği için 8. sınıf kazanımlarında Türkçe çıktılarının listelenmesi sorunu düzeltildi; artık doğrudan resmi İTA.8 kazanımları getiriliyor.

---

## [v2.9.4] — 15.12.2026
**503 Yoğunluk Hatasında Otomatik Yedek Model Geçişi**
- Google sunucularında geçici 503 yoğunluk (UNAVAILABLE) veya 429 kota hatası oluştuğunda sistemin kesilmeden otomatik olarak yedek modellere (gemini-3.1-flash-lite / gemini-4-hydrogen) geçmesi sağlandı.

---

## [v2.9.3] — 15.12.2026
**Kazanım Analizi 10 Kat Hızlandırıldı & Kota Tasarrufu**
- 40+ saniye süren interactions API çağrısı yerine 1–4 saniyede yanıt veren generateContent motoruna geçildi.
- 5 soru tek istekte gönderilerek hem çok hızlı analiz hem de günlük ücretsiz kotada %60+ tasarruf sağlandı (429 kota durumunda otomatik gemini-3.1-flash-lite yedeklemesi eklendi).

---

## [v2.9.2] — 15.12.2026
**Paragraf Sorularında Kazanım Analizi Hızlandırması**
- Uzun Türkçe/paragraf sorularında Vercel 504 zaman aşımını önlemek için paket boyutu 2 soruya düşürüldü, görseller 750px JPEG olarak hafifletildi ve zaman aşımında otomatik tekli deneme eklendi.

---

## [v2.9.1] — 15.12.2026
**Sınav İsmine Tıklayınca Akıllı Yönlendirme**
- Sınav Listesinde bir sınavın adına tıklandığında sorular henüz tamamlanmamışsa doğrudan soru ekleme ekranı (eksik ilk dersten) açılır; sorular tamamsa Kitapçık Stüdyosu açılır.

---

## [v2.9.0] — 15.12.2026
**Tamamlanan Sınavları İşaretleme & Aktif Listeden Gizleme**
- Sınav Listesinde (masaüstü ve mobil) her sınavın yanına "Tamamlandı / Bitti" işaretleme butonu eklendi.
- Tamamlanan sınavlar listede yeşil tonlu farklı renkte ve "Bitti / Tamamlandı" rozetiyle ayrıştırılır.
- Tamamlandı olarak işaretlenen sınavlar yalnızca Sınav Listesinde görünür; üstteki Aktif Sınav seçici menüsünde ve soru ekleme ekranındaki seçeneklerde gizlenir.

---

## [v2.8.5] — 14.12.2026
**Soru Eklerken Kazanım Zorunluluğu Kaldırıldı**
- PDF kırpıcı, resim kırpıcı, hızlı yapıştır ve manuel soru editöründe soru eklerken öğrenme çıktısı (kazanım) seçme zorunluluğu kaldırıldı.

---

## [v2.8.4] — 14.12.2026
**Kazanım Analizi Zaman Aşımı (504) Düzeltmesi**
- Vercel sunucu zaman aşımını (HTTP 504) önlemek için paket boyutu 3 soruya düşürüldü ve hızlı gemini-3.5-flash-lite modeliyle konu özeti + resmi kod eşleştirmesi korundu.

---

## [v2.8.3] — 14.12.2026
**Nokta Atışı Kazanım Analizi & Akıllı Kart Gösterimi**
- Yapay zeka kazanım analizinde birincil model olarak gemini-4-hydrogen (kota dolduğunda otomatik gemini-3.5-flash-lite yedeklemesi) ve konu özeti + resmi kod eşleştirmesi eklendi.
- Alt becerileri (çözümleme, yuvarlama, sıralama, çarpma/bölme, çarpan bulma) ayırt ederek birebir kazanım seçimi güçlendirildi.
- Soru kartlarındaki kazanım etiketinde tekrarlayan "Gerçek yaşam durumlarında..." öneki sadeleştirilerek gerçek konu başlığının görünmesi sağlandı.

---

## [v2.8.2] — 14.12.2026
**Kazanım Seçimi Pop-up Pencereye Taşındı**
- Soru kartındaki kazanım butonuna tıklandığında kartın altında sıkışık alan yerine ferah bir pop-up pencere açılacak şekilde güncellendi.

---

## [v2.8.1] — 14.12.2026
**Yapay Zeka Kazanım Analizi Hız ve Boyut İyileştirmesi**
- Büyük boyutlu soru görsellerinin Vercel istek sınırına (413) takılmaması için analiz öncesi otomatik hafif sıkıştırma eklendi.
- Model daha hızlı ve günlük 500 istek ücretsiz kotasına sahip gemini-3.5-flash-lite sürümüne geçirildi.

---

## [v2.8.0] — 14.12.2026
**Yapay Zeka ile Toplu Kazanım Tespiti (Pilot)**
- Öğretmen Soru Panelinde ders bazlı "Kazanımları Otomatik Getir" butonu eklendi.
- Gemini Vision desteğiyle hem metin hem PDF/resimden kırpılmış görsel sorular analiz edilerek resmi MEB kazanımları (LEARNING_OUTCOMES_DB) otomatik doldurulur.
- Kota koruması için şimdilik Şehit Murat Düger Ortaokulu ve Ana Yönetici hesaplarında 5’erli toplu paketler halinde çalışacak şekilde devreye alındı.

---

## [v2.7.6] — 14.12.2026
**Tam Sayfa Soru Rozeti Kaldırıldı**
- Tam sayfa genişliğine alınan soruların sağ üst köşesinde görünen "Tam Sayfa Genişliği" etiketi kaldırıldı.

---

## [v2.7.5] — 12.12.2026
**Mobil Yönetici Sandviç Menüsü**
- Yönetici panelinde mobildeki yatay kaydırılabilir sekme çubuğu kaldırılarak açılır/kapanır sandviç (hamburger) menü çekmecesine dönüştürüldü.
- Üst çubukta aktif bölüm adı, yeni bildirim göstergesi ve tek dokunuşla Kitapçık Stüdyosuna geçiş butonu yer alıyor.

---

## [v2.7.4] — 12.12.2026
**Mobil Soru Paneli Katman Düzeltmesi**
- Mobilde soru düzenleme alt paneli açıldığında Sorun / Öneri Bildir simgesinin Alt Boşluk ayarının üzerine binmesi giderildi.

---

## [v2.7.3] — 12.12.2026
**Mobilde Soru Detay & Düzenleme Menüsü**
- Kitapçık Stüdyosunda masaüstünde hover ile açılan soru düzenleme menüsü, mobilde sorunun üzerine dokununca ekranın altında açılan dokunmatik panele dönüştürüldü.
- Genişlik (Sütun/Tam Sayfa), yukarı/aşağı taşıma, yeni sayfa/sütun kesmesi, çerçeve, soru boyutu ve üst/alt boşluk ayarları mobilden tek dokunuşla kullanılabilir hale getirildi.

---

## [v2.7.2] — 12.12.2026
**Kitapçık Stüdyosu Mobil Uyumu**
- Kitapçık Stüdyosu cep telefonlarında doğrudan A4 önizleme ve ekrana otomatik sığdırılmış zoom ile açılacak şekilde güncellendi.
- Ayarlar paneli mobilde açılır/kapanır yan çekmece (drawer) haline getirildi; üst araç çubuğu ve hızlı zoom/cevap kontrolleri telefon ekranlarına uyarlandı.

---

## [v2.7.1] — 12.12.2026
**Yönetici Sayfası Mobil Kart Görünümü**
- Yönetici panelindeki Sınav Listesi ve Öğretmenler tabloları cep telefonlarında tüm işlem butonlarını (Yeni Sınav Oluştur, A/B Kitapçığı, Soru Ekle, Düzenle, Sil) gösteren mobil kartlara dönüştürüldü.

---

## [v2.7.0] — 12.12.2026
**Tam Mobil Uyumluluk & Dokunmatik Soru Kırpma**
- Öğretmen Soru Paneli cep telefonları ve tabletler için 3 sütunlu dokunmatik eylem butonları ve taşmayan ders seçimiyle yeniden düzenlendi.
- PDF ve Resim soru kırpıcılarına parmakla sürükleyerek kesme (Touch Support) ve mobilde "Seç & Kırp / Sayfayı Kaydır" mod geçişi eklendi.
- Yönetici yan menüsü küçük ekranlarda üst yatay menü şeridine dönüştürülerek telefonlardan tüm sayfalara rahat erişim sağlandı.
- Üst navigasyon çubuğu (Navbar) mobil ekran boyutlarına göre kompakt hale getirildi.

---

## [v2.6.6] — 09.12.2026
**Silinen Sınavların Kalıcı Olarak Kaldırılması**
- Silinen örnek veya eski sınavların sayfa yenilendiğinde bulut senkronizasyonuyla geri gelmesine yol açan hata giderildi.
- Açılışta değişmemiş sınavların gereksiz yere tekrar buluta yüklenmesi engellendi.

---

## [v2.6.5] — 07.12.2026
**Dizgi Stüdyosu Kararlılık İyileştirmesi**
- Dizgi stüdyosunda bellek aşımına (Out of Memory) yol açabilen "Yatay" kağıt yönü seçeneği kaldırılarak kararlı Dikey A4 standardı sabitlendi.

---

## [v2.6.4] — 07.12.2026
**PDF Kırpıcıda %185 Varsayılan Görünüm & Akıllı Kaydırmalı Seçim**
- PDF soru kırpıcıda varsayılan yakınlaştırma %185 seviyesine çıkarıldı.
- Kırpma seçimi yaparken fare tekerleğiyle aşağı/yukarı kaydırıldığında veya ekran kenarına yaklaşıldığında seçim alanının imleci canlı olarak takip etmesi ve otomatik kaydırma yapması sağlandı.

---

## [v2.6.3] — 07.12.2026
**Resim Kırpıcıda Otomatik Kırpma**
- Resimden soru kırpma aracında fare bırakıldığı anda (ekstra "Seçili Alanı Kırp" butonuna basmaya gerek kalmadan) PDF kırpıcıdaki gibi otomatik kırpma ve önizleme açılması sağlandı.

---

## [v2.6.2] — 07.12.2026
**Yüksek Çözünürlüklü PDF Kırpıcı**
- PDF soru kırpıcıda varsayılan yakınlaştırma %85 yerine %140 olarak büyütüldü.
- Kırpılan soru görsellerinin her yakınlaştırmada keskin ve net çıkması için arka plan PDF işleme çözünürlüğü en az 3x (HD) seviyesine yükseltildi.

---

## [v2.6.1] — 07.12.2026
**Yeni Üye Bildirimi & Otomatik Sürüm Yayınlama**
- Platforma yeni bir okul/üye kaydolduğunda yönetici e-postasına anlık bilgilendirme maili gönderilmesi eklendi.
- Site içi sürüm geçmişi ile GitHub Releases sürüm duyurularının otomatik senkronize edilmesi sağlandı.

---

## [v2.6.0] — 06.12.2026
**Sürükle-Bırak Sıralama, TYT/LGS Numaralandırma & Sürüm Takibi**
- Sayfa üzerinde soruları sürükle-bırak (Drag & Drop) ile sayfalar arası dahil istediğiniz sıraya taşıma eklendi.
- Kitapçık numaralandırmasına "Sözel ve Sayısal Ayrı Ayrı" ile "TYT Sistemine Göre Gruplu" seçenekleri eklendi.
- Ders başlıklarından sonraki boşluk kaldırıldı ve başlıkların sayfa sonunda tek başına kalması engellendi.
- Tam sayfa geniş sorularda da sorular arası boşluk (8–100 px) ve üst/alt boşluk (-50 px’e kadar) desteği sağlandı.
- Öğretmen yetkilendirme ekranına manuel "+ Ders Ekle" butonu eklendi.
- Ana sayfaya "Hakkında" menüsü ve tüm üyelere duyuru e-postası gönderme altyapısı eklendi.

---

## [v2.5.0] — 06.12.2026
**Google ile Kayıt, Şifremi Unuttum & Sorun Bildirimi**
- Google ile Hızlı Kaydol / Giriş Yap ve özel Türkçe şifre sıfırlama e-postası (Custom SMTP) devreye alındı.
- Her ekrandan erişilebilen otomatik bilgisayar/tarayıcı bilgisi toplayan "Sorun / Öneri Bildir" butonu eklendi.
- Ana Yönetici paneline canlı bildirim uyarı rozeti ve okul bazlı veritabanı/görsel boyut takibi eklendi.
- Lise (9–12. Sınıf / YKS) dersleri, kazanım seçici güncellemeleri ve SHA-256 parola güvenliği eklendi.

---

## [v2.4.0] — 05.12.2026
**Çoklu Kurum İzolasyonu & Zümre İmecesi**
- Her okul için izole çalışma alanı, tek giriş ekranı ve zümre öğretmen yetkilendirme sistemi yayınlandı.
- A ve B kitapçığı otomatik sentezi ile Excel/PDF optik cevap anahtarı dışa aktarımı eklendi.
