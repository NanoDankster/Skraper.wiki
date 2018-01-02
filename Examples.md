Send me a DM on Discord for your examples!
"Nano#1334"

---

Example by the author:
```java
command skraper-test:
    trigger:
        request doc from "http://www.google.com"
        set {_document} to last received doc
        set {_elements::*} to elements "a[href]" of doc {_document}
        loop {_elements::*}:
            send "Tag: %html tag name of loop-value% - Link: %attribute ""abs:href"" of loop-value%"
```