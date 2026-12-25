# Masaya takılan mikrofon kolu

Bilgisayar Destekli Çizim dersinde masaya bir kıskaçla tutturulan mikrofon kolu tasarladım. Autodesk Inventor’da 10 parçayı ayrı ayrı çizdim. Sonra bunları montaj dosyasında birleştirip kolun hareketini iki animasyonda gösterdim.

![Mikrofon tutacağı, açık pozisyon](images/mic_open.jpg)

[İlk animasyon](media/mic_animasyon_1.mp4) · [İkinci animasyon](media/mic_animasyon_2.mp4) · [Proje raporu (PDF)](rapor/Final%20Proje%20Raporu.pdf)

## Neden üç mafsal kullandım?

Mikrofonu yukarı kaldırdıktan sonra açısını da ayarlayabilmek istedim. Kolu masaya bağladığım noktada sağa sola dönebiliyor. Ortadaki mafsalla yüksekliği, en uçtakiyle mikrofonun eğimini ayarlıyorum.

| Hareket | Nerede | Ne sağlıyor |
|---|---|---|
| Alt mafsal | Masa kıskacı ile alt kollar arası | Sağa-sola yönlendirme |
| Orta mafsal | Alt ve üst kollar arası | Kolu açıp kapama, yükseklik ayarı |
| Uç mafsal | Üst kol ile mikrofon haznesi arası | Eğim açısı |

| Kapalı | Yarı açık | Açık |
|---|---|---|
| ![](images/mic_closed.jpg) | ![](images/mic_half.jpg) | ![](images/mic_open.jpg) |

## Parçalar

![Parçalar](images/mic_parts.jpg)

| # | Parça | Ana ölçüler |
|---|---|---|
| 1 | Masa kıskacı | 50 × 60 mm, Ø15 mm delik |
| 2 | Sıkıştırma vidası | Ø14 × 75 mm, baş Ø20 mm |
| 3 | Sıkıştırma pabucu | Temas yüzeyini artırıp masayı korur |
| 4 | Alt bağlantı mili | 30 × 30 mm gövde, Ø15 mm mil |
| 5 | Alt ana kollar | 300 × 20 × 10 mm, Ø6 mm delikler |
| 6 | Orta mafsal | 40 × 18 × 20 mm, fillet'li |
| 7 | Üst ana kollar | 300 × 20 × 10 mm, Ø6 mm delikler |
| 8 | Bağlantı vidası | Altıgen baş, Ø6 × 38 mm |
| 9 | Mikrofon haznesi | Dış Ø46, iç Ø40, yükseklik 50 mm |
| 10 | Uç mafsal | 20 × 30 mm gövde, Ø6 mm delik |

Modelde kıskaç, mil, kollar ve bağlantı vidaları için çelik seçtim. Mikrofon haznesiyle sıkıştırma pabucuna da plastik malzeme atadım.

## Montajı nasıl yaptım?

Parçaları çizerken `Sketch`, `Extrude`, `Extrude Cut`, `Revolve`, `Thread` ve `Fillet` kullandım. Montajda hangi bağlantıların sabit kalacağını ve hangilerinin döneceğini belirledim. Animasyonları Inventor’ın `Presentation` bölümünde hazırladım.

## Dosyalar

| Yol | Açıklama |
|---|---|
| `cad/` | Inventor dosyaları: 10 parça (`.ipt`), montaj (`.iam`) ve sunum/animasyon (`.ipn`). Montajı açmak için hepsi aynı klasörde kalmalı |
| `media/` | Animasyon videoları (`.mp4` ve orijinal `.wmv`) |
| `rapor/` | Proje raporu (PDF ve DOCX) |

Montajı açmak için Autodesk Inventor gerekiyor. Sadece hareketi görmek istersen yukarıdaki MP4 dosyalarını indirebilirsin.

## Bir sonraki çizimde neyi değiştirirdim?

Kolların dengede kalması için bir yay mekanizması denemek ve kabloyu kol boyunca tutacak klipsler eklemek isterim.

## Ders

Bilgisayar Destekli Çizim, Bursa Uludağ Üniversitesi TBMYO, Robotik ve Yapay Zekâ (Nisan 2026).
