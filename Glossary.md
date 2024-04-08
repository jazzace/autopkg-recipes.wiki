### Processor

A processor is a [python class](https://docs.python.org/3/tutorial/classes.html) which may be called upon by AutoPkg recipes to perform specific tasks. Every task in an AutoPkg recipe calls a processor. Each class is situated in its own [python module](https://docs.python.org/3/tutorial/modules.html) (i.e. file). Most (but not all) processors require arguments which may come from the running environment or be defined in the recipe. Some (but not all) processors output variables to the running environment for use by subsequent processes in the same AutoPkg recipe or a child recipe.

For further information, see the [Processors page](https://github.com/autopkg/autopkg/wiki/Processors) in the wiki.

### Recipe

An AutoPkg recipe is a file that contains several sections describing a sequence of tasks that can be used to automate tasks involving retrieval, patching, building, packaging, and/or importing some piece of software. These files can be in either the XML plist format or YAML format. AutoPkg does its work by running recipes. Information about the format of recipes is found in the current wiki under [Recipe Format](https://github.com/autopkg/autopkg/wiki/Recipe-Format)

### Shared Processor

A [processor](#processors) not part of the core AutoPkg code that is available for others to use. All shared processors are also custom processors.