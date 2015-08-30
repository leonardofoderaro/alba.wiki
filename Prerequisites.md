The following guide assumes you have installed both the Alba Framework and the albabooks Solr collection.

To find more information about the Alba Framework setup see here

To find more information about the albabooks Solr collection see here and here.

In the example collection we have this schema:

    <field name="id" type="slong" indexed="true" stored="true" />
    <field name="isin" type="string" indexed="true" stored="true" docValues="true" />
    <field name="title" type="text" indexed="true" stored="true" />
    <field name="author" type="text" indexed="true" stored="true" />
    <field name="publisher" type="text" indexed="true" stored="true" />
    <field name="title_str" type="string" indexed="true" stored="true" docValues="true" />
    <field name="author_str" type="string" indexed="true" stored="true" docValues="true" />
    <field name="publisher_str" type="string" indexed="true" stored="true" docValues="true" />
    <field name="year" type="sint" indexed="true" stored="true" docValues="true" />
    <field name="price" type="sfloat" indexed="true" stored="true" />

In the following pages we'll see how we can write simple Solr plugins (e.g. functionqueries) using the Alba Framework.

In this tutorial you'll see often one plugin per class, to keep things easy while explaining single concepts; however it's possible (and practical!) to have more plugins inside the same class. Please refer to the albabooks-plugin repo for a complete example.
