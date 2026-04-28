# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-04-28

### Added
- Initial SKILL.md with 4-phase workflow (skeleton discovery → emergence → collision → loop-back)
- Engineering Practices section (phase artifacts, anchor concept locking, parallel collision patterns)
- Bilingual README (EN + ZH)
- MIT License
- Claude Code plugin marketplace structure (`.claude-plugin/marketplace.json` + `plugin.json`) so the repo can be installed via `/plugin marketplace add aquarius-wing/dubito` followed by `/plugin install dubito@dubito`
- Three documented installation paths: official `/plugin` command, local marketplace via `git clone`, and paste-into-LLM (no install)
