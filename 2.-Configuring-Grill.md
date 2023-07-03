Use the following Env Variables for setting basic auth for container registry


| BASIC AUTH           | Default Value                                
|-----------------|---------------------------------------|
| CONTAINER_REGISTRY_USERNAME | "" |
| CONTAINER_REGISTRY_PASSWORD | "" |

<br />
<br />

Use the following Env Variables for using a different source/image for docker images

| Container Image           | Default Value 
|-----------------|---------------------------------------|                 
| DYNAMODB_CONTAINER_IMAGE        | amazon/dynamodb-local:1.13.5 |
| WIREMOCK_CONTAINER_IMAGE           | wiremock/wiremock:2.32.0 |
| REDIS_CONTAINER_IMAGE           | redis:7.0.11 |
| CLUSTERED_REDIS_CONTAINER_IMAGE | grokzen/redis-cluster:6.2.1 | 
| MYSQL_CONTAINER_IMAGE           | mysql:5.7.34 | 
| MINIO_CONTAINER_IMAGE | minio/minio:RELEASE.2023-05-18T00-05-36Z | 
| TILE38_CONTAINER_IMAGE          | tile38/tile38:1.31.0 | 
| CONSUL_CONTAINER_IMAGE          | consul:1.7.3 |
| SQS_CONTAINER_IMAGE             | softwaremill/elasticmq-native:1.3.14 |


<br />
<br />

Use the following Env Variables for setting AWS Credentials and Region

| Container Image           | Default Value 
|-----------------|---------------------------------------|                 
| AWS_ACCESS_KEY_ID        | awsaccesskey |
| AWS_SECRET_ACCESS_KEY           | awssecretkey |
| AWS_REGION           | ap-southeast-1 |
