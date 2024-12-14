# Listing Scam Check

**React component** for people renting or buying property online.

## What is it?

Scam listings reuse photos of real homes and real agents. Check before you pay a deposit. It embeds the face search widget and ai and deepfake detector widget.

## How do I use it?

- [ ] `npm install`
- [ ] Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- [ ] `npm run dev`

```bash
npm run dev
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## How does it work in this stack?

`FaceSeekWidget` appends the provider's script tag to a div inside an effect and cleans up on unmount, so it plays well with route changes. The attribution line is rendered by the component, not left to you.

## Anything that can go wrong?

- React StrictMode mounts effects twice in development; the cleanup removes the first script so you do not get two widgets.
- The component does nothing during server rendering; use it in client-only code.

## Is it okay to run searches on anyone?

No. Never pay a deposit before seeing the place in person. Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## Is there more?

For a managed version of this, see FaceOnLive's face search: https://faceonlive.com/face-search-online/

## License

MIT
