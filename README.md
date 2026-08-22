# SmartWalkCoach

SmartWalkCoach is an Android research prototype that uses stage-specific AI agents to support outdoor walking before, during, and after a walk. It combines natural-language route planning, map and POI services, contextual walking support, and post-walk reflection in one orchestrated experience.

## Research publication

**Xianzhe Zhang et al.** “SmartWalkCoach: Designing and Evaluating an Agentic AI System for Context-Aware Outdoor Walking Support.” *Proceedings of the 31st International Conference on Intelligent User Interfaces (IUI ’26)*, pp. 1004–1018.

- ACM DOI: [10.1145/3742413.3789170](https://doi.org/10.1145/3742413.3789170)
- Preprint: [arXiv:2605.14628](https://arxiv.org/abs/2605.14628)

## System overview

- **Geography Agent:** interprets walking preferences, retrieves nearby POIs, and proposes a route.
- **Accompany Agent:** provides context-aware information and motivational support during the walk.
- **Summary Agent:** supports post-walk reflection and summarises the walking experience.
- **Android application:** integrates agent interactions, route visualisation, location tracking, and optional health-data sources.

The system was evaluated in an in-the-wild AB/BA crossover study with 12 participants. The Information + Motivation condition produced stronger positive feelings and higher user-experience ratings than Information Only; see the paper for the full protocol, statistics, and limitations.

## Local configuration

1. Copy `local.properties.example` to `local.properties`.
2. Add your own AI endpoint, AI API key, AMap Web Service key, and AMap Android SDK key.
3. Open the project in Android Studio and build the `app` module.

`local.properties` is excluded from version control. Do not commit credentials. Keys embedded in a mobile app can still be extracted from a compiled APK, so a production deployment should proxy privileged API calls through a backend and restrict provider keys by application, package, signature, quota, and domain where supported.

## Security note

Earlier revisions contained hard-coded development credentials. Those credentials should be treated as compromised and revoked or rotated; removing them from the current source does not remove them from Git history.
