# Background

I need to marshal and unmarshal documents like the following with Java classes from Castor's source generator:

`
<?xml version="1.0"?>
<!DOCTYPE rdf:RDF PUBLIC "-//DUBLIN CORE//DCMES DTD 2002/07/31//EN"  
   "http://dublincore.org/documents/2002/07/31/dcmes-xml/dcmes-xml-dtd.dtd">  
    <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"  
            xmlns:dc="http://purl.org/dc/elements/1.1/">  
     <rdf:Description rdf:about="http://www.ilrt.bristol.ac.uk/people/cmdjb/">  
       <dc:title>Dave Beckett's Home Page</dc:title>  
       <dc:creator>Dave Beckett</dc:creator>  
       <dc:publisher>ILRT, University of Bristol</dc:publisher>  
       <dc:date>2002-07-31</dc:date>  
     </rdf:Description>  
   </rdf:RDF>  
`
