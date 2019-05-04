# Serum Themes

A **Serum theme** is a set of predefined templates and assets which are used while Serum is building a project.

## How Themes Work

(Work in progress)

## Using Serum Themes

To configure your Serum project to use a theme, you need to put a `:theme` key in your `serum.exs`. The value should be the "application name" of the theme package.

```elixir
# serum.exs:
%{
  theme: :serum_theme_sample,
  # ...
}
```

Read the documentation provided by the theme author, to see the list of files the theme consists of. Files provided by the theme are always overridden by corresponding files in your project directory. So it is safe to remove files from your project if the theme has ones.