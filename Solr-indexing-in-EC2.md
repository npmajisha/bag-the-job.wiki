#### Prerequisites
1. EC2 instance with a security group that permits TCP calls on port 8983
2. jdk and jre installed in EC2 instance

#### Installation
1. Download the latest version of Lucene Solr [here] (http://lucene.apache.org/solr/mirrors-solr-latest-redir.html) and install it in EC2 instance
2. Start the jetty server. Instructions can be found [here] (http://lucene.apache.org/solr/quickstart.html)
3. Make sure that Solr is running by accessing <EC2 instance IP address>:8983 from local browser

#### Solr access from Node.js server
1. Download and install the 'node-solr' package to the Express project using npm.
2. Documentation for access can be found [here] (http://lbdremy.github.io/solr-node-client/)
3. Make sure that the solr.createClient takes host=<EC2 instance IP address>, port='8983' and core='<Solr core> as parameters