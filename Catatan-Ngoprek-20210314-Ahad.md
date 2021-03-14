# Catatan Ngoprek 20210314 Ahad

Tools:

 - PC Desktop
 - Browser Firefox dan Chrome

## Steps

Gunakan add-on User Agent Switcher pada browser [Firefox](https://addons.mozilla.org/id/firefox/addon/uaswitcher/) atau [Chrome](https://chrome.google.com/webstore/detail/user-agent-switcher-for-c/djflhoibgkdhkhhcedjiklpkjnoahfmg)

Ubah User Agent menjadi mobile version. Contoh: Android Kitkat.

Kunjungi `https://ibank.bni.co.id/`, maka seharusnya akan redirect ke `https://ibank.bni.co.id/MBAWeb/FMB`.

HTTP Request pada Chrome:

```
GET / HTTP/1.1
Host: ibank.bni.co.id
Connection: keep-alive
Pragma: no-cache
Cache-Control: no-cache
sec-ch-ua: "Google Chrome";v="89", "Chromium";v="89", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 4.4.2; Nexus 4 Build/KOT49H) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/34.0.1847.114 Mobile Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
```

HTTP Response Header pada Chrome:

```
HTTP/1.1 302 Moved Temporarily
Location: /MBAWeb/FMB
Content-Length: 188
Content-Type: text/html; charset=iso-8859-1
Vary: Accept-Encoding
Content-Encoding: gzip
Strict-Transport-Security: max-age=16070400; includeSubDomains
Date: Sun, 14 Mar 2021 01:43:49 GMT
Connection: keep-alive
Set-Cookie: bnicookies=!NWw7U1uma9BEwyap0C3UqrArXxdG4Foki5Riz/3dpgsbf7ImKACUOnySGW1iQOhBiMKUVBoQfBKJKbw=; path=/; Httponly
Set-Cookie: f5avrbbbbbbbbbbbbbbbb=FCJBELNILLKCBAJKBHJNAHOEADFPHOGKAAINLBBFMNFEPKMHPDADFAJINDKIJGGOPFKALHJHHDNDDDPDKMHCIGGJJMJAKPLJKKMPJJJEPKIPEFBFAGJBEAEMJKCDBJHE; HttpOnly
```

HTTP Request pada Firefox:

```
GET / HTTP/1.1
Host: ibank.bni.co.id
User-Agent: Mozilla/5.0 (Android 11; Mobile; rv:83.0) Gecko/83.0 Firefox/83.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Upgrade-Insecure-Requests: 1
```

HTTP Response Header pada Firefox:

```
HTTP/1.1 302 Moved Temporarily
Location: /MBAWeb/FMB
Content-Length: 188
Content-Type: text/html; charset=iso-8859-1
Vary: Accept-Encoding
Content-Encoding: gzip
Strict-Transport-Security: max-age=16070400; includeSubDomains
Date: Sun, 14 Mar 2021 01:51:37 GMT
Connection: keep-alive
Set-Cookie: bnicookies=!1PiaBRV/2wYcjBap0C3UqrArXxdG4HDbAXS0nQrbbzay9nyzBsA1V8azQqjJE99dOq6+uQCSycXEN9o=; path=/; Httponly
Set-Cookie: f5avrbbbbbbbbbbbbbbbb=EICBMGLNFKDJLIBABABJFHJGGFHNABOIBKMNLNBGKDFGJOHBNEGDEDLEJBEDOPFOMEAFPLFFBIBDAPBBGBLJNEAEJHIAJPDGOLDEPNHEDAKMOBNNNGNPIDJBGCKEBAJG; HttpOnly
```

Browser auto follow location `https://ibank.bni.co.id/MBAWeb/FMB`

HTTP Request pada Chrome:

```
GET /MBAWeb/FMB HTTP/1.1
Host: ibank.bni.co.id
Connection: keep-alive
Pragma: no-cache
Cache-Control: no-cache
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 4.4.2; Nexus 4 Build/KOT49H) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/34.0.1847.114 Mobile Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
sec-ch-ua: "Google Chrome";v="89", "Chromium";v="89", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie: bnicookies=!NWw7U1uma9BEwyap0C3UqrArXxdG4Foki5Riz/3dpgsbf7ImKACUOnySGW1iQOhBiMKUVBoQfBKJKbw=; f5avrbbbbbbbbbbbbbbbb=FCJBELNILLKCBAJKBHJNAHOEADFPHOGKAAINLBBFMNFEPKMHPDADFAJINDKIJGGOPFKALHJHHDNDDDPDKMHCIGGJJMJAKPLJKKMPJJJEPKIPEFBFAGJBEAEMJKCDBJHE
```

HTTP Response Header pada Chrome:

```
HTTP/1.1 200 OK
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: deny
Content-Length: 3244
Content-Type: text/html;charset=utf-8
Content-Language: en-US
Vary: Accept-Encoding
Content-Encoding: gzip
Strict-Transport-Security: max-age=16070400; includeSubDomains
Date: Sun, 14 Mar 2021 01:43:49 GMT
Connection: keep-alive
Set-Cookie: f5_cspm=1234;
```

HTTP Request pada Firefox:

```
GET /MBAWeb/FMB HTTP/1.1
Host: ibank.bni.co.id
User-Agent: Mozilla/5.0 (Android 11; Mobile; rv:83.0) Gecko/83.0 Firefox/83.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Cookie: bnicookies=!1PiaBRV/2wYcjBap0C3UqrArXxdG4HDbAXS0nQrbbzay9nyzBsA1V8azQqjJE99dOq6+uQCSycXEN9o=; f5avrbbbbbbbbbbbbbbbb=EICBMGLNFKDJLIBABABJFHJGGFHNABOIBKMNLNBGKDFGJOHBNEGDEDLEJBEDOPFOMEAFPLFFBIBDAPBBGBLJNEAEJHIAJPDGOLDEPNHEDAKMOBNNNGNPIDJBGCKEBAJG
Upgrade-Insecure-Requests: 1
```

HTTP Response Header pada Firefox:

```
HTTP/1.1 200 OK
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: deny
Content-Length: 1937
Content-Type: text/html;charset=utf-8
Content-Language: en-US
Vary: Accept-Encoding
Content-Encoding: gzip
Strict-Transport-Security: max-age=16070400; includeSubDomains
Date: Sun, 14 Mar 2021 01:51:38 GMT
Connection: keep-alive
```

## Kesimpulan

Dari debug diatas kita buat workflow.

 - Persiapkan browser command line yang telah dimodifikasi Header agar menggunakan User Agent Mobile.
 - Website versi mobile tidak terdapat CAPTCHA.
 - Step 1. Kunjungi alamat `https://ibank.bni.co.id/`.
 - HTTP Request perlu dimodifikasi, terutama agar menggunakan mobile version.
 - Jika HTTP Response Code adalah 302 dan location adalah `/MBAWeb/FMB`, maka lanjut ke step berikutnya.
 - Selain itu maka RuntimeException.
 - Simpan cookie di Memory.
 - Step 2. Kunjungi alamat `https://ibank.bni.co.id/MBAWeb/FMB`.
 - HTTP Request perlu dimodifikasi, terutama agar menggunakan cookie.
