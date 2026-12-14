# Awesome-Customer-Data-Management-CDM

## Top Customer Data Management (CDM) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Customer Data Platforms (CDP), Master Data Management (MDM), Identity Resolution, Event Collection Pipelines & Reverse ETL Activation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Customer Data Management (CDM)**. These tools unify fragmented customer records across CRMs, ERPs, web/mobile apps, and support systems into a single golden customer profile—handling identity resolution, event ingestion, consent governance, data quality deduplication, and real-time warehouse-to-SaaS activation.



**Examples** include Oracle Customer Data Management, Twilio Segment, Tealium, Reltio, Informatica MDM, Treasure Data, Amperity, mParticle, RudderStack, and Hightouch (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Customer Data Platforms (`RudderStack`, `Apache Unomi`, `Tracardi`, `Jitsu`, `Snowplow`), open-source Master Data Management & entity resolution (`Senzing`, `Zingg`, `Splink`, `Pimcore`), self-hosted CRM & customer hubs (`Twenty`, `EspoCRM`, `SuiteCRM`), and warehouse-native Reverse ETL & ELT sync engines (`Airbyte`, `Meltano`, `Grouparoo`) — ideal for data engineers, Martech architects, and privacy-focused organizations building sovereign customer data infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[Oracle Customer Data Management (Oracle Cloud CX)](https://oracle.com)** | Enterprise master customer data management cloud unifying B2B/B2C account hierarchies, AI-driven duplicate resolution, address cleansing, and cross-application profile governance. | Enterprise quote-based (typically $200,000+/year for enterprise CX/CDM suites) | No direct CX/CDM free trial; OCI Free Tier offers $300 in cloud credits for 30 days plus Always Free baseline compute/DB | ~$270B–$303B market cap ($71.8B TTM revenue) |
| **[Twilio Segment](https://segment.com)** | Leading cloud Customer Data Platform (CDP) collecting real-time web, mobile, and server events, enforcing Tracking Plan schemas, and routing unified profiles to 400+ destinations. | $120/month (Team Plan, includes 10,000 MTUs/month) | Free forever Developer Plan: up to 1,000 MTUs/month and 2 sources; Team Plan includes 14-day free trial | ~$25.6B–$29.2B market cap ($5.83B TTM revenue) |
| **[Informatica Intelligent MDM & Customer 360](https://informatica.com)** | AI-powered enterprise master data management suite unifying customer data governance, hierarchy management, survivorship rules, and data quality across hybrid clouds. | $200,000+/year for enterprise MDM/Customer 360 (~$130,000+/year baseline IDMC IPU allocation) | No direct MDM/360 free trial; 14-day free trial for generic cloud integration and Free Data Loader utility | ~$7.5B–$7.8B market cap ($1.68B TTM revenue) |
| **[Hightouch](https://hightouch.com)** | Composable CDP and Reverse ETL leader syncing modeled customer profiles, audiences, and real-time events directly from cloud data warehouses into CRM and ad platforms. | ~$350–$1,000+/month (Self-serve / Business tiers, up to 10+ active syncs) | Free forever tier: up to 2 active syncs, unlimited destinations, unlimited user seats, hourly sync frequency | $2.75B valuation ($100M ARR) |
| **[Reltio Connected Data Platform](https://reltio.com)** | Cloud-native, multi-domain Master Data Management (MDM) platform delivering real-time entity resolution, graph relationships, and golden customer records at enterprise scale. | $200,000+/year (scales to $2M+/year based on golden record volume) | Time-bound industry velocity pack test drives; Identity 360 tier capped at 10,000 person-data profile records | $1.7B last private valuation ($185M ARR; acquired by SAP) |
| **[Treasure Data](https://treasuredata.com)** | Enterprise Customer Data Cloud uniting batch and streaming ingestion, probabilistic/deterministic identity resolution, predictive AI scoring, and journey orchestration. | Five-figure to six-figure annual contracts (typically $60,000+/year based on stored profiles) | Complimentary enterprise Proof of Concept (POC) with corporate data; no self-serve 14-day trial | ~$1B valuation (~$105M–$126M est. ARR) |
| **[Amperity](https://amperity.com)** | AI-powered enterprise CDP specializing in patented machine-learning identity resolution (`AmpID`) to stitch messy retail, hospitality, and consumer records into unified profiles. | $50,000–$200,000+/year (consumption-based "Amps" for record processing and stitching) | Sales-led enterprise demo / scoped POC only; no self-serve free trial or free tier | $1B+ valuation (~$45M est. ARR) |
| **[Tealium AudienceStream & EventStream](https://tealium.com)** | Enterprise real-time CDP and tag/event management platform featuring patented visitor stitching, consent enforcement, and low-latency omnichannel activation. | $1,000/month ($12,000/year) base activation; $60,000–$150,000/year for EventStream + AudienceStream | 30-to-60 day structured enterprise Proof of Concept (POC) via sales; no self-serve free trial | ~$170M+ est. annual revenue (private, growth equity-backed) |
| **[RudderStack Cloud](https://rudderstack.com)** | Warehouse-native Customer Data Platform streaming real-time behavioral events into Snowflake, Databricks, and BigQuery alongside identity stitching and Reverse ETL. | $265/month ($225/month billed annually) for Core Growth; $1,000/month for Lookout Growth | Free forever Core tier: up to 250,000 events/month, 16+ SDK sources, 200+ destinations, basic Reverse ETL | ~$300M–$550M est. valuation (~$15M–$17M est. ARR) |
| **[mParticle](https://mparticle.com)** | Mobile-first enterprise customer data infrastructure platform providing real-time event validation, identity management (`IDSync`), and audience segmentation. | ~$156,000/year average ACV (scales to $375,000+/year based on event volume) | Sales-led custom demo / scoped POC only; no self-serve free trial or free tier | $300M acquisition valuation by Rokt (~$76M est. ARR) |



## Open-Source GitHub Projects



- **[RudderStack (`rudder-server`)](https://github.com)**  

  Open-source, warehouse-first Customer Data Platform written in Go that collects customer events from web/mobile/server SDKs and routes them to 200+ warehouses and SaaS tools.



- **[Snowplow](https://github.com)**  

  Enterprise-grade open-source behavioral data creation and customer event pipeline enforcing strict JSON/Iglu schema validation before landing rich data in cloud warehouses.



- **[Apache Unomi](https://github.com)**  

  OASIS CDP-compliant open-source Customer Data Platform managing customer profiles, real-time behavioral segmentation, scoring rules, and GDPR privacy consent.



- **[Tracardi](https://github.com)**  

  API-first open-source Customer Data Platform featuring a low-code visual workflow builder for real-time event ingestion, profile merging, and multi-channel triggers.



- **[Jitsu](https://github.com)**  

  Open-source Segment alternative built for developers to collect real-time customer clickstream events, enrich payloads, and stream directly to data warehouses and webhooks.



- **[Splink (UK Ministry of Justice)](https://github.com)**  

  Fast, accurate open-source probabilistic record linkage and entity resolution library at scale—ideal for deduplicating millions of customer records using Fellegi-Sunter models.



- **[Zingg](https://github.com)**  

  Open-source machine-learning entity resolution and master data deduplication engine built on Apache Spark for matching, linking, and mastering customer identities across silos.



- **[Twenty](https://github.com)**  

  Modern, open-source Salesforce alternative providing a clean, extensible customer data hub, custom object modeling, GraphQL/REST APIs, and activity timelines.



- **[Pimcore](https://github.com)**  

  Enterprise open-source Master Data Management (MDM), Product Information Management (PIM), and Customer Data Platform unifying multi-domain records and digital assets.



- **[Airbyte](https://github.com)**  

  Leading open-source data integration platform with 350+ connectors for centralizing fragmented CRM, ERP, billing, and support customer records into a unified warehouse.



- **[Meltano](https://github.com)**  

  Code-first, GitOps-friendly open-source ELT and data pipeline framework built around Singer taps/targets and dbt for reproducible customer data integration.



- **[PostHog](https://github.com)**  

  All-in-one open-source product analytics and customer data suite combining autocaptured event streams, person profiles, feature flags, session replay, and data warehouse syncs.



- **[Mautic](https://github.com)**  

  World's largest open-source marketing automation and customer engagement platform managing contact profiles, behavioral scoring, consent preferences, and omnichannel campaigns.



- **[Dittofeed](https://github.com)**  

  Open-source customer engagement and messaging platform ingesting CDP event streams to trigger automated email, SMS, and push journeys based on live user traits.



- **[EspoCRM](https://github.com)** & **[SuiteCRM](https://github.com)**  

  Mature, self-hosted open-source CRM platforms serving as operational customer master repositories with customizable entities, deduplication rules, and REST APIs.



- **[OpenMetadata](https://github.com)** & **[DataHub](https://github.com)**  

  Open-source metadata, data quality, and lineage platforms essential for governing customer PII tags, golden-record schemas, and GDPR/CCPA data subject compliance.



- **[dedupe](https://github.com)**  

  Python library using active machine learning to perform fuzzy matching, deduplication, and entity resolution on structured customer spreadsheets and databases.



### Additional Strong Open-Source Options



- **[dbt (Data Build Tool)](https://github.com)** for modeling Customer 360 golden tables, survivorship rules, RFM segmentation, and LTV metrics in SQL.

- **[Apache Kafka](https://github.com)** and **[Redpanda](https://github.com)** for high-throughput, low-latency customer event streaming backbones.

- **[Great Expectations](https://github.com)** and **[Soda Core](https://github.com)** for automated customer data quality, email/phone format validation, and schema drift checks.

- **[libpostal](https://github.com)** for fast, statistical NLP parsing and normalization of international street addresses during customer record mastering.

- Many community **Warehouse-to-CRM Reverse ETL** connectors (`Multiwoven`, `Census/Hightouch-style dbt sync scripts`) for activating warehouse audiences back to operational tools.



**Frameworks for building custom systems**: Combine **RudderStack / Snowplow** (event ingestion), **Airbyte + dbt** (warehouse consolidation), **Splink / Zingg** (ML identity resolution & golden records), **OpenMetadata** (PII & consent governance), and **Dittofeed / Mautic** (omnichannel activation) for a sovereign Customer Data Management stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
