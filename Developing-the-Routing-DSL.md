## V1

```elixir
route "greeting/:name" do
  :GET ->
    IO.inspect(request)
    IO.inspect(config)
    Response.ok("Hello, #{name}!")
end
```

- **+** Very concise
- **-** Namespace pollution with implicit variables

## V2

```elixir
route "greeting/:name", {name} do
  get(request, config) ->
    IO.inspect(request)
    IO.inspect(config)
    Response.ok("Hello, #{name}!")
end
```

- **+** All variables explicit
- **-** matches on case clause can be arbitrarily complicated therefore not possible to work out allowed methods for 405 response

## V3

```elixir
route "greeting/:name", {request, config, %{name: name}} do
  :GET ->
    IO.inspect(request)
    IO.inspect(config)
    Response.ok("Hello, #{name}!")
end
```

- **+** Can check all matched methods
- **-** verbose, repeat of name in declaration line

## VX

```elixir
route ["greeting", name], request, config do
  :GET ->
    IO.inspect(request)
    IO.inspect(config)
    Response.ok("Hello, #{name}!")
end
```

- **+** Shorter
- **-** barely DSL

See this [issue](https://github.com/CrowdHailer/Tokumei/issues/1)
see this [commit](https://github.com/CrowdHailer/Tokumei/commit/69f9d06c67515fdf323b625411a13bf54e9b94b5)