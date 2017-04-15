# Templates and views

There are lots of way to tackle views and templates.
At the moment I am using a custom template solution in one project and only sending JSON in others,
therefore this section of the Project has not received much attention.

I think that using `EEx` directly, when required, provides a very capable and obviously flexible solution.
While experimenting with templating I have discovered there are a bunch of subtleties and this page acts as notes until I have a project which requires me to implement a more featured solution.

## Considerations

- Mime types
- Layout, defaults
- showing relative urls expanded to the scope of the request
- HTML escaping
- Safe content

## Top down

```elixir
route ["users", id], request do
  # ...
  UserView.render(user, request)
end

render is passed request so it can work out the correct response from the mime type

route ["users"], request do
  # ...
  UsersView.render(users, request)
end
```

```elixir
defmodule UserView do
  templates(["./blah.html.eex"], [:users, :request])

  def username({__MODULE__, {%{name: name}, _request}} do
    name
  end
end
```

user.html.eex
```html
<%= user.name %>
<%= username(page.user) %>
```

- Would be clean to just be able to call variables in the template.
This is normally from OO templates which object scope not module scope
- An expose mechanism could let the template know what values are expected `expose :user`
- Play templates in scala have a top line for variable assignment
  ```eex
  @(user, device, request)

  <%= user.name %>
  ```
  ```elixir
  template("./user.html.eex", [:user, :request], mime: )
  template("./user.html.eex", [%{name: first_name}, %{method: method}]
  ```

