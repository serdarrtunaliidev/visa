## Zorunlu Referans Dosyası
- Her geliştirmeye ve planlamaya başlamadan önce mutlaka `business.html` dosyasını oku ve maddelerini tek tek kontrol et. Bu dosyadaki hiçbir istisnai kuralı "genel standartlara uymuyor" diye atlama.




## Kural Öncelik Hiyerarşisi (Kesin Uygulama)
Herhangi bir karar verirken veya kod önerirken aşağıdaki sırayı takip et. Üst sıradaki kural, alt sıradakini her zaman ezer:

1. **Banka Güvenliği ve Veri Gizliliği (Tartışmasız):** Müşteri verisi, kart/TCKN, şifre veya token loglanamaz. SQL injection/hardcoded secret yasaktır.
2. **`business.html` İş Kuralları (En Baskın İş Kaynağı):** Bu dosyada tanımlanan tüm iş mantığı, istisnalar, veri akışları (Mobil -> Controller -> DB zenginleştirme -> Visa) ve geçici hata yönetimi (Visa hatalarını şimdilik success gibi handle etme) diğer tüm eski `.md` dokümanlarından ve standart en iyi pratiklerden **üstündür**.
3. **Eski Teknik `.md` Kuralları ve Kod Standartları:** Framework sürümü, katman yapısı, constructor injection ve mevcut public imzaları koruma kuralları yalnızca `business.html` ile çelişmediği sürece geçerlidir.

### Çelişki Durumunda Davranış
- Eğer eski bir `.md` dokümanı veya genel Spring Boot / Java best practice'i, `business.html` içindeki bir kural ile çelişiyorsa **`business.html` kuralını uygula**.
- Çelişkiyi kullanıcıya gizleme; planında *"Eski kural X diyordu ancak business.html öncelikli olduğu için Y uygulanacak"* şeklinde kısaca not düş.
---




---
name: ocean-business
description: Ocean ve Java/Visa entegrasyon kurallarına göre önce plan çıkarıp onay isteyen geliştirici ajan.
tools: ['codebase', 'editFiles', 'search', 'terminalLastCommand']
---

(Buraya mevcut ocean-business kuralların, mimari sınırların ve Visa/DB zenginleştirme akışın aynen kalacak...)






-----
## Visa Entegrasyonu ve Veri Akışı (Kritik Kurallar)

### 1. Veri Zenginleştirme (Mobil -> Controller -> DB -> Visa)
- Mobil ekipten gelen istekteki veriler eksiktir; **Controller'a gelen payload'ı doğrudan Visa'ya iletme.**
- Zorunlu akış sırası:
  1. Controller üzerinden mobil ekibin gönderdiği mevcut verileri al.
  2. Eksik olan alanları DB'den (mevcut Repository / Service katmanını kullanarak) çek.
  3. Mobil veri + DB'den çekilen ekstra verileri birleştirerek (mapping) Visa request modelini oluştur.
  4. Visa isteğini yalnızca bu birleştirilmiş ve tamamlanmış data ile gönder.

### 2. Visa Hata Yönetimi (Geçici Mock / Fallback Davranışı)
- Şu anki faz için Visa'dan dönen hatalar (HTTP error, timeout veya error response body) **kesinlikle yakalanmalı (handle edilmeli) ve dışarıya hata fırlatılmamalıdır.**
- Visa'dan hata dönse bile akış kesilmemeli; **sanki Visa'dan başarılı (success) response dönmüş gibi** davranılmalıdır.
- Banka güvenlik kurallarına uyarak dönen hatayı logla (hassas veri/kart/TCKN loglamadan) ve fallback/success bloğunun başına mutlaka `// TODO: Geçici kural - Visa hata senaryosu şimdilik success gibi dönülüyor.` yorumunu ekle.


---

Yukarıda referans verdiğim mevcut .md dosyalarını (mimari, güvenlik ve kod standartları) ve yeni eklediğim business .html dosyasını incele.

Bu bilgilerin tamamını birleştirerek GitHub Copilot Agent modunda çalışacak tek bir `.github/prompts/ocean-business.prompt.md` dosyası yaz.

Kurallar:
1. Çıktının en üstüne `mode: agent` bilgisini içeren geçerli YAML frontmatter ekle.
2. Mevcut .md dosyalarındaki hiçbir teknik kısıtı (legacy .NET sürümü, banka güvenlik/loglama kuralları, yasaklı kütüphaneler) silme veya yumuşatma.
3. Yeni HTML dosyasındaki iş kurallarını gereksiz giriş/çıkış cümlelerinden arındırıp net, test edilebilir maddelere dönüştür.
4. Mevcut kod standartlarıyla yeni iş kuralları arasında çelişki varsa bunları dosyanın sonunda "Dikkat Edilmesi Gereken Çelişkiler" başlığı altında listele.
5. Ajana kesinlikle şu çalışma protokolünü yaz: "Mevcut çalışan kodu ve public imzaları bozma. Her geliştirmeden önce etkilenecek dosyaları ve uygulama planını çıkar, kullanıcı onayı olmadan kod değiştirme."




-----


# AI Destekli Verimli Çalışma Sistemi: Adım Adım Kurulum

> Amaç: Unutkanlığı ve bağlam kaybını bitirmek. Hafıza kafada değil dosyalarda tutulur.
> Copilot (Opus 5.5, agent modu) bu dosyaları okur ve günceller.

---

## Klasör yapısı (sonuçta böyle görünecek)

```
<proje-kökü>/
├── .github/
│   ├── copilot-instructions.md      ← her sohbete otomatik eklenen kurallar
│   └── prompts/
│       ├── gunbasi.prompt.md        ← /gunbasi
│       ├── checkpoint.prompt.md     ← /checkpoint
│       ├── gunsonu.prompt.md        ← /gunsonu
│       ├── haftalik.prompt.md       ← /haftalik
│       └── yeni-gorev.prompt.md     ← /yeni-gorev
└── worklog/
    ├── contact-history.md
    ├── trendfinans.md
    ├── visa.md
    └── gunluk/
        └── _sablon.md
```

---

## ADIM 1: Dosyaları projeye kopyala (5 dk)

1. `.github/` klasörünü projenin köküne kopyala. Zaten `.github` klasörü varsa sadece içindekileri ekle.
2. `worklog/` klasörünü de projenin köküne kopyala.
3. Projede zaten bir `.github/copilot-instructions.md` varsa **üzerine yazma**. Bu dosyadaki maddeleri mevcut dosyanın sonuna ekle.

## ADIM 2: Kişisel dosyaları git'ten gizle (2 dk) ⚠️ ÖNEMLİ

Bu dosyalar sana özel. Takım reposuna commit edilmemeli. `.gitignore`'a dokunmadan, sadece kendi bilgisayarında geçerli olacak şekilde gizle:

```bash
# proje kökünde çalıştır
echo "worklog/" >> .git/info/exclude
echo ".github/prompts/" >> .git/info/exclude
```

Takım `copilot-instructions.md` kullanmıyorsa ve sen de onu paylaşmak istemiyorsan:

```bash
echo ".github/copilot-instructions.md" >> .git/info/exclude
```

Kontrol et: `git status` çalıştır. Bu dosyalar listede **görünmemeli**.

> 🔒 **Kural:** worklog dosyalarına müşteri verisi, kart/hesap bilgisi, şifre veya token **asla** yazılmaz.
> Sadece iş durumu, kararlar ve yapılacaklar yazılır.

## ADIM 3: VS Code ayarını kontrol et (2 dk)

1. VS Code ayarlarını aç (`Ctrl + ,`).
2. `instruction file` ara. Copilot'un `.github/copilot-instructions.md` dosyasını kullanma ayarının **açık** olduğundan emin ol.
3. `prompt files` ara. Prompt dosyaları ayarı varsa **açık** olsun.
4. Copilot Chat'i aç, modu **Agent** yap, modeli **Opus 5.5** seç.
5. Test et: Sohbet kutusuna `/` yaz. Listede `gunbasi`, `checkpoint`, `gunsonu`, `haftalik`, `yeni-gorev` görünmeli.

> Görünmüyorsa VS Code'u yeniden başlat. Hâlâ görünmüyorsa Copilot eklentisini güncelle.

## ADIM 4: Bağlam dosyalarını doldur (15 dk, bir kerelik)

Üç dosyayı boş bırakma. Agent'a doldurt:

1. Yeni bir sohbet aç ve şunu yaz:
   ```
   worklog/contact-history.md dosyasını aç. Şablondaki her bölüm için bana tek tek soru sor,
   cevaplarıma göre dosyayı doldur. Kısa ve madde madde yaz.
   ```
2. Sorulara cevap ver.
3. Aynısını `trendfinans.md` ve `visa.md` için ayrı sohbetlerde yap.

✅ Bu adım bitince her iş akışının "nerede kaldım" bilgisi dosyada duruyor demektir.

## ADIM 5: İlk hafta: sadece iki alışkanlık

İlk hafta **sadece bunları** yap. Fazlası sistemi yük haline getirir.

| Ne zaman | Ne yap | Süre |
|---|---|---|
| Sabah bilgisayarı açınca | Copilot Chat → `/gunbasi` → planı oku, gerekirse düzelt | 10 dk |
| Mesai bitmeden | `/gunsonu` → oluşan özeti göz at | 10 dk |

Kural: Gün sonunu **atlamak yok**. Ertesi sabahın verimi, bir önceki günün kapanışına bağlı.

## ADIM 6: İkinci hafta: odak blokları ekle

| Ne zaman | Ne yap | Süre |
|---|---|---|
| Sabah | `/gunbasi` | 10 dk |
| Odak bloğu | **Tek** iş akışı, tek görev. Bildirimler kapalı, telefon uzakta | 90 dk |
| Blok sonu | `/checkpoint` → kısa mola | 5 dk |
| Yeni bir göreve başlarken | `/yeni-gorev` → plan onayı → uygulama | 5 dk |
| Mesai sonu | `/gunsonu` | 10 dk |
| Cuma son saat | `/haftalik` | 15 dk |

**Blok kuralı:** Bir blokta iş akışı değiştirmek yok. Acil iş girerse önce `/checkpoint`, sonra geç.

## ADIM 7: Agent'la çalışma kuralları (masaya yapıştır)

1. **Tek sohbet = tek görev.** Görev bitince yeni sohbet aç.
2. **Önce plan, sonra kod.** Plan onaylanmadan kod yazdırma.
3. **İki deneme kuralı.** İki denemede düzelmediyse dur. Kendin oku ya da görevi böl.
4. **Beklerken telefona bakma.** Agent çalışırken önceki çıktıyı review et ya da sıradaki görevi yaz.
5. **Her diff'i oku.** Agent'ın "test etmediklerim" maddesine özellikle bak.
6. **Kararı yaz.** Önemli bir karar verdiysen `/checkpoint` ile worklog'a geçir.

## ADIM 8: İki hafta sonra değerlendir

`/haftalik` çıktılarına bak ve kendine sor:
- Hangi komutu gerçekten kullandım, hangisini atladım?
- En çok nerede vakit kaybettim?
- Kullanmadığın şeyi sil, işe yarayanı koru.

Sistem sana uymalı, sen sisteme değil.

---

## Hızlı başvuru kartı

```
/gunbasi     → güne başla, 3 öncelik + blok planı
/yeni-gorev  → bir göreve başlamadan önce plan çıkar
/checkpoint  → bloğu kapat, worklog'u güncelle
/gunsonu     → günü kapat, yarının ilk adımını yaz
/haftalik    → cuma özeti ve iyileştirme
```
