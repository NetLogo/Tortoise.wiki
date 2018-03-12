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

# The Logging Extension

This extension is intended for model authors to use to log actions and values throughout the run of a NetLogo Web model.  There is then the difficulty of getting a hold of the log file that is created with this extension, which is best remedied through using the http-req extension (which will be demonstrated below).

This extension's four primitives are as follows:

   * `logging:clear-logs` (discard the accumulated logs)
   * `logging:all-logs` (read the list of accumulated log entries)
   * `logging:log-message` (takes the string that you give it and stores it in the logs)
   * `logging:log-globals` (if given no arguments, logs all globals; otherwise, logs the globals whose names were passed as arguments to the primitive)

Here's a diff of how we can change the Slime model to add logging functionality:

```patch
+extensions [http-req logging]
+
 patches-own [chemical]
 
 to setup
   clear-all
+  logging:log-message (word "User name is: " (user-input "Hi, tell me a bit about yourself")) ; Getting data directly from user and logging it
   create-turtles population
   [ set color red
     set size 2  ;; easier to see
     setxy random-xcor random-ycor ]
   ask patches [ set chemical 0 ]
+  logging:log-message "Model is set up and ready to go." ; Simple message
+  logging:log-message date-and-time ; Logging the output of a simple primitive for a timestamp
+  (logging:log-globals) ; Logs all globals.  Needs parentheses around it whenever it has anything other than just one argument.
   reset-ticks
 end
 
 to go
+  logging:log-message (word "It is now tick " ticks " and the total amount of chemical is " (precision (sum [chemical] of patches) 2)) ; Message with dynamic value
+  (logging:log-globals "wiggle-angle" "sniff-angle") ; Logging just two globals
   ask turtles
   [ if chemical > sniff-threshold                  ;; ignore pheromone unless there's enough here
       [ turn-toward-chemical ]
@@ -24,6 +32,25 @@ to go
   tick
 end
 
+to show-logs
+  let opinion-trash-can (user-yes-or-no? (word "Do you dislike being monitored like this?\n\n" legible-logs)) ; Example of examining the logs while the model is running (not sure why you'd want to do that)
+end
+
+to send-logs
+  let response-triplet (http-req:post "MY_FAVORITE_URL" (word legible-logs) "text/plain") ; Use the http-req extension to send the data to a URL that accepts this logging data
+  ifelse (first response-triplet) = "200" [
+    show "logs successfully sent"
+    logging:clear-logs ; Clear the logs so the next batch we send isn't redundant at all
+  ] [
+    show "log transmission failed!"
+  ]
+end
+
+to-report legible-logs
+  report (reduce word map [log-line -> (word "  * " log-line "\n")] logging:all-logs)
+end
+
+
 to turn-toward-chemical  ;; turtle procedure
   ;; examine the patch ahead of you and two nearby patches;
   ;; turn in the direction of greatest chemical
```

Make sure that you change `MY_FAVORITE_URL` to your *actual* favorite URL for sending logs to.

If you run into errors with this approach, ensure that you understand the normal browser rules surrounding the [Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) and [Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), as the http-req extension is entirely subject to those rules, just like any other browser code.  That said, the easiest solution to these sorts of problems is just to take your NetLogo Web model that makes and sends logs, and serve that model from the same domain that you send the logs to.