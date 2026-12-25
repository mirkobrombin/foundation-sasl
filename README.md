# sasl

Logs in with SASL, the way that mail, directories and message brokers share, for Foundation programs.

- `WithPassword` and `WithToken` say who wants to log in. `As` names another user to act for.
- `Choose` takes the names that the server offers and picks the safest: `SCRAM-SHA-512`, `SCRAM-SHA-256`, `SCRAM-SHA-1`, `PLAIN`,
  `LOGIN`, `CRAM-MD5`, and `OAUTHBEARER` or `XOAUTH2` for tokens. With a certificate it binds SCRAM to the connection.
- A `Login` goes step by step: `Start` gives the first words, `Answer` the answer to each challenge, and `Finish` checks that the
  server has proven itself, where the way asks for it.
- `Pack` and `Unpack` turn words into base64 and back, as most protocols want them.

Without TLS, passwords and tokens never go out in the clear: `Choose` fails instead.

This package holds no connection. It suits those who write clients for a protocol.

## Use

```
dependency octets ^0.1.2 registry foundation
dependency sasl ^0.1.0 registry foundation
dependency vec ^0.1.2 registry foundation
```

```foundation
import octets
import sasl
import vec

fn main() i32 {
    var offered = vec.New<String>()
    offered.Push("PLAIN")
    offered.Push("LOGIN")
    const line = sasl.Line { IsSecure = true Certificate = octets.New() }
    const anna = sasl.WithPassword("anna", "secret")
    const chosen = sasl.Choose(offered, anna, line) else reason {
        print(reason)
        return 1
    }
    var login = chosen
    const first = login.Start() else {
        return 1
    }
    print(login.Name + " " + sasl.Pack(first))
    0
}
```

The tests hold the examples of RFC 2195 and RFC 4616.

## License

MIT OR Apache-2.0.
