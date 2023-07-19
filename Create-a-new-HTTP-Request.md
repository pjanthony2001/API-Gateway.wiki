This page will explain how to configure the API Gateway to accept a new HTTP request method for a given route or to edit a pre-existing one.

## Getting HTTP Request Data


Firstly, navigate to `hertz-server/biz/handler/api/*.go`, then create a new function. For example,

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

Add `// @router "Relative URL" ["HTTP Method"]` to assign the function to handling the HTTP requests of the specified method and URL. In the example, the function Echo handles GET requests to `*/echo/query`.


Then, `err = c.BindAndValidate(&req)` validates the formatting of the HTTP request, before assigning the attached JSON to `var req api.Request`. This information can be accessed by `req.Get"fieldName"`.


## Setting up the Kitex Client

Next, we will need to set up the Kitex client to send the request payload to the backend Kitex servers.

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

	fmt.Println(req.GetFlag())
	fmt.Println(req.GetMessage())

	p, err := generic.NewThriftFileProvider("../idl/example_service.thrift")
	if err != nil {
		panic(err)
	}
	g, err := generic.JSONThriftGeneric(p)
	if err != nil {
		panic(err)
	}

	// the nacos server config
	sc := []constant.ServerConfig{
		*constant.NewServerConfig("127.0.0.1", 8848),
	}

	// the nacos client config
	cc := constant.ClientConfig{
		NamespaceId:         "public",
		TimeoutMs:           5000,
		NotLoadCacheAtStart: true,
		LogDir:              "/tmp/nacos/log",
		CacheDir:            "/tmp/nacos/cache",
		LogLevel:            "info",
		Username:            "your-name",
		Password:            "your-password",
	}

	naco_client, err := clients.NewNamingClient(
		vo.NacosClientParam{
			ClientConfig:  &cc,
			ServerConfigs: sc,
		},
	)
	if err != nil {
		panic(err)
	}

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