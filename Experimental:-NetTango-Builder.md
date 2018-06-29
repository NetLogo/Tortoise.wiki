The goal of the NetTango Builder is to make it easy to create stand-alone HTML pages that combine the NetTango block system and a NetLogo model to allow coding with NetLogo using blocks.

## Usage

The intended workflow is:

- Choose a model from the library or import a created model from your computer and update it for a block-based interaction.
- Create one or more block workspaces that hold model-specific block definitions.
- Create appropriate block definitions inside each block workspace to allow interaction with the model.
  - A critical part here is defining **procedure blocks**.  These will be the bridges between the NetLogo model and the NetTango blocks.
- Update the model code to use the procedures defined in the workspaces.  
- Test and tweak until it's ready.
- Export the finished HTML page, post it somewhere, and use!

### Buttons

- **Add New Block Space** - adds a new, separate block workspace.  Multiple block workspaces can be used to separate logical content - Sheep from Wolves, Setup from Actions, whatever is appropriate to the model.
- **Refresh Model Styles** - re-applies any extra CSS changes from the **Extra CSS to include** text area to the model.
- **Save NetTango Progress** - saves the NetLogo model, NetTango block spaces, and visual tweaks into your browser's local storage.  If you close and re-open the builder page you can pick up where you left off.
- **Export NetTango Page** - creates a standalone HTML page that contains the NetLogo model, the NetTango spaces, and the visual tweaks ready to use.  Also saves your work to local storage.
- **Clear Model and Spaces** - everything will be gone, and you'll have a blank slate to start from.  Note, if you hit this on accident (even though it confirms), you can reload the page and you'll be back at the last point before you saved or exported.
- **Export NetTango JSON** - exports the NetLogo model and NetTango workspaces into a text file so you can do whatever you'd like with it - keep it in a better storage area, share it with someone else, or use it on a different computer.  Also saves your work to local storage.
- **Import NetTango JSON** - imports a file created with the **Export NetTango JSON** button.

### Pre-Defined Block Definitions

There is an **Add Block** button that will let you add a NetTango block definition to a workspace (hit **Add New Block Space** to get a workspace if you don't have any).  Because block definitions are a little complicated, we've included a bunch of pre-sets that should make things easier.  The "Basics" are the least-specific, so will require the most input to be usable.  The others should be more specific and ready-to-go with minimal edits, but they're also good starting points if you have a similar code block in mind.  

### Visual Changes (CSS)

There are a bunch of pre-built visual tweaks you can apply.  They are hopefully self-explanatory by name, and checking the box means they'll be applied to the exported HTML file.  In the NetTango Builder, some of these do not hide elements as they would in the NetTango Player - since you may want to edit code in the code tab or unlock authoring mode while setting up your model.  Instead they provide a visual cue that they will be invisible in the result by getting "grayer" while you're building.

You can also write any CSS you'd like included in the exported HTML in the **Extra CSS to include** text area.  This requires knowing how to find the right HTML classes to use using the web developer console, but it's not too hard.

### Manual Changes to NetTango Spaces

If there is some feature not yet available or a change that's not possible in the NetTango Builder, you may be able to handle it by directly editing the NetTango block workspace JSON.  Each block workspace contains the exact **Block Definition JSON** that is used by NetTango; it's updated as you work.  For a manual edit, I recommend copying the JSON into a nice text editor, modifying it there, and then pasting the results back in.  Then hit the **Apply JSON to Space** button and you should see the updates applied.  

### Wolf-Sheep Testing Defaults

Hit the **Load WSP Testing Defaults** button at the bottom to load up a pre-made version of Wolf-Sheep Predation for NetTango.  It includes some example blocks to give you an idea of how things work.  Make sure to check how the procedures are defined and used in the code tab of the model.

## Needed Features / Improvements

In addition to a bunch of smaller bug fixes and code rework, here are the features that should be implemented, in no particular order:

- Undo and redo support for everything.
- Better validation for block definition input values.
- Ability to edit the expression definitions, to include things in the expression edit besides the defaults, like model-specific variables.  
meaningful).  
- Ability to more easily test the model and see how it will appear without needing to do a full export.  
- Done - Ability to set the name of the exported HTML file (or at least set it to model title, or something - Done - `ifelse` blocks need proper support.
- Done - Support including a default setup in the workspaces so there are code blocks "ready to run or modify" in the exported page.
- Done - Proper handling of named "properties" for block definitions, in addition to "parameters".
- Done - Handle block definition re-ordering within a workspace.
- Done - Better sizing options for block workspaces - divide them up by percentages or strict user-defined widths.
- Done - Ability to delete parameters from a block definition.