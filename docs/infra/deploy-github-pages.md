# GitHub Pages デプロイ

`main` push または `deploy.yml` workflow_dispatch でビルド・配信します。
workflow に記録した `https://chart-pattern-alert.reisun.dev` を既定値として、生成した `config.json` を成果物に含めます。`workflow_dispatch` の `api_base_url` で明示的に上書きできます。Repository Variable や起動時の GitHub 認証は不要です。
具体的な設定・更新・障害時の挙動は [named-tunnel.md](./named-tunnel.md) を参照してください。
