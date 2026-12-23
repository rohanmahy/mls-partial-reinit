---
title: "The PartialReInit Proposal type for the Messaging Layer Security (MLS) protocol"
abbrev: "TODO - Abbreviation"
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

TODO Abstract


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

# Security Considerations {#security}

TODO Security


# IANA Considerations {#iana}

TODO IANA


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
