# EMAD Branding

- Panel / product name: EMAD Panel
- Subscription / config title: Viva
- Telegram channel: https://t.me/Viva_VPN_iran
- Telegram handle: @Viva_VPN_iran
- Creator credit: Emad (@emad121o)

## Subscription URL vs Telegram channel

The subscription URL is generated from the actual deployed domain and the user's subscription token
(e.g. `https://YOUR-DOMAIN/sub/TOKEN`). It must not be replaced with the Telegram channel URL:
Telegram is the announcement/community link, not a V2Ray/Xray subscription endpoint.

The sample/demo configs in `sub.html` use `emad.example.com`, a reserved example domain.
After deployment, real subscription links are supplied by the panel automatically.

## Upgrade compatibility

Two legacy internal identifiers are intentionally preserved: the one-time owner setup marker
`.sukot_admin` and the default test-user identifier `sukot_user1`. They are not displayed to users.
Keeping them avoids changing first-boot behavior or leaving an old test account behind on upgrades.
