These modules are optional for every website. They each provide an additional functionality to the site and are completely independent.

# Enquiry Form

Resources for handling the submission of an enquiry form.

**Resources created:**
- Lambda (implements logic for handling enquiry form submissions)
- IAM (role for Lambda with policies for interacting with S3 and SES)
- API Gateway V2 (integration and route for receiving enquiry form submissions)

**Required variables:**
- `site_dir` - S3 directory for the site's build
- `site_name` - logical name for the site (used for tagging/naming)
- `environment` - dev or prod
- `api_id` - id of the site's API Gateway
- `execution_arn` - execution ARN of the site's API gateway
- `owner_email` - email to which enquiry form submissions will be sent
- `from_email` - email from which enquiry form receipts will be sent
- `from_display_name` - display name to use when sending enquiry form receipts
- `build_dir` - GitHub directory for the site's build

**Outputs:**
- `lambda_name` - name of the enquiry form Lambda
- `route_key` - key of the enquiry API Gateway route

**Dependencies:**
- [Site](Core-Modules#site)
- [API Gateway](Core-Modules#api-gateway)

**Notes:**
- SES must be set up manually on AWS Console

---