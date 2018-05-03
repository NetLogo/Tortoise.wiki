This page is sparse at the moment, but more will be added.

## Model Dump Checks

Tortoise contains a set of model dumps - the generated Javascript from compiling the NetLogo code of some of our models.  This is maintained to give a "last resort" check to make sure that the changes made to the compiler are resulting in the intended Javascript in the outputted code.  The Javascript files are stored in `resources/test/dumps`.  

To check the model dumps against your Tortoise changes, in the sbt console run: `compilerJVM/testOnly *TestModelDumps`  When this task runs, it will store any Javascript files that do not match in `target/` and notify you by failing the test. 
 
If the change is intended, then the model dumps Javascript files must be updated and committed.  This is as simple as copying the `target/*.js` files back over the `resources/test/dumps` files.  

Using macOS bash terminal, you can do:  

```
mv target/*.js resources/test/dumps/
```

Note this won't delete dumps for models that have been renamed or deleted. 

When model Javascript dumps are updated, they're generally added as a single stand-alone commit directly after the commit(s) that caused the Javascript output to change, [like this](https://github.com/NetLogo/Tortoise/commit/667abbf4372da5cf220a294440b877c397f3f298).  