Virtual Environment Markup Language (VEML) implements an eXtensible Markup Language (XML) schema. This page defines the XML schema.


***

# VEML v0.1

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

* [metadata](https://github.com/Five-Squared-Interactive/VEML/wiki/High-Level-Document-Structure#Metadata-Fields) - Contains metadata and top-level information for the world.

* [environment]() - Contains information about the contents of the world.

## Metadata Fields

* title - The title for the document.

* script - Script to load. Will be loaded immediately.

* inputevent - Event to invoke when an input is received.

  Parameters:

  * [input]() - Input to monitor.

  * event - Code to invoke when input received.

* [synchronizationservice]() - A synchronization service to connect to when the document is loaded.

  Parameters:

  * type - The type of synchronization service to use.

  * address - The address to connect to.

  * id - The ID to use for this client with the service.

  * session - The tag for the session to join.

***
