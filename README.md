# infra

`infra` is the personal edge infrastructure and subdomain services repository for `chebread.org`, unifying high-performance Go-links (`link.chebread.org`) and dynamic QR code generation (`qr.chebread.org`) built on Cloudflare Workers with a personal static asset and file distribution CDN (`cdn.chebread.org`) powered by Cloudflare R2 and managed with `rclone`.

CDN Base URL: [https://cdn.chebread.org/](https://cdn.chebread.org/)

> [!IMPORTANT]
> **Public by Design (Security Notice)**  
> This infrastructure is architected as an unauthenticated, publicly accessible set of endpoints. Any link configured on `link.chebread.org`, any QR code generated on `qr.chebread.org`, and any file uploaded under `cdn.chebread.org` (`blog/` or `share/`) can be resolved, accessed, or downloaded by anyone on the internet.  
> 
> **Never store, route, or upload confidential credentials, API keys, passwords, private tokens, Wi-Fi credentials, or sensitive personal documents through these services.** Only register destinations, text, assets, and files intended for public sharing and distribution.

## Table of Contents
- [Features](#features)
- [Tech Stack & Infrastructure Map](#tech-stack--infrastructure-map)
- [1. Subdomain Overview](#1-subdomain-overview)
- [2. Shortlink Redirection (`link.chebread.org`)](#2-shortlink-redirection-linkchebreadorg)
- [3. Dynamic QR Code Service (`qr.chebread.org`)](#3-dynamic-qr-code-service-qrchebreadorg)
- [4. Static Asset & File Distribution CDN (`cdn.chebread.org`)](#4-static-asset--file-distribution-cdn-cdnchebreadorg)
  - [Namespace Overview](#namespace-overview)
  - [Cloudflare R2 Architecture](#cloudflare-r2-architecture)
  - [Initial Setup with rclone](#initial-setup-with-rclone)
  - [Managing Files with rclone](#managing-files-with-rclone)
  - [Integration Workflows](#integration-workflows)
  - [File Naming and Cache Guidelines](#file-naming-and-cache-guidelines)
- [5. Development & Deployment (Workers)](#5-development--deployment-workers)
- [Commit Attribution Policy](#commit-attribution-policy)
- [License](#license)

## Features

### Edge Services (`link.chebread.org` & `qr.chebread.org`)
- **Dual Subdomain Architecture**:
  - `link.chebread.org`: Instant 302 redirects for vanity slugs (e.g. `/github`, `/blog`).
  - `qr.chebread.org`: Dedicated subdomain for instant QR generation directly from path (e.g. `/github`, `/hello`, `/https://...`).
- **Dynamic QR Code Generation**:
  - Automatically renders an ASCII/Unicode compact QR code in CLI terminals.
  - Automatically delivers an optimized, scalable vector SVG download in web browsers.
- **Intelligent Routing**: Supports vanity slugs (`/github`), full URLs (`/https://...`), and arbitrary text (`/hello`).
- **Safe Query Fallback**: Use `?url=` or `?text=` to encode complex strings without path-mangling or URL-encoding conflicts.
- **Terminal Theme Awareness**: Support for dark and light terminal backgrounds (`?light` / `?invert`).
- **Standard-Compliant Content-Disposition**: Full RFC 6266 and RFC 5987 (`filename*=UTF-8''...`) support with strict ByteString sanitization for multi-byte Unicode/Korean filenames.
- **Pure JavaScript & Zero Native Overhead**: Powered by `uqr`, executing within Cloudflare Workers V8 isolates with sub-millisecond execution and zero external network calls.

### Static Asset & File Distribution CDN (`cdn.chebread.org`)
- **Zero-Egress Global Delivery**: Powered by Cloudflare R2 (`chebread-cdn`) with custom domain `cdn.chebread.org` and Cloudflare edge caching.
- **Namespace Separation**: Clean prefix isolation between blog assets (`blog/`) and public shared files (`share/`).
- **CLI-First Management**: Single-file, batch, directory, and automatic multipart large-file uploads via `rclone`.
- **Ecosystem Integration**: Serves media for [`chebread.org`](https://chebread.org/) (`blog`) and pairs with `infra` (`link.chebread.org` / `qr.chebread.org`) for shortlink and QR file sharing.
- **Modern Web Delivery**: Supports lightweight `.webp` images alongside `.png` fallbacks for universal social/Open Graph preview compatibility.

## Tech Stack & Infrastructure Map

### Tech Stack
- **Edge Compute**: Cloudflare Workers (`cf` CLI, TypeScript, `uqr`)
- **Object Storage**: Cloudflare R2 (Standard class, APAC)
- **Custom Domain & Edge Cache**: Cloudflare DNS + TLS 1.2+ (`cdn.chebread.org`, `link.chebread.org`, `qr.chebread.org`)
- **CDN CLI Client**: `rclone` (S3-compatible API)

### `chebread.org` Infrastructure Map

| Subdomain | Infrastructure | Repository |
| :--- | :--- | :--- |
| `chebread.org` | GitHub Pages (Go SSG) | `blog` |
| `link.chebread.org`, `qr.chebread.org` | Cloudflare Workers | `infra` |
| `cdn.chebread.org` | Cloudflare R2 (`chebread-cdn`) | `infra` |

---

## 1. Subdomain Overview

| Subdomain | Purpose | Path Example | Result |
| :--- | :--- | :--- | :--- |
| **`qr.chebread.org`** | **Instant QR Code Generation** | `https://qr.chebread.org/github` | Renders/downloads QR code for `https://github.com/chebread` |
| | | `https://qr.chebread.org/hello` | Renders/downloads QR code for text `"hello"` |
| | | `https://qr.chebread.org/https://example.com` | Renders/downloads QR code for URL `"https://example.com"` |
| | | `https://qr.chebread.org/?url=...` | Renders/downloads QR code from query parameter |
| **`link.chebread.org`** | **Go-Links (URL Redirection)** | `https://link.chebread.org/github` | 302 Redirect to `https://github.com/chebread` |
| | | `https://link.chebread.org/` | 302 Redirect to `https://chebread.org` |
| **`cdn.chebread.org`** | **Static Asset & File CDN (R2)** | `https://cdn.chebread.org/blog/profile.webp` | Serves blog post images, hero thumbnails, and OG assets |
| | | `https://cdn.chebread.org/share/slides-2026.pdf` | Serves large public shared files (PDFs, slides, archives) |

---

## 2. Shortlink Redirection (`link.chebread.org`)

### Configuration
Add your custom slug and target URL in [`src/redirects.ts`](src/redirects.ts):

```typescript
export const redirects: Record<string, string> = {
  github: "https://github.com/chebread",
  blog: "https://chebread.org",
  email: "mailto:che@chebread.org",
  sponsor: "https://github.com/sponsors/chebread",
  geeknews: "https://news.hada.io/@chebread",
  velog: "https://velog.io/@haneum",
  stackoverflow: "https://stackoverflow.com/users/16726480/chebread",
  orcid: "https://orcid.org/0009-0003-8673-5891",
};
```

### Behavior
- `https://link.chebread.org/<slug>`: 302 redirects to the destination URL.
- Paths are case-insensitive and trim slashes (e.g. `/GITHUB/` -> `https://github.com/chebread`).
- Unmatched slugs or root `/` redirect to `https://chebread.org`.

---

## 3. Dynamic QR Code Service (`qr.chebread.org`)

### Routing Options

| Format | Example | Description |
| :--- | :--- | :--- |
| `/<slug>` | `https://qr.chebread.org/github` | Encodes destination URL mapped in `redirects.ts`. |
| `/<url>` | `https://qr.chebread.org/https://chebread.org` | Encodes the specified target URL directly. |
| `/<text>` | `https://qr.chebread.org/hello-world` | Encodes arbitrary text or payloads. |
| `/?url=<target>` | `https://qr.chebread.org/?url=https://example.com?foo=1` | Safe query parameter for complex URLs. |
| `/?text=<raw>` | `https://qr.chebread.org/?text=github` | Explicit raw text parameter (skips slug redirect lookup). |

### Query Parameters

| Parameter | Values | Description |
| :--- | :--- | :--- |
| `url` | URL string | Target URL to encode into the QR code (recommended for URLs with query strings). |
| `text` (or `target`, `q`) | string | Text payload to encode into the QR code. |
| `format` (or `type`) | `svg`, `image` | Force output format to vector SVG (overrides terminal auto-detection). |
| `format` (or `type`) | `terminal`, `ascii`, `text` | Force output format to terminal Unicode half-blocks. |
| `light`, `invert`, `theme=light` | flag / `light` | Inverts black/white block modules for terminals with white/light backgrounds. |

### CLI & Terminal Usage

When requested via `curl`, `wget`, `httpie`, `xh`, or `powershell` (or with `Accept: text/plain`), the worker outputs a 2-in-1 Unicode half-block QR code directly into stdout.

#### Examples

##### Render QR on dedicated domain `qr.chebread.org`:
```bash
# Saved redirect slug
curl -sL https://qr.chebread.org/github

# Arbitrary text
curl -sL https://qr.chebread.org/hello-world

# Arbitrary URL
curl -sL https://qr.chebread.org/https://chebread.org
```

##### Render QR for light-background terminals:
```bash
curl -sL "https://qr.chebread.org/github?light"
# or
curl -sL "https://qr.chebread.org/github?invert"
```

##### Render QR with safe query parameters (avoids shell & URL path issues):
```bash
curl -sL "https://qr.chebread.org/?url=https://example.com/search?q=cloudflare&lang=en"
curl -sL "https://qr.chebread.org/?text=WIFI:S:MyNetwork;T:WPA;P:SecretPassword;;"
```

##### Download SVG via curl:
```bash
curl -sL "https://qr.chebread.org/github?format=svg" -o qr-github.svg
# or using Accept header
curl -sL -H "Accept: image/svg+xml" https://qr.chebread.org/github -o qr-github.svg
```

### Web Browser Usage

When visited from a standard web browser (Chrome, Safari, Firefox), the service returns an optimized SVG file served as a download attachment:

- **Instant Download via `qr.chebread.org`**:
  - `https://qr.chebread.org/github` triggers download of `qr-github.svg`.
  - `https://qr.chebread.org/hello` triggers download of `qr-hello.svg`.
- **Clean File Naming**: `/github` triggers download of `qr-github.svg`.
- **Sanitized Filenames**: Paths and unsafe characters are stripped into safe tokens (e.g. `/https://example.com` becomes `qr-https_example.com.svg`).
- **Unicode Support (RFC 5987)**: Multi-byte languages (such as Korean) download with their original name preserved via `filename*=UTF-8''...` (e.g. `/안녕하세요` -> `qr-안녕하세요.svg`).

---

## 4. Static Asset & File Distribution CDN (`cdn.chebread.org`)

`cdn.chebread.org` is served directly via Cloudflare R2 Custom Domain (`chebread-cdn`) and managed via `rclone`.

### Namespace Overview

| Prefix | Bucket Path | Public URL Example | Purpose |
| :--- | :--- | :--- | :--- |
| **`blog/`** | `r2:chebread-cdn/blog/` | `https://cdn.chebread.org/blog/profile.webp` | Blog post images, hero thumbnails, and Open Graph profile images for `chebread.org` |
| **`share/`** | `r2:chebread-cdn/share/` | `https://cdn.chebread.org/share/slides-2026.pdf` | Large public shared files (PDFs, slides, archives) shared directly or via `link.chebread.org` / `qr.chebread.org` |

> [!NOTE]
> R2 is S3-compatible object storage, so path prefixes (`blog/`, `share/`) are created automatically on upload without pre-creating folders.

### Cloudflare R2 Architecture

#### Bucket & Access Configuration
- **Bucket Name**: `chebread-cdn`
- **Storage Class / Region**: Standard / APAC
- **Public Access**: Custom Domain `cdn.chebread.org` (TLS 1.2+); public `r2.dev` subdomain disabled
- **API Token Scope**: Cloudflare R2 Account API Token with `Object Read & Write` permission restricted to `chebread-cdn`

### Initial Setup with rclone

#### Install `rclone` and Locate Config File
```shell
brew install rclone
rclone config file
```

#### Configure the `r2` Remote
Edit the config file printed by `rclone config file` (by default `~/.rclone.conf` on macOS) and add the `r2` remote using your Cloudflare R2 Account API Token credentials:

```ini
[r2]
type = s3
provider = Cloudflare
access_key_id = <ACCESS_KEY_ID>
secret_access_key = <SECRET_ACCESS_KEY>
region = auto
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com
acl = private
no_check_bucket = true
```

> [!TIP]
> `no_check_bucket = true` is required when using a bucket-scoped `Object Read & Write` token so `rclone` does not attempt account-wide bucket listing/creation calls.

#### Verify Connection
```shell
rclone ls r2:chebread-cdn/blog/
```

### Managing Files with rclone

#### Upload Blog Assets (`blog/`)
```shell
# Upload a single file -> https://cdn.chebread.org/blog/image.webp
rclone copy -P ./image.webp r2:chebread-cdn/blog/

# Upload and rename -> https://cdn.chebread.org/blog/new-name.webp
rclone copyto -P ./source.webp r2:chebread-cdn/blog/new-name.webp

# Upload multiple specific files from the same directory
rclone copy -P ./assets/ r2:chebread-cdn/blog/ \
  --include "a.webp" \
  --include "b.webp"

# Upload multiple files using a brace pattern (keep quotes so zsh does not expand it)
rclone copy -P ./assets/ r2:chebread-cdn/blog/ --include "{a,b}.webp"

# Upload all files matching an extension
rclone copy -P ./assets/ r2:chebread-cdn/blog/ --include "*.webp"

# Upload an entire directory (skips unchanged files already on R2)
rclone copy -P ./assets/ r2:chebread-cdn/blog/ --exclude ".DS_Store"

# Upload multiple files from different directories
for f in ./assets/a.webp ~/Downloads/b.png; do
  rclone copy -P "$f" r2:chebread-cdn/blog/
done
```

#### Upload Shared Files (`share/`)
```shell
# Upload a file as-is -> https://cdn.chebread.org/share/slides.pdf
rclone copy -P ./slides.pdf r2:chebread-cdn/share/

# Upload and rename to a clean URL-safe filename -> https://cdn.chebread.org/share/seminar-2026.pdf
rclone copyto -P "./원본 발표 자료.pdf" r2:chebread-cdn/share/seminar-2026.pdf
```

`rclone copy` never deletes remote files, automatically skips identical files that are already uploaded, and handles large files via multipart upload.

#### Preview (Dry Run), List, and Delete
```shell
# Dry run: preview what would be uploaded without transferring anything
rclone copy -n ./assets/ r2:chebread-cdn/blog/ --include "*.webp"

# List uploaded files
rclone ls r2:chebread-cdn/blog/
rclone ls r2:chebread-cdn/share/

# Delete a single file from R2
rclone deletefile r2:chebread-cdn/blog/old-image.webp
rclone deletefile r2:chebread-cdn/share/seminar-2026.pdf
```

### Integration Workflows

#### With `blog` (`chebread.org`)
1. Upload optimized `.webp` images to `r2:chebread-cdn/blog/`.
2. Reference `https://cdn.chebread.org/blog/<filename>` in post front matter (`thumbnail:`) or Markdown content.
3. For Open Graph (`og:image`) and Twitter Card (`twitter:image`) defaults, keep `.png` (e.g., `profile.png`) alongside `.webp` for universal compatibility across social/messaging scrapers (such as KakaoTalk and iMessage).

#### With `infra` (`link.chebread.org` & `qr.chebread.org`)
1. Upload the target file (e.g., PDF or slide deck) to `r2:chebread-cdn/share/seminar-2026.pdf`.
2. **Instant QR (no code changes)**:
   ```text
   https://qr.chebread.org/https://cdn.chebread.org/share/seminar-2026.pdf
   ```
3. **Vanity Shortlink + QR**:
   Register a slug in `infra`'s `src/redirects.ts` pointing to `https://cdn.chebread.org/share/seminar-2026.pdf`, then share via `https://link.chebread.org/<slug>` and `https://qr.chebread.org/<slug>`.

### File Naming and Cache Guidelines
- **URL-Safe Filenames**: Prefer lowercase ASCII letters, digits, and hyphens (e.g., `seminar-2026.pdf`, `kcf.webp`). Avoid spaces or non-ASCII characters to prevent long percent-encoded URLs.
- **Updating Published Files**: Because Cloudflare caches objects at the edge, overwriting an existing filename may temporarily serve stale cached content. When updating shared documents, prefer versioned filenames (e.g., `seminar-2026-v2.pdf`) and update the redirect target in `infra`, or purge the specific URL in the Cloudflare Dashboard if overwriting in place.
- **Image Format Policy**: Serve `.webp` for in-page and hero images; keep `.png` / `.jpg` where legacy fallback or strict social scraper compatibility is required.

---

## 5. Development & Deployment (Workers)

### Local Development
```bash
pnpm dev
# or: cf dev
```

### Type Checking
```bash
pnpm run typecheck
```

### Test Suite
Runs worker bundle integration tests (verifies redirects, Unicode QR rendering, SVG output, and security edge cases via `node:test` and `jsqr`):
```bash
pnpm test
```

### Deploy
```bash
pnpm run deploy
# or: cf deploy
```

### DNS / CNAME Setup
In Cloudflare DNS for your zone (`chebread.org`), configure records for the subdomains:
- `link.chebread.org` -> Worker (`infra`)
- `qr.chebread.org` -> Worker (`infra`)
- `cdn.chebread.org` -> Cloudflare R2 Custom Domain (`chebread-cdn`)

---

## Commit Attribution Policy
Every new commit in this repository explicitly declares its authorship using Git trailers:

| Commit Trailer | Meaning |
| :--- | :--- |
| `Written-by: Human` | Purely human-authored code |
| `Assisted-by: <model>` | Primarily human-authored code containing AI-generated snippets |
| `Generated-by: <model> with human modifications` | Primarily AI-generated code modified by human |
| `Generated-by: <model>` | Logic generated entirely by AI |

---

## License
Copyright &copy; 2026 Haneum Cha

This project is licensed under the Hippocratic License 3.0 (HL-3.0).
By using this software, you agree to the terms and conditions set forth in the [LICENSE](./LICENSE) file.
For more information about this license, please visit [firstdonoharm.dev](https://firstdonoharm.dev/).
