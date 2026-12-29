# `@imksh/editor` Monorepo (Web + React Native)

A unified repository containing the **Web** (`@imksh/editor`) and **React Native / Expo** (`@imksh/editor-react-native`) packages for the Lexical-based rich text editor—with KaTeX mathematical expressions, superscript/subscript, AI-note copy & paste normalization (Gemini, ChatGPT, Claude), resizable tables and media, and HTML/Markdown/JSON round-tripping

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![TypeScript](https://img.shields.io/badge/Built%20with-TypeScript-blue)

---

## Packages

| Package | Path | Version | Description | Docs |
|---|---|---|---|---|
| `@imksh/editor` | [`editor/`](./editor) | `1.0.20` | Lexical-based rich text editor component for React DOM (Next.js, Vite, CRA). | [Web README](./editor/README.md) |
| `@imksh/editor-react-native` | [`editor-react-native/`](./editor-react-native) | `1.0.0` | Zero-config, offline-ready React Native WebView extension with inlined KaTeX `.woff2` fonts, touch resizing, and dynamic theming. | [React Native README](./editor-react-native/README.md) |

---

## Shared Capabilities

- **Rich Text & Powers**: Bold, italic, underline, strikethrough, **superscript** (`x²`, `^2^`, `Ctrl/Cmd + .`), **subscript** (`x₂`, `~2~`, `Ctrl/Cmd + ,`), inline code, headings (`H1`–`H3`), blockquotes, alignment, font size, colors, highlights, and lists (bullet, numbered, checklist).
- **Mathematical Expressions (LaTeX / KaTeX)**: Inline (`$...$`) and display/block (`$$...$$`) equations with live preview dialog, quick-insert snippets, click-to-edit popover, and full HTML/Markdown/JSON persistence.
- **AI Notes Copy & Paste (Gemini / ChatGPT / Claude)**:
  - Collapses rendered `.katex` / `<math>` / MathML DOM into editable `MathNode`s without duplicate visual fragments.
  - Strips code-block UI headers (`"Python"` / `"Copy code"`), removes inherited dark/light inline theme colors, and converts `\(..\)` / `\[..\]` delimiters.
  - Parses raw Markdown pasted via AI "Copy" buttons (headings, lists, code fences, tables, math) cleanly at the cursor.
- **Tables & Media**: Resizable images, videos, and YouTube embeds (`watch?v=` + `/embed/` + `/live/`), plus tables with row/column actions, borderless mode (`data-no-borders`), and proportional `%` column width persistence.
- **Mobile & Touch UX (`@imksh/editor-react-native`)**: Pre-compiled offline WebView bundle, pre-`READY` command queuing, touch resize handles, blur-free toolbar taps, dynamic `readOnly` / `theme` / `showToolbar` syncing, `autoHeight` mode for `ScrollView`, and protected read-only reader mode with custom selection menus.

---

## Repository Structure

```text
.
├── editor/                     # @imksh/editor (React DOM package)
│   ├── src/
│   └── playground/             # Vite interactive test playground
├── editor-react-native/        # @imksh/editor-react-native (React Native WebView bridge)
│   ├── scripts/
│   │   └── build-web-bundle.mjs
│   └── src/
│       ├── web-bundle/         # React DOM entry bundled into WebView HTML
│       └── generated/          # Generated offline EDITOR_CSS + EDITOR_BUNDLE_JS
└── README.md
```

---

## Quick Start

### Web (`@imksh/editor`)

```bash
npm install @imksh/editor react react-dom lexical @lexical/react @lexical/rich-text \
  @lexical/list @lexical/link @lexical/code @lexical/table @lexical/html \
  @lexical/selection @lexical/utils @lexical/markdown prismjs
```

```tsx
import { RichTextEditor } from "@imksh/editor";
import "@imksh/editor/style.css";

export function WebNotes({ html, setHtml }: { html: string; setHtml: (v: string) => void }) {
  return <RichTextEditor value={html} onChange={setHtml} minHeight={350} />;
}
```

### React Native / Expo (`@imksh/editor-react-native`)

```bash
npm install @imksh/editor-react-native react-native-webview
```

```tsx
import { RichTextEditor } from "@imksh/editor-react-native";

export function MobileNotes({ html, setHtml }: { html: string; setHtml: (v: string) => void }) {
  return <RichTextEditor value={html} onChange={setHtml} minHeight={350} />;
}
```

> Consumer React Native apps do **not** need `react-dom`, `lexical`, `@lexical/*`, `prismjs`, or `katex` installed—everything is pre-bundled for offline WebView execution. See [editor-react-native/README.md](./editor-react-native/README.md) for Android `adjustResize` setup and full ref/prop docs.

---

## Local Development

### 1. Run the Web Editor & Playground

```bash
# Install dependencies
cd editor && npm install
cd playground && npm install

# Build @imksh/editor (or watch in a separate terminal)
cd .. && npm run build

# Start the playground (uses local source alias from ../src/editor/index.ts)
cd playground && npm run dev
```

### 2. Build the React Native Package

Because `editor-react-native` bundles `@imksh/editor` into `src/generated/editorSource.ts`, always rebuild `editor/` first when making core editor changes:

```bash
# 1. Build core web package
cd editor && npm run build

# 2. Bundle WebView assets (IIFE JS + CSS + KaTeX woff2 fonts) and build RN package
cd ../editor-react-native
npm install
npm run build
npm run typecheck
```

---

## Publishing Checklist

1. **Publish `@imksh/editor` first**:
   ```bash
   cd editor
   npm version patch
   npm run build
   npm publish --access public
   ```
2. **Update & publish `@imksh/editor-react-native`**:
   - In `editor-react-native/package.json`, ensure `"@imksh/editor"` in `devDependencies` points to the published version (e.g., `"^1.0.20"`) rather than `"file:../editor"`.
   ```bash
   cd ../editor-react-native
   npm install
   npm version patch
   npm run build
   npm publish --access public
   ```

---

## License

MIT © [Karan Kumar](https://github.com/imksh)
