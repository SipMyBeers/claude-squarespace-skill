# Squarespace 7.1 port — full gotcha checklist & snippets

Table of contents:
1. Pre-flight & orientation
2. LESS-safe CSS rules
3. Invisible-content fixes
4. Chrome rebuild (nav/footer/clients/reveals)
5. Mobile playbook
6. Hero (WebGL + responsive)
7. Native Form Block
8. Fluid-engine layout
9. Verification recipes (JS snippets)
10. The save ritual
11. Quick symptom → cause index

---

## 1. Pre-flight & orientation

- Custom CSS: `Design → Custom CSS` = `/config/design/custom-css`. Nowhere else.
- Code Injection (site-wide, published only): `Settings → Advanced → Code
  Injection` → Header + Footer fields (two CodeMirrors on one page).
- Page content: each page holds one or more **Code Blocks**; the site chrome
  (nav/footer) is often a **site-wide Footer Section** containing a Code Block,
  so fixing it once fixes every page.
- Squarespace **strips `<style>` from Code Blocks**, keeps `<script>`.
- The editor preview iframe DOES run Header/Footer Code Injection (so you can
  verify injected chrome there), but its "Mobile View" forces a fixed viewport.

## 2. LESS-safe CSS rules

- Escape every `filter` / `backdrop-filter` whose value uses a function LESS
  owns (`saturate/contrast/invert/grayscale/hue-rotate`, and to be safe any
  filter): `filter: ~"blur(30px) saturate(1.25) brightness(.42)";`. Don't
  double-escape.
- Replace `svh/dvh/lvh` with `vh`.
- Never write `*/` inside a comment's prose (e.g. `body/*/a`) — it closes the
  comment and the following rule is dropped.
- Validate generated CSS: `/*` count == `*/` count; `{` count == `}` count;
  `:root` still present after stripping comments; no unescaped `saturate(`.

## 3. Invisible-content fixes

```css
/* explicit colours — never inherit the section theme */
.wrap,.wrap p,.your-card,.your-heading,.display{ color:#ffffff; }
.lead,.muted,.footer-link{ color:#8f8f8f !important; }  /* .lead often loses to `.wrap p`; use !important or higher specificity */

/* the white/blank canvas: section bg paints through .section-border overlay */
.section-border{ background-color:transparent !important; background-image:none !important; }

/* force a dark canvas + ambient background on the layers Squarespace paints */
html,body,#siteWrapper,.site-wrapper{ background-color:#0a0a0a !important; }
#sections,.page-section,.section-border{ background-color:transparent !important; }

/* preFade hides pasted headings AND paragraphs */
.preFade,.preFade *{ opacity:1 !important; }
```

Specificity trap: a generic `.wrap p{color:--ink}` (0,1,1) beats `.lead`
(0,1,0). Any subhead/lead rule must out-rank the generic paragraph rule.

Scoping trap: scoping `.pillar → .pillars .pillar` to stop home styles leaking
will BREAK another page that uses `.dowhat .pillar`. When you scope a shared
class, add explicit rules back for every OTHER place that class is used.

Finding a covering overlay (a sibling, not an ancestor):
```js
[...document.querySelectorAll('*')].filter(e=>{
  const r=e.getBoundingClientRect(), c=getComputedStyle(e);
  return r.width>500 && r.height>200 && /^rgb\((2\d\d|1[5-9]\d), /.test(c.backgroundColor);
}).map(e=>e.tagName+'.'+e.className);
```

## 4. Chrome rebuild

The nav, footer, clients marquee, ambient orbs, scroll reveals, custom cursor —
anything the source builds in JS at runtime — must be rebuilt on Squarespace.

- Put a trimmed version of the source's inject script into a Header/Footer Code
  Injection `<script>`. It runs site-wide on published pages. Guard idempotently
  (e.g. `if(!document.querySelector('.clients')) inject()`).
- The "top banner is black on inner pages" bug: the fixed nav sits over a
  `padding-top` strip that shows the plain body background. Put the ambient
  gradient on `body` (fixed) so the strip matches the page:
  `body{background-image:<same fixed orbs>;background-attachment:fixed}`.
- Home hero behind a transparent nav: `body#collection-<homeid>{padding-top:0!important}`
  + zero the first section's `.content-wrapper` padding, so the hero fills to the
  top and the nav is just text over it. Home-scope it so inner pages keep their
  nav offset.
- Double-nav: Squarespace's native `#header` may render alongside your injected
  `.your-nav`. Hide the native one: `#header{display:none!important}`.
- Reveal failsafe (source's `[data-reveal]{opacity:0}` never flips to `.in`):
  ```css
  @keyframes revFailsafe{to{opacity:1;transform:none;clip-path:inset(0 0 0 0)}}
  [data-reveal]{animation:revFailsafe .35s ease 1.2s forwards}
  [data-reveal].in{animation:none}
  ```

## 5. Mobile playbook

Root cause of "all of mobile looks bad / giant headings": horizontal overflow →
Safari zoom-out → mobile media queries don't apply. Fix overflow first:
```css
html,body{ overflow-x:hidden !important; max-width:100% !important; }
.marquee,.clients,.full-bleed,#siteWrapper{ overflow-x:hidden !important; max-width:100vw !important; }
```
Then, inside `@media (max-width:760px)`:
```css
/* headings that had no mobile size (find the ACTUAL class — may not be .display) */
.your-h1{ font-size:clamp(2.2rem,10vw,3.2rem) !important; line-height:1.05 !important; }
/* footer: stack to one clean column (display:block beats grid conflicts) */
.foot__grid{ display:block !important; }
.foot__brand,.foot__col{ display:block !important; margin-bottom:28px !important; }
/* mobile nav menu links readable (were dark-on-dark) */
.mobile-menu a{ color:rgba(255,255,255,.92) !important; }
```
Notes:
- The contact/hero heading may be `.tbn-h1` (or whatever the code block used),
  NOT `.display`. Inspect the actual element; don't assume the class.
- The footer's grid rules can conflict and produce a broken `0px 351px` layout;
  `display:block` is the robust single-column stack.

## 6. Hero (WebGL + responsive)

WebGL cross-origin ("same image every slide" / SecurityError):
```html
<!-- Header Code Injection -->
<script>(function(){
  var d=Object.getOwnPropertyDescriptor(HTMLImageElement.prototype,'src');
  if(d&&d.set)Object.defineProperty(HTMLImageElement.prototype,'src',{configurable:true,get:d.get,
    set:function(v){try{if(typeof v==='string'&&v.indexOf('<your-asset-host>')>=0&&!this.crossOrigin)this.crossOrigin='anonymous';}catch(e){}return d.set.call(this,v);}});
})();</script>
```
Prove the theory:
```js
const f=document.createElement('iframe');f.style.display='none';document.body.appendChild(f);
const gl=f.contentWindow.HTMLCanvasElement.prototype.getContext.call(document.createElement('canvas'),'webgl');
function test(co){return new Promise(r=>{const i=new Image();if(co)i.crossOrigin='anonymous';
  i.onload=()=>{const t=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,t);let e='ok';try{gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,i);}catch(x){e=x.name;}r(e);};
  i.src='https://<host>/img.jpg?'+(co?1:2);});}
// without → "SecurityError", with → "ok"
```

Responsive hero:
- Desktop: wide image, `object-fit:contain`, blurred `.hero-bg` fill, `height:100vh`.
- Mobile: give it its OWN treatment. A wide image contained on a tall phone is a
  tiny strip. Use portrait crops (`hero-N-m.jpg`, e.g. 1080×1350) with
  `object-fit:cover`, blur off, `height:100vh` so it fills the screen:
  ```css
  @media (max-width:760px){
    .hero-bg{display:none !important;}
    .hero-sharp img,.hero-video{object-fit:cover !important;}
    .hero3d{aspect-ratio:auto !important;height:100vh !important;}
  }
  ```
- svh→vh: the desktop `.hero3d{height:100svh}` is dropped by LESS; use `100vh`.

### Where hero images actually live (the swap-target trap)

This one burned hours. **Any image you drop into a Squarespace Code Block /
image field is re-hosted on `images.squarespace-cdn.com/content/<siteid>/<hash>/
name.jpg`** — a hashed URL you don't control. Your repo/Cloudflare copies are a
*different* origin. Only assets you hard-code as absolute URLs in the Code Block
(e.g. a hero `<video>` `src`) load from your host; everything else is on the SQS
CDN.

So a mobile swap that string-replaces the `<img>` src is a landmine:

```js
// BUG: builds .../<hash>/hero-6-m.jpg on the SQUARESPACE CDN, which was never
// uploaded there → 404 on every phone. In the editor it silently no-ops
// (innerWidth>760), so you only see the wide desktop banner zoomed in.
imgs[mi].src = imgs[mi].getAttribute('src').replace(/\.jpg$/, '-m.jpg');

// FIX: rebuild the URL against the host where the -m crops REALLY live, keyed
// off the filename, not the CDN path. That host must send CORS (see below).
var m = imgs[mi].getAttribute('src').match(/hero-(\d+)\.jpg/);
if (m) imgs[mi].src = 'https://your-host.pages.dev/hero-' + m[1] + '-m.jpg';
```

- The cross-origin host needs `Access-Control-Allow-Origin: *` (Cloudflare Pages
  `_headers`: `/*.jpg\n  Access-Control-Allow-Origin: *`) or the WebGL/canvas
  path taints; add `Cache-Control: public, max-age=300, must-revalidate` too so
  re-deployed crops don't stick stale in the browser.
- **You cannot validate an `innerWidth`-gated mobile swap in the editor.** The
  editor preview (and its "Mobile View") runs the page at *desktop* width, so
  the swap never fires there — you see the desktop image. Resize a real browser
  to ≤760px or load the published URL on a phone. Symptom of the unfired/404
  swap: every slide is the wide 3:1 banner zoomed ~3.7× into its dead center
  (e.g. a step-and-repeat sponsor wall instead of the person).
- Crop format for an edge-to-edge mobile hero: **subject-framed 4:5 `cover`
  crops (1080×1350), per-slide gravity** (a person off to one side needs
  `-gravity east/west`, not `center`). A "full frame on a blurred backdrop"
  composite is the WRONG format here — a container taller than 4:5 `cover`-zooms
  it and you lose both the blur bars and the framing. Match the crop aspect to
  the real container aspect.
  ```bash
  magick SRC -resize 1080x1350^ -gravity east -extent 1080x1350 -strip -q 86 hero-6-m.jpg
  ```

## 7. Native Form Block

```css
.form-wrapper .field-list .field,.sqs-block-form .field-list .field{
  background:#131311 !important; border:1px solid rgba(255,255,255,.14) !important; }
.form-wrapper .field-list .field:focus-within{ border-color:#fff !important; }
.form-wrapper .field-list .field input,.form-wrapper .field-list .field textarea{
  border:0 !important; box-shadow:none !important; color:#fff !important; }
/* submit is a <button>, not input[type=submit] */
.form-submit-button,.form-button-wrapper button{
  background:transparent !important; color:#fff !important; border:1px solid #fff !important;
  border-radius:0 !important; text-transform:uppercase !important; letter-spacing:.18em !important; }
```
- Notification email: form block → Storage/Email setting (not CSS).
- Field labels (NAME vs FIRST/LAST NAME) are content, edited in the form editor.

## 8. Fluid-engine layout

- Section too tall / empty gap: the block spans reserved grid rows.
  `footer .fluid-engine{display:block!important;height:auto!important;min-height:0!important}`
  + `footer .fe-block{position:relative!important;inset:auto!important;height:auto!important;grid-row:auto!important}`.
- The page-header "move things up" asks are just section padding — reduce the
  `.section` / `.section--tight` / `.content-wrapper` padding on that page
  (scope by the page's `body#collection-<id>` or a `:has()` selector on a
  page-unique element, e.g. `.section:has(.newslist)`).

## 9. Verification recipes

Always inspect INSIDE the editor preview iframe:
```js
const f=[...document.querySelectorAll('iframe')].find(x=>{try{return x.contentDocument&&x.contentDocument.querySelector('<sentinel>')}catch(e){return false}});
const d=f.contentDocument,w=f.contentWindow;
```
Computed-style parity diff (report the count of mismatches, aim for 0):
```js
const props=['fontSize','fontWeight','fontFamily','textTransform','lineHeight','letterSpacing','color'];
function m(el){const c=getComputedStyle(el);return Object.fromEntries(props.map(p=>[p,c[p]]));}
// compare m(squarespaceEl) vs m(referenceEl)
```
"Computed style says visible but nothing paints" → red-on-yellow test:
```js
el.style.setProperty('color','#f00','important');
el.style.setProperty('background','#ff0','important');
// paints? then it renders — a covering sibling or inherited color is the real bug.
```
Horizontal-overflow hunt at mobile width:
```js
[...d.querySelectorAll('*')].filter(e=>e.getBoundingClientRect().width>w.innerWidth+2)
  .sort((a,b)=>b.getBoundingClientRect().width-a.getBoundingClientRect().width).slice(0,5);
```

## 10. The save ritual (Custom CSS AND Code Injection)

1. `cm.setValue(newValue)` (or paste).
2. Click into visible code, real keystroke (`/*x*/` on a code line) → marks dirty.
3. Click Save.
4. Navigate away and back; re-read the persisted value and confirm a marker
   string is present and the length grew. Never trust the unsaved buffer.

If it didn't persist, the keystroke didn't land on the CodeMirror (clicked empty
area) or the field wasn't the dirty one — repeat on an actual code line.

## 11. Quick symptom → cause index

| Symptom | Cause / fix |
|---|---|
| Pasted page renders unstyled | `<style>` stripped from Code Block → move CSS to Custom CSS |
| Whole site styling collapses | `*/` inside a comment killed `:root`; or a rule error from unescaped LESS `saturate()` |
| Blurred backdrop is flat black | one-arg `saturate()`/filter errored → `~"..."` escape |
| Hero collapses to 600px | LESS dropped `100svh` → use `100vh` |
| White/blank hero or page | white `div.section-border` overlay → transparent it |
| Heading invisible (dark on dark) | inheriting section `color` → set explicitly |
| Heading/paragraph invisible in code block | `.preFade` opacity:0 → `.preFade{opacity:1!important}` |
| Nav is a black bar on inner pages | body padding strip shows plain bg → put orbs on `body` fixed |
| Two navs | native `#header` + injected nav → hide `#header` |
| Reveal content never appears | source JS reveal not running → CSS `@keyframes` failsafe |
| Footer section huge & empty | fluid-engine reserved rows → `display:block` collapse |
| Footer social icons missing | injected footer lacked them → rebuild footer via Code Injection |
| Carousel: same image every slide | WebGL cross-origin taint → `crossOrigin='anonymous'` shim + CORS |
| All of mobile giant/broken | horizontal overflow → Safari zoom-out → `overflow-x:hidden` + clip wide el |
| Mobile heading enormous | had no mobile size (wrong class assumed) → clamp the ACTUAL class |
| Mobile hero tiny strip / purple edges | desktop contain on tall screen → mobile portrait crop + cover |
| Mobile hero every slide zoomed into its center / wrong pan | `-m.jpg` swap string-replaced a Squarespace-CDN src → 404; point swap at the real cross-origin host (see §6 swap-target trap), use per-slide gravity crops |
| Changed the hero image but nothing updated | you edited a repo/Cloudflare copy; the hero loads the SQS-CDN upload (or vice-versa) → confirm the actual `src` host first (`curl` the published page, grep image URLs) |
| Re-deployed images still show old | long/default CDN+browser cache → set `Cache-Control: max-age=300, must-revalidate` on the host and hard-refresh |
| Mobile menu links unreadable | dark-on-dark → set link color white |
| Form submit is orange pill | it's a `<button class="form-submit-button">`, not input[type=submit] |
| Form input bg won't change | inputs refuse background → style the `.field` wrapper |
| Save reverts silently | programmatic setValue not dirty → real keystroke + verify on reload |
