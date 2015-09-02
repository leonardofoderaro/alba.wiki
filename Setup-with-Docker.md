You can see the Alba Framework in action without modifying your current SolrCloud installation:

    docker run -dit -p 9090:8983 -p 9091:9983 alba/latest

Then point your browser $DOCKER_HOST:9090/solr

For more information about the docker container please refer [here](https://github.com/leonardofoderaro/alba-docker)