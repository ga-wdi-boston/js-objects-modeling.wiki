jrhorn424 commented on May 18, 2016:

I really enjoyed @berziiii's presentation.

In particular, when demoing modeling a laptop, he scaffolded adding behavior like togglePower() and installSoftware() by defining these functions outside the object and referring to the previously created object literal inside the bodies of the function.
```js
let laptop = { /*...*/ };
const togglePower = function () {
  laptop.status === 'on' ? 'off' : 'on';
}
```
This gave us a chance to talk about encapsulation. We're hiding the "JavaScript" details of toggling power inside a well-named function that made sense in our domain.

Next, we noted our functions were related to our laptop but we had no way of knowing that from the source code. So, we could further encapsulate our behavior by adding it to the laptop itself.
```diff
let laptop = { 
/* ... */
  togglePower: function () {
-    laptop.status === 'on' ? 'off' : 'on';
+    this.status === 'on' ? 'off' : 'on';
  }
};
```
And we were presented an opportunity to use this without explaining it (which is the domain of `js-objects-this`).