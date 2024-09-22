# Modeling structured data with item list

## Structured data description
There are a number of text-based format to describe structured data, i.e. XML, JSON or YAML. To describe a model of rooms in a building, it can look something like below in XML and JSON, respectively.

<table>
<tr><th>XML</th><th>JSON</th></tr>
<tr>
<td>

```xml
<xml valign="top">
  <Building name="buildingA">
    <Floor id="1F">
      <Room id="101" />
      <Room id="102" />
    </Floor>
    <Floor id="2F">
      <Room id="201" />
      <Room id="202" />
    </Floor>
  </Building>
</xml>
```
<br />

</td><td>

```json
{
  "type": "Building",
  "name": "buildingA", 
  "floors": [
    {
      "type": "Floor",
      "name": "1F",
      "rooms": [
        {
          "type": "Room",
          "name": "101"
        }, {
          "type": "Room",
          "name": "102"
        }
      ]
    }, {
      "type": "Floor",
      "name": "2F",
      "rooms": [
        {
          "type": "Room",
          "name": "201"
        }, {
          "type": "Room",
          "name": "202"
        }
      ]
    }
  ]
}
```

</td></tr>
</table>

It could be simpler in YAML like

```yaml
type: Building
name: buildingA
floors:
- type: Floor
  name: 1F
  rooms:
  - type: Room
    name: 101
  - type: Room
    name: 102
- type: Floor
  name: 2F
  rooms:
  - type: Room
    name: 201
  - type: Room
    name: 202
```

## Data structure as an item list
In order to describe just the hierarchical data structure, it could be simply realized as an item list as follows. Each line describes the ```<name> : <type>``` of the entity. 
- buildingA : Building
  - 1F : Floor
    - 101 : Room
    - 102 : Room
  - 2F : Floor
    - 201 : Room
    - 202 : Room

However, this is not a valid YAML format. This package assumes that every entity in the data structure has a name and a type and describe it as a map with a single key "name{type}" and the value would be a list which contains the substructure. The entity without any subcomponents would be just a string "name{type}". The following is a valid YAML format which looks close to an item list. It is left to the application to reconstruct the hierarchical structure of entities. 
```yaml
buildingA{Building}:
- 1F{Floor}:
  - 101{Room}
  - 102{Room}
- 2F{Floor}:
  - 201{Room}
  - 202{Room}  
```

Every entity (or object) has the following properties. The key "cType" is used since "type" is often used as a keyword in various programming languages including Python.
```json
{
  "cType": "ObjectType",
  "name": "ObjectName",
  "children": [],
  "properties": {}
}
```

