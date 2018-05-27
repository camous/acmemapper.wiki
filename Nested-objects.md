`ACMEMAPPER` supports basic nested/composed objects with limit of 2 levels:
1. Source nested property to property

_Input_
```json
{
    "sourceproperty" : {
        "sourcenestedproperty1" : "value1",
        "sourcenestedproperty2" : "value2"
    }
}
```

2. Property to destination nested property

_Output_
```json
{
    "destinationproperty" : {
        "destinationnestedproperty1" : "value1",
        "destinationnestedproperty2" : "value2"
    }
}
```

3. Source nested property to nested destination property (2 above scenarios mixed up)

