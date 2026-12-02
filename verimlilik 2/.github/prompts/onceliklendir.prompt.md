---
description: Gelen kutusunu işle. Puanla, iş listesine taşı.
---

Gelen kutusunu işliyoruz.

1. `worklog/gelen-kutusu.md` ve `worklog/is-listesi.md` dosyalarını oku.
2. Gelen kutusundaki her iş için karar ver:
   - **2 dk'dan kısa:** "Hemen yap" olarak işaretle
   - **Başkasından bir şey beklemeyi gerektiriyor:** bekleyenler için öner
   - **Gereksiz / tekrar / başkasının işi:** "Sil veya devret" öner
   - **Kural dışı mı?** Prod sorunu, regülasyon/denetim, güvenlik veya yöneticinin "bugün" dediği bir işse en üste al
   - **Diğerleri:** aşağıdaki ölçeğe göre puanla

### Puanlama ölçeği
| Kriter | 1 | 3 | 5 |
|---|---|---|---|
| Etki (×3) | Sadece benim işimi kolaylaştırır | Ekibi veya bir süreci etkiler | Müşteri, gelir, risk veya birden fazla ekip |
| Aciliyet (×2) | Deadline yok / 1 ay+ | Bu hafta | Bugün-yarın |
| Bağımlılık (×2) | Kimse beklemiyor | 1 kişi bekliyor | Ekip veya süreç bende tıkalı |
| Efor (6−puan) | < 30 dk | Yarım gün | 2 gün+ |

PUAN = Etki×3 + Aciliyet×2 + Bağımlılık×2 + (6 − Efor)

3. Bana önce **tablo halinde öneri** göster: İş | Karar | E | A | B | Ef | Puan | Kısa gerekçe
   - Bilgi eksikse (deadline, kimin beklediği) puan uydurma, **soru sor**.
4. **Onayımı bekle.** Düzeltmelerimi uygula.
5. Onaydan sonra:
   - Puanlı işleri `is-listesi.md`'ye ekle, tüm listeyi puana göre yeniden sırala
   - Bekleyenleri `bekleyenler.md`'ye ekle (takip tarihi önerisi: 2 iş günü sonra)
   - İşlenen satırları `gelen-kutusu.md`'den sil
6. Son olarak tek satırda uyar: is-listesinde 30+ puanlı kaç iş var, bu hafta kapasiteye sığıyor mu?
