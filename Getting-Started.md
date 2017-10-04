Saibaba Vinayakaya namaha! Saraswati devi

### Motivation

Okay! So you are all excited and want to create TypeScript programs. You were told by someone that TypeScript is cool and this and that and that too. So you just want to write TypeScipt code and you want to be On and Running! 

Awesome! Welcome. I share that excitement too. 

### Installing TypeScript

The first step is to install TypeScript.

We can install TypeScript as an npm module. The module is called [typescript](https://www.npmjs.com/package/typescript)

Thus there is an inherent dependency on `node` and `npm`.

There are two ways to install typescript. Globally and Locally. Just like any other node module system like `gulp`.

#### Global Install

The global install allows to treat the typescript compiler `tsc` to be invoked/run from anywhere.

This is ideal, because the typescript module is a collection of language tools.

```sh
brandon-laptop:Code-TypeScript sameeri$ npm install -g typescript
/usr/local/bin/tsserver -> /usr/local/lib/node_modules/typescript/bin/tsserver
/usr/local/bin/tsc -> /usr/local/lib/node_modules/typescript/bin/tsc
+ typescript@2.5.3
updated 1 package in 1.305s

```

### What gets installed?

So, we ran the install command and now we have certain tools installed. Where are these located and whats installed?

Well, if you observe the output of the install command, you will see that information provided to you.

```sh
/usr/local/bin/tsserver -> /usr/local/lib/node_modules/typescript/bin/tsserver
/usr/local/bin/tsc -> /usr/local/lib/node_modules/typescript/bin/tsc
```

Two tools were installed. 

 * `tsc`
 * `tsserver`

`tsc` is the typescript compiler. And this is what we want to use at this point of time.

We shall discuss `tsserver` later. 

You say, Awesome! I am all ready! Let's run it.

### Running typescript

We should be able to run this command from anywhere. 

> If you were in a directory and you ran the command, but it could not find the command, mostly you forgot to specify the `-g` switch.

```sh
brandon-laptop:Code-TypeScript sameeri$ tsc
Version 2.5.3
Syntax:   tsc [options] [file ...]

Examples: tsc hello.ts
          tsc --outFile file.js file.ts
          tsc @args.txt

Options:
 -h, --help                                         Print this message.
 --all                                              Show all compiler options.
 -v, --version                                      Print the compiler's version.
 --init                                             Initializes a TypeScript project and creates a tsconfig.json file.
 -p FILE OR DIRECTORY, --project FILE OR DIRECTORY  Compile the project given the path to its configuration file, or to a folder with a 'tsconfig.json'.
 --pretty                                           Stylize errors and messages using color and context (experimental).
 -w, --watch                                        Watch input files.
 -t VERSION, --target VERSION                       Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', or 'ESNEXT'.
 -m KIND, --module KIND                             Specify module code generation: 'none', commonjs', 'amd', 'system', 'umd', 'es2015', or 'ESNext'.
 --lib                                              Specify library files to be included in the compilation: 
                                                      'es5' 'es6' 'es2015' 'es7' 'es2016' 'es2017' 'esnext' 'dom' 'dom.iterable' 'webworker' 'scripthost' 'es2015.core' 'es2015.collection' 'es2015.generator' 'es2015.iterable' 'es2015.promise' 'es2015.proxy' 'es2015.reflect' 'es2015.symbol' 'es2015.symbol.wellknown' 'es2016.array.include' 'es2017.object' 'es2017.sharedmemory' 'es2017.string' 'es2017.intl' 'esnext.asynciterable' 
 --allowJs                                          Allow javascript files to be compiled.
 --jsx KIND                                         Specify JSX code generation: 'preserve', 'react-native', or 'react'.
 -d, --declaration                                  Generates corresponding '.d.ts' file.
 --sourceMap                                        Generates corresponding '.map' file.
 --outFile FILE                                     Concatenate and emit output to single file.
 --outDir DIRECTORY                                 Redirect output structure to the directory.
 --removeComments                                   Do not emit comments to output.
 --noEmit                                           Do not emit outputs.
 --strict                                           Enable all strict type-checking options.
 --noImplicitAny                                    Raise error on expressions and declarations with an implied 'any' type.
 --strictNullChecks                                 Enable strict null checks.
 --noImplicitThis                                   Raise error on 'this' expressions with an implied 'any' type.
 --alwaysStrict                                     Parse in strict mode and emit "use strict" for each source file.
 --noUnusedLocals                                   Report errors on unused locals.
 --noUnusedParameters                               Report errors on unused parameters.
 --noImplicitReturns                                Report error when not all code paths in function return a value.
 --noFallthroughCasesInSwitch                       Report errors for fallthrough cases in switch statement.
 --types                                            Type declaration files to be included in compilation.
 @<file>                                            Insert command line options and files from a file.

```

So if we just run the command by itself, it throws a bunch of help and provides examples of usage.

### What version am I running?

For example, we could find what version the compiler is at, by passing in the `--version` switch.

```sh
brandon-laptop:Code-TypeScript sameeri$ tsc --version
Version 2.5.3
```

### Seeking help

We can also get the same information if we specify the `--help` switch.

```sh
brandon-laptop:Code-TypeScript sameeri$ tsc --help
Version 2.5.3
Syntax:   tsc [options] [file ...]

Examples: tsc hello.ts
          tsc --outFile file.js file.ts
          tsc @args.txt

Options:
 -h, --help                                         Print this message.
 --all                                              Show all compiler options.
 -v, --version                                      Print the compiler's version.
 --init                                             Initializes a TypeScript project and creates a tsconfig.json file.
 -p FILE OR DIRECTORY, --project FILE OR DIRECTORY  Compile the project given the path to its configuration file, or to a folder with a 'tsconfig.json'.
 --pretty                                           Stylize errors and messages using color and context (experimental).
 -w, --watch                                        Watch input files.
 -t VERSION, --target VERSION                       Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', or 'ESNEXT'.
 -m KIND, --module KIND                             Specify module code generation: 'none', commonjs', 'amd', 'system', 'umd', 'es2015', or 'ESNext'.
 --lib                                              Specify library files to be included in the compilation: 
                                                      'es5' 'es6' 'es2015' 'es7' 'es2016' 'es2017' 'esnext' 'dom' 'dom.iterable' 'webworker' 'scripthost' 'es2015.core' 'es2015.collection' 'es2015.generator' 'es2015.iterable' 'es2015.promise' 'es2015.proxy' 'es2015.reflect' 'es2015.symbol' 'es2015.symbol.wellknown' 'es2016.array.include' 'es2017.object' 'es2017.sharedmemory' 'es2017.string' 'es2017.intl' 'esnext.asynciterable' 
 --allowJs                                          Allow javascript files to be compiled.
 --jsx KIND                                         Specify JSX code generation: 'preserve', 'react-native', or 'react'.
 -d, --declaration                                  Generates corresponding '.d.ts' file.
 --sourceMap                                        Generates corresponding '.map' file.
 --outFile FILE                                     Concatenate and emit output to single file.
 --outDir DIRECTORY                                 Redirect output structure to the directory.
 --removeComments                                   Do not emit comments to output.
 --noEmit                                           Do not emit outputs.
 --strict                                           Enable all strict type-checking options.
 --noImplicitAny                                    Raise error on expressions and declarations with an implied 'any' type.
 --strictNullChecks                                 Enable strict null checks.
 --noImplicitThis                                   Raise error on 'this' expressions with an implied 'any' type.
 --alwaysStrict                                     Parse in strict mode and emit "use strict" for each source file.
 --noUnusedLocals                                   Report errors on unused locals.
 --noUnusedParameters                               Report errors on unused parameters.
 --noImplicitReturns                                Report error when not all code paths in function return a value.
 --noFallthroughCasesInSwitch                       Report errors for fallthrough cases in switch statement.
 --types                                            Type declaration files to be included in compilation.
 @<file>                                            Insert command line options and files from a file.
```

### Compilation

The typescript compiler, `tsc` is a command line program, that expects arguments. Each argument makes it do something.

Since the tool is a compiler, it expects `code`. TypeScript code at that. All code is written in one or more files.

And you can specify all the files as such:

```sh
$ tsc program.ts
```

```sh
$ tsc main.ts abc.ts ..
```

Thus the usage looks like

```
Syntax:   tsc [options] [file ...]

Examples: tsc hello.ts
          tsc --outFile file.js file.ts
          tsc @args.txt

```

#### How do you know from the syntax that we can pass multiple files?

One of the things that you can notice about the `command syntax` is, it falls like

```sh
Syntax:   tsc [options] [file ...]
```

To read this, 

* Anything in the `[]` brackets means they are optional. 
* the `[file ...]` means you can have one or more of these. 

:) 

### Writing some code

To observe the compiler doing stuff and its benefits, we have to write some code.
So just lets do that!

Write some code. Makes me happy! 

```ts
console.log('Hello Sameeri');
```

Just a simple program. Nothing fancy. I am writing stuff to the console.

Save it to a file and name it whatever, but with an extension of `.ts`

#### A note on extensions

In many languages, the role of the file extension is to help us identify the nature of its contents. Its idiomatic. Its for humans. If you were evil, you could name the file dr.evil. The compiler does not care. About its name or extension.

However if you do the same with TypeScript, you will notice two things

* Your editor will not show you any syntax highlighting, auto complete/intelli-sense stuff.
* The compiler will not compile. As it expects a file extension to be one of `['.ts', '.tsx', '.d.ts']`

```sh
brandon-laptop:Code-TypeScript sameeri$ tsc dr.evil
error TS6054: File 'dr.evil' has unsupported extension. The only supported extensions are '.ts', '.tsx', '.d.ts'.
```

So, note that the extension is important to the compiler. Just make it happy!

Assuming that you named the file something like `hello.ts`, 

```sh
tsc hello.ts
```

And..... nothing?

Well, not exactly.

If there is not output from the compiler, then, thats good news. We are in good shape.

You should find a file called `hello.js` spit out. You can make sure by typing `ls` or navigating to your folder structure.

```sh
brandon-laptop:Code-TypeScript sameeri$ ls
README.md	dr.evil		hello.js	hello.ts
```

That's it! 

You can see the contents of the JavaScript code emitted out by the compiler.

It should be the exact same.

```js
console.log('Hello Sameeri');
```

### Why does it not run the code? aka Understanding TypeScript

The TypeScript compiler has a purpose in life. 

> The typescript compiler takes in a bunch of typescript code (as files) and output JavaScript code. 

It is a tool to take code written in one language and write code in another language.

It is a compiler. Not a runtime or an execution environment.

In this process of conversion, it might check and see if you have written code in a correct and meaningful way.

So, one might ask the question, Why? Why do we need a whole new language, if it is going to write JavaScript code? Can we not write JavaScript code itself? 

These are great questions.

Indeed. Why?

Thus, We have to understood the motivations and reasoning behind the design of the language.

And so we should continue reading and meditating!