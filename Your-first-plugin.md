Our first plugin will be the classic "Hello World" example.

More specifically, we'll create a DocTransfomer which will add a new field to our docs with the value "Hello, World!".

Step 1:
add the dependency to your project:

    <dependency>
      <groupId>alba</groupId>
      <artifactId>alba</artifactId>
      <version>0.1.0-SNAPSHOT</version>
    </dependency>

Step 2:
create the container for our plugin 

    package com.example.alba.helloworld;

    @AlbaPlugin
    public class MyFirstAlbaPlugin {  

      @DocTransformer(name="helloworld")  
      public void hello(SolrDocument doc) {
        doc.setField("newfield", "Hello, World!")
      }

    }

Step 3:
build with maven package, copy the jar in your Solr's custom lib, restart your collection.

Step 4:
add [alba name=helloworld] to your Solr request to see the new field in action.









