# Suggestions + Zuck = **ZUCKESTIONS!**
> It's not a typo, but it's intent!

## A (probably all) self-made Facebook filters

| List Name | Copy raw location |
| --------- | ----------------- |
| **`!#include` directive pack** |  |
| FZK Origin (Base + Zero deny) | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookZuckestionKillerOrigin.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookZuckestionKillerOrigin.txt) |
| Total Awareness Combination | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness.txt) |
| \- Safe mode pack (exclude experiment) | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness-Safe.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness-Safe.txt) |
| \- Zero user pack (Free Basics) | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness-ZeroUser.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/Combi-FacebookTotalAwareness-ZeroUser.txt) |
| **Standalone** |  |
| FZK Base | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller.txt) |
| \- Zero Denied | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-ZeroDenyAdd.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-ZeroDenyAdd.txt) |
| \- Zero Allow | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-ZeroAllowAdd.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-ZeroAllowAdd.txt) |
| \- Legacy Rules (Deprecated) | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-LegacyRules.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookZuckestionKiller-LegacyRules.txt) |
| Module connections list | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookCommands.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookCommands.txt) |
| Chat awareness list | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookChatAwareness.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookChatAwareness.txt) |
| Experiment cleanup list | [:cat:](https://github.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookExperimentCleanup.txt) [:pill:](https://gitlab.com/kowith337/PersonalFilterListCollection/raw/master/filterlist/facebook/FacebookExperimentCleanup.txt) |

### I will...
- Aim to preventing internal ads, tracking, unwanted connections (phone home), **zuckestions**, etc.
  - Disclaimer\: *I'm not guarantee for desktop version about removing in-feed ad posts!, also I'm still not support new layout yet.*
    - And also, I have no interests to handle new desktop layout that use shattered `REACT` engine that scrambled every DOM element names.
- Keep away from any attempts that **zuckest** to installing `unfriendly for your privacy` [official apps](https://play.google.com/store/apps/developer?id=Facebook).
- Keep away from any attempts that **zuckest** to use and/or register for related products. (Instagram for good example!)
- Keep away from any attempts that **zuckest** to follow their related products of Facebook, include related peoples under its company.
- Make something easier and clearly (e.g. managing adverts preferences)
- Remove unnecessary things that rarely need (e.g. Fun facts)
- Also (currently mainly) support mobile site version, both...
  - [Basic feature phone](https://mbasic.facebook.com) or
  - [Smart phone](https://touch.facebook.com) (likely official app layout, except some random tabs like Marketplace, Videos, etc.)

### I will not...
- Support all of **beta** subdomains!
- Support anything that related to `Free Basics`, `Discover`, `internet.org` and others like.
  - Instead, I will prevent connections to those related services due to it's **really broke the freedom of internet**, even `Facebook` itself.

Please note, due to I have no tolerance against `Free Basics` (aka. `internet.org`) services because of their privacy problem, especially about mobile phone numbers.
- `Facebook` give notice before login from mobile site, it said they will gather some data from you through `HTTP Header` that provided by mobile operators, sadly, they get those data from the beginning and it seems impossible to turn off sharing that data at the beginning and while you're using from their official apps.
  - That data is enough for profiling users and probably know your phone numbers without the need to let users manually filling them, some shady companies in my country also use the same method for retrieve phone numbers and faking sent requests to mobile operators for subscribe additional services to charging more costs as WAP downloadable contents, daily messages, etc. With (or mostly) **WITHOUT ANY CONFIRMATIONS FROM USER SIDE!**
- Somehow, you're still got prevented to use Facebook on mobile browser or over mobile data as proper way like regular networks (e.g. home network, workplace or Wi-Fi), if you're setting up to block their domains and servers that related to mobile connections.
- If you trying to open `mbasic.facebook.com` for access the minimal version of Facebook mobile site (aka. Feature phone mode), you will get redirect to `h.facebook.com` **without HTTPS connections**, then redirect you back to `mobile.facebook.com` and may force to use the cripped smart phone layout like visiting `touch.facebook.com`.
  - Any connections to `m.facebook.com` or `mobile.facebook.com` will determine your browser's user agent and let it decide about which site version that best for you to use, it's seems completely no more choices to keep using either basic or touch mode because of shady redirect!
    - You can use `d.facebook.com` as alternative subdomain for basic site, however, the **CNAME** record of that domain are point to `z-m-c10r.facebook.com`, the `z-` prefix in the subdomain name is mean you're still connecting to `Facebook` servers that prefered for mobile data users.

Note about Combination of Facebook lists that support for Zero users (aka. who use `Free Basics`)
> I cannot predict how long I will keep that thing and I may not touch those related domains anymore if one of two conditions below are met!
> - My tolerance of using Facebook under those unwanted subdomains are out of limit!
> - `Free Basics` were gone out of the current internet world forever!!