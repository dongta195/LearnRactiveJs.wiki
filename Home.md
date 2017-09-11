Welcome to the LearnRactiveJs wiki!

## 1.Nested Properties

## 2.Event
`{{number}} <button on-click="@this.add('number')">+</button>`

@this is a reference to the Ractive.js instance that is controlling the template, so you can call any methods on the Ractive.js API with the @this special reference. Since @this is a very common reference, it also has an ever so slightly shorter shorthand @. @this.toggle('visible') and @.toggle('visible') are equivalent.
