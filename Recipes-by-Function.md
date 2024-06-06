By convention, the filename of an AutoPkg recipe tells you what the recipe is trying to accomplish. For example, Firefox.download.recipe is trying to download Firefox. We can break this filename convention down further:

> ProductTitle.Function.recipe[.MarkupLanguage]

When we talk about recipes by their function, we are referring to the part of that filename that tells us whether it trying to `download` something, make an installer `pkg`, import something into `munki` for distribution, or work with another management system.

## download

Download recipes have a standard form to them. Not all these steps may be included in every download recipe.