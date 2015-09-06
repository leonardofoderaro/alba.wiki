Let's take a closer look to our previous ResponseWriter's inner loop:

          for (SolrDocument doc : docList) {
                    writer.write(doc.getFieldValue("title").toString() + "\n\r");
          }


It would be nice to rewrite it like this:

        for (Book book : books) {
                writer.write(book.title + "\n\r");
        }
   
