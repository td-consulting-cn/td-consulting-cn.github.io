# Changelog

All notable changes to the TD Consulting website are documented here.

## [1.3.6] - 2026-12-21

### Fixed

- Removed the last public "template / must be reviewed by a lawyer" note from `LICENSE.txt`.
- Replaced it with a signed-agreement precedence clause, so the public license reads as final proprietary terms.

## [1.3.5] - 2026-12-21

### Changed

- Rewrote the public repository README as client-facing company copy.
- Removed "demo/simulation/static preview only" wording from the README.
- Simplified the proprietary license note; removed open-source comparison.
- Strengthened the trademark/brand-asset clause in `LICENSE.txt`.

## [1.3.4] - 2026-12-21

### Changed

- Removed all public "模板/Demo/演示/仿真/预览/待填写" scaffolding from the legal modal.
- Rewrote user terms, privacy policy, upload notice and IP statement as production-facing copy.
- Replaced internal draft instructions and placeholders with TD Consulting and the public contact email.
- Replaced "演示模式/离线仿真" with "在线体验/初步诊断参考".
- Removed public "脱敏/引擎/国产化" wording; retained only "安全处理/诊断方法/核心能力".
- Diagnostic report now reads as a preliminary diagnostic report, not a demo report.

## [1.3.3] - 2026-12-21

### Changed

- Strengthened public IP statement: brand, methodology, diagnostic model, report structure, UI and code are core assets.
- Added ongoing trademark, software copyright and patent positioning statement.
- Removed weaker "subject to actual registration" phrasing from the public footer.

## [1.3.2] - 2026-12-21

### Changed

- Rebuilt the "AI-native" capability graph with readable labels, larger nodes, dashed flow links and pulse/glow animation.
- Removed mobile clipping and oversized SVG scaling from the capability graph.
- Replaced public "国产化脱敏引擎" wording with brand-forward "TD Consulting methodology and proprietary diagnostic capabilities".
- Replaced the public preview/legal-entity placeholder with a confident brand statement.
- Replaced public "脱敏/引擎/模仿" wording with "安全处理/诊断方法/品牌保护".
- Updated legal modal operating entity to TD Consulting 梯递咨询.

## [1.3.1] - 2026-12-21

### Fixed

- iOS Safari mobile layout for the diagnostic overlay.
- `viewport-fit=cover` and safe-area padding for notch and home indicator.
- `100dvh` shell height for Safari dynamic browser chrome.
- Diagnostic grid, input, stage and header constrained to viewport width to prevent horizontal clipping.
- Mobile report cards, KPI cards, flow strip and 90-day roadmap fit at 390px.
- Reduced oversized idle orb on narrow screens.

## [1.3.0] - 2026-12-21

### Added

- Chinese/English language switcher with `?lang=en` and `localStorage` persistence.
- English marketing copy, diagnostic UI, process logs, report headings, scenario data, summary copy and HTML export.
- English legal-modal notice; Chinese legal text remains authoritative pending counsel review.

### Changed

- `html lang` and document title update by language.
- Language switch reloads the page to keep the hero animation and report rendering consistent.
- `VERSION` bumped to `1.3.0`.

### Not included

- Japanese and Korean translations (deferred until content freeze and human review).
- Approved English legal terms.

## [1.2.0] - 2026-12-21

### Added

- Public static website and TD AI Diagnostic Pod demo.
- Copyright, trademark, disclaimer, founder contact and legal modal.
- Proprietary `LICENSE.txt` (not MIT).
- `README.md`, `robots.txt`, `404.html`, `.nojekyll`.

### Changed

- Replaced placeholder contact email with `chen.hongqiang@outlook.com`.
- Added mobile layout fix for the diagnostic console at 390px.
- Added hero title animation fallback.

### Deployment

- GitHub Pages: https://td-consulting-cn.github.io/
- Search indexing disabled with `noindex,nofollow` and `robots.txt`.

### Not included

- Real file upload, storage, backup, authentication, client portal, or production AI diagnosis.