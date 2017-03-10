To start, we have an application with two routes "/foo" and "/bar", otherwise return 404.
This is easy to implement with [Raxx](https://github.com/crowdhailer/raxx).

```elixir
defmodule MyApp do
  import Raxx.Response, only: [ok: 2, not_found: 2]

  def handle_request(%{path: ["foo"]}, _) do: ok("Hello, Foo!")
  def handle_request(%{path: ["bar"]}, _) do: ok("Hello, Bar!")
  def handle_request(_request, _) do: not_found("Nothing here")
end
```

The new requirement is to add logging for every request and response.
To separate logging from the application code we write a new `handle_request/2` which takes care of logging and calls in to a renamed action function, possibly called `do_handle_request/2`.

```elixir
defmodule MyApp do
  import Raxx.Response, only: [ok: 2, not_found: 2]
  require Logger

  def do_handle_request(%{path: ["foo"]}, _) do: ok("Hello, Foo!")
  def do_handle_request(%{path: ["bar"]}, _) do: ok("Hello, Bar!")
  def do_handle_request(_request, _) do: not_found("Nothing here")

  def handle_request(request = %{path: path}, config) do
    Logger.info(Enum.join(path, "/")
    response = do_handle_request(request, config)
    Logger.info(response.status)
    response
  end
end
```

However more cross-cutting requirements are expected and if not careful these will result in a function named `do_do_handle_request_after_logging_after_authentication/2`.
To save having to come up with lots of names we can use a trick based on [`defoverridable/1`](https://hexdocs.pm/elixir/Kernel.html#defoverridable/1).

```elixir
defmodule MyApp do
  import Raxx.Response, only: [ok: 2, not_found: 2]
  require Logger

  # handlers completely unchanged from original example 
  def handle_request(%{path: ["foo"]}, _) do: ok("Hello, Foo!")
  def handle_request(%{path: ["bar"]}, _) do: ok("Hello, Bar!")
  def handle_request(_request, _) do: not_found("Nothing here")

  defoverridable [handle_request: 2]

  def handle_request(request = %{path: path}, config) do
    Logger.info(Enum.join(path, "/")
    response = super(request, config)
    Logger.info(response.status)
    response
  end
end
```

The next goal is to extract this functionality from our app module.
It is not related to our business logic and would be useful if it was reusable.
We could then return to our original example with an explicit declaration of the Logger 
 
```elixir
defmodule MyApp do
  use MyApp.Logger
  import Raxx.Response, only: [ok: 2, not_found: 2]

  def handle_request(%{path: ["foo"]}, _) do: ok("Hello, Foo!")
  def handle_request(%{path: ["bar"]}, _) do: ok("Hello, Bar!")
  def handle_request(_request, _) do: not_found("Nothing here")
end
```

To implement our Logger we need to turn to elixir macros.
A macro is just code that writes code and we want our logger module to write extra code to any module it is used in.

```elixir
defmodule MyApp.Logger do

  # Define a macro that will be called when this module is used.
  defmacro __using__(_opts) do
    quote do

      # The module will require the logger later
      require Logger

      # We can't override functions that do not exist, we need to add list line so the module can do more work after the user code.
      @before_compile unquote(__MODULE__)
    end
  end

  # Define a macro that will be called after all module definitions
  defmacro __before_compile__(_env) do
    quote do

      # Define all the code that we want to add to our module
      defoverridable [handle_request: 2]

      def handle_request(request = %{path: path}, config) do
        Logger.info(Enum.join(path, "/")
        response = super(request, config)
        Logger.info(response.status)
        response
      end
    end
  end
end
```

Calls to defoverridable can be made multiple times, in essence stacking middleware.
All the middleware included as part of Tokumei is implemented this way.
The last middleware to be used is the last one that overrides the previous implementation.
It is therefore the **first** to get called with the request.

```elixir
defmodule Tokumei do
  defmacro __using__(_opts) do
    quote do
      # some other helpful modules ...

      # middleware stack
      use Tokumei.Routing
      use Tokumei.Exceptions
      use Tokumei.ContentLength
      use Tokumei.CommonLogger
      use Tokumei.MethodOverride
      use Tokumei.Static
    end
  end
end
```