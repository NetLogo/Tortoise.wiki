## Will my model run well in Tortoise? How soon?
It depends on your model.
Many of the models in the NetLogo library are running in Tortoise, but we still have some that are not.
In general, the following NetLogo features are not available on Tortoise and are not likely to be until sometime in 2015 (at the earliest):
* Extensions
* File I/O (including import/export world)
* BehaviorSpace
* HubNet
* 3D
* System dynamics modeler
* Shapes editor
* NetLogo dictionary support
* Save to `.nlogo` file

There are also a number of miscellaneous NetLogo primitives that have not been implemented in Tortoise.
A model that references any unimplemented primitive cannot be automatically converted by us.  However, we have found that one can usually get a model working passably—if not perfectly—by removing references to troublesome primitives and sometimes replacing them with the equivalent NetLogo code.  More information on the currently-unimplemented primitives can be found [here](https://github.com/NetLogo/Tortoise/wiki/Unimplemented-Primitives).

## Can I use Tortoise to replace Java applets?
One of Tortoise's major goals is to replace Java applets.
To that end, users can  [create standalone pages](http://li425-91.members.linode.com:9000/create-standalone) which can be used with no internet connection.
Additionally, users can embed Tortoise models in another web page using an iframe.
If you are interested in embedding Tortoise on your web page, please [contact the CCL](http://ccl.northwestern.edu/#Contact) for more information. 

Here is our current list of features that need to be implemented before we will consider Tortoise to be a fully-functional replacement for applets:
 * agent engine
   * math, trigonometry, statistics
   * distances and angles
   * import-world
   * export-world
   * world resizing
   * file I/O
   * miscellaneous primitives
 * renderer/GUI
   * perspectives  (watch, watch-me, follow, ride)
   * drawing layer (stamp, draw-line)
   * runtime error handling
 * compiler
   * refactoring so front end stands alone
   * control structures
 * interface widgets:
   * output area
 * Web hosting

## Can I use Tortoise on my iPad or Chromebook?
You are welcome to try it!
We know that performance on the iPad is slow at the moment, but we believe that it can run the same models as on a desktop browser.
If you encounter any issues while using the iPad that are different from the desktop, please let us know by [opening an issue](https://github.com/NetLogo/Tortoise/issues/new).