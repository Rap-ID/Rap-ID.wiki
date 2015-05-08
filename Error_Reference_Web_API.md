Error Reference of Web API
=====

Version: `v1.0-draft`, fits with [Web API v1.0-draft](Web_API).

Draftsman: coderfox

Reviewer: coderfox

Error Object
-----

An example is like this:

```
{
    "error": {
        "id": 10000,
        "msg": "Server error."
    }
}
```

The `/error/id` represents the error code and `/error/msg` represents the explanation.

If no error occurs, the error code would be `0`.
