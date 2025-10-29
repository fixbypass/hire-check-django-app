# hire-check-django-app

Stolen portfolio photos are common on gig sites. Check before you hire.

| | |
|---|---|
| Kind | Django template tags |
| Widgets | Face search widget |
| Audience | clients hiring freelancers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
2. Set `FACESEEK_REF = "YOURCODE"` in settings.
3. `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Limits

- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.
- With a CSP middleware, allow https://www.faceseek.online for scripts.

## Links

- Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.
- A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
