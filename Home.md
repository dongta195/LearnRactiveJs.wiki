Welcome to the LearnRactiveJs wiki!

## 1.Nested Properties

## 2.Event
`{{number}} <button on-click="@this.add('number')">+</button>`

@this is a reference to the Ractive.js instance that is controlling the template, so you can call any methods on the Ractive.js API with the @this special reference. Since @this is a very common reference, it also has an ever so slightly shorter shorthand @. @this.toggle('visible') and @.toggle('visible') are equivalent.

@node = Like the @event reference, you can access any properties or methods of the DOM element or even pass it as an argument to another function using @node.

> <input value="example" on-focus="@node.select()" />

## 3. Iteractive
[Prototype](https://toidicodedao.com/2016/02/02/series-javascript-sida-po-ro-to-tai-prototype-la-cai-gi/)