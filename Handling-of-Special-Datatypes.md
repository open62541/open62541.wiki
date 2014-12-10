There are some datatypes which aren't as easy as an Int32 to handle:
### UA_Variant
This datatype is a belongs to the built-in datatypes of OPC UA and is used as a container type. A Variant can hold any other built-in scalar datatype (except Variants) or array built-in datatype (array of variants too). The variant is structured like this in open62541:

```c
typedef struct UA_Variant {
  const UA_TypeVTable *vt; /// The VTable of the datatype in question
  enum {
    UA_VARIANT_DATA, ///< The data is stored in memory and "owned" by this variant
    UA_VARIANT_DATA_NODELETE, ///< The data is stored in memory, but only "borrowed" and shall not be deleted at the end of this variant's lifecycle
    UA_VARIANT_DATASOURCE ///< The data is provided externally. Call the functions in the datasource to get a current version
  } storageType;
  union {
    UA_VariantData data;
    UA_VariantDataSource datasource;
  } storage;
} UA_Variant;
```
#### members
- vt is a pointer to the vtable entry. It points onto the functions which handles the stored data i.e. encode/decode etc.
- storageType is used to declare who the owner of data is and to which lifecycle it belongs. Three different cases are possible:
 - UA_VARIANT_DATA  this is the simplest case. The data belongs to the variant, which means if the variant is deleted so does the data which is kept inside
 - UA_VARIANT_DATA_NODELETE should be used if the data is only borrowed and should not be deleted if the variant is deleted. It is used to avoid unnecessary copying of data. For example a server application is asked for a value of a specific node. Then the server will pack the value (e.g. Int32 value) into a variant and encode it. After the encoding is done and the packet sent back to the client the server deletes the structures that was used for the response, which also included the variant. In this case only the structure of the variant is deleted but not the actual value in the address space of the server.
 - UA_VARIANT_DATASOURCE In this case user-defined functions are called to access the data. The signature of the functions is defined by UA_VariantDataSource structure. A use-case could be to access a sensor only when the data is asked by some client
- storage: this union either keeps the pointer to the data or UA_VariantDataSource structure which keeps the access functions to the data

####Example - How to initialize a Variant

under construction

