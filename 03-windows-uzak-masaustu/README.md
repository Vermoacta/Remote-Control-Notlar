# 03) Windows'a Telefondan Görsel Uzak Masaüstü Erişimi (RustDesk + Tailscale)

> **English summary:** Control a Windows PC's full desktop (including Packet Tracer) from a phone over Tailscale using RustDesk's direct IP mode. Works on Windows Home too. No router ports, no third-party relay server, firewall limited to the Tailscale range.

[01-ssh](../01-ssh/README.md) ve [02-tailscale](../02-tailscale/README.md) bölümlerinde terminal erişimini kurduk. Bu bölümde amaç, **Windows masaüstünü telefondan** görsel olarak kullanmak (Packet Tracer gibi arayüzlü programlar dahil).

## Neden RustDesk + Tailscale?

- Windows'un yerleşik uzak masaüstü sunucusu (RDP) **Home** sürümünde yok. RustDesk her sürümde çalışır.
- Tailscale cihazları sanki aynı ağdaymış gibi bağladığı için RustDesk'in dış bir sunucuya ihtiyacı kalmaz ([Tailscale rehberi](https://tailscale.com/docs/solutions/access-remote-desktops-with-rustdesk)).
- Router'da port açılmaz. Yurt/mobil hat gibi ortamlarda da çalışır.

## Ön koşullar

- [02-tailscale](../02-tailscale/README.md) bölümündeki Tailscale hesabı.
- Windows PC açık ve internete bağlı (dual boot'ta Linux açıksa çalışmaz).
- Windows hesabında **şifre** olmalı.

## Adım 1: Windows'a Tailscale kur

1. [tailscale.com/download](https://tailscale.com/download) adresinden kur ve diğer cihazlarla **aynı hesapla** giriş yap.
2. Admin panelinde ([login.tailscale.com](https://login.tailscale.com)) bu cihaz için **Disable key expiry** seç.
3. Windows'un Tailscale adresini öğren (PowerShell): `tailscale ip -4` (`100.x.x.x`).

> Aynı bilgisayarın Windows ve Linux tarafı Tailscale'de **ayrı cihaz** olarak görünür.

## Adım 2: Windows'a RustDesk kur

[rustdesk.com](https://rustdesk.com) adresinden indir ve **Install** (kur) seçeneğini kullan. Servis olarak çalışır, ekran kilitliyken de bağlanabilirsin.

## Adım 3: RustDesk ayarları

**Settings → Security** bölümünde:

1. Kilitliyse **Unlock security settings** (yönetici onayı).
2. **Enable direct IP access** kutusunu işaretle.
3. **Use permanent password** seç ve uzun, rastgele bir kalıcı parola belirle.

> ⚠️ Parola uzak erişimin tek kilididir. Güçlü yap, kimseyle ve hiçbir repoda paylaşma.

## Adım 4: Güvenlik duvarını yalnızca Tailscale'e sınırla

Direct IP bağlantıları TCP **21118** portunu kullanır. Amaç portu internete değil sadece Tailscale ağına (`100.64.0.0/10`) açmak. Yönetici PowerShell'de:

```powershell
New-NetFirewallRule -DisplayName "RustDesk Direct (sadece Tailscale)" -Direction Inbound -Protocol TCP -LocalPort 21118 -RemoteAddress 100.64.0.0/10 -Action Allow
```

RustDesk'in kendi eklediği kuralı kontrol et:

```powershell
Get-NetFirewallRule -DisplayName "*RustDesk*" | Select-Object DisplayName, Enabled, Direction, Action
```

Bende `RustDesk Service` adında, uzak adres kısıtı olmayan (`Any`) **gelen bir Allow kuralı** vardı. Bu kural bizim kuralı boşa çıkarır. Uzak adresini sınırla:

```powershell
Get-NetFirewallRule -DisplayName "RustDesk Service" | Where-Object Direction -eq Inbound | Set-NetFirewallRule -RemoteAddress 100.64.0.0/10
```

Doğrulama (`RemoteAddress` artık `Any` olmamalı, `100.64.0.0/255.192.0.0` benzeri görünür, bu `/10` ile aynıdır):

```powershell
Get-NetFirewallRule -DisplayName "RustDesk Service" | Where-Object Direction -eq Inbound | Get-NetFirewallAddressFilter
```

> RustDesk güncellenince kural değişebilir. **Her güncellemeden sonra bu kontrolü tekrarla.**

## Adım 5: Güç ayarları

PC'yi açık bırakıp uzaktan erişmek için uyumamalı.

1. `Win + R` → `powercfg.cpl` → **Kapak kapatıldığında ne olacağını seçin**.
2. Kapak kapatıldığında **Hiçbir şey yapma** (fişe takılıyken, istersen pilde de).
3. Uykuyu **Hiçbir zaman** yap.

> Komut satırıyla (`powercfg /change ...`) denedim ama sorguda değeri göremedim, bu yüzden doğrulamayı arayüzden yapmanı öneririm.
> Fişten çıkıp kapak açık kalırsa pil bitene kadar çalışır, uzaktayken PC'nin fişte olduğundan emin ol.

## Adım 6: Telefona RustDesk kur

> ⚠️ Play Store'da "RustDesk" aratınca **taklit uygulamalar** çıkabiliyor. Uzak erişim uygulamaları risklidir, resmî kaynaktan kur: [rustdesk.com](https://rustdesk.com) üzerindeki Android bağlantısı veya [resmî GitHub sürümleri](https://github.com/rustdesk/rustdesk/releases). Paket kimliği `com.carriez.flutter_hbb` olmalı.

GitHub'dan APK kurduysan (ör. `rustdesk-<sürüm>-aarch64-signed.apk`):
- Kurulum bitince "bilinmeyen kaynaklardan yükleme" iznini **geri kapat**.
- APK otomatik güncellenmez, yeni sürümde elle güncelle.

## Adım 7: Bağlan

1. Telefonda Tailscale **bağlı** olsun.
2. RustDesk'te uzak ID kutusuna Windows'un `100.x.x.x` adresini yaz → **Connect**.
3. Kalıcı parolayı gir.

## Test sonuçlarım

- Packet Tracer **tüm işlevleriyle** çalıştı (topoloji kurma, CLI, ping).
- Mobil veri **stabilken** gecikme neredeyse hissedilmiyordu. Hat kötüleşince takılma ve yavaşlama oldu, yani darboğaz RustDesk değil bağlantı kalitesi.
- **Gayriresmî ölçüm yöntemi:** Arkada hareketli bir duvar kâğıdı çalıştırınca (yağmur animasyonu) bağlantı kalitesi bozulduğunda hemen fark ediliyor.

## Bilinen sınırlamalar ve ipuçları

- Uzak oturum için **düz duvar kâğıdı** kullanmak veri tüketimini ve takılmayı azaltır
## Kısıtlı ağlarda kullanımTailscale'in engellendiği ağlar için: [WARP + Tailscale + RustDesk](kisitli-aglar.md)
- RustDesk oyun için tasarlanmış bir araç değil. Hızlı aksiyon oyunlarında gecikme beklenir.
- Dual boot'ta Linux açıksa Windows tarafına erişim olmaz.
- Windows **Pro** sürümünde yerleşik RDP de kullanılabilir (bu rehberde **denenmedi**).
