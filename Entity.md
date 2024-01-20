The VEML document can specify 0 or more entities to place in the environment. This page outlines the entity types defined in the VEML specification.

# What is an Entity?

An entity is any type of object that exists in an environment. It can be solid, fluid, invisible, part of the UI, or something else.

# Base Entity Definition

Elements:

* transform: [transform](https://github.com/Five-Squared-Interactive/VEML/wiki/Transform) - The transform of the entity.

  Minimum: 1

  Maximum: 1

* entity: entity[] - The entities that fall directly under this entity in the hierarchy tree.

  Minimum: 0

  Maximum: unbounded

* synchronizer: string - ID of the synchronizer to synchronize the entity with.

  Minimum: 0

  Maximum: 1

Attributes:

* tag: string - A tag to apply to the entity. This differs from an ID in that an entity is not guaranteed to be uniquely identifiable by its tag. Intended to be human readable.

  Minimum: 1

  Maximum: 1
  
* id: string - A UUID-encoded identifier for the entity. If one is not provided, the engine will define a new one.

  Minimum: 0

  Maximum: 1
  
* on-load-event: string - An optional event (script logic) to invoke upon completing loading of the entity.

  Minimum: 0

  Maximum: 1

# Container Entity Definition

The container entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.

# Character Entity Definition

The character entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.
  
# Canvas Entity Definition

The character entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.
  
# Button Entity Definition

The character entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

Additional Fields:

* on-click-event: string - An event to invoke upon clicking of the button.

  Minimum: 0

  Maximum: 1

# Input Entity Definition

The character entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.

# Mesh Entity Definition

The mesh entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

Additional Fields:

* mesh-name: string - Name of the top-level mesh.

  Minimum: 1

  Maximum: 1

* mesh-resource: string[] - A list of files containing mesh resources to load for the mesh.

  Minimum: 1

  Maximum: unbounded

# Light Entity Definition

The light entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.

# Terrain Entity Definition

The terrain entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

Additional Fields:

* length: double - Length (in meters) of the terrain.

  Minimum: 1

  Maximum: 1

* width: double - Width (in meters) of the terrain.

  Minimum: 1

  Maximum: 1

* height: double - Height (in meters) of the terrain.

  Minimum: 1

  Maximum: 1

* heights: string - A comma-separated 2D array of heights.

  Example (for a 4x4x4 terrain):

  ```
  "0,1,2,3;3,2,1,0;1,2,0,3;2,1,3,0"
  ```
  
  Minimum: 1

  Maximum: 1

# Text Entity Definition

The text entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

Additional Fields:

* text: string - Text to place on the text entity.

  Minimum: 1

  Maximum: 1

* font_size: float - Size to apply to the text entity's font.

  Minimum: 1

  Maximum: 1
  
# Voxel Entity Definition

The voxel entity extends the [base entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity#base-entity-definition).

It does not contain any additional fields.