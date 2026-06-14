# Analisis APK MiChat: Pendeteksian IAP dan Premium Features

## Ringkasan Eksekutif

Aplikasi MiChat menggunakan sistem **VIP Membership** dengan validasi melalui:
1. **Google Play Billing API** untuk pembelian
2. **PaymentRightStatus** class untuk validasi status membership
3. **Field `status`** dengan nilai `1` = Active/Valid, `2` = Expired

---

## Lokasi File Smali yang Teridentifikasi

### Direktori Utama
```
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/
```

---

## File-file Kunci untuk Modifikasi

### 1. **PaymentRightStatus.smali** ⭐ KUNCI UTAMA
**Lokasi:** `smali_classes6/com/michatapp/pay/PaymentRightStatus.smali`

**Struktur Class:**
```
Fields:
- status:I (int) - Status membership (1=active, 2=expired)
- vipLevel:Ljava/lang/Integer; - Level VIP
- totalSeconds:Ljava/lang/Integer; - Total durasi
- expireSeconds:Ljava/lang/Integer; - Sisa waktu
- endTime:Ljava/lang/Long; - Waktu berakhir
```

**Method Kunci - `inValidityPeriod()Z`:**
```smali
.method public final inValidityPeriod()Z
    .locals 2

    .line 1
    iget v0, p0, Lcom/michatapp/pay/PaymentRightStatus;->status:I
    const/4 v1, 0x1
    if-ne v0, v1, :cond_0
    goto :goto_0

    :cond_0
    const/4 v1, 0x0

    :goto_0
    return v1
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final inValidityPeriod()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

**Method `expired()Z`:**
```smali
.method public final expired()Z
    .locals 2
    iget v0, p0, Lcom/michatapp/pay/PaymentRightStatus;->status:I
    const/4 v1, 0x2
    if-ne v0, v1, :cond_0
    const/4 v0, 0x1
    goto :goto_0
    :cond_0
    const/4 v0, 0x0
    :goto_0
    return v0
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final expired()Z
    .locals 1
    const/4 v0, 0x0
    return v0
.end method
```

---

### 2. **PeopleMatchUserMemberInfo.smali**
**Lokasi:** `smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali`

**Struktur Class:**
```
Fields:
- isMember:Z (boolean) - Status membership
```

**Method Kunci - `isMember()Z`:**
```smali
.method public final isMember()Z
    .locals 1
    iget-boolean v0, p0, Lcom/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo;->isMember:Z
    return v0
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final isMember()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

---

### 3. **PaymentManager (i.smali)** 
**Lokasi:** `smali_classes6/com/michatapp/pay/i.smali`

**Static Methods Penting:**
- `E()Z` - Check Block Ad status (returns true jika status = 0xc8/200)
- `h()Z` - Get Block Ad status (sama dengan E())
- `q()I` - Get member status dari cache/local → returns 0xc8 (200) jika VIP aktif

**Method `q()I` (Sumber status VIP):**
```smali
.method public static final q()I
    .locals 2
    sget-object v0, Lcom/michatapp/pay/i;->a:Lcom/michatapp/pay/i;
    invoke-virtual {v0}, Lcom/michatapp/pay/i;->x()Ljava/util/List;
    move-result-object v1
    if-nez v1, :cond_0
    invoke-virtual {v0}, Lcom/michatapp/pay/i;->w()Ljava/util/List;
    move-result-object v1
    :cond_0
    invoke-static {v1}, Lcom/michatapp/pay/g;->m(Ljava/util/List;)I
    move-result v0
    return v0
.end method
```

**MODIFIKASI ALTERNATIF untuk `q()I` (Return VIP status langsung):**
```smali
.method public static final q()I
    .locals 1
    const/16 v0, 0xc8    # 200 = VIP Active
    return v0
.end method
```

**Method `E()Z` dan `h()Z`:**
```smali
.method public static final E()Z
    .locals 2
    invoke-static {}, Lcom/michatapp/pay/i;->q()I
    move-result v0
    const/16 v1, 0xc8    # 200 = VIP status
    if-ne v0, v1, :cond_0
    const/4 v0, 0x1
    goto :goto_0
    :cond_0
    const/4 v0, 0x0
    :goto_0
    return v0
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN untuk `E()Z`:**
```smali
.method public static final E()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN untuk `h()Z`:**
```smali
.method public static final h()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

---

### 4. **rv8.smali (UpgradePromptDialog)**
**Lokasi:** `smali_classes7/rv8.smali`
**Source:** `UpgradePromptDialog.kt`

Dialog ini muncul untuk meminta user upgrade ke VIP. Untuk skip dialog:

**Method `onViewCreated`** - Set listener untuk button upgrade dan close.

**Opsi Modifikasi:**
1. Ubah `onCreateDialog` untuk langsung return null atau dismiss
2. Ubah visibility button atau langsung set VIP status

---

### 5. **GoldenBoothPurchaseFragmentViewModel (s93.smali)**
**Lokasi:** `smali_classes7/s93.smali`
**Source:** `GoldenBoothPurchaseFragmentViewModel.kt`

Handles Google Play purchase flow untuk Golden Booth feature.

**Fields:**
- Uses `com.android.billingclient.api.ProductDetails`
- Methods: `getOneTimePurchaseOfferDetails()`, `getPriceAmountMicros()`

---

### 6. **MainTabsActivityViewModel (hw4.smali)**
**Lokasi:** `smali_classes7/hw4.smali`
**Source:** `MainTabsActivityViewModel.kt`

Main ViewModel yang observe payment status.

**Field Penting:**
```smali
.field public final i:Landroidx/lifecycle/LiveData;
    # LiveData<com/michatapp/pay/h>  <- Payment status observer
```

---

## Daftar File yang Mengandung "michat_vip"

### smali_classes7/
- `xp7.smali`
- `w79.smali`
- `rv8.smali` (UpgradePromptDialog)
- `rv8$b.smali`
- `q79$c$a.smali`
- `m25$c.smali`
- `m25$b.smali`
- `hw4.smali` (MainTabsActivityViewModel)
- `hw4$h$a.smali`
- `hw4$e.smali`
- `hw4$c.smali`
- `fa5.smali`

### smali_classes6/com/michatapp/pay/
- `i.smali` (PaymentManager) - MULTIPLE REFERENCES
- `i$q.smali`
- `i$l.smali`
- `i$e.smali`
- `k.smali` (PromotionOfferManager)
- `k$h$a.smali`
- `k$a.smali`
- `k$a$a.smali`
- `g.smali` (PayUtils)
- `h.smali` (PaymentManager base)
- `MemberIdentityImageView$a.smali`
- `PaymentCommonRepository.smali`
- `PaymentCommonRepository$*.smali`
- `MyMemberActivity.smali`
- `MemberPurchaseActivity.smali`
- `GoldMemberFreeAdsSubscriptionActivity.smali`
- `GoldMemberPromotionOfferActivity.smali`
- `GoldenMemberFragment.smali`

---

## Status Values yang Teridentifikasi

### PaymentRightStatus.status
| Value | Meaning |
|-------|---------|
| 0x1 (1) | Active/Valid VIP |
| 0x2 (2) | Expired |

### PaymentManager Status
| Value | Meaning |
|-------|---------|
| 0xc8 (200) | VIP Active (Block Ads) |

### Purchase State (Google Play)
| Constant | Value | Meaning |
|----------|-------|---------|
| PURCHASED | 0x1 | Purchased |
| PENDING | 0x2 | Pending |

---

## Prioritas Modifikasi

### PRIORITAS 1 - BYPASS UTAMA (Wajib)
1. **PaymentRightStatus.smali**
   - `inValidityPeriod()Z` → return true
   - `expired()Z` → return false

### PRIORITAS 2 - AD BLOCK
2. **i.smali (PaymentManager)**
   - `E()Z` → return true
   - `h()Z` → return true

### PRIORITAS 3 - MEMBERSHIP FLAGS
3. **PeopleMatchUserMemberInfo.smali**
   - `isMember()Z` → return true

### PRIORITAS 4 - OPSIONAL
4. **rv8.smali (UpgradePromptDialog)**
   - Skip/dismiss dialog langsung

---

## Instruksi Modifikasi Smali

### Cara Ubah Method Return True:
```smali
# SEBELUM (contoh)
.method public final someMethod()Z
    .locals 2
    # ... logika kompleks ...
    return v0
.end method

# SESUDAH
.method public final someMethod()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

### Cara Ubah Method Return False:
```smali
.method public final someMethod()Z
    .locals 1
    const/4 v0, 0x0
    return v0
.end method
```

---

## Langkah Rebuild APK

1. **Modifikasi file smali** sesuai prioritas di atas
2. **Rebuild APK:**
   ```bash
   apktool b apktool_output -o michat_modified.apk
   ```
3. **Sign APK:**
   ```bash
   # Generate keystore (jika belum ada)
   keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-alias
   
   # Sign APK
   apksigner sign --ks my-release-key.jks --out michat_signed.apk michat_modified.apk
   ```
4. **Install:**
   ```bash
   adb install michat_signed.apk
   ```

---

## Catatan Penting

1. **Backup file original** sebelum modifikasi
2. **Test satu per satu** modifikasi untuk identifikasi jika ada crash
3. **Aplikasi menggunakan server-side validation** - beberapa fitur mungkin tetap terkunci karena validasi di server
4. **Obfuscation**: Class names seperti `i.smali`, `h.smali`, `s93.smali` adalah hasil ProGuard obfuscation

---

## File Paths Summary (Copy-Paste Ready)

```
# Prioritas 1 - PaymentRightStatus
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/PaymentRightStatus.smali

# Prioritas 2 - PaymentManager
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/i.smali

# Prioritas 3 - PeopleMatchUserMemberInfo
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali

# Prioritas 4 - UpgradePromptDialog
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/rv8.smali
```

---

---

## Temuan Tambahan - File yang Perlu Dimodifikasi

### 5. **GoldenBoothStatus.smali** ⭐ PENTING
**Lokasi:** `smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali`

**Deskripsi:** Class untuk status fitur "Golden Booth" (spotlight/prioritas tampil di People Nearby)

**Struktur Class:**
```
Fields:
- status:I (int) - Status Golden Booth (1=active, 2=expired)
- current:I (int) - Progress saat ini
- target:I (int) - Target yang diperlukan
```

**Method `inValidityPeriod()Z`:**
```smali
.method public final inValidityPeriod()Z
    .locals 2
    iget v0, p0, Lcom/michatapp/pay/GoldenBoothStatus;->status:I
    const/4 v1, 0x1
    if-ne v0, v1, :cond_0
    goto :goto_0
    :cond_0
    const/4 v1, 0x0
    :goto_0
    return v1
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final inValidityPeriod()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

**Method `expired()Z`:**
```smali
.method public final expired()Z
    .locals 2
    iget v0, p0, Lcom/michatapp/pay/GoldenBoothStatus;->status:I
    const/4 v1, 0x2
    if-ne v0, v1, :cond_0
    const/4 v0, 0x1
    goto :goto_0
    :cond_0
    const/4 v0, 0x0
    :goto_0
    return v0
.end method
```

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final expired()Z
    .locals 1
    const/4 v0, 0x0
    return v0
.end method
```

---

### 6. **ListConfig.smali** - Membership Icon Display
**Lokasi:** `smali_classes6/com/michatapp/pay/ListConfig.smali`

**Method `getShowMembershipIcon()Z`:**
Mengontrol apakah icon VIP ditampilkan.

**MODIFIKASI YANG DIREKOMENDASIKAN:**
```smali
.method public final getShowMembershipIcon()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

---

## Daftar Fitur VIP MiChat

Berdasarkan analisis, berikut fitur-fitur VIP yang teridentifikasi:

| Fitur | Deskripsi | File Terkait |
|-------|-----------|--------------|
| **VIP Membership** | Membership premium bulanan | PaymentRightStatus.smali |
| **Golden Booth** | Spotlight di People Nearby (prioritas tampil) | GoldenBoothStatus.smali, GoldenBoothPurchaseFragment.smali |
| **Block Ads** | Menghilangkan iklan | i.smali (method E(), h()) |
| **VIP Icon/Badge** | Icon VIP di profil | MemberIdentityImageView.smali, ListConfig.smali |
| **People Match Member** | Status member di fitur People Match | PeopleMatchUserMemberInfo.smali |
| **Gold Member Free Ads** | Subscription untuk bebas iklan | GoldMemberFreeAdsSubscriptionActivity.smali |
| **Promotion Offers** | Penawaran promosi khusus | k.smali (PromotionOfferManager) |

---

## Struktur Payment States (Sealed Class)

Berdasarkan analisis `h.smali` (PaymentManager base class):

```
PaymentManager (h.smali) - Abstract sealed class
├── h$a (CheckRightsComplete) - Payment validation sukses
│   ├── paymentType: String
│   └── rightstatus: List<PaymentRightStatus>
├── h$b (OpenRightsFailure) - Payment validation gagal
│   ├── paymentType: String
│   └── errorMsg: String
├── h$c (Unknown state)
└── h$d (Unknown state)
```

---

## Prioritas Modifikasi (DIPERBARUI)

### PRIORITAS 1 - BYPASS UTAMA (Wajib)
1. **PaymentRightStatus.smali**
   - `inValidityPeriod()Z` → return true
   - `expired()Z` → return false

### PRIORITAS 2 - GOLDEN BOOTH (Spotlight Feature)
2. **GoldenBoothStatus.smali**
   - `inValidityPeriod()Z` → return true
   - `expired()Z` → return false

### PRIORITAS 3 - AD BLOCK
3. **i.smali (PaymentManager)**
   - `E()Z` → return true
   - `h()Z` → return true

### PRIORITAS 4 - MEMBERSHIP FLAGS
4. **PeopleMatchUserMemberInfo.smali**
   - `isMember()Z` → return true

### PRIORITAS 5 - VIP ICON
5. **ListConfig.smali**
   - `getShowMembershipIcon()Z` → return true

### PRIORITAS 6 - OPSIONAL
6. **rv8.smali (UpgradePromptDialog)**
   - Skip/dismiss dialog langsung

---

## File Paths Summary (DIPERBARUI)

```bash
# Prioritas 1 - PaymentRightStatus
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/PaymentRightStatus.smali

# Prioritas 2 - GoldenBoothStatus
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali

# Prioritas 3 - PaymentManager (Ad Block)
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/i.smali

# Prioritas 4 - PeopleMatchUserMemberInfo
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali

# Prioritas 5 - ListConfig (VIP Icon)
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/ListConfig.smali

# Prioritas 6 - UpgradePromptDialog
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/rv8.smali
```

---

## Catatan Server-Side Validation

⚠️ **PENTING:** Aplikasi MiChat menggunakan **server-side validation** untuk beberapa fitur. Berikut yang perlu diketahui:

### Fitur yang BISA Dibypass (Client-side):
- ✅ UI checks (dialog upgrade, icon display)
- ✅ Local status checks (inValidityPeriod, expired)
- ✅ Ad display logic
- ✅ Feature unlock gates (local checks)

### Fitur yang TIDAK BISA Dibypass (Server-side):
- ❌ Fitur yang memerlukan data dari server (chat unlimited, dll)
- ❌ Server-validated features
- ❌ Real-time status checks dari API
- ❌ Purchase verification dari Google Play

### Rekomendasi Testing:
1. Coba modifikasi satu per satu
2. Jika crash → revert dan skip file tersebut
3. Fitur yang masih terkunci mungkin butuh server validation
4. Beberapa fitur hybrid (client + server) → partial unlock

---

## Anti-Detection Measures

Aplikasi menggunakan beberapa metode anti-tampering:

1. **libantiemu.so** - Deteksi emulator
2. **libpglarmor.so** - PangLink armoring/protection
3. **Google Play Billing verification**
4. **Certificate/signature checks**

### Rekomendasi:
- Gunakan device asli untuk testing
- Pastikan sign APK dengan keystore baru
- Jika terdeteksi tampering, coba disable signature verification checks

---

## Quick Modification Script

```bash
#!/bin/bash
# Script untuk modifikasi otomatis file smali

BASE_DIR="/mnt/projects/apkful_analysis/apktool_output"

# Function untuk patch method return true
patch_return_true() {
    local file=$1
    local method=$2
    echo "Patching $file - $method"
    # Backup dulu
    cp "$file" "${file}.bak"
    # Implementasi patch sesuai kebutuhan
}

# Daftar file dan method untuk dipatch
echo "=== MiChat VIP Bypass Patcher ==="
echo "Files to modify:"
echo "1. PaymentRightStatus.smali"
echo "2. GoldenBoothStatus.smali"  
echo "3. i.smali"
echo "4. PeopleMatchUserMemberInfo.smali"
echo "5. ListConfig.smali"
echo ""
echo "Manual modification recommended for safety"
```

---

*Terakhir diupdate: Analisis lengkap dengan Golden Booth dan fitur tambahan - siap untuk modifikasi*


---

## Panduan Step-by-Step Modifikasi

### Step 1: Backup File Original
```bash
cd /mnt/projects/apkful_analysis/apktool_output

# Backup semua file yang akan dimodifikasi
cp smali_classes6/com/michatapp/pay/PaymentRightStatus.smali smali_classes6/com/michatapp/pay/PaymentRightStatus.smali.bak
cp smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali.bak
cp smali_classes6/com/michatapp/pay/i.smali smali_classes6/com/michatapp/pay/i.smali.bak
cp smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali.bak
cp smali_classes6/com/michatapp/pay/ListConfig.smali smali_classes6/com/michatapp/pay/ListConfig.smali.bak
```

### Step 2: Modifikasi PaymentRightStatus.smali

Buka file dan cari method `inValidityPeriod()Z`, ganti seluruh method dengan:
```smali
.method public final inValidityPeriod()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

Cari method `expired()Z`, ganti seluruh method dengan:
```smali
.method public final expired()Z
    .locals 1

    const/4 v0, 0x0

    return v0
.end method
```

### Step 3: Modifikasi GoldenBoothStatus.smali

Sama seperti PaymentRightStatus, ubah:
- `inValidityPeriod()Z` → return 0x1 (true)
- `expired()Z` → return 0x0 (false)

### Step 4: Modifikasi i.smali (PaymentManager)

Cari method `E()Z` (sekitar line 266), ganti dengan:
```smali
.method public static final E()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

Cari method `h()Z` (sekitar line 398), ganti dengan:
```smali
.method public static final h()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

**OPSIONAL - Modifikasi q()I untuk hardcode VIP status:**
Cari method `q()I` (sekitar line 472), ganti dengan:
```smali
.method public static final q()I
    .locals 1

    const/16 v0, 0xc8

    return v0
.end method
```

### Step 5: Modifikasi PeopleMatchUserMemberInfo.smali

Cari method `isMember()Z`, ganti dengan:
```smali
.method public final isMember()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

### Step 6: Rebuild APK
```bash
cd /mnt/projects/apkful_analysis

# Rebuild
apktool b apktool_output -o michat_modified.apk

# Jika error, coba dengan flag --use-aapt2
apktool b apktool_output -o michat_modified.apk --use-aapt2
```

### Step 7: Sign APK
```bash
# Generate keystore (jika belum ada)
keytool -genkey -v -keystore michat-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias michat-alias

# Sign dengan apksigner
apksigner sign --ks michat-key.jks --out michat_signed.apk michat_modified.apk

# ATAU sign dengan jarsigner (legacy)
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore michat-key.jks michat_modified.apk michat-alias

# Kemudian zipalign
zipalign -v 4 michat_modified.apk michat_aligned.apk
```

### Step 8: Install dan Test
```bash
# Uninstall versi original dulu
adb uninstall com.michatapp.im

# Install versi modifikasi
adb install michat_signed.apk
```

---

## Troubleshooting

### Error: "Cannot find source file"
- Pastikan tidak ada typo di path file smali

### Error: "Invalid register"
- `.locals` harus sesuai dengan jumlah register yang digunakan
- Untuk return sederhana, gunakan `.locals 1`

### Error saat rebuild "W: Could not decode..."
- Coba tambahkan flag `--use-aapt2`
- Atau gunakan versi apktool yang lebih baru

### App crash saat dibuka
- Kemungkinan ada signature verification
- Coba cari method yang melakukan signature check dan bypass

### Fitur tetap terkunci setelah modifikasi
- Kemungkinan ada server-side validation
- Cek apakah ada API call yang memvalidasi status

### Installation failed: INSTALL_FAILED_UPDATE_INCOMPATIBLE
- Uninstall versi original terlebih dahulu
- `adb uninstall com.michatapp.im`

---

## Verifikasi Modifikasi

Setelah rebuild, verifikasi dengan:
```bash
# Decode ulang APK hasil
apktool d michat_signed.apk -o verify_output

# Cek apakah modifikasi tersimpan
grep -A5 "inValidityPeriod" verify_output/smali_classes6/com/michatapp/pay/PaymentRightStatus.smali
```

Output yang diharapkan:
```smali
.method public final inValidityPeriod()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

---

## Ringkasan Modifikasi

| File | Method | Original Return | Modified Return |
|------|--------|-----------------|-----------------|
| PaymentRightStatus.smali | inValidityPeriod()Z | status == 1 | true (0x1) |
| PaymentRightStatus.smali | expired()Z | status == 2 | false (0x0) |
| GoldenBoothStatus.smali | inValidityPeriod()Z | status == 1 | true (0x1) |
| GoldenBoothStatus.smali | expired()Z | status == 2 | false (0x0) |
| i.smali | E()Z | q() == 200 | true (0x1) |
| i.smali | h()Z | q() == 200 | true (0x1) |
| i.smali | q()I | dynamic lookup | 200 (0xc8) |
| PeopleMatchUserMemberInfo.smali | isMember()Z | field check | true (0x1) |

---

*Report selesai - Total 7 file dengan 8+ method untuk dimodifikasi*
