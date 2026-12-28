# Linkbase design system

Foundations for building Linkbase in Next.js and Tailwind: color, type, spacing, radius, shadows, breakpoints and motion. Components and layouts are in [ui.md](./ui.md).

**How to read this file**

- Values come from the Linkbase design system (tokens, component CSS and notes).
- **TBD** means the system doesn't define it. Ask design before choosing a value. All of them are listed in [Open items](#open-items).
- Class names assume **Tailwind 4** and the setup below.
- Pixel values assume a 16px root font size.

## Two moods

Decide which one a screen belongs to before styling it, and don't mix them.

| Mood | Screens | Look |
| --- | --- | --- |
| Quiet | App, onboarding form, public profile | White and cool gray, near-black actions, no brand color |
| Loud | Marketing site | Full-width bands of flat, clashing color with very heavy headlines |

Colors are always flat. No gradients.

## Setup

### Font

```tsx
// app/layout.tsx
import { Schibsted_Grotesk } from "next/font/google";
import "./globals.css";

const font = Schibsted_Grotesk({
  subsets: ["latin", "latin-ext"],
  variable: "--font-schibsted",
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={font.variable}>
      <body className="font-sans">{children}</body>
    </html>
  );
}
```

### Theme

```css
/* app/globals.css */
@import "tailwindcss";

@theme inline {
  --font-sans: var(--font-schibsted), system-ui, sans-serif;
}

@theme {
  /* Surfaces and controls */
  --color-surface: #ffffff;
  --color-surface-profile: #edeef1;
  --color-surface-backdrop: #a5a8aa;
  --color-surface-paper: #f3f3f1;
  --color-surface-field: #f6f7f5;
  --color-control: #f2f2f2;
  --color-control-warm: #efefed;
  --color-line: #ebebeb;
  --color-line-warm: #e1e2d9;

  /* Text, icons and actions */
  --color-black: #000000;
  --color-primary: #141414;
  --color-on-primary: #ffffff;
  --color-text: #1a1a1a;
  --color-ink: #1e2330;
  --color-text-muted: #595959;
  --color-text-muted-warm: #676b5f;
  --color-icon-muted: #808080;
  --color-avatar-empty: #a9aaa2;

  /* Focus and status */
  --color-focus: #000000;         /* alias of black */
  --color-focus-on-dark: #ffffff; /* alias of on-primary */
  --color-green: #43e660;
  --color-green-tint: #d4f9db;
  --color-switch-on: #036e1b;

  /* Marketing */
  --color-mint: #ebffc4;
  --color-lime: #d2e823;
  --color-forest: #244f1a;
  --color-blue: #2665d6;
  --color-maroon: #770016;
  --color-maroon-deep: #540411;
  --color-pink: #e9c0ea;
  --color-sage: #e7f0d5;
  --color-purple: #4f2273;
  --color-navy: #061491;
  --color-cyan: #00acc4;
  --color-magenta: #ca24d9;
  --color-ochre: #d6a335;
  --color-orange: #ff6c05;
  --color-olive: #71784f;

  /* Type */
  --text-display-xl: 5.25rem;
  --text-display-xl--line-height: 5.25rem;
  --text-display-xl--letter-spacing: -0.02em;
  --text-display-xl--font-weight: 900;
  --text-display-lg: 3.75rem;
  --text-display-lg--line-height: 3.75rem;
  --text-display-lg--letter-spacing: -0.02em;
  --text-display-lg--font-weight: 900;
  --text-display-md: 2.25rem;
  --text-display-md--line-height: 2.75rem;
  --text-display-md--letter-spacing: -0.04em;
  --text-display-md--font-weight: 900;
  --text-title-lg: 1.875rem;
  --text-title-lg--line-height: 2.3125rem;
  --text-title-lg--font-weight: 500;
  --text-title: 1.5rem;
  --text-title--line-height: 2rem;
  --text-title--letter-spacing: -0.02em;
  --text-title--font-weight: 700;
  --text-question: 1.5rem;
  --text-question--line-height: 2rem;
  --text-question--font-weight: 500;
  --text-stat: 2rem;
  --text-stat--line-height: 2.5rem;
  --text-stat--font-weight: 400;
  --text-body-lg: 1.125rem;
  --text-body-lg--line-height: 1.6875rem;
  --text-body-lg--font-weight: 500;
  --text-body: 1rem;
  --text-body--line-height: 1.5rem;
  --text-body--font-weight: 400;
  --text-button-lg: 1rem;
  --text-button-lg--line-height: 1.5rem;
  --text-button-lg--font-weight: 600;
  --text-label-lg: 1rem;
  --text-label-lg--line-height: 1.5rem;
  --text-label-lg--font-weight: 500;
  --text-label: 0.875rem;
  --text-label--line-height: 1.25rem;
  --text-label--font-weight: 500;
  --text-caption: 0.75rem;
  --text-caption--line-height: 1rem;
  --text-caption--font-weight: 400;
  --text-micro: 0.625rem;
  --text-micro--line-height: 0.875rem;
  --text-micro--font-weight: 500;

  /* Radius: replaces Tailwind's values for these names */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-2xl: 32px;

  /* Shadows */
  --shadow-panel: 0 4px 24px rgba(0, 0, 0, 0.1);
  --shadow-tools: 0 0 0 1px rgba(0, 0, 0, 0.05), 0 2px 4px rgba(0, 0, 0, 0.05);
  --shadow-pill: 0 4px 8px rgba(0, 0, 0, 0.18);

  /* The system's one breakpoint: "700px and below" is max-site */
  --breakpoint-site: 43.8125rem; /* 701px */
}
```

Tailwind's default palette still exists beside these names. `bg-lime` is Linkbase; `bg-lime-500` is not. Use only the names in this file.

<details>
<summary>On Tailwind 3</summary>

Put the same names and values under `theme.extend` in `tailwind.config`. The system gives no further Tailwind 3 setup, and some classes in `ui.md` (`inset-ring`, `h-15`, `max-site:`) need Tailwind 4 or an equivalent.

</details>

## Color

Every token works with any color utility: `bg-`, `text-`, `border-`, `ring-`, `fill-`, `stroke-`. The class shown is the usual one.

### Surfaces and controls

| Token | Hex | Class | Use |
| --- | --- | --- | --- |
| `surface` | `#ffffff` | `bg-surface` | Cards, editor panel, app shell, profile links, site header and footer |
| `surface-profile` | `#edeef1` | `bg-surface-profile` | Public profile and phone preview |
| `surface-backdrop` | `#a5a8aa` | `bg-surface-backdrop` | Desktop only: either side of the profile sheet |
| `surface-paper` | `#f3f3f1` | `bg-surface-paper` | Neutral marketing band between color bands |
| `surface-field` | `#f6f7f5` | `bg-surface-field` | Text field on white; figure in the empty avatar |
| `control` | `#f2f2f2` | `bg-control` | Secondary button, round icon button, URL pill, idle nav item |
| `control-warm` | `#efefed` | `bg-control-warm` | "Log in" button in the site header and footer |
| `line` | `#ebebeb` | `border-line` | 1px outline of panels and link cards; dividers. Decorative only |
| `line-warm` | `#e1e2d9` | `border-line-warm` | 1px outline of the onboarding button |

### Text, icons and actions

| Token | Hex | Class | Use |
| --- | --- | --- | --- |
| `black` | `#000000` | `text-black` | Name, links and legal line on the profile; onboarding title |
| `primary` | `#141414` | `bg-primary` | Main app action, active nav item, promo bar |
| `on-primary` | `#ffffff` | `text-on-primary` | Text and icons on `primary`, `ink`, `forest`, `navy`, `maroon`, `blue`, `purple`, `switch-on` |
| `text` | `#1a1a1a` | `text-text` | App headings, link titles, control labels |
| `ink` | `#1e2330` | `text-ink` | Marketing headings and copy on light bands; dark "Sign up" fill (`bg-ink`) |
| `text-muted` | `#595959` | `text-text-muted` | Idle tabs, click counts, domains, nav labels |
| `text-muted-warm` | `#676b5f` | `text-text-muted-warm` | Onboarding helper copy, quote attribution, footer links |
| `icon-muted` | `#808080` | `text-icon-muted` | Three-dot menu, plan badge fill, toggle when off (`bg-icon-muted`). Never for words |
| `avatar-empty` | `#a9aaa2` | `bg-avatar-empty` | Disc behind the empty avatar figure |

### Focus and status

| Token | Hex | Class | Use |
| --- | --- | --- | --- |
| `focus` | `#000000` | `outline-focus` | Focus ring on light and bright grounds |
| `focus-on-dark` | `#ffffff` | `outline-focus-on-dark` | Focus ring on `primary`, `blue`, `maroon`, `navy`, `purple` |
| `green` | `#43e660` | `text-green` | Outline and bolt on the Upgrade pill only |
| `green-tint` | `#d4f9db` | `text-green-tint` | Upgrade label on `ink` |
| `switch-on` | `#036e1b` | `bg-switch-on` | Toggle track when on, and nothing else |
| Error, warning, success, info | **TBD** | **TBD** | The system shows no messages |

### Marketing

| Token | Hex | Class | Use |
| --- | --- | --- | --- |
| `mint` | `#ebffc4` | `bg-mint` | Announcement strip above the site header, with `ink` text |
| `lime` | `#d2e823` | `bg-lime` | Lead color: hero band, claim button, headline on `blue` |
| `forest` | `#244f1a` | `bg-forest` | Headline, copy and button fill on `lime` |
| `blue` | `#2665d6` | `bg-blue` | Customize band; highlighted word on `surface-paper` (`text-blue`) |
| `maroon` | `#770016` | `bg-maroon` | Sharing band and FAQ band |
| `maroon-deep` | `#540411` | `bg-maroon-deep` | FAQ rows |
| `pink` | `#e9c0ea` | `bg-pink` | Headline on `maroon` and `purple`; buttons on `maroon`, `sage`, `surface-paper`; feature cards |
| `sage` | `#e7f0d5` | `bg-sage` | Analytics band |
| `purple` | `#4f2273` | `bg-purple` | Closing band behind the footer |
| `navy` | `#061491` | `bg-navy` | Feature card and stat tile; text on `pink` tiles |
| `cyan` | `#00acc4` | `bg-cyan` | Art and product tiles. Label in `ink` |
| `magenta` | `#ca24d9` | `bg-magenta` | Stat tile and art |
| `ochre` | `#d6a335` | `bg-ochre` | Onboarding side panel and product tiles. Label in `ink` |
| `orange` | `#ff6c05` | `bg-orange` | Illustration only |
| `olive` | `#71784f` | `bg-olive` | Chart tile on `sage` |

`cyan`, `magenta`, `ochre`, `orange` and `olive` are for art and tiles, never a whole band. The one exception is the `ochre` onboarding panel.

Headline, copy and button colors are fixed for each band. Use the [ColorBand table](./ui.md#colorband) and don't invent pairs.

### Rules

- One `primary` button per view. Everything beside it is `control`.
- Separate cards with a `line` outline, not a shadow.
- Put a `surface-paper` stretch between runs of color.

### Contrast

Ratios calculated from the hex values. WCAG AA needs 4.5:1 for text and 3:1 for large text (24px and up, or bold from about 19px) and controls.

| Pair | Ratio | Verdict |
| --- | --- | --- |
| `text` on `control` | 15.55 | Any size |
| `text-muted` on `surface` | 7.00 | Any size |
| `text-muted-warm` on `surface` | 5.46 | Any size |
| `text-muted-warm` on `surface-field` | 5.08 | Any size |
| `forest` on `lime` | 6.93 | Any size |
| `on-primary` on `blue` | 5.36 | Any size |
| `blue` on `surface-paper` | 4.83 | Any size |
| `pink` on `maroon` | 7.35 | Any size |
| `pink` on `purple` | 7.29 | Any size |
| `on-primary` on `magenta` | 4.41 | **Large text only** |
| `icon-muted` on `surface` | 3.95 | **Icons only, never words** |
| `lime` on `blue` | 3.91 | **Large text only** |
| `lime` on `olive` | 3.40 | **Large text only** |
| `on-primary` on `cyan` | 2.73 | **Fails. Use `ink` (5.75)** |
| `on-primary` on `ochre` | 2.30 | **Fails. Use `ink` (6.84)** |
| `green` on `surface` | 1.65 | **Fails. Only on `ink` or `primary`** |
| `line-warm` on `surface` | 1.31 | **Decorative.** Below 3:1 on the onboarding button |
| `line` on `surface` | 1.19 | **Decorative** |

### Dark theme

**TBD.** The system defines a light theme only.

## Type

One family, Schibsted Grotesk, weights 400 to 900. Headlines are 900 and nearly everything else is 500. The original typeface wasn't supplied, so this is a stand-in.

Each class sets size, line height, letter spacing and weight together.

| Token | Class | Size / line | Weight | Tracking | Use |
| --- | --- | --- | --- | --- | --- |
| `display-xl` | `text-display-xl` | 84 / 84 | 900 | -0.02em | Hero headline, once per page |
| `display-lg` | `text-display-lg` | 60 / 60 | 900 | -0.02em | Headline of every color band |
| `display-md` | `text-display-md` | 36 / 44 | 900 | -0.04em | Onboarding step title |
| `title-lg` | `text-title-lg` | 30 / 37 | 500 | 0 | Feature card caption, two lines at most |
| `title` | `text-title` | 24 / 32 | 700 | -0.02em | App panel title; profile name at 600 (`text-title font-semibold`) |
| `question` | `text-question` | 24 / 32 | 500 | 0 | FAQ row |
| `stat` | `text-stat` | 32 / 40 | 400 | 0 | Figure on a stat tile |
| `body-lg` | `text-body-lg` | 18 / 27 | 500 | 0 | Copy under a band headline |
| `body` | `text-body` | 16 / 24 | 400 | 0 | Onboarding helper copy, field text |
| `button-lg` | `text-button-lg` | 16 / 24 | 600 | 0 | Marketing buttons |
| `label-lg` | `text-label-lg` | 16 / 24 | 500 | 0 | Tabs, profile links, onboarding button |
| `label` | `text-label` | 14 / 20 | 500 | 0 | Default app text |
| `caption` | `text-caption` | 12 / 16 | 400 | 0 | Click counts and domains |
| `micro` | `text-micro` | 10 / 14 | 500 | 0 | Nav rail labels, profile legal line. Nothing people must read |

**Small screens (700px and below)**

| Token | Size / line | Class |
| --- | --- | --- |
| `display-xl` | 52 / 52 | `max-site:text-[52px] max-site:leading-[52px]` |
| `display-lg` | 40 / 40 | `max-site:text-[40px] max-site:leading-[40px]` |
| All others | No change defined | |

**Rules**

- Sentence case for headlines, buttons and labels.
- Keep headlines to three lines.
- Wordmark: "Linkbase" at 24px, weight 900, tracking -0.03em. There is no logo yet (**TBD**).

## Spacing

A 4px step that matches Tailwind's scale, so no setup is needed. `space-4` is `p-4`, `m-4`, `gap-4` and so on.

| Token | Value | Tailwind step | Use |
| --- | --- | --- | --- |
| `space-1` | 4px | `1` | Title to its caption |
| `space-2` | 8px | `2` | Icon to label; field to its button |
| `space-3` | 12px | `3` | Between buttons in a row; small profile parts |
| `space-3h` | 14px | `3.5` | Between links on the profile |
| `space-4` | 16px | `4` | Between editor link cards; inside a link card |
| `space-6` | 24px | `6` | Inside a settings card |
| `space-7` | 28px | `7` | Side padding of the profile sheet |
| `space-8` | 32px | `8` | Between groups in the editor panel |
| `space-10` | 40px | `10` | Editor panel padding; feature card inset |
| `space-18` | 72px | `18` | Marketing side margins at 1440px |

### Sizes

| Token | Value | Class | Use |
| --- | --- | --- | --- |
| `size-icon-button` | 32px | `size-8` | Round icon button |
| `size-control-sm` | 40px | `h-10` | URL pill, small button, profile icon button, thumbnail |
| `size-control` | 44px | `h-11` | Default button, nav rail disc |
| `size-field` | 48px | `h-12` | Onboarding field and button, square arrow button |
| `size-control-lg` | 60px | `h-15` | Marketing buttons and claim field |
| `size-link` | 64px | `min-h-16` | Profile link |
| `size-avatar` | 64px | `size-16` | Avatar in the editor |
| `size-avatar-lg` | 96px | `size-24` | Avatar on the profile |
| `size-profile` | 580px | `max-w-145` | Profile sheet on desktop |

## Radius

Bigger boxes get bigger corners. Things you press are full pills, except where noted.

| Token | Value | Class | Use |
| --- | --- | --- | --- |
| `radius-sm` | 8px | `rounded-sm` | Text fields, "Log in" button, square arrow buttons, featured picture |
| `radius-md` | 12px | `rounded-md` | Onboarding button, link thumbnail |
| `radius-lg` | 16px | `rounded-lg` | Profile links and icon buttons, tool stack, site footer, app shell corner |
| `radius-xl` | 24px | `rounded-xl` | Editor panel, link cards, profile sheet, phone preview |
| `radius-2xl` | 32px | `rounded-2xl` | Marketing cards, stat tiles, FAQ rows, settings card |
| `radius-full` | 9999px | `rounded-full` | Buttons, pills, avatars, nav items, site header |

> These replace Tailwind's defaults: `rounded-lg` is 16px here, not 8px. Don't use `rounded-xs`, `rounded-3xl` or `rounded-4xl`; they keep Tailwind's values and aren't part of the system.

## Shadows

Only three things cast a shadow.

| Token | Value | Class | Use |
| --- | --- | --- | --- |
| `shadow-panel` | `0 4px 24px rgba(0,0,0,0.1)` | `shadow-panel` | Editor panel and phone preview, always with a `line` outline |
| `shadow-tools` | `0 0 0 1px rgba(0,0,0,0.05), 0 2px 4px rgba(0,0,0,0.05)` | `shadow-tools` | Floating tool stack |
| `shadow-pill` | `0 4px 8px rgba(0,0,0,0.18)` | `shadow-pill` | Floating "Join" pill on a profile |

The values were fitted to screenshots, so they are close rather than exact.

## Breakpoints

The system defines one breakpoint, and only its marketing components use it.

| Name | Range | Class | What changes |
| --- | --- | --- | --- |
| `site` | 700px and below | `max-site:` | Marketing type, header, bands, FAQ and footer. See [ui.md](./ui.md#marketing-page) |
| `site` | 701px and up | `site:` | Desktop layout |
| Tablet | **TBD** | **TBD** | |
| App (editor) | **TBD** | **TBD** | |
| Onboarding | **TBD** | **TBD** | |
| Profile sheet to full screen | **TBD** | **TBD** | "Desktop" and "phone" are described without a width |
| Maximum content width | **TBD** | **TBD** | Only the 72px side margin at 1440px is defined |

The design canvas shows tablet and mobile versions of all four pages. Those layouts are proposals and not part of the system yet. Their widths are listed in [ui.md](./ui.md#responsive-proposals-from-the-canvas).

## Motion

Motion is limited to the toggle.

| Item | Value | Class |
| --- | --- | --- |
| Toggle knob | `transform`, 150ms | `transition-transform duration-150 ease-[ease]` |
| Easing | Not stated, so the browser default (`ease`) applies | `ease-[ease]` |
| Reduced motion | Toggle moves with no transition | `motion-reduce:transition-none` |
| FAQ arrow | Turns 180° with no transition | `rotate-180` |
| Page, menu, dialog, loading and hover motion | **TBD** | **TBD** |

`ease-[ease]` is needed because Tailwind's `transition-transform` sets a different easing.

## Open items

| Area | TBD |
| --- | --- |
| Color | Error, warning, success and info colors; dark theme |
| States | Hover, pressed, disabled and loading looks for every component |
| Layout | Breakpoints beyond 700px; maximum content width; z-index scale |
| Motion | Everything except the toggle |
| Accessibility | Minimum touch target size |
| Brand | Logo, final typeface, final icon set |
