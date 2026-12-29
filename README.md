# Heron landing page

A small web server written in [Heron](https://github.com/sandersonstabo/heron). [src/main.heron](src/main.heron) defines the HTTP routes and the page in a native `html⟦ … ⟧` literal. The compiler embeds both paintings and the source of the example in the executable.

## Run locally

With `heron` on your PATH, run this from the repository root.

```sh
heron dev src/main.heron
```

Open [localhost:8080](http://127.0.0.1:8080/).

## Check the example

The page displays [src/clamp.heron](src/clamp.heron) directly. To verify that the result stays within the bounds whenever `lo ≤ hi`, run

```sh
heron proof src/clamp.heron
```

## Build a standalone server

```sh
heron build src/main.heron heron-landing
./heron-landing 127.0.0.1 8080
```

The host and port are optional. Omit both to use the defaults shown above.
