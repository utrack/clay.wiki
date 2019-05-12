To serve your own API you need to describe it in [Protobuf](https://developers.google.com/protocol-buffers/docs/overview) format, generate Go code and implement it first.

This example uses sample SummatorService API w/ [YAML-annotated HTTP endpoints](https://github.com/utrack/clay/wiki/HTTP-EP-description).

## Describing your API
Describe your proto messages [(doc)](https://developers.google.com/protocol-buffers/docs/overview) and gRPC service interface [(doc+intro)](https://www.grpc.io/docs/tutorials/basic/go/) using standard Protobuf+gRPC description: [example](https://github.com/utrack/clay/blob/master/doc/example/pb/sum.proto)

## Describe HTTP bindings
Describe your HTTP handlers either by using `google.api.http` proto extension [(example)](https://github.com/utrack/clay/blob/4eaa33d/doc/example/pb/sum.proto#L11) or [standalone YAML file](https://github.com/utrack/clay/blob/4eaa33db4568c0f9fba87cf86af3822f42be561c/doc/example/pb/sum.yaml). See [this page](https://github.com/utrack/clay/wiki/HTTP-EP-description) for more info on pros and cons of each.

## Install the generator
`GO111MODULE=on go install github.com/utrack/clay/v2/cmd/protoc-gen-goclay`

## Generate Go code
Use a standard protoc generation command with goclay plugin enabled:
```
cd doc/example/pb
protoc -I/usr/local/include -I. \
  -I$GOPATH/src \
  -I$GOPATH/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
  --go_out=plugins=grpc:. --goclay_out=grpc_api_configuration=sum.yaml:. ./<YOUR_PROTOFILE>.proto
```
You can omit `grpc_api_configuration` option if you didn't use yaml to describe HTTP bindings.

Also, you can use [prototool](https://github.com/uber/prototool) to generate the code.

## Implement your handlers
Now for the fun part! Implement the [generated interface](https://github.com/utrack/clay/blob/21dde4e/doc/example/pb/sum.pb.go#L200) using your own code: [example](https://github.com/utrack/clay/blob/21dde4e91c5ae2f8ab8a3f9ab34392ac92aec664/doc/example/main.go#L24)

## Wire up and serve the handlers
TODO: describe *ServiceDesc and clay server wireup