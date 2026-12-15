---
title: "Tools"
linkTitle: "Tools"
weight: 40
type: docs
description: >-
  개발에 참여하고 있는 오픈소스 관리 도구입니다. SBOM 생성, 오픈소스 위험 분석, 취약점과 라이선스 관리, 고지문 생성을 다룹니다.
menu:
  main:
    weight: 40
---

각 카드를 누르면 GitHub 저장소나 해당 페이지로 이동합니다.

<div class="tool-cards">
  <a class="tool-card" href="https://github.com/sktelecom/bomlens" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/bomlens.svg" alt="BomLens logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">BomLens</h2>
    </div>
    <p class="tool-card__desc">로컬에서 동작하는 SBOM(소프트웨어 자재 명세서, CycloneDX 형식) 생성 및 오픈소스 위험 분석 도구입니다. 소스 코드, 컨테이너, 바이너리, 펌웨어 또는 기존 SBOM으로부터 SBOM, 오픈소스 고지문, 보안·라이선스 위험 보고서를 만듭니다. CLI 또는 웹 UI로 쓰며 SaaS가 아닙니다.</p>
    <div class="tool-card__meta">github.com/sktelecom/bomlens</div>
  </a>
  <a class="tool-card" href="https://github.com/bomlens/bomlens-portal" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/bomlens-portal.svg" alt="BomLens Portal logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">BomLens Portal</h2>
    </div>
    <p class="tool-card__desc">직접 호스팅하는 오픈소스 SCA(소프트웨어 구성 분석) 포털입니다. 의존성, 취약점(CVE), 파이프라인 결과와 증빙 자료를 한곳에서 관리하고 SBOM을 CycloneDX와 SPDX로 내보냅니다. Apache-2.0 라이선스로 제공되어 사용자 수에 따른 비용이 없습니다.</p>
    <div class="tool-card__meta">github.com/bomlens/bomlens-portal</div>
  </a>
  <a class="tool-card" href="https://github.com/sktelecom/onot" target="_blank" rel="noopener">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/onot.svg" alt="onot logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">onot</h2>
    </div>
    <p class="tool-card__desc">SBOM 문서(SPDX, CycloneDX, Excel)로부터 오픈소스 고지문(OSS Notice)을 HTML, 텍스트, Markdown, PDF로 생성합니다. 오프라인에서 동작하는 타입 안전 Python 코어에 CLI, 로컬 API, 설치형 데스크톱 앱을 제공합니다.</p>
    <div class="tool-card__meta">github.com/sktelecom/onot</div>
  </a>
  <a class="tool-card" href="https://sca-bench.github.io/">
    <div class="tool-card__head">
      <img class="tool-card__logo" src="/img/tools/sca-benchmark.svg" alt="SCA Bench logo" width="44" height="44" loading="lazy">
      <h2 class="tool-card__title">SCA Bench</h2>
    </div>
    <p class="tool-card__desc">SCA(소프트웨어 구성 분석) 도구의 정확도를 사람이 큐레이션한 정답 데이터로 측정한 리더보드입니다. 의존성, 컨테이너 이미지, 바이너리, 파일 라이선스, 도달성, AI 모델 파일, SBOM 품질을 오픈소스 도구 10종으로 비교합니다. 독립 조직 sca-bench 에서 운영하며, 운영자가 BomLens 메인테이너라는 이해관계를 리더보드에 밝힙니다.</p>
    <div class="tool-card__meta">sca-bench.github.io, 2026-12 회차</div>
  </a>
</div>
