## SWIBRE (SWappable Interface for BGP Resolution Engines)

SWIBRE represents an interface to plugin any existing RDF store and SPARQL engine to do BGP resolution for sparql2sql. There are currently reference implementations for:
* [Jena](https://github.com/eugenesiow/sparql2sql/blob/master/src/main/java/uk/ac/soton/ldanalytics/sparql2sql/model/RdfTableMappingJena.java)
* [Sesame](https://github.com/eugenesiow/sparql2sql/blob/master/src/main/java/uk/ac/soton/ldanalytics/sparql2sql/model/RdfTableMappingSesame.java)

The interface to implement is [RdfTableMapping](https://github.com/eugenesiow/sparql2sql/blob/master/src/main/java/uk/ac/soton/ldanalytics/sparql2sql/model/RdfTableMapping.java):
```java
package uk.ac.soton.ldanalytics.sparql2sql.model;

public interface RdfTableMapping {	
	public void loadMapping(String filename);
	public ResultSet executeQuery(String queryStr, String dialect);
	public Boolean hasResults();
}
```


