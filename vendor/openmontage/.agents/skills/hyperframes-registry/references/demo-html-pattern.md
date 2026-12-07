# The 示例.html Convention

## Why components ship 示例.html

Every component in the registry ships a companion `示例.html` file alongside its snippet. The 示例 serves two purposes:

1. **Preview fixture** — the CI preview pipeline renders the 示例 to generate thumbnail images and preview videos for the catalog docs page.

2. **Usage example** — the 示例 shows the component effect applied to representative content, serving as a working reference.

## 示例 structure

A 示例 is a complete, standalone HTML composition:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=1920, height=1080" />
    <title>Component Name — 示例</title>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <style>
      /* reset + canvas size */
    </style>
  </head>
  <body>
    <div data-composition-id="<name>-示例" data-width="1920" data-height="1080" data-duration="N">
      <!-- 示例 content showing the effect -->
      <!-- Component snippet inlined here -->
    </div>
    <script>
      // GSAP timeline demonstrating the effect
      window.__timelines = window.__timelines || {};
      window.__timelines["<name>-示例"] = tl;
    </script>
  </body>
</html>
```

Key conventions:

- `data-composition-id` is `<component-name>-示例` to avoid collisions
- The 示例 is self-contained — all CSS and JS from the snippet is inlined
- The GSAP timeline is registered on `window.__timelines`
- Duration should be long enough to showcase the effect (typically 5-8 seconds)

## Blocks don't need 示例.html

Blocks are already standalone compositions that can be rendered directly. Only components need the 示例 wrapper.

## 示例 are not installed

The `示例.html` is NOT installed by `hyperframes add` — it exists only in the registry for preview generation and as a reference.
