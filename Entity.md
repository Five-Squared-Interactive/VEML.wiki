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

The container entity extends the [base entity]().

It does not contain any additional fields.

# Character Entity Definition

The character entity extends the [base entity]().

Additional Fields:

* model: string[] - The 3D model to use for the character. Defaults to platform's default.

  Minimum: 0

  Maximum: 1

* model_transform: [transform]() - The transform to apply to the 3D model relative to the entity. Defaults to position: 0, 0, 0; rotation: 0, 0, 0, 1; scale: 1, 1, 1.

  Minimum: 0

  Maximum: 1

# Mesh Entity Definition

The mesh entity extends the [base entity]().

Additional Fields:

* mesh_name: string - Name of the mesh model to load.

  Minimum: 1

  Maximum: 1

* mesh_resources: string[] - Resources to download to enable the loading of the mesh model.

  Minimum: 0

  Maximum: 1

# Light Entity Definition

The light entity extends the [base entity]().

* color: string - Color (either RGB/RGBA or Hex color code) to apply to the light. Defaults to white.

* temperature: integer - Temperature in Kelvin to apply to the light.

* intensity: float - Intensity multiplier to apply to the light.

* range: float - Range of the light.

* spot_angle - Angle of the light's spotlight cone in degrees.

  * inner: float - Inner spot angle.

  * outer: float - Outer spot angle.

* type - Type of the light. Can be "directional", "spot", or "point".

# Terrain Entity Definition

# Text Entity Definition