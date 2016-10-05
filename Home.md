# sparql2sql

sparql2sql is a modern SPARQL-to-SQL engine that focuses on metadata abstraction to produce Linked Data just-in-time.

* [Downloads](https://github.com/eugenesiow/sparql2sql/releases)
* [Benchmarks](https://github.com/eugenesiow/sparql2sql/wiki/Benchmarks)
    * [SRBench](https://github.com/eugenesiow/sparql2sql/wiki/SRBench)
      * [sparql2sql (H2)](https://github.com/eugenesiow/lsd-ETL/wiki/H2)
      * [sparql2sql (PG/cstore_fdw)](https://github.com/eugenesiow/lsd-ETL/wiki/Postgres)
      * [sparql2sql (MonetDB)](https://github.com/eugenesiow/lsd-ETL/wiki/MonetDB)
      * [GraphDB (OWLIM)](https://github.com/eugenesiow/lsd-ETL/wiki/GraphDB)
      * [Jena Tuple Database (TDB)](https://github.com/eugenesiow/lsd-ETL/wiki/TDB)
      * [ontop](https://github.com/eugenesiow/lsd-ETL/wiki/ontop)
      * [morph](https://github.com/eugenesiow/lsd-ETL/wiki/morph)
    * [Smart Home Analytics Benchmark](https://github.com/eugenesiow/ldanalytics-PiSmartHome/wiki)
    * Streaming
      * [sparql2stream](https://github.com/eugenesiow/sparql2stream)
      * [CQELS](https://github.com/eugenesiow/cqels)
      * [CityBench](https://github.com/eugenesiow/sparql2sql/wiki/CityBench)

## Reference
* [S2SML](https://github.com/eugenesiow/sparql2sql/wiki/S2SML)
* [SWIBRE (SWappable Interface for BGP Resolution Engines)](https://github.com/eugenesiow/sparql2sql/wiki/SWIBRE)

## Using sparql2sql in Practice

### PiSmartHome

PiSmartHome is an application that uses the queries from the Smart Home Analytics Benchmark within a web-based interface for descriptive and diagnostic analytics. It uses D3.js to visualise over time temperature and energy usage as per the benchmark queries. Translation from SPARQL to SQL is performed using the sparql2sql-server.

* Demo: http://pi.webobservatory.me/
* Code: https://github.com/eugenesiow/ldanalytics-PiSmartHome
* sparql2sql-server: https://github.com/eugenesiow/sparql2sql-server

### Streaming IoT Smarthome Dashboard using sparql2stream

[![Streaming IoT Smarthome Dashboard with sparql2stream translation](https://img.youtube.com/vi/oH0iSWTmKUg/0.jpg)]
(https://www.youtube.com/watch?v=oH0iSWTmKUg)

Code is available on https://github.com/eugenesiow/iotwo