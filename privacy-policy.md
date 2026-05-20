---
layout: default
title: "Gizlilik Politikası"
description: "Lokal uygulamasının gizlilik politikası — Limenet"
permalink: /privacy/
effective_date: "20 Mayıs 2026"
---

**Son güncelleme:** 20 Mayıs 2026

> ⚠️ Bu metin Lokal uygulaması için hazırlanmış bir taslaktır. Yayınlamadan önce bir hukuk danışmanı tarafından gözden geçirilmesi şiddetle önerilir.

---

## 🇹🇷 Türkçe Versiyon

### 1. Veri Sorumlusu

Bu Gizlilik Politikası, **Limenet** ("biz", "Limenet" veya "Lokal") tarafından geliştirilen **Lokal** mobil uygulamasının kullanıcıları için geçerlidir.

- **Veri Sorumlusu:** Limenet
- **İletişim:** hello@limenw.com
- **Uygulama:** Lokal (App Store kimliği: com.limenet.lokal)

### 2. Topladığımız Veriler

Lokal, gizliliğine önem veren bir araçtır. Sunucularımızda hesap, kullanıcı profili veya analytics verisi tutmuyoruz. İşlenen veriler aşağıdaki kategorilerden oluşur:

#### 2.1 Kullanıcı İçeriği (Cihazda + iCloud'da Saklanır)
- **Fotoğraflar:** İlan oluşturmak için seçtiğiniz ya da çektiğiniz fotoğraflar
- **Ses kayıtları:** İlan açıklaması için kaydettiğiniz sesli notlar
- **Yazılı içerik:** Adres, mahalle, fiyat, oda sayısı, m² gibi manuel girdiğiniz bilgiler
- **AI tarafından üretilen metinler:** Portal, Instagram, WhatsApp, e-posta ve story kanalları için oluşturulan ilan metinleri
- **Tercihler:** Marka sesi (formal–samimi), varsayılan kanallar, dil seçimi, ofis/danışman adı

Bu veriler:
- Cihazınızda yerel olarak saklanır (`Application Support/Photos/` ve SwiftData veritabanı)
- iCloud Private Database'e yedeklenir (yalnızca sizin Apple ID'nizle erişilebilir)
- Limenet'in herhangi bir sunucusuna yüklenmez

#### 2.2 AI İşleme (Geçici, Gerçek Zamanlı)
İlan oluşturmak için "Oluştur" butonuna bastığınızda, fotoğraflarınız ve yazılı içerik **Google Gemini API**'ye gönderilir:
- Görüntüler 1024 piksel uzun kenara küçültülür ve JPEG (kalite 0.85) olarak şifreli HTTPS üzerinden iletilir
- Ses kayıtları **cihazda** (Apple Speech framework) yazıya dökülür, ham ses Google'a gönderilmez
- Gemini, isteği işledikten sonra Google'ın saklama politikalarına tabidir (bkz. [Google AI Studio Terms](https://ai.google.dev/gemini-api/terms))

#### 2.3 Abonelik Verisi (Apple ile Yönetilir)
- Lokal Pro aboneliği Apple StoreKit 2 üzerinden yönetilir
- Apple ID, ödeme bilgileri ve abonelik durumu **doğrudan Apple tarafından** işlenir
- Limenet, abonelik durumunuzu yalnızca cihazınızda saklanan bir token üzerinden öğrenir

#### 2.4 Sistem Verileri (Apple Tarafından Sağlanır)
- Cihaz tanımlayıcısı (`identifierForVendor`): Aylık ilan kotasını (3 ilan/ay) cihazlar arası birleştirmek için kullanılır. Kimlik kişiselleştirilmez ve Apple ID'nizle bağlanmaz.
- Cihaz dili: Arayüz dilini belirlemek için kullanılır

### 3. İzin Talep Ettiğimiz Cihaz Özellikleri

- **Kamera (NSCameraUsageDescription):** İlan fotoğrafı çekmek için
- **Fotoğraf Kütüphanesi (NSPhotoLibraryUsageDescription):** Mevcut fotoğrafları ilana eklemek için
- **Mikrofon (NSMicrophoneUsageDescription):** Sesli not kaydetmek için
- **Konuşma Tanıma (NSSpeechRecognitionUsageDescription):** Sesli notları yazıya dökmek için (cihazda işlenir)

Bu izinleri istediğiniz zaman iOS Ayarlar > Lokal yolundan iptal edebilirsiniz. İzin verilmediğinde ilgili özellik devre dışı kalır; uygulamanın diğer bölümleri çalışmaya devam eder.

### 4. Verilerin Paylaşımı

Limenet, kullanıcı verilerini **satmaz, kiralamaz veya pazarlama amacıyla üçüncü taraflarla paylaşmaz.** Veriler yalnızca aşağıdaki teknik amaçlarla işlenir:

| Üçüncü Taraf | Amaç | Bağlantı |
|---|---|---|
| Google (Gemini API) | AI metin üretimi | [Privacy Policy](https://policies.google.com/privacy) |
| Apple (iCloud, StoreKit, Speech) | Senkronizasyon, ödeme, ses-metin dönüşümü | [Privacy Policy](https://www.apple.com/legal/privacy/) |

### 5. Veri Saklama ve Silme

- **Cihaz verisi:** Uygulamayı sildiğinizde tüm yerel veriler kaldırılır
- **iCloud verisi:** Apple ID Ayarlar > Bu cihaz > Lokal'ı kapatarak yedeği silebilirsiniz
- **Limenet sunucularında veri yok**, dolayısıyla "veri silme talebi" göndermenize gerek yoktur

### 6. KVKK Kapsamındaki Haklarınız (Türkiye'de İkamet Edenler)

6698 sayılı Kişisel Verilerin Korunması Kanunu kapsamında şu haklara sahipsiniz:

- Verilerinizin işlenip işlenmediğini öğrenme
- Verileriniz hakkında bilgi talep etme
- İşlenme amacını ve amaca uygun kullanılıp kullanılmadığını öğrenme
- Yurt içinde/dışında aktarılan üçüncü tarafları bilme
- Verilerin düzeltilmesini veya silinmesini talep etme
- KVKK'nın 11. maddesindeki diğer haklar

Bu hakları kullanmak için: **hello@limenw.com** adresine yazılı talep iletebilirsiniz. Talepler 30 gün içinde yanıtlanır.

### 7. GDPR Kapsamındaki Haklarınız (AB Vatandaşları)

GDPR (EU 2016/679) kapsamında:
- Erişim (Art. 15), Düzeltme (Art. 16), Silme/Unutulma (Art. 17)
- İşlemenin kısıtlanması (Art. 18), Taşınabilirlik (Art. 20), İtiraz (Art. 21)

İletişim: **hello@limenw.com**

### 8. Çocukların Gizliliği

Lokal **17 yaş ve üzeri** kullanıcılar içindir. 13 yaşın altındaki çocuklardan bilerek veri toplamayız. Eğer 13 yaşın altında bir çocuğun bilgilerinin işlendiğini düşünüyorsanız, lütfen **hello@limenw.com** üzerinden bizimle iletişime geçin.

### 9. Veri Güvenliği

- Tüm AI istekleri **HTTPS/TLS 1.3** üzerinden şifreli olarak gönderilir
- Cihaz verisi iOS Data Protection (`NSFileProtectionComplete`) altında saklanır
- iCloud verisi Apple'ın end-to-end encryption standartlarına tabidir
- Limenet, kullanıcı parolaları veya hassas finansal bilgileri **hiçbir zaman** toplamaz

### 10. Politika Değişiklikleri

Bu politikada önemli değişiklikler yapılırsa:
- Uygulamada öne çıkan bir bildirim gösteririz
- Yürürlük tarihi güncellenir
- Önceki sürümler **hello@limenw.com** üzerinden talep edilebilir

### 11. İletişim

**Limenet**
- E-posta: hello@limenw.com
- Uygulama: Lokal (App Store)

---

## 🇬🇧 English Version

### 1. Data Controller

This Privacy Policy applies to users of **Lokal**, a mobile application developed by **Limenet** ("we", "Limenet" or "Lokal").

- **Data Controller:** Limenet
- **Contact:** hello@limenw.com
- **App:** Lokal (App Store identifier: com.limenet.lokal)

### 2. Information We Collect

Lokal is privacy-respecting by design. We do not maintain user accounts, profiles, or analytics on our servers. The data we process falls into the following categories:

#### 2.1 User Content (Stored on Device + iCloud)
- **Photos:** Pictures you select or capture for listing creation
- **Voice memos:** Audio notes you record describing the listing
- **Text content:** Manually entered information such as address, neighborhood, price, room count, square meters
- **AI-generated text:** Listing copy generated for Portal, Instagram, WhatsApp, email, and story channels
- **Preferences:** Brand voice (formal–casual), default channels, language preference, agent/office name

This data is:
- Stored locally on your device (`Application Support/Photos/` and SwiftData database)
- Backed up to your iCloud Private Database (accessible only via your Apple ID)
- **Never** uploaded to any Limenet server

#### 2.2 AI Processing (Transient, Real-Time)
When you tap "Generate," your photos and text content are sent to the **Google Gemini API**:
- Images are resized to 1024px longest edge and transmitted as JPEG (quality 0.85) over encrypted HTTPS
- Voice memos are transcribed **on-device** (Apple Speech framework); raw audio is never sent to Google
- Gemini processes the request subject to Google's retention policies (see [Google AI Studio Terms](https://ai.google.dev/gemini-api/terms))

#### 2.3 Subscription Data (Managed by Apple)
- Lokal Pro subscriptions are managed through Apple StoreKit 2
- Your Apple ID, payment information, and subscription state are **processed directly by Apple**
- Limenet only learns your subscription tier via a token stored locally on your device

#### 2.4 System Data (Provided by Apple)
- Device identifier (`identifierForVendor`): Used to merge your monthly listing quota (3/month) across your devices. The identifier is not personalized and is not tied to your Apple ID.
- Device language: Used to determine UI language

### 3. Permissions We Request

- **Camera (NSCameraUsageDescription):** To take listing photos
- **Photo Library (NSPhotoLibraryUsageDescription):** To add existing photos to listings
- **Microphone (NSMicrophoneUsageDescription):** To record voice memos
- **Speech Recognition (NSSpeechRecognitionUsageDescription):** To transcribe voice memos (processed on-device)

You may revoke these permissions at any time via iOS Settings > Lokal. When denied, the relevant feature is disabled; other parts of the app continue to function.

### 4. Data Sharing

Limenet **does not sell, rent, or share user data with third parties for marketing purposes.** Data is only processed for the following technical purposes:

| Third Party | Purpose | Link |
|---|---|---|
| Google (Gemini API) | AI text generation | [Privacy Policy](https://policies.google.com/privacy) |
| Apple (iCloud, StoreKit, Speech) | Sync, payments, speech-to-text | [Privacy Policy](https://www.apple.com/legal/privacy/) |

### 5. Data Retention & Deletion

- **Device data:** Removed when you uninstall the app
- **iCloud data:** Delete the backup via Apple ID Settings > This Device > Lokal
- **No data on Limenet servers**, so no deletion request to Limenet is required

### 6. Your GDPR Rights (EU Residents)

Under GDPR (EU 2016/679), you have rights of:
- Access (Art. 15), Rectification (Art. 16), Erasure / Right to be Forgotten (Art. 17)
- Restriction of Processing (Art. 18), Portability (Art. 20), Objection (Art. 21)

Contact: **hello@limenw.com**

### 7. Your CCPA Rights (California Residents)

Under the California Consumer Privacy Act:
- Right to know what personal information is collected
- Right to delete personal information
- Right to opt-out of sale (Limenet does not sell data)
- Right to non-discrimination

Contact: **hello@limenw.com**

### 8. Children's Privacy

Lokal is intended for users **17 years and older**. We do not knowingly collect data from children under 13. If you believe a child under 13's information has been processed, please contact us at **hello@limenw.com**.

### 9. Data Security

- All AI requests are transmitted encrypted via **HTTPS/TLS 1.3**
- Device data is stored under iOS Data Protection (`NSFileProtectionComplete`)
- iCloud data is subject to Apple's end-to-end encryption standards
- Limenet **never** collects user passwords or sensitive financial information

### 10. Changes to This Policy

If material changes are made:
- A prominent notice will appear in the app
- The effective date will be updated
- Previous versions can be requested via **hello@limenw.com**

### 11. Contact

**Limenet**
- Email: hello@limenw.com
- App: Lokal (App Store)
