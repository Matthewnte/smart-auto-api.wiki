## Content-Type

1. application/json: All responses will be in JSON data format.

## Response Body

### Success

```
{
  "status": "success",
  "msg": STR,
  "data": {
    "type": "{{DATA_TYPE}}",
    "content": "{{CONTENT_DATA}}"
  }
}
```

#### response.json.data.type

- object
- array
- string
- number

### Error

```
{
  "status": "error",
  "err": {
    msg: STR,
    ...
  },
  "errors": [
    {
      msg: STR,
      ...
    },
  ]
}
```

## Response Status

### HTTP

Codes | Interpretation | Meaning
:---: | -------------- | -------
200   | success          | Successful transaction
400   | generic user error | Non-auth related user error
401   | unauthenticated  | Unknown/unacceptable user credentials
403   | unauthorized     | Unauthorized user access
429   | request limit    | Too many requests. Check the X-RateLimit-Limit, X-RateLimit-Remaining and X-RateLimit-Reset headers
500   | system error     | Error caused due to internal workings of the system, not necessarily because of the user input