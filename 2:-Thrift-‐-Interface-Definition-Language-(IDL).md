This page will explain how to use Thrift with reference to API-Gateway.

For a more comprehensive overview on Thrift, refer to the [Thrift Docs](https://thrift.apache.org/docs/).

## Structs

Structs are composed of fields, and serve as the basic building blocks of the Thrift IDL. 

For example, in the case of API-Gateway, we want Requests to have a message and a flag, so we have:

```
struct Request {
    1 : string Message
    2 : i32 Flag
}
```



## Services

