<img src=".github/banner.jpg" alt="Restaurant Catalogue: a striped awning over the hours of its auto-commit workflow" width="100%">

# Restaurant Catalogue

This repo runs one thing, on time: a GitHub Actions workflow that writes the current time to [`LAST_UPDATED`](LAST_UPDATED) and commits it.

| Day (UTC) | 07:00 | 09:00 | 11:00 |
|---|:-:|:-:|:-:|
| Monday | x | x | x |
| Wednesday | x | x | x |

It also runs on every push to `master`. The schedule is the `cron` line in `.github/workflows`, and you can pause the whole thing from the Actions tab.

The workflow comes from [mazipan/auto-commit](https://github.com/mazipan/auto-commit), so the commits carry its author's name, mazipan. It is MIT licensed, copyright Irfan Maulana. See [LICENSE](LICENSE).

**Looking for restaurants?** The catalogue itself isn't in this repo. These two have one:
- [restaurant-landingpage](https://github.com/nerufuyo/restaurant-landingpage), a one-page list
- [restaurant-optimization](https://github.com/nerufuyo/restaurant-optimization), with detail pages, favorites and reviews
