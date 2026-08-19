<!--
Antergos NeXT org profile
Uses picture + prefers-color-scheme for light/dark aware header banner
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/banner-dark.svg">
    <img src="img/banner-light.svg" alt="Antergos NeXT banner" width="720">
  </picture>
</p>

> *"I think it's fine so long as it's clear that your project is your own and not affiliated with the original. Have fun!"* — Dustin (original Antergos founder)

---

# ANTERGOS‑NEXT INFRASTRUCTURE MIGRATION NOTICE  
**Planned Change — Effective Upon Completion of Migration**

The Antergos‑NeXT project is preparing a full migration from GitHub to our new self‑hosted Gitea forge.  
This follows upstream direction: Artix Linux uses Gitea as its official forge, and Antergos‑NeXT will align with that standard.

All active development, CI/CD, ISO tooling, and package work will move to our NAS‑backed Gitea infrastructure once the migration is finalized.

This notice explains what will change, what will remain, and how contributors should prepare.

---

## Summary of Planned Changes
- All development will move to the new Gitea forge.  
- All existing GitHub repositories will be archived after migration.  
- The GitHub organization will remain online, but will transition into a **bug‑tracker‑only** org.  
- A new repository named **bug-tracker** will be created on GitHub for users who prefer GitHub or follow upstream policies.  
- All code, pipelines, and releases will live on the self‑hosted forge.

---

## Why Gitea?
Antergos‑NeXT follows upstream direction.  
Artix Linux uses Gitea as its official forge, and we will maintain compatibility with upstream workflows, tooling, and contributor expectations.

Gitea provides:
- Full control over infrastructure  
- Faster CI/CD execution  
- Custom theming and branding  
- Integrated package and ISO pipelines  
- A unified backend for ArchWeb and repo metadata  

---

## New Official Forge (Active Development)
All development will occur at:

**https://antergos-nas.taild4360b.ts.net**

This includes:
- Source code  
- Issues (primary tracker on Gitea)  
- Pull requests  
- Releases  
- ISO build pipelines  
- Package metadata  
- CI/CD logs  

---

## GitHub Organization Status (Future State)
The GitHub org will remain online, but its role will change after migration.

### What will remain:
- The organization itself  
- A new repository named **bug-tracker**  
- Archived historical repositories  
- Public visibility for users who prefer GitHub  

### What will change:
- All existing repositories will be archived  
- No new development will occur on GitHub  
- GitHub will become a **secondary issue tracker** only  
- Users who dislike Gitea may continue filing issues on GitHub

---

## Contributor Instructions
Once migration is complete:

1. Update your Git remotes:
   ```bash
   git remote set-url origin https://antergos-nas.taild4360b.ts.net/Antergos-NeXT/<repo>
   ```

2. File issues on the new forge unless you specifically need GitHub.

3. Re‑open any active issues or PRs on the new platform.

---

## Notes
- CI/CD runners are already operational on the new infrastructure.    
- Package repository exposure via Funnel is being tested.  
- ISO build pipelines will run on NAS hardware for improved performance.

---

## Closing Statement
This migration will align Antergos‑NeXT with upstream standards while preserving GitHub as a fallback for users who prefer it.  
The project’s future development will be fully independent and self‑hosted.

**— Antergos‑NeXT Maintainer Team**

## 🔵 The lineage continues

- The **Antergos name** and **logo** — carried forward with Dustin's blessing
- The **Calamares installer** — mature, upstream-supported, online mode (BYODE script for bare-system offline installs)
- A modern Arch-like live environment that just works
- **Community-driven development** — contributions welcome

## 🟢 What makes NeXT its own

- **Artix Linux** base with **Dinit** (switchable via changing-init.md) instead of Arch/systemd
- **Calamares** as the primary installer — online (netinstall with multiple DEs) + BYODE offline script
- **KDE Plasma** as the default desktop environment (GNOME removed — systemd dependency)
- **buildiso (artools)** for ISO builds
- **Modern CI** — all packages auto-built and deployed to gh-pages
- **Antergos branding** throughout — about dialog, installer theme, default branding fallback
- **Antergos Layan theme** — Kvantum, SDDM, GRUB theme, plasma plasmoids, Konsole, Yakuake skin

## 🟡 Not a museum piece

This isn't a 1:1 replica of the 2019 ISO. Cnchi is retired (too unstable to maintain), outdated design choices and unmaintainable packages are gone, and systemd stays out. The past informs, it doesn't confine.

## 🐧 Why not systemd?

Antergos NeXT uses Dinit — it's lightweight, fast, and stays out of the way. Artix provides Dinit, OpenRC, Runit, and S6; we chose Dinit as the supported default because OpenRC has service-enable bugs on installed systems. You can switch to another init via [`changing-init.md`](https://github.com/Antergos-NeXT/antergos-iso/blob/master/docs/changing-init.md) in the ISO repo.

---

## Repos

| Repo | Description |
|------|-------------|
| [**antergos-iso**](https://github.com/Antergos-NeXT/antergos-iso) | Live ISO build — Artix Linux, KDE Plasma, Calamares, Dinit |
| [**antergos-packages**](https://github.com/Antergos-NeXT/antergos-packages) | Custom package repository with CI |
| [**cnchi-next**](https://github.com/Antergos-NeXT/cnchi-next) | Graphical installer for Arch Linux — GTK4 fork (unmaintained, kept for reference) |
| [**antergos-welcome**](https://github.com/Antergos-NeXT/antergos-welcome) | Welcome screen for Antergos NeXT live ISO |

---

<details>
<summary><b>📜 Fun fact — the name saga</b></summary>

This project launched as **Antergos NeXT** — a direct nod to the original. After a request from a former team member (who was not Dustin), it was temporarily renamed to **Pulsar Linux** to avoid legal headache. But when Dustin Falgout — one of the three original Antergos developers — heard about it, he gave his explicit blessing for this technical successor to use the Antergos name:

> *"I think it's fine so long as it's clear that your project is your own and not affiliated with the original. Have fun!"*

</details>

> **⚠️ To any press reading this:** If you see an article claiming Antergos NeXT is abandoned, it's outdated. During the brief rename to *Pulsar Linux* (before Dustin's blessing came through), some outlets assumed the project died. It didn't. Name changed back, installer got upgraded, development is active. Check the commit history.

<details>
<summary><b>🔧 Technical details</b></summary>

- **Base**: Artix Linux with Dinit
- **ISO build**: `buildiso` (artools) with custom pacman config and package overlay
- **Installer**: Calamares (Qt6, C++, online netinstall with multiple DEs)
- **Desktop**: KDE Plasma (default)
- **Init**: Dinit (switch to OpenRC/Runit/S6 via changing-init.md)
- **Boot**: GRUB (BIOS + UEFI)
- **Packaging**: All custom packages built via GitHub Actions, hosted on gh-pages
- **Repo layout**: Flat URL (`https://antergos-next.github.io/antergos-packages/`) — no arch subdirectory
- **Signing**: Commits GPG-signed with the maintainer key `F1D8F02C5E929F3FE0424EE897F813D238CF0DBB`. Repo DB signed with the dedicated packaging key `AA644A095D2AF5F950FADB57C51BFE8D3A985236` — shipped via the `antergos-next-keyring` package. Clients use `SigLevel = DatabaseRequired PackageOptional`.
- **Easter egg**: the synthwave wallpaper
- **Maintainer**: Solo (Michał), recovering from ankle injury — updates may be slow

</details>

---

## This is a **technical successor** to Antergos — an independent effort carrying the name and logo forward with Dustin Falgout's blessing. It is **not affiliated with, endorsed by, or connected to** the original Antergos project or its developers, and it is not a sanctioned continuation of it.

---

<p align="center"><sub><i>Maintained solo by Michał. Updates may be slow — be patient, or better yet, contribute.</i></sub></p>
