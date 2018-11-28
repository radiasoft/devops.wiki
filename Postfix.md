# Postfix 

Some hints

## Finding a deferred message

```sh
postqueue -p | less
```
## Resending a deferred message

```sh
f=abcdefghij
postsuper -h $f
postcat -qbh $f | /usr/sbin/sendmail foo@example.com
```

## Deleting a deferred message

```sh
postsuper -d abcdefghij
```
