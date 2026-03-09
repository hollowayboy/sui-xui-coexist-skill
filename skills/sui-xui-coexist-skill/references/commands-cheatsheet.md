# Commands Cheatsheet

## Service status

```bash
systemctl status s-ui x-ui --no-pager
systemctl restart s-ui
systemctl restart x-ui
```

## Logs

```bash
journalctl -u s-ui -n 100 --no-pager
journalctl -u x-ui -n 100 --no-pager
```

## Port inspection

```bash
ss -ltnp | grep -E ':(80|443|2053|2054|2096|2097)\b'
```

## s-ui

```bash
/usr/local/s-ui/sui setting -show
/usr/local/s-ui/sui uri
```

## x-ui

```bash
/usr/local/x-ui/x-ui setting -show true
/usr/local/x-ui/x-ui setting -getCert true
/usr/local/x-ui/x-ui cert -webCert /root/cert/<domain>/fullchain.pem -webCertKey /root/cert/<domain>/privkey.pem
```

## DNS/public IP

```bash
getent ahosts <domain>
curl -4 https://icanhazip.com
```

## Certificate inspection

```bash
ls -l /root/cert/<domain>/
openssl x509 -in /root/cert/<domain>/fullchain.pem -noout -subject -issuer -dates
```
