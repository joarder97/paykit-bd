# Contributing to paykit-bd

Thanks for helping. paykit-bd exists so that nobody in Bangladesh has to
rediscover the same gateway traps alone. Every fix you send saves the next
developer a day.

## Good places to start

- Issues labelled [`good first issue`](https://github.com/joarder97/paykit-bd/labels/good%20first%20issue):
  small, well-scoped, with pointers to the files involved.
- Issues labelled [`help wanted`](https://github.com/joarder97/paykit-bd/labels/help%20wanted):
  bigger pieces, such as a new gateway.
- **Tell us what happened in production.** Have you run a real bKash payment, refund or
  IPN message through paykit-bd? Open an issue saying whether it worked. That
  evidence is as valuable as code. See *Status* in the README for what still
  needs a real wallet or merchant account.

## Setting up

```bash
git clone https://github.com/joarder97/paykit-bd.git
cd paykit-bd
pnpm install
pnpm check      # typecheck, tests, build
pnpm smoke      # optional: runs against the real bKash sandbox with bKash's demo credentials
```

Node 20 or newer. You need no credentials of your own for `pnpm check` or `pnpm smoke`.

## Adding a gateway (Nagad, SSLCommerz, Rocket, ...)

Read [docs/adding-a-provider.md](docs/adding-a-provider.md) first. It names the
seam (`PaymentProvider`), the core helpers to reuse, and the mistakes that cost
real money: retrying a money-moving call, or trusting an unsigned webhook.

Open an issue before you start so two people don't build the same gateway.
Small pull requests are fine. A config and types PR can land before the client.

## Rules the code keeps

- **No runtime dependencies.** `fetch` and `node:crypto` only.
- **Money is integer poisha**, never floats. Use the helpers in `src/core/money.ts`.
- **Never retry create, execute or refund.** The recovery path is `getPayment`.
- **Write down what the gateway docs got wrong**, where the code handles it, and in
  the gateway's doc under `docs/`.
- **Every change has a test.** `node --test`, no framework.

## Pull requests

1. Fork, branch, and keep the change focused on one thing.
2. Run `pnpm check`. CI runs the same command and also checks the packed tarball.
3. Explain in the description *why*, not only *what*. If you verified against a
   sandbox or a live account, say so.

Commit messages are plain sentences saying what changed and why. No prefix
convention is required.

## Security

Found a way to forge a payment or bypass webhook verification? Please don't open
a public issue. See [SECURITY.md](SECURITY.md).

## Conduct

Be kind and assume good faith. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
