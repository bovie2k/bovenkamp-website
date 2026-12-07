---
title: "Certificate PFX to Cert and Key"
date: 2024-10-24 12:42:46
slug: certificate-pfx-to-cert-and-key
wp_status: publish
wp_link: https://bovenkamp.us/2024/10/certificate-pfx-to-cert-and-key/
categories: ["System Administration"]
layout: post
---

```
openssl pkcs12 -in certname.pfx -nocerts -out certname-encrypted.key
openssl rsa -in certname-encrypted.key -out certname.key
openssl pkcs12 -in certname.pfx -clcerts -nokeys -out certname.crt
openssl pkcs12 -in certname.pfx -nokeys -nodes -cacerts -out certname-ca-bundle.crt
```

Use the openssl commands above to convert a windows .pfx certificate into separate Certificate and Key files. You will need the password for the .pfx.
