You can send me a direct message on Discord (**`Nano#1334`**) for your examples!

---

##### Example 1
```vb
# An example by Nano
command /skraper:
    trigger:
        request document from "https://www.google.com"
        set {_document} to last received doc
        loop elements "a[href]" of doc {_document}:
            send "Tag: %html tag name of loop-value% - Link: %attribute ""abs:href"" of loop-value%"
```