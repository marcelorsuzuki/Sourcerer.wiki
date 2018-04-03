1. Configure the files **file-server.properties** and **slice-server.properties** in file-server project and slice-server project, respectively.

1. In the project **bin/launch/services**, run **file-server**, **slice-server** and **index-server**

1. In **infrastructure/services/index-server/**, copy the **tomcat-context.xml** file to **[tomcatDir]/conf/Catalina/localhost** and rename it to **solr.xml**.

1. Change the **solr.xml** file with:
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <Context docBase="[sourcererDir]/infrastructure/services/index-server/solr.war" 
             crossContext="true">
        <Environment name="solr/home" type="java.lang.String" 
                     value="[sourcererDir]/infrastructure/services/index-server/" 
                     override="true"/>
    </Context>
    ```

1. In the file **<sourcererDir>/infrastructure/services/index-server/conf/solr/solrconfig.xml**, find by "dataDir", and change the value to:
    ```xml
    <dataDir>${solr.data.dir:[sourcererDir]/infrastructure/services/index-server/data}</dataDir>
    ```

1. Copy the **file-server.war** and **slice-server.war** from **bin/dist** to **[tomcatDir]/webapps**.

1. Run the Tomcat
