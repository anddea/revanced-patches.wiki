> [!NOTE]
> If your project relates to this one in any way, please [reach out](https://github.com/anddea/revanced-patches/issues) so we can add it to the list.

> [!IMPORTANT]
> - Check the **[contributors](https://github.com/anddea/revanced-patches/graphs/contributors)** of this project.  
> - Check the credits for the **[icons](https://github.com/anddea/revanced-patches/wiki/Icons)**.

For other patches for different apps: \
[Patch Bundle Registry](https://patch-bundles.jmancentral.com/) by Jman

[Awesome Morphe](https://github.com/nvbangg/awesome-morphe) by nvbangg \
[Awesome ReVanced](https://github.com/Jman-Github/Awesome-ReVanced) by Jman

**Other projects that made this project possible**

These projects may or may not exchange features with one another. For more details, check their **credits** / **contributors** lists. There are people behind the code - not organizations or projects.

| Project | Contribution |
|---------|--------------|
| [External downloaders](https://github.com/anddea/revanced-patches/blob/ecee8d84216216a0f4d061d4e486ca3f9dda05b4/extensions/shared/src/main/java/app/morphe/extension/youtube/settings/preference/ExternalDownloaderVideoLongPressPreference.java#L55-L84) | integration |
| [Apktool](https://github.com/ibotpeaches/apktool) | tool |
| [ARSCLib](https://github.com/REAndroid/ARSCLib) | tool |
| [Gemini by Google](https://gemini.google.com/) | integration |
| [J2V8 by EclipseSource](https://github.com/eclipsesource/J2V8) | integration |
| [J2V8 by YNAB](https://github.com/ynab/J2V8) | integration, fork of EclipseSource |
| [jadx](https://github.com/skylot/jadx) | tools |
| [JetBrains](https://www.jetbrains.com/) | tools |
| [Morphe](https://morphe.software/) | adaptation, tools, fork of ReVanced, from ReVanced contributor |
| [morphe-portal-patch](https://github.com/andronedev/morphe-portal-patch) | adaptation, fork of Morphe |
| [Return YouTube Dislike](https://returnyoutubedislike.com/) | integration |
| [ReVanced Builder](https://github.com/reisxd/revanced-builder) | patching tool |
| [ReVanced Patch Bundles](https://github.com/Jman-Github/ReVanced-Patch-Bundles) | patching tool |
| [ReVanced](https://revanced.app/) | adaptation, fork of Vanced |
| [Reseam](https://reseam.app/) | adaptation, fork of ReVanced, from ReVanced contributors |
| [Revancify by Xisr](https://github.com/Xisrr1/Revancify-Xisr) | patching tool, fork of Revancify |
| [Revancify](https://github.com/decipher3114/Revancify) | patching tool |
| [ReX Patches](https://github.com/YT-Advanced/ReX-patches) | adaptation, fork of RVX |
| [RVX Builder](https://github.com/inotia00/rvx-builder) | patching tool, fork of ReVanced Builder |
| [RVX Legacy](https://github.com/DiogoGra/revanced-patches-legacy) | patches for YouTube `v19.16` |
| [RVX](https://github.com/inotia00/revanced-patches/tree/dev) by [inotia00](https://github.com/inotia00) | adaptation, fork of ReVanced |
| [SponsorBlock](https://sponsor.ajay.app/) | integration |
| [Team NewPipe](https://github.com/TeamNewPipe) | adaptation |
| [URV Manager](https://github.com/Jman-Github/Universal-ReVanced-Manager) | patching tool |
| [Yandex VOT](https://github.com/ilyhalight/voice-over-translation) | adaptation & integration, based on [VOT by Yandex](https://browser.yandex.ru/c/video-translation) |
| [yt-dlp](https://github.com/yt-dlp) | adaptation |
| **Vanced** | adaptation |
| **YouTube and YT Music by Google** | main actor |


```mermaid
graph TD
    %% Base Lineage
    Vanced[YouTube Vanced] -->|Project Discontinued| ReVanced[ReVanced Project]
    
    %% Main Lineage Splitting
    ReVanced --> RVX[RVX<br>ReVanced Extended]
    ReVanced --> Morphe[Morphe Project]
    ReVanced --> Reseam[Reseam Patcher]

    %% Bidirectional Feature Sharing / Porting
    ReVanced <-->|Porting Features| RVX
    ReVanced <-->|Porting Features| Morphe
    ReVanced <-->|Porting Features| Reseam
    RVX <-->|Porting Features| Morphe
    RVX <-->|Porting Features| Reseam
    Morphe <-->|Porting Features| Reseam

    %% Styling and Layout Clean Up
    style Vanced fill:#3a1d3a,stroke:#f9f,stroke-width:2px,color:#fff
    style ReVanced fill:#1f2d42,stroke:#bbf,stroke-width:2px,color:#fff
    style RVX fill:#1b3a24,stroke:#dfd,stroke-width:2px,color:#fff
    style Morphe fill:#3b1e1e,stroke:#fdd,stroke-width:2px,color:#fff
    style Reseam fill:#3a351a,stroke:#ffd,stroke-width:2px,color:#fff
```
