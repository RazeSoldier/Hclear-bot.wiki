Hclear-bot can handle the following situations:
## multiple-unclosed-formatting-tags lint errors
### Scenario 1
#### Scenario 1.1
##### Error wikitext
```html
<s>test<s>
```
##### Fixed wikitext
```html
<s>test</s>
```
#### Scenario 1.2
##### Error wikitext
```html
<s>test
```
##### Fixed wikitext
```html
<s>test</s>
```
#### Scenario 1.3
##### Error wikitext
```html
<s>test<s>foo<s>
```
##### Fixed wikitext
```html
<s>testfoo</s>
```
### Scenario 2
#### Scenario 2.1
##### Error wikitext
```html
<s>test<s>foo</s>
```
```html
<s>test<s>foo<s>123<s>456</s>
```
##### Fixed wikitext
```html
<s>testfoo</s>
```
```html
<s>testfoo123456</s>
```
#### Scenario 2.2
##### Error wikitext
```html
<s>test<s>foo<s>123</s>
```
```html
<s>test<s>foo<s>123<s>456<s>789</s>
```
##### Fixed wikitext
```html
<s>test</s>foo<s>123</s>
```
```html
<s>test</s>foo<s>123</s>456<s>789</s>
```