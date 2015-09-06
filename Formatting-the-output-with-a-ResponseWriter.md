A custom ResponseWriter enable us to format (or serialize, as we'll seen later) the output in a specific way:
        
        @ResponseWriter(value="plain", responseType="text/plain") 
        public void plainWriter (Writer writer, SolrQueryRequest request,
                                 SolrQueryResponse response, SolrDocumentList docList) throws IOException {

                writer.write("Hello there! We have " + docList.size() + " docs in this resultset:\n\r");
                for (SolrDocument doc : docList) {
                        writer.write(doc.getFieldValue("title").toString() + "\n\r");
                }

        }


to call it:

        fl=author,title&wt=plain





