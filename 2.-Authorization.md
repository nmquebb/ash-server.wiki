To authorize requests Ash uses [Bodyguard by Rockwell Schrock](https://github.com/schrockwell/bodyguard) with a twist. Checkout the docs to learn how to authorize your resources.

## `UsePolicy`
Instead of calling `Bodyguard.permit/4` directly the use `UsePolicy` macro allows each context to call `permit/3` on itself. It's really only a convenience so the module doesn't need to be passed in each time you want to test authorization.

```
Example from UserResolver:

def update(%{id: id, user: user_params}, %{context: %{current_user: current_user}}) do
  try do
    user = Accounts.get_user!(id)

    with :ok <- Accounts.permit(:update_user, current_user, user) do
        Accounts.update_user(user, user_params)
    end
  rescue
    error -> {:error, Exception.message(error)}
  end
end
```