# otel

Traces and logs for [zysu](https://github.com/zysu-lang/zysu) programs. It sends them to an
[OpenTelemetry](https://opentelemetry.io) collector, such as Jaeger or Grafana Tempo, by
OTLP: protobuf over HTTP.

It is an experimental, personal project, made for fun and entirely vibecoded: AI models
wrote the code, and one person directed the work.

> **otel is not ready for production.** Its interface changes between versions, and it
> has not had a security audit.

```elixir
from otel import { Otel, Sample, Span }

mod Main do
  pub fn main(args: [String]) :: :ok do
    case Otel.open(%Otel.Settings{service: "shop", records: Sample.all()}) do
      {:ok, otel} ->
        let order = Span.begin(otel.tracer, "order")

        print("#{price(order, 7)}")
        Span.finish(order)
        let report = Otel.close(otel, 1000)

        print("sent: #{report.sent}, lost: #{report.lost}")

      {:error, why} -> print(why)
    end
  end

  fn price(span: Span, id: Int) :: Int do
    let mine = Span.child(span, "price")
    let cents = id * 100

    Span.finish(Span.set(mine, "order.cents", cents))
    cents
  end
end
```

It sends two spans to `http://localhost:4318/v1/traces`, or to the `url:` of the settings.
Without a collector it prints the same price, and `sent` is 0.

## Install

It needs zysu 0.5.5 or newer. In the folder of your project:

    zysu add otel

## What it does

- **Spans are plain values.** Pass a `Span` as an argument or in a message. A function that
  has none measures nothing. `Span.measure` also records why a piece of work broke.
- **The program never waits for the collector.** Spans wait in a queue with a limit and go in
  batches. What does not fit is lost, and `Otel.report` counts it.
- **Traces cross programs**, with the `traceparent` header of
  [W3C Trace Context](https://www.w3.org/TR/trace-context/). `Span.headers` writes it,
  `TraceContext.from_headers` reads it, and `Asked.request` makes an HTTP request with a span.
- **You choose what is recorded**: `Sample.all()`, `Sample.none()`, `Sample.share(10)` for ten
  in a hundred, `Sample.as_parent(...)`, or a function of yours. `whole:` also keeps every
  request that fails or is slow.
- **Log lines go with their request.** See below.
- **The standard variables work**, such as `OTEL_EXPORTER_OTLP_ENDPOINT` and
  `OTEL_SERVICE_NAME`, when the program asks for them with `Otel.from_env`.

## Logs

`logs: :sent` sends log lines to the collector, `:printed` writes them to standard error as
JSON, and `:both` does the two. To send what `Log` of the standard library is told, with the
trace of the request that it is part of:

```elixir
Log.configure(records: Otel.records(otel))
```

A line belongs to a request when it is told inside `Span.within(span, fn -> ... end)`, or in a
process that was started there. `Span.mark(span, "user.id", id)` adds a value to every span and
line of the request.

## Personal data

Anyone who sees the traces sees what you put in them.

- **Nothing in a span is hidden.** Send the route, `/users/:id`, and not the address, and never
  a token.
- **Fields of log events are hidden by their name.** A `token` or a `password` is not shown,
  and an `email` becomes a word that is always the same for the same person. This is a guess
  from the name: mark the fields yourself with `@seen`, and set `unmarked: :hidden` to hide
  every text without a mark.
- **Nothing inside a sentence is hidden.** Put the data in fields, and not in the message.
- **Anyone can write a `traceparent` header.** Read it only from programs that you trust.

## What it is not

- **Complete.** It has no metrics, no events in a span, no Baggage, no gRPC and no OTLP as JSON.
- **Durable.** There is no queue on disk: what waits when the program is killed is lost.
- **An official project of OpenTelemetry**, or a supported product.

[`GUIDE.md`](GUIDE.md) has every setting and function, with examples.
[`examples/shop`](examples/shop) measures an order that asks another service over HTTP.

## License

Apache 2.0, in [LICENSE](LICENSE).
