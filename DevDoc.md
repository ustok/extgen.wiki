# How to commit changes
Please use the format `#<issue number>: <short change description>`.

Example: `#24: Fixed problem with method foobar(). The bar was missing.`

# Using Acceleo

ExtGen uses Acceleo - see [https://www.eclipse.org/acceleo/](https://www.eclipse.org/acceleo/) - for Java code generation.

The template files (mtl) are compiled by Acceleo to xmi files (emtl). For this, you need to have the Acceleo SDK installed in your Eclipse.

## Build problems regarding tycho

When built using Maven tycho, the emtl files were missing in the built jars. To solve this problem, we use a workaround of having an additional source folder "src/emtl" in the core plug-in which contains all the emtl files from the latest local build.

**The workaround is error-prone** because the developer has to manually make sure that the right compilation unit for an mtl file is available.
**We should get to a proper solution in the future.**

## Running acceptance tests

There is an `extgen_test` job on Jenkins. It is set up to...
- fetch the built updatesite (built by job `extgen_build` from the dev repo location
- run the acceptance tests (in its own local maven repository (to make sure the deployed build is tested an no locally built code).

*Note*: The Jenkins server currently doesn't support SWTBot tests at the moment. The SWTBot tests will be failing unless this has been fixed.

