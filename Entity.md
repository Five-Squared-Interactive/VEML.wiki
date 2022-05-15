The VEML document can specify 0 or more entities to place in the environment. This page outlines the entity types defined in the VEML specification.

# What is an Entity?

An entity is any type of object that exists in an environment. It can be solid, liquid, invisible, part of the UI, or something else.

# Base Entity Definition

* transform: [transform]() - The transform of the entity.

  Minimum: 1

  Maximum: 1

* children: entity[] - The entities that fall directly under this entity in the hierarchy tree.

  Minimum: 0

  Maximum: unbounded

* tag: string - A tag to apply to the entity.

  Minimum: 0

  Maximum: 1

* synchronizer: string - ID of the synchronizer to synchronize the entity with.

  Minimum: 0

  Maximum: 1

# Container Entity Definition

# Character Entity Definition

# Mesh Entity Definition

# Light Entity Definition

# Terrain Entity Definition

# Text Entity Definition