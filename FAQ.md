This list collects the frequently asked questions regarding open62541.

### Generating single-source distribution files
* Q: How do I generate single-source distribution files open62541.c and open62541.h?
* A: You have to turn on "ENABLE_AMALGAMATION" flag in CMake i.e. ```cmake -DENABLE_AMALGAMATION=ON .```. Instructions regarding the build can be found [here](https://github.com/acplt/open62541/wiki/Building-open62541).

### Using open62541 with an older g++ 
If you are using the gcc C++ compiler version is less than 4.7 and experience problem with inializer macros `UA_LocalizedText`, `UA_QualifiedName` and `UA_ExpandedNodeId`, you have to define following work-around functions:
<B>cppfun.h</B>
```
#ifndef __CPPFUN_H__
#define __CPPFUN_H__

#include "open62541.h"

#ifdef __cplusplus
extern "C"
{
#endif

void createQualifiedName(UA_QualifiedName *qn , UA_UInt16 nsid, const char *string);
void createExpandedNodeId(UA_ExpandedNodeId *eni, UA_UInt16 nsid, UA_UInt32 numericid);
void createLocalizedText(UA_LocalizedText *lt, const char* locale, const char *text);
#ifdef __cplusplus
}
#endif
#endif
```
<B>cppfun.c</B>
```
void createQualifiedName(UA_QualifiedName *qn , UA_UInt16 nsid, const char *string)
{
    *qn = UA_QUALIFIEDNAME(nsid, string);
}

void createExpandedNodeId(UA_ExpandedNodeId *eni, UA_UInt16 nsid, UA_UInt32 numericid)
{
    *eni = UA_EXPANDEDNODEID_NUMERIC(nsid, numericid);
}

void createLocalizedText(UA_LocalizedText *lt, const char* locale, const char *text)
{
    *lt = UA_LOCALIZEDTEXT(locale,text);
}
```
and use them in server.cpp as follows
```
    UA_QualifiedName qn;
    createQualifiedName(&qn,1, "Name");
    UA_ExpandedNodeId eni;
    createExpandedNodeId(&eni,0, UA_NS0ID_FOLDERTYPE);
    UA_LocalizedText lt;
    createLocalizedText(&lt,"en_US","Text");

    UA_Server_addObjectNode(server, UA_NODEID_STRING(1, (char *)"Node"), qn, lt, lt, 0, 0, UA_NODEID_NUMERIC(0, UA_NS0ID_OBJECTSFOLDER), UA_NODEID_NUMERIC(0, UA_NS0ID_ORGANIZES), eni,NULL);
```

Functions must be plased strongly in .c file.