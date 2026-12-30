<div align="center">

  <!-- Replace with the final Lunar Launcher logo asset when available. -->
  <img src="assets/lunar-logo.png" width="104" alt="Lunar Launcher logo">

  # Lunar Launcher

  **Your game library, downloads, and gaming community — together in one desktop launcher.**

  [![Platform](https://img.shields.io/badge/platform-Windows-3787e5?style=flat-square&logo=windows&logoColor=white)](#getting-started)
  [![Built with Electron](https://img.shields.io/badge/built%20with-Electron-9feaf9?style=flat-square&logo=electron&logoColor=111111)](#technology)
  [![UI](https://img.shields.io/badge/interface-React-61dafb?style=flat-square&logo=react&logoColor=111111)](#technology)
  [![Project](https://img.shields.io/badge/project-Lunar-9b8cff?style=flat-square)](#about-lunar-launcher)

  [**Download Lunar Launcher**](https://github.com/parsa1991/LunarLauncher/releases) ·
  [**Features**](#features) ·
  [**Screenshots**](#screenshots) ·
  [**Report an issue**](https://github.com/parsa1991/LunarLauncher/issues)

</div>

<p align="center">
  <!-- Suggested asset path: docs/images/home.webp -->
 <img width="1919" height="1032" alt="image" src="https://github.com/user-attachments/assets/fb8f355d-962d-4e89-bd9e-40f2cc4cc08a" />

</p>

---

## About Lunar Launcher

Lunar Launcher is a desktop game launcher built to bring your games and gaming activity into one place. It combines a game catalogue, a personal library, and a torrent-based download experience with social features — all inside a unified interface.

Discover games, open dedicated game pages, manage downloads, and keep track of the games in your library. Lunar is designed around the idea that a launcher should be more than a download window: it should be a place to organize your collection and connect with other players.

The interface brings together **Home**, **Catalogue**, **Library**, and **Downloads**, with game-focused pages that keep important information and actions close at hand.

> [!IMPORTANT]
> **Download responsibly.** Lunar Launcher is a download and library-management application, not a source of permission to obtain copyrighted games without authorization. Only download, share, or distribute games and files when you have the legal right to do so. Respect copyright law and the terms that apply in your region.

---

## Getting Started

1. Download the latest official Lunar Launcher release from the [GitHub Releases page](https://github.com/parsa1991/LunarLauncher/releases).
2. Open the installer or packaged application provided with that release.
3. Launch Lunar Launcher and explore the Home, Catalogue, Library, and Downloads sections.
4. Sign in or configure your profile if the current release provides account access.

> [!NOTE]
> Installation steps and available packages may change between releases. Always use the instructions published alongside the specific version you download.

---

## Features

### Discover & Browse Games

Explore games through a dedicated catalogue and a home page designed to surface games worth checking out.

- **Game catalogue:** Browse the available game collection in one place.
- **Featured games:** Give selected titles a prominent place on the home screen.
- **Dedicated game pages:** Open a game to see its artwork, description, release information, and available actions.
- **Quick navigation:** Move between Home, Catalogue, Library, and Downloads from the main navigation.

<p align="center">
  <img width="1919" height="1032" alt="image" src="https://github.com/user-attachments/assets/3bc6e7c7-e400-49cd-adaf-c413a2d7b5af" />

</p>

### Game Library

Keep your collection organized and make it easy to return to the games you have installed.

- **Personal library:** Keep your games together in a dedicated section.
- **Game details:** View a game's artwork and information from its library page.
- **Playtime and activity:** See recorded playtime and the last-played information when available.
- **Achievements:** Display achievement progress and unlocked achievements when supported by the game or its integration.

<p align="center">
  

</p>

### Torrent Downloads

Lunar Launcher includes a torrent-based download workflow with controls for choosing what gets downloaded and where it is stored.

- **Torrent download source:** Use the download workflow for supported torrent sources.
- **Selective file downloading:** Review the files included in a download and choose the files you need.
- **Storage selection:** Choose an available drive and review its free-space information.
- **Custom download path:** Set the folder used to store downloaded files.
- **Download management:** Access your download activity from the dedicated Downloads section.

<p align="center">
  <img width="1919" height="1033" alt="image" src="https://github.com/user-attachments/assets/c62ff933-d3d7-4c32-875a-6d994a416c52" />

</p>

> [!WARNING]
> Only open downloaded files from sources you trust. A torrent's contents are provided by third parties; verify the source and files before running installers or executables.

### Social & Community

Gaming is better when your friends are part of it. Lunar Launcher brings social elements into the launcher experience.

- **Profiles:** Give players a place to represent themselves.
- **Friends:** Keep up with people in your gaming circle.
- **Social presence:** Make friends and player activity part of the launcher experience.
- **Connected experience:** Bring social features alongside your game library and downloads.

<p align="center">
 <img width="1917" height="1036" alt="image" src="https://github.com/user-attachments/assets/bc6b5566-3f41-44fc-a772-711ed573898a" />

</p>

---

## Screenshots

A closer look at the Lunar Launcher experience.

| Home | Game page |
|:---:|:---:|
| <img width="1911" height="1024" alt="image" src="https://github.com/user-attachments/assets/068a8eb5-8ead-4e74-9f8f-c482facbfd85" />

 | <img width="1911" height="1024" alt="image" src="https://github.com/user-attachments/assets/e103dadf-be9e-4de3-9f9b-f3a419c3b3b3" />
 |

| Download settings | Social |
|:---:|:---:|
| <img src="docs/images/download-manager.webp" alt="Lunar Launcher download settings" width="100%"> | <img src="docs/images/social.webp" alt="Lunar Launcher social interface" width="100%"> |

> **Screenshot assets:** Add the corresponding images under `docs/images/`, or update the paths above to match the filenames in your repository.

---

## Technology

Lunar Launcher is built as a desktop application using web technologies.

| Technology | Role |
| --- | --- |
| **Electron** | Desktop application runtime |
| **React** | User interface |
| **Vite** | Front-end development and build tooling |
| **Node.js** | JavaScript runtime and tooling |

The application is developed with a focus on a cohesive desktop experience, clear navigation, and a consistent interface across its main sections.

---

## Development

Contributions and thoughtful feedback are welcome.

Before making changes:

1. Check the existing [issues](https://github.com/parsa1991/LunarLauncher/issues) to avoid duplicating known work.
2. Keep changes focused and avoid unrelated UI or architectural rewrites.
3. Test the affected launcher flows, especially downloads, library actions, and account-related features.
4. Do not commit credentials, private keys, access tokens, or personal account data.

### Build from source

The exact development and packaging commands depend on the scripts configured in the current repository.

1. Install a supported version of Node.js.
2. Clone the repository:
   ```bash
   git clone https://github.com/parsa1991/LunarLauncher.git
   cd LunarLauncher
   ```
3. Install the dependencies using the package manager and lockfile used by the project.
4. Run the development or packaging script defined in `package.json`.

Check the repository's `package.json` before running commands; this README intentionally does not assume script names that may differ between branches or releases.

---

## Security, Feedback & Support

- **Report a bug:** Open an issue in the [GitHub issue tracker](https://github.com/parsa1991/LunarLauncher/issues). Include the app version, steps to reproduce the problem, and relevant error details. Remove personal information from logs and screenshots before sharing them.
- **Suggest a feature:** Describe the problem the feature would solve and how you expect it to work.
- **Download safety:** Use official Lunar Launcher release channels. Be cautious of unofficial installers, modified builds, and unexpected commands shared in comments or messages.
- **Account safety:** Never share your password, authentication tokens, or private account information in an issue or support conversation.

---

## Disclaimer

Lunar Launcher is an independent project. It is not affiliated with, endorsed by, or sponsored by game publishers or third-party platforms unless explicitly stated. Game names, logos, artwork, trademarks, and other third-party assets belong to their respective owners.

Availability of games, downloads, achievements, playtime tracking, and social functionality may depend on the relevant integrations, services, and the version of Lunar Launcher being used.

---

<div align="center">

  **Lunar Launcher**  
  Made with care by **PeryoseCo**.

  [GitHub](https://github.com/parsa1991/LunarLauncher) ·
  [Releases](https://github.com/parsa1991/LunarLauncher/releases) ·
  [Issues](https://github.com/parsa1991/LunarLauncher/issues)

</div>
