Native search supports for numeric and string operators.

### Numeric operators extended supports are:
 
**eq("="), neq("!="),**
**gte(">="), lte("<="), gt(">"), lt("<"), **
**between("range"), or("or") **

## NOTE: default is **eq(=)**

Below request payload change:
```
{
  "request": {
    "Teacher": {
      "serialNum": { "gt": 1 },
      "gender": { "eq": "GenderTypeCode-MALE" }
    }
  }
}
```

Numeric operator for range ( between )
```
{
  "request": {
    "Teacher": {
      "serialNum": {"between":[1,3]}
    }
  }
}
``` 
**For ranges:** if array [] is empty OR if array[1] contains single element OR  if array[2,1] descending order; Empty result returned.
if array elements size not 2 ; Exception raised 