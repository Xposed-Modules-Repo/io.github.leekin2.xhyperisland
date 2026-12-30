# HyperXland

**Messages, downloads and other live activities on Xiaomi's Super Island, for the apps you choose. Made for global apps, for Global and China ROMs.**

[Türkçe aşağıda](#türkçe)

HyperXland is a root module (LSPosed) for Xiaomi HyperOS. Its message logic is built around the way global apps such as WhatsApp, Telegram, Signal, Instagram and Messenger send notifications.

> **Beta.** Tested in detail on one phone so far. See [what has been tried](#what-has-been-tried) before you install it. Download: [Releases](https://github.com/Leekin2/HyperXland/releases)

<p>
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/home.png" width="230" alt="Home page: module state, chosen apps, reply, one-time codes and downloads">
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/appearance.png" width="230" alt="Island appearance page with ready-made looks">
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/islands.png" width="230" alt="More islands page">
</p>

## What it does

- **Message islands** for the apps you pick: sender or group name, photo, last message; photos, videos and voice messages are named. The app's own notification stays untouched in the notification shade, and there is no second pop-up next to the island.
- **Reply from the island** (off by default): works with every app that offers a normal quick reply. The app does not need bubbles. Up to three quick replies can be sent with one tap.
- **Read at your own pace** (off by default): keep a message on the island until you have read it, or list the latest unread messages in its card.
- **Call island** (off by default): ongoing calls from apps such as WhatsApp and Telegram.
- **One-time codes** (off by default): the island shows only the code, with a Copy button.
- **Xiaomi reply box** (off by default): in the notification panel, Telegram, WhatsApp and most other apps get Xiaomi's own reply box and buttons.
- **Downloads and running jobs:** progress on the island. For the system download manager also pause, resume and cancel.
- **No surprises:** calls, alarms, muted chats, Do Not Disturb and the lock screen are left to HyperOS. If the island cannot be shown, the normal pop-up appears, so no message is lost.
- **More islands** (all off by default): live charging power, bars that move with your music, Bluetooth, hotspot, heart rate, unlock state, camera/microphone/location use, screen recorder, Home Assistant, always-on island, pet.
- **Appearance:** ready-made looks (Plain, iOS style, Soft glass) with one tap; size, position, background, outline, text and animation of the island; rules for full screen, landscape and swipes.
- **13 languages:** English, Türkçe, 中文, العربية, 日本語, Português (Brasil), Русский, Español, हिन्दी, বাংলা, Bahasa Indonesia, Deutsch, Français.
- **Status report** in Settings tells you why an island did not appear. It contains no message text.

## Requirements

- Xiaomi, Redmi or POCO with HyperOS 3 or 4 (Android 15 or later) and Super Island
- Root (KernelSU, SukiSU, Magisk or APatch) and LSPosed with API 101 or later
- No special System UI plugin and no HyperCeiler needed

## Installation

1. Install the APK and turn the module on in LSPosed. The recommended apps are already selected.
2. Restart the phone (restarting only System UI is enough, too). Enter your PIN afterwards.
3. Open HyperXland, pick your apps in the **Apps** tab. The list starts empty.

If System UI crashes within a minute of its start, or three times within ten minutes, the module switches itself off until you press "Try again" in the app. To remove it, turn the module off in LSPosed and restart System UI.

**LSPosed says "Safe mode"?** It turns off all modules when System UI has ended twice within a minute of its start, even if you restarted it yourself. Restart the phone; no setting is lost. The restart button in the app waits when it would be too early.

**Coming from a test version (0.1.x)?** The signature changed, so it cannot be installed over the old one. Back up your settings in the app, uninstall it, install the new version, turn the module on in LSPosed, restart and restore the backup.

**Coming from another island module?** Settings → Backup & restore → *Import from another island module* takes over your apps, settings and setting sets.

**With other modules:** if you use another module that moves notifications to the island, disable it first, or notifications will appear twice. If you use the charging, music or screen recorder island of [XApps](https://github.com/Leekin2/XApps), leave the ones here off. The reply box may be on in both.

## What has been tried

| Device | ROM | Result |
|---|---|---|
| Xiaomi 15 Ultra | China, OS4.0.5 (Android 17) | Message islands, replies, quick replies, recent messages, keep until read, codes, downloads, calls, privacy island, screen recorder, hiding the status bar, appearance: worked. Hotspot island: worked with no device connected, not tried with a connected one |
| Xiaomi Pad 8 Pro | China, OS4.0.6 (Android 17) | Loads without a crash; tests in progress |
| Xiaomi 15 Ultra (tester) | Global, OS4.0.1 (Android 17) | All parts were found and the module runs; no problem reported so far |
| Xiaomi 17 Pro Max (tester) | China, OS4.0.10 (Android 17) | Message islands and the screen recorder island work. Replying with "Island card" switched on had faults; fixed, not confirmed yet |
| Redmi Note 13 Pro+ 5G (tester) | OS3.0.303 (Android 16), modified System UI plugin | The plugin reports the island as off, so no island appears; not tried with the original plugin yet |
| 11 more ROMs (10 Global/EEA/Türkiye, 1 China), OS3.0.3 – OS4.0.100, Android 15 – 17 | system files only | All needed parts were found; **not tried on a device yet** |

## Privacy

No statistics and no ads. The app contacts the internet only for things you turn on yourself: AI summaries (your own server address and key), Home Assistant, the pet catalogue and the update check. Message text is not written to the log or to disk.

## Credits and license

HyperXland is licensed under [AGPL-3.0](https://github.com/Leekin2/HyperXland/blob/main/LICENSE).

Thanks to 1812z, the developer of [HyperIsland](https://github.com/1812z/HyperIsland), whose open-source code this project started from. It also contains parts of HyperTweak and HyperSpectrum. All notices and licenses are in [NOTICE](https://github.com/Leekin2/HyperXland/blob/main/NOTICE) and [LICENSES](https://github.com/Leekin2/HyperXland/tree/main/LICENSES).

---

# Türkçe

**Seçtiğin uygulamaların mesajları, indirmeler ve süren işler Xiaomi'nin Süper Ada'sında. Global uygulamalar için, hem Global hem Çin ROM'una göre hazırlandı.**

HyperXland, HyperOS için bir root modülüdür (LSPosed). Mesaj mantığı WhatsApp, Telegram, Signal, Instagram, Messenger gibi global uygulamaların bildirim biçimine göre kuruldu.

> **Beta.** Şimdilik yalnız bir telefonda ayrıntılı denendi. Kurmadan önce [nelerin denendiğine](#neler-denendi) bak. İndir: [Releases](https://github.com/Leekin2/HyperXland/releases)

<p>
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/home.png" width="230" alt="Ana sayfa: modülün durumu, seçilen uygulamalar, yanıt, onay kodu ve indirmeler">
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/appearance.png" width="230" alt="Hazır görünümlerle ada görünümü sayfası">
  <img src="https://raw.githubusercontent.com/Leekin2/HyperXland/main/belgeler/resim/islands.png" width="230" alt="Diğer adalar sayfası">
</p>

## Ne yapar

- **Mesaj adası:** seçtiğin uygulamalarda gönderenin veya grubun adı, fotoğrafı ve son mesaj; fotoğraf, video ve sesli mesaj adıyla yazılır. Uygulamanın paneldeki bildirimine dokunulmaz, adanın yanında ikinci bir kayan bildirim çıkmaz.
- **Adadan yanıtla** (kapalı gelir): hızlı yanıtı olan her uygulamada çalışır, baloncuk gerekmez. En çok üç hazır yanıt tek dokunuşla yollanır.
- **Acele etmeden oku** (kapalı gelir): mesaj okunana kadar adada kalabilir, kartta son okunmamış mesajlar listelenebilir.
- **Arama adası** (kapalı gelir): WhatsApp ve Telegram gibi uygulamalardaki süren aramalar.
- **Onay kodu** (kapalı gelir): ada yalnız kodu ve Kopyala düğmesini gösterir.
- **Xiaomi yanıt kutusu** (kapalı gelir): bildirim panelinde Telegram, WhatsApp ve diğer uygulamaların çoğu Xiaomi'nin kendi yanıt kutusunu ve düğmelerini alır.
- **İndirmeler ve süren işler:** ilerleme adada. Sistemin indirme yöneticisinde duraklat, devam et ve iptal de var.
- **Sürpriz yok:** arama, alarm, sessize alınmış sohbet, Rahatsız Etme ve kilit ekranı HyperOS'a bırakılır. Ada gösterilemezse normal kayan bildirim çıkar, mesaj kaybolmaz.
- **Diğer adalar** (hepsi kapalı gelir): canlı şarj gücü, şarkıyla oynayan müzik çubukları, Bluetooth, hotspot, nabız, kilit açma, kamera/mikrofon/konum kullanımı, ekran kaydı, Home Assistant, kalıcı ada, evcil hayvan.
- **Görünüm:** tek dokunuşla hazır görünümler (Sade, iOS tarzı, Yumuşak cam); adanın boyutu, yeri, arka planı, çerçevesi, yazısı ve animasyonu; tam ekran, yatay ekran ve kaydırma kuralları.
- **13 dil.** Telefonun dili bunlardan biri değilse İngilizce açılır.
- **Durum raporu** (Ayarlar'da): ada neden çıkmadı, onu söyler. İçinde mesaj metni yoktur.

## Gerekenler

- HyperOS 3 veya 4 (Android 15 ve üstü) ve Süper Ada'sı olan Xiaomi, Redmi veya POCO
- Root (KernelSU, SukiSU, Magisk veya APatch) ve API 101 veya üstü LSPosed
- Özel System UI eklentisi veya HyperCeiler gerekmez

## Kurulum

1. APK'yı kur, LSPosed'da modülü aç. Önerilen uygulamalar seçili gelir.
2. Telefonu yeniden başlat (yalnız Sistem Arayüzü'nü yeniden başlatmak da yeter). Sonra PIN'ini gir.
3. HyperXland'ı aç, **Uygulamalar** sekmesinden uygulamalarını seç. Liste boş gelir.

Sistem Arayüzü açıldıktan sonraki bir dakika içinde veya on dakikada üç kez çökerse modül kendini kapatır; uygulamadaki "Yeniden dene"ye basana kadar çalışmaz. Kaldırmak için LSPosed'da modülü kapatıp Sistem Arayüzü'nü yeniden başlat.

**LSPosed'da "Güvenli mod" mu yazıyor?** Sistem Arayüzü açıldıktan sonraki bir dakika içinde iki kez kapanırsa LSPosed bütün modülleri kapatır; onu sen yeniden başlatmış olsan bile. Telefonu yeniden başlat, hiçbir ayar silinmez. Uygulamadaki yeniden başlatma düğmesi erken basılırsa kendisi bekler.

**Test sürümünden mi (0.1.x) geçiyorsun?** İmza değişti, eskisinin üstüne kurulmaz. Uygulamada ayarlarını yedekle, eskisini kaldır, yenisini kur, LSPosed'da modülü aç, yeniden başlat ve yedeği geri yükle.

**Başka bir ada modülünden mi geçiyorsun?** Ayarlar → Yedekle ve geri yükle → *Başka ada modülünden aktar* uygulama seçimini, ayarlarını ve ayar takımlarını alır.

**Diğer modüllerle:** bildirimleri adaya taşıyan başka bir modül kullanıyorsan önce onu kapat, yoksa bildirimler iki kez çıkar. [XApps](https://github.com/Leekin2/XApps)'in şarj, müzik veya ekran kaydı adasını kullanıyorsan buradakileri kapalı bırak. Yanıt kutusu ikisinde birden açık olabilir.

## Neler denendi

| Cihaz | ROM | Sonuç |
|---|---|---|
| Xiaomi 15 Ultra | Çin, OS4.0.5 (Android 17) | Mesaj adası, yanıt, hazır yanıt, son mesajlar, okunana kadar kalma, onay kodu, indirme, arama, gizlilik adası, ekran kaydı, durum çubuğunu gizleme ve görünüm çalıştı. Hotspot adası bağlı cihaz yokken çalıştı, bağlı cihazla denenmedi |
| Xiaomi Pad 8 Pro | Çin, OS4.0.6 (Android 17) | Çökmeden yüklendi, denemeler sürüyor |
| Xiaomi 15 Ultra (denemeci) | Global, OS4.0.1 (Android 17) | Bütün parçalar bulundu, modül çalışıyor; şimdilik sorun bildirilmedi |
| Xiaomi 17 Pro Max (denemeci) | Çin, OS4.0.10 (Android 17) | Mesaj adası ve ekran kaydı adası çalışıyor. "Ada kartı" açıkken yanıt vermede kusurlar vardı; düzeltildi, daha doğrulanmadı |
| Redmi Note 13 Pro+ 5G (denemeci) | OS3.0.303 (Android 16), değiştirilmiş sistem arayüzü eklentisi | Eklenti adayı kapalı bildirdiği için ada çıkmıyor; orijinal eklentiyle henüz denenmedi |
| 11 ROM daha (10 Global/EEA/Türkiye, 1 Çin), OS3.0.3 – OS4.0.100, Android 15 – 17 | yalnız sistem dosyaları | Gereken parçaların hepsi bulundu; **cihazda henüz denenmedi** |

## Gizlilik

İstatistik ve reklam yok. Uygulama yalnız senin açtığın şeyler için internete bağlanır: yapay zekâ özeti (kendi sunucu adresin ve anahtarınla), Home Assistant, evcil hayvan kataloğu ve güncelleme denetimi. Mesaj metni günlüğe veya diske yazılmaz.

## Teşekkür ve lisans

HyperXland'ın lisansı [AGPL-3.0](https://github.com/Leekin2/HyperXland/blob/main/LICENSE).

Projenin başladığı açık kaynak kod için [HyperIsland](https://github.com/1812z/HyperIsland)'ın geliştiricisi 1812z'ye teşekkürler. HyperTweak ve HyperSpectrum'dan da parçalar içerir. Bütün bildirimler ve lisanslar [NOTICE](https://github.com/Leekin2/HyperXland/blob/main/NOTICE) ve [LICENSES](https://github.com/Leekin2/HyperXland/tree/main/LICENSES) içinde.
