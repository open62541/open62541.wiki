[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

### Documentation
- [Current HTML](http://open62541.org/doc/current/)
- [Current PDF](http://open62541.org/doc/open62541-current.pdf)

### Found an issue?
* [Writing Good Issue Reports](Writing-Good-Issue-Reports)

### Want to contribute? Following articles may be useful
* [Collective Code Construction Contract](Collective-Code-Construction-Contract)
* [Code style](Code-style)
* [Unit tests](Unit-tests)
* [Git-Commit-Hygiene](Git-Commit-Hygiene)
  * [How to squash commits for pull requests](https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history)
* [Project infrastructure](Project-infrastructure)

### Documentation for Developers

* [Creating a new release](Creating-a-new-release)
* [IDE Support](IDE-Support)

### Third Party Tools for open62541
* XML NodeSet Loader: https://github.com/matkonnerth/nodesetLoader

### Language Bindings
* TCL Bindings: http://www.androwish.org/index.html/dir?ci=trunk&name=jni/topcua
* Perl Bindings: https://metacpan.org/release/OPCUA-Open62541

### Platform Support
* OPC UA PubSub on the ESP32 with open62541: https://github.com/cmbahadir/opcua-pubsub-esp32

### [References to open62541](References-to-open62541)

### [Projects using open62541](References-to-open62541#products)

### FAQ

**How do I access the IP address from the AccessControl plugin?**

There is no clear-cut answer. The IP address comes from the network layer which can change between architectures.
For a given architecture, you can access the IP address following the changes described in #3303.