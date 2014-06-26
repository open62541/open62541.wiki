This page should give you an info about the many supporting services for the project.

## library source code
The main source for the opcua library is hosted here on [Github](https://github.com/acplt/open62541).

## website open62541.org
The domain [open62541.org](http://open62541.org) is registered from the chair of processcontrol of RWTH Aachen. 

The webhosting is done via [Github Pages](https://pages.github.com/). It serves the tree [gh-pages](https://github.com/acplt/open62541/tree/gh-pages).

## Travis ci
We use the Continuous Integration Platform which builds every commit to check for problems and run tests we wrote. It is configured by [this config file](https://github.com/acplt/open62541/blob/master/.travis.yml). 
Travis are also generates [doxygen](http://open62541.org/doxygen/modules.html) source code documentation for us.

## Coverity scan
[Coverity](https://scan.coverity.com/) performs a static code analysis. It is triggerd by Travis and [pushes](https://github.com/acplt/open62541/blob/master/tools/.coverity.sh) the first commit of a day (as branch coverity_scan) to the analysis.
The result is [here](https://scan.coverity.com/projects/1864).