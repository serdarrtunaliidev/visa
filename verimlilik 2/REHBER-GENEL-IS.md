# Genel İş Yönetimi Rehberi: Önceliklendirme, Programlama, Takip

> Kodlama dışındaki her şey için: talepler, toplantılar, mailler, onaylar, raporlar, takipler.
> Aynı `worklog/` klasöründe çalışır, Copilot agent'ı bu dosyaları okur ve günceller.

---

## Sistemin özeti: 4 dosya, 1 akış

```
Gelen her şey  →  gelen-kutusu.md  →  /onceliklendir  →  is-listesi.md  →  /gunbasi  →  günün planı
                                                              ↓
                                     Başkasını bekliyorsan → bekleyenler.md → /takip
```

| Dosya | Ne işe yarar |
|---|---|
| `worklog/gelen-kutusu.md` | Aklına gelen, sana söylenen, mailde gördüğün **her şey** önce buraya düşer. Düşünmeden yaz. |
| `worklog/is-listesi.md` | Puanlanmış, sıralanmış tüm işler. Tek doğru kaynak burası. |
| `worklog/bekleyenler.md` | Başkasından beklediğin her şey: kim, ne, ne zamandan beri. |
| `worklog/gunluk/*.md` | Günün planı ve kapanışı (önceki pakette var). |

**Altın kural:** Bir iş bu dosyalardan birinde yoksa, unutulmaya mahkumdur. Kafanda tutma, yaz.

---

## 1. Yakalama: hiçbir şey kafada kalmaz

Gün içinde bir iş geldiğinde (toplantıda söylendi, Teams'ten yazıldı, mailde gördün, aklına geldi):

- Hemen `gelen-kutusu.md`'ye **tek satır** yaz. Ya da Copilot'a `/yakala <ne olduğu>` de.
- O an puanlama, düşünme, planlama yapma. Sadece yaz ve işine dön.
- **İstisna, 2 dakika kuralı:** 2 dakikadan kısa sürecekse (kısa cevap, onay tıklaması) hemen yap, yazma.

Bu, unutkanlığın 1 numaralı çözümü. Beynin hatırlamak için değil düşünmek için.

---

## 2. Önceliklendirme: işlerin ağırlığını neye göre seçeceksin?

### Adım A: Önce "kural dışı" işleri ayır

Bu işler puanlanmaz, **doğrudan en üste** çıkar:

| Kural dışı iş | Neden |
|---|---|
| 🔴 Canlı ortam (prod) sorunu / müşteriyi etkileyen arıza | Her dakika maliyet |
| 🔴 Regülasyon / denetim / uyum (BDDK, iç denetim, güvenlik bulgusu) | Ceza ve itibar riski, deadline esnemez |
| 🔴 Güvenlik açığı / veri sızıntısı şüphesi | Etkisi sınırsız |
| 🔴 Yöneticinin "bugün bitmeli" dediği iş | Bağlam onda olabilir. Emin değilsen sor |

### Adım B: Kalan her işi 4 kritere göre puanla

| Kriter | Ağırlık | 1 puan | 3 puan | 5 puan |
|---|---|---|---|---|
| **Etki**: bittiğinde ne değişir? | ×3 | Sadece benim işimi kolaylaştırır | Ekibi veya bir süreci etkiler | Müşteriyi, geliri, riski veya birden fazla ekibi etkiler |
| **Aciliyet**: deadline ne zaman? | ×2 | Deadline yok / 1 ay+ | Bu hafta | Bugün-yarın |
| **Bağımlılık**: biri beni bekliyor mu? | ×2 | Kimse beklemiyor | 1 kişi bekliyor, işi yavaşlıyor | Bir ekip veya süreç tamamen bende tıkalı |
| **Efor**: ne kadar sürer? | (6 − puan) | 1 = < 30 dk | 3 = yarım gün | 5 = 2 gün+ |

```
PUAN = Etki×3 + Aciliyet×2 + Bağımlılık×2 + (6 − Efor)
En düşük: 8   ·   En yüksek: 40
```

| Puan | Ne yap |
|---|---|
| **30+** | Bugün/yarın. Günün önceliklerinden biri |
| **20–29** | Bu hafta. Bloklara yerleştir |
| **13–19** | Haftalık planda bak. Boş vakitte ya da toplu yap |
| **≤12** | Sorgula: Gerçekten gerekli mi? Devredilebilir mi? Silinebilir mi? |

### Neden bu ağırlıklar?
- **Etki ×3:** Önemli olanı acil olanın önüne koymak için. Yoksa gün hep küçük yangınlarla geçer.
- **Bağımlılık ×2:** Seni bekleyen birinin işi, senin tek bir saatinden daha pahalıdır. Başkasının önünü açmak en kaldıraçlı iştir.
- **Efor ters:** Eşit puanlı iki işten kısa olan önce. Hızlı kazanım iş listesini küçültür ve motivasyon verir.

### Adım C: Puanı agent'a hesaplat, kararı sen ver
`/onceliklendir` komutu gelen kutusunu okur, her işe puan önerir ve gerekçesini yazar. **Sen puanları düzeltirsin.** Bağlamı (yöneticinin önceliği, politika) agent bilemez. Agent'ın işi tutarlılığı sağlamak, karar senin.

---

## 3. Programlama: kapasiteni bil

### Gerçekçi gün
- 8 saatlik mesainin **en fazla ~4,5 saati** derin iş (3 × 90 dk blok). Gerisi toplantı, mesaj, kesinti.
- **Günde en fazla 3 öncelik.** 4. iş "bonus"tur, plana yazılmaz.
- Takvimde **%20 boşluk** bırak. Hiçbir gün plana göre gitmez.

### Günün şekli (örnek)
| Saat | Ne |
|---|---|
| 09:00–09:15 | `/gunbasi` + mesajlara ilk bakış (sadece acil var mı) |
| 09:15–10:45 | **Blok 1:** en zor / en yüksek puanlı iş |
| 10:45–11:15 | Mesajlar, kısa işler, `/takip` |
| 11:15–12:30 | **Blok 2** |
| 13:30–14:00 | Mesajlar + toplu kısa işler (2-5 dk'lık işler birikti ise) |
| 14:00–15:30 | **Blok 3** (ya da toplantılar) |
| 15:30–17:00 | Toplantılar, koordinasyon, gelen kutusunu işleme |
| 17:00–17:15 | `/gunsonu` |

### Toplu işleme (batching)
- **Mail/Teams:** Günde 3–4 kez belirli saatlerde bak. Sürekli açık tutma.
- **Kısa işler (2–15 dk):** Biriktir, günde 1 kez 30 dk'lık blokta hepsini bitir.
- **Benzer işler yan yana:** Tüm onaylar bir arada, tüm raporlar bir arada.

### Haftalık programlama (Pazartesi sabahı, 20 dk)
`/haftaplani` çalıştır:
1. Haftanın en fazla **3 hedefi** belirlenir (bitince "bu hafta iyiydi" diyeceğin şeyler).
2. Takvimdeki toplantılar düşülür, kalan blok sayısı hesaplanır.
3. Yüksek puanlı işler bloklara dağıtılır. Sığmayanlar **açıkça** gelecek haftaya atılır.

---

## 4. Takip: hiçbir şey arada kaybolmaz

### Bekleyenler listesi
Birine bir şey sorduğunda, bir onay istediğinde ya da bir iş devrettiğinde **hemen** `bekleyenler.md`'ye ekle:

```
- [ ] Ahmet (Güvenlik): firewall onayı · istendi: 03.12 · takip: 05.12 · neden lazım: Visa test ortamı
```

### Takip kuralları
| Durum | Ne yap |
|---|---|
| Takip tarihi geldi, cevap yok | Kibarca hatırlat (agent taslak yazar) |
| 2. hatırlatmadan sonra da cevap yok | Kanal değiştir: telefon / yüz yüze / toplantıda sor |
| 3. kez de sonuç yok ve işin tıkanıyor | Yöneticine bildir: "X'ten Y bekliyorum, Z işi bu yüzden duruyor" |

`/takip` komutu her gün takip tarihi gelenleri listeler ve hatırlatma mesajı taslaklarını hazırlar.

---

## 5. Toplantılar: her toplantı aksiyonla biter

Toplantı biter bitmez (5 dk, sonraya bırakma):
1. Aldığın notları (kısa, dağınık olabilir) Copilot'a yapıştır ve `/toplanti` de.
2. Agent şunları çıkarır:
   - **Bana düşen aksiyonlar** → gelen kutusuna
   - **Başkalarına düşenler (ben takip etmeliyim)** → bekleyenlere
   - **Alınan kararlar** → ilgili iş akışı dosyasına
3. Gerekirse katılımcılara gidecek kısa özet maili taslağını da yazar.

> ⚠️ Toplantı notlarına müşteri adı, hesap bilgisi gibi kişisel veri yazma. Gerekirse "Müşteri A" gibi kısalt.

---

## 6. Yeni iş geldiğinde: hayır demeyi veya pazarlığı öğren

Mevcut listen doluyken yeni bir iş geldiğinde `/yeni-is-geldi` kullan:
1. Agent yeni işi puanlar ve mevcut listeyle kıyaslar.
2. Listeye girerse **neyin kayacağını** gösterir.
3. Gerekirse yöneticine/talep sahibine gidecek mesajı hazırlar:
   > "Bu işi alabilirim. Şu an X ve Y üzerindeyim. Bunu öne alırsam X'in teslimi perşembeden pazartesiye kayar. Hangisi önce olsun?"

Bu cümle "hayır" demekten çok daha etkilidir. Kararı, bağlamı olan kişiye bırakırsın.

---

## 7. Komutlar: hızlı başvuru

| Komut | Ne zaman | Ne yapar |
|---|---|---|
| `/yakala <iş>` | Gün içinde, iş geldiği an | Gelen kutusuna tek satır ekler |
| `/onceliklendir` | Günde 1 kez (öğleden sonra) | Gelen kutusunu boşaltır, puanlar, is-listesine taşır |
| `/gunbasi` | Sabah | İş listesi + bekleyenler + worklog'dan günün planı |
| `/takip` | Günde 1 kez | Vadesi gelen bekleyenler + hatırlatma taslakları |
| `/toplanti` | Her toplantıdan sonra | Notlardan aksiyon, karar, takip çıkarır |
| `/yeni-is-geldi <iş>` | Plan dışı talep gelince | Puanlar, neyin kayacağını gösterir, mesaj taslağı yazar |
| `/haftaplani` | Pazartesi sabah | Haftanın 3 hedefi + blok dağılımı |
| `/gunsonu` | Akşam | Günü kapatır |
| `/haftalik` | Cuma | Değerlendirme |

---

## 8. Kurulum (5 dk)

1. Zip'teki yeni dosyaları önceki kurulumun üzerine kopyala:
   - `worklog/gelen-kutusu.md`, `worklog/is-listesi.md`, `worklog/bekleyenler.md`
   - `.github/prompts/` altındaki yeni komutlar (`yakala`, `onceliklendir`, `takip`, `toplanti`, `yeni-is-geldi`, `haftaplani`)
   - Güncellenmiş `gunbasi.prompt.md` (artık iş listesini ve bekleyenleri de okuyor)
2. `worklog/` zaten git'ten gizli. Yeni dosyalar da otomatik olarak gizli kalır.
3. **İlk gün:** Aklındaki tüm açık işleri, sözleri, bekleyenleri 15 dakikada gelen kutusuna dök (sırası önemsiz). Sonra `/onceliklendir` çalıştır.

Bu ilk "beyin boşaltma" seansı tek başına bile rahatlatır. Unuttuğundan korktuğun şeylerin çoğu ortaya çıkar.

---

## 9. Sistemi bozan 5 hata

1. **Gelen kutusunu işlememek.** Yakalamak yetmez, günde 1 kez `/onceliklendir` şart. Yoksa gelen kutusu yeni bir çöplüğe döner.
2. **Her işi "acil" puanlamak.** Her şey 5 ise hiçbir şey 5 değildir. Puanları dürüst ver.
3. **Günde 3'ten fazla öncelik yazmak.** Bitmeyen plan motivasyonu öldürür.
4. **Bekleyenleri yazmamak.** "Ben hatırlarım" diye düşündüğün takip, en çok unutulandır.
5. **Agent'ın puanını sorgusuz kabul etmek.** Agent tutarlılık sağlar ama kurum içi siyaseti, yöneticinin gerçek önceliğini bilmez.
