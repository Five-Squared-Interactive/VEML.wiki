Virtual Environment Markup Language (VEML) implements an eXtensible Markup Language (XML) schema. This page defines the top-level XML schema.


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

## Document Fields

* [Metadata]() - Contains metadata and top-level information for the world.

* [Environment]() - Contains information about the contents of the world.


***
