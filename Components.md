# Constructing models with components

## Structure of the model
Many data models can be described as a tree or a graph. Both structures are constructed from nodes and edges connecting a pair of nodes. An edge can have a direction or non-directional. 

The tree structure has a single root node and every node has may have several child nodes. A node without any child node is also allowed and these nodes are called a leaf. In the tree structure, there is a natural direction of edges which point from the parent node towards each child of that node.

In a graph, usually there is no special node like a root node. One can describe the graph structure by associating to each node the neighbors, i.e. the nodes linked to that node by an edge.

## Model building
Here we concentrate on a model with a tree structure. For example, a physical object, e.g. a car is constructed from various components. A large component are likely to be constructed from a smaller component, and several instances of one type of component may be used in different places.

## Component type
Component type represents the type of the component. Given a component type, it should be possible to create an instance of the component including all the sub-components. A component contains a list of sub-components as instances, as each sub-component has unique properties like the geometric location inside the parent component.

A new component can be created from an existing one (base component). This is similar to creating a new class from a base class in object-oriented programming. If a new component is created without extra children, then the new component type will be treated as an alias to the base component.

## Component instance
An instance of a component can appear in the model description itself or as a child of another component, in the definition of a component type. A component may be decorated with more sub-components after they are instantiated. This feature is useful, for example, when describing a document which is composed of several chapters and within each chapter they can be several sections. Not all chapter has the same number of sections, but they share the same format.

## Examples
```yaml
model:
  building{Building}

components:
  - Building{}:
    - 1F{Floor}:
      - 101{StandardRoom}
      - 102{StandardRoom}
    - 2F{Floor}:
      - kitchen{Kitchen}
      - dining{DiningRoom}
    - Floor{}:
      - corridor{Corridor}
      - window{Window}
```

