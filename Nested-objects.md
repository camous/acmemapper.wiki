`ACMEMAPPER` supports basic nested/composed objects with limit of 1 level either for source or destination object

3. Source nested property to nested destination property (2 above scenarios mixed)

## DEFINITION CONFIGURATION

All nested scenarios are configured with `fromsubproperty` & `tosubproperty` property.

_input_ : systemSource
```json
{
    "flatproperty" : "hello flat value",
    "nestedproperty" : {
        "nestedvalue" : "hello nested value"
    }
}
```

### Nested to flat property
_configuration_
```json
{
    "systemSource" : {
        "property" : "nestedproperty"
    },
    "systemDestination" : {
        "property" : "flatdestinationproperty",
        "fromsubproperty" : "nestedvalue"
    }
}
```

_ouput_
```json
{
    "flatdestinationproperty" : "hello nested value"
}
```

### Flat to nested property
_configuration_
```json
{
    "systemSource" : {
        "property" : "flatproperty"
    },
    "systemDestination" : {
        "property" : "nesteddestinationproperty",
        "tosubproperty" : "nestedsubproperty"
    }
}
```

_ouput_
```json
{
    "nesteddestinationproperty" : {
        "nestedsubproperty" : "hello flat value"
    }
}
```

### Nested to nested property
_configuration_
```json
{
    "systemSource" : {
        "property" : "nestedproperty"
    },
    "systemDestination" : {
        "property" : "nesteddestinationproperty",
        "fromsubproperty" : "nestedvalue",
        "tosubproperty" : "nestedsubproperty"
    }
}
```

_ouput_
```json
{
    "nesteddestinationproperty" : {
        "nestedsubproperty" : "hello nested value"
    }
}
```