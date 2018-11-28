# Postfix 

Some hints

## Finding a message

```sh
postqueue -p | less
```
## Resending a deferred message

```sh
f=abcdefghij
postsuper -h $f
postcat -qbh $f | /usr/sbin/sendmail foo@example.com
```

