# Karar Ağacı ile Kronik Böbrek Hastalığının Sınıflandırılması

Bu projede iki soruyu inceledim: Bir karar ağacı, klinik ölçümlerden yararlanarak kronik böbrek hastalığı (KBH) olan ve olmayan bireyleri ne kadar doğru sınıflandırabiliyor? Ağaç bu ayrımı yaparken en çok hangi değişkenlerden yararlanıyor?

[Colab defterini incele](./Kronik_Böbrek_Hastalığı_Sınıflandırması.ipynb) · [Proje sunumunu indir](./Kronik_Bobrek_Hastaligi_Yeni_Sunum.pptx) · [Veri setine ulaş](https://www.kaggle.com/datasets/mansoordaku/ckdisease)

## Veri seti ve analiz

Veri seti 400 kayıt ve 24 girdi değişkeni içeriyor. Kayıtların 250’si KBH olan, 150’si ise KBH olmayan bireylere ait.

- **Keşifsel analiz:** Klinik ölçümlerin dağılımlarını ve kategorik değişkenlerin sınıf içindeki oranlarını karşılaştırdım. Eksik verileri hastalık durumuna göre inceledim. Olası aykırı değerleri kutu grafikleri ve çeyrekler arası açıklık (IQR) yöntemiyle belirledim.
- **Değişkenler arasındaki ilişkiler:** Hemoglobin ile hematokrit arasındaki Pearson korelasyonu KBH grubunda 0,949, KBH olmayan grupta ise 0,040 idi.
- **Ön işleme:** Sayısal değişkenlerdeki eksikleri aynı sütunda gözlenen değerlerden rastgele örnekleyerek doldurdum. Alyuvar ve irin hücresi değişkenlerine de bu yöntemi uyguladım. Diğer kategorik değişkenlerde en sık görülen değeri kullandım ve kategorileri sayısal olarak kodladım.
- **Modelleme:** 280 kayıtla bir karar ağacı eğittim ve kalan 120 kayıtta tahminlerini değerlendirdim. Ardından ağacın dallanma yapısını görselleştirip değişken önemlerini inceledim.

## Test sonuçları

| Gerçek sınıf | KBH yok tahmini | KBH var tahmini |
|---|---:|---:|
| KBH yok | 43 | 1 |
| KBH var | 1 | 75 |

Model, 120 test kaydının 118’ini doğru sınıflandırdı (**%98,33 doğruluk**). KBH olan 76 bireyden biri gözden kaçtı. KBH olmayan 44 bireyden biri ise KBH olarak sınıflandırıldı.

Eğitilen ağaçta en yüksek değişken önemine **hemoglobin (%61,2)** sahipti. Onu **idrar özgül ağırlığı (%24,3)** ve **albümin (%7,2)** izledi.

**Yöntemsel sınırlılık:** Eksik değerleri eğitim ve test ayrımından önce, tüm veri setini kullanarak doldurdum. Bu nedenle test sonuçları ön işleme aşamasından etkilenmiş olabilir.

## Colab’da çalıştırma

1. Veri setini ZIP biçiminde indirin. Arşiv `kidney_disease.csv` dosyasını içermelidir.
2. ZIP dosyasını Google Drive’a yükleyin ve Colab’da Drive’ı bağlayın.
3. Defterin ikinci adımındaki `zip_path` değerini kendi dosya yolunuza göre güncelleyin ve hücreleri sırayla çalıştırın.

**Hazırlayan:** Hashem Algoami  
Akdeniz Üniversitesi · Biyomedikal Mühendisliği Yüksek Lisans Programı
