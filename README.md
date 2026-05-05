# hayane-pinyin-pages

Public-facing pages for the **Hayane Pinyin** app (offline Mandarin
pronunciation trainer for iOS and Android). Source code is private.

This repo exists so the **Privacy Policy URL** that App Store Connect
and Play Console require can resolve at a public, login-free, plain
HTML endpoint without making the app's source repository public.

## Hosted pages

| Path                   | Purpose                                               |
| ---------------------- | ----------------------------------------------------- |
| `/`                    | Brief landing page with the five-mode summary         |
| `/privacy-policy.html` | Bilingual (en + ja) Privacy Policy                    |

Live at <https://revivals47.github.io/hayane-pinyin-pages/>.

## Updating the privacy policy

The canonical source lives in the private app repo at
`docs/privacy-policy.html`. Bump it there first, then mirror the file
into this repo and push:

```sh
cp /path/to/hayane-pinyin/docs/privacy-policy.html ./privacy-policy.html
git commit -am "Sync privacy policy from app repo"
git push
```

GitHub Pages picks up the new content within ~30 s.

## Contact

revivals47@gmail.com
