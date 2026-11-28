<!--
  Public organization profile for Solution-WCMD.
  GitHub renders this file from .github/profile/README.md.
-->

<div align="center">
  <img src="assets/hero.svg" width="100%" alt="SolutionWCMD: an original story-driven universe, with Solution as the game at its center" />
</div>

<p align="center">
  <a href="https://www.solutionwcmd.com/"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://store.steampowered.com/app/4055070/SolutionWCMD/?utm_source=github&amp;utm_medium=social&amp;utm_campaign=wishlist&amp;utm_content=organization-profile"><strong>Wishlist SolutionWCMD on Steam</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@SolutionWCMD"><strong>YouTube</strong></a>
  &nbsp;·&nbsp;
  <a href="#the-universe"><strong>The universe</strong></a>
  &nbsp;·&nbsp;
  <a href="#public-entry-points"><strong>Public repositories</strong></a>
  &nbsp;·&nbsp;
  <a href="#contributing"><strong>Contributing</strong></a>
</p>

<p align="center">
  <img alt="Original universe" src="https://img.shields.io/badge/ORIGINAL_UNIVERSE-7357D8?style=for-the-badge&labelColor=090A10" />
  <img alt="Story-driven 2D game" src="https://img.shields.io/badge/STORY--DRIVEN_2D-D93245?style=for-the-badge&labelColor=090A10" />
  <img alt="Unity 6" src="https://img.shields.io/badge/UNITY_6-F1C65A?style=for-the-badge&labelColor=090A10&logo=unity&logoColor=white" />
  <img alt="Independent production" src="https://img.shields.io/badge/INDEPENDENT_PRODUCTION-3FC6FF?style=for-the-badge&labelColor=090A10" />
</p>

<a id="the-universe"></a>

## The game and its universe

Our first game, **Solution – Where Charm Meets Dread**, is listed on Steam as **SolutionWCMD**. Play as Vey, a corrupted drone, and find a route through the bunker with Nait. Recovered documents, environmental puzzles, stealth and combat shape this original 2D horror adventure. [Explore the game](https://www.solutionwcmd.com/solution/) · [Find it on itch.io](https://solutionwcmd.itch.io/solutionwcmd)

The wider **SolutionWCMD** universe spans interactive stories, visual development, standalone experiences and the technology we build for them.

Deep beneath a ruined surface, **Vey** and **Nait** are trapped in a bunker built as a sanctuary and enforced as a prison. Their attempt to escape becomes a search for truth about the bunker, their past, and the presence that appears to be guiding them.

<a href="https://www.solutionwcmd.com/">
  <img src="assets/solution-key-art.webp" width="100%" alt="Solution key art showing Vey, Nait, guards, holographic drones, and a security droid during a bunker confrontation" />
</a>

<p align="center">
  <sub>Official SolutionWCMD project key art.</sub>
</p>

<p align="center">
  <strong>Stealth and puzzles</strong>
  &nbsp;·&nbsp;
  <strong>Pursuit sequences</strong>
  &nbsp;·&nbsp;
  <strong>Close combat</strong>
  &nbsp;·&nbsp;
  <strong>Environmental storytelling</strong>
  &nbsp;·&nbsp;
  <strong>Psychological horror</strong>
</p>

<div align="center">
  <img src="assets/corruption-signal.svg" width="100%" alt="Animated corruption signal transmission" />
</div>

## More than one executable

The universe is developed as one connected production rather than a collection of disconnected outputs.

- **Narrative and canon:** characters, locations, continuity, world rules, dialogue, scene intent, and long-form story architecture.
- **Playable production:** player control, puzzles, stealth, pursuit, combat, camera language, pacing, audio, and scene implementation.
- **Visual development:** canon-faithful characters, environments, props, UI, illustrations, animation, and production references.
- **Technology and platform:** Unity foundations, project-specific tooling, web experiences, backend services, automation, documentation, and release infrastructure.
- **Public experiences:** selected packages, experiments, game-jam work, and platform components that can stand on their own.

<div align="center">
  <img src="assets/universe-map.svg" width="100%" alt="Map connecting SolutionWCMD narrative, game, visual development, systems, web services, and public work" />
</div>

## One connected production

Story, art, and implementation are not treated as isolated handoffs. Narrative scenes are evaluated against player agency, pacing, interaction, camera behavior, animation, and engine constraints. Visual work follows approved references so that characters and environments remain consistent across illustrations, sprites, UI, and playable scenes. Reusable systems support the production without replacing project-specific direction.

<div align="center">
  <img src="assets/story-transmission.webp" width="100%" alt="A three-panel strip of SolutionWCMD visual development showing the bunker, the SolutionWCMD logo artwork, and a glitching Nait" />
</div>

<p align="center">
  <sub>Selected visual-development material from the SolutionWCMD reference library, including the current brand logo artwork.</sub>
</p>

<a id="public-entry-points"></a>

## Public entry points

The core game, narrative, art-production, and internal infrastructure repositories remain private while they are actively developed. The public repositories expose reusable foundations, selected experiences, and the platform surrounding the universe.

| Repository | Purpose | Main technology |
| --- | --- | --- |
| [**Solution.Common**](https://github.com/Solution-WCMD/SolutionWCMD-Common) | Reusable Unity foundation with shared utilities, patterns, abstractions, documentation, releases, and UPM installation. | `C#` · `Unity` |
| [**Duke Recovery**](https://github.com/Solution-WCMD/SolutionWCMD-DukeRecovery) | Keyboard-first, terminal-aesthetic puzzle experience created for the Together Java Game Jam and designed to exist inside the Solution universe. | `Java 21` · `Gradle` · `Swing` |
| [**SolutionWCMD Frontend**](https://github.com/Solution-WCMD/SolutionWCMD-Frontend) | Public web presence and presentation layer for the SolutionWCMD universe. | `Angular` · `TypeScript` |
| [**SolutionWCMD Email Microservice**](https://github.com/Solution-WCMD/SolutionWCMD-EmailMicroservice) | Focused, stateless service for validated contact and application requests, packaged for containerized deployment. | `Java 21` · `Javalin` · `Docker` |

## Technology across the universe

**Game and interactive production**

<p>
  <img alt="Unity" src="https://img.shields.io/badge/Unity_6-000000?style=flat-square&logo=unity&logoColor=white" />
  <img alt="C sharp" src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img alt="Universal Render Pipeline 2D" src="https://img.shields.io/badge/URP_2D-222222?style=flat-square&logo=unity&logoColor=white" />
  <img alt="Cinemachine" src="https://img.shields.io/badge/Cinemachine-343434?style=flat-square&logo=unity&logoColor=white" />
  <img alt="Shader Graph" src="https://img.shields.io/badge/Shader_Graph-5C2D91?style=flat-square&logo=unity&logoColor=white" />
</p>

**Web, services, and delivery**

<p>
  <img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Java" src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>

## Production principles

1. **Canon remains a source of truth.** Character, world, and scene decisions stay traceable to approved narrative and visual references.
2. **A scene must work as a game.** Strong prose is not enough if the result fails under player control, pacing, interaction, camera, or engine limits.
3. **Visual identity is preserved.** Existing designs are reproduced faithfully instead of being casually reinterpreted between assets.
4. **Shared systems earn their abstraction.** Reusable tooling should remove repeated work without burying an independent production in ceremony.
5. **Public work should be useful on its own.** Open packages and experiences are documented, versioned, and maintained as real projects.

<a id="contributing"></a>

## Contributing

Contribution rules, target branches, and licenses are repository-specific. Before beginning substantial work, open an issue in the relevant public repository so scope and direction can be aligned with the maintainers.

The characters, narrative, logo, illustrations, key art, and other original universe assets are project intellectual property. A public source-code license does not automatically grant rights to reuse those assets. See the [visual asset notice](../ASSET-NOTICE.md).

<p align="center">
  <a href="https://www.solutionwcmd.com/">
    <img alt="Visit the SolutionWCMD website" src="https://img.shields.io/badge/ENTER_THE_UNIVERSE-Website-F1C65A?style=for-the-badge&labelColor=090A10" />
  </a>
  <a href="https://www.youtube.com/@SolutionWCMD">
    <img alt="Watch SolutionWCMD on YouTube" src="https://img.shields.io/badge/FOLLOW_THE_TRANSMISSION-YouTube-D93245?style=for-the-badge&labelColor=090A10&logo=youtube&logoColor=white" />
  </a>
</p>

<div align="center">
  <img src="assets/footer.svg" width="100%" alt="Where Charm Meets Dread. The transmission continues." />
</div>

<p align="center">
  <sub>SolutionWCMD, Solution, their characters, narrative, and original artwork are protected project assets. Code licenses are defined per repository.</sub>
</p>
