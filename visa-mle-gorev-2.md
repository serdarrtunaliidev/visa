# Görev: Spring Boot projesine Visa mTLS + MLE entegrasyonu

Kaynaklar:
- https://developer.visa.com/resources/certificate-signing-request
- https://developer.visa.com/docs/message-level-encryption

## Çalışma kuralları (Copilot için)

- Fazları sırayla yap. Her fazın sonunda dur, değişiklikleri özetle ve onayımı bekle.
- Mevcut paket yapısına, isimlendirmeye, HTTP istemcisine ve hata yönetimine uy.
- Bu dosyada olmayan bir Visa kuralını, URL'yi, header'ı veya hata kodunu uydurma; bana sor.
- Private key, parola, sertifika veya gerçek kart verisi isteme, koda veya loglara yazma.
  Gizli değerler yalnızca ortam değişkeninden ya da vault'tan gelir.
- Sertifika doğrulamasını veya hostname kontrolünü hiçbir ortamda kapatma.
- İlgisiz kodu değiştirme.

## Değişmez teknik kurallar

1. mTLS ve MLE ayrı anahtar, CSR ve sertifika kullanır. Ortamlar arasında da paylaşılmaz.
2. İstek, MLE **server** sertifikasının public key'i ile şifrelenir (client sertifikasıyla DEĞİL).
3. Yanıt, MLE **client private key** ile çözülür.
4. İstek ve yanıt gövdesi: `{"encData": "<compact JWE>"}`
5. JWE header:
   - `alg`: `RSA-OAEP-256`
   - `enc`: `A128GCM` (A256GCM da geçerli)
   - `kid`: MLE Key ID
   - `iat`: **milisaniye** cinsinden zaman, sayı olarak; 2 dakika geçerli
   - `cty`: yalnızca XML gövdede `application/xml`
6. `keyId`, ayrıca HTTP request header'ı olarak gönderilir.
7. Retry yapılırsa gövde yeniden şifrelenir; eski `encData` tekrar gönderilmez.
8. Kimlik doğrulama varsayımı: mTLS + Basic Auth (user id / password).

## Faz 0 - İnceleme (kod yazma)

Projeyi incele ve raporla:
- Spring Boot ve Java sürümü, Maven mi Gradle mı
- Mevcut HTTP istemcisi (RestClient, RestTemplate, WebClient, Feign)
- Mevcut Visa kodu, SSL ve secret yönetimi
- Eklenecek ve değişecek dosyaların listesi

## Faz 1 - Bağımlılık ve konfigürasyon

- `com.nimbusds:nimbus-jose-jwt` ekle (güncel kararlı sürüm; projede zaten varsa onu kullan).
- BouncyCastle ekleme; anahtarlar PKCS12 dosyasından okunacak.
- `visa.*` için `@ConfigurationProperties` sınıfı oluştur, zorunlu alanları doğrula:
  - `base-url` (sandbox: `https://sandbox.api.visa.com`), `user-id`, `password`
  - `mle.key-id`, `mle.server-cert`, `mle.keystore`, `mle.keystore-password`
- Ortam değişkenleri: `VISA_USER_ID`, `VISA_PASSWORD`, `VISA_MTLS_P12`, `VISA_MTLS_PASSWORD`,
  `VISA_MLE_KEY_ID`, `VISA_MLE_SERVER_CERT`, `VISA_MLE_P12`, `VISA_MLE_P12_PASSWORD`
- `.gitignore`'a `*.pem`, `*.p12`, `*.jks`, `*.csr` ekle.
  Repoda bu türden mevcut dosya varsa önce bana bildir.

## Faz 2 - MLE servisi

`VisaMleService`:
- `String encrypt(String json)`: Nimbus `JWEObject` + `RSAEncrypter`
- `String decrypt(String encData)`: Nimbus `RSADecrypter`
- Server sertifikasını `CertificateFactory` (X.509), client private key'i PKCS12 `KeyStore`
  (alias `mle`) ile uygulama açılışında bir kez yükle.
- Dosya eksik veya hatalıysa uygulama açılışta anlaşılır bir hatayla dursun.
- `iat` için test edilebilir olsun diye `java.time.Clock` kullan.

Unit testler (anahtar çiftini testte üret, dosyadan okuma):
- Şifrele / çöz sonucu aynı JSON'u verir, Türkçe karakterler dahil
- Header'da `alg`, `enc`, `kid` doğru; `iat` milisaniye ve sayı tipinde
- Yanlış private key ile çözme hata verir

## Faz 3 - mTLS HTTP istemcisi

- Spring Boot 3.2+ ise: SSL bundle (`visa-mtls`, PKCS12) + `RestClient` + `RestClientSsl`
- Daha eski sürümse: projedeki mevcut istemciyi keystore'lu bir `SSLContext` ile yapılandır
- Varsayılan header'lar: Basic Auth ve `keyId`; Content-Type ve Accept `application/json`
- Bağlantı ve okuma timeout'u tanımla
- Bu istemci yalnızca Visa çağrılarında kullanılsın

## Faz 4 - Visa istemcisi ve hata yönetimi

- Akış: DTO -> JSON -> encrypt -> `{"encData"}` -> POST -> yanıttaki `encData` -> decrypt -> DTO
- Hata yanıtı `encData` içermeyebilir: varsa çöz, yoksa ham gövdeyi işle.
- HTTP durum kodunu ve varsa `x-correlation-id` yanıt header'ını logla.
  Çözülmüş payload'ı, kart numarasını, parolayı ve Authorization header'ını loglama.
- Para hareketi yapan çağrılarda otomatik retry ekleme.
- Mock sunucuyla test: giden gövde yalnızca `encData` içeriyor, `keyId` header'ı var,
  şifreli yanıt çözülüyor, şifresiz hata yanıtı düzgün işleniyor.

## Faz 5 - Kontrol

- Tüm testleri çalıştır ve sonucu göster.
- "Değişmez teknik kurallar" listesini tek tek kodla karşılaştır; her biri için dosya ve satır göster.

---

# Kodlama görevinin dışındaki adımlar (Copilot bu görevde yapmaz)

Ayrıntılı sertifika adımları, keytool alternatifi ve ayrı Copilot prompt'u: `visa-sertifika-adimlari.md`

1. Visa Developer projesinde ortamı seç, Message-Level Encryption altında Key ID üret.
2. Anahtar ve CSR'ları üret (yalnızca İngilizce harf, rakam, boşluk, tire; nokta sadece CN'de):

```bash
# MLE: UID = Key ID, soneksiz
openssl genrsa -out mle-sbx-key.pem 2048
openssl req -new -sha256 -key mle-sbx-key.pem -out mle-sbx.csr -subj "/CN=services.sirket.com/OU=Kart Sistemleri/O=Sirket/L=Istanbul/ST=Istanbul/C=TR/UID=<MLE_KEY_ID>"

# mTLS sandbox: UID yok
# (Certification: UID=<UID>-CERT, Production: UID=<UID>-PROD)
openssl genrsa -out mtls-sbx-key.pem 2048
openssl req -new -sha256 -key mtls-sbx-key.pem -out mtls-sbx.csr -subj "/CN=services.sirket.com/OU=Kart Sistemleri/O=Sirket/L=Istanbul/ST=Istanbul/C=TR"
```

3. CSR'ları Visa portalına yükle; mTLS sertifikasını, MLE client ve MLE server sertifikalarını indir.
4. PKCS12 dosyalarını oluştur:

```bash
openssl pkcs12 -export -inkey mtls-sbx-key.pem -in mtls-sbx-cert.pem -name mtls -out mtls.p12
openssl pkcs12 -export -inkey mle-sbx-key.pem -in mle-client-cert.pem -name mle -out mle.p12
```

5. Dosyaları repo dışında sakla ve ortam değişkenlerini tanımla.
6. Sandbox'ta önce MLE istemeyen bir uç noktayla mTLS'i, sonra MLE'li çağrıyı dene.
