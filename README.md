# Deploy Jekyll Locally

> Cross-platform helper scripts and documentation for running a Jekyll site locally.

This repository collects setup guidance and platform-specific scripts for installing dependencies and serving a Jekyll site during local development.

## Quick start

Install Ruby, Bundler, and Jekyll for your platform, then run:

    bundle install
    bundle exec jekyll serve

Open the local URL printed by Jekyll, normally `http://127.0.0.1:4000`.

## Platform scripts

- macOS: `macSetup.sh`
- Ubuntu/Linux: `UbuntuSetup.sh`
- Windows: `windowsSetup.cmd`

Use the scripts only after reviewing them for your environment. They are convenience scripts, not a reproducible package manager or security boundary.

## Status

This is an older utility repository. The instructions are preserved for historical use and may require updates for current Ruby, Bundler, Jekyll, and operating-system versions.