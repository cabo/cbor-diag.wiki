

## Convert from cbor hex to diagnostic notation:

```
echo '8402011a386ffe2802' | xxd -r -p | cbor2diag.rb
```

Output:

```
[2, 1, 946863656, 2]
```