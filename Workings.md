[[← About|about]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Usage →|usage]]

---

# How RelayBot Works

RelayBot operats on a model with gour concepts.

* Relayed channels - One-way relaying of one channel to another (or multiple)
* Linked channels - Two-way relaying between sets of two channels
* Grouped channels - Multi-directional relaying between a group of linked channels
* Prefix-based relaying - One-way relaying based on messages with specific prefixes

A user with the `Manage Server` permission may link a channel on one server to a channel on another server that they also have `Manage Server` on.

Due to the way Discord's rate limits work, RelayBot relays messages exclusively using webhooks. This means that it requires permission to manage them - Relaybot needs to explicitly have the `Manage Webhooks` permission on every channel it relays to/from. It must be explicit - the `Administrator` server permission will not work, but the `Manage Webhooks` server permission on a role will.

The use of webhooks also allows the bot to send messages that mimic the username and avatar of the users that are being relayed.

# Limitations

* Server setups where the bot cannot use webhooks are not supported.
* The role colour of relayed users is not carried over, and there will be a `[Bot]` tag after their username.
* Messages are relayed verbatim
* It is currently impossible to tell where a message was relayed from unless you are on every relayed channel yourself.

---

[[← About|about]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Usage →|usage]]