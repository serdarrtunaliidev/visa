# Visa mTLS + MLE: anahtar, CSR ve PKCS12 adımları

İki yöntemden **biri** seçilir: OpenSSL (önerilen) veya keytool.
OpenSSL yolu, sertifikayı eklerken CA zinciri istemez.

Kaynak: https://developer.visa.com/resources/certificate-signing-request

## Genel kurallar

- mTLS ve MLE için ayrı anahtar ve CSR üretilir; ortamlar arasında paylaşılmaz.
- Dosyalar proje klasörünün DIŞINDA tutulur.
- CSR alanlarında yalnızca İngilizce harf, rakam, boşluk ve tire kullanılır; nokta sadece CN'de.
- CN'de wildcard ve `www` kullanılmaz.
- Parola sohbete veya komuta yazılmaz, terminal sorunca girilir.

| CSR | UID |
|---|---|
| mTLS, Sandbox | Yok |
| mTLS, Certification | `<UID>-CERT` |
| mTLS, Production | `<UID>-PROD` |
| MLE, tüm ortamlar | O ortamın MLE Key ID'si, sonek yok |

`<UID>`, Visa projesinin Settings sayfasındadır.

## Copilot'a verilecek prompt

`< >` içlerini doldur. Diğer yöntem için `OpenSSL` yerine `keytool` yaz.

```text
Visa Sandbox için OpenSSL ile iki ayrı anahtar ve CSR üretmeme yardım et.

Klasör: proje DIŞINDA, <C:\visa-certs\sbx veya ~/visa-certs/sbx>
CN=<services.sirket.com> OU=<Kart Sistemleri> O=<Sirket> L=<Istanbul> ST=<Istanbul> C=TR
1) mtls: UID YOK
2) mle: UID=<MLE_KEY_ID>, sonek yok

Kurallar:
- RSA 2048, SHA-256. Değerlerde Türkçe karakter kullanma.
- İşletim sistemimi ve shell'imi tespit et, komutları ona göre yaz.
- Komutları tek tek göster, onayımla çalıştır.
- Hedef dosya varsa üzerine yazma, dur ve sor.
- Parolayı benden sohbette isteme, komuta yazma; terminalde ben gireceğim.
- Private key içeriğini ekrana yazdırma veya okuma.
- Sonunda CSR'ların imzasını ve subject alanını doğrula, sonra dur.
  CSR'ları Visa portalına ben yükleyeceğim.
```

## Yol A: OpenSSL

Windows'ta Git Bash kullanılıyorsa önce şunu çalıştır; yoksa `/CN=...` dosya yolu sanılıp bozulabilir:

```bash
export MSYS_NO_PATHCONV=1
```

### 1. Anahtar ve CSR

```bash
openssl genrsa -out mtls-key.pem 2048
openssl req -new -sha256 -key mtls-key.pem -out mtls.csr -subj "/CN=services.sirket.com/OU=Kart Sistemleri/O=Sirket/L=Istanbul/ST=Istanbul/C=TR"

openssl genrsa -out mle-key.pem 2048
openssl req -new -sha256 -key mle-key.pem -out mle.csr -subj "/CN=services.sirket.com/OU=Kart Sistemleri/O=Sirket/L=Istanbul/ST=Istanbul/C=TR/UID=<MLE_KEY_ID>"
```

### 2. Kontrol

```bash
openssl req -in mtls.csr -noout -verify -subject
openssl req -in mle.csr -noout -verify -subject
```

### 3. CSR'ları Visa portalına yükle, sertifikaları indir (elle)

### 4. PKCS12 oluştur

```bash
openssl pkcs12 -export -inkey mtls-key.pem -in mtls-cert.pem -name mtls -out mtls.p12
openssl pkcs12 -export -inkey mle-key.pem -in mle-client-cert.pem -name mle -out mle.p12
```

## Yol B: keytool

Ayrı bir key dosyası oluşmaz; private key baştan `.p12` içindedir.

### 1. Anahtar

```bash
keytool -genkeypair -alias mtls -keyalg RSA -keysize 2048 -sigalg SHA256withRSA -storetype PKCS12 -keystore mtls.p12 -dname "CN=services.sirket.com, OU=Kart Sistemleri, O=Sirket, L=Istanbul, ST=Istanbul, C=TR"

keytool -genkeypair -alias mle -keyalg RSA -keysize 2048 -sigalg SHA256withRSA -storetype PKCS12 -keystore mle.p12 -dname "CN=services.sirket.com, OU=Kart Sistemleri, O=Sirket, L=Istanbul, ST=Istanbul, C=TR, UID=<MLE_KEY_ID>"
```

### 2. CSR ve kontrol

```bash
keytool -certreq -alias mtls -sigalg SHA256withRSA -keystore mtls.p12 -file mtls.csr
keytool -certreq -alias mle -sigalg SHA256withRSA -keystore mle.p12 -file mle.csr
keytool -printcertreq -file mtls.csr
keytool -printcertreq -file mle.csr
```

### 3. CSR'ları Visa portalına yükle, sertifikaları indir (elle)

### 4. Sertifikayı ekle: önce CA, sonra kendi sertifikan

```bash
keytool -importcert -alias visa-ca -file visa-ca.pem -keystore mtls.p12
keytool -importcert -alias mtls -file mtls-cert.pem -keystore mtls.p12
```

- CA eklenmeden import edilirse `Failed to establish chain from reply` hatası alınır.
  Ara CA varsa o da farklı bir alias ile eklenir.
- MLE için import şart değildir: kod `mle.p12` içinden yalnızca private key'i okur.
- keytool, CSR'a kendiliğinden "Subject Key Identifier" uzantısı ekler. Visa, CSR'a uzantı
  eklenmemesini söyler, ama keytool komutlarını da kendisi verir. CSR reddedilirse OpenSSL yoluna geç.

## Sonuç: uygulamanın ihtiyaç duyduğu dosyalar

| Dosya | Ortam değişkeni |
|---|---|
| `mtls.p12` | `VISA_MTLS_P12`, `VISA_MTLS_PASSWORD` |
| `mle.p12` | `VISA_MLE_P12`, `VISA_MLE_P12_PASSWORD` |
| MLE **server** sertifikası (`.pem`, Visa'dan indirilir) | `VISA_MLE_SERVER_CERT` |
| MLE Key ID (dosya değil, değer) | `VISA_MLE_KEY_ID` |

## Certification ve Production

- Aynı adımlar ayrı klasörlerde, tablodaki UID değerleriyle tekrarlanır.
- Production anahtarları Copilot'a ürettirilmez; şirketin anahtar yönetimi sürecine uygun ortamda elle üretilir.
