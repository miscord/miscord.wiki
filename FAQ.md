### Why do edited messages on Discord not reflect on Facebook Messenger?

It's *impossible*. Facebook doesn't share any way to edit messages.

### Why I cannot run it / Why does it crash?

If you get an error and you're sure it's not your fault (read [troubleshooting](troubleshooting) or use Google, it doesn't bite), create an issue [here](https://github.com/Bjornskjald/miscord/issues/new).

### How to bind existing Discord channel to a Facebook conversation?

- Find that conversation's thread ID (see below)
- Add a new channel on Discord in bot's category
- Set that channel's topic to that thread ID you found

### Where to find "thread ID"?

**Group**
- Go to [messenger.com](https://messenger.com)
- Enter the chosen conversation
- In the URL bar you should have `https://messenger.com/t/(some numbers)`. Those numbers are this thread's ID.

**One-to-one**
- Open that person's profile on Facebook and copy the link.
- Go to [Find my Facebook ID](https://findmyfbid.com/)
- Paste the link and click "Find Numeric ID"

### Can I make Miscord ignore a single message?

Yes, you can use `m!keep` prefix at the beginning of your message to make Miscord ignore that message.