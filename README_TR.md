# MultiRecoveryBuilder

GitHub Actions üzerinde **OrangeFox, TWRP, PBRP ve SHRP** recovery'lerini tek bir workflow ile derleyen araç. Bilgisayara gerek yok: cihazının device tree'sini ve manifest dalını seç, **Run workflow**'a bas, çıktılar Release olarak yüklensin.

## Ne işe yarar?

- Dört recovery projesini tek yerden derler: **OrangeFox**, **TWRP**, **PBRP**, **SHRP**
- Manifest dalını listeden seçersin (Android 5.1'den 14.1'e kadar, projeye göre)
- İstersen kendi manifest URL'ni ve dalını kullanırsın (Custom manifest)
- Özel (private) device tree'leri destekler
- Samsung OneUI 7 için reboot yamasını isteğe bağlı uygular
- Eksik kütüphane kontrolü (LDCHECK) yapabilir
- Derleme bitince çıktıları otomatik olarak **Release**'e yükler

## Çıktılar

Her build'de Release'e şu dosyalar yüklenir:

| Dosya | Ne için |
|---|---|
| `*.img` | Ham recovery/boot/vendor_boot imajı |
| `*-flashable.zip` | Mevcut bir custom recovery içinden "Install" ile flashlanır |
| `*-odin.tar` | Odin'de AP slotuna yüklenir (Samsung) |
| `*-fastboot.zip` | Bilgisayardan flash için paket: img, fastboot araçları, `flash.bat` ve `flash.sh` |
| MD5 listesi | Release açıklamasında |

> Flashable zip imzasızdır ve ilgili bölümü (recovery / boot / vendor_boot) otomatik bulur. Cihazına flashlamadan önce yedek al.

## Kullanım

1. Bu repoyu **fork'la** (workflow yalnızca repo sahibi çalıştırınca çalışır).
2. Device tree'n özelse, **Settings → Secrets and variables → Actions** altına `OZEL_TOKEN` adında bir secret ekle (GitHub Personal Access Token, tree reposunu okuma yetkisi yeterli).
3. **Actions** sekmesinden workflow'u seç ve **Run workflow**'a bas.
4. Alanları doldur:

| Alan | Açıklama |
|---|---|
| `RECOVERY` | OrangeFox / TWRP / PBRP / SHRP |
| `MANIFEST_BRANCH` | Manifest dalı. Seçtiğin projenin adıyla başlayan satırı seç (örn. `TWRP: twrp-12.1`) |
| `CUSTOM_MANIFEST` | İşaretlersen listedeki dal yok sayılır, aşağıdaki iki alan kullanılır |
| `CUSTOM_MANIFEST_URL` | Özel manifest adresi (`https://...`). Boşsa projenin varsayılanı |
| `CUSTOM_MANIFEST_BRANCH` | Özel manifest dalı (örn. `twrp-14.1`) |
| `DEVICE_TREE` | Device tree URL'si (`https://...`) |
| `DEVICE_TREE_BRANCH` | Device tree dalı |
| `PRIVATE_TREE` | İşaretliyse tree `OZEL_TOKEN` ile klonlanır, release'te tree linki gizlenir |
| `BUILD_TARGET` | `boot`, `recovery` veya `vendorboot` |
| `PATCH_REBOOT` | Samsung OneUI 7 reboot yaması |
| `LDCHECK` / `LDCHECKPATH` | Eksik kütüphane kontrolü ve kontrol edilecek dosya yolu |

5. Build bitince **Releases** bölümünden dosyaları indir.

## Desteklenen dallar

- **OrangeFox:** 14.1, 13.0, 12.1, 11.0, 10.0, 9.0, 8.1, 7.1, 6.0
- **TWRP:** twrp-12.1, 11, 9.0, 8.1, 7.1, 6.0, 5.1
- **PBRP:** android-12.1, 11.0, 10.0, 9.0, 8.1, 7.1, 6.0
- **SHRP:** shrp-12.1, v3_11.0, v3_10.0, v3_9.0

Listede olmayan bir dal için **Custom manifest** seçeneğini kullan. Android 10 ve altı dallar otomatik olarak legacy (Python 2) modunda derlenir.

## İpuçları

- Proje ve manifest dalı uyuşmazsa workflow hemen hata verir. `RECOVERY` ile `MANIFEST_BRANCH`'ın aynı projeyi gösterdiğinden emin ol.
- Device tree'nde `OF_` ile başlayan yollar tırnaklıysa (`OF_FL_PATH1 := "/sys/..."`) workflow bunları build sırasında otomatik düzeltir. Yine de repodaki tree'yi tırnaksız tutmak daha temizdir.
- Bir build yaklaşık 1-2 saat sürebilir. Workflow zaman aşımı 330 dakikadır.
- Samsung cihazlarda genelde Odin (`*-odin.tar`) kullanılır. Fastboot paketi daha çok diğer markalar içindir.
- Bir hata alırsan Actions'taki log'u indirip hatanın olduğu adıma bak. Çoğu sorun device tree kaynaklıdır.
- LDCHECK kullanacaksan `tools/` klasöründe `ldcheck` ve `libneeds` dosyalarının bulunması gerekir.

## Katkıda bulunmak

Katkılar açığız:

1. Repoyu fork'la
2. Yeni bir dal aç (`git checkout -b yeni-ozellik`)
3. Değişikliklerini commit'le
4. Dalını push'la ve bir **Pull Request** aç

Hata bildirmek veya öneri yapmak için **Issues** bölümünü kullan. Hata bildirirken kullandığın recovery, manifest dalı ve log'daki hata satırını eklemen işimizi çok kolaylaştırır.

## Krediler

- [OrangeFox Recovery Project](https://orangefox.download/): sync scriptleri ve recovery kaynak kodu
- [TWRP](https://twrp.me/) ve [minimal-manifest-twrp](https://github.com/minimal-manifest-twrp): minimal manifest'ler
- [PitchBlack Recovery Project](https://github.com/PitchBlackRecoveryProject): PBRP manifest'i
- [SHRP](https://github.com/SHRP): SHRP manifest'i
- [rokibhasansagar/slimhub_actions](https://github.com/rokibhasansagar/slimhub_actions): runner disk temizliği
- [pierotofy/set-swap-space](https://github.com/pierotofy/set-swap-space): swap alanı
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release): Release yükleme
- [oliplusmzr](https://github.com/oliplusmzr): workflow ve reboot yaması

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır. Derlenen recovery projelerinin (OrangeFox, TWRP, PBRP, SHRP) kendi lisansları geçerlidir.

---

> Bu proje resmi değildir ve anılan recovery projeleriyle bağlantılı değildir. Cihazına yaptığın flash işlemlerinin sorumluluğu sana aittir.
