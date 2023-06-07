Editor's note: this's still a very rough draft, but it should be usable

This page goes over the optional integration with Discord, which sends notifications of Shiny Pokémon to a Discord channel via a webhook.
If you want to use this, make sure you have a Discord account and a server you own, this page assumes you've already got a Discord server ready to go.

First of all, you need to create a webhook from within your Server's Settings:

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/985d6a0f-cd61-4e09-a213-2ef5d2d2da48)

Now, you can customize your webhook - where it'll post its messages, and its name or profile picture:

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/068f04c1-adf9-44e3-8f4d-3c8fc6dd25b8)

These can be changed at any time, so you don't have to set them now. What you need is to click the `Copy Webhook URL` button.

Now, open `config.yaml` from the bot's directory in a text editor of choice and paste what you've copied into the `discord_webhook_url` field.

**Note: the subdomain (between `https://` and `discord.com`) may be different or absent entirely, depending on which "edition" of Discord you're using, don't worry about it.**

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/d8000120-cb15-4a14-a2c2-f045318d565a)

If you want to be mentioned for the alerts, you need to enable Developer Mode within Discord.

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/5e62016e-9249-4e71-bc3f-cb23ab7dabe9)

With this option enabled, if you right click on a user or role, you'll see a new option titled `Copy User ID` or `Copy Role ID` respectively.

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/27907629-3034-44a7-8fac-7857b93e3acb)

Paste the copied ID into the bot config's `discord_shiny_ping` field, and set `discord_ping_mode` to `user` if you've copied a User ID or `role` if you've copied a Role ID.

If everything's correct, you should be good to go! All that remains is to wait...

![obraz](https://github.com/40Cakes/pokebot-bizhawk/assets/27410260/1428a714-a462-41ee-8e0b-56fe3f34f565)

