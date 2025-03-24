# next-osint-directory

**Next.js page** for analysts looking for open-source research tools.

## What is it?

A curated page of tools for verifying photos, with working demos. It embeds the face search widget and ai and deepfake detector widget.

## How do I use it?

1. `npm install`
2. Copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_FACESEEK_REF`.
3. `npm run dev`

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

App Router page with a `"use client"` component that injects the script in an effect. The referral code comes from `NEXT_PUBLIC_FACESEEK_REF`.

## Anything that can go wrong?

- The widget component must stay a client component; the page itself can remain a server component.
- If you set a Content-Security-Policy header in `next.config.js`, allow https://www.faceseek.online for scripts.

## Is it okay to run searches on anyone?

No. Check each tool's terms before you automate anything. A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

## Is there more?

See also https://faceecho.com (hosted face search).

## License

MIT
