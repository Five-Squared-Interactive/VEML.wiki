The transform describes an entity's transformation. This page outlines the transform structure of the VEML specification.

# Layout

* position - Position of the entity. Required.

  * x: float - X component of the entity's position.

  * y: float - Y component of the entity's position.

  * z: float - Z component of the entity's position.

* rotation - Rotation of the entity. Required.

  * x: float - X component of the entity's quaternion rotation.

  * y: float - Y component of the entity's quaternion rotation.

  * z: float - Z component of the entity's quaternion rotation.

  * w: float - W component of the entity's quaternion rotation.

* scale - Scale of the entity. Can only be used if "size" is excluded.

  * x: float - X component of the entity's scale.

  * y: float - Y component of the entity's scale.

  * z: float - Z component of the entity's scale.

* size - Size of the entity. Can only be used if "scale" is excluded.

  * x: float - X component of the entity's size (in meters).

  * y: float - Y component of the entity's size (in meters).

  * z: float - Z component of the entity's size (in meters).