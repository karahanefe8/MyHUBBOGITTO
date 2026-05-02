# User Management Screen - UI Specification

## 1. Overview
Bu belge, yazılım geliştiricileri için Kullanıcı Yönetimi arayüzünün gereksinimlerini, UI bileşenlerini, sayfa davranışlarını ve başlangıç durumunu tanımlar. Ekran, solda verilerin listelendiği bir tablo ve sağda detayların yönetildiği bir form olmak üzere ikili bir panel yapısından oluşmaktadır.

## 2. Initial State
* **Veri Yükleme:** Sayfa ilk açıldığında, mevcut kullanıcı listesi arka uçtan çekilir ve sol paneldeki tabloya yüklenir. Varsayılan olarak aktif ve pasif tüm kullanıcılar listelenir.
* **Form Paneli:** Varsayılan olarak form alanları boş olmalı veya tablo yüklenene kadar pasif durumda bekletilmelidir. Herhangi bir kullanıcı seçili olmadığı sürece form başlığı görünmez veya "New User" durumunda bekler.
* **Araç Çubuğu:** "Hide Disabled User" onay kutusu varsayılan olarak işaretsiz olarak gelir.

## 3. UI Components & Behavior

### 3.1. Üst Araç Çubuğu
* **`+ New User` Butonu:** Tıklandığında sol tablodaki mevcut satır seçimleri kaldırılır. Sağ paneldeki form tamamen temizlenir ve yeni veri girişine hazır hale getirilir. Sağ panel başlığı "New User" olarak güncellenir.
* **`Hide Disabled User` Checkbox:** İşaretlendiğinde, sol tablodaki "Enabled" sütun değeri "false" olan tüm kullanıcılar listeden gizlenir. İşaret kaldırıldığında liste başlangıç durumuna döner.
* **`Save User` Butonu:** Sağ taraftaki formdaki verileri kaydetmek için kullanılır. Tıklandığında öncelikle form validasyonu çalışır. Başarılı olursa, bilgiler arka uca iletilir. İşlem tamamlandığında sol tablo güncellenir.

### 3.2. Veri Tablosu
* **Sütunlar:** `ID`, `User Name`, `Email`, `Enabled`.
* **Sütun Özellikleri:** Her sütun başlığında sıralama ve filtreleme simgeleri bulunur.
* **Satır Seçimi:** Tablodan bir satıra tıklandığında, ilgili satır vurgulanır. Seçilen kullanıcının tüm detayları sağ paneldeki forma otomatik olarak doldurulur. Form başlığı "Edit User" olarak güncellenir.

### 3.3. Kullanıcı Detay Formu
* **`Username`:** Metin kutusu. Benzersiz olmalıdır.
* **`Display Name`:** Metin kutusu.
* **`Phone`:** Metin kutusu. Sadece rakam ve telefon formatı kabul edilmelidir.
* **`Email`:** Metin kutusu.
* **`User Roles`:** Açılır Liste. "Guest", "Admin", "SuperAdmin" seçenekleri listelenir.
* **`Enabled`:** Onay Kutusu. Kullanıcının sisteme erişim durumunu kontrol eder.

## 4. Validation Rules
* `Username` ve `Email` alanları zorunlu olmalıdır. Boş bırakılıp "Save User" butonuna basılırsa işlem engellenmeli ve ilgili alanların altında hata mesajı gösterilmelidir.
* `Email` alanı standart e-posta doğrulamasına tabi tutulmalıdır. Geçersiz bir format girildiğinde kullanıcı uyarılmalıdır.
