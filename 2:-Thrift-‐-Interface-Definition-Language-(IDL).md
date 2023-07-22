This page will explain how to use Thrift with reference to API-Gateway, specifically the .

For a more comprehensive overview on Thrift, refer to the [Thrift Docs](https://thrift.apache.org/docs/).

## Structs

Structs are composed of fields, and serve as the basic building blocks of the Thrift IDL. 

For example, in the case of API-Gateway, we want `Request` to have a message (of type `string`) and a flag (of type `32-bit integer`), so we have:

```
struct Request {
    1 : string Message
    2 : i32 Flag
}
```

as the format for the `Request`. Similarly, for the `Response`, we have:

```
struct Response {
    1 : string Message
    2 : i32 Flag
}
```
These structures can be altered as desired, and fields of different types can be utilized. Refer to the [Thrift Docs on Fields](https://thrift.apache.org/docs/idl.html#field) and [Thrift Docs on Types](https://thrift.apache.org/docs/idl.html#types) for more information. 

## Services

In general, services are defined with a service name and methods that define service functionality. Refer to the [Thrift Docs on Functions](https://thrift.apache.org/docs/idl#functions) for more information on method definition. As such, we define the service `Echo` as follows:

```
service Echo {
    Response echo (1 : Request req) (api.get="echo/query");
}
```

with the additional parameter `(api.get="echo/query")` to define the HTTP routing for this particular method `echo`.

