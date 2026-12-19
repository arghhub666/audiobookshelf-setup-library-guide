# Audiobookshelf Setup & Library Guide

An AI-agent skill for setting up [Audiobookshelf](https://audiobookshelf.org),
the open source self-hosted server for audiobooks, podcasts, and ebooks, and
for organizing a library so titles, series, and covers read correctly.

Audiobookshelf builds your library from your folders. Two books in one folder
become one merged book, a series without numbers sorts by alphabet, and an
author spelled two ways becomes two authors. This skill fixes the layout
before the first scan, then covers the install and everything after it.

## What the skill covers

- Folder layout the scanner reads: Author / Series / Book, one folder per
  book, series position, year, narrator, disc subfolders, numbered chapters
- Docker Compose install with the official image and the four mounts in the
  right places, including why `/config` must stay off network shares
- Metadata sources and precedence, Match for covers and descriptions
- Podcast libraries (flat structure) and ebook support, with its limits
- One account per listener, library visibility, and download permissions
- Official phone apps, offline downloads, and progress sync
- Backup schedule with copies kept off the server disk
- Access from outside the home: VPN first, HTTPS reverse proxy second
- Upgrades and fixes for merged books, wrong authors, and series order

## Get the skill

Available on Agensi for $2.99:
https://agensi.io/skills/audiobookshelf-setup-library-guide

## Notes

This is an independent guide, not affiliated with the Audiobookshelf
project. For version-specific details, the official documentation at
audiobookshelf.org is the source of truth. The skill is for collections you
own; it plans and checks, and you run the commands on your own server.
