We can also to get a serialized version of the binded beans. Something like this:

    <book id=1500>
        <author>Rowling</author>
    </book>

Of course we could achieve this result with an XLST filter, but with Alba we can do it in an even simpler way, using JAXB.

First, we need to modify our Book bean to add the necessary annotations:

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


and we need a new bean, which will act as container:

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

then we can create our ResponseWriter:

	@ResponseWriter(value="customXML", responseType="text/xml") 
	public Books customXML (Writer writer, SolrQueryRequest request,
			SolrQueryResponse response, List<Book> docList) throws IOException {
		
		Books books = new Books();
		
		books.setBooks(docList);
		
		return books;

	}


In this case it's worthy to notice that we're not using the Writer inside our ResponseWriter, but we're just constructing the jaxb-annotated bean (of class Books) and we're returning it to the framework, which will perform the XML serialization for us, thanks to the responseType annotation's attribute.
