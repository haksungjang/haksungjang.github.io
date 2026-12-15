---
title: "Tools"
linkTitle: "Tools"
weight: 40
type: docs
description: >-
  Open source management tools I contribute to. They cover SBOM generation, open source risk
  analysis, vulnerability and license management, and notice generation.
menu:
  main:
    weight: 40
---

Click a card to go to its GitHub repository or page.

<div class="tool-cards">
  <a class="tool-card" href="https://github.com/sktelecom/bomlens" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/bomlens.svg" alt="BomLens logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">BomLens</h2>
    </div>
    <p class="tool-card__desc">A local-first SBOM generator and open source risk assessor (CycloneDX). Produces an SBOM, an open source notice, and a security and license risk report from source, containers, binaries, firmware, or an existing SBOM. CLI or web UI, no SaaS.</p>
    <div class="tool-card__meta">github.com/sktelecom/bomlens</div>
  </a>
  <a class="tool-card" href="https://github.com/bomlens/bomlens-portal" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/bomlens-portal.svg" alt="BomLens Portal logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">BomLens Portal</h2>
    </div>
    <p class="tool-card__desc">A self-hosted, open source SCA (software composition analysis) portal. It manages dependencies, vulnerabilities (CVE), pipeline results, and evidence in one place and exports SBOMs in CycloneDX and SPDX. Licensed under Apache-2.0, with no per-seat licensing.</p>
    <div class="tool-card__meta">github.com/bomlens/bomlens-portal</div>
  </a>
  <a class="tool-card" href="https://github.com/sktelecom/onot" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/onot.svg" alt="onot logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">onot</h2>
    </div>
    <p class="tool-card__desc">Generate open source notices (OSS Notice) from SBOM documents (SPDX, CycloneDX, Excel) to HTML, Text, Markdown, or PDF. Offline, type-safe Python core with CLI, local API, and an installable desktop app.</p>
    <div class="tool-card__meta">github.com/sktelecom/onot</div>
  </a>
  <a class="tool-card" href="https://sca-bench.github.io/">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/sca-benchmark.svg" alt="SCA Bench logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">SCA Bench</h2>
    </div>
    <p class="tool-card__desc">A leaderboard that measures the accuracy of SCA (software composition analysis) tools against human-curated ground truth. It compares 10 open source tools across dependencies, container images, binaries, file licenses, reachability, AI model files, and SBOM quality. Run by the independent sca-bench organization; the leaderboard discloses that its operator maintains BomLens.</p>
    <div class="tool-card__meta">sca-bench.github.io, 2026-12 round</div>
  </a>
</div>
