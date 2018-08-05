## Keepass

BAUM sırları ortak çalışılan bir keepass kopyasında tutulmaktadır. Bu alana erişim için [sistem grubu](https://github.com/orgs/omu/teams/ops) ile iletişime geçebilirsiniz.

## Master Key

Uygulama kökünde bulunan `credentials.yml.enc` dosyasını açabilmek için (geliştirme yaparken açmanız gerekli) bir `master.key`'e ihtiyacınız olacak. Bu anahtar dosyasına BAUM keepass hesabından erişilebilir.

## VPN

Harici servisler yalnızca BAUM-VPN'e açıktır. Geliştirme yaparken ihtiyaç duyacağınız bu servisleri kullanmak için BAUM-VPN'e bağlı olmalısınız. VPN erişimi için [sistem grubu](https://github.com/orgs/omu/teams/ops) ile iletişime geçin.

- Öncelikle openvpn'i kurun:

```
sudo apt-get install openvpn
```

- VPN'i başlatın:

```
sudo openvpn --config some_file.ovpn
```

- IP adresinizi kontrol edin (193.140.28.241 olmalı):

```bash
curl ifconfig.co
```
Herşey yolunda gittiyse VPN'e bağlandıktan sonra şu mesajı görmelisiniz:

```
Mon Aug  6 00:16:08 2018 Initialization Sequence Completed
```

## Dokku

Nadiren dahi olsa uygulamanın deploy edildiği makinaya operatör olarak erişmeniz gerekebilir. Makinaya erişim sağlamadan önce **geçerli bir sebebiniz** olduğundan emin olun. Ne yaptığınızdan emin değilseniz [sistem grubu](https://github.com/orgs/omu/teams/ops) ile iletişime geçin. Dokku instance'ına erişmenin sıkça kullanılan iki yolu vardır.

### 1) dokku-cli ile (tercih edilen)

```
gem install dokku-cli
git remote add beta dokku@app.omu.sh:nokul
```

Daha sonra `--remote-beta` ile komutları çalıştırabilirsiniz:

```
dokku run rails c --remote=beta
dokku run rake some_namespace:some_rake_task --remote=beta
```

gibi.

### 2) Operatör olarak

```
ssh op@193.140.28.240
dokku enter nokul web
```

Şimdilik hepsi bu :champagne:.