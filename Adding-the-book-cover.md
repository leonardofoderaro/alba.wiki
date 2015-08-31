As seen before, in our example schema we don't have any field related to the book's cover, but we have the ISIN, and we can use it to infer the url for the image hosted on Amazon.com
Before we proceed, two important disclaimers:

**I'm not affiliated in any way with Amazon.com**

**The prices you see in the albabooks example collection are random**

For more information about how to build an Amazon book's cover image url from an ISIN, please refer here.

This is the code necessary to construct the url:

    @AlbaPlugin
    public class MyAlbaPlugins {

      @DocTransformer(name = "amazonImageUrl")
      public void addAmazonImagePath(SolrDocument doc) {

        if (doc.getFieldValue("isin") != null) {
          String isin = doc.getFieldValue("isin").toString();
		
          String imagePath =  "";
		
          imagePath = "http://images.amazon.com/images/P/" + isin + ".01._PB__.jpg";
		
          doc.setField("image", imagePath);
        }

      }

    }

build, deploy, restart your collection

then, to see it in action just add these parameters to your search:

    fl=isin,[alba name="amazonImageUrl"],image

Please notice a few things:
- the isin field must be added, otherwise it will not be available inside the transformer method
- the transformer itself will create the new field, but it will not be automatically visible, that's why we must explicitly add to the fl parameter

For more information please refer to the albabooks-plugin repo.


