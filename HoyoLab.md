Help with Binding your HoyoLab account with Qingque.

**Warning**<br/>
We only support **v1** token for now, if you have **v2** token please re-login and try to acquire v1 token.

1. Open your [Battle Chronicles](https://act.hoyolab.com/app/community-game-records-sea/index.html?bbs_auth_required=true&bbs_presentation_style=fullscreen&gid=6&utm_campaign=battlechronicle&utm_id=6&utm_medium=tools&utm_source=hoyolab&v=101&bbs_theme=dark&bbs_theme_device=1#/hsr) page
2. Open developer tools
3. Open console tab, and put the following code:
```js
document.cookie.split("; ").filter((e) => e.startsWith("lt") || e.startsWith("cookie_")).map((e) => e.split("=").join(": ")).join("\n")
```
4. Save the output somewhere.

If you are unable to find `cookie_token`, you can open the [Redemption](https://hsr.hoyoverse.com/gift) page and login, after that use the same code as above to get the cookie_token.

**Note**
- ltuid: HoyoLab ID (`hoyo_id`)
- ltoken: HoyoLab token (`hoyo_token`)
- cookie_token: HoyoLab Cookie token (`hoyo_cookie`)

The important one are:
- ltuid (`hoyo_id`), used on everything
- ltoken (`hoyo_token`), used on /srdaily (or daily claim)
- cookie_token (`hoyo_cookie`), used on redemption feature (Upcoming)

When using `/srhoyobind` all option are required except `hoyo_cookie`

**Please ensure that your battle chronicles profile is public.**