# Serum Themes

A **Serum theme** is a set of predefined templates and assets which are used while Serum is building a project.

## How Themes Work

(Work in progress)

## Using Serum Themes

To use a Serum theme, you first need to add the theme package to your dependencies list.

```elixir
# mix.exs
defp deps do
  [
    {:serum, "~> 1.0"},
    # ...

    # If the theme is available on Hex.pm:
    {:serum_theme_sample, "~> 1.0"}

    # If the theme is available on somewhere else:
    {:serum_theme_sample, git: "https://github.com/..."}
  ]
end
```

Fetch and build the theme package using `mix`.

```shell
$ mix do deps.get, deps.compile
```

To configure your Serum project to use a theme, you need to put a `:theme` key in your `serum.exs`.

```elixir
# serum.exs:
%{
  theme: Serum.Themes.Sample,
  # ...
}
```

Read the documentation provided by the theme author, to see the list of files the theme consists of. Files provided by the theme are always overridden by corresponding files in your project directory. So it is safe to remove files from your project if the theme has ones.

Finally, try building your project to see if the theme is applied correctly.

```shell
$ mix serum.server
# Or,
$ MIX_ENV=prod mix serum.build
```