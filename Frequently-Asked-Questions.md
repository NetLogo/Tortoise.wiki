## Will my model run well in Tortoise? How soon?
It depends on your model.
Many of the models in the NetLogo library are running in Tortoise, but we still have some that are not.
In general, the following NetLogo features are not available on Tortoise and are not likely to be within the next few months:
* Extensions
* File I/O (including import/export world)
* BehaviorSpace
* HubNet
* 3D
* System dynamics modeler
* Shapes editor
* NetLogo dictionary support
* Save to `.nlogo` file

There are also a number of miscellaneous NetLogo primitives which have not been implemented in Tortoise.
Models which use any of those primitives will not work.

## Can I use Tortoise to replace java applets?
One of tortoise's major goals is to replace java applets.
To that end, users can embed Tortoise models within their web pages.
Additionally, users can create standalone pages which can be used with no internet connection.

Here is our current list of features that need to be implemented before we will consider Tortoise to be a fully-functional replacement for applets:
 * [ ] agent engine
   * [ ] math, trigonometry, statistics
   * [ ] distances and angles
   * [ ] import-world
   * [ ] export-world
   * [ ] world resizing
   * [ ] file I/O
   * [ ] miscellaneous primitives
 * [ ] renderer/GUI
   * [ ] perspectives  (watch, watch-me, follow, ride)
   * [ ] drawing layer (stamp, draw-line)
   * [ ] runtime error handling
 * [ ] compiler
   * [ ] refactoring so front end stands alone
   * [ ] control structures
 * [ ] interface widgets:
   * [ ] output area

## Can I use Tortoise on my iPad or Chromebook?