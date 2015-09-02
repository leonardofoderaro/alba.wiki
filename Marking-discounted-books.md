Since we already wrote the helper function needed to decide if a book is eligible for discount we can use it to build a FunctionQuery to enrich add to our documents a boolean flag:

	@FunctionQuery(name="eligibleForDiscount", description="true if the book is older than X years")
	public Boolean eligibleForDiscount(@Param(name="year", description="the book's publishing year") int year,
		                               @Param(name="treshold", description="the treshold age for discount eligibility") int treshold) {
		return isEligibleForDiscount(year, treshold);
	}

then we obtain:
    fl=isin,title,year,price,eligibleForDiscount:alba(eligibleForDiscount,year=year,treshold=20)
