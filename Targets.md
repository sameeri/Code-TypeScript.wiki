Saibaba Vinayakaya Namaha! Saraswati devi

### What does targeting mean? 

When a compiler can output multiple kinds of code, then it is said to `target` multiple languages.

For example, a C compiler might generate code for a `MIPS` or an `x86` architecture. This means it generates code for the machine languages(instruction set) of the MIPS and the x86 machines.

###  Targeting in TypeScript

The TypeScript compiler can generate different versions of JavaScript.

By default it generates `ES3` code.

But it can generate code that pertains to `ES5`, `ES2015`, `ES2016`, `ES2017` and `ESNEXT` as well.

To generate code for various versions, we use the `--target` switch.

Let us say we have a file called `main.js` and we write code that looks like:

```ts
class Book{
    name = "sameeri"
}
```

We could compile this code to any of the specified environments, based on our needs.

```sh
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ES3' --outFile main.es3.js
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ES5' --outFile main.es5.js
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ES2015' --outFile main.es2015.js
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ES2016' --outFile main.es2016.js
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ES2017' --outFile main.es2017.js
brandon-laptop:constructs sameeri$ tsc main.ts --target 'ESNEXT' --outFile main.esnext.js
```

will yield 6 files. 

If you observe the code inside these files, you can notice that for such a simple code block, that involves a fundamental code construct, the `class`, we have two styles of code generated.


#### ES3, ES5

```js
var Book = /** @class */ (function () {
    function Book() {
        this.name = "sameeri";
    }
    return Book;
}());
``` 

#### ES2015, ES2016, ES2017, ESNEXT

```js
class Book {
    constructor() {
        this.name = "sameeri";
    }
}
```

### Thoughts

This gives us a fundamental difference between the previous versions of JavaScript (ES3, ES5) and the newer and extended versions (ES2015 or ES6, ES2016, ES2017, ESNEXT).

Previously the `class` construct has not been supported by JavaScript.

There was a need for such a construct, because the community wanted it.

To achieve this kind of functionality, the community adopted `patterns`. 

These are well known.

The standards committee started seeing such patterns and listening to the community. So in ES2015(ES6), they introduced the `class` construct.


