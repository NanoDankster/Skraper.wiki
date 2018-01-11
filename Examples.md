You can send me a direct message on Discord (**`Nano#1334`**) for your examples!

---

##### Example 1
```vb
command /skraper <text>:
    trigger:
        set {_query} to arg-1
        set {_url} to "https://www.youtube.com/results?search_query=%{_query}%"
        set {_agent} to "Mozilla/5.0"
        set {_timeout} to 10000
        set {_referer} to "https://www.google.com"
        request document from {_url} with user agent {_agent} and timeout {_timeout} and referrer {_referer}
        set {_doc} to last received document
        send {_doc}
```