# Stock Photo Authenticity

A quick pre-purchase check for AI-generated or recycled stock images.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

**Be upfront about limits.** Licence checks still belong with the agency.

**Small.** Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.

## Using it

1. `composer require` this package (or add it as a path repository).
2. Set `FACESEEK_REF` in `.env`.
3. Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Blade component version
- Publishable config
- Pest tests

## Related

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
