The SOFASonix schema can be initialised as follows

```
From SOFASonix import SOFAFile

sofa = SOFAFile(convention, version=False, specVersion=False, load=False, **dims)
```

The parameters of the constructor are explained below
* **convention** - The SOFA convention name (ie GeneralFIR). The case does not matter ('generalfir' is also acceptable).
* **version** - The "GLOBAL:SOFAConventionsVersion" of the convention (as defined in the global parameters of every SOFA conventnion). This is optional and defaults to the latest.
* **specVersion** - The "GLOBAL:Version" parameter of the convention. Optional and defaults to the latest
* **load** - A boolean parameter used only when loading files (link) to prevent overwriting the "GLOBAL:DateCreated" and "GLOBAL:DateModified" parameters.
* ** **dims ** - The explicit value for any SOFA dimension can be passed directly to the constructor (ie N = 1024, E = 2).

