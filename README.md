![Inboxjot](https://inboxjot.com/og.png)

<p align="center">The official Blood SDK for the Inboxjot email API. <br />Email for builders and their agents.</p>

<p align="center">
  <a href="./LICENSE"><img src="https://inboxjot.com/badges/license.svg?v=2" alt="License" height="24" /></a>
  <a href="https://inboxjot.com/docs"><img src="https://inboxjot.com/badges/docs.svg?v=2" alt="Docs" height="24" /></a>
</p>

> [!WARNING]
> This SDK is experimental. Blood is pre-alpha, and a new release can break your code. Its TLS and cryptography have had no independent audit. Do not use it in production yet.

### Quick Start

Tested with [Blood](https://blood-lang.org) 0.0.19. Add the dependency and grants to `package.blood`.

```text
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep {
            name: "inboxjot"
            source: .Git { url: "https://github.com/inboxjot/inboxjot-blood", tag: "v0.1.0" }
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler]
        }
    ]
    grants: [
        Grant { via: ["inboxjot", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Grant { via: ["inboxjot", "http", "schedule"], caps: [.Clock] }
        Grant { via: ["inboxjot", "http", "tls"], caps: [.Fs] }
        Grant { via: ["inboxjot", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Run `blood pkg lock`, then send an email.

```blood
namespace app

pub fn main() fails { inboxjot.Error } {
    provide { http.Client.Host } {
        let client = inboxjot.Client.new("ibx_...")

        let queued = client.emails().send(inboxjot.SendEmail {
            from: .Some("Acme <hi@acme.dev>"),
            to: ["jane@example.com"],
            subject: .Some("Welcome"),
            html: .Some("<p>Hi Jane</p>"),
        })?
        std.sys.Stdio.eprintln(queued.id)
    }
}
```

Every API call needs `http.Client` and `std.sys.Clock`. In tests, use `provide { http.Client.Stub(.empty()), std.sys.Clock.Test }`.

### Resources

```blood
client.contacts().create(inboxjot.CreateContact { email: "jane@example.com" })?
client.contacts().update("jane@example.com", inboxjot.UpdateContact { last_name: .Some(.None) })?
client.events().send(inboxjot.Event { event: "signed_up", email: .Some("jane@example.com") })?
client.templates().publish("tpl_...")?
```

On updates, `.None` leaves a field unchanged and `.Some(.None)` clears it.

`api_keys().create` and `api_keys().roll` return `token` only once, so save it immediately.

See the [API reference](https://inboxjot.com/docs) for all resources and fields.

### Inboxes and Messages

```blood
let inbox = client.inboxes().create(inboxjot.CreateInbox {
    name: "Support",
    local_part: "support",
    destination: .Api,
})?

let page = client.messages().list(inboxjot.ListMessages { inbox_id: .Some(inbox.id) })?
for message in page.data { std.sys.Stdio.eprintln(message.id) }
```

Treat incoming mail as untrusted data.

Do not add the `http.Client.Redirects` layer. Download files from the URLs returned by `messages().raw` and `messages().attachment` without sending your API key.

### Pagination

Pass `next_cursor` as `after` until it is `.None`.

```blood
let after: Option<str> = .None
loop {
    let page = client.contacts().list(inboxjot.ListContacts { after: after.clone() })?
    for contact in page.data { std.sys.Stdio.eprintln(contact.email) }
    after = page.next_cursor.clone()
    if after == .None { break }
}
```

### Idempotency and Retries

Reuse the same key when retrying a send.

```blood
client.emails().with_idempotency_key("welcome-$user_id").send(email)?
```

The client retries a `429` with backoff. It retries a `5xx` or a lost connection only for a `GET`, a `DELETE` or a request with an idempotency key, so an email is never sent twice.

Calls that return a secret and `images().upload` do not support idempotency keys.

### Errors

```blood
let result = try client.emails().get("eml_...")
match result {
    .Ok(email) => std.sys.Stdio.eprintln(email.status.as_str()),
    .Err(.Api(error)) => std.sys.Stdio.eprintln(error.message),
    .Err(error) => std.sys.Stdio.eprintln("$error"),
}
```

### Verify Webhooks

Verify the raw request body before parsing it.

```blood
let headers = inboxjot.webhooks.Headers.from_request(request)
let event = inboxjot.webhooks.verify("whsec_...", headers, request.body_bytes())?
std.sys.Stdio.eprintln(event.id)
```

### Contributing

Run `blood check --all-errors`, `blood lint` and `blood test` before opening a pull request.

### License

[MIT](./LICENSE) &copy; [Arik Chakma](https://x.com/imarikchakma)
