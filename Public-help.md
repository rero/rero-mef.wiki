# How to use MEF

MEF is not an end user service. It is an API for requests by other systems. Here are some example requests that you can perform to test the MEF server:
* For a list of
   * MEF records: https://mef.test.rero.ch/api/mef
   * source records from BNF: https://mef.test.rero.ch/api/bnf
   * source records from GND: https://mef.test.rero.ch/api/gnd
   * source records from RERO: https://mef.test.rero.ch/api/rero
* For a query in MEF records: https://mef.test.rero.ch/api/mef/?q=Cavallieri

# MEF data model

A MEF record is a cluster of one or more source records upon which it is based. It contains no data but the ID of the source records.

The source records, currently from RERO, BNF and GND, include the content data about the entity (person, work, etc.).

Currently, only the person entity is represented in MEF.

