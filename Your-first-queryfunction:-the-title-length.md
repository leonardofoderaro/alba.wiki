    @AlbaPlugin   
    public class MyFirstPlugin {
      
       @Function(name="len", description="returns the length of a string")
       public int strlen(@Param(name="string", description="the string to measure") String s) {
         return s.length();
       }

    }
    

After the usual deploy procedure (build, copy the jar, restart the collection) we can use the new function:

    fl=isin,author,title,alba(len,string=title_str)

here we should notice a few more things:
- we called the function 'alba' (as registered in our solrconfig.xml) passing our new function 'len' (as defined with the annotation @Function) as first parameter
- the second parameter (the string to measure) is passed WITHOUT quotes: in this way we're telling to the framework that we're interested in the field value. if we pass the param string="title_str" the result will be 9.
- when dealing with string params we have to use fields defined as "string" type inside schema.xml

we can also add a field alias to get more readable results:

    fl=isin,author,title,titlelen:alba(len,string=title_str)

Of course we can also sort on our new function:
    sort=alba(len,string=title_str) desc