================== Mukanool Nerkaanal - Nov 2026 ==============

    1. Behavioral
        1. What happens if a project is not delivered on time?
            1. You jokingly said that happens all the time, there are unknowns, there are juniors underestimating etc.
            2. 3 types - Op readiness, internal client, external client
            3. Op readiness is clear tasks, but no compromise
            4. Other 2, find the MVP and what to prioritize.
                1. If we don't have time, check for backup alternatives e.g. where you can mock or give static or stale data
        2. Disagree and Commit
            1. BPAA - built a prototype, spoke to customers
            2. Trending Page in Walmart - Cassandra vs Cache and RDBMS
        3. Barrier - Aren't the above barriers?
            1. The utterance id migration in Alexa, you started with the problem.. but didn't know how to complete it..i.e. what was the solution to date and device not being available after migration?

CLEARED IT - Feedback:

1. It could have been better, your examples were very generic
2. Give more outcomes and Impact
3. There will be something called AI Behavioral Interview, it will cover the following:
3.1. AI driven impact, Continuous AI Learning, Partnering i.e. with humans - Conflict resolution, Embrace Ambiguity, Safe and Ethical use of AI. 
3.2. Use the STAR method for all the above



# Mukanool Nerkaanal — Behavioral Interview Scenarios

## 1. Going Above and Beyond for the Customer — Walmart DFM

### Situation

At Walmart, I was building the Data Feed Manager (DFM), a system responsible for distributing product catalog data to Affiliate Marketing teams.

These teams worked directly with advertisers and used our data to construct advertisements.

We had recurring data quality issues where marketing teams received feeds missing certain fields, which had to be bubbled up to the upstream catalog system. This affected the downstream teams' ability to construct advertisements.

We were receiving approximately one or two such incidents every week; we became as pass through system for tickets.

### Task

Although my primary responsibility was building the DFM system, I recognized that our approach to handling these incidents was reactive and was diverting engineering resources towards recurring support activities.

I wanted to improve the customer experience while reducing the operational burden on our engineering team.

### Action

- Whenever customers reported an issue, DFM engineers would manually execute queries and local scripts to investigate the problem and pass them on to the catalog system.
- I identified the common verification activities, consolidated them and built an automated data verification and reporting system. 
- This reports would run at the point of data loading; So data errors would be identified earlier and distributed to relevant stakeholders, including the upstream catalog team.
- This made recurring data quality issues visible ahead of time without requiring downstream customers to repeatedly report them.
- Instead of continuing to address individual symptoms, I used automation and data transparency to drive resolution of the underlying problem.

### Result

- The automated reports drove the upstream catalog team to address the underlying data quality issues.
- Customer complaints decreased, and the same complaint was not repeated.
- The recurring support burden on our engineers was reduced.
- Engineers were able to spend more time on engineering and product development activities instead of support tasks.

By going beyond my immediate responsibility of building the DFM system, I improved the experience of both our downstream customers and our engineering team.

---

## 2. Championing the Customer Viewpoint — India DFM

### Situation

At Walmart, the India DFM team was building a service-oriented version of our existing Data Feed Manager application.

Their proposed architecture required them to consume the output of our system, i.e. a feed which was used to load their database.

This resulted in generating feeds that were several hundred megabytes in size; i.e. entire DFM database.

This introduced an additional computational burden on the DFM system and was causing delays.

Whenever problems occurred with these feeds, our team was brought in to investigate and resolve them:

1. Large feeds timed out
2. They broke the underlying result set of the Oracle DB.

### Task

Rather than repeatedly addressing individual feed-related issues, I wanted to identify a sustainable solution that would better serve the India team's long-term requirements.

### Action

I examined their underlying data requirements and proposed that they consume the same upstream catalog data that our system consumed, rather than depending on our processed output.

I explained three potential benefits:

1. Reducing the number of points of failure.
2. Reducing data ingestion time by eliminating an intermediate processing stage.
3. Giving the India team direct ownership of its upstream data dependencies.

However, the team did not actively pursue the proposed long-term solution and would return whenever another feed-related issue occurred.

I continued to advocate for addressing the architectural dependency rather than repeatedly treating its symptoms.

As the discussions progressed, managers and directors from the teams became involved.

### Result

- Eventually, my architecture was adopted - The common data cleaning and processing parts were exposed as libraries.
- The operational support burden on our team was reduced.

Therefore, I got my customer a reduction in support incidents and a more robust architecture.

---

## 3. Disagree and Commit — Cassandra at Walmart

### Situation

In 2012, at Walmart, we were building a trending page with infinite scrolling.

The application needed to serve a relatively small, read-only dataset that was common across users.

There was a disagreement within the team about the appropriate storage and caching architecture.

### Task

My objective was to ensure that we selected an architecture that met the application's performance requirements without introducing unnecessary complexity.

### Action

I proposed using a relational database with lightweight application-layer caching.

Since the dataset was relatively small and common across users, the application servers could periodically retrieve the data and serve subsequent requests directly from memory.

I had already demonstrated a similar approach during a hackathon, where I built an analytics dashboard for the Order Management System.

The dashboard queried the database only once every 30 seconds, thereby limiting the load on the underlying system.

Other team members preferred Cassandra because of its caching capabilities.

There was also a broader organizational movement towards NoSQL technologies as Walmart's data volumes were growing and relational databases were becoming insufficient for some workloads.

Although I believed my proposed solution was sufficient for the immediate requirements, I understood the broader organizational rationale.

Once the collective decision was made, I fully committed to implementing the Cassandra-based architecture.

My individual contributions included:

- Deploying Cassandra databases and clusters.
- Designing the Cassandra data model.
- Building the application servers.
- Learning the technology and applying it to the project.

### Result

- Successfully launched the trending page.
- The trending page accounted for approximately 7% of Walmart.com's homepage traffic in 2012.
- I subsequently applied my Cassandra knowledge to several other projects.
- I helped other engineers learn Cassandra in subsequent projects.

In retrospect, I believe the collective decision was reasonable.

While my original proposal addressed the immediate technical requirements, the selected approach also aligned with the organization's longer-term technology direction.

This experience taught me to evaluate architectural decisions not only in terms of the immediate problem but also in terms of broader organizational objectives.

---

## 4. Dealing with Underestimated Projects — Closing Summary at Intuit

### Situation

At Intuit, we missed our original delivery target for Closing Summary. 

The primary blocker was a shared library which was to be used invoked by both the Rest API and the Offline batch job. The junior developers on the team had misunderstood the library's charter and put functionality that belonged in the calling components inside the library;  the unit tests were also misaligned.

### Task

I needed to get the development and integration back on track and help the developers finish the remaining work.

### Action

I set up  war-room sessions so that the team could work through the blockers together. I gave hands-on guidance on where to put specific pieces of functionality and what each set of tests should cover. I also stepped in to get the shared library publishing artifacts and rewrote the service integration where needed.

### Result

We resolved the integration issues within one additional week. The experience taught me to make component ownership and test expectations explicit earlier, especially when several developers are working across a shared library and its callers.

---

## 5. Embracing Ambiguity / Safe and Ethical AI — Alexa Utterance ID Migration

### Situation

In 2019, at Amazon Alexa, there was an initiative to remove personally identifiable information (PII) from utterance identifiers across terabytes of stored Alexa utterance data.

Historically, certain metadata, including date and device-related information, was embedded within the utterance ID string as prefixes and suffixes.

Downstream analytical applications could extract this information by parsing the identifier.

Removing this information from the identifier was important from a privacy perspective, but it introduced a significant technical challenge for downstream analytical workflows.

For example, an analytical application might need to retrieve utterances based on the following conditions:

- English-language utterances.
- From female speakers.
- Using Echo Dot devices.
- During a particular month.

After the migration, some of the metadata required for such queries would no longer be directly accessible from the identifier.

### Task

My responsibility was to investigate the impact of this change on our applications and identify alternatives that would preserve analytical capabilities without compromising the privacy objective of the migration.

### Action

I surveyed the existing codebase to identify dependencies on metadata embedded within utterance identifiers.

I explored several alternative approaches:

1. Providing a service API through which applications could retrieve the required metadata.
2. Providing a cache or database that supported efficient metadata lookups.
3. Modifying invoking APIs to pass the required metadata as additional parameters.

I approached other teams with these alternatives and explored how the required information could be made available without reintroducing sensitive information into the identifiers.

The challenge involved balancing:

- Data privacy requirements.
- Analytical functionality.
- Performance.
- Cross-team dependencies.
- Terabytes of existing data.

### Result

My contribution was identifying the technical implications of the migration and exploring potential alternatives that respected the underlying privacy requirements. This led to a larger architectural discussion and the initiative was eventually shelved

We continued with the original style of utterance ids.

---

## 6. Disagree and Commit — BPAA at Intuit

### Situation

At Intuit, we were building a Business Process Analytics Assistant (BPAA), intended to enable customers to automate the generation of recurring business reports.

The original vision was that customers could provide:

- A report template.
- A data source.
- A schedule.

The application would then automatically generate and deliver the reports.

A key component of the proposed solution was using Generative AI to generate the necessary data queries based on:

- The report template.
- The data schema.
- Data descriptions.

However, our experiments demonstrated that the GenAI approach was not reliably generating correct queries.

### Task

We needed to decide how to proceed given the limitations identified during experimentation.

I wanted to ensure that the revised solution continued to deliver meaningful customer value rather than simply delivering a reduced version of the original product.

### Action

Other team members proposed simplifying the requirements.

Under the revised approach, customers would provide:

- A template containing explicit data placeholders.
- Input data that was already structured to match the template.

I questioned whether this approach provided sufficient customer value, because it transferred much of the original complexity back to the customer.

To demonstrate my concern, I built a prototype using approximately 35 lines of generic, non-GenAI code that reproduced the core functionality of the simplified application.

I proposed presenting our experimental findings to leadership and either:

1. Redirecting our engineering efforts towards a more impactful project.
2. Providing the simplified functionality as a reusable library.

However, I also recognized that technical simplicity alone did not establish whether the product had customer value.

I spoke directly with our pilot customers to understand their perspective.

They indicated that they were still willing to provide the required templates and template-specific data and use the application.

Based on that customer feedback, I accepted the team's decision to continue with the revised product.

### Result

- The application was used by the pilot customers.
- Adoption did not extend beyond the pilot customer group.
- My original concerns about broader customer value remained.
- However, the discussions with pilot customers demonstrated that the simplified solution still had some perceived value.

The experience reinforced the importance of validating technical assumptions through direct customer engagement.

It also highlighted the distinction between what is technically possible with AI, what actually requires AI and what delivers meaningful business value.

---

## 7. AI-Driven Impact / AI-Enabled Development

### Example 1 — Metrics Query Similarity at Intuit

#### Situation

At Intuit’s Global Excellence Day, an internal hack day, we explored how to understand overlap across the dashboards and pre-built SQL queries used by analysts.

#### Task

I wanted to build a prototype that could surface queries with similar business intent even when the SQL was written differently.

#### Action

I built a pipeline that parsed the SQL and used generative AI to describe what each query was doing. I generated embeddings from those descriptions, scored their similarity, and visualized the results in a heat map so people could inspect clusters and individual matches.

#### Result

The prototype gave us a view of how much the existing dashboards and pre-built queries overlapped. It made it easier to spot candidates for closer review and gave us a concrete way to assess the state of the analytics assets analysts were already using.

### Example 2 — AI-Assisted PySpark Migration at Walmart

#### Situation

At Walmart, we inherited a legacy Apparel Markdown job written in Python and scheduled through Airflow. We first moved it to a cluster that ran both Python and PySpark. Most of the application ran in PySpark, while the model still used pandas through `applyInPandas()`.

#### Task

I wanted to remove the pandas dependency from the model so the entire application could run in PySpark while preserving the job's outputs.

#### Action

1. I used generative AI to understand the statistical logic in the legacy model, including how it calculated the interquartile range and removed outliers.
2. That helped me get up to speed quickly and translate the Python and pandas logic into PySpark faster.
3. I integrated the translated model and verified its behavior by comparing the new job's outputs with those of the previous implementation.

#### Result

The full application ran on a PySpark cluster, and **job runtime dropped by 60%**.

---

## 8. Continuous AI Learning — Evaluating Agentic AI at Intuit

### Situation

At Intuit, our team was exploring agentic AI and wanted to understand where an agent would be useful and which frameworks would fit our projects.

### Task

I wanted to test those ideas hands-on and give the team a practical basis for choosing an approach.

### Action

I studied Amazon Bedrock and LangGraph, documented the framework comparison, and built a Bedrock prototype backed by three mock Lambda functions. I demoed it to the team and helped a teammate with their own agent setup.

## 9. Behavioral Interview — What Project Are You Most Proud Of?

### Closing Summary — QuickBooks Online (Intuit)

1. **End-to-End Ownership:** Built the solution end to end, from architectural design and data modeling to insight generation, API development and production deployment.

2. **Technical Complexity:** Delivered computationally intensive financial insights in near real time, within a stringent 4-second SLA, despite downstream service dependencies and large transaction volumes.

3. **Performance Optimization:** Made significant contributions to incremental computation and parallelization, particularly by enabling independent downstream service calls to execute concurrently.

4. **Product Innovation:** Went beyond the original requirements and proposed Conversational Closing Summary, enabling customers to ask GenAI-powered follow-up questions about their financial insights.

5. **Expanding Adoption:** Identified additional consumers for the service, particularly the Reporting Page, where project-specific insights could provide value beyond the original Project Management Agent.

6. **Measurable Customer Impact:** Increased customer engagement by 150%. Since QuickBooks is a subscription-based product, incremental revenue is difficult to attribute directly to an individual feature, making engagement an important indicator of customer value.

### Closing Statement

What makes me particularly proud of this project is that my contributions were not confined to engineering execution. I contributed across architecture, performance optimization, product innovation, identifying new use cases and delivering measurable customer impact.

### Result

1. The exercise gave us a practical test for when to use an agent. An agent uses AI to orchestrate tools and decide what to do next in pursuit of a goal. An AI-enabled service can use a model for a specific step while the application controls the workflow.
2. I also came away with a framework choice I could explain to the team. Bedrock fit projects already built on AWS, while LangGraph could be used across other architectures.

