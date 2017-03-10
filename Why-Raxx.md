Tokumei is for building applications on top of Raxx.

Why Raxx? In summary semantics, history, simplicity and purity (in that order).

## Semantics

HTTP is a request/response protocol.
It is also a stateless protocol, all the information required to generate a response is contained within the request. 

```
client -> [request -> server -> response] -> client
```

From this explanation of the protocol the job or a server is to transform a request into a response.

```
response = server(request)
```

*This picture deliberately avoids such topics as websockets, we will deal with that later.*

Raxx aims to match these semantics as closely as possible.
In Raxx a server is the combination of a module defining behaviour and configuration.
Given a server module `MyApp` a response is generated as follows.

```elixir
response = MyApp.handle_request(request, config)
```

## History

Many other webserver interfaces have the same semantics as Raxx, notably Ruby's Rack interface.
These interface layers have been incredibly effecting at marrying applications to a range of servers.
They are also well understood by a large number of developers.

While the increasing pre-eminence of more sophisticated client server communication has highlighted areas where these interfaces are not suitable, it has not diminished their effectiveness in areas they are suitable.

## Simplicity

For every case in which the simple interface is sufficient, there is an advantage to using it.
This advantage is a reduced complexity overhead compared to any more general purpose interface.

The simplicity of the request response model is so useful that HTTP/2 design goals included "Maintain high-level compatibility with HTTP 1.1".
This included the semantics that a single request is used to generate a single response.
The main change is that these requests and responses are delivered far more efficiently.

## Purity

Functional purity can an academic consideration, certainly it is more important that software is useful that meeting arbitrary moral standards.

However, the stateless nature of HTTP means that the pure transformation of request to responses is a good model.
The reasonability of pure functions keeps the interface simple. For example testing Raxx servers is often incredibly simple.

```
test "The home page returns ok" do
  request = %{path: [], method: :GET}
  response = MyApp.handle_request(request, [])
  assert %{status: 200, body: "Hello, world!"} = response
end
```




- large responses can now be generated in memory and optimisations for sending them can be arranged at a lower level
- streaming is such a different concept it might make sense for a separate interface to exist for developing such endpoints.