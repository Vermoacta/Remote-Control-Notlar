# 01) SSH ile Uzaktan Terminal Bağlantısı
> **English summary:** Set up an SSH server on Kali Linux and connect from a phone using Termux, with key-based login and password authentication disabled.

SSH, bir cihaza ağ üzerinden güvenli terminal bağlantısı kurmayı sağlar.
Bu bölümde **PC (Kali) sunucu**, **telefon (Termux) istemci** olarak kullanılır.

## Ön koşullar

- İki cihaz aynı ağda olmalı (aynı Wi-Fi/modem).
- Kali'de internet bağlantısı olmalı (paket kurmak için).
- PC'de **Kali açık olmalı** (Windows'a girilmişse SSH sunucusu çalışmaz).

## Adım 1: PC'de SSH sunucusunu kur ve başlat (Kali)

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

> Not: `enable --now` servisi hem hemen başlatır hem de açılışta otomatik çalıştırır.

Kontrol et:

```bash
systemctl is-active ssh   # ssh servisinin aktif olup olmadığını sorgular
ip a                      # PC'nin IP adresini gösterir
```

> İpucu: IP adresi modem yeniden başlayınca değişebilir. Modem arayüzünden
> PC'ye sabit IP (DHCP rezervasyonu) vermen önerilir.

## Adım 2: Telefonda SSH istemcisini kur (Termux)

```bash
pkg update && pkg upgrade -y
pkg install -y openssh
```

## Adım 3: Bağlan

```bash
ssh kullanici_adin@PC_IP_ADRESI
```

İlk bağlantıda `yes` yazıp Kali şifreni gir.

## Adım 4 (önerilir): Şifresiz giriş (SSH anahtarı)

Telefonda (Termux):

```bash
ssh-keygen -t ed25519                      # public ve private olmak üzere 1 anahtar çifti üretir
ssh-copy-id kullanici_adin@PC_IP_ADRESI    # public key'i PC'ye kopyalar, 1 kez şifre ister
```

>  **Özel anahtarı (private key) kesinlikle kimseyle paylaşma**

Artık şifresiz bağlanabilirsin:

```bash
ssh kullanici_adin@PC_IP_ADRESI
```

## Adım 5 (önerilir): Şifreli girişi kapat

Anahtarla giriş çalışıyorsa güvenliği artırmak için şifreyle girişi kapat.

>  **Önce ikinci bir terminalde anahtarla girişin çalıştığını test et.**
> Aksi halde kendini PC'nin dışında bırakabilirsin.

Kali'de:

```bash
sudo nano /etc/ssh/sshd_config
```

Şu satırları bul (başında `#` varsa kaldır) ve değiştir:

```
PasswordAuthentication no
PermitRootLogin no
```

Kaydet (Ctrl+O, Enter, Ctrl+X) ve servisi yeniden başlat:

```bash
sudo systemctl restart ssh
```

## Sorun giderme

- **Permission denied:** Kullanıcı adı veya şifre yanlış, ya da anahtar eşleşmiyor.
- **Connection refused:** PC'de SSH servisi çalışmıyor. `systemctl is-active ssh` ile kontrol et.
- **Connection timed out:** IP yanlış ya da cihazlar farklı ağda.
