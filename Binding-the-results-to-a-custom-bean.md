Let's take a closer look to our previous ResponseWriter's inner loop:

          for (SolrDocument doc : docList) {
                    writer.write(doc.getFieldValue("title").toString() + "\n\r");
          }


It would be nice to rewrite it like this:

        for (Book book : books) {
                writer.write(book.title + "\n\r");
        }
   
To get this result, we first need to define the Book class:

    import org.apache.solr.client.solrj.beans.Field;

    public class Book {

	  @Field
	  public long id;
	
	  @Field
	  public String title;
	
	  @Field
	  public String author;
	
	  @Field
	  public String image;
	
	  @Field
	  public Boolean eligibleForDiscount;
	
	  @Field
	  public float price;
	
	  @Field
	  public Float discountedPrice;
	
	  @Field
	  public int year;
	
    }

then we can create our new ResponseWriter:

	@ResponseWriter(value="custom", responseType="text/plain") 
	public void customWriter (Writer writer, SolrQueryRequest request,
			SolrQueryResponse response, List<Book> books) throws IOException {

		writer.write("Hello there! We have " + books.size() + " docs in this resultset\n\r");

		for (Book book : books) {
			writer.write(book.title + "\n\r");
		}

	}

That's all! The Framework will bind the results for us using a SolrJ's DocumentObjectBinder instance.  