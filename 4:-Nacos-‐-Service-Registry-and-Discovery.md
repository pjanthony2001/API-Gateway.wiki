Service discovery and registry are concepts related to managing and locating services in distributed systems. 

In API-Gateway, we use Nacos to provide this service. 

This page can be broadly separated into 2 parts - Service Discovery to be implemented in the Hertz server and Service Registry to be implemented in the Kitex Server.

## Service Discovery for Hertz

Firstly, navigate to hertz-server/biz/handler/api/*.go, then we set up the Nacos Server Config:

```
sc := []constant.ServerConfig{
	*constant.NewServerConfig("127.0.0.1", 8848),
}
```

where the first argument is IP for the server to be hosted at, and the second is the port number.

Then, we set up the Nacos Client Config:

```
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
```

Finally, we use both Configs to set up the Nacos Client:

```
naco_client, err := clients.NewNamingClient(
	vo.NacosClientParam{
		ClientConfig:  &cc,
		ServerConfigs: sc,
	},
)
```

This Nacos client is used in the Kitex Generic Client (as referenced in "Create a HTTP Request Method") :

```
cli, err := genericclient.NewClient(
	"ExampleService",
	g,
	client.WithResolver(resolver.NewNacosResolver(naco_client)),
	client.WithLoadBalancer(loadbalance.NewWeightedBalancer()),
)
```

## Service Registry for Kitex

Navigate to */kitex_service/server.go.

As explained above, we again set up the Nacos Client in `main()`:

```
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

cli, err := clients.NewNamingClient(
	vo.NacosClientParam{
		ClientConfig:  &cc,
		ServerConfigs: sc,
	},
)
```

This Nacos Client is then used to set up the Kitex server:

```
svr := genericserver.NewServer(
	new(GenericServiceImpl),
	g,
	server.WithServerBasicInfo(&rpcinfo.EndpointBasicInfo{ServiceName: "ExampleService"}),
	server.WithServiceAddr(add),
	server.WithRegistry(registry.NewNacosRegistry(cli)),
)
```
