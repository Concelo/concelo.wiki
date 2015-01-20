Concelo - Real-time synchronization of encrypted content
========================================================

Concelo is a (currently hypothetical) system for synchronizing
encrypted application state among multiple peers.  Its goals include:

  * `Scalability`: networks of cloud-based relay nodes allow
    publishers to broadcast to large numbers of subscribers without
    maintaining per-subscriber state or connections

  * `Privacy`: relay nodes have no means to decrypt or modify the
    content they relay

  * `Reliability`: a graph-based state synchronization protocol
    ensures that subscribers will eventually converge on the published
    state regardless of intermittent packet or connection loss, IP
    address changes, etc.

  * `Low latency`: the synchronization protocol naturally allows for
    obsolete elements of state to be skipped as newer data becomes
    available


Problem Space
-------------

#### Privacy

Modern multiuser applications such as social networks, online games,
and collaboration tools must all solve the same fundamental problem:
shared state must be reliably and promptly synchronized among
participating peers.  If this process is not both reliable and prompt,
a subset of those peers may end up stuck with an outdated or
inconsistent view of the shared content, leading to confusion and
frustration.

One common solution to this problem is to store the content in a
server or cloud of servers, accessible via thin clients.  This model
gives the service provider maximum control and flexibility, allowing
it to scale resources in response to demand and protect client data
via redundancy.  It's also convenient for users: data in the cloud is
accessible from any device at any location, even if it was originally
created on a device which has become inaccessible.

Another advantage of the cloud model is that service providers can
analyze the data they collect and use it to provide enhancements like
predictive search and audio-visual mixing and transcoding.  The
provider itself may also benefit by mining the data for marketing or
other purposes.  This model can also provide a degree of "stickiness"
if the data cannot be easily exported or transferred to a different
provider.  Finally, data stored in the cloud is generally more
accessible to law enforcement organizations than data stored on
individual devices, especially as end-user storage encryption becomes
more common.

Unfortunately, many of the advantages of cloud storage can also be
considered disadvantages.  The ubiquity and persistence of this data
makes it an attractive target for rogue employees, hackers, oppressive
governments, ex-spouses, etc.  Even the service provider's own
management and investors must balance their customers' best interests
with those of the company, and may not always put the former ahead of
the latter.  Furthermore, although a company may be genuinely
committed to being a good steward if its customer's data, it may need
to store that data in third party datacenters and shared hosting
environments outside of its direct control.  And while the
"stickiness" of cloud-based storage makes it easier for a company to
retain customers, it's a liability for users who may wish to change
providers without losing access to their library of content.

#### Coherency

In addition to privacy concerns, service providers also face the
challenge of keeping data synchronized among multiple collaborating
users, each using client software which may have its own cached view
of the data.  These clients may have only intermittent and unreliable
connections to the cloud and must handle temporary disconnects as
gracefully as possible, ideally allowing a user to work offline if
applicable.  Finally, the data may need to be synchronized across
servers within the cloud for availability and redundancy.

These challenges are often addressed on a per-application basis using
custom logic tailored to the structure of the data in question.  The
application-specific nature of this logic can be a liability as it
must be updated and regression tested each time the data structure
changes, a task made especially daunting by the non-deterministic
nature of changing network conditions.

More general solutions to this problem exist, such as Firebase and
PubNub (todo: open source options?), but suffer from many of the
privacy issues described above due to lack of end-to-end encryption.

There are also a few end-to-end encrypted document storage solutions
available such as Spideroak and Wuala (todo: open source options?),
but they provide little or no support for real-time, collaborative
data synchronization.  Moreover, these services rely on opaque,
closed-source client applications and protocols which cannot be
independently audited for security, nor can they be reused in other
applications.


Design
------

Concelo's design consists of four layers, listed below from lowest to
highest:

  * `Fragmentation`: a system and protocol for dividing atomic elements of content into fragments appropriate for the network link and re-assembling them on the remote peer.

  * `State synchronization`: a system and protocol for keeping
    subscribers in sync with published content without allowing
    intermediaries to access or modify unencrypted content

  * `State encryption/decryption`: a library and protocol for end-to-end
    encryption of content and application state


  * `Serialization`: a library and protocol for serializing and deserializing updates to published data structures

  * `Application`: logic and user interface for accessing and
    modifying content

#### Fragmentation Layer

This layer is responsible for fragmenting atomic elements of content (called chunks) produced by the synchronization layer so that they can be sent via a datagram transport such as UDP.  This layer may also be useful for multiplexing multiple data sources via a single stream transport, allowing the content to be fragmented and interleaved so that larger, less urgent messages do not block smaller, more urgent ones unnecessarily.  Each fragment includes the identifier of the chunk it is a part of, plus two numbers encoded using base-128 varint encoding which represent the total size of the chunk and the offset in bytes of the current fragment

Relay nodes (discussed below) may wish to pass fragments on to subscribers as they are received rather than wait until all fragments for a chunk have arrived and the chunk has been published to a channel.  However, this optimization should not interfere with or take priority over chunks which have been published.  Finally, node that the fragmentation needs of the incoming (i.e. publisher) stream may differ from those of the outgoing (i.e. subscriber) stream, such that the content may need to be defragmented and refragmented before being passed along.

#### State Synchronization Layer

This layer is responsible for synchronizing publishers and subscribers
in a scalable way without any knowledge of the structure or semantics
of the data it is synchronizing.

##### Data Structures

The fundamental unit at this layer is a chunk of opaque, encrypted
content emitted by publishers and consumed by consumers.  A given
application might break up its content into an arbitrary set of these
chunks, each of which is identified by a unique, non-zero identifier
up to 256 bits in length, and each of which may be declared to depend
on zero or more other chunks.  The content of each chunk and its
dependency relationships are immutable.  Two chunks may have identical
content and dependencies but different identifiers, but no two chunks
with different content or dependencies may share an identifier.

(todo: Is the immutability of chunks and dependencies going to be a
problem for some applications, e.g. ones that want to rearrange
dependency relationships without resending the content?  If so, we
could make the chunk content and graph structure independent.  We need to make sure unauthorized publishers can’t make any changes to content or structure.)

In order to share content with subscribers, a publisher may define one
or more channels, each of which has its own unique identifier and
which may be declared to point to a chunk via its identifier.  This identifier is also up to 256 bits in length, and should be non-zero.  The
pointer to the chunk is mutable and may change rapidly as new data is
published.

##### Publisher Protocol

The publishing protocol consists primarily of two kinds of datagrams:
chunks and channel updates.

The serialized form of a chunk consists of a protocol header (todo:
define this), the identifier, a list of dependency identifiers, and
the opaque content.  Note, however, that the actual form on the wire may differ due to fragmentation (e.g. each fragment will include a copy of the chunk identifier).  The identifier of a chunk is calculated as the 256-bit cryptographic hash of its content and dependency identifiers.

A channel update consists of a channel identifier and the identifier
of the chunk to which it should point, or zero if the channel should
be deleted.  It also includes a sequence number, ensuring that
subscribers are not confused by out-of-order packet delivery, which
might otherwise cause new content to be overwritten by old content.  The final assembled channel update is then signed with an asymmetric key, allowing but subscribers and any intermediate nodes to verify and authenticate the published content.

A publisher may either publish a new channel or update an existing one
by first sending any new chunks not already known by the receiver and
then sending a channel update to point it to the chunk representing
the "root" of the content to be published.  No chunk may depend on itself directly or indirectly; all chunks participating in such a cycle should be ignored and discarded by the subscriber and any intermediaries.

##### Subscriber Protocol

A subscriber may subscribe to one or more channels by sending a series
of packets, each of which is of one of the following types:

  * `Channel subscribe`: indicates interest in one or more channels,
    specified by their identifiers

  * `Acknowledgement`: provides a list of chunk identifiers already
    known to the subscriber

  * `Negative acknowledgement`: provides a list of chunk identifiers
    referred to directly or indirectly by one or more channels of
    interest but not yet received

A subscriber should only acknowledge a chunk if it has received both
the chunk itself and all its dependencies, whereas a negative
acknowledgement refers only to the chunks themselves and does not
imply that their dependencies are also missing.  Thus, there is no
need to explicitly acknowledge both a chunk and its dependencies, as
the publisher will infer that the subscriber has all the direct and
indirect dependencies of acknowledged chunks.  This allows
reconnecting subscribers to sync very quickly in cases where the
published content has not diverged much from its last known value --
the publisher need only send chunks which have not been acknowledged
explicitly or implicitly.

The fragmentation layer may augment negative acknowledgements with a compressed representation of the fragments already received for each NACKed chunk so that the publisher need only send unreceived chunks.

##### Relay Nodes

In addition to exchanging packets directly, publishers and subscribers
may also communicate indirectly via one or more relay nodes.  These
nodes can provide several benefits:

  * `NAT and firewall traversal`: clients unable to communicate
    directly may be able to do so via a mutually-accessible relay

  * `Scalability`: a bandwidth- or resource-constrained publisher may
    publish to a relay which directly or indirectly feeds a very large
    number of subscribers

  * `Persistence`: a relay can persist the most recently-updated
    content of a channel indefinitely until and unless an authorized
    publisher chooses to update or delete it, making it available to
    subscribers even after the publisher has disconnected

A relay node acts as a subscriber while communicating with a publisher
and vice-versa.

##### Relay Node Access Control

Although the state encryption/decryption layer ensures that the
content published to a channel cannot be read or modified by
unauthorized clients, the synchronization layer cannot by itself
distinguish between legitimate and illegitimate packets.  In
particular, while authorized subscribers can easily detect and discard
illegitimate packets at the decryption layer, relay nodes will not
have the keys necessary to do the same.  Also, the operators of a
given relay node may wish to impose storage and bandwidth quotas on a
per-user and/or per-channel basis, making some form of authentication
essential.

Fortunately, the Transport Layer Security (TLS) protocol provides
authentication and message integrity, solving these issues neatly.
However, because client authentication is not widely used e.g. by Web
browsers, a relay node should not rely on it.  Instead, the node may require an authorization message from the client prior to accepting any packets.  This message must be signed using a
private key corresponding to a public key trusted by the node for this
purpose and specifies a list of applicable nodes (which must include the node to which it is presented to be considered valid), an expiration timestamp, and a list of permissions granted to and quotas
imposed on the presenting client.  Thus, the node need not maintain a
list of per-user permissions and quotas locally; it need only verify
that a trusted authentication service has authorized the client as
specified in the message.

(todo: specify permission message format)

#### State Encryption/Decryption Layer

Above the state synchronization layer, applications are free to use
any encryption strategy they chose, including no encryption at all if
privacy is not desired.  For those which do require privacy, the
following describes a recommended design for the encryption layer,
ideally packaged as a reusable, auditable library.

The design centers on a block cipher, such as AES, combined with a
mode of operation, such as CFB or XTS, which takes a unique
initialization vector as input for each chunk of data encrypted.
Alternatively, a tweakable block cipher, such as Threefish, may be
used, in which case the initialization vector is replaced with a
tweak, and no additional mode of operation is needed.

For maximum security, it may be desirable to encrypt the content
twice with two separate ciphers and/or operation modes, which ensures
that it will remain private if one of the algorithms is cracked, at
which point the content can be re-encrypted with a new pair of
algorithms.  This won't help if both algorithms are found to be
vulnerable in a short amount of time, nor will it guarantee privacy if
the second algorithm is broken after the content is re-encrypted,
since an adversary might have saved a private copy of the content in
its originally-encrypted form.  However, it does make attacks
logistically more difficult.

##### Key Regression

(todo)

##### Key Storage and Distribution

(todo)

#### Serialization Layer

(todo)

#### Application Layer

* Live Broadcasting (Audio): Audio streaming is simple enough to not need Concelo’s dependency framework.

For typical codecs, each audio packet consists of 20 milliseconds or so of data.  These are encoded into individual Concelo chunks, size permitting.  Decoding an individual chunk requires only that chunk data, unless unless of course the data is too large to fit into one chunk.  Each channel update should point to exactly one audio packet.  In this case, Concelo effectively only provides a multicast system for audio data, or perhaps the means to record and replay it.

* Live Broadcasting (Video): Unlike audio, video data can take advantage of chunk dependencies.

Frames of video should generally be encoded in individual chunks, with chunk dependencies going to the frames used for predicting that frame.  There are three types of frames typically used: I-frames (a.k.a. keyframes) contain the complete data for a particular frame, and thus shouldn’t depend on any other frame for decoding; P-frames (“predicted” frames, also delta-frames) reference one or more previous frames, and should be encoded to depend on the chunks representing those frames; and corresponding for B-frames (“bi-predicted” frames), which reference both previous and future frames.

It may be advantageous for codecs that break frames into multiple slices or sections to encode those slices in separate chunks, so data can be filled in incrementally.

A channel update should point to a frame - and if a frame is never directly referenced by a channel update, it shouldn’t be rendered.  This is significant in the case of B-frames and later I-frames that they depend on: we should get a channel update for the B-frame, and then a second channel update for the I-frame it references.

* Live Document Editing (Unversioned; Broadcasted; Non-collaborative): Document editing presents unique challenges, because the state can both be large (i.e. a whole document) and fast-changing (individual keystrokes should be rendered as users type, whenever possible).  We consider the case of versioned, and multi-editor (collaborative) scenarios later.

The document itself should be represented as an tree (of no fixed arity; similar to a Merkle tree), with each node mapping to a chunk.  The tree structure should be fairly stable across small edits, such that an edit will typically only directly affect a small number of nodes.  (How to achieve this is discussed later)  This way, updates can be efficiently propagated by re-sending only the changed nodes and their parents, leading to, roughly, O(log(n)) update sizes, where n is the overall document size.

However, for rapid updates like live keystrokes, the overhead of sending O(log(n)) data for each event can become significant, so we need an alternate representation.  Therefore, a document can not only be represented by a reference to the root of this tree, but also by a short string of edit commands (“insert character ‘x’ at position 43”), each referencing the previous one, ending in a reference to the root of a real document tree.  To reduce the overhead of resyncing a document with a long history, chains of edits should be kept short, probably bounded by O(log(n)).  When a chain grows too long, just resend the complete updated tree as series of new node chunks and a channel update.

As for structuring a document as a tree, a naive approach might be to use the natural structure of the document, i.e. sections, paragraphs, sentences, etc.  However, this can leak a substantial amount of information to an observer with access to only the encrypted chunks and their unencrypted dependency information.  Such an observer would be able to guess sizes and layout of sections/sentences/etc, as well as which sections/etc are being edited.  Given a long history of document editing and a sophisticated language model, it might even be possible to recover complete parts of the document, with high probability.  (further analysis is needed)

To mitigate these possibilities, we should take steps to obfuscate the document structure. Instead of following any pre-existing structure in the document, we need to create our own random structure.  We start by dividing the document into roughly equal chunks, and putting each in a leaf node.  These leaf nodes each store an arbitrary, unique, well-spaced ID.  When a new leaf node is inserted into the tree, it gets an ID numerically between the IDs of the leaf nodes that sit next to it in the document.  If no such ID exists, that portion of the tree must have new IDs assigned, and should be completely re-sent.  When building the tree, groups of nodes are selected randomly for joining into higher-level nodes, until there is only the root remaining.

When sending leaf nodes across the wire, they should all be padded to some fixed size somewhat larger than the largest leaf node.  This way, an attacker has a harder time distinguishing them.

Finally, to mitigate the possibility that an attacker could gain an understanding of where a document is being edited (and to rebalance the tree, which may become unbalanced with prolonged editing), we periodically re-structure the tree (using the algorithm described above), effectively creating a “keyframe” that doesn’t depend on any previous document data.  These “rekeyed” trees can be sent in parallel with other updates, across the wire - and so, cost little to nothing in latency; only bandwidth.

Even this strategy is unlikely to prevent leakage of some structural document data, but it should dramatically slow it.  Further research and thought is needed.

* Live Document Editing (Versioned; Collaborative): (todo)

* Application state syncing: (todo)

* Other use cases: (todo)
