You will find below the tree structure of the application's main files followed by their detailed description.
```
📄 index.html

📁 js
↳ 📄 helpers.js
↳ 📄 app.js
↳ 📄 store.js
↳ 📄 model.js
↳ 📄 template.js
↳ 📄 view.js
↳ 📄 controller.js

📁 node_modules

📁 test
↳ 📄 ControllerSpec.js
↳ 📄 SpecRunner.html
```


## index.html :
HTML file structuring the display of the application and imports JS files.
## js :
Core folder containing all the JS files used for the proper functioning of the application.
### helper.js :
Helper is a homemade framework, lighter thant a complete framework (like JQuery) because it only contains the useful functions for the application. It's important to know it for understund the others JS files.

* qs (selector, scope) : contraction of querySelector. Return the first element matching in the DOM.

    note: if scope is not defined document is used.

* qsa (selector, scope) : contraction of querySelectorAll. Return a list of elements matching in the DOM.

    note: if scope is not defined document is used.

* $on (target, type, callback, useCapture) : it's an addEventListener function. Add a eventListener to the target.

    note: useCapture is optional.

* $delegate (target, selector, type, handler) : it's an complex addEventListener. He use qsa & $on helper function. Add eventListener to an actual DOM element or a future DOM element.

* $parent (element, tagName) : this function return the parent of the element if he got it.

### app.js :
### store.js :
### model.js :
### template.js :
### view.js :
### controller.js :
