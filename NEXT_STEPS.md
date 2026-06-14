# MiChat VIP Bypass - Langkah Selanjutnya

## Status Saat Ini (UPDATED)

### ✅ File yang SUDAH Dipatch:
1. **PaymentRightStatus.smali** - `inValidityPeriod()`, `expired()`, `getStatus()` ✅
2. **GoldenBoothStatus.smali** - `inValidityPeriod()`, `expired()`, `getStatus()` ✅
3. **PeopleMatchUserMemberInfo.smali** - `isMember()` ✅
4. **ListConfig.smali** - `getShowMembershipIcon()` ✅
5. **i.smali** - `E()`, `h()`, `q()` ✅ (Block Ads)
6. **MainTabsActivity.smali** - Skip BindAccountActivity launch ✅
7. **is5.smali** - Skip Google bind navigation ✅
8. **lc0.smali** - Method `U()` silenced (hide "Sesi koneksi habis") ✅
9. **IdolChatterActivity.smali** - Method `T2()` silenced ✅

### ✅ REBRANDING:
- App name → "Support Xiaomi"
- Splash screen → Plain color (no logo)
- Launcher icon → Plain green icon

---

## LANGKAH YANG HARUS DILAKUKAN

### Step 1: Copy APK Original ke Working Directory
```bash
cp /home/azzuravn/Downloads/apkfull.apk /mnt/projects/apkful_analysis/
```

### Step 2: Re-decode APK (Fresh Start)
```bash
cd /mnt/projects/apkful_analysis
rm -rf apktool_output
apktool d apkfull.apk -o apktool_output
```

### Step 3: Patch Semua File Smali

#### 3.1 Patch PaymentRightStatus.smali
**File:** `apktool_output/smali_classes6/com/michatapp/pay/PaymentRightStatus.smali`

**Cari dan ganti method `inValidityPeriod()Z`:**
```smali
# ORIGINAL:
.method public final inValidityPeriod()Z
    .locals 2
    iget v0, p0, Lcom/michatapp/pay/PaymentRightStatus;->status:I
    const/4 v1, 0x1
    if-ne v0, v1, :cond_0
    goto :goto_0
    :cond_0
    const/4 v1, 0x0
    :goto_0
    return v1
.end method

# GANTI DENGAN:
.method public final inValidityPeriod()Z
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

**Cari dan ganti method `expired()Z`:**
```smali
# ORIGINAL:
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

# GANTI DENGAN:
.method public final expired()Z
    .locals 1
    const/4 v0, 0x0
    return v0
.end method
```

**Cari dan ganti method `getStatus()I`:**
```smali
# ORIGINAL:
.method public final getStatus()I
    .locals 1
    iget v0, p0, Lcom/michatapp/pay/PaymentRightStatus;->status:I
    return v0
.end method

# GANTI DENGAN:
.method public final getStatus()I
    .locals 1
    const/4 v0, 0x1
    return v0
.end method
```

---

#### 3.2 Patch GoldenBoothStatus.smali
**File:** `apktool_output/smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali`

**Patch sama seperti PaymentRightStatus:**
- `inValidityPeriod()Z` → return `0x1` (true)
- `expired()Z` → return `0x0` (false)
- `getStatus()I` → return `0x1`

---

#### 3.3 Patch i.smali (PaymentManager) ⚠️ PALING PENTING
**File:** `apktool_output/smali_classes6/com/michatapp/pay/i.smali`

**Cari method `E()Z` (sekitar line 266) dan ganti SELURUH method:**
```smali
# GANTI SELURUH METHOD DENGAN:
.method public static final E()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

**Cari method `h()Z` (sekitar line 372) dan ganti SELURUH method:**
```smali
# GANTI SELURUH METHOD DENGAN:
.method public static final h()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

**OPSIONAL - Cari method `q()I` (sekitar line 444) dan ganti SELURUH method:**
```smali
# GANTI SELURUH METHOD DENGAN:
.method public static final q()I
    .locals 1

    const/16 v0, 0xc8

    return v0
.end method
```

---

#### 3.4 Patch PeopleMatchUserMemberInfo.smali
**File:** `apktool_output/smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali`

**Cari dan ganti method `isMember()Z`:**
```smali
# GANTI DENGAN:
.method public final isMember()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

---

#### 3.5 Patch ListConfig.smali
**File:** `apktool_output/smali_classes6/com/michatapp/pay/ListConfig.smali`

**Cari dan ganti method `getShowMembershipIcon()Z`:**
```smali
# GANTI DENGAN:
.method public final getShowMembershipIcon()Z
    .locals 1

    const/4 v0, 0x1

    return v0
.end method
```

---

### Step 4: Rebuild APK
```bash
cd /mnt/projects/apkful_analysis
apktool b apktool_output -o michat_modified.apk
```

Jika error, coba:
```bash
apktool b apktool_output -o michat_modified.apk --use-aapt2
```

---

### Step 5: Sign APK
```bash
# Generate keystore (sekali saja)
keytool -genkey -v -keystore michat-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias michat-alias -storepass 123456 -keypass 123456 -dname "CN=MiChat,OU=Dev,O=Dev,L=City,ST=State,C=ID"

# Sign APK
apksigner sign --ks michat-key.jks --ks-pass pass:123456 --out michat_signed.apk michat_modified.apk
```

---

### Step 6: Install APK
```bash
# Uninstall original dulu
adb uninstall com.michatapp.im

# Install yang sudah dimodifikasi
adb install michat_signed.apk
```

---

## TIPS PENTING

1. **JANGAN ubah `.locals`** jika tidak perlu - cukup ganti isi method saja
2. **Pastikan ada baris kosong** sebelum dan sesudah `.end method`
3. **Gunakan editor teks** yang tidak menambah karakter tersembunyi
4. **Test satu per satu** - jika crash, revert dan coba patch file lain

---

## File Paths (Copy-Paste Ready)

```
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/PaymentRightStatus.smali
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/GoldenBoothStatus.smali
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/i.smali
/mnt/projects/apkful_analysis/apktool_output/smali_classes6/com/michatapp/pay/ListConfig.smali
/mnt/projects/apkful_analysis/apktool_output/smali_classes7/com/zenmen/palmchat/peoplematch/bean/PeopleMatchUserMemberInfo.smali
```

---

## Urutan Prioritas Patch

| # | File | Method | Efek |
|---|------|--------|------|
| 1 | PaymentRightStatus.smali | inValidityPeriod(), expired() | VIP Status Always Active |
| 2 | i.smali | E(), h() | Block Ads |
| 3 | GoldenBoothStatus.smali | inValidityPeriod(), expired() | Golden Booth Active |
| 4 | PeopleMatchUserMemberInfo.smali | isMember() | People Match Member |
| 5 | ListConfig.smali | getShowMembershipIcon() | Show VIP Icon |

---

*Dibuat: Analisis APK MiChat VIP Bypass*
