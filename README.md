# Discord Data Visualizer

Explore the package from Discord's "Request your Data": your chats, search, stats and history. It runs entirely in your browser and nothing is uploaded.

*Unofficial · Not affiliated with Discord*

**[Open it](https://algreion.github.io/discord-data-visualizer/)** · **[Try the demo](https://algreion.github.io/discord-data-visualizer/#demo)**

![A DM in the visualizer, shown like Discord](images/readme-1.png)

I made this for myself, since Discord gives you hundreds of unreadable JSON files, but others might find it useful too.

## Features
- **Your chats:** DMs and servers, shown like Discord.
- **Search:** by text, channel, date or regex, charted over time.
- **Insights:** streaks, heatmaps, top words and emoji, by year.
- **Export:** to JSON, Markdown or text. Every file in the package is browsable.
- **Account history:** names, servers, friends and Nitro over time.
- **Voice time:** calls and voice channel sessions.
- **Attachments:** every picture and video you sent, in one gallery.
- **Multiple accounts:** several packages, in any language.

![A chat and activity charts in the visualizer](images/readme-2.png)

## Share card
Make a picture of your stats for any year, server or channel, sized for a post or a story. Your name, avatar, top emoji and top words are optional.

<img src="images/readme-3.png" width="360" alt="A share card made from the demo">

## Getting your data
1. Press the cogwheel in the bottom-left of Discord to open **User Settings**.
2. Select the **Data & Privacy** tab and scroll to **Request your data**.
3. Press **Request Data** and select which data you would like.
4. Press **Request My Data**.

Discord emails a download link, usually within a few days (at most 30). The link stays active for 30 days. Open the ZIP in the visualizer as it is.

See also [Discord's official article](https://support.discord.com/hc/articles/360004957991) on requesting your data.

## Privacy
- Your package is read in your browser and never leaves your device.
- The page only connects to Discord to load attachments, from `cdn.discordapp.com` or `media.discordapp.net`, by default only when you click one. Setting **Attachments** to Never in Settings turns that off.
- Renames and other changes are saved in your browser. In Settings you can clear them, or turn on **Don't remember changes** so that only that choice is saved.

The page's security policy blocks every other connection (`connect-src 'none'`).

## Quirks
These come from how Discord builds the package:
- It only includes the messages you sent, so conversations look one-sided.
- Servers you left keep their names, but most of their channels show as "Unknown channel". You can rename them.
- Deleted messages can't be read. The package only records their length and word count.

Packages in any language work: folders are recognised by what’s inside them. Any recent Chrome, Edge, Firefox or Safari works; on phones, use Choose ZIP.

Older packages, with messages in `.csv` files (before about March 2024), should open too. This hasn’t been tested on a real one yet.

## Use it offline
Download `index.html` and open it in your browser. It's a single file with nothing to install or build.

## License
[MIT](LICENSE)