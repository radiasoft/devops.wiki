# Amazon Web Services (AWS)

## Verify ssh key fingerprint

You have to convert the ssh private key to [PEM format](https://knowledge.digicert.com/solution/SO26449.html) then [DER format](https://knowledge.digicert.com/solution/SO26449.html), and finally compute md5:

```sh
ssh-keygen -e -m PEM -f ~/.ssh/id_rsa | openssl rsa -RSAPublicKey_in -outform DER | openssl md5 -c
```
