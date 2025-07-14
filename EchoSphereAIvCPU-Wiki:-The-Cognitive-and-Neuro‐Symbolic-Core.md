Wiki: The Cognitive and Neuro-Symbolic Core
Document ID: ES-ARC-002
Status: Finalized
Architect: Josephis K. Wade

Overview
This document details the "mind" of the vCPU. It specifies how EchoSphere represents information, coordinates its internal modules, and learns from experience, bridging the gap between symbolic reasoning and connectionist pattern recognition.

Section 3: Global Workspace Theory (GWT) as the Control Architecture
The vCPU's executive control is governed by a computational implementation of Global Workspace Theory (GWT). This architecture provides a principled framework for coordinating a multitude of parallel, specialist modules to produce a coherent, serial stream of "conscious" computation.

Architectural Pattern: Hybrid Actor/Blackboard Model

Specialist Modules as Actors: Each cognitive module (Perception, Planning, etc.) is implemented as a Pykka Actor, ensuring strict state encapsulation and modularity. Pykka is chosen for its simplicity in a single-process prototype, with a future scaling path via Thespian.

Global Workspace as a Facade Actor: The Global Workspace/Blackboard is implemented as a central Facade Actor (WorkspaceActor). This actor encapsulates the shared state, preventing the "big bag of shared state" anti-pattern.

Broadcast via the Observer Pattern: The WorkspaceActor acts as the Subject in an Observer pattern. Other actors subscribe to it and are automatically notified of state changes, implementing the GWT "global broadcast" in a decoupled, event-driven manner.

Section 4: Neuro-Symbolic Cognition via Vector Symbolic Architectures (VSA)
EchoSphere adopts Vector Symbolic Architectures (VSA)—specifically Holographic Reduced Representations (HRR)—as its universal data representation.

Core Principles: VSA represents all concepts as high-dimensional vectors (hypervectors). Structured information is created using two key algebraic operations:

Bundling (⊕): Element-wise vector addition to create unordered sets. The result is similar to its constituents.

Binding (⊗): Circular convolution to create ordered, structured associations (e.g., key-value pairs). The result is dissimilar to its inputs but preserves relational similarity.

Implementation Library: torchhd

Rationale: torchhd is chosen for its foundation on PyTorch, providing a clear path to GPU acceleration and seamless integration with the broader deep learning ecosystem.

Section 5: Associative Memory via a Hybrid Vector-Graph Database
The VSA knowledge base requires a persistence layer that can handle both explicit relationships and semantic similarity.

Technology Choice: Neo4j

Rationale: Neo4j is chosen for its mature, native vector search capabilities integrated directly into the Cypher query language. This provides the necessary hybrid functionality to perform both logical traversal of relationships and semantic search on hypervectors.

Architecture: In this model, entities are nodes, relationships are edges, and VSA hypervectors are indexed properties on the nodes.