# Types

  - [InMemoryNodeStorage](/InMemoryNodeStorage)
  - [InMemoryNode](/InMemoryNode)
  - [InMemoryNode.NodeType.CodingKeys](/InMemoryNode_NodeType_CodingKeys)
  - [SQLiteNodeStorage](/SQLiteNodeStorage):
    This implementation keeps one version in memory and stores committed version to disk in an SQLite database
    `self.version` contains the current version which still needs to be committed to the database
  - [SQLiteNode](/SQLiteNode)
  - [IAVLErrors](/IAVLErrors)
  - [LazyBox](/LazyBox)
  - [ProofLeafNode](/ProofLeafNode)
  - [Side](/Side)
  - [ProofInnerNode](/ProofInnerNode)
  - [AbsenceOp](/AbsenceOp)
  - [ValueOp](/ValueOp)
  - [PathWithLeaf](/PathWithLeaf)
  - [PathToLeaf1](/PathToLeaf1):
    PathToLeaf represents an inner path to a leaf node.
    Note that the nodes are ordered such that the last one is closest
    to the root of the tree.
  - [RangeProof](/RangeProof)
  - [ImmutableTree](/ImmutableTree):
    The `ImmutableTree` implementation aims to mimic the equivalent Go `ImmutableTree`.
    However, the design we implement ere is such that we have encapsulated the storage and access
    to the nodes into the `NodeStorageProtocol`. Therefore, any loading, saving, deleting, managing of
    cache, memory and such is expected to be handled and delegated to the storage implementation itself.
    We are providing this struct because as part of the design process, it was implemented before eventually
    being carved out in favour of the `NodeStorageProtocol` and the `NodeProtocol`. As it may be
    useful as part of the coming development of future CosmosSwift milestones, we keep it as suc for now, albeit
    as part of the Legacy module.
    This tree is not thread safe.
  - [MutableTree](/MutableTree):
    The `MutableTree` implementation aims to mimic the equivalent Go `MutableTree`.
    However, the design we implement ere is such that we have encapsulated the storage and access
    to the nodes into the `NodeStorageProtocol`. Therefore, any loading, saving, deleting, managing of
    cache, memory and such is expected to be handled and delegated to the storage implementation itself.
    We are providing this struct because as part of the design process, it was implemented before eventually
    being carved out in favour of the `NodeStorageProtocol` and the `NodeProtocol`. As it may be
    useful as part of the coming development of future CosmosSwift milestones, we keep it as suc for now, albeit
    as part of the Legacy module.
  - [NodeKey](/NodeKey)

# Protocols

  - [CoderProtocol](/CoderProtocol):
    The protocol Coder describes the primitives required to serialize structures.
    A Coder accumulates bytes into a buffer which can then be pushed to storage.
    The reference implementation uses Amino.
  - [HasherProtocol](/HasherProtocol)
  - [InitialisableProtocol](/InitialisableProtocol)
  - [NodeProtocol](/NodeProtocol)
  - [NodeStorageProtocol](/NodeStorageProtocol)
  - [ProofInnerNodeProtocol](/ProofInnerNodeProtocol)
  - [Tree](/Tree)

# Global Typealiases

  - [PathToLeaf](/PathToLeaf):
    PathToLeaf represents an inner path to a leaf node.
    Note that the nodes are ordered such that the last one is closest
    to the root of the tree.
