Saibaba Vinayakaya Namaha! Saraswati devi

### Meet the creator

* Scott Hanselman in his podcast show interviews TypeScript's creator `Anders Hejlsberg` to understand why TypeScript was created.
* This interview was recorded in Oct 2012 and can be found at https://www.hanselminutes.com/340/what-is-typescript-and-why-with-anders-hejlsberg
* Anders has created the languages `Turbo Pascal`, `Delphi` and `C#` previously and now he has led the team and the thinking for `TypeScript`.
* You can know more about him https://en.wikipedia.org/wiki/Anders_Hejlsberg

### The need for TypeScript
During the time, circa `2006-2011`, JavaScript was growing in popularity. But,

* JavaScript had no constructs to organize/structure code, such as `classes` and `modules`. 

* It does not have static type information, which is the engine that performs all modern IDE steps such as code completion, refactoring etc.

Microsoft's customers and their internal teams found it hard to create, manage/maintain large JavaScript applications. 

The TypeScript project started around 2011 to address these concerns.

### The Idea

> Why not have a language that includes concepts to structure code and extends JavaScript without losing its power and strengths.

### What is TypeScript?

> "A language for building application scale JavaScript. It is a superset of JavaScript".

### The argument for TypeScript

* Have great tooling and tooling experience by providing static type information.  

### No cost to TypeScript

* It is just a tool. Only exists for static verification and tooling experience at Development time.
* It all compiles down to JavaScript. And all the type annotation stuff is removed from.
* TypeScript does not include a runtime library.
* It has optional type annotations.

### TypeScript vs EcmaScript 6


### TypeScript vs other Tools viz. CoffeeScript, Clojure Compiler 

##### Clojure

 * Clojure uses `comments` for optional type annotations.
 * This is not intuitive, hard to make a complete type system, and make types depend on one another. 
   Also it is very verbose, looks ugly.

  > Why not make such things part of the language itself and avoid such visual disturbances?

##### CoffeeScript

 * It is a language in itself. You have to learn a whole new language.
 * Also has the basic root problem - No Static type information.

 > You already know JavaScript! You do not know the extensions. If you are an ES6 developer, you will immediately find comfort in the concepts. :)


### How to migrate existing JavaScript to TypeScript

It is not super difficult. You just rename your files to a `.ts` extension. But you might have some errors since  TypeScript provides a linter. So the linter might throw some errors.

