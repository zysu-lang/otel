# Guide to otel

Each example is a function or a module of a program with these imports:

```elixir
from std.io import { Log }
from std.os import { Mailbox, Process, Processes, Task }
from std.net.tls import { Tls }
from std.codec import { Encode }
from std.net.http import { Http, HttpClient, HttpExchange }
from otel import { Asked, Fallen, Masked, Otel, Sample, Span, SpanLog, TraceContext, Tracer }
```

- [Open and close](#open-and-close)
- [Spans](#spans)
- [Which traces are recorded](#which-traces-are-recorded)
- [Other programs](#other-programs)
- [Settings](#settings)
- [What is lost](#what-is-lost)
- [Log lines](#log-lines)
- [What a field shows](#what-a-field-shows)
- [Whole requests](#whole-requests)
- [Environment variables](#environment-variables)
- [Tests](#tests)

## Open and close

```elixir
pub fn run(work: (Tracer) -> :ok) :: :ok do
  case Otel.open(%Otel.Settings{service: "shop", records: Sample.all()}) do
    {:ok, otel} ->
      work(otel.tracer)
      let report = Otel.close(otel, 1000)

      print("sent: #{report.sent}, lost: #{report.lost}")

    {:error, why} -> print(why)
  end
end
```

`Otel.open` does not wait for the collector. Its error is only about the settings, as a `url:`
that is no address. Open it once, at the start, and give `otel.tracer` to what measures.

| | |
|---|---|
| `Otel.close(otel, ms)` | sends what waits, for at most `ms`, stops, and gives the report. Call it at the end of the program |
| `Otel.flush(otel, ms)` | waits until what ended by now was sent or lost, for at most `ms` |
| `Otel.report(otel)` | the counts at this moment: see [What is lost](#what-is-lost) |

## Spans

A span is one piece of work. It is a plain value: give it to a function as an argument, or to
another process in a closure or a message.

```elixir
pub fn ordered(tracer: Tracer, id: Int) :: Int do
  let span = Span.begin(tracer, "order", kind: :server)
  let price = Task.async(fn -> priced(span, id) end)
  let cents = Task.await(price, 1000)

  Span.finish(span)
  cents
end

pub fn priced(span: Span, id: Int) :: Int do
  let mine = Span.child(span, "price")
  let cents = id * 100

  Span.finish(Span.set(mine, "order.cents", cents))
  cents
end
```

| | |
|---|---|
| `Span.begin(tracer, name)` | the first span of a request. Options: `kind:`, `parent:` and `attributes:` |
| `Span.child(span, name)` | a part of the work of `span`. Option: `kind:` |
| `Span.set(span, name, value)` | gives the span with one more attribute: a `String`, `Int`, `Float` or `Bool` |
| `Span.named(span, name)` | gives the span with another name, as a route that is known only later |
| `Span.finish(span)` | ends it. With `outcome: {:failed, "timeout"}` it is an error |
| `Span.recorded?(span)` | whether anything is recorded. Ask it before work that only fills an attribute |
| `Span.lent(span)` | a copy that can have children and cannot be finished |
| `Span.none()` | a span that measures nothing, for a function that needs one |

- `kind:` is `:internal`, `:server`, `:client`, `:producer` or `:consumer`.
- Every function accepts a span that is not recorded, and does nothing with it.
- Use the attribute names of the
  [semantic conventions](https://opentelemetry.io/docs/specs/semconv/), which many tools know.
- The text of `{:failed, ...}` must not have personal data.

### When the work breaks

A span whose process ends before `Span.finish` is still sent, as an error that says
`its process ended before it`. It keeps the `attributes:` of `Span.begin`, and loses those of
`Span.set`. The same happens to a span that nobody finishes.

`Span.measure` puts a span around a function. If the function breaks, the span has the name of
the reason, and the failure goes on:

```elixir
pub fn charged(span: Span, cents: Int) :: Int do
  Span.measure(span, "charge the card", fn _ -> cents / 2 end)
end
```

It costs more than `child` and `finish`, so do not use it on each turn of a loop.

`Fallen.told` runs the work of a process, and reports a failure as the event `process.broke` of
`Log`, with the name of the reason and the place in the code:

```elixir
pub fn sending(round: () -> :ok) :: :ok do
  let _ = Task.async(fn -> Fallen.told("send the mails", fn -> round() end) end)

  :ok
end
```

The words given to `raise` are left out, because they may have personal data. Processes that the
work starts need a `Fallen.told` of their own.

## Which traces are recorded

`records:` is required, so that nobody records everything by accident.

| `records:` | |
|---|---|
| `Sample.all()`, `Sample.none()` | every trace, or none |
| `Sample.share(10)` | ten in a hundred. `Sample.share(1, of: 1000)` is one in a thousand |
| `Sample.ratio(0.1)` | the same as a number from 0.0 to 1.0 |
| `Sample.as_parent(Sample.share(10))` | what the caller chose, and ten in a hundred of the traces that begin here |

The choice depends only on the trace id, so programs with the same share record the same traces.

A function of yours works too. It gets a `Tracer.Asked`, with `name`, `kind`, `parent` and
`chance`, a number that is the same in every program of the trace:

```elixir
pub fn without_health() :: Sample.Records do
  let others = Sample.share(10)

  fn asked -> asked.name != "GET /healthz" and others(asked) end
end
```

## Other programs

The header `traceparent` of [W3C Trace Context](https://www.w3.org/TR/trace-context/) carries a
trace from one program to another.

To ask another program, use `Asked.request`. It is `Http.request` with a span around it, and it
sends the header:

```elixir
pub fn stock(inout client: HttpClient, span: Span, id: Int) :: Int do
  case Asked.request(&client, span, "GET", "https://stock.example.com/items/#{id}", route: "/items/:id") do
    {:ok, answer} -> answer.status
    {:error, _} -> 0
  end
end
```

The span has the method, the host, the status and your `route:`. It never has the path, the
query, a header or the body. `headers:` and `body:` are options too. For another client,
`Span.headers(span)` gives the headers to send.

To answer, read the header and give it to the first span:

```elixir
pub fn answering(tracer: Tracer, ex: HttpExchange) :: HttpExchange do
  let parent = TraceContext.from_headers(Http.fields(ex))
  let span = Span.begin(tracer, "GET /items/:id", kind: :server, parent: parent)
  let done = Http.respond_text(ex, 200, [], "3")

  Span.finish(span)
  done
end
```

**Anyone can write that header**, and with `Sample.as_parent` the sender also chooses what you
record. Read it only from programs that you trust. It is nil when it is missing, repeated or
malformed.

Work that a request leaves for later is a trace of its own, with a link to the request. Keep the
text of the context with the task:

```elixir
pub fn kept(span: Span) :: String, do: TraceContext.show(span.context)

pub fn later(tracer: Tracer, kept: String) :: :ok do
  let begun = Span.begin(tracer, "send the mail", kind: :consumer)

  Span.finish(Span.linked(begun, TraceContext.parse(kept)))
end
```

`TraceContext.trace_id(context)` and `TraceContext.span_id(context)` give the ids as text.

## Settings

The fields of `Otel.Settings`. Only `service:` and `records:` are required.

| Field | Default | |
|---|---|---|
| `service` | | the name of the program in the traces |
| `records` | | [which traces are recorded](#which-traces-are-recorded) |
| `url` | `http://localhost:4318/v1/traces` | the whole address of the collector |
| `headers` | none | sent with each batch, as the key of a service |
| `headers_from` | nil | a function asked before each batch, instead of `headers`, for a key that changes |
| `tls` | nil | who the collector must be. nil trusts the authorities of the system |
| `resource` | none | attributes of every span, as `[{"service.version", "1.4"}]` |
| `compress` | `false` | sends with gzip |
| `batch`, `delay_ms` | 512, 5000 | a batch goes with so many spans, or so long after its first one |
| `send_ms` | 10000 | the limit for one batch, with all of its tries |
| `queue`, `queue_bytes` | 2048, 16 MiB | how much may wait |
| `attributes`, `value_bytes` | 128, 4096 | the limits of one span, and of one text, which is cut at the end of a letter |
| `logs` | `:none` | where [log lines](#log-lines) go: `:sent`, `:printed` or `:both` |
| `logs_url` | `url` with `/v1/logs` | the address for log lines |
| `logs_headers`, `logs_tls` | none | for `logs_url`, when it is on another host |
| `least` | `:info` | the lowest level of a line that is kept |
| `line_bytes` | 65536 | the limit of one line |
| `key`, `unmarked` | `""`, `:shown` | [what a field shows](#what-a-field-shows) |
| `whole` | nil | [whole requests](#whole-requests) |

On the same host, log lines use the `headers` and the `tls` of the traces. For another host they
need their own, so that a key never goes where it was not meant to go.

A collector with a certificate of its own, and a token that changes:

```elixir
pub fn private(pem: Binary, token: () -> String) :: Result(Otel.Settings, Tls.Error) do
  with {:ok, bare} <- Tls.client(), {:ok, tls} <- Tls.with_roots(bare, pem) do
    let settings = %Otel.Settings{
      service: "shop",
      records: Sample.share(10),
      url: "https://collector.example.com:4318/v1/traces",
      tls: tls,
      headers_from: fn -> {:ok, [{"authorization", "Bearer #{token()}"}]} end
    }

    {:ok, settings}
  end
end
```

Nothing is sent to a collector that does not prove who it is. When `headers_from` gives an
error, that batch is lost.

In a small container set the sizes. Spans, lines that are sent and lines that are printed have a
queue each, `whole.bytes` is added to them, and a batch on its way has a copy of its own.

## What is lost

The program never waits for the collector. A span is lost when the queue is full, or when its
batch is refused or not sent within `send_ms`. A batch is sent again only after a failed
connection or the status 408, 429, 502, 503 or 504.

Every span that ended is in one of the counts of `Otel.report(otel)`:

| | |
|---|---|
| `sent` | the collector took it |
| `waiting` | it waits, or is on its way |
| `full` | there was no room in the queue |
| `refused` | the collector did not take it |
| `lost` | `full` and `refused` together |
| `failure` | why the last batch was not sent, or `""` |

Spans of a request that is kept [whole](#whole-requests) are counted when the request ends.

The log says once that spans are being lost, and why, and once that they are sent again. There is
no queue on disk: what waits when the program is killed is lost.

## Log lines

`SpanLog` writes a line with the trace of a span:

```elixir
pub fn counted(span: Span, stock: Int) :: :ok do
  SpanLog.info(span, "the stock was read", attributes: [{"stock.count", {:int, stock}}])
end
```

`debug`, `info`, `warning` and `error` are the levels. `SpanLog.line(span, level, text)` also
takes `event:`, a fixed name to search for.

| `logs:` | A line goes |
|---|---|
| `:none` | to `Log`, as text, after `trace_id=... span_id=...`. Its attributes are not shown |
| `:sent` | to the collector |
| `:printed` | to standard error, as one line of JSON |
| `:both` | to the two, each with a queue of its own, so that a slow collector delays nothing that is printed |

`Otel.logs_report(otel)` counts the lines that are sent, and `Otel.printed_report(otel)` the ones
that are printed. Each is nil when there are none.

### `Log` of the standard library

```elixir
pub fn with_log(otel: Otel) :: :ok, do: Log.configure(records: Otel.records(otel))
```

Every event of `Log`, from the program and its libraries, then goes where `logs:` says, with its
name and its fields. Without `logs:` it goes to standard error at once, as JSON. A line that is
part of a request has the trace of that request.

```elixir
@event("stock.no_answer", message: "the stock did not answer")
pub struct StockSilent do
  item: Int
  waited_ms: Int
  derive Encode
end

pub fn handled(span: Span) :: :ok do
  Span.within(span, fn -> Log.warning(%StockSilent{item: 7, waited_ms: 1000}) end)
end
```

`Span.within` needs `logs:` or `whole:`. It covers the function and every process that is started
in it. [Neko](https://github.com/zysu-lang/neko) does it for each request.

- A process that outlives the request should start with `Processes.trace_as(0)`.
- A process that existed before, as a pool, works for many requests. Send it
  `Processes.trace_mark()` with the work, and run the work with `Processes.trace_with`:

```elixir
pub fn worked(mark: Int, work: () -> :ok) :: :ok do
  Processes.trace_with(mark, fn -> work() end)
end
```

## What a field shows

These rules are for the fields of an event and the attributes of `SpanLog`, at any depth. **They
are not for spans, or for what is inside a sentence.**

A `hidden` field is never logged. For the others a mark decides:

```elixir
mod SignedIn do
  pub struct
    @seen(:shown)
    plan: String,
    @seen(:personal)
    city: String,
    @seen(:secret)
    answer: String
  derive Encode
end
```

Without a mark the name of the field decides:

| A name such as | Shows |
|---|---|
| `token`, `password`, `secret`, `key`, `code`, `session`, `cookie` | `#hidden` |
| `name`, `email`, `phone`, `ip`, `birthday` | a word such as `~5f0c1d2a77b0e9c4` |
| any other | the value. With `unmarked: :hidden` a text becomes `#text` |

The word is the same for the same person while `key:` is the same. Give a `key:` that is secret
and does not change: without one the words change each time the program starts. `Masked.text(key,
value)` makes such a word for a value of yours.

Numbers, atoms, dates, UUIDs and decimals are not texts, so `unmarked: :hidden` leaves them. The
keys of a map are never shown.

## Whole requests

`Span.mark` puts a value on every span and every line of a request, even those that ended before:

```elixir
pub fn known(span: Span, key: String, user: Int, session: String) :: :ok do
  Span.mark(span, "user.id", user)
  Span.mark(span, "session.id", Masked.text(key, session))
end
```

Never mark a token or a cookie as it is. `Span.mark` needs `logs:` or `whole:`, because the
request is then kept in memory until its first span ends.

`whole:` also sends every request that fails or is slow, whatever `records:` says:

```elixir
pub fn careful() :: Otel.Settings do
  %Otel.Settings{service: "shop", records: Sample.share(1), whole: %Otel.Whole{failed: true, slow_ms: 1000}}
end
```

| Field of `Otel.Whole` | Default | |
|---|---|---|
| `failed` | `false` | sends every request whose first span is an error |
| `slow_ms` | nil | sends every request that takes that long |
| `spans`, `bytes` | 100000, 64 MiB | how much is kept for requests that are not over |

When there is no room, what `records:` chose goes on without its marks, and the rest is dropped.
`Otel.kept(otel)` gives `{kept now, dropped}`. Other programs are told that a trace is not
recorded before it fails, so their part of it may be missing.

## Environment variables

They count only when the program asks for them:

```elixir
pub fn from_variables(settings: Otel.Settings) :: Result(Otel, String) do
  let {chosen, faults} = Otel.from_env(settings)

  List.each(faults, fn one -> Log.warning(one) end)
  Otel.open(chosen)
end
```

A variable replaces the setting of the program. One with a bad value changes nothing, and is in
`faults`.

| Variable | |
|---|---|
| `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES` | `service` and `resource` |
| `OTEL_SDK_DISABLED` | `true` records nothing |
| `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` | `records` |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `_HEADERS`, `_TIMEOUT`, `_COMPRESSION`, `_PROTOCOL`, `_CERTIFICATE` | for everything. The only protocol is `http/protobuf` |
| `OTEL_EXPORTER_OTLP_TRACES_...` | the same six, for traces |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`, `_HEADERS`, `_CERTIFICATE` | for log lines |
| `OTEL_BSP_SCHEDULE_DELAY`, `OTEL_BSP_MAX_QUEUE_SIZE`, `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` | `delay_ms`, `queue` and `batch` |
| `OTEL_ATTRIBUTE_COUNT_LIMIT`, `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`, and the two with `OTEL_SPAN_` | `attributes` and `value_bytes` |

`_CERTIFICATE` is a PEM file with the authority of the collector. If it cannot be read nothing is
sent, and the spans are counted as lost.

## Tests

`Tracer.telling` gives each span that ends to a mailbox, and needs no collector:

```elixir
pub fn measured() :: String do
  let box: Mailbox(Span.Ended) = Mailbox.open()
  let tracer = Tracer.telling(Mailbox.pid(box), Sample.all())
  let _ = priced(Span.begin(tracer, "test"), 7)

  case Mailbox.take(box, 1000) do
    {:value, ended} -> ended.span.name
    :empty -> "nothing"
  end
end
```

A `Span.Ended` has `span`, `outcome`, and `start` and `stop` in nanoseconds since 1970. With
`lines:` the lines of `SpanLog` go to a mailbox too.

To end a server, `Tracer.drain(tracer, ms)` waits until every span of that tracer has ended, and
then flushes. `Tracer.apart(tracer)` gives a tracer that counts only its own open spans.
