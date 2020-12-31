# APIs Used in the App

## [AWS SDK S3 Service](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/S3.html)
The *aws-sdk* s3 service enables an application to connect to an S3 bucket and perform actions on its Objects.
- Upload a single or multiple image files to an S3 bucket
- Delete a single or multiple image files from S3 bucket
- Each image's download URL is stored in a MongoDB Atlas cluster

## [HERE Geocoding & Search API v7](https://developer.here.com/documentation/geocoder/dev_guide/topics/what-is.html)
- The geocode endpoint is used to find the geo-coordinates of a known address, place, locality or administrative area, even if the query is incomplete or partly incorrect. It also returns a complete postal address string and address details.

## [Google Cloud Build](https://cloud.google.com/cloud-build/docs/api/reference/rest)
- The Google Cloud Build triggers API is used for application continuous deployment
