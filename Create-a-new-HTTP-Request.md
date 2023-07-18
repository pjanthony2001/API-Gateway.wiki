This page will explain how to configure the API Gateway to accept a new HTTP request method for a given route or to edit a pre-existing one.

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
}

```