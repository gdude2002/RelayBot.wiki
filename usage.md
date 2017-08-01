[[← How it works|workings]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Commands →|commands]]

---

# Usage

**Please note**: RelayBot is currently not a public bot. If you'd like to use it, please set up your own copy or if we know you, you can contact us directly about it.

Once you've got RelayBot up and running on your server, you should set it up.

1. Ensure that RelayBot has the `Manage Webhooks` permission set explicitly for every channel you need to relay.
    * This can be done either by giving `Manage Webhooks` to it or its role directly on the channel, or `Manage Webhooks` to its role globally. The `Administrator` server permission will not work.
    * This is required on every server - make sure that RelayBot is able to manage webhooks on every server you have channels that need to be relayed.
2. Ensure that you have the `Manage Server` permission on every server containing channels that need to be relayed.
3. If any relayed channel may contain NSFW content, remember to mark it and any channels it will be relayed to as NSFW [as per the Discord Community Guidelines](https://discordapp.com/guidelines).
4. Use the `link` command to link each pair of channels together.
    * One channel may be linked to multiple other channels, if you wish.

---

[[← How it works|workings]] | [Home](https://github.com/gdude2002/RelayBot/wiki) | [[Commands →|commands]]