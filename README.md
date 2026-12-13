I build data platforms. Here are two decisions I made about what to collect and how to interpret it.

**[Metis](https://github.com/ay-mich/metis)** measures the cost and reliability of AI coding agents without needing to read anyone’s code. By default, it drops prompts and responses before they reach Redpanda or PostgreSQL. [System architecture](https://github.com/ay-mich/metis/blob/main/docs/ARCHITECTURE.md)

**[Kleio](https://github.com/ay-mich/kleio)** tracks GitHub traffic and package downloads from PyPI and npm. A day with zero visits counts towards a trend. A missing day stays unknown. [How reporting windows work](https://github.com/ay-mich/kleio#package-downloads)

### More of my work

- **[Palla](https://github.com/ay-mich/palla)** masks sensitive data locally. [Define a masking policy in Python](https://github.com/ay-mich/palla/blob/v0.2.0/examples/03_advanced_policies.py)
- **[ASX Shorts](https://github.com/ay-mich/asxshorts)** turns ASIC short position reports into datasets. [Analyse reports with Polars](https://github.com/ay-mich/asxshorts/blob/v0.1.3/examples/04_polars_integration.py)
- **[Klados](https://github.com/ay-mich/klados)** flags Git worktrees worth keeping, even when only ignored files remain. [Cleanup safeguards](https://github.com/ay-mich/klados#cleanup)
- **[Metron](https://github.com/ay-mich/metron)** tracks Android screen time on the device using Kotlin and SQLite. [Privacy and storage](https://github.com/ay-mich/metron/blob/main/docs/privacy.md)
