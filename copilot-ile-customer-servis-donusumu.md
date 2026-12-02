# Copilot ile Customer Servisi Dönüşümü (DTO + Feign Client)

Customer servisinin request/response DTO'larını ve Feign client'larını Copilot ile hızlı güncellemek için, işi küçük ve doğrulanabilir adımlara bölmek en verimli yoldur.

## 1. "Kaynak gerçek"i Copilot'a ver

Yeni customer servisinin sözleşmesi (OpenAPI/Swagger yaml-json ya da örnek JSON request/response) elindeyse bunu projeye bir dosya olarak koy (ör. `docs/customer-api.yaml`) ve Copilot Chat'te `#file` ile ekle. Copilot'un tahmin etmesini değil, bu sözleşmeye bakarak çalışmasını istersin.

## 2. DTO'ları üret / güncelle

Eski DTO'yu açıp yeni sözleşmeyi referans vererek:

```text
#file:CustomerRequestDto.java sınıfını #file:customer-api.yaml içindeki
CreateCustomerRequest şemasına göre güncelle. Alan adlarını ve tiplerini
şemaya uydur, @NotNull/@Size gibi validasyonları koru, kaldırılan alanları
listele. Lombok kullanımını mevcut stile göre bırak.
```

> **İpucu:** OpenAPI dosyan varsa DTO'ları elle değil `openapi-generator-maven-plugin` ile üretmek çok daha hızlı ve hatasız olabilir. Copilot'tan sadece mevcut koda uyarlamayı (mapper'lar vs.) iste.

## 3. Feign client'ı güncelle

```text
#file:CustomerClient.java Feign client'ını yeni API'ye göre güncelle:
endpoint path'leri, HTTP metodları, path/query parametreleri ve yeni DTO'lar
#file:customer-api.yaml ile birebir uyumlu olsun. Mevcut @FeignClient
konfigürasyonunu (name, url, configuration) değiştirme.
```

## 4. Kırılan yerleri toplu düzelt

DTO'lar değişince derleme hataları çıkacaktır. Copilot'un **Agent mode**'unu kullan (VS Code'da Chat → Agent):

```text
Projeyi derle, CustomerRequestDto ve CustomerResponseDto değişikliklerinden
kaynaklanan derleme hatalarını mapper, service ve test sınıflarında düzelt.
Önce hataları listele, sonra tek tek düzelt.
```

IntelliJ kullanıyorsan benzer şekilde Copilot Chat'in "Fix" ve "Edits" özelliklerini kullanabilirsin.

## 5. Mapper ve testleri yaptır

- **Mapper:** "Entity ↔ yeni DTO MapStruct mapper'ını yaz/güncelle."
- **Test:** "Feign client için WireMock ile test yaz; başarılı yanıt ve 4xx/5xx hata senaryoları olsun."

## 6. Mutlaka kendin kontrol et

- Alan eşleştirmelerini (özellikle tarih, para birimi, enum ve nullable alanlar) satır satır gözden geçir; Copilot bazen sessizce yanlış tip seçebilir.
- Eski ve yeni DTO'yu karşılaştıran bir diff al; "kaldırılan / yeni / yeniden adlandırılan alanlar" tablosunu Copilot'a çıkarttır, sonra kontrol et.
- Derle, testleri çalıştır, mümkünse test ortamında gerçek bir çağrı yap.

## Kontrol listesi

- [ ] Yeni API sözleşmesi projeye eklendi
- [ ] Request/response DTO'ları güncellendi
- [ ] Feign client güncellendi
- [ ] Mapper'lar güncellendi
- [ ] Derleme hataları giderildi
- [ ] Feign client testleri (başarılı + hata senaryoları) yazıldı
- [ ] Alan eşleştirmeleri elle gözden geçirildi
- [ ] Test ortamında gerçek çağrı denendi

## Banka ortamı için not

- Müşteri verisi içeren gerçek JSON örneklerini veya hassas bilgileri prompt'a yapıştırma; maskelenmiş/sahte örnekler kullan.
- Yalnızca bankanın onayladığı Copilot lisansını (Business/Enterprise) ve kullanım politikasını esas al.
