See [example server](https://github.com/utrack/clay/blob/master/doc/example/main.go).

This example uses sample SummatorService API w/ YAML-annotated HTTP endpoints and bundled server `utrack/clay.Server`.

##### Generating Go code
First, generate your Go code from [protofile](https://github.com/utrack/clay/blob/master/doc/example/pb/sum.proto) using protoc:
```
cd doc/example/pb
protoc -I/usr/local/include -I. \
  -I$GOPATH/src \
  -I$GOPATH/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
  --go_out=plugins=grpc:. --goclay_out=grpc_api_configuration=sum.yaml:. ./sum.proto
```
- This command generates HTTP endpoints based on YAML description. See [Describing HTTP endpoints](https://github.com/utrack/clay/wiki/HTTP-EP-description) for info on YAML and inline HTTP endpoint definitons.

##### Implementation
Then [finish](https://github.com/utrack/clay/blob/master/doc/example/main.go#L25-L41) your gRPC service implementation as usual:
```
// SumImpl is an implementation of SummatorService.
type SumImpl struct{}

// Sum implements SummatorServer.Sum.
func (s *SumImpl) Sum(ctx context.Context, r *pb.SumRequest) (*pb.SumResponse, error) {
	if r.GetA() == 0 {
		return nil, errors.New("a is zero")
	}

	if r.GetB() == 65536 {
		panic(errors.New("we've got a problem!"))
	}

	sum := r.GetA() + r.GetB()
	return &pb.SumResponse{
		Sum: sum,
	}, nil
}
```

##### Wireup
Add [helper method](https://github.com/utrack/clay/blob/master/doc/example/main.go#L45-L47) to the implementation, so it would implement the `"github.com/utrack/clay/transport".Service`:
```
// GetDescription is a simple alias to the ServiceDesc constructor.
// It makes it possible to register the service implementation @ the server.
func (s *SumImpl) GetDescription() transport.ServiceDesc {
	return pb.NewSummatorServiceDesc(s)
}
```

Now, you can [run the server](https://github.com/utrack/clay/blob/master/doc/example/main.go#L58-L71). 
HTTP and gRPC traffic will be served at port `12345` with Swagger definition @ `/swagger.json`.
