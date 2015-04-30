## Compilation target

The output of the compiler is JavaScript code.

We aim to generate JavaScript code that will run in modern browsers. For testing purposes during development, we're using [Nashorn](http://openjdk.java.net/projects/nashorn/).

## Compilation environment

The Tortoise compiler is written in Scala 2.11 and reuses the early phases of the existing NetLogo compiler. 

Since the compiler only runs on the JVM, compilation can't happen in the browser. It must happen ahead of time, or if the on-the-fly compilation is needed, it must happen server-side. (In the long run, it might become possible to compile Scala to JavaScript, in which case compilation could happen in the browser again. And/or, we might also eventually build a desktop app that bundles a JavaScript-based client with a JVM-based “server” that actually runs locally behind the scenes.)

## JS Compilation

The Tortoise compiler is cross-compiled into [scala.js](http://www.scala-js.org/) for in-browser use. We build both a JVM and a scala.js artifact because we want to be able to use jvm in Galapagos server, as well as being able to have in-browser compilation in static Galapagos. A few quick notes about cross-building in scala.js

### Classes have two implementations

Since Scala.js lacks reflection any code that needs to vary between JVM and scala.js must have two class implementations - one for the jvm and one for scala.js. Typically, these are kept in separate directories, with mirrored structure, but when there is only a single file (as in the current Tortoise implementation) sbt can be convinced to compile replacing only that file. Typically, the reason that you'll want a separate scala.js implementation will be either (a) the library you want to use hasn't yet been ported to scala.js, (b) the scala code uses an aspect of the JVM (like reflection or File I/O) that hasn't yet been ported to scala.js. Creating a separate implementation for other reasons should be looked at very carefully.

### Macros replace reflection

Since Scala.js doesn't support reflection, any time something reflection-like is needed you may be required to write a macro. These exist in both NetLogo-Headless and Tortoise. In both projects, they typically generate a lot of very trivial code that would be tedious and error-prone to maintain by hand. They probably *could* use code generation instead of macros, but scala macros are relatively straightforward to use. They can search for implicits and look up classes in the code under compilation which allows them to act as reflection tools without the need for JVM runtime reflection.

### Separate artifact packaging

Scala.js artifacts are compiled into `.sjsir` classfiles, which can then be jar'ed and used by other scala.js projects. The tortoise project includes a separate build `netLogoWeb` that packages the file `tortoise.js` into its own jar for independent deployment. The `netLogoWeb/test` task tests that the compiled javascript produces the same model output as the JVM compiler.

## Runtime

The runtime is written in CoffeeScript. (We are also exploring the possibility of switching to a different “alt-JS” language.)

## Module system

We're using [Browserify](http://browserify.org/).  TLDR on Browserify: it uses the same module system as Node.js, allows you to leverage Node/NPM libraries, and bundles your code and the libraries all into one JS file when run on your project.