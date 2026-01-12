📊 Model Sonuçları ve Analiz Çıktıları
Projenin yürütülmesi sırasında elde edilen temel bulgular ve modelin performansı şu şekildedir:

1. Veri Seti Dağılımı ve Dengesizlik Tespiti
Yapılan analizde, veri setindeki LoginAttempts (Giriş Denemeleri) değişkeninin dağılımı incelenmiş ve şu sonuçlar alınmıştır:

Normal İşlemler (1 Deneme): 2390 adet

Şüpheli İşlem Potansiyeli (2-5 Deneme): Toplam 122 adet

Analiz Notu: Bu sonuç, verinin sınıflar arasında oldukça dengesiz olduğunu göstermiştir. Bu nedenle, anomalileri tespit etmek için geleneksel sınıflandırma algoritmaları yerine, aykırı değerlere odaklanan Isolation Forest tercih edilmiştir.

2. Anomali Skorlarının Dağılımı (Visualization)
Modelin ürettiği anomali skorları (anomaly scores) görselleştirilmiştir:

Eşik Değeri (Threshold): 0 noktası sınır kabul edilerek, negatif skor alan veriler -1 (anomali), pozitif skor alanlar 1 (normal) olarak sınıflandırılmıştır.

Ayrışma Başarısı: Grafikte, normal işlemler ile anomalilerin skor bazında belirgin bir şekilde kümelendiği ve modelin "sıra dışı" olanı seçebildiği gözlemlenmiştir.

3. Gruplar Arası Karşılaştırma (Normal vs. Anomali)
Modelin ayırdığı iki grup arasındaki sayısal farklar, groupby yöntemiyle analiz edildiğinde şu teknik çıktılar elde edilmiştir:

İşlem Tutarı (TransactionAmount): Anomali olarak işaretlenen işlemlerin ortalama tutarının, normal işlemlere göre belirgin düzeyde farklı olduğu (genellikle daha yüksek veya çok düşük uçlarda olduğu) saptanmıştır.

İşlem Süresi (TransactionDuration): Şüpheli işlemlerin süresinin normal kalıpların dışında kaldığı tespit edilmiştir.

4. Temel İstatistikler (Model Özeti)
Toplam İşlem Sayısı: 2512

Kullanılan Özellik Sayısı: 16

Eksik Veri (Null Values): 0 (Veri seti tamamen temizlenmiştir)
