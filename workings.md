[[← About|about]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Usage →|usage]]

---

# How RelayBot Works

RelayBot operates on a simple model, based on pairs of linked channels. A user with the `Manage Server` permission may link a channel on one server to a channel on another server that they also have `Manage Server` on. This link is bi-directional, and messages will be related both ways.

Due to the way Discord's rate limits work, RelayBot relays messages exclusively using webhooks. This means that it requires permission to manage them - Relaybot needs to explicitly have the `Manage Webhooks` permission on every channel it relays to/from. It must be explicit - the `Administrator` server permission will not work, but the `Manage Webhooks` server permission on a role will.

---

[[← About|about]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Usage →|usage]]