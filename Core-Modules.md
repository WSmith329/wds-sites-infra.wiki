These modules are essential to every website. Together they form the baseline infrastructure a site should have before any optional feature modules are added.

# Site

Core resources for a website's static frontend hosting. **100% required by all sites.**

**Resources created:**
- S3 (static asset hosting)
- CloudFront (CDN / distribution)
- ACM (SSL certificate)
- Route 53 (DNS)
- SES (domain, Route53 record)

**Required variables:**
- `site_name` - logical name for the site (used for tagging/naming)
- `environment` - dev or prod
- `root_domain` - primary domain (e.g. client.com or www.client.com)

**Outputs:**
- `bucket_name` - name of bucket where static assets are stored
- `bucket_arn` - ARN of bucket where static assets are stored
- `cloudfront_distrubtion_id`
- `cloudfront_domain_name`
- `site_url` - URL of website (e.g. https://client.com)
- `acm_certificate_arn`

**Dependencies:**
- None — this is the foundational module

**Notes:**
- required by ALL sites

---

# API Gateway

Core resources for a site's API layer, enabling interaction between AWS resources and the site's React app.

**Resources created:**
- API Gateway v2 (api, default stage, domain name, mapping)
- WAF v2 (web acl association)
- ACM (certificate for api prefix)
- Route 53 (zone, records)

**Required variables:**
- `api_name` - name of the API Gateway
- `environment` - dev or prod
- `site_domain_name` - existing domain of the site
- `cors_allowed_methods` - defaulted to POST, GET, OPTIONS
- `cors_allowed_headers` - defaulted to content-type, authorization
- `cors_max_age` - defaulted to 300
- `throttle_burst_limit` - defaulted to 100
- `throttle_rate_limit` - defaulted to 50
- `waf_acl_arn` - ARN of WAF ACL to link to API Gateway (defaulted to null)

**Outputs:**
- `api_id`
- `api_endpoint`
- `execution_arn`
- `stage_name`
- `custom_domain_name`

**Dependencies:**
- [Site](Core-Modules#site) — typically deployed after the site module

**Notes:**
- only required by sites that require interactions with AWS resources from external entities (such as the site's frontend React app)