# AWS Environment setup

Repeat this section once per environment (staging, production...)

## ACM (Amazon Certificate Manager)

* Create a certificate for the domain name that will be used for this environment

## S3 Bucket

* Create an S3 Bucket in any region
* Uncheck "Block all public access" and we recommend that the two "Block public access granted through `ACL`" options are kept on. The access through access point policies need to be allowed 



## Cloudfront Distribution

### Create the distribution

* Create a Cloudfront Distribution
* Pick the S3 bucket created previously as Origin Domain
* Choose `Yes use OAI`
* Click `Create new OAI` to create an Origin Access Policy
* Choose `Yes, update the bucket policy` so that the S3 bucket is accessible through Cloudfront
* Pick `Redirect HTTP to HTTPS` in Viewer protocol policy
* In `Alternate domain name (CNAME) - optional`, add the domain name intended for use
* In `Custom SSL certificate - optional`, pick the ACM Certificate created earlier 
* For the `Default Root Object`, input `/index.html`

Other options are situational (Edge locations, etc.). Write down the distribution ID for later.

### Reroute requests to index.html

Go to the distribution you just created, and go to `Error pages`, then click `Create custom error response`
Redirect all `404` responses to `./index.html` with an HTTP 200 status code, and save.

### Add security headers to responses

First [create a CloudFront Function](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-tutorial.html) by opening the CloudFront console, choosing **Functions** in the navigation side-bar and clicking **Create function** button.

Set **Name** to `add-security-headers` and **Description** to `Add security headers to the response` and click **Create function** button.

Under **Function code** section, remove example code and paste in the following code which sets HTTP security headers according to the [Amazon CloudFront's Developer Guide example](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/example-function-add-security-headers.html):

```javascript
function handler(event) {
    var response = event.response;
    var headers = response.headers;

    // Set HTTP security headers
    // Since JavaScript doesn't allow for hyphens in variable names, we use the dict["key"] notation 
    headers['strict-transport-security'] = { value: 'max-age=63072000; includeSubdomains; preload'}; 
    headers['content-security-policy'] = { value: "default-src 'none'; script-src 'report-sample' 'self'; style-src 'report-sample' 'self' fonts.googleapis.com 'unsafe-inline'; font-src 'self' fonts.gstatic.com; connect-src 'self' grpc.oasis.dev testnet.grpc.oasis.dev monitor.oasis.dev; img-src 'self'; base-uri 'self'; manifest-src 'self';"};
    headers['x-content-type-options'] = { value: 'nosniff'}; 
    headers['x-frame-options'] = {value: 'DENY'}; 
    headers['x-xss-protection'] = {value: '1; mode=block'}; 

    // Return the response to viewers 
    return response;
}
```

Next, still in the CloudFront console, open the distribution you just created again, go to **Behaviors**, select the behavior with the **Path pattern** column equal to `Default (*)` and click the **Edit** button.

Under **Function associations - optional** section, edit the **Viewer reponse** row and set the **Function type** to `CloudFront functions` and the **Function ARN / Name** to `add-security-headers`.



## IAM User

For automated deployment through CI, an AWS user must be created.
Enable programmatic access for this user, and write down the AWS Access Key and the AWS Secret Key for this newly created user.

Then, add the following policies to this user : 

### Allow deployment to the S3 Bucket

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*"
            ],
            "Resource": [
                "arn:aws:s3:::<bucket_name>/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::<bucket_name>"
            ]
        }
    ]
}
```

### Allow to invalidate distribution

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor",
            "Effect": "Allow",
            "Action": [
                "cloudfront:CreateInvalidation"
            ],
            "Resource": "arn:aws:cloudfront::<account_id>:distribution/<distribution_id>"
        }
    ]
}
```

# Deployment

Make sure that [AWS CLI](https://aws.amazon.com/cli/) is available and configured for the IAM User created earlier (Through environment variables or through a credentials config file)

Variables : 

- `AWS_REGION` : Region where the bucket is hosted 
- `BUCKET_NAME` : Name of the bucket 
- `CF_DISTRIBUTION` : Cloudfront Distribution ID

```shell
yarn build 

aws s3 --region $AWS_REGION sync --delete build s3://$BUCKET_NAME
aws s3 website s3://$BUCKET_NAME --index-document index.html --error-document index.html
aws s3 cp build/index.html s3://$BUCKET_NAME/index.html --metadata '{"Cache-Control":"max-age=0, must-revalidate"}'
aws cloudfront create-invalidation --distribution-id $CF_DISTRIBUTION --paths "/*"
```
