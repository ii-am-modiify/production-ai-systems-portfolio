# Portfolio observability and API operations

## The project

Our web and video systems produced more data than any one platform dashboard could explain. Publishing state, errors, costs, search performance, channel performance, and API quotas were spread across hundreds of properties and cloud projects.

I created dashboards and operational workflows that pulled the data into one place through the available APIs.

## What the system covered

- Uploads, metadata updates, removals, and asset reconciliation
- Job failures, retries, and production status
- Search Console queries and keyword intent
- Website and channel analytics
- API usage and quota availability
- Cost and throughput by production stage

The media portfolio eventually managed millions of assets. Normal YouTube API quotas were not enough, so the operation used hundreds of Google Cloud projects, each with its own quota and approval lifecycle. The publishing system routed work across them while keeping credentials and asset state organized.

## What I owned

Dashboard design, API integrations, quota operations, publishing workflows, cloud-project coordination, asset lifecycle management, failed-job recovery, and production reporting.

## Technology

Python, Google Cloud, YouTube Data API, Search Console API, analytics APIs, job queues, dashboards, credential scoping, quota monitoring, and asset reconciliation.
