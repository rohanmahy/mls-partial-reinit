---
title: "The PartialReInit Proposal type for the Messaging Layer Security (MLS) protocol"
abbrev: "MLS PartialReInit"
category: info

docname: draft-mahy-mls-partial-reinit-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Messaging Layer Security"
keyword:
 - reinit
 - partial reinit
 - replacement group
 - cipher suite migration
venue:
  group: "Messaging Layer Security"
  type: "Working Group"
  mail: "mls@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/mls/"
  github: "rohanmahy/mls-partial-reinit"
  latest: "https://rohanmahy.github.io/mls-partial-reinit/draft-mahy-mls-partial-reinit.html"

author:
 -
    fullname: Rohan Mahy
    organization:
    email: rohan.ietf@gmail.com

normative:

informative:

...

--- abstract

This document defines a new MLS proposal type like the ReInit proposal, but that allows the omission of clients when there is not a suitable KeyPackage available.


--- middle

# Introduction {#intro}

The ReInit proposal in {{Section 12.1.5 of !RFC9420}} is designed to transition to a new MLS group with a new protocol version or cipher suite.
To create the new group, the committer needs a KeyPackage for every client in the group.
In large groups with many clients, it may be unrealistic to obtain a valid KeyPackage for every client in the old group that has all the required capabilities.

The PartialReInit proposal addresses this problem by allowing the committer to specify clients that will not be included in the new group.
However each excluded client will receive the commit in the old group with their leaf index, and the group ID of the new group.
If they wish to join the new group, they can send an External Commit or External Proposal addressed to the new group.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# The PartialReInit Proposal

~~~ tls
struct {
    opaque group_id<V>;
    ProtocolVersion version;
    CipherSuite cipher_suite;
    Extension extensions<V>;
    uint32 removed_leaf_indexes<V>;
} PartialReInit;
~~~

The ratchet tree of the new group will contain all the original clients of the old group, except for the clients with the leaf indexes in `removed_leaf_indexes`.
The `leaf_index` of each remaining client shifts to left to take the place of any removed leaves.

> Note that a ReInit or PartialReInit of a large group will initially result in a ratchet tree full of unmerged leaves. Clients should send a Commit with UpdatePath to rebuild the parent .

# Security Considerations {#security}

TODO Security


# IANA Considerations {#iana}

This document requests the addition of a new MLS Protocol Type under the heading of "Messaging Layer Security".
RFC EDITOR: Please replace XXXX throughout with the RFC number assigned to this
document

The `partial_reinit` MLS Proposal Type is used to migrate to a new group, noting specific clients that were omitted.

* Value: 0x000F (suggested)
* Name: partial_reinit
* Recommended: Y
* External: Y
* Path Required: N


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
