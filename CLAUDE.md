# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository stores cron job configurations and related config files, organized by machine/host. It serves as version-controlled backup and documentation of scheduled tasks.

## Structure

- Each subdirectory represents a machine (e.g., `macbook/`)
- `brewjobs.txt` — crontab entries (install with `crontab macbook/brewjobs.txt`)
- `logrotate.conf` — logrotate configuration for rotating cron job logs

## Current Setup (macbook)

Three daily cron jobs run sequentially at 3am, 4am, and 5am:
1. `brew update` — fetches latest Homebrew formulae
2. `brew upgrade` — upgrades installed packages
3. `logrotate` — rotates the brew log (7-day retention, compressed)

All output logs to `~/logs/cronjobs/brew.log`.
