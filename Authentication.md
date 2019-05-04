## Logging in

0. Open a private chat with the bridge bot. Usually `@facebookbot:your.server`
1. Send `login <email> <password>`
2. If you have 2FA enabled, the bot will ask you to send the 2FA token.
3. Recent chats should now get portals automatically. Other chats will get portals as you receive messages.


## Double puppeting

**N.B.** Currently only users on the same homeserver as the bridge can log in with their Matrix account.

You can replace the Matrix puppet of your Messenger account with your Matrix account. When you do so, messages that you send from other Messenger clients will be sent from your Matrix account instead of the default puppet user.

Also, until [matrix-org/synapse#2954](https://github.com/matrix-org/synapse/issues/2954) is fixed, it is the only way to enable bridging of ephemeral events, such as presence, typing notifications and read receipts.

As with the Messenger account login, you must do this in a private chat with the bridge bot.

1. Ask for login methods with `login-matrix <access token>`
2. After logging in, the default Matrix puppet of your Messenger account should leave rooms and your account should join all rooms the puppet was in automatically.
