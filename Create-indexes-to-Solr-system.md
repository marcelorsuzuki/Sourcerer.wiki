To create indexes to Solr system, it's necessary to run de **indexer** project and pass some arguments. 
Let's create two **Run Configurations** to run indexer project into the eclipse environment:

1. Run configuration to clear indexes.
    1. Go to the menu "Run -> Run Configurations..."
    1. In "Java Application", click with right button and select "New". 
    1. Give a name to "Run Configuration" (eg. **Clear indexes**)
    1. Select the "Arguments" tab, and in the "Program Arguments", put:

        ```
        --clear-index
        --solr-url
        --http://localhost:8080/solr
        ```

1. Run configuration to clear indexes.
    1. Go to the menu "Run -> Run Configurations..."
    1. In "Java Application", click with right button and select "New". 
    1. Give a name to "Run Configuration" (eg. **Create indexes**)
    1. Select the "Arguments" tab, and in the "Program Arguments", put:

        ```
        --build-codegenie-index --solr-url http://localhost:8080/solr
        --database-url jdbc:mysql://localhost:3306/sourcerer
        --database-user [user] 
        --database-password [password]
        ```

After the "Run configurations" created, it's just run it when you want clear or create Solr indexes.

Note:
* The url to solr can be different from what has been shown. If it is different, change the url value.
* The url to database sourcerer can be different too. If it is different, change the url.
* The indexes will be generated in the directory configured at the solrconfig.xml, when it was configured Solr environment.