### Force properties value

```json
"type": {
  "type": "string",
  "enum": [ "gauge" ],
  "options": {
    "hidden": true
  }
},
```

### Additional properties

* [Example](http://jeremydorn.com/json-editor/?schema=N4IgLgngDgpiBcID2AjAVjAxmEAaEUATkrIWAJYwDOCosJANnPKJLAsuljvlAIZgwMQgDsACsVIVqtEADoAVLLbNOGbHgKTh0mixB8A5s1bRV5EUOOEQAX3sPbQAAA==&value=N4IgDgpg9mA2EgFygOIEsB2UmgIYHMFEBWAXwBoQAFTbZEAogRjNNKAA&theme=bootstrap2&iconlib=fontawesome4&object_layout=normal&show_errors=interaction)

* [jdorn/json-editor#214](https://github.com/jdorn/json-editor/issues/214)

```
{
  "type": "object",
  "properties": {
    "people": {
      "type": "object",
      "patternProperties": {
        ".*": {
          "type": "object",
          "properties": {
            "age": {"type": "integer"}
          }
        }
      }
    }
  }
}
```