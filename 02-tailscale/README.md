# 02) Tailscale ile Farklı Ağlardan Uzaktan Erişim
> **English summary:** Use Tailscale (built on WireGuard) to reach your Kali PC from a phone over different networks without opening any router ports, then lock SSH down to the Tailscale interface only with `ufw`.

[01-ssh](../01-ssh/README.md) bölümünde aynı ağdaki cihazlara SSH ile bağlandık.
Bu bölümde amaç: **PC (Kali) ve telefon farklı ağlardayken bile** (mobil veri,
cafe Wi-Fi'ı, okul ağı vb.) PC'ye güvenle bağlanmak.

## Neden Tailscale?

- Yurt/mobil hat gibi ağlarda modem erişimi ve port yönlendirme yoktur, ayrıca
  operatör NAT'ı (CGNAT) arkasında olunur. Bu yüzden klasik "kendi VPN sunucumu
  evde kurayım" yöntemi çalışmaz.
- Tailscale, WireGuard'ın üstüne kuruludur ve NAT geçişi ile anahtar dağıtımını
  senin yerine yapar. **Router'da port açmak gerekmez.**
- Her cihaza sabit bir `100.x.x.x` adresi verilir. Hotspot veya Wi-Fi değişse
  bile bu adres **cihaza** bağlıdır, ağa değil, yani değişmez.

## Ön koşullar

- [01-ssh](../01-ssh/README.md) bölümü tamamlanmış olmalı (SSH sunucusu ve anahtarla giriş).
- PC'de **Kali açık** olmalı (Windows'a girilmişse çalışmaz).
- Her iki cihazda bir Tailscale hesabı (Google/GitHub/Microsoft ile giriş).

## Adım 1: PC'ye Tailscale'i kur (Kali)

Scripti doğrudan çalıştırmak yerine önce indirip okumak iyi bir alışkanlıktır:

```bash
curl -fsSL https://tailscale.com/install.sh -o tailscale-install.sh
less tailscale-install.sh      # okuyup q ile çık
sh tailscale-install.sh
```

Hesaba bağla:

```bash
sudo tailscale up
```

Terminalde bir link çıkar. Linki tarayıcıda aç, giriş yap ve cihazı onayla.

Kontrol:

```bash
tailscale status     # cihaz listesi
tailscale ip -4      # PC'nin 100.x.x.x adresi
```

## Adım 2: Telefona Tailscale'i kur

- Play Store/App Store'dan **Tailscale** uygulamasını indir.
- **Aynı hesapla** giriş yap ve bağlantıyı aç.
- Cihaz listesinde Kali'yi görmelisin.

> Not: Android/iOS aynı anda tek VPN çalıştırır. Başka bir VPN açıksa Tailscale kopar.

## Adım 3: Bağlan

Termux'tan:

```bash
ssh kullanici_adin@100.x.x.x
```

Önceki bölümde oluşturduğun SSH anahtarı **aynen çalışır**. Tailscale kimlik
doğrulamayı değiştirmez, sadece paketlerin gittiği yolu değiştirir.

Hangi yoldan bağlandığını doğrulamak için SSH oturumundayken PC'de:

```bash
echo $SSH_CONNECTION    # ilk adres 100. ile başlıyorsa tünel kullanılıyor
```

## Adım 4: Gerçek test (farklı ağlar)

1. Laptopu **başka bir Wi-Fi'a** bağla (ben bir arkadaşımın ağını kullandım).
2. Telefonda hotspot ve Wi-Fi'ı kapat, sadece **mobil veri** açık kalsın.
3. Telefonda Tailscale bağlı olsun.
4. Termux'tan `ssh kullanici_adin@100.x.x.x` dene.

**Sonucum:** Bağlantı neredeyse anında kuruldu. PC'nin masaüstünde uzaktan bir
dosya oluşturarak komutların gerçekten PC'de çalıştığını doğruladım. Laptop
hotspot'tan arkadaşın Wi-Fi'ına geçse de Tailscale adresi **değişmedi**.

## Adım 5: Açılışta otomatik çalışma ve uykuyu engelleme

PC'yi açık bırakıp uzaktan erişmek için:

Servis açılışta başlamalı. Servisin adı `tailscale` değil **`tailscaled`**:

```bash
systemctl is-enabled tailscaled          # enabled yazmalı
sudo systemctl enable --now tailscaled   # değilse
```

Laptop uykuya geçmemeli:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Kapak kapanınca uyumaması için:

```bash
sudo nano /etc/systemd/logind.conf
```

Şu satırları bul, başındaki `#`'yi sil ve değerlerini `ignore` yap:

```
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

Sonra `sudo reboot`. Masaüstünün kendi güç yöneticisinde de kapak ayarını
"hiçbir şey yapma" olarak ayarla.

Cihaz anahtarı yaklaşık 180 günde dolar. [Tailscale admin panelinde](https://login.tailscale.com)
laptopun yanındaki `...` menüsünden **Disable key expiry** seç.

## Adım 6: Güvenlik duvarı ile sertleştirme (ufw)

Amaç: SSH portunu cafe, okul gibi güvenilmez ağlarda **hiç görünmez** yapmak.
Sadece Tailscale arayüzünden SSH'a izin verilir. Kendini kilitlememek için komutları
**Tailscale adresiyle açılmış** bir oturumdan uygula.

```bash
ip a | grep tailscale        # tailscale0 arayüzünü doğrula

sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Çıktıda `Default: deny (incoming), allow (outgoing)` ve
`22/tcp on tailscale0 ALLOW IN` satırlarını görmelisin.

**Doğrulama:**

1. İkinci bir Termux penceresi aç, `ssh kullanici_adin@100.x.x.x` ile girebildiğini
   gör, sonra ilk pencereyi kapat.
2. PC'nin yerel adresini bul (`ip a`, `192.168.x.x` veya `10.x.x.x`).
3. Termux'ta `ssh kullanici_adin@YEREL_IP` dene. `Connection timed out` gelmeli.

**Sonucum:** Yerel adres engellendi, Tailscale adresi çalıştı.

> ⚠️ Bir şey ters giderse ve PC'nin başındaysan: `sudo ufw disable`

> ⚠️ Bedeli: Tailscale bozulursa PC'ye başka bir uzaktan yol kalmaz.
> Uzağa gitmeden önce Tailscale adresiyle girebildiğini her seferinde doğrula.

## Bilinen sınırlamalar

- PC kapalıysa, Windows'a girilmişse veya internetsizse erişim yoktur.
- Telefonda başka bir VPN açılırsa Tailscale kopar.
- Tailscale'in koordinasyon sunucularına bağımlıdır. Tam bağımsızlık için
  kendi sunucunda WireGuard kurmak gerekir (sonraki bölüm).
- Laboratuvar (HTB/THM gibi) VPN'i ile birlikte kullanımı henüz **denenmedi**.

## Hesap güvenliği

- Tailscale'e giriş yaptığın hesaba (Google/GitHub) **2FA** aç. Bu hesap ele
  geçerse tüm ağın açılır.
- Telefonun kilidini güçlü tut. Private key Termux'ta durur.

## Sorun giderme

- **`systemctl is-enabled tailscale` → not-found:** Servisin adı `tailscaled`.
- **Telefonda PC görünmüyor:** İki cihazda da aynı hesaba giriş yapıldığını kontrol et.
- **Connection timed out:** Telefonda Tailscale'in bağlı olduğundan ve PC'nin
  çevrimiçi olduğundan emin ol (`tailscale status`).
- **Connection refused:** `systemctl is-active ssh` ile SSH servisini kontrol et.
