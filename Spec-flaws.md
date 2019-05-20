Here the flaws or underspecifications of IEC 62541 and our design decisions are collected
# Underspecifications
* **Node Addition**
    * **Problem:**  specification of namespace id without defining a fixed node id. The spec says "If the Client does not want to request a NodeId, then it sets the value of this parameter to the null expanded NodeId.". It is unclear how to specify the desired namespace index. 
    * **Design decision:** Nulled NodeId is required due to the spec's statement. (ns=0,i=0) becomes (ns=1,i=unused). (ns=x,i=0) becomes (ns=x,i=unused). 
    * **Note:** Design decision is wrong. If the namespace Index is not specified in the expanded node id, then based on the namespaceURI field in the ExpandedNodeId, Uri need to searched in the NamespaceArray Node and the matching index is considered for the node id's namespace index. I hope it is clear now and helps to improve the design and implementation.

# Unclear
* Why does BrowseName contain a namespace index if it is included in NodeId anyways? 4 bytes seem to be duplicated.
    * **Note:** Namespace Index part in Qualified name is meant reuse the name given from the specification. For example, BrowseName EURange for the analog item property is going to be same for all analog item type nodes. So, Name can be reused while creating and that namespace index helps to identify who(which standard) has provided the Name. I hope it is clear now.

* May policyId be empty in ActivateSession request?