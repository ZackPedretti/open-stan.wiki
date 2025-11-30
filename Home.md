# 🚌 Open STAN — Home
Open STAN is an open-source, community-driven REST API that exposes public transport data for Nancy, France.
Because STAN does not offer a public developer API, this project reverse-engineers the endpoints used by the official website and provides them through a clean, documented, and stable REST interface.

[French version | Version française](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Home)

---

# 🚀 Quick Links
- [What is Open STAN?](#what-is-open-stan)
- [Installation](https://github.com/ZackPedretti/open-stan/wiki/EN-Installation)
- [Usage Guide](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Usage-Guide)
- [Under the Hood](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Under-the-Hood)
- [Architecture](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Architecture)
- [Contributing](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Contributing)
- [Tests](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Tests)

Open STAN makes it easy for developers, researchers, and local community projects to build tools, dashboards, and applications using real-time mobility data.

# What is open-stan
Open STAN is a community-driven, open-source REST API that centralizes and normalizes public transit data for Nancy, France. Unlike projects that rely on a published public API, Open STAN was created by reverse-engineering the STAN website to extract the endpoints the web frontend uses, then wrapping that data in a stable, developer-friendly REST interface.

## Why this project exists
- STAN’s official data is not published as a public API. The website exposes the information, but not in a convenient, documented form for developers.
- Open STAN makes that data easy to consume by normalizing responses, providing consistent endpoints (lines, stops, schedules, real-time arrivals), and offering a lightweight, self-hostable service.

## Who it’s for
- Developers building transit apps or dashboards for Nancy.
- Researchers and hobbyists who want programmatic access to local mobility data.
- Local community projects that benefit from open, reusable transport data.

## Key characteristics
- Derived from the STAN website’s frontend requests — the project documents and centralizes the endpoints used by the official site.
- Lightweight & self-hostable — run it locally or on your own server.
- Open source — contributions, issue reports, and forks are welcome under MIT / Apache-2.0 dual licensing.
- Practical — exposes easy endpoints for lines, stops, schedules and near-real-time arrivals so you can build quickly.

## A short note on ethics & usage
Open STAN obtains data from what is publicly available on the STAN website; however, please be considerate: respect the original service’s terms of use, avoid abusive scraping patterns, and apply sensible caching and rate limits. If STAN publishes an official API in the future, this project can adapt to use that instead.