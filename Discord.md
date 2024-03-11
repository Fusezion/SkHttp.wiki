# Discord
this page is for sending things to discord webhooks

# simple message
to send a simple message with nothing extra, just use the Send Discord Webhook Effect

example:
```
post "example text" to webhook with url "https://discord.com/webhook/url"
```
![image](https://github.com/aabssmc/SkHttp/assets/53542804/eefe9401-f229-463e-9782-77852f119514)


# custom webhook appearance
to just edit what the bot looks like use Discord Webhook Builder Section and send Discord Webhook Effect

example:
```
discord webhook builder:
	content: "SkHttp is a new skript addon for http things!"
	username: "SkHttp"
	avatar: "https://aabss.lol/assets/aabss.jpg"
	variable: {_webhook}
post {_webhook} to webhook with url "https://discord.com/webhook/url"
```
![image](https://github.com/aabssmc/SkHttp/assets/53542804/3661efa1-bf8b-40b1-a86a-1ad4f66d1eee)

# custom webhook appearance and embed
to just edit what the bot looks like and add an embed use Discord Webhook Builder Section, Send Discord Webhook Effect and Discord Webhook Embed Builder Section

example:
```
discord embed builder:
	title: "Embed title"
	description: "Embed Description"
	url: "https://discord.com/webhook"
	color: "##ffffff"
	timestamp: true
	footer: {_footer}
	thumbnail: "https://aabss.lol/assets/bg.jpg"
	image: "https://aabss.lol/assets/aabss.jpg"
	author: {_author}
	fields: {_field1}, {_field2}, {_field3}
	variable: {_embed}
discord webhook builder:
	content: "SkHttp is a new skript addon for http things!"
	username: "SkHttp"
	avatar: "https://aabss.lol/assets/aabss.jpg"
	embed: {_embed}
	variable: {_webhook}
post {_webhook} to webhook with url "https://discord.com/webhook/url"
```
![image](https://github.com/aabssmc/SkHttp/assets/53542804/7fb5dddf-c380-4701-97f5-fcb6ff4a165e)
