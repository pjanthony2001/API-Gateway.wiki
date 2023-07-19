## 3.0 Prerequisites
1) Install Golang https://go.dev/doc/install
2) Install Hertz https://www.cloudwego.io/docs/hertz/getting-started/
3) Install Kitex https://www.cloudwego.io/docs/kitex/getting-started/
4)  Install Nacos https://nacos.io/en-us/docs/quick-start.html
5) Install hz run `go install github.com/cloudwego/hertz/cmd/hz@v0.5.0`
6) Clone API-Gateway https://github.com/pjanthony2001/API-Gateway


## 3.1 Set up the Hertz Server
1) Open a terminal window and navigate to `hertz-server` directory of API-Gateway
2) `go run .` to start the server on `localhost:8080`

   
## 3.2 Set up a Nacos Registry Server
1) Open a terminal window in the directory where Nacos was installed
2) `./startup.cmd -m standalone` to start the server on `localhost:8848`

## 3.1 Set up the Kitex Service
1) Open a terminal window and navigate to the `kitex_service` directory
2) `go run .` to start the server on `localhost:8888`

## 3.3 Send a HTTP Request
1) Send a GET request with the following command `curl -X GET localhost:8080/echo/query --json <JSON HERE>`
2) JSON should have `"Message" : "<string>"` and `"Flag" : <integer>`, following the structure in the `hertz.thrift` idl
3) Ensure that your JSON request utilises `'{"<key>" : "<element>"}'` structure. Ex: `'{"Message" : "Hallo"}'`
4) Alternatively you can run the following command in the project directory: `curl -X GET localhost:8080/echo/query --json "@message.json"`