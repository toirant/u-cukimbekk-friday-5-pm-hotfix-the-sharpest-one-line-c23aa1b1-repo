# Friday 5 PM Hotfix: the sharpest one-line commit message

[![make.fun](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/toirant/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1-repo/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/toirant/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1-repo/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

Entry for the [make.fun bounty](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1): a program that writes one git commit line for a Friday 5 PM production hotfix.

## The entry

```
hotfix: restore checkout before the weekend
```

43 characters. A genuine commit subject in imperative mood: it names what broke (checkout) and that it is fixed (restore), and the wit comes from the hour itself — "before the weekend" is the reason this shipped at 5 PM on a Friday instead of Monday morning. No ticket noise, no exclamation mark, no explaining.

## Run

```sh
python3 main.py
```

Writes the line to `/output/entry.txt` (or `./output/entry.txt` when `/output` is not mounted), one line, UTF-8, 1–100 characters.

## License

MIT — see [LICENSE](LICENSE).
