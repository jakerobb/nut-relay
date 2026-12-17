# Fix the InfluxDB writer's escaping

The `influxdb` output builds its request URL and line protocol by hand, and three inputs that are valid in
InfluxDB come out broken. Each one makes writes fail, or go to the wrong place, for as long as the config stays the
same.

**A UPS without `ups.serial` never gets written.** [`BuildLine`](../../src/internal/influx/writer.go#L83-L86) always
writes the `serial` tag, from `ups.serial` ([`mapping.go` line 29](../../src/internal/influx/mapping.go#L29)), even
when the UPS doesn't report one (plenty of NUT drivers don't). The line comes out as:

```text
upsd,ups_label=rack,serial= ups_status="OL" 1000000000
```

InfluxDB rejects a tag with an empty value (`missing tag value`), so every write for that UPS fails with a 400.

**A string value ending in a backslash breaks the line.** [`escapeStringField`](../../src/internal/influx/writer.go#L116-L119)
escapes `"` but not `\`, which line protocol requires in string fields. A value such as `C:\` comes out as
`ups_model="C:\"`, which escapes the closing quote.

**The org and bucket aren't URL-encoded.** [`New`](../../src/internal/influx/writer.go#L26-L28) puts them into the
query string with `fmt.Sprintf`. InfluxDB allows spaces and other characters in both names. Against a test server:

```text
org "My Home":  influxdb returned 400 with body 400 Bad Request
org "a&b":      no error, but the server read org="a"
```

The second case writes to (or is refused by) the wrong org without any sign of why.

## Fix

- Leave the `serial` tag out of the line when `ups.serial` is empty, and say so in the README's InfluxDB section (it
  says the tag is "always `ups.serial`").
- Escape `\` before `"` in `escapeStringField`. Tag values need the same: `escapeTag` should escape `\` too.
- Build the URL with `net/url` (`url.Values` for `org`, `bucket` and `precision`).

## Check

New cases in `writer_test.go`: an empty serial gives a line with no `serial=`; a string field ending in `\` gives
`\\"`; and `Write` against an `httptest` server with org `My Home` and `a&b` arrives with those exact values in
`r.URL.Query()`.
