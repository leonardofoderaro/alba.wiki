Consider this scenario:
we need to apply a 10% discount to all the books older than 25 years.

for this purpose, we can create a simple helper function:

	private boolean isEligibleForDiscount(int year, int age) {
		int currentYear = Calendar.getInstance().get(Calendar.YEAR);
		return ((currentYear - year) >= age);
	}

and use it to build the functionquery:

    @Function(name="discount", description="applies 10% discount on books older than X years")
    public Float discount(@Param(name="age", description="the book's age on which apply the discount") int age, 
                          @Param(name="price", description="the price field") float price,
                          @Param(name="year", description="the year field") int year) {
                if (isEligibleForDiscount(year, age)) {
                  return (float) (price * 0.9);
                } else {
                  return price;
                }
     }


To see in action:

    fl=isin,title,year,price,discounted_price:alba(discount,year=year,price=price,age=20)

Again, please notice that we're passing explicitly the fields needed by our function (year and price)

