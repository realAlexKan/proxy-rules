# proxy-rules

Personal proxy rule sets for Surge / Loon / Clash.

## eFootball (iOS, international version)

Rule sets for KONAMI eFootball (jp.konami.pesam): konami.net / konami.com / konami.co.jp suffixes (account, data, recommend CDN), applilink deep link, CloudFront asset domain, and match port 5521.

- Surge: `RULE-SET,https://raw.githubusercontent.com/realAlexKan/proxy-rules/main/eFootball/eFootball_Surge.list,<policy>`
- Loon: add remote rule `https://raw.githubusercontent.com/realAlexKan/proxy-rules/main/eFootball/eFootball_Loon.list`
- Clash / Stash: rule-provider `https://raw.githubusercontent.com/realAlexKan/proxy-rules/main/eFootball/eFootball_Clash.yaml`

Note: Surge uses `DEST-PORT,5521`; Loon/Clash use `DST-PORT,5521`. Online matches run over IP/UDP relay, so the port rule catches match traffic.

Sources: dugong-lewat/rule game.yaml (eFootball section), v2fly geosite:konami.
