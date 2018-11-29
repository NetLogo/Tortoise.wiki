Tortoise uses the GraalVM SDK in order to use the Graal Javascript compiler and runtime to test the Javascript code that Tortoise generates.  To setup the GraalVM SDK to compile and test the Tortoise projects:

- [Download and install sbt](https://www.scala-sbt.org/download.html).  You should be able to run `sbt` to start the tool from your terminal once it is installed.
- [Download and install GraalVM](https://www.graalvm.org/downloads/).  Community Edition should work fine.  A good place to install it is alongside whatever other Java JDKs you may have installed.
  - Example install location on macOS: `/Library/Java/JavaVirtualMachines/graalvm-ce-1.0.0-rc8/`
- Add a `GRAAL_HOME` environment variable for the path that you installed GraalVM to, with the `/Contents/Home` subfolder appended.
  - Example `~/.bash_profile` entry on macOS: `export GRAAL_HOME='/Library/Java/JavaVirtualMachines/graalvm-ce-1.0.0-rc8/Contents/Home'`
- In your terminal of choice, browse to the Tortoise repository folder and run `./sbt.sh` to start the `sbt` build tool for Tortoise using the GraalVM specified by your `GRAAL_HOME` variable.

In the `sbt` console, try running `compilerJVM/compile` or `netLogoWeb/testOnly *TestReporters` to confirm everything is working.
