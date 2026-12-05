# Kronik Böbrek Hastalığının Sınıflandırılması

Bu projede, klinik ölçümlerden yararlanarak kronik böbrek hastalığı olan ve olmayan bireyleri ayırt etmek için iki model karşılaştırıldı: karar ağacı ve çok katmanlı algılayıcı (MLP).

📓 [Analiz defterini incele](./Kronik_Böbrek_Hastalığı_Sınıflandırması.ipynb) · 📊 [Proje sunumunu aç](./Kronik_Bobrek_Hastaligi_Yeni_Sunum.pptx) · [Veri seti (Kaggle)](https://www.kaggle.com/datasets/mansoordaku/ckdisease)

## Veriden modele

| Aşama | Yapılan çalışma |
|---|---|
| Veri hazırlama | 400 kayıt eğitim, doğrulama ve test kümelerine ayrıldı. Eksik değerler eğitim kümesinden hesaplanan medyan ve mod ile dolduruldu. |
| Keşifsel analiz | Hemoglobin ve serum kreatinin dağılımları iki grup arasında karşılaştırıldı. Hemoglobin ile hematokrit arasındaki ilişki incelendi. |
| Modelleme | Referans model olarak bir karar ağacı eğitildi. MLP için doğrulama kaybının en düşük olduğu eğitim dönemi seçildi. |
| Değerlendirme | İki model aynı 80 test kaydında karşılaştırıldı. Karışıklık matrisleri üzerinden kaç hastalık vakasının gözden kaçtığı incelendi. |

## Analizden bir bulgu

Eğitim kümesinde hemoglobin ölçümü bulunan kayıtlarda medyan değer, kronik böbrek hastalığı olan grupta **10,9**, diğer grupta **15,4** idi. İki grubun dağılımları kısmen örtüşüyordu.

**Hazırlayan:** Hashem Algoami  
Akdeniz Üniversitesi · Biyomedikal Mühendisliği Yüksek Lisans Programı
