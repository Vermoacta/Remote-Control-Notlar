# Remote-Control-Notlar

Cihazları uzaktan kontrol etmenin yolları ve adım adım notlar.

## 1. SSH ile Uzaktan Terminal Bağlantısı

SSH, bir cihaza ağ üzerinden güvenli terminal bağlantısı kurmayı sağlar.
Bu bölümde **PC (Kali) sunucu**, **telefon (Termux) istemci** olarak kullanılır.

### Ön koşullar
- İki cihaz aynı ağda olmalı (aynı Wi-Fi/modem).
- Kali'de internet bağlantısı olmalı (paket kurmak için).

### Adım 1: PC'de SSH sunucusunu kur ve başlat (Kali)

sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh

not: ( `enable --now`: servisi hem hemen başlatır hem de açılışta otomatik çalıştırır. )

Kontrol et:

systemctl is-active ssh  --> ssh servisinin aktifliğini sorgular
ip a --> PC'nin IP adresini gösterir


### Adım 2: Telefonda SSH istemcisini kur (Termux)

pkg update && pkg upgrade -y
pkg install -y openssh


### Adım 3: Bağlan

ssh kullanici_adin@PC_IP_ADRESI

-İlk bağlantıda `yes` yazıp Kali şifreni gir.   BİTİŞ

### Adım 4 (isteğe bağlı): Şifresiz giriş (SSH anahtarı)
Telefonda (Termux):

ssh-keygen -t ed25519  --> 1 anahtar çifti üretir birisi public birisi private olmak üzere 
ssh-copy-id kullanici_adin@PC_IP_ADRESI --> public keyi PC ye kopyalar 1 kez şifre girmeni ister
NOT: özel anahtarı (private key) kesinlikle paylaşmayınız !!!
-Artık şifresiz bağlanabilirsiniz iyi günler.

### Sorun giderme
- **Permission denied:** Kullanıcı adı veya şifre yanlış, ya da anahtar eşleşmiyor.
- **Connection refused:** PC'de SSH servisi çalışmıyor. `systemctl is-active ssh` ile kontrol et.
- **Connection timed out:** IP yanlış ya da cihazlar farklı ağda.

