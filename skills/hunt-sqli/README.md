# hunt-sqli

[![SkillzBench](https://skillzbench.com/api/badge/hunt-sqli)](https://skillzbench.com/skills/hunt-sqli)

Hunting skill for sqli vulnerabilities. Built from 29 cited public bug bounty reports including modern NoSQL injection (Rocket.Chat CVE-2021-22911 MongoDB $regex, Mongoose ORM CVE-2024-53900 $where bypass), modern ORM raw-fragment SQLi (Django CVE-2024-42005, Sequelize GHSA-wrh9-cjv3-2hpw), second-order SOQL injection (HackerOne Salesforce), time-based blind SQLi in GraphQL resolvers, and SQLi on OIDC-proxy backends. Use when hunting SQLi on any target. Dedicated NoSQL operator injection (MongoDB/CouchDB $where/$regex/$ne) is owned by hunt-nosqli — NoSQL appears here only as adjacent ORM/WAF context.

Mirrored from [skillzbench.com/skills/hunt-sqli](https://skillzbench.com/skills/hunt-sqli) — Trust Score, benchmarks and install options live there.
