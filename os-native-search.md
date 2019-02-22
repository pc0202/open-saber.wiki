## Native search supports for numeric and string operators.
### Operators 

String fields 
* contains - String match, contains
* startsWith - String match, starts with
* endsWith - String match, ends with
* notContains - negate of contains 
* notStartsWith- negate of startsWith 
* notEndsWith- negate of endsWith 

Also, provided **limit & offset** with request. limit/offset parameter are optional.
Here, **offset** is the start point (a number) and **limit** is the number of record return is present

Number/Object fields
* Default - eq or = - equals
* neq or != - not equals
* gte or >=  - Greater than or equals
* gt or > - Greater than
* lte or <= - Less than or equals
* lt or < - Less than
* between or range  - values between [min, max] and = min value
* or - values belongs to [val 1....val n]

> **Sample 1 - search request with multiple operators** 
* root: @type value (Example:Teacher)
* field: property to filter (Example: SerialNum, teacherName) 
* operator: one of above string or numeric operator (Example: eq, gt)
* Example: Find all Teacher with serialnum as 1
```
{
  "id": "open-saber.registry.search",
  "ver": "1.0",
  "ets": "11234",
  "params": {
    "did": "",
    "key": "",
    "msgid": ""
  },
  "request": {
    "root": {
      "field 1": { "operator 1": value 1 },
      "field 2": { "operator 2": value 2 }
    }
  }
}
```

> **Sample 2 - search for range(between) operator below:**
* root: @type value (Example:Teacher)
* operator: between or range
* Value: [minVal ,maxVal] (Example: [1,3])
* field: property to filter (Example: SerialNum) 
* Example: Find all Teachers with property serialNum range [1-2] 
> NOTE: **For ranges:** if array [] is empty OR if array[1] contains single element OR  if array[2,1] descending order; Empty result returned.
if array elements size not 2 ; Exception raised 

```
{
  "id": "open-saber.registry.search",
  "ver": "1.0",
  "ets": "11234",
  "params": {
    "did": "",
    "key": "",
    "msgid": ""
  },
  "request": {
    "root": {
      "field ": {"operator": value}
    }
  }
}
``` 

> **Sample 3 - search for a property  with **or** operator below:**
* root: @type value (Example:Teacher)
* operator: or
* value: [val 1, val 2,..., val n ] 
* Example: Find all Teachers with property teacherName as "Mahir" or "Jash" 

```
{
  "id": "open-saber.registry.search",
  "ver": "1.0",
  "ets": "11234",
  "params": {
    "did": "",
    "key": "",
    "msgid": ""
  }
  "request": {
    "root": {
      "field": {"operator": value }
    }
  }
}  
```
> **Sample 4 - search to find n nodes from given offset**
* offset is the start point (a number), default value(0) configurable
* limit is the number of record return is present, default value(100) configurable 
* Example: Find 10 Teacher nodes index from 2 

```
{
  "id": "open-saber.registry.search",
  "ver": "1.0",
  "ets": "11234",
  "params": {
    "did": "",
    "key": "",
    "msgid": ""
  },
  "request": {
    "Teacher": {
        // possibly could have some filter too as above samples  
    },
    "limit":10,
    "offset":0
  }
}  
```
