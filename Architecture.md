## Compilation target

The output of the compiler is JavaScript code.

We aim to generate JavaScript code that will run in modern browsers. For testing purposes during development, we're using [Nashorn](http://openjdk.java.net/projects/nashorn/).

## Compilation environment

The Tortoise compiler is written in Scala 2.11 and reuses the early phases of the existing NetLogo compiler. 

Since the compiler only runs on the JVM, compilation can't happen in the browser. It must happen ahead of time, or if the on-the-fly compilation is needed, it must happen server-side. (In the long run, it might become possible to compile Scala to JavaScript, in which case compilation could happen in the browser again. And/or, we might also eventually build a desktop app that bundles a JavaScript-based client with a JVM-based “server” that actually runs locally behind the scenes.)

## Runtime

The runtime is written in CoffeeScript. (We are also exploring the possibility of switching to a different “alt-JS” language.)

## Module system

We're using [Browserify](http://browserify.org/).  TLDR on Browserify: it uses the same module system as Node.js, allows you to leverage Node/NPM libraries, and bundles your code and the libraries all into one JS file when run on your project.