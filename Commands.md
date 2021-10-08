## Index

- [/addstream \<streamer\>](#addstream-streamer)
- [/activity \<activity\>](#activity-activity)
- [/kanye](#kanye)

***

#### `/addstream <streamer>`
**Bot permissions:** Send messages, view channel  
**User permissions:** Send messages, manage webhooks  
**Arguments:**
- `<streamer>` - Twitch streamer username

Subscribe to notifications for the Twitch streamer in this channel.

***

#### `/activity <activity>`
**Bot permissions:** Create instant invite, send messages, view channel  
**User permissions:** Send messages  
**Arguments:**
- `<activity>` - YouTube, Poker, Chess, Betrayal, Fishing, Letter Tile, Words Snack, Doodle Crew

Start an activity of your choosing in the event channel.

***

#### `/kanye`
**Bot permissions:**  
**User permissions:**

Gets a random Kanye quote from [kanye.rest](https://kanye.rest/).

***

#### `/command <arg>`
**Bot permissions:**  
**User permissions:**  
**Arguments:**
- `<arg>` stuff goes here

## Music

| Name        | Description                                                       | Usage                           |
|-------------|-------------------------------------------------------------------|---------------------------------|
| clear       | Clear the current queue and stop the current playing song         | `/clear`                        |
| loop        | Loop the current queue                                            | `/loop`                         |
| nowplaying  | Display the song that the bot is currently playing                | `/nowplaying`                   |
| pause       | Pause or resume the queue based on the current state              | `/pause`                        |
| play        | Queue a song or playlist based on what the command that input     | `/play <YouTube URL/song name>` |
| queue       | List the current song queue                                       | `/queue`                        |
| resume      | Resume or pause the queue based on the current state              | `/resume`                       |
| shuffle     | Shuffle the current song queue                                    | `/shuffle`                      |
| skip        | Skips the current song                                            | `/skip`                         |

## Search
| Name        | Description                                                       | Usage                           |
|-------------|-------------------------------------------------------------------|---------------------------------|
| lookup      | Look up an anime or manga on Anilist                              | `/lookup <manga/anime> <name>`  |
| youtube     | Look up a YouTube video based on the name submitted               | `/youtube <video to look up>`   | 

## Stream
| Name        | Description                                                        | Usage                           |
|-------------|--------------------------------------------------------------------|---------------------------------|
| addstream   | Subscribe to notifications for the Twitch streamer in this channel | `/addstream <Twitch streamer>`  |
| delstream   | Stop receiving notifications for the streamer in this channel      | `/delstream <Twitch streamer>`  |
| liststreams | List all streams being followed in this server                     | `/liststreams`                  |

## Util

| Name        | Description                                                        | Usage                           |
|-------------|--------------------------------------------------------------------|---------------------------------|
| ping        | Replies with pong!                                                 | `/ping`                         |
