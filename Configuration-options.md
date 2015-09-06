#CMake configuration options
Most options propagate down to the C precompiler

##Generic CMake options
| Name | Description          |
| ------------- | ----------- |
|CMAKE_BUILD_TYPE | <ul><li><b>RelWithDebInfo</b>: `-O2` optimization with debug symbols</li><li>Release: `-O2` optimization without debug symbols</li><li>Debug: `-O0` optimization with debug symbols</li><li>MinSizeRel: `-Os` optimization without debug symbols</li></ul> |
##BUILD_* group
By default only the shared object `libopen62541.so` or the library `open62541.dll` and `open62541.dll.a` resp. `open62541.lib` are build. Additional artifacts can be specified by the following options:

| Name | Description          |
| ------------- | ----------- |
| BUILD_DOCUMENTATION  | Generate documentation with doxygen  |
| BUILD_EXAMPLECLIENT  | Compile example clients from [client.c] (https://github.com/acplt/open62541/blob/master/examples/client.c). There are a static and a dynamic binary `client` and `client_static`, respectively  |
|BUILD_EXAMPLESERVER  | Compile example server from [server.c](https://github.com/acplt/open62541/blob/master/examples/server.c) There are a static and a dynamic binary `server` and `server_static`, respectively|
|BUILD_UNIT_TESTS  | Compile unit tests with Check framework. The tests can be executed with `make test` |
|BUILD_EXAMPLES    | Compile specific examples from https://github.com/acplt/open62541/blob/master/examples/ |

##ENABLE_* group
This group summarizes different features that are mostly related to OPC UA profiles and facets.

| Name | Description          |
| ------------- | ----------- |
|ENABLE_ADDNODES | AddNodes services in sever and client |
|ENABLE_AMALGAMATION | Compile a single-file release files `open62541.c` and `open62541.h` |
|ENABLE_BINDING_LUA | Lua bindings (experimental) |
|ENABLE_BINDING_PYTHON | Python bindings (experimental) |
|ENABLE_COVERAGE | Check coverage of unit tests |
|ENABLE_EXTERNAL_NAMESPACES | Enable external namespaces in server |
|ENABLE_GNERATE_NAMESPACE0 | Enable automatic generation of NS0 |
|GENERATE_NAMESPACE0_FILE | File for NS0 generation from [namespace0](https://github.com/acplt/open62541/blob/master/tools/schema/namespace0/) folder. Default value is [Opc.Ua.NodeSet2.xml](https://github.com/acplt/open62541/blob/master/tools/schema/namespace0/Opc.Ua.NodeSet2.xml) |
|ENABLE_METHODCALL | Enable method calls in server and client |
|ENABLE_MULTITHREADING | Enable multi-threading support (experimental)|
|ENABLE_SUBSCRIPTONS | Enable subscriptions |
|GENERATE_SELFSIGNED | Generate a self-signed certificate for the server (openSSL required) |

##EXTENSION_* group
Extensions mark experimental extensions that are **not compliant** with IEC 62541 or other OPC UA clients

| Name | Description          |
| ------------- | ----------- |
|EXTENSION_STATELESS | Stateless service calls |
|EXTENSION_USP | UDP network layer |

##UA_* group
| Name | Description          |
| ------------- | ----------- |
| UA_LOGLEVEL | <ul><li>600: Fatal and all below</li><li>500: Error and all below</li><li>400: Error and all below</li><li><b>300</b>: Info and all below</li><li>200: Debug and all below</li><li>100: Trace and all below</li></ul> |

#C precompiler configuration options 
Options that are not inherited from the CMake configuration are usually defined in `ua_config.h`. Usually there is no need to adjust them.

| Name | Description          |
| ------------- | ----------- |
| UA_MIXED_ENDIAN | Mixed-endian platform (e.g., ARM7TDMI) |
| UA_NON_LITTLEENDIAN_ARCHITECTURE | Big-endian platform |
| UA_ALIGNED_MEMORY_ACCESS | Platform with aligned memory access only (some ARM processors, e.g. Cortex M3/M4 ARM7TDMI etc.) |