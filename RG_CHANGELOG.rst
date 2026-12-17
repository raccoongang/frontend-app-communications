RG Changelog
############

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_,
and this project adheres to customized Semantic Versioning e.g.: `verawood-rg.1`

[Unreleased]
************

Fixed:
======
* Keep TinyMCE content styles off the Send an email page, so it uses the brand font and the
  editor surface gets its content styles (VERA-102). Vendors upstream ``master``'s
  ``tinyMCEStyles.js`` (openedx/frontend-app-communications#286) — drop it when we rebase onto
  a release that already contains that commit.

[release/verawood-rg.1] - 2026-12-08
************************************

Added:
======
* Sync the bulk-email TinyMCE editor surface with the live dark ``theme-variant`` cookie (ENG-63)

Removed:
========
* codecov CI action — the fork has no codecov project, so the step failed every run (VERA-6)
