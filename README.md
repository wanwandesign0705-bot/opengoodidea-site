# opengoodidea-site

open good idea のホームページ（https://opengoodidea.com）。

- `public/index.html` 1枚だけの静的サイト。ビルドは不要
- Cloudflare Workers（静的アセット）で公開。設定は `wrangler.jsonc`
- Cloudflare 側のプロジェクト名は `opengoodidea0220`（wrangler.jsonc の name と同じにする）
