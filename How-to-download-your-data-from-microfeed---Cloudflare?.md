microfeed stores data in Cloudflare D1 and R2. Therefore, you'll download two things to backup your microfeed data:
* a sqlite database from [Cloudflare D1](https://developers.cloudflare.com/d1/), including all metadata.
* media files from [Cloudflare R2](https://developers.cloudflare.com/r2/), including audio, image, video...

## How to download a sqlite database from D1?

You can use the command line tool `wrangler` to find sqlite database files and download backups:

[https://developers.cloudflare.com/workers/wrangler/commands/#d1](https://developers.cloudflare.com/workers/wrangler/commands/#d1)

## How to download media files from R2?

As of Feb 16, 2023, Cloudflare has not provided tools to to batch download all files from a R2 bucket. 

You may need to write a script to use [S3-compatible APIs](https://developers.cloudflare.com/r2/data-access/s3-api/api/) to fetch all objects from a specific R2 bucket.