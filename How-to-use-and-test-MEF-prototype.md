MEF is not an end user service. It is an API for requests by other systems. Here are some example requests that you can perform to test the MEF server:
* For a list of:
   * Agents (persons and organisations): https://mef.rero.ch/api/agents/mef/?resolve=1 / Data from GND, IdRef, VIAF, RERO
   * Concepts (topics and temporals): https://mef.rero.ch/api/concepts/mef/?resolve=1 / Data from IdRef, RERO
   * Places: https://mef.rero.ch/api/places/mef/?resolve=1 / Data from IdRef
* For a query in MEF records: https://mef.test.rero.ch/api/agents/mef/?q=Cavallieri

A visualisation of MEF records that are used in ILS is available through [its Authors/Subjects search][5]
- [Persons][5]
- [Organisations][6]

[5]: https://bib.rero.ch/global/search/entities?q=*