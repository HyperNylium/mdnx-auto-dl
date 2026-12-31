# MDNX-auto-dl

> [!WARNING]
> This project is archived and no longer maintained. There will be no new updates, bug fixes, or support. You are welcome to fork it and continue on your own (it is MIT licensed after all)

Hi, HyperNylium here. I am the creator of this project and wanted to leave a note for anyone who comes across it after it has been archived.

I created mdnx-auto-dl to simplify the process of automatically downloading and organizing anime using [anidl](https://github.com/anidl/multi-downloader-nx). Every time a new simulcast anime dropped on Crunchyroll, I would have to stream it from their website or app like normal (ugh! /s). I personally found their apps and website a pain, with features being removed from the web player and media expiring when downloaded on the mobile apps. Or worse, running into KAT-3002 (or similar) errors when streaming normally. It was extra frustrating when I downloaded a whole series to watch on a flight and 3 out of 24 episodes "expired" and needed re-verification, which needs internet. The data is there, but I can't watch it... Lovely. Maybe that was the breaking point that made me create mdnx-auto-dl...

So I thought to myself, "Why not use my Plex server to automatically organize + download my anime to my mobile devices and use anidl for the downloading part?". Lo and behold, mdnx-auto-dl was born.  
Granted, Plex's downloading feature was also a bit... how should I say this... ass? horrible? hmm...

Over the year I discovered [CardinalDL](https://www.cardinaldl.com/) (CDL for short), which made me want to implement its CLI into mdnx-auto-dl as a second downloader in addition to anidl, since CDL didn't have a schedules feature in their GUI back then. CDL's new schedules feature is a lot better than mdnx-auto-dl, with some of its scheduling capabilities ported from mdnx-auto-dl (I ported them myself, so no, nobody stole anything). It also has a nice UI to visualize the schedule you're creating. That's something I wanted to do in mdnx-auto-dl since the beginning, but never got around to since my UI skills are, to put it mildly, dog shit.

I will no longer be maintaining mdnx-auto-dl because I don't have enough time to dedicate to it, but I hope it continues to be useful for those who choose to use it, even with [anidl being archived soon](https://github.com/anidl/multi-downloader-nx/discussions/1329).  
I honestly thought nobody would ever use it, so I originally deleted the repo. Then I got a ping from someone asking about it and realized I should have just archived it instead, so I've reuploaded it. My apologies...

I want to thank everyone who used this tool over the year and a half of its existence. I enjoyed creating it and seeing it being used, even if only by a small community for a short time. Your support and feedback meant a lot to me. Was fun maintaining a project like this. Learned some new stuff along the way as well that I wouldnt have without making this project.

Have a great day and enjoy your anime!

HyperNylium

## Legal Warning
mdnx-auto-dl is not endorsed by or affiliated with *Crunchyroll*, *HiDive*, *AnimationDigitalNetwork*, *Disney+*, *Netflix* or *Amazon Prime Video*. mdnx-auto-dl does not download, decrypt, or distribute any media itself. It is an orchestrator that automates third-party downloaders, [multi-downloader-nx](https://github.com/anidl/multi-downloader-nx) and CardinalDL, which you install, configure, and supply your own credentials and CDM for. Downloading videos for offline viewing may be forbidden by law in your country, and may violate the *Terms of Service* between you and the stream provider. You alone are responsible for how you use this tool and the downloaders it runs on your behalf. Please make an informed decision before using mdnx-auto-dl.

# What is this?
MDNX-auto-dl is a free and open-source headless orchestrator that automatically downloads new episodes from Crunchyroll, HiDive, AnimationDigitalNetwork (ADN), Disney+, Netflix and Amazon Prime Video as they are released. It is not a GUI app.  
Instead of downloading anything itself, it manages the tools that do, [multi-downloader-nx](https://github.com/anidl/multi-downloader-nx) and/or CardinalDL, and handles everything around them: watching for new episodes/dubs/subs, organizing files, refreshing your Plex or Jellyfin on completion, and sending notifications.  
Pick whichever downloader you want, or mix them per service (for example, CardinalDL for HiDive and multi-downloader-nx for Crunchyroll).

# Documentation
- Start here: [get-started.md](get-started.md). Pick your downloader, then follow the [multi-downloader-nx](mdnx-get-started.md) or [CardinalDL](cardinaldl-get-started.md) guide to install, mount, and run the container.
- How-to guides: [guides/](guides/README.md). Set up a specific feature like notifications, media servers, or file organization.
- Full option reference: [config-options.md](config-options.md). Every configurable option, with defaults and JSON/YAML examples.

# Future plans
You can track progress of things [here](https://github.com/users/HyperNylium/projects/4)

# Acknowledgments
**This project would not be possible without the following third-party tools/packages:**

[Multi-downloader-nx](https://github.com/anidl/multi-downloader-nx)

[CardinalDL](https://www.cardinaldl.com/)

[FFmpeg](https://github.com/BtbN/FFmpeg-Builds)

[MKVToolNix](https://mkvtoolnix.download/downloads.html#debian)

[Bento4-SDK](https://github.com/HyperNylium/Bento4-SDK)

[Shaka Packager](https://github.com/stratumadev/shaka-packager)

[dovi_tool](https://github.com/quietvoid/dovi_tool)

[hdr10plus_tool](https://github.com/quietvoid/hdr10plus_tool)

[TrackForge](https://github.com/HyperNylium/TrackForge)

# License
This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.
