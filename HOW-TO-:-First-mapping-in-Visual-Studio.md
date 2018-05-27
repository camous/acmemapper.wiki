1. Add `ACMEMAPPER` nuget package to your Visual Studio project
2. Create a subfolder called `Maps` & create a new `myobjecttype.json` file
3. Copy Paste following mapping definition into `myobjecttype.json`
```json
{
    "$version" : "1.0",
    "myobjecttype" : [
        {
            "systemA" : {
                "property" : "systemAfield1"
            },
            "systemB" : {
                "property" : "systemBfield1"
            }
        },
        {
            "systemA" : {
                "property" : "systemAfield2"
            },
            "systemB" : {
                "property" : "systemBfield2"
            }
        }
    ]
}
```
4. in your source code, instantiate `Mapper` with source system `systemA` and destination system `systemB`
5. map an input `JObject` with 2 property `systemAfield1` & `systemAfield2`
```json
{
   "systemAfield1" : "mystringvalue1",
   "systemAfield2" : "mystringvalue2"
}
```
6. checkout the result 🥇 