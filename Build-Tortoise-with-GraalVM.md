Tortoise uses the GraalVM SDK in order to use the Graal Javascript compiler and runtime to test the Javascript code that Tortoise generates.  To setup the GraalVM SDK to compile and test the Tortoise projects:

- [Download and install GraalVM](https://www.graalvm.org/downloads/).  Community Edition should work fine.  A good place to install it is alongside whatever other Java JDKs you may have installed.
  - Example install location on macOS: `/Library/Java/JavaVirtualMachines/graalvm-ce-1.0.0-rc12/`
- Add a `GRAAL_HOME` environment variable for the path that you installed GraalVM to, with the `/Contents/Home` subfolder appended.
  - Example `~/.bash_profile` entry on macOS: `export GRAAL_HOME='/Library/Java/JavaVirtualMachines/graalvm-ce-1.0.0-rc12/Contents/Home'`
- In your terminal of choice, browse to the Tortoise repository folder and run `./sbt.sh` to start the `sbt` build tool for Tortoise using the GraalVM specified by your `GRAAL_HOME` variable.

In the `sbt` console, try running `compilerJVM/compile` or `netLogoWeb/testOnly *TestReporters` to confirm everything is working.

## Versions

GraalVM is not yet at a "stable" 1.0 release.  As such things change and break between release candidate versions.  We'll try to keep Tortoise up-to-date with their releases, but if you have problems getting things working you may try downgrading to a release candidate that was known to work.  As of February 2019, Tortoise has been updated to work with GraalVM RC12.
