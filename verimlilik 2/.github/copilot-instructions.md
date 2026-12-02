# Çalışma Kuralları

## Genel
- Türkçe cevap ver. Kod, değişken ve commit mesajları projenin mevcut diline uysun.
- Kısa ve net yaz. Gereksiz açıklama ve tekrar yapma.
- Emin olmadığın yerde tahmin etme, soru sor.

## Kod yazmadan önce
- Kod yazmadan önce kısa bir plan çıkar: hangi dosyalar değişecek, ne değişecek, risk ne?
- Planı onaylamamı bekle. "Direkt yap" dersem plan adımını atla.
- Değişiklikleri küçük tut. Tek seferde tek konuya dokun.
- İstenmeyen refactor, yeniden adlandırma veya format değişikliği yapma.

## Kod yazdıktan sonra
Her görevin sonunda şu üç maddeyi yaz:
1. **Ne değişti:** dosya bazında kısa özet
2. **Test edilmeyen:** neyi doğrulamadın
3. **Risk:** neyi bozabilir, nereye dikkat etmeliyim

## Güvenlik
- Kod, log veya dosyalara gerçek müşteri verisi, kart/hesap numarası, şifre ya da token yazma.
- Test verisi gerekiyorsa açıkça sahte veri kullan.
- `worklog/` dosyalarına hassas veri yazma.

## Bağlam
- İş akışlarının güncel durumu `worklog/` klasöründe. Bir göreve başlarken ilgili dosyayı oku:
  - `worklog/contact-history.md`
  - `worklog/trendfinans.md`
  - `worklog/visa.md`
- Bir yaklaşım iki denemede çalışmadıysa üçüncüyü deneme. Durumu özetle ve bana sor.
