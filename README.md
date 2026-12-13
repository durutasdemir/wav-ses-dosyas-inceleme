# wav-ses-dosyas-inceleme
wav ses dosyasının yapısının incelenmesi
1. Projenin Amacı

Bu projenin amacı, WAV (Waveform Audio File Format) ses dosyalarının yapısını incelemek ve dijital ses dosyalarında bulunan temel başlık (header) alanlarını anlamaktır.
Çalışma kapsamında WAV dosyasının RIFF/WAVE yapısı, ses biçimi, kanal sayısı, örnekleme hızı, bit derinliği ve ses verisi alanları incelenmiştir.
Ayrıca dosyanın teknik özelliklerinin nasıl elde edildiği ve bu değerlerin ses dosyasının yapısıyla ilişkisi araştırılmıştır.

2. Kullanılan Teknolojiler ve Araçlar

Projede aşağıdaki teknolojilerden ve araçlardan yararlanılmıştır:
Python 3: WAV dosyasının teknik özelliklerini okumak ve analiz etmek için kullanılmıştır.
Python wave modülü: Ses dosyasının kanal sayısı, örnekleme hızı, örnek sayısı ve süresini incelemek için kullanılmıştır.
Audacity: WAV ses dosyalarının oluşturulması ve ses özelliklerinin incelenmesi için kullanılabilecek ses düzenleme aracıdır.
HxD Hex Editor: Dosyanın ikili (hexadecimal) yapısını incelemek için kullanılabilecek hex editörüdür.
GitHub: Proje dosyalarının saklanması ve paylaşılması için kullanılmıştır.

3. Dosya Yapısı

Proje içerisinde aşağıdaki dosyalar bulunmaktadır:
WAV-Ses-Dosyasi-Incelemesi/
│
├── README.md
├── ornek_sinyal.wav
├── wav_analiz.py
├── ses_bicimi_aciklama_tablosu.csv
└── rapor.docx

Dosyaların açıklamaları:
README.md: Projenin amacı, içeriği ve kullanım bilgilerini açıklar.
ornek_sinyal.wav: Analiz için oluşturulmuş örnek WAV ses dosyasıdır.
wav_analiz.py: WAV dosyasının teknik özelliklerini okuyan Python kodudur.
ses_bicimi_aciklama_tablosu.csv: WAV başlık alanlarının ve teknik bilgilerinin açıklamalarını içerir.
rapor.docx: Projenin inceleme sonuçlarını, bulgularını ve değerlendirmelerini içeren rapordur.

4. Projenin Çalıştırılması

Projenin çalıştırılması için bilgisayarda Python 3 kurulu olmalıdır.
Proje GitHub üzerinden bilgisayara indirilir.
Proje klasörü açılır.
Komut İstemi (CMD) üzerinden proje klasörüne gidilir.

Aşağıdaki komut çalıştırılır:
python wav_analiz.py ornek_sinyal.wav
Program WAV dosyasının teknik özelliklerini okuyarak ekrana yazdırır.Kodun çalışması için ayrıca bir Python paketi yüklenmesine gerek yoktur. Çünkü kullanılan wave modülü Python standart kütüphanesinde bulunmaktadır.

5. Elde Edilen Sonuçlar

Örnek WAV dosyasının incelenmesi sonucunda aşağıdaki teknik değerlere ulaşılmıştır:
Özellik
Elde Edilen Değer
Dosya biçimi
WAV
Ses kodlama biçimi
PCM
Kanal sayısı
1 (Mono)

Örnekleme hızı
44100 Hz

Bit derinliği
16 bit

Bayt hızı
88200 bayt/s

Blok hizalaması
2 bayt

Ses süresi
3 saniye

Ses veri boyutu
264600 bayt

Dosya boyutu
264644 bayt

Elde edilen değerler matematiksel olarak kontrol edilmiştir. Örneğin 44100 Hz örnekleme hızı ve 16 bit bit derinliği kullanıldığında saniyelik veri miktarı 88200 bayt olmaktadır.
Üç saniyelik ses verisi için hesaplanan 264600 bayt değeri, ölçülen veri boyutuyla uyuşmaktadır.

6. Bulgular ve Çıkarımlar

Proje sonucunda aşağıdaki çıkarımlara ulaşılmıştır:
WAV dosyaları yalnızca ses verisinden oluşmaz. Dosyanın başında sesin nasıl yorumlanacağını belirleyen teknik bilgiler bulunur.
Örnekleme hızı arttıkça saniyede kaydedilen ses örneği sayısı artar. Bu durum ses verisinin boyutunu etkiler.
Bit derinliği, ses örneklerinin dijital ortamda hangi hassasiyetle temsil edildiğini belirler.
Kanal sayısı arttığında aynı örnekleme hızı ve bit derinliğinde dosyanın veri miktarı da artar.
Dosya uzantısının WAV olması tek başına dosyanın iç yapısını anlamak için yeterli değildir. Başlık alanlarının da incelenmesi gerekir.

7. Projenin Sınırlılıkları

Bu çalışma bazı sınırlılıklara sahiptir:
İnceleme yalnızca standart PCM WAV örneği üzerinden gerçekleştirilmiştir.
Farklı sıkıştırma biçimleri ve WAV alt türleri incelenmemiştir.
Ek metadata alanları detaylı olarak değerlendirilmemiştir.
Kullanılan ornek_sinyal.wav dosyası insan sesi değil, Python ile oluşturulmuş 440 Hz frekanslı sentetik test sinyalidir.
Bu nedenle mevcut sonuçlar kişisel bir ses kaydının özellikleri olarak değerlendirilemez.

8. Genel Değerlendirme ve Sonuç
Bu proje sayesinde WAV ses dosyalarının temel yapısı ve başlık alanlarının işlevleri incelenmiştir.
Python kullanılarak ses dosyasının teknik özelliklerinin okunabileceği gösterilmiş, elde edilen değerler matematiksel hesaplamalarla karşılaştırılmıştır.
Çalışma sonucunda örnekleme hızı, bit derinliği ve kanal sayısının dijital ses dosyalarının boyutu ve yapısı üzerinde önemli etkileri olduğu görülmüştür.
Sonuç olarak WAV dosyalarının yalnızca bir ses formatı olmadığı, aynı zamanda sesin dijital ortamda nasıl saklandığını belirleyen teknik bir yapıya sahip olduğu anlaşılmıştır.

10. Kaynaklar
Microsoft ve IBM, Multimedia Programming Interface and Data Specifications 1.0 (RIFF/WAVE).
Python Software Foundation, Python Wave Module Documentation. https://docs.python.org/3/library/wave.html
Audacity, Official Documentation. https://manual.audacityteam.org/
HxD Hex Editor, Official Website. https://mh-nexus.de/en/hxd/



