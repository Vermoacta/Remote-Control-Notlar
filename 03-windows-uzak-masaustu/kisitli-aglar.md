# Kısıtlı Ağlarda Kullanım: WARP + Tailscale + RustDesk

> **English summary:** On restricted networks that block Tailscale's login, running Cloudflare WARP alongside Tailscale and RustDesk worked in my test. This page lists the service settings needed for it to survive reboots.

Bazı ağlar (ör. okul veya kurumsal Wi-Fi) Tailscale'in oturum açma isteğini kesebilir. Bu sayfa, o durumda denediğim kurulumu ve sonuçlarını anlatır.

> Not: Bir ağın kullanım kurallarına uygunluk kullanıcının sorumluluğundadır. Gerekirse ağ yöneticisine danış.

## Sorun

Kısıtlı ağda `tailscale status` şu hatayı gösterdi: oturum kapalı, kontrol sunucusuna kayıt isteği "bağlantı karşı taraf tarafından kapatıldı" ile başarısız. `Test-NetConnection controlplane.tailscale.com -Port 443` başarılı çıktı, yani port açık ama oturum açma isteği kesiliyordu.

## Tespit edilen üç sorun

1. **`CloudflareWARP` servisi `Stopped / Disabled`'dı.** `warp-cli` servise bağlanamıyordu.
2. **Tailscale `unattended` modu kapalıydı.** Windows oturumu açılmazsa bağlantı kopabilirdi.
3. **RustDesk servisi kurulu değildi ve ayarlarda `stop-service = 'Y'` vardı.** 21118 portu hiç dinlenmiyordu. RustDesk logunda şu satır vardı: `server not started`.

## Yapılan ayarlar (yönetici PowerShell)

**WARP servisi otomatik başlasın:**

```powershell
Set-Service CloudflareWARP -StartupType Automatic
Start-Service CloudflareWARP
```

WARP tepsi uygulamasının başlangıç kaydı da Görev Yöneticisi → Başlangıç sekmesinde **etkin** olmalı.

**Tailscale oturum açılmadan da çalışsın:**

```powershell
tailscale set --unattended
```

**WARP'ın Tailscale aralığını tünele sokmadığını doğrula.** WARP'ın varsayılan Split Tunnel hariç tutma listesinde Tailscale aralığı (`100.64.0.0/10`) zaten vardı:

```powershell
warp-cli settings
```

Tailscale'in MagicDNS isimleri WARP DNS'i tarafından kesilmesin diye:

```powershell
warp-cli dns fallback add ts.net
warp-cli connect
```

**RustDesk servisi:**

1. `%APPDATA%\RustDesk\config\RustDesk2.toml` dosyasından `stop-service = 'Y'` satırını sil (`direct-server = 'Y'` kalsın).
2. Servisi kur ve başlat:

```powershell
& "C:\Program Files\RustDesk\rustdesk.exe" --install-service
```

> ⚠️ **Servisi yeniden kurunca güvenlik duvarı kuralını tekrar kontrol et.** RustDesk kuralı yeniden oluşturup uzak adres kısıtını (`100.64.0.0/10`) `Any` yapmış olabilir. Doğrulama ve düzeltme komutları [ana rehberde](README.md).

## Doğrulama (kısıtlı ağdayken)

```powershell
curl.exe -s https://www.cloudflare.com/cdn-cgi/trace
```
Çıktıda `warp=on` görmelisin.

```powershell
warp-cli tunnel stats
```
Tünel protokolü MASQUE, durum `Connected` çıktı, gecikme yaklaşık 40 ms.

```powershell
tailscale netcheck
tailscale ping 100.x.x.x
```
Bu testlerde UDP çalışıyordu ama telefonla bağlantı doğrudan değil, **aktarma sunucusu (DERP) üzerinden** kuruldu. Gecikme 170-550 ms arasındaydı (ilk paket yavaş).

```powershell
Get-NetTCPConnection -LocalPort 21118
```
Port dinleniyor (`Listen`) ve telefonun Tailscale adresinden bir bağlantı görünüyor, yani RustDesk direct IP çalışıyor.

## Kalıcılık

Üç servis de `Automatic` ayarlı: `CloudflareWARP`, `Tailscale`, `RustDesk`. WARP `always_on: true`. Yeniden başlatma sonrası oturum açılmasa bile sırasıyla bağlanırlar.

## Notlar

- WARP'ı kapatıp açmak ayarları silmez. Kısıtsız ağlarda (ev, hotspot) Tailscale WARP olmadan da çalışır.
- Yan etki: WARP açıkken bağlantı aktarma sunucusundan geçtiği için gecikme artabilir.
- RustDesk'te **"Hizmeti Durdur"** seçeneğine basma, 21118 portu kapanır.
- Uzaktan erişeceğin zamanlarda laptopun uyku moduna geçmemesini sağla.
