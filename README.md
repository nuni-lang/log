# nuni/log

Says what happens in a program, as lines for people or as JSON for programs, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/log
```

```nuni
module Main exposing (main)

import Env
import Log exposing (Logger, field)
import Task exposing (Task)


type alias Order =
    { id : Int, items : List String }


log : Logger
log =
    (if Env.get "LOG" == Just "json" then Log.json else Log.text)
        |> Log.with [ field "service" "shop" ]


pay : Logger -> Order -> Task x ()
pay requestLog order =
    do
        requestLog |> Log.info "order paid" [ field "order" order.id, field "items" order.items ]
        requestLog |> Log.warning "stock is low" [ field "item" "tea", field "left" 2 ]


main : Task String ()
main =
    pay (log |> Log.with [ field "request" "7f3a" ]) { id = 17, items = [ "tea", "cup" ] }
```

It writes this, or with `LOG=json` what is below:

```
2026-12-29T18:46:38.364309Z info    order paid service="shop" request="7f3a" order=17 items=["tea","cup"]
2026-12-29T18:46:38.364313Z warning stock is low service="shop" request="7f3a" item="tea" left=2
```

```
{"time":"2026-12-29T18:46:38.371922Z","level":"info","message":"order paid","service":"shop","request":"7f3a","order":17,"items":["tea","cup"]}
```

A field can be anything that can be written as JSON. `Log.from Log.debugLevel` also writes what is only of use to find a mistake.

Lines go to standard error; to keep them is the work of what starts the program, such as systemd or Docker. What a visitor sends cannot end a line, begin
another one or tell the terminal what to do: such characters are written as `\n` or `\u001b`.

All of it: `nuni doc Log`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
