# Hareketli Masaüstü Mikrofon Tutacağı

Masaya sıkıştırılabilen, 3 mafsallı ve ayarlanabilir bir mikrofon standı. **Autodesk Inventor** ile 10 parça tek tek modellendi, montajda birleştirildi, malzemeler atandı ve çalışma prensibi animasyonla gösterildi.

![Mikrofon tutacağı, açık pozisyon](images/mic_open.jpg)

## Tasarım

Sistem masa kıskacına bağlı iki kol ve üç mafsaldan oluşuyor. Mikrofonun yönü, yüksekliği ve eğimi birbirinden bağımsız ayarlanabiliyor.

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

**Malzeme:** Kıskaç, mil, kollar ve bağlantı vidaları yüksek mukavemet için çelik; mikrofon haznesi ve sıkıştırma pabucu ağırlığı azaltmak için plastik olarak atandı.

## Kullanılan Inventor özellikleri

`Sketch`, `Extrude`, `Extrude Cut`, `Revolve`, `Thread`, `Fillet`, Assembly constraint ve joint'leri (dönmeye izin veren / sabitleyen), malzeme atama, **Presentation** ile animasyon.

## Dosyalar

| Yol | Açıklama |
|---|---|
| `cad/` | Inventor dosyaları: 10 parça (`.ipt`), montaj (`.iam`) ve sunum/animasyon (`.ipn`). Montajı açmak için hepsi aynı klasörde kalmalı |
| `media/` | Animasyon videoları (`.mp4` ve orijinal `.wmv`) |
| `rapor/` | Proje raporu (PDF ve DOCX) |

[İlk animasyon](media/mic_animasyon_1.mp4) · [İkinci animasyon](media/mic_animasyon_2.mp4) · [Proje raporu (PDF)](rapor/Final%20Proje%20Raporu.pdf)

## Geliştirme fikirleri

- Kolların dengede kalması için yay mekanizması
- Mikrofon kablosu için kablo düzenleme klipsleri

## Ders

Bilgisayar Destekli Çizim, Bursa Uludağ Üniversitesi TBMYO, Robotik ve Yapay Zeka (Nisan 2026).

**Gereksinim:** Dosyaları açmak için Autodesk Inventor gerekir (öğrenci lisansı ücretsiz).
