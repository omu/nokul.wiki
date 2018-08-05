# Master Key



# VPN

- VPN'i başlatın:

```
sudo openvpn --config some_file.ovpn
```

- IP adresinizi kontrol edin (193.140.28.241 olmalı):

```bash
curl ifconfig.co
```

# Dokku

## dokku-cli ile (tercih edilen)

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

## Operatör olarak

```
ssh op@193.140.28.240
dokku enter nokul web
```
