Extensions provide a way for NetLogo code to use functionality not provided by the core NetLogo primitives.  Very often this involves interacting with external software and services, or performing specialized calculations that are difficult or tedious to implement in NetLogo.  More information can be found in [the NetLogo desktop documentation for extensions](https://ccl.northwestern.edu/netlogo/docs/) and [the list of extensions for desktop](https://github.com/NetLogo/NetLogo/wiki/Extensions).  Very few extensions are supported in NetLogo Web at this time.

In NetLogo Web the target for an extension must be Javascript, and at the moment the only way to include an extension is by bundling it with the NetLogo Web code itself.  Longer-term the NetLogo team has plans to provide a mechanism to allow inclusion of third party extensions that are external to the NetLogo Web site.  This is all experimental, and we may change the definition file format or the way extensions are loaded as needed for future work.

Creating an extension requires providing at least two items to the Tortoise compiler and engine.  First is a definition file that explains the syntax of the commands the extension provides.  This must be done at NetLogo code compile time, since extensions involve statements in NetLogo code that will need to be parsed by the compiler.  Second is the Javascript code that will actually run the commands during execution by the engine.  See [the definition](https://github.com/NetLogo/Tortoise/blob/master/engine/src/main/coffee/extensions/logging.json) and [the code](https://github.com/NetLogo/Tortoise/blob/master/engine/src/main/coffee/extensions/logging.coffee) for the logging extension as examples.

## Format for Defining Extensions

The following describes the grammar for defining an extension's `.json` defs file.

```scala
type ArgType = "unit" ('void' type; only appears in return type; indicates that this is a command, not a reporter) | "agentset" | "agent" | "booleanblock" | "boolean" | "bracketed" | "codeblock" | "commandblock" | "command" | "linkset" | "link" | "list" | "nobody" | "numberblock" | "number" | "optional" | "otherblock" | "patchset" | "patch" | "readable" | "reference" | "reporterblock" | "reporter" | "string" | "symbol" | "turtleset" | "turtle" | "wildcard"

type PrimDef =
  {
    name: string (name in NetLogo)
  , actionName: string (name of property in the `prims` field of the object exported by the extension in JavaScript)
  , argTypes: array[ArgType | { type: ArgType, isRepeatable: boolean (default: false) }] (default: [])
  , returnType: ArgType (default: "unit")
  , isInfix: boolean (default: false)
  , precedenceOffset: number (default: 0)
  }

type ExtDef =
  {
    name: string
  , prims: array[PrimDef]
  }
```

## Bundled Extensions

Some extensions are already bundled with NetLogo Web.  These extensions are all experiemental and subject to change:

- HTTP Req Extension
- CODAP Extension
- NLMAP Extension
- [[Experimental: Logging Extension]]
- [[Experimental: Mini CSV Extension]]
