Help with Binding your HoyoLab account with Qingque.

1. Open your Battle Chronicles page
2. Open developer tools
3. Open console tab, and put the following code:
```js
document.cookie.split("; ").filter((e) => e.startsWith("lt") || e.startsWith("cookie_")).map((e) => e.split("=").join(": ")).join("\n")
```
4. Save the output somewhere.

**Note**
- ltuid: HoyoLab ID (`hoyo_id`)
- ltoken: HoyoLab token (`hoyo_token`)
- cookie_token: HoyoLab Cookie token (`hoyo_cookie`)

The important one are:
- ltuid (`hoyo_id`), used on everything
- ltoken (`hoyo_token`), used on /srdaily (or daily claim)
- cookie_token (`hoyo_cookie`), used on redemption feature (Upcoming)

When using `/srhoyobind` the rest of the option except hoyo_id are optional.

**Please ensure that your battle chronicles profile is public.**