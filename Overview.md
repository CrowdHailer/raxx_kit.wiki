*Maybe this belongs as module docs to `Tokumei`?

## Principle of Tokumei.

Tokumei is a tiny but MIGHTY web-framework.

It achieves this by providing conveniences to help develop the web interface of your application, and nothing more.
Tokumei has no opinions how you build you application, there are no models only a single domain model.
That domain model may be a lib folder, a separate application under an umbrella or a hex package.
- Watercooler lib example, Fifteen umbrella example

I call this principle of Tokumei the XVC, Mind your own business View Controller, architecture.

Tokuemi builds on top of well defined components.
It helps to have an understanding of these components,

Tokumei - convenience
Raxx - convention
Ace/Cowboy/Elli - capability
Mix - not in anyway an unusual mix project there fore use any deploy method. Distillery for server. nerves for Rasberry pi. Guides in the works would love some help

Tokumei makes building raxx applications incredibly convenient, without obscuring the nature of Raxx.
Raxx is an interface that allows developers to build applications with HTTP(s) interfaces.
A Raxx application is any application that uses the Raxx interface.
A Raxx server is able to host a Raxx application, making it available to any web client.

cloud native. using gatweway we can migrate to being on the cloud. deploy to range of vagrant boxes, kuberneties, DO.
Guides on the way

## Getting Started with Tokumei

```elixir
defmodule MyApp.Router do
  use Tokumei
  import Raxx.Response

  @route_name :greeting
  route ["greeting", name] do
    :GET ->
      ok("Hello, #{name}!")
  end

  error %NotFoundError{} do
    not_found("Oops!")
  end
end

Raxx.Request.get("/greeting/fabian") |> MyApp.Router.handle_request(:config)
# %Raxx.Response{body: "Hello, fabian!", headers: [{"content-length", "12"}], status: 200}

Raxx.Request.get("/random") |> MyApp.Router.handle_request(:config)
# %Raxx.Response{body: "Oops!", headers: [{"content-length", "5"}], status: 404}

Ace.HTTP.start_link({MyApp.Router, :config}, port: 8080)
```

- We want to build a Raxx application and we are going to use Tokumei to help us.
  using Tokumei sets up a stack of middleware and imports a selection of helper modules.
  These can be included on an individual basis if you need to customize your stack
- Give our route a name.
  This helps us generate urls later on `path_to(:greeting, ["Phil"]) # =>  "/greeting/phil"`.
- Define the path our route will match on.
  This expression must match a list of segments that will be generated from the request path.
  This route will be called for requests to `/greeting/Sue` but not `/greeting`.
- Define an action that will be invoked when the route is matched to a GET request.
- Do work for the client here, as much or as little as needed then return a response.
  `ok/1/2` is a helper imported directly from Raxx.Response.
  This is convenient enough that Tokumei does not need to add any extra layer.
- Invoke the Router action by calling `handle_request/2` with a request and config.
- Start a server with the application mounted, it should now be available on port 8080.
  Ace.HTTP is only one of several servers that can mount Raxx applications.
- Tokumei also sets up the necessary considerations so your app can be started as an OTP application.

undecided but if we are trying to get a thorough overview have request to match on accept and config with a language field

## MWare

Everything in Raxx is build from middleware.
The `route/2/3/4` macro is part of the `Tokumei.Router` module.
The default stack of middleware set up using tokumei is the following.

- Tokumei.NotFound
- Tokumei.Router
- Tokumei.ErrorHandler
- Tokumei.ContentLength
- Tokumei.MethodOverride
- Tokumei.Static
- Tokumei.Head
- Tokumei.CommonLogger

See article for writing you own middleware

### Responses

```elixir
# An action must return a response with status, body and headers.
route "/" do
  get(_) ->
    %{status: 200, body: "Home page", headers: [{"content-type", "text/plain"}]}
end

route "/users" do
  get(%{body: data}) ->

    # Helpers available for all response statuses.*(1)
    case MyApp.create_user(data) do
      {:ok, user} ->
        ok created("New user #{user}")
      {:error, :already_exists} ->
        # failure macro so we know to return an error that can get handled later
        failure conflict("sorry")
      {:error, :bad_params} ->
        bad_request("sorry")
      {:error, :database_fail} ->
        bad_gateway("sorry")
      {:error, _unknown} ->
        internal_server_error("Well that's weird")
    end
end
```

*1 - Response helpers are imported from [Raxx.Response](https://hexdocs.pm/raxx/Raxx.Response.html).*

### Streaming

```elixir
route "/updates" do
  get(_) ->

    # Return a streaming upgrade to change a server state to streaming.
    SSE.stream()
end

# Define behaviour for a server that has transitioned to streaming.
SSE.streaming do

  # match on messages received by server.
  {:update, update} ->
    {:send, update}
end
```

### Templates

```elixir
# relative path to template ./templates/home_page.html.eex
# relative path to template ./templates/user_page.html.eex

# Provide a relative path to templates directory.
config :templates, "./templates"

route "/" do
  get(_) ->

    # View functions are compiled for each template.
    ok(home_page())
end

route "/users/:id", {id} do
  get(_) ->
    user = UsersRepo.fetch_by_id(id)

    # Variable are passed accessed in template as, `@user`.
    ok(user_page(%{user: user}))
end
```

*- Templates must have an eex extension*

*- Content type is derived from first pary of template extension.*


### Request

```elixir
route "/" do
  get(request) ->
    IO.inspect(request.scheme)  # "http"
    IO.inspect(request.host)    # "www.exxample.com"
    IO.inspect(request.port)    # 8080
    IO.inspect(request.method)  # :GET
    IO.inspect(request.mount)   # []
    IO.inspect(request.path)    # []
    IO.inspect(request.query)   # %{"page" => "5"}
    IO.inspect(request.headers) # [{"accept", "text/html"}]
    IO.inspect(request.body)    # "Lorem ..."
end
```

### Model

**Tokumei is a XVC framework.**

Routing is provided for controllers, and templating for views.
Applications bring their own model.