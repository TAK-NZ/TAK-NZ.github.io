
## Use Cases page

Each section of [tak.nz/use-cases](https://tak.nz/use-cases/) is an entry in `_data/use_cases.yml`. Its pictures live in `images/use-cases/` and its captions in `videos/use-cases/`.

The video files are not in git. They are assets of the `use-case-videos` release, which the Pages workflow downloads before it builds the site. To replace one and republish:

```bash
gh release upload use-case-videos search-and-rescue.mp4 --clobber
gh workflow run jekyll.yml
```

To preview locally, download them first:

```bash
gh release download use-case-videos --pattern '*.mp4' --dir videos/use-cases
bundle exec jekyll serve
```

## License

TAK.NZ is distributed under [AGPL-3.0-only](LICENSE)\
Copyright (C) 2025-2027 - Christian Elsen, Team Awareness Kit New Zealand (TAK.NZ)\
Copyright (C) Robert Austin - rob@zerostatic.io - github.com/zerostaticthemes
