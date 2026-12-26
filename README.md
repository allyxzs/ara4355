# 💬 ARA 4355 · Planner · Dubbing & Subtitles

[![CI](https://github.com/allyxzs/ara4355/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4355/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara4355/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara4355/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara4355/)

## About
A local-first, trilingual screen agent for **Dubbing & Subtitles** in the **Planner** role. Plan tasks, deadlines, budget and countdown.

- 💬 Lip sync
- 💬 Subtitle timing
- 💬 Voice direction
- 💬 Glossary

## Screenshot
![ARA 4355 screenshot](docs/screenshot.png)

## Demo
![ARA 4355 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational tool only: it does not download or redistribute protected works.

## Development
Crystal is the primary language: the tested core lives in `src/ara4355.cr` with specs in `spec/ara4355_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
