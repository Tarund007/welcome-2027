# Welcome 2027

A shared fireworks show for New Year's Eve. People open the page, pick a colour and light a firework. Every person who joins adds one more firework to each volley, and one more figure with a sparkler on the shore.

**Live page, once GitHub Pages is on:** https://tarund007.github.io/welcome-2027/

- **The crowd is live.** 1 person means 1 firework every volley, 50 people means 50.
- **Everyone sees the same show.** Tap the sky to launch your own, and it appears on every screen.
- **Midnight countdown.** The last ten seconds are written in fireworks, followed by a 45-second finale. Midnight follows each visitor's own clock.
- **One file.** No build step, no accounts, no server to run.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub.
2. Choose **Add file → Upload files**, drop in everything from this folder, and commit.
3. Open **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute or two your page is live at `https://YOUR-NAME.github.io/YOUR-REPO/`.

Share that link. Everyone who opens the same address joins the same crowd.

## Try it

Open `index.html` in a browser, or add one of these to the address:

| Address ending | What it does |
| --- | --- |
| `?people=50` | Shows a pretend crowd of 50, marked "preview", without connecting |
| `?midnight` | Puts midnight 15 seconds away |
| `?people=50&midnight` | Both |

To see the live crowd by yourself, open the page in two browser windows and light a firework in each.

## How the crowd works

GitHub Pages only serves files, so open pages find each other through two free public MQTT brokers, [EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker) and [HiveMQ](https://www.hivemq.com/mqtt/public-mqtt-broker/). Both are used at once, so the crowd stays together if one goes down.

- Pages send a random ID, a colour and where a firework was launched. No names, and nothing is stored. As with any website, the brokers can see visitors' IP addresses.
- The brokers are public and come without guarantees. Someone technical could fake extra people. Incoming messages are checked, so they can only add fireworks.
- For a very large event, run your own MQTT broker and put its `wss://` address in `CONFIG.brokers`.

## Change it

The settings are in `CONFIG`, at the start of the script in `index.html`: colours, seconds between volleys, the most fireworks per volley (120), brokers and room name.

## Licences

Code: [MIT](LICENSE). The embedded font is Bricolage Grotesque, under the [SIL Open Font License](FONT-LICENSE.txt).
