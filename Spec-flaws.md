Here the flaws or underspecifications of IEC 62541 and our design decisions are collected
# Underspecifications
* **Node Addition**
    * **Problem:**  specification of namespace id without defining a fixed node id. The spec says "If the Client does not want to request a NodeId, then it sets the value of this parameter to the null expanded NodeId.". It is unclear how to specify the desired namespace index. 
    * **Design decision:** Nulled NodeId is required due to the spec's statement. (ns=0,i=0) becomes (ns=1,i=unused). (ns=x,i=0) becomes (ns=x,i=unused). 

# Unclear
* Why does BrowseName contain a namespace index if it is included in NodeId anyways? 4 bytes seem to be duplicated.
* May policyId be empty in ActivateSession request?