## Summary
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Effects
 
### Request document
Request a html document from a website with optional user agent, timeout and referer.
 
```java
request document from {_url} with user agent {_agent} and timeout {_timeout} and referrer {_referer}
```
<details><summary>Syntaxes</summary><p>
 
```java
request [html] doc[ument] (of|from) [url] %string% [(with|using) user agent %-string% [and] timeout %-integer% [and] refer[r]er %-string%]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0-BETA</td>
</table>

## Expressions
 
### Attribute of element
Get the specified attribute of an element.
 
```java
set {_attribute} to attribute "abs:href" of element {_element}
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] attribute %string% of [[html] element] %htmlelement%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0-BETA</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Body of document
Get the html body of a document as an element.
 
```java
set {_body} to html body of document {_document}
```
<details><summary>Syntaxes</summary><p>
 
```java
[html] body (of|from) [document] %htmldocument%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.2</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>htmlelement</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Elements from document or element
Get the specified elements of a document or an element.
 
```java
set {_elements::*} to elements "a[href]" of document {_document}
set {_elements::*} to elements "a[href]" of element {_element}
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] element[s] %string% (of|from) (0¦[[html] doc[ument]] %-htmldocument%|1¦[[html] element] %-htmlelement%)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0-BETA</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>htmlelement</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Head of document
Get the html head of a document as an element.
 
```java
set {_head} to html head of document {_document}
```
<details><summary>Syntaxes</summary><p>
 
```java
[html] head (of|from) [document] %htmldocument%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.2</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>htmlelement</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Inner/outer html of element
Get the inner or outer html of a htmlelement as a htmldocument.
 
```java
set {_inner} to inner html of element {_element}
set {_outer} to outer html of element {_element}
```
<details><summary>Syntaxes</summary><p>
 
```java
(0¦inner|1¦outer) html (of|from) [element] %htmlelement%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.2</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>htmldocument</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Last received document
Get the last document received from the document request effect.
 
```java
set {_document} to last received html document
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [last[ly]] [received] [html] doc[ument]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0-BETA</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>htmldocument</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Tag name of element
Get the tag name of an element.
 
```java
set {_tag} to html tag of element {_element}
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [html] tag [name] of %htmlelement%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0-BETA</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Text of element
Get the text of an element.
 
```java
set {_text} to html text of element {_element}
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [html] text of %htmlelement%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Title of document
Get the html title of a document.
 
```java
set {_title} to html title of document {_document}
```
<details><summary>Syntaxes</summary><p>
 
```java
[html] title (of|from) %htmldocument%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.2</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>