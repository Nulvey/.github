# Nulvey

Email logs quietly become a shadow database of password-reset links, OTPs, and API keys. Nulvey is a transactional and broadcast email API that discards message bodies from RAM after delivery by default, wraps sensitive values in client-keyed (`#k=`) one-time `<secret>` links, and lets you bring your own database (`BYODB`) or AWS SES account (`BYOSES`) at `$0` per-email markup.

[Website](https://nulvey.nexatools.in) | [Docs](https://nulvey.nexatools.in/docs) | [Security](https://nulvey.nexatools.in/security) | [Pricing](https://nulvey.nexatools.in/pricing) | [OpenAPI 3.1](https://nulvey-api.nexatools.in/openapi.json) | [Agent setup](https://nulvey.nexatools.in/setup.md)

## Why these repositories are public

Security claims mean little if every piece of code stays behind a curtain. These four zero-dependency MIT repositories hold the actual vault cryptography, BYODB stripping firewall, inbound ESMTP ingress daemon, SDK, and MCP server so you can read the source and run the tests yourself.

```text
Your app / worker / agent
  ├── nulvey (SDK) ──────────► Nulvey REST API (private core)
  ├── @nulvey/mcp (stdio) ───►   ├── zero_knowledge default (bodies cleared after send)
  │                              ├── privacy-core vault crypto & BYODB firewall [MIT]
  │                              └── anti-abuse, billing & delivery routing [private]
  │
Inbound MX traffic (port 25)
  └── inbound-smtp [MIT] ────► RAM-only stream → HMAC-SHA256 → /v1/inbound
```

## Open-source repositories

All four repositories are MIT-licensed with zero runtime dependencies.

| Repository | Purpose | Runtime | What you can verify |
| --- | --- | --- | --- |
| [`Nulvey/privacy-core`](https://github.com/Nulvey/privacy-core) | Architecture proof | Node 18+, WebCrypto | `AES-256-GCM` and `PBKDF2-HMAC-SHA256` (`100,000` iterations) `#k=` vault crypto, v2 `vault:<id>` AAD binding, pure WebCrypto decryptor, positive and negative test vectors, offline CLI verifier (`bin/verify-vault.mjs`), BYODB data-minimization firewall, least-privilege IAM templates requiring `sts:ExternalId`, and default-deny `firestore.rules`. |
| [`Nulvey/inbound-smtp`](https://github.com/Nulvey/inbound-smtp) | Architecture proof | Node 20+ | RAM-only streaming ESMTP daemon with strict CRLF smuggling defense, `STARTTLS` pipelining rejection and post-TLS session reset, forged `Authentication-Results` stripping, fail-closed relay checks, global buffer backpressure (`452`), raw MIME `Buffer.fill(0)`, and `HMAC-SHA256` webhook signing. |
| [`Nulvey/sdk`](https://github.com/Nulvey/sdk) | Developer tooling | Node 18+, Workers, Bun, Deno | ESM and CJS TypeScript SDK (`nulvey` on npm) returning `{ data, error, headers }`. Blocks `3xx` redirects, redacts keys and tokens from errors, drops `Authorization` on public vault calls, and ships constant-time multi-`v1` `verifyWebhookSignature()`. |
| [`Nulvey/mcp`](https://github.com/Nulvey/mcp) | AI-agent tooling | Node 18+ (stdio MCP) | Stdio MCP server (`@nulvey/mcp` on npm) for `2025-06-18`, `2025-03-26`, and `2024-11-05`. Exposes 42 annotated tools, 9 resources, and 6 prompts with a bounded `10 MiB` streaming frame reader. Omits `reveal_vault`, API key creation and rotation, and `logs.purge`. |

## Quick start

### Send a one-time `<secret>` email

```ts
import { Nulvey } from 'nulvey';

const nulvey = new Nulvey(process.env.NULVEY_API_KEY);

const { data, error } = await nulvey.emails.send(
  {
    from: 'Acme <auth@mail.yourdomain.com>',
    to: ['alex@example.com'],
    subject: 'Your one-time setup key',
    html: '<p>Reveal once: <secret>tok_live_9821a7f04c9e</secret></p>',
  },
  { idempotencyKey: 'onboarding-user-42' }
);

if (error) {
  console.error(error.statusCode, error.name, error.message);
} else {
  console.log('Sent:', data.id);
}
```

Use an `nv_test_` key (or `execution_guard: { dry_run: true }`) in development and CI to validate requests without sending mail or spending quota.

### Verify a webhook signature

```ts
import { verifyWebhookSignature } from 'nulvey';

const isValid = await verifyWebhookSignature({
  payload: rawBody, // unparsed string, Uint8Array, or Buffer
  header: request.headers.get('nulvey-signature') ?? '',
  secret: process.env.NULVEY_WEBHOOK_SECRET!,
});
```

### Verify a `#k=` vault envelope offline

```bash
git clone https://github.com/Nulvey/privacy-core.git
cd privacy-core
npm test

node bin/verify-vault.mjs \
  --url "https://nulvey.nexatools.in/v/<uuid>#k=<dek>" \
  --file envelope.json
```

`bin/verify-vault.mjs` performs zero network calls. For passphrase-protected envelopes, pass the passphrase through an environment variable with `--passphrase-env <VAR>` so it stays out of process arguments.

### Connect coding agents

Connect Cursor, Claude Code, Codex, or Antigravity to the hosted Streamable HTTP endpoint (`https://nulvey-api.nexatools.in/mcp`) or run `@nulvey/mcp` locally over stdio:

```json
{
  "mcpServers": {
    "nulvey": {
      "command": "npx",
      "args": ["-y", "@nulvey/mcp"],
      "env": {
        "NULVEY_API_KEY": "nv_test_your_key_here"
      }
    }
  }
}
```

Machine-readable references: [`llms.txt`](https://nulvey.nexatools.in/llms.txt), [`llms-full.txt`](https://nulvey.nexatools.in/llms-full.txt), and [`setup.md`](https://nulvey.nexatools.in/setup.md).

## Scope and limitations

Open-sourcing these modules lets anyone inspect our cryptographic design, BYODB allowlist, and ESMTP protocol handling. Read the exact boundaries below so there are no surprises:

- **Design transparency:** These repositories cover the code published here. Verifying which build runs on production servers requires runtime attestation, which Nulvey does not currently offer.
- **Buffer-wipe receipts:** `NULVEY_BUFFER_WIPE_V1` is an application-level `HMAC-SHA256` receipt confirming mutable `Buffer` objects were overwritten with zeros in place. JavaScript strings are immutable in V8 and clear through garbage collection.
- **Hardware enclaves and certifications:** Nulvey runs standard application containers and edge runtimes; it does not claim hardware Nitro/TEE enclave attestation, SOC 2 Type II certification, or HIPAA BAA compliance.
- **Retention exceptions:** Default `zero_knowledge` mode clears outbound HTML, plain text, and attachments after handoff. Five documented cases retain data: (1) opt-in `24h`, `7d`, or `30d` domain retention, (2) encrypted `scheduled_at` payloads held up to 30 days, (3) redacted archives written to your own BYODB database unless opted out (`storeEmailBodiesInByodb: false`), (4) delivery metadata, blind-indexed recipients, and sanitized API logs (`24h` on Free and PAYG, `30d` on recurring paid plans), and (5) statutory `0B`-body compliance fingerprints detailed in the [Privacy policy](https://nulvey.nexatools.in/legal/privacy).
- **Private server components:** Anti-abuse scoring thresholds, billing and quota enforcement, admin governance, compliance operations, and production orchestration stay private to limit abuse and reconnaissance. Regex-heavy HTML sanitization, MIME, and DSN parsers remain held back pending post-launch fuzzing; rendered email previews inside the console run inside a sandboxed `<iframe>` with `referrerPolicy="no-referrer"`.

## Plans

| Plan | Price | Included limits |
| --- | --- | --- |
| Free | `$0` | 1,000 emails/mo (50/day), 1 domain, 3 inboxes, `<secret>` vaults, BYODB |
| PAYG Overflow | `$5+` (`$0.50/1k`) | 10,000 rollover credits per pack, no daily cap, 3 domains, 5 inboxes |
| BYOSES Connect | `$7/mo` | 250,000 own-AWS-SES relays (`$0` markup), 10 domains, 10 inboxes |
| Pro | `$15/mo` | 50,000 emails/mo (`$0.30/1k`), 10 domains, 10 inboxes, templates |
| Scale | `$90/mo` | 300,000 emails/mo (`$0.30/1k`), 50 domains, 50 inboxes, manual invoice |

Compare full quotas and add-ons at [nulvey.nexatools.in/pricing](https://nulvey.nexatools.in/pricing).

## Security reporting and contact

- **Vulnerabilities:** Report issues privately through each repository's **Security** tab, follow [`/.well-known/security.txt`](https://nulvey.nexatools.in/.well-known/security.txt), or email [`security@nulvey.nexatools.in`](mailto:security@nulvey.nexatools.in). Keep undisclosed findings out of public issues.
- **Subprocessors and DPA:** [nulvey.nexatools.in/legal/subprocessors](https://nulvey.nexatools.in/legal/subprocessors)
- **Support:** [`support@nulvey.nexatools.in`](mailto:support@nulvey.nexatools.in)
