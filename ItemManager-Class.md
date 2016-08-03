# ItemManager Class

The ItemManager class is the base class for most ItemManager's classes and modules and it's the core of ItemManager 2 flat-file framework. The ItemManager object can be accessed from templates and/or plugins in GetSimple-CMS.
Take notes, you must initialize ItemManager before you can use them. To create an API variable, or inject dependencies just call:

`// Access to current ItemManager instance`  
`$imanager = imanager();`