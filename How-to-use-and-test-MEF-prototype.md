MEF is not an end user service. It is an API for requests by other systems. Here are some example requests that you can perform to test the MEF server:
* For a list of:
   * MEF records: https://mef.test.rero.ch/api/mef
   * source records from IdRef: https://mef.test.rero.ch/api/idref
   * source records from GND: https://mef.test.rero.ch/api/gnd
   * source records from RERO: https://mef.test.rero.ch/api/rero
* For a query in MEF records: https://mef.test.rero.ch/api/mef/?q=Cavallieri

A visualisation of MEF records is available through RERO ILS:
- [Persons][5].
- [Organisations][6].


[5]: https://ils.test.rero.ch/global/search/persons?q=
[6]: https://ils.test.rero.ch/global/search/corporate-bodies?q=
