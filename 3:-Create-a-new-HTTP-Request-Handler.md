This page will explain how to configure the API Gateway to process the HTTP request for a given route or to edit a pre-existing one.

## Getting HTTP Request Data


Firstly, navigate to `hertz-server/biz/handler/api/[SERVICE NAME].go`, and modify the generated function. The service `Echo`, for example would have the following generated code.

```
// Echo .
// @router echo/query [GET]
func Echo(ctx context.Context, c *app.RequestContext) {
	var err error
	var req api.Request
	err = c.BindAndValidate(&req)
	if err != nil {
		c.String(consts.StatusBadRequest, err.Error())
		return
	}

	fmt.Println(req.GetMessage())
}
```

The `// @router "Relative URL" ["HTTP Method"]` indicates that the function handles HTTP requests of the specified method and URL, as defined by the Thrift IDL. In the example, the function Echo handles GET requests to `*/echo/query`.


Then, `err = c.BindAndValidate(&req)` validates the formatting of the HTTP request, before assigning the attached JSON to `var req api.Request`. This information can be accessed by `req.Get"fieldName"()`.


## Setting up the Kitex Client

Next, we will need to set up the Kitex client to send the request payload to the backend Kitex servers using Generic Call:

```
// Echo .
// @router echo/query [GET]
func Echo(ctx context.Context, c *app.RequestContext) {
	var err error
	var req api.Request
	err = c.BindAndValidate(&req)
	if err != nil {
		c.String(consts.StatusBadRequest, err.Error())
		return
	}

	p, err := generic.NewThriftFileProvider("../idl/example_service.thrift")
	if err != nil {
		panic(err)
	}
	g, err := generic.JSONThriftGeneric(p)
	if err != nil {
		panic(err)
	}

	// NACOS SERVER CONFIG that is LEFT OUT

	cli, err := genericclient.NewClient(
		"ExampleService",
		g,
		client.WithResolver(resolver.NewNacosResolver(naco_client)),
		client.WithLoadBalancer(loadbalance.NewWeightedBalancer()),
	)

	if err != nil {
		panic(err)
	}
```

In the code above, the service registry and discovery service (Nacos) set up has been left out for brevity. For elaboration after, visit the service registry and discovery wiki page [here](https://github.com/pjanthony2001/API-Gateway/wiki/Nacos-%E2%80%90-Service-Registry-and-Discovery).

Before setting up the Kitex client, we have:

```
p, err := generic.NewThriftFileProvider("../idl/example_service.thrift")
g, err := generic.JSONThriftGeneric(p)
```
which will be the interface definition language (IDL) that the Kitex client will use.

Then, we have `cli, err := genericclient.NewClient(...)` to create a new Kitex client to communicate with the backend, where the first argument is the name of the client, the second is `g` which defines the IDL, the third is the service registry and discovery service (Nacos) to use, and the last is the load balancer to use. We have decided to use round robin load balancing as the way to distribute requests efficiently to the Backend. 


## Forwarding the Request to the Backend

To send the request to the Backend using Generic call, we then have:

```
respRpc, err := cli.GenericCall(ctx, "ExampleMethod", ParseRequest(req.Get"FieldName"()))
```
```
func ParseRequest(Message string) (json string) {
	return fmt.Sprintf("{\"Msg\" : \"%s\"}", Message)
}
```
The second argument `"ExampleMethod"` is the name of the method to call, and the last argument is the JSON to be sent to as an argument to the method.

To process the response, we unmarshall it:

```
var responseData map[string]interface{}
err = jsoniter.Unmarshal([]byte(respRpc.(string)), &responseData)
```
Finally, we have to return the response to the client that made the HTTP Request:

```
Message := responseData["Msg"].(string)

resp := &api.Response{
	Message: Message,
	Flag:    req.GetFlag(),
}
c.JSON(consts.StatusOK, resp)
```

