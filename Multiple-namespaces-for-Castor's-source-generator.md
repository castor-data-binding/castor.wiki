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

This is the format proposed for Dublin Core (http://www.dublincore.org). It's a standard, so I don't have the option of changing the XML format (and I don't want to). I think the provision of access to existing standards is an excellent niche for Castor to fill, in addition to providing valuable support for the standards themselves (imagine if you could go to castor.org and download the JAR to read and write your favourite standard...). I also believe that generating code from XML Schema is an excellent way of formalising data modelling.

Clearly, for this example, two schemas are needed, one for the RDF and one for the DC namespace. The schemas from the Dublin Core website for handling this stuff (http://dublincore.org/documents/2002/07/31/dcmes-xml/dcmes-dc.xsd and http://dublincore.org/documents/2002/07/31/dcmes-xml/dcmes-rdf.xsd) work perfectly in Oxygen (the XML editor I use) when I compose example files, so they appear to be valid XML. But since they make extensive use of XML's substitution groups, the Castor source generator cannot handle them.

I've spent some time trying to produce Castor-friendly schemas equivalent to these official ones. I'm no expert on XML Schema or Castor, but after quite a lot of experimentation I came up with the solution below.

# The solution

As a solution, all that speaks for this is that it works. Elegant, it is not. What I wanted to do was define an RDF and a DC schema and only have backwards references from the the DC schema to the RDF one. The way it works out though, each schema references the other.

OK. First of all the DC schema, because - on its own - it seems quite reasonable.
