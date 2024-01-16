Virtual Environment Markup Language (VEML) implements an eXtensible Markup Language (XML) schema. This page defines the XML schema.


***

# VEML v1.0

## Sample Document

```
<veml>
  <metadata>
    <title>WebVerse Demo</title>
    <script>main.js</script>
    <script>synchronize.js</script>
    <script>character.js</script>
    <inputevents input="move" event="MoveCharacter(?);"></inputevents>
    <inputevents input="endmove" event="EndMoveCharacter();"></inputevents>
    <inputevents input="look" event="LookCharacter(?);"></inputevents>
    <inputevents input="endlook" event="EndLookCharacter();"></inputevents>
    <synchronizationservice type="vos" address="127.0.0.1:15525" id="test" session="test"></synchronizationservice>
  </metadata>
  <environment>
    <background>
      <panorama>night.png</panorama>
    </background>
    <entity type="meshentity" tag="test" synchronizer="test">
      <transform>
        <position x=0 y=0 z=0></position>
        <rotation x=0 y=0 z=0 w=0></rotation>
        <size x=1 y=1 z=1></size>
      </transform>
      <mesh_name>test.gltf</mesh_name>
      <mesh_resources>test.gltf</mesh_resources>
    </entity>
  </environment>
</veml>
```

## Top-Level Document Fields

* [metadata](https://github.com/Five-Squared-Interactive/VEML/wiki/Document-Structure#metadata-fields) - Contains metadata and top-level information for the world.

* [environment](https://github.com/Five-Squared-Interactive/VEML/wiki/Document-Structure#environment-fields) - Contains information about the contents of the world.

## Metadata Fields

* title - Title for the world.

  Type: String

  Minimum: 1

  Maximum: 1

* script - Scripts to be run in the world.

  Type: String

  Minimum: 0

  Maximum: unbounded

* inputevent - Input events for the world.

  Type: [inputevent](https://github.com/Five-Squared-Interactive/VEML/wiki/InputEvents)

  Minimum: 0

  Maximum: unbounded

* synchronizationservice - Synchronization services for the world.

  Type: [synchronizationservice](https://github.com/Five-Squared-Interactive/VEML/wiki/Synchronization-Service)

  Minimum: 0

  Maximum: unbounded

  Parameters:

  * type - The type of synchronization service to use.

    Minimum: 1

    Maximum: 1

  * address - The address to connect to.

    Minimum: 1

    Maximum: 1

  * id - The ID to use for this client with the service.

    Minimum: 1

    Maximum: 1

  * session - The tag for the session to join.

    Minimum: 1

    Maximum: 1

## Environment Fields

* [background](https://github.com/Five-Squared-Interactive/VEML/wiki/Backgrounds) - Color/panorama to apply to the background.

  Minimum: 1

  Maximum: 1

* [entity](https://github.com/Five-Squared-Interactive/VEML/wiki/Entity) - Entities to place in the environment.

  Minimum: 0

  Maximum: unbounded

  Parameters:

  * type: The type of entity.

    Minimum: 1

    Maximum: 1

  * id: The ID for the entity.

    Minimum: 0

    Maximum: 1

  * tag: The tag for the entity.

    Minimum: 1

    Maximum: 1

  * synchronizer: The synchronizer to use on the entity.

    Minimum: 0

    Maximum: 1

***
