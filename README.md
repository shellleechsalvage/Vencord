<a id="top"></a>

<div align="center">

# Vencord

**The Discord mod that feels like Discord should have shipped it.**

200+ plugins, themes, custom CSS and a standalone client — lightweight, no account required and no data
sent anywhere.

[![Version](https://img.shields.io/badge/version-1.13.2-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-GPL--3.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_Installer-2ea043?style=for-the-badge&logo=discord&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## Why Vencord

Vencord patches the official Discord client instead of replacing it. You get the same UI, the same
servers and the same friends list — plus the features you keep wishing existed: message logging, themes,
fake nitro, proper folder management, silence when you need it.

It is a plugin host, not a fork. Updates are small, the installer is 15 MB, and everything can be removed
by repairing Discord.

## Popular plugins

| Plugin | What it does |
| --- | --- |
| **MessageLogger** | Keeps deleted and edited messages locally, with a searchable log |
| **FakeNitro** | Emotes anywhere, custom themes and stickers without a subscription |
| **BetterFolders** | Folder sidebar with unread counts and a dedicated view |
| **ImageZoom** | Scroll to zoom images, `Ctrl+click` to open the original |
| **SilentTyping** | Hides the typing indicator from everyone |
| **TypingIndicator** | Shows who is typing in the member list |
| **SpotifyControls** | Full Spotify player in the Discord UI |
| **PlatformIndicators** | Correct icons for the platform people are on |
| **ShowHiddenChannels** | Reveals channels you cannot read (names and topics) |
| **NoBlockedMessages** | Hides blocked users' messages completely |
| **ReadAllNotificationsButton** | One click to mark every server as read |

The full list is in **Settings → Vencord → Plugins** (200+ and growing).

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `VencordInstaller.exe` | One-click patch of your existing Discord install |
| **Portable** | `Vencord-1.13.2-portable.zip` | Installer plus Vesktop in one archive, nothing pre-installed |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

### GUI installer (recommended)

1. Download `VencordInstaller.exe` and run it.
2. Close Discord completely (check the tray).
3. Pick your Discord branch and press **Install**.
4. Start Discord — **Settings → Vencord** appears at the bottom of the sidebar.

### Vesktop (standalone client)

Prefer a separate app with its own updates and built-in screen share audio? Run `Vesktop.exe` from the
portable ZIP — it bundles Vencord and does not touch your official Discord install.

> Windows SmartScreen may warn about an unsigned installer: **More info → Run anyway**.

## Themes & CSS

Drop `.theme.css` files into `%APPDATA%\Vencord\themes`, then enable them under
**Settings → Vencord → Themes**. QuickCSS lets you paste snippets without a file.

## FAQ

<details>
<summary><b>Can I get banned for using Vencord?</b></summary>
Client mods are technically not covered by the Discord Terms of Service, but Vencord only changes the
local client — it does not automate actions, spam or use the API in unusual ways. Years of use across
millions of installs have produced no ban wave. Use common sense with plugins that automate behaviour.
</details>

<details>
<summary><b>Discord updated and Vencord stopped working / shows a warning.</b></summary>
Run the installer again and choose <b>Repair</b>. Vencord detects unsupported Discord versions and asks
you to update.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>
Run the installer → <b>Uninstall</b>, or repair Discord from its own installer. Your plugins and settings
stay in the Vencord folder until you delete it.
</details>

<details>
<summary><b>Does it work with BetterDiscord themes?</b></summary>
Yes, `.theme.css` files are compatible. BetterDiscord plugins are not — Vencord has its own plugin API.
</details>

<details>
<summary><b>Is my data sent anywhere?</b></summary>
No telemetry, no analytics. Settings are stored locally; MessageLogger keeps its database on your disk.
</details>

<details>
<summary><b>What about the Discord mobile app?</b></summary>
Vencord is desktop-only. On mobile, the closest equivalent is a patched client such as ReVanced.
</details>

## Feedback

Plugin ideas and bug reports go to [Issues](../../issues); screenshots of a broken plugin speed things
up.

## License

GPL-3.0. Based on the original [Vencord](https://github.com/Vendicated/Vencord) project by Vendicated
and contributors.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**Vencord — der Discord-Mod, der sich anfühlt wie Discord sein sollte.**

Über 200 Plugins, Themes, eigenes CSS und ein eigenständiger Client. Leichtgewichtig, kein Konto nötig,
keine Datenübertragung.

**Beliebte Plugins**

- **MessageLogger** — gelöschte und bearbeitete Nachrichten lokal archiviert
- **FakeNitro** — Emotes überall, Themes und Sticker ohne Abo
- **BetterFolders** — Ordner-Seitenleiste mit Ungelesen-Zähler
- **SilentTyping** — Tippanzeige für andere ausblenden
- **SpotifyControls** — Spotify-Player direkt in Discord
- **PlatformIndicators** — korrekte Plattform-Symbole

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Discord vollständig schließen (auch im Tray).
3. Installer starten, Discord-Version wählen, **Install** drücken.
4. Discord starten → **Einstellungen → Vencord**.

> Bei SmartScreen: **Weitere Informationen → Trotzdem ausführen**.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**Vencord — le mod Discord tel que Discord aurait dû le concevoir.**

Plus de 200 plugins, des thèmes, du CSS personnalisé et un client autonome. Léger, sans compte et sans
envoi de données.

**Plugins populaires**

- **MessageLogger** — messages supprimés et modifiés archivés en local
- **FakeNitro** — émotes partout, thèmes et stickers sans abonnement
- **BetterFolders** — barre latérale des dossiers avec compteur de non-lus
- **SilentTyping** — masque l'indicateur de frappe
- **SpotifyControls** — lecteur Spotify intégré à Discord
- **PlatformIndicators** — icônes de plateforme correctes

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Fermez complètement Discord (y compris dans la zone de notification).
3. Lancez l'installateur, choisissez la version de Discord, cliquez sur **Install**.
4. Ouvrez Discord → **Paramètres → Vencord**.

> SmartScreen : **Informations complémentaires → Exécuter quand même**.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 
