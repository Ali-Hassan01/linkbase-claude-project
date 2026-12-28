# Linkbase UI

Components, layout patterns and accessibility for building Linkbase in Next.js and Tailwind. Set up the theme in [design-system.md](./design-system.md) first; the class names here depend on it.

**How to read this file**

- Variants, sizes and states come from the Linkbase design system.
- **TBD** means the system doesn't define it. Ask design before choosing a value.
- The code blocks translate the system's component CSS into Tailwind 4. They show the look and structure, not finished features.
- Shorter samples leave out imports: `Link` comes from `next/link`, `Button` from `components/button.tsx`, and icons (`LinkIcon`, `Share`, `EllipsisVertical`) from `lucide-react`.

## Contents

- [States at a glance](#states-at-a-glance)
- Shared: [Icon](#icon) · [Button](#button) · [IconButton](#iconbutton) · [TextField](#textfield) · [Toggle](#toggle) · [Tabs](#tabs) · [Avatar](#avatar)
- App: [PromoBar](#promobar) · [NavRail](#navrail) · [UrlPill](#urlpill) · [LinkCard](#linkcard) · [ToolStack](#toolstack)
- Profile: [ProfileLink](#profilelink) · [ProfilePage](#profilepage)
- Marketing: [SiteHeader](#siteheader) · [ClaimForm](#claimform) · [ColorBand](#colorband) · [FeatureCard](#featurecard) · [StatTile](#stattile) · [FaqList](#faqlist) · [SiteFooter](#sitefooter)
- [Layout patterns](#layout-patterns)
- [Accessibility](#accessibility)
- [Voice](#voice)
- [Open items](#open-items)

## States at a glance

| Component   | Default      | Focus       | Selected / on / open | Hover | Pressed | Disabled | Loading | Error |
| ----------- | ------------ | ----------- | -------------------- | ----- | ------- | -------- | ------- | ----- |
| Button      | Yes          | Yes         | n/a                  | TBD   | TBD     | TBD      | TBD     | n/a   |
| IconButton  | Yes          | Yes         | n/a                  | TBD   | TBD     | TBD      | TBD     | n/a   |
| TextField   | Yes          | Yes         | n/a                  | TBD   | n/a     | TBD      | TBD     | TBD   |
| Toggle      | Yes (off)    | Yes         | Yes (on)             | TBD   | TBD     | TBD      | TBD     | TBD   |
| Tabs        | Yes          | Yes         | Yes                  | TBD   | TBD     | TBD      | n/a     | n/a   |
| NavRail     | Yes          | Yes         | Yes                  | TBD   | TBD     | TBD      | n/a     | n/a   |
| LinkCard    | Yes          | On its menu | TBD                  | TBD   | TBD     | TBD      | TBD     | TBD   |
| ProfileLink | Yes          | Yes         | n/a                  | TBD   | TBD     | n/a      | n/a     | n/a   |
| FaqList     | Yes (closed) | Yes         | Yes (open)           | TBD   | TBD     | n/a      | n/a     | n/a   |

**Focus** is the same everywhere: a solid 2px ring, 2px away.

```tsx
// Light and bright grounds
"focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus";

// On primary, blue, maroon, navy and purple
"focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus-on-dark";
```

## Shared components

### Icon

[Lucide](https://lucide.dev) line icons from `lucide-react`: 2px stroke, in the current text color. Lucide is a stand-in for an icon set that wasn't supplied.

| Where                | Size     |
| -------------------- | -------- |
| Small buttons        | 16       |
| Controls             | 18 to 20 |
| Profile social icons | 22       |

- Service marks (Instagram, YouTube, X) come from Simple Icons. Use them only on links to that service.
- Icons are decorative by default: `aria-hidden="true"`. The control around them carries the label.

```tsx
import { Share } from "lucide-react";

<Share size={20} strokeWidth={2} aria-hidden="true" />;
```

### Button

Full pills everywhere, except "Log in" (`neutral`) and the onboarding button (`form`).

| Variant             | Fill           | Label                      | Outline         | Use                                     |
| ------------------- | -------------- | -------------------------- | --------------- | --------------------------------------- |
| `primary` (default) | `primary`      | `on-primary`               | None            | The one main action in an app view      |
| `secondary`         | `control`      | `text`                     | None            | Beside `primary`                        |
| `outline`           | `surface`      | `black`                    | 1px `line-warm` | Onboarding steps, with `size="form"`    |
| `upgrade`           | `ink`          | `green-tint`, `green` icon | 1px `green`     | Paid plan only                          |
| `forest`            | `forest`       | `on-primary`               | None            | On `lime`                               |
| `lime`              | `lime`         | `ink`                      | None            | On `blue` and `purple`; footer          |
| `pink`              | `pink`         | `ink`                      | None            | On `maroon`, `sage` and `surface-paper` |
| `ink`               | `ink`          | `on-primary`               | None            | "Sign up" in the site header            |
| `neutral`           | `control-warm` | `ink`                      | None            | "Log in". 8px corners, never a pill     |

| Size           | Height | Side padding | Text        | Notes                  |
| -------------- | ------ | ------------ | ----------- | ---------------------- |
| `xs`           | 28px   | 12px         | `label`     | Used in PromoBar       |
| `sm`           | 40px   | 16px         | `label`     |                        |
| `md` (default) | 44px   | 24px         | `label`     |                        |
| `form`         | 48px   | 24px         | `label-lg`  | 12px corners           |
| `site`         | 60px   | 26px         | `label-lg`  | Site header and footer |
| `lg`           | 60px   | 40px         | `button-lg` | At least 240px wide    |

```tsx
// components/button.tsx
import type { ButtonHTMLAttributes } from "react";

const variants = {
  primary: "bg-primary text-on-primary",
  secondary: "bg-control text-text",
  outline: "bg-surface text-black inset-ring inset-ring-line-warm",
  upgrade:
    "bg-ink text-green-tint inset-ring inset-ring-green [&_svg]:fill-green [&_svg]:text-green",
  forest: "bg-forest text-on-primary",
  lime: "bg-lime text-ink",
  pink: "bg-pink text-ink",
  ink: "bg-ink text-on-primary",
  neutral: "bg-control-warm text-ink",
};

const sizes = {
  xs: "h-7 px-3 text-label",
  sm: "h-10 px-4 text-label",
  md: "h-11 px-6 text-label",
  form: "h-12 px-6 text-label-lg",
  site: "h-15 px-6.5 text-label-lg",
  lg: "h-15 min-w-60 px-10 text-button-lg",
};

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: keyof typeof variants;
  size?: keyof typeof sizes;
  onDark?: boolean; // use on primary, blue, maroon, navy and purple grounds
};

export function Button({
  variant = "primary",
  size = "md",
  onDark = false,
  type = "button",
  className = "",
  ...props
}: ButtonProps) {
  const radius =
    variant === "neutral"
      ? "rounded-sm"
      : size === "form"
        ? "rounded-md"
        : "rounded-full";
  const ring = onDark
    ? "focus-visible:outline-focus-on-dark"
    : "focus-visible:outline-focus";

  return (
    <button
      type={type}
      className={`inline-flex cursor-pointer items-center justify-center gap-2 whitespace-nowrap focus-visible:outline-2 focus-visible:outline-offset-2 ${ring} ${radius} ${variants[variant]} ${sizes[size]} ${className}`}
      {...props}
    />
  );
}
```

- Icon first, then label. Icons are 18px, or 20px in `lg`.
- The label is sentence case and starts with a verb.
- If it goes somewhere, render a link (`next/link`) with the same classes, not a button.
- Hover, pressed, disabled and loading: **TBD**.

### IconButton

One icon that acts. `label` is required.

| Variant           | Box  | Corners | Ground                 | Icon              | Use                                          |
| ----------------- | ---- | ------- | ---------------------- | ----------------- | -------------------------------------------- |
| `round` (default) | 32px | Full    | `control`              | 16px `text`       | Editor panel header                          |
| `soft`            | 40px | 16px    | `surface`              | 20px `black`      | Top corners of a profile                     |
| `square`          | 48px | 8px     | None, 1px `ink` border | 20px `ink`        | Previous and next                            |
| `tool`            | 40px | 12px    | None                   | 20px `text`       | Inside ToolStack                             |
| `plain`           | 32px | Full    | None                   | 16px `text-muted` | Three-dot menu (`icon-muted` on the profile) |

```tsx
<button
  type="button"
  aria-label="Share this page"
  className="grid size-10 place-items-center rounded-lg bg-surface text-black focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus"
>
  <Share size={20} aria-hidden="true" />
</button>
```

### TextField

One line of text with an optional fixed prefix.

| Variant        | Height | Fill            | Width                                | Use            |
| -------------- | ------ | --------------- | ------------------------------------ | -------------- |
| Default        | 48px   | `surface-field` | Fills its container                  | On white       |
| `tone="white"` | 60px   | `surface`       | 290px; full width at 700px and below | On color bands |

| Part                  | Style                                        |
| --------------------- | -------------------------------------------- |
| Text                  | `body`, `black`                              |
| Prefix                | `body`, `text-muted-warm`                    |
| Corners, padding, gap | 8px, 16px sides, 4px between prefix and text |
| Placeholder color     | **TBD**                                      |
| Help and error text   | **TBD**                                      |

```tsx
<label className="flex h-12 cursor-text items-center gap-1 rounded-sm bg-surface-field px-4 text-body text-text-muted-warm focus-within:outline-2 focus-within:outline-offset-2 focus-within:outline-focus">
  <span>linkbase/</span>
  <input
    aria-label="Username"
    name="username"
    autoComplete="off"
    spellCheck={false}
    className="h-full min-w-0 flex-1 bg-transparent text-black outline-none"
  />
</label>
```

- The ring goes around the whole field, not the input.
- The system's label is read aloud but not shown. Whether to show a visible label is **TBD**.

### Toggle

Turns a setting on or off right away.

| State | Track        | Knob              |
| ----- | ------------ | ----------------- |
| Off   | `icon-muted` | Left              |
| On    | `switch-on`  | 12px to the right |

Track 32 × 20px. Knob 16px, `on-primary`, 2px from the edge. The off look isn't in the source screenshots; the system chose it.

```tsx
"use client";

type ToggleProps = {
  label: string;
  checked: boolean;
  onChange: (on: boolean) => void;
};

export function Toggle({ label, checked, onChange }: ToggleProps) {
  return (
    <button
      type="button"
      role="switch"
      aria-checked={checked}
      aria-label={label}
      onClick={() => onChange(!checked)}
      className={`relative h-5 w-8 shrink-0 cursor-pointer rounded-full focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus ${checked ? "bg-switch-on" : "bg-icon-muted"}`}
    >
      <span
        className={`absolute top-0.5 left-0.5 size-4 rounded-full bg-on-primary transition-transform duration-150 ease-[ease] motion-reduce:transition-none ${checked ? "translate-x-3" : ""}`}
      />
    </button>
  );
}
```

### Tabs

Switches views inside one panel. Items are short nouns.

| State    | Text                     | Underline                       |
| -------- | ------------------------ | ------------------------------- |
| Idle     | `label-lg`, `text-muted` | None                            |
| Selected | `label-lg`, `text`       | 2px `text`, as wide as the word |

- 16px between tabs, 8px from the word to the underline.
- Roles: `tablist` and `tab`, with `aria-selected`. Only the selected tab has `tabIndex={0}`; the rest have `-1`.
- Left and Right arrow keys move, select and wrap around.
- The system's version has no `tabpanel`. Add one and link it with `aria-controls` and `aria-labelledby`.

### Avatar

Always a circle.

| Size           | Pixels | Class     | Use            |
| -------------- | ------ | --------- | -------------- |
| `md` (default) | 64     | `size-16` | Editor         |
| `lg`           | 96     | `size-24` | Public profile |

| State                   | Look                                                             |
| ----------------------- | ---------------------------------------------------------------- |
| Photo                   | Cropped to fill (`object-cover`), with `alt` text                |
| No photo                | `surface-field` figure on `avatar-empty`, labeled "No photo yet" |
| Loading, failed to load | **TBD**                                                          |

## App components

### PromoBar

A full-width dark strip above the app that offers the paid plan. One at a time.

| Part     | Style                                                                                 |
| -------- | ------------------------------------------------------------------------------------- |
| Bar      | `primary`, at least 56px high, padding 12px by 16px, content centered with a 12px gap |
| Sentence | `label`, `on-primary`, one short sentence                                             |
| Action   | Button `upgrade`, `xs`, with the Lucide `Zap` icon                                    |
| Focus    | `focus-on-dark`                                                                       |
| Dismiss  | **TBD**                                                                               |

The white app shell sits below it with 16px top corners (`rounded-t-lg`).

### NavRail

The editor's main navigation, down the left edge.

| State   | Disc                                      | Icon              | Label                 |
| ------- | ----------------------------------------- | ----------------- | --------------------- |
| Idle    | 44px `control`                            | 18px `text-muted` | `micro`, `text-muted` |
| Current | 44px `primary` with a second ring outside | 18px `on-primary` | `micro`, `text`       |

24px between items, 6px from disc to label, each item at least 52px wide.

```tsx
<nav aria-label="Editor" className="inline-flex flex-col gap-6">
  <Link
    href="/links"
    aria-current="page"
    className="flex min-w-13 flex-col items-center gap-1.5 text-text focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus"
  >
    <span className="grid size-11 place-items-center rounded-full bg-primary text-on-primary ring-2 ring-primary ring-offset-2 ring-offset-surface">
      <LinkIcon size={18} aria-hidden="true" />
    </span>
    <span className="text-micro">Links</span>
  </Link>
</nav>
```

- Labels are 10px, so never drop the icon.
- Use links if each item is its own route. The system's version uses buttons.
- The item list and its small-screen form are **TBD**.

### UrlPill

Shows the page address, centered at the top of the editor.

| Part                                | Style                                                                       |
| ----------------------------------- | --------------------------------------------------------------------------- |
| Pill                                | 40px high, `control`, full pill, 16px left and 12px right padding, 12px gap |
| Icon                                | `Link`, 16px                                                                |
| Address                             | `label`, `text`, without `https://`                                         |
| Share button                        | 24px circle with a 16px `Share` icon, `aria-label="Share"`                  |
| Copied confirmation, long addresses | **TBD**                                                                     |

### LinkCard

One link in the editor list.

| Part       | Style                                                                           |
| ---------- | ------------------------------------------------------------------------------- |
| Card       | `surface`, 1px `line`, 24px corners, 16px padding, 16px gap, at least 74px high |
| Thumbnail  | 40px box, 1px `line`, 12px corners, 2px padding; picture inside has 9px corners |
| No picture | 18px icon on `control` (default `Link`)                                         |
| Title      | `label`, `text`, one line, cut with an ellipsis                                 |
| Details    | `caption`, `text-muted`: clicks, bullet, bare domain                            |
| Menu       | IconButton `plain`, `EllipsisVertical`, labeled "Options for [title]"           |

```tsx
<div className="flex min-h-[74px] items-center gap-4 rounded-xl border border-line bg-surface p-4">
  <span className="size-10 shrink-0 overflow-hidden rounded-md border border-line p-0.5">
    <span className="grid size-full place-items-center rounded-[9px] bg-control text-text">
      <LinkIcon size={18} aria-hidden="true" />
    </span>
  </span>
  <div className="min-w-0 flex-1">
    <div className="truncate text-label text-text">Coding courses</div>
    <div className="truncate text-caption text-text-muted">
      1 click{" "}
      <span aria-hidden="true" className="opacity-50">
        •
      </span>{" "}
      udemy.com
    </div>
  </div>
  <button
    type="button"
    aria-label="Options for Coding courses"
    className="grid size-8 shrink-0 place-items-center rounded-full text-text-muted focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus"
  >
    <EllipsisVertical size={16} aria-hidden="true" />
  </button>
</div>
```

- Stack cards 16px apart.
- Say "1 click" for one and "clicks" for any other number.
- **TBD:** what the menu holds, hidden links, reordering, editing, removing and the empty list.

### ToolStack

A floating column of tools outside the preview's right edge. Two or three at most.

| Part                  | Style                                                |
| --------------------- | ---------------------------------------------------- |
| Stack                 | `surface`, 16px corners, 4px padding, `shadow-tools` |
| Tools                 | IconButton `tool`                                    |
| Role                  | `toolbar`, `aria-label="Preview tools"`              |
| Small-screen position | **TBD**                                              |

## Profile components

### ProfileLink

A link as visitors see it.

| Variant  | Look                                                                                                            |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| Default  | `surface`, 16px corners, at least 64px high, centered `label-lg` in `black`, padding 12px by 40px               |
| Featured | A picture above the title: full width, ratio 1.76, 8px corners, 12px padding and gap. Feature one link, not all |

The share menu is an IconButton `plain` in `icon-muted`, 8px from the right edge, labeled "Share [title]". It shares that one link. In the featured variant it sits at the bottom, beside the title.

```tsx
<div className="relative rounded-lg bg-surface text-black">
  <a
    href="https://example.com"
    className="flex min-h-16 items-center justify-center rounded-lg px-10 py-3 text-center text-label-lg focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus"
  >
    Newsletter
  </a>
  <button
    type="button"
    aria-label="Share Newsletter"
    className="absolute top-1/2 right-2 grid size-8 -translate-y-1/2 place-items-center rounded-full text-icon-muted focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus"
  >
    <EllipsisVertical size={16} aria-hidden="true" />
  </button>
</div>
```

Keep the button beside the link, not inside it.

### ProfilePage

The public page, and the phone preview in the editor.

| Order | Part                    | Style                                                                                           |
| ----- | ----------------------- | ----------------------------------------------------------------------------------------------- |
| 1     | Top row                 | Two IconButtons `soft`: "Linkbase home" on the left, "Share this page" on the right; 32px below |
| 2     | Avatar                  | `lg`                                                                                            |
| 3     | Name                    | `h1`, `title` at weight 600, 16px above                                                         |
| 4     | Social icons (optional) | 22px icons in 32px boxes, 12px apart, 12px above. Each needs a label                            |
| 5     | Links                   | ProfileLinks 14px apart, 28px above                                                             |
| 6     | Join pill (optional)    | 48px high, `surface`, `label-lg`, 24px side padding, `shadow-pill`, 72px above                  |
| 7     | Legal line (optional)   | `micro` links separated by bullets, 28px above                                                  |

| Where                                        | Behavior                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| Desktop                                      | Sheet up to 580px wide on `surface-backdrop`, 28px side padding           |
| Phone                                        | Fills the screen                                                          |
| Editor preview                               | The same component, scaled down, with a `line` outline and `shadow-panel` |
| Bio, custom themes, page not found, no links | **TBD**                                                                   |

> **Conflict to settle:** the component note says the desktop sheet has rounded _top_ corners. Its CSS rounds all four, at 24px.

No marketing colors here. The page belongs to its owner.

## Marketing components

"Small" below means 700px and under (`max-site:`).

### SiteHeader

A white pill floating on the hero band, 72px from the page sides.

| Part                                      | Default                                                                  | Small                                      |
| ----------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------ |
| Bar                                       | 90px high, `surface`, `ink`, full pill, 44px left and 14px right padding | 68px high, 24px left and 8px right padding |
| Wordmark                                  | 24px, weight 900, -0.03em, links home                                    | Same                                       |
| Links                                     | 15px, weight 500, 32px apart, 40px after the wordmark                    | Hidden                                     |
| "Log in"                                  | Button `neutral`, `site`                                                 | Hidden                                     |
| "Sign up free"                            | Button `ink`, `site`                                                     | 52px high                                  |
| Mobile menu, scrolled state, current page | **TBD**                                                                  | **TBD**                                    |

Hiding the links and "Log in" on small screens leaves no way to reach them. Settle the mobile menu before launch.

### ClaimForm

Username field and button in one line. Use it in the hero and the closing band only.

| Part                                | Default                                            | Small                   |
| ----------------------------------- | -------------------------------------------------- | ----------------------- |
| Field                               | TextField `tone="white"`, prefix `linkbase/`       | Full width              |
| Button                              | Button `lg`: `lime` by default, `forest` on `lime` | Full width, wraps below |
| Gap                                 | 8px                                                | 8px                     |
| Taken, invalid, submitting, success | **TBD**                                            | **TBD**                 |

`linkbase/` is a placeholder. The real domain is **TBD**.

### ColorBand

A full-width block of one color that makes one point. A marketing page is a stack of these.

| Tone     | Ground             | Headline                                | Copy              | Button   | Focus ring      |
| -------- | ------------------ | --------------------------------------- | ----------------- | -------- | --------------- |
| `lime`   | `bg-lime`          | `text-forest`                           | `text-forest`     | `forest` | `focus`         |
| `blue`   | `bg-blue`          | `text-lime`                             | `text-on-primary` | `lime`   | `focus-on-dark` |
| `maroon` | `bg-maroon`        | `text-pink`                             | `text-on-primary` | `pink`   | `focus-on-dark` |
| `sage`   | `bg-sage`          | `text-ink`                              | `text-ink`        | `pink`   | `focus`         |
| `paper`  | `bg-surface-paper` | `text-ink`, one word may be `text-blue` | `text-ink`        | `pink`   | `focus`         |
| `purple` | `bg-purple`        | `text-pink`                             | `text-on-primary` | `lime`   | `focus-on-dark` |

| Property   | Default                                          | Small                   |
| ---------- | ------------------------------------------------ | ----------------------- |
| Padding    | 72px                                             | 40px by 24px            |
| Headline   | `display-lg`; `display-xl` for the one hero      | 40px; 52px for the hero |
| Copy       | `body-lg`, up to 620px wide, 16px above          | Same                    |
| Action     | 24px above                                       | Same                    |
| With media | Two equal columns, 72px gap, each at least 380px | One column              |

```tsx
<section className="grid grid-cols-[repeat(auto-fit,minmax(min(100%,380px),1fr))] items-center gap-18 bg-blue p-18 text-on-primary max-site:px-6 max-site:py-10">
  <div>
    <h2 className="text-display-lg text-balance text-lime max-site:text-[40px] max-site:leading-[40px]">
      Make it look like you
    </h2>
    <p className="mt-4 max-w-[620px] text-body-lg">
      Pick your colors, photo and layout.
    </p>
    <Button variant="lime" size="lg" onDark className="mt-6">
      Get started for free
    </Button>
  </div>
  <div>{/* media */}</div>
</section>
```

- Don't mix rows of the table, and don't put two bands of the same tone together.
- Swap the side the text sits on as you go down the page.
- One hero per page, with the page's only `h1`.
- `align="center"` centers a band that has no media.

### FeatureCard

A large picture area above a short caption.

| Tone   | Ground | Caption      |
| ------ | ------ | ------------ |
| `pink` | `pink` | `ink`        |
| `lime` | `lime` | `ink`        |
| `navy` | `navy` | `on-primary` |

- At least 432px high, 40px padding, 32px corners, 40px between art and caption.
- Caption is an `h3` in `title-lg`, two lines at most.
- Lay out on `surface-paper` with 16px gaps: two stacked cards beside one tall one. Small-screen grid: **TBD**.
- Art may tilt and overlap. The card never does.

### StatTile

One number and its name. Marketing illustration only.

| Tone      | Ground    | Text         |
| --------- | --------- | ------------ |
| `olive`   | `olive`   | `lime`       |
| `pink`    | `pink`    | `navy`       |
| `magenta` | `magenta` | `on-primary` |
| `navy`    | `navy`    | `on-primary` |

- At least 206px high, 24px padding, 32px corners, centered.
- Number in `stat`. Label at 16 / 24, weight 700.
- `wide` puts the art beside the number with a 40px gap. Lay out as wide + narrow, then narrow + wide.
- Labels on `olive` (3.4:1) and `magenta` (4.4:1) are below 4.5:1, so don't use these tiles for real figures in the app.

### FaqList

Questions on the `maroon` band. One open at a time.

| Property         | Closed                                   | Open                                    | Small              |
| ---------------- | ---------------------------------------- | --------------------------------------- | ------------------ |
| Row              | `maroon-deep`, `pink` text, 32px corners | Same                                    | Same               |
| Height           | At least 140px                           | Fits its content                        | At least 88px      |
| Side padding     | 52px                                     | 52px                                    | 24px               |
| Vertical padding | 24px                                     | 52px above, 12px below the question     | See the note below |
| Arrow            | `ChevronDown`, 20px                      | Turned 180°, no transition              | Same               |
| Answer           | Hidden                                   | `body-lg`, up to 760px wide, 52px below | 24px below         |

Rows are 12px apart. On small screens the CSS doesn't change the open row's 52px top padding; check that with design.

```tsx
"use client";
import { useId, useState } from "react";
import { ChevronDown } from "lucide-react";

type Item = { question: string; answer: string };

export function FaqList({ items }: { items: Item[] }) {
  const [open, setOpen] = useState(-1);
  const id = useId();

  return (
    <div className="grid gap-3">
      {items.map((item, i) => {
        const isOpen = open === i;
        return (
          <div
            key={item.question}
            className="rounded-2xl bg-maroon-deep text-pink"
          >
            <button
              type="button"
              aria-expanded={isOpen}
              aria-controls={`${id}-${i}`}
              onClick={() => setOpen(isOpen ? -1 : i)}
              className={`flex w-full cursor-pointer items-center justify-between gap-6 rounded-2xl px-13 text-left text-question focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-focus-on-dark max-site:px-6 ${isOpen ? "pt-13 pb-3" : "min-h-35 py-6 max-site:min-h-22"}`}
            >
              <span>{item.question}</span>
              <ChevronDown
                size={20}
                aria-hidden="true"
                className={`shrink-0 ${isOpen ? "rotate-180" : ""}`}
              />
            </button>
            <p
              id={`${id}-${i}`}
              hidden={!isOpen}
              className="max-w-[760px] px-13 pb-13 text-body-lg max-site:px-6 max-site:pb-6"
            >
              {item.answer}
            </p>
          </div>
        );
      })}
    </div>
  );
}
```

### SiteFooter

The white card that closes every marketing page, on the `purple` band and 72px from the page sides.

| Part         | Default                                                                              | Small                |
| ------------ | ------------------------------------------------------------------------------------ | -------------------- |
| Card         | `surface`, 16px corners, 64px padding                                                | 32px by 24px padding |
| Columns      | Fit to width, each at least 160px, 40px gap                                          | Same rule            |
| Column title | `h3`, 24 / 32, weight 600, `ink`, 24px below                                         | Same                 |
| Links        | 14 / 20, weight 400, `text-muted-warm`, 15px apart                                   | Same                 |
| Actions      | "Log in" (`neutral`, `site`) and "Get started for free" (`lime`, `site`), 40px above | Wraps                |
| Social links | 64px `ink` circles with 20px `on-primary` icons                                      | Same                 |

## Layout patterns

### Editor

```text
┌──────────────────────────────────────────────┐
│ PromoBar (primary)                           │
├──────┬────────────────────────┬──────────────┤
│      │        UrlPill         │              │
│ Nav  │  Panel                 │ Phone        │
│ Rail │  title, Tabs, buttons  │ preview  [T] │
│      │  LinkCards             │              │
└──────┴────────────────────────┴──────────────┘
[T] = ToolStack
```

| Part                                        | Style                                                             |
| ------------------------------------------- | ----------------------------------------------------------------- |
| Shell                                       | `surface`, 16px top corners, below the promo bar                  |
| Panel                                       | `surface`, 1px `line`, 24px corners, 40px padding, `shadow-panel` |
| Panel spacing                               | 32px between groups, 16px between link cards                      |
| Preview                                     | ProfilePage scaled down, 24px corners, 1px `line`, `shadow-panel` |
| Column widths, scrolling, tablet and mobile | **TBD**                                                           |

### Onboarding

| Part                                               | Style                                                 |
| -------------------------------------------------- | ----------------------------------------------------- |
| Split                                              | Two equal halves                                      |
| Left                                               | One step, centered on `surface`                       |
| Title                                              | `display-md`, `black`                                 |
| Helper copy                                        | `body`, `text-muted-warm`                             |
| Controls                                           | TextField default (48px) and Button `outline`, `form` |
| Right                                              | `ochre` panel with overlapping, tilted cards          |
| Number of steps, progress, back, tablet and mobile | **TBD**                                               |

### Public profile

One centered column: avatar, name, social icons, links. See [ProfilePage](#profilepage).

### Marketing page

1. SiteHeader floats on the first band.
2. `lime` hero with `display-xl` and ClaimForm.
3. More bands, with text and art swapping sides and a `paper` stretch between runs of color.
4. `maroon` band with FaqList.
5. `purple` closing band with ClaimForm and SiteFooter.

Side margins are 72px at 1440px, and the header and footer line up with them. Text blocks stay straight; only art tilts, skews or overlaps.

### Responsive proposals from the canvas

The Linkbase design canvas shows all four pages at 1440, 834 and 390px. **These are proposals from the mockups, not part of the system.** Treat each as TBD until design confirms it.

| Page       | Mockup behavior                                                                                                                                                      | Changes at (container width) |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Editor     | Three columns on desktop and tablet with the preview on the right. On mobile, nav moves to the top and the preview sits below the panel, with a "See preview" button | 720px and 1100px             |
| Onboarding | Halves stack, with the art below the form                                                                                                                            | About 960px                  |
| Profile    | The sheet appears on `surface-backdrop`                                                                                                                              | 960px                        |
| Marketing  | Hero and FAQ columns stack as space runs out; type scales smoothly                                                                                                   | No fixed width               |

The mockups also differ from the system in places. **Where they disagree, this file is right** unless design says otherwise.

| Item              | System                                     | Mockup                                                              |
| ----------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| Toggle            | 32 × 20px                                  | 44 × 26px in a 60 × 44px touch area                                 |
| LinkCard          | Thumbnail, title, details, three-dot menu  | Drag handle, inline editing, toggle and remove button; no thumbnail |
| ProfileLink       | Centered title and share menu              | Centered title with an icon on the left; no share menu              |
| Profile           | No bio                                     | One-line bio under the name                                         |
| UrlPill           | 40px, in the panel area, with a share icon | 44px, above the preview, with a "Copy" button                       |
| SiteHeader        | 90px, with links and "Sign up free"        | 72px, with "Log in" only                                            |
| FAQ rows          | At least 140px high                        | 80px high                                                           |
| Closing band      | ClaimForm                                  | One button                                                          |
| Onboarding button | Always `outline`                           | Changes to `primary` when the username is available                 |
| Upgrade button    | 28px                                       | 44px                                                                |

## Accessibility

**Defined by the system**

- Every control shows the focus ring when reached by keyboard. Never remove it without replacing it.
- Icon-only buttons always have a label.
- Motion is limited to the toggle and stops when the person asks for reduced motion.
- `icon-muted` is for icons, never words.
- `micro` (10px) is never used for anything a person must read.
- `lime` on `blue`, `lime` on `olive` and white on `magenta` are for large text only. See [Contrast](./design-system.md#contrast).

**Roles and keyboard**

| Component      | Semantics                                         | Keys                                                                   |
| -------------- | ------------------------------------------------- | ---------------------------------------------------------------------- |
| Toggle         | `button` with `role="switch"`, `aria-checked`     | Space, Enter                                                           |
| Tabs           | `tablist`, `tab`, `aria-selected`; add `tabpanel` | Left and Right arrows                                                  |
| NavRail        | `nav` with a label; `aria-current="page"`         | Tab, Enter                                                             |
| FaqList        | `button` with `aria-expanded`, `aria-controls`    | Space, Enter                                                           |
| ToolStack      | `toolbar` with a label                            | Tab in the system's version. Arrow keys are the usual pattern: **TBD** |
| TextField      | `input` with a label                              | Standard                                                               |
| Three-dot menu | **TBD**                                           | **TBD**                                                                |

**Risks to raise with design**

| Issue                                      | Detail                                                                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Small targets                              | Toggle is 32 × 20px. WCAG 2.2 AA asks for 24 × 24px, or enough space around the control. No minimum is defined: **TBD**        |
| Onboarding button edge                     | `line-warm` on white is 1.31:1, so the edge is hard to see. The label itself is clear                                          |
| Focus on `forest`, `ink` and `maroon-deep` | The system names no ring for `forest` or `ink` grounds. FaqList uses `focus-on-dark` on `maroon-deep`                          |
| Status messages                            | No error or success look. When defined, don't rely on color alone, and announce changes with `role="status"` or `role="alert"` |

## Voice

- Write to "you" in short, plain, upbeat sentences.
- Sentence case everywhere. One exclamation mark per page at most. No emoji.
- Start buttons with a verb: "Claim your page". Editor buttons can be one word: "Add".
- Headlines say what the person gets: "See what gets clicked".
- Never use Linktree's name, wordmark or star mark in the product.

## Open items

| Area               | TBD                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| All components     | Hover, pressed, disabled and loading looks                                                      |
| Forms              | Error, success, help text, visible labels, placeholder color, username rules                    |
| Missing components | Menu, dialog, toast, tooltip, select, checkbox, radio, textarea, table, empty state, skeleton   |
| Editor             | Menu contents, reordering, hiding, editing and removing links; column widths; tablet and mobile |
| Pages not designed | Log in, design, analytics, settings, upgrade, page not found                                    |
| Marketing          | Mobile menu, announcement strip component (only its color is defined)                           |
| Brand              | Logo, domain, final typeface and icons                                                          |
