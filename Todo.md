## Single Features
**Merge automation branch into master (remove demo-specific code)**

**Merge the work of @FlorianPalm for session handling**

**Don't add the reverse reference to ns0 nodes (except root/types/objects/views)**
```
We don't want thousands of "TypeDefinitionOf" references in UA_Int32's node.
```

**Make the server announce itself at a local discovery server**
```
Needed for some clients (and the test suite) to connect.
```

## Structural Changes
**Pull UA_Node and descendants out of ua_types_generated.* **
``` 
We need to change some attributes from the XML-description for Nodes.
- LocalizedText attribute may be present in multiple languages.
- MethodNode needs a callback pointer.
- VariableNode may be attached to a local data source (that provides a callback for pulling updates). 
- References should be stored in a tree and not in a list for fast access. The references list may become huuuge for some nodes.
```

**Make all functions (apart from startup) that access shared data thread-safe**
```
And use lock-freedata structures to minimize congestion between threads.
```

**Design the user-facing API**
```
Can we mock up which functions a user would need to set up a server with custom variables and objects?
```