## Document format
```yaml
header:
  name: My model
  version: v1.0.0
  author: Myself

model:
  html{html}:
  - head{head}:
    - title{title}
  - body{body}:
    - spa{App}

components:
- App{div}:
  - menu{Menu}
  - mainPanel{MainPanel}
  - footer{Footer}
- Menu{div}:
  - File{div}:
    - Open{label}
    - Exit{label}
- MainPanel{div}:
- Footer{label}

properties:
  App:
    width: 100%
    height: 100%
```

## Header section
Metadata of the document

## Model section
This section should have a single ComponentInstance.

## Components section
This section contains a list of ComponentType definitions.

## Properties section
This section contains the property list of each named component as a map.

## JSON format
The command sdm-toJson.py will convert the YAML format into a JSON format where the shorthand notation "name{cType}: []" will be converted into an JSON object with "name", "cType" and "children" keys. 