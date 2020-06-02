# Types

  - [SQLiteNodeStorage](/SQLiteNodeStorage):
    This implementation keeps one version in memory and stores committed version to disk in an SQLite database
    `self.version` contains the current version which still needs to be committed to the database
  - [SQLiteNode](/SQLiteNode)
  - [IAVLErrors](/IAVLErrors)
  - [ImmutableTree](/ImmutableTree)
  - [InMemoryNodeStorage](/InMemoryNodeStorage)
  - [InMemoryNode](/InMemoryNode)
  - [InMemoryNode.NodeType.CodingKeys](/InMemoryNode_NodeType_CodingKeys)
  - [LazyBox](/LazyBox)
  - [MutableTree](/MutableTree)
  - [NodeKey](/NodeKey)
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
