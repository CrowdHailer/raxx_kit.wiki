[Tokumei](https://hexdocs.pm/tokumei/readme.html) is for building applications on top of [Raxx](https://github.com/crowdhailer/raxx).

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

```elixir
test "The home page returns ok" do
  request = %{path: [], method: :GET}
  response = MyApp.handle_request(request, [])
  assert %{status: 200, body: "Hello, world!"} = response
end
```

## Drawbacks

Where are the drawbacks?
This simple answer is, anywhere the model of the world is inaccurate.

In web applications our model normally breaks down for one of two reasons
1. The request/response is too large to be considered a single unit for transformation.
  i.e. A HD video as response or an upload of all your holiday photos as a request.
2. A single request does not lead to a single response.
  i.e. websockets and server sent events

So how do we deal with the above shortcomings.

First, it is worth checking if either of these is an issue at all for your application.
- A restful JSON API has no concept of streaming an messages are not likely to be that large.
- As server capability increases, larger responses can be handled in memory and optimisations for sending them can be arranged at a lower level

Second, use the right tool for the right job. 
- Do you really want massive uploads going through you application? [S3 allows for direct uploads](http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingHTTPPOST.html)
- Do you really want to serve huge images from your application? Use a CDN
- Streaming is such a different concept it might make sense to develop with a [separate interface](https://github.com/elixir-lang/plug).