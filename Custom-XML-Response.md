So far we've seen how to create function queries and how to transform our search results.

But our result documents are still in the standard Solr output format, e.g.:

    <doc>
        <str name="author">Rowling</str>
    </doc>



Sometimes it can be useful to have results in a format which is more easy to deal with, like:

    <book id=1500>
        <author>Rowling</author>
    </book>

Of course we could achieve this result with an XLST filter, but with Alba we can do it in an even simpler way, using jaxb.

First, we need to create two beans, which will hold our data:

    @XmlRootElement(name = "books")
    @XmlAccessorType (XmlAccessType.FIELD)
    public class Books {
	    @XmlElement(name="book")
	    private List<Book> books = null;
	
	    public Books() {
	   	    books = new ArrayList<Book>();
	    }
	
	    public void setBooks(List<Book> books) {
		    this.books = books;
	    }

	    public List<Book> getBooks() {
	        return this.books;
	    }
    }



    @XmlRootElement(name="book")
    @XmlAccessorType(XmlAccessType.PUBLIC_MEMBER)
    public class Book {
	    @XmlAttribute(name="id")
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


then we can create our ResponseWriter:

	@ResponseWriter(value="customXML", responseType="text/xml") 
	public Books customXML (Writer writer, SolrQueryRequest request,
			SolrQueryResponse response, List<Book> docList) throws IOException {
		
		Books books = new Books();
		
		books.setBooks(docList);
		
		return books;

	}


In this case it's worthy to notice that we're not using the Writer inside our ResponseWriter, but we're just constructing the jaxb-annotated beans and we're returning it to the framework, which will perform the XML serialization for us, thanks to the responseType annotation's attribute.
