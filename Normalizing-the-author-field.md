In our example collection, some authors are written ALL IN CAPITAL CASE. 
here is a DocTransformer to fix it:

	@DocTransformer(name = "normalizeFields")
	public void normalizeFields(SolrDocument doc) {
		String author = doc.getFirstValue("author").toString();
		
		int uppercaseCounter = 0;
		
		for (int i=0; i < author.length(); i++) {
			if (Character.isUpperCase(author.charAt(i))) {
				uppercaseCounter++;
			}
		}
		
		if (((float)uppercaseCounter / (float)author.length()) > 0.5) {
			String parts[] = author.split(" ");
			StringBuffer sb = new StringBuffer();
			for (String s : parts) {
				s = WordUtils.capitalize(s.toLowerCase());
				sb.append(s);
				sb.append(" ");
			}
			author = sb.toString().trim();
			doc.setField("author", author);
		}
	}

in this case, with the doc.setField("author", author) we're overwriting an existing field.