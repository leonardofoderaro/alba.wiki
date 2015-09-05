Since we already have the helper function needed to decide if a book is eligible for discount, we can use it to build a FunctionQuery to add to our documents this new information:

	@FunctionQuery(name="eligibleForDiscount", description="true if the book is older than N years")
	public Boolean eligibleForDiscount(@Param(name="year", description="the book's publishing year") int year,
		                               @Param(name="age", description="the book's age for discount eligibility") int age) {
		return isEligibleForDiscount(year, age);
	}


then we get:

    fl=isin,title,year,price,eligibleForDiscount:alba(eligibleForDiscount,year=year,age=20)
