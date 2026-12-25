# blood

A monorepo for projects written in [Blood](https://github.com/anomalyco/blood), a pre-alpha systems language. Each folder in `projects/` is its own package, and they all share one workspace and one compiler version, pinned in `workspace.blood`.

Blood's crypto and TLS are unaudited, so nothing here is meant for production secrets or traffic.

## Projects

- [`pulse`](projects/pulse/SPEC.md): a web framework. The spec is ready, the code isn't written yet
- `pulse-metrics`: a Prometheus plugin for it
- `desk`: a task tracker built with it

`bin/services up` starts a Postgres and a Redis in Docker for this checkout, and `eval "$(bin/services env)"` sets their URLs.

## Add a project

```sh
blood new projects/<name>         # a program
blood new projects/<name> --lib   # a library
```

It joins the workspace by itself.

## Work on it

```sh
blood test projects/<name>                    # one project
blood check && blood lint && blood test       # everything
blood run <name>.main                         # run a program
blood build <name>.main -o build/<name>       # build a binary
```

## Share code between projects

Put it in a library, then add it to the `deps` of the project that needs it:

```blood
deps: [Dep { name: "shared", source: .Path { path: "../shared" }, caps: [] }]
```
