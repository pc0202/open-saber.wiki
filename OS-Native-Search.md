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
* Default - eq / = - equals
* neq / != - not equals
* gte / >=  - Greater than or equals
* gt / > - Greater than
* lte / <= - Less than or equals
* lt / < - Less than
* between / range  - values between [min, max] and = min value
* or - values belongs to [val 1....val n]

Sample request payload change:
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

Sample payload for numeric operator for range ( between )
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

Sample request payload changes:
```
{"request": {
    "Teacher": {
      "teacherName": {"or": ["name1","name 2"] },
    },
  },
       "limit":10,
       "offset":2

}  
```
Here, **offset** is the start point (a number) and **limit** is the number of record return is present