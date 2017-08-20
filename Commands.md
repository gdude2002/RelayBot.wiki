[[← Usage|usage]] | [Home](https://github.com/gdude2002/RelayBot/wiki)

---

# Commands

When you're working with the bot, you will exclusively be using the commands below. Please take note of the following points when doing so:

* Command arguments are split by spaces, but you can override this by including `"quotes"`. If you have an argument that includes spaces, `"you can surround it with quotes"` and the quoted part will become a single argument.
* Note that all commands must be prefixed. The default prefix is `;` (which may be changed on a per-server basis), but you can also mention the bot instead.
    * You may optionally add a space after the prefix if you feel it fits your server better, but you don't need to add that in your configuration.
* In the command list below, optional arguments are surrounded with `[square brackets]`, while required arguments are surrounded with `<angle brackets>`.

## Commands

### Available to everyone

* `help`: If you lose your way, you can find it using this command.
* `links`: Show a list of all channels currently linked to this one.

### "Manage Server" server permission required


* `config [option] [value]`: View or change the configuration for the current server.
    * Omit both arguments to get an overview of the server's settings.
    * Give an option but omit the value to get information on that setting and what it does.
* `group <group name> [channel ID]`: Add a channel to a relay group.
    * Omit the second argument to use the channel you're running the command in.
    * You must have "Manage Server" on every server containing a channel already in the group, as well as the server containing the channel you're adding to it.
    * The bot must have "Manage Webhooks" on every channel you need to relay.
    * Every linked channel will be notified that you linked it, aside from the one you ran the command in.
* `link <channel ID> [channel ID]`: Link two channels together for relaying.
    * Omit the second argument to use the channel you're running the command in.
    * You must have "Manage Server" on every server containing a channel you need to relay.
    * The bot must have "Manage Webhooks" on every channel you need to relay.
    * Every linked channel will be notified that you linked it, aside from the one you ran the command in.
* `prefix <origin[|target]> <prefix> [target]`: Link two channels in a one-way relay, only for messages with a specific prefix.
    * Omit the third argument to use the channel you're running the command in as the origin.
    * You must have "Manage Server" on every server containing a channel you need to relay.
    * The bot must have "Manage Webhooks" on every channel you need to relay.
    * Every linked channel will be notified that you linked it, aside from the one you ran the command in.
* `relay <origin[|target]> [target]`: Relay one channel to another in a one-directional link.
    * Omit the second argument to use the first one as the target, and the current channel as the origin.
    * You must have "Manage Server" on every server containing a channel you need to relay.
    * The bot must have "Manage Webhooks" on every channel you need to relay.
    * Every linked channel will be notified that you linked it, aside from the one you ran the command in.
* `ungroup <group name> [channel ID]`: Remove a channel from a relay group.
    * Omit the second argument to use the channel you're running the command in.
    * You must have "Manage Server" on the server containing the channel you're removing from the group.
    * Every linked channel will be notified that you removed the channel from the group.
* `unlink <channel ID> [channel ID]`: Unlink a pair of channels.
    * Omit the second argument to use the channel you're running the command in.
        * In this case, you only need "Manage Server" on the current channel.
    * You only need "Manage Server" on one of the channels to unlink it.
    * Every linked channel will be notified that you unlinked it, aside from the one you ran the command in.
* `unlink-all <channel ID>`: Completely unlink every linked channel from the specified channel.
    * You only need "Manage Server" on the channel you specified in the command.
    * Every linked channel will be notified that you unlinked it.
* `unprefix <origin[|prefix]> [prefix]`: Remove a prefix-based one-directional relay between two channels.
    * Omit the second argument to use the current channel as the origin.
        * In this case, you only need "Manage Server" on the current channel.
    * You only need "Manage Server" on one of the channels to unlink it.
    * Every linked channel will be notified that you unlinked it, aside from the one you ran the command in.
* `unrelay <origin[|target]> [target]`: Remove a one-directional relay between two channels.
    * Omit the second argument to use the first one as the target, and the current channel as the origin.
        * In this case, you only need "Manage Server" on the current channel.
    * You only need "Manage Server" on one of the channels to unlink it.
    * Every linked channel will be notified that you unlinked it, aside from the one you ran the command in.

---

[[← Usage|usage]] | [Home](https://github.com/gdude2002/RelayBot/wiki)