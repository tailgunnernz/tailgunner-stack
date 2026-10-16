# Tailgunner Stack

Tailgunner's default stack for the Pro theme (6.9+). It replaces Pro Starter's Global CSS and child theme code with one plugin that updates itself from GitHub releases.

## What it does

- **Tailgunner stack** (Theme Options > Stack). It extends Blank, so none of Starter's CSS loads, and reuses Starter's `x_*` settings where they exist:
  - **Layout:** site width, max width, background colour.
  - **Typography:** root font size, body and heading font/weight/colour, line-heights, h1–h6 letter spacing, h0–h6 sizes (per breakpoint), link colours.
  - **CF7 Forms:** button and input styling. Shown and output only while Contact Form 7 is active.
  - **Hidden:** Blank's Social (which holds Open Graph) and Portfolio groups. Their saved values are left alone.
  - **Fixed CSS:** `overflow-x: clip`, underlined content links, `small` at 0.64em, and near-instant animations/transitions for visitors whose device asks for reduced motion.
- **Defaults** (`includes/defaults.php`) are saved to the site the first time the plugin runs, only where nothing is saved yet. Changing a default in a later release only affects sites that don't have that setting.
- **Activation** switches the site to the Tailgunner stack. **Deactivation** switches it back to Starter, which reads the same `x_*` settings.
- **Cornerstone Forms:**
  - Turnstile keys come from the Simple Cloudflare Turnstile plugin when it's active and has keys. Otherwise Cornerstone > Settings > Forms is used. With no keys anywhere, Turnstile elements render nothing and skip their check, so forms still submit (the honeypot still applies).
  - The all-fields email table (`{{dc:form:data_table}}`) shows input labels and leaves out fields starting with `cs_`, `cs-` or `_` (honeypot, Cornerstone's form id, nonces).
  - `{{dc:tg:admin_email}}` outputs the site's admin email (the contact form component's default recipient).
- **Front-end tweaks** (`includes/tweaks.php`): remove the WP version tag, emoji script and styles, and the shortlink/RSD/oEmbed discovery links, dequeue block library and classic theme CSS outside posts, remove global styles, passive jQuery listeners, stop Pro loading jQuery everywhere, turn off Themeco's custom fields map, eager-load `x-no-lazy` images. Turn one off for a site from its child theme:

  ```php
  add_filter( 'tg_stack_tweak_disable_jquery_everywhere', '__return_false' );
  ```

## Pro Starter setup (not in the plugin)

These live in Pro Starter's database and come with every clone. Rebuild them from this repo if Pro Starter is ever recreated.

- **Spacing variables** (Cornerstone > Global Variables). Pick them in any field via Global > Variable (var), or type `var(--section-y)`:

  | Variable | Base | Below 767px |
  |---|---|---|
  | `section-y` | 3.75rem (60px) | 2.5rem |
  | `gap-s` | 0.75rem | |
  | `gap-m` | 1.125rem | |
  | `gap-l` | 3.375rem (54px) | 2.25rem |

- **Components** (Element Library group "Tailgunner"), built from `components/*.json` with the Cornerstone bridge (`cornerstone_component_create`). Instance values go in `_p_data` as an object, not a JSON string.
  - **Contact Form** (`contact-form.json`): Cornerstone Forms with Name, Email, Phone, Message, honeypot and Turnstile. Settings: recipient (defaults to `{{dc:tg:admin_email}}`), subject, button label, success message.
  - **Button** (`button.json`): one component, five styles (primary, secondary, tertiary, outline primary, outline secondary) chosen by a Style setting. Also label, link, open in new tab, width (auto/full), space above/below. Sideways spacing comes from the parent row's gap.

## Child theme fallback

If the plugin is missing, or WordPress switches it off without its deactivation step (a manual, non-cron update deactivates plugins silently), `x_stack` still points at the Tailgunner stack and Pro renders blank pages. Pro Starter's child theme carries this guard so the site falls back to Starter instead:

```php
add_filter( 'option_x_stack', function ( $stack ) {
  return ( 'tailgunner' === $stack && ! defined( 'TG_STACK_VERSION' ) ) ? 'starter' : $stack;
} );
```

## Releasing

Every release auto-installs on every site, so test on Pro Starter first.

1. Bump `Version:` and `TG_STACK_VERSION` in `tailgunner-stack.php`.
2. Push to `main`.
3. Publish a GitHub release tagged with the same version (`v1.2.0`). The workflow builds `tailgunner-stack.zip` and attaches it.

Mark a release as a pre-release to hold it back.
