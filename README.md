This python library provides helper methods for eInvoicing and eReporting in France. This lib is used by the Odoo community module l10n\_fr\_einvoicing available on [akretion/fr-einvoicing](https://github.com/akretion/fr-einvoicing), but we would be very happy if other software use it too. The primary goal of this lib is to mutualize code between different versions of the module for different versions of Odoo.

This lib implements the [AFNOR XP Z12-013 standard](https://www.boutique.afnor.org/fr-fr/norme/xp-z12013/-api-pour-interfacer-les-systemes-dinformations-des-entreprises-avec-les-pl/fa300084/466438) for the APIs of the *Accredited Platforms* (*Plateformes Agréées* i.e. PA in French). It will also contain code to generate and parse CDAR XML files to manage the life-cycle of e-invoices.

This lib is currently under development. Consider it as alpha software: method names and arguments can change at any time. Breaking changes will slow down when we reach beta status and it will end when we reach production status.

The AFNOR APIs are fully tested with [SUPER PDP](https://www.superpdp.tech/), but the code should work with any other AFNOR-compliant accredited platform.

## Licence

This library is published under the [GNU Lesser General Public License v2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) or, at your option, any later version.

## Contributors

* Alexis de Lattre <alexis.delattre@akretion.com>

## Changelog

* version 0.28 dated 2026-12-13

  * Fix in method get_directory_lines_parsed() on disabled directory lines with routing code (they don't have the same data structure as active directory lines with routing code).

* version 0.27 dated 2026-12-03

  * Fix method search_flows(): all values for flowTypes are allowed

* version 0.26 dated 2026-11-23

  * Restore compatibility with Python 3.10 and lower (was broken in release 0.25)

* version 0.25 dated 2026-11-17

  * Implement stupid AIFE decision: datetime strings must be in Paris timezone (the good decision would have been to consider it in UTC timezone !). For all the methods that start with **parse_cdar**, the datetime values returned are in datetime naive in UTC timezone (pyfrctc converts the values in the XML that are in Paris timezone to UTC). For the methods **generate_ereporting_payments()**, **generate_ereporting_transactions()** and **generate_cdar()**:
    - if the datetime fields are with timezone information, they are converted to Paris timezone and written in the XML.
    - if the datetime fields don't have timezone information, we consider they are in UTC: they are converted to Paris timezone and written in the XML.

* version 0.24 dated 2026-10-14

  * Update e-reporting XML generation code to new structure of invoice dict used in factur-x 7.5

* version 0.23 dated 2026-09-29

  * Update e-reporting XML generation code to new structure of invoice dict used in factur-x 7.0

* version 0.22 dated 2026-09-11

  * Handle entities not in directory for get_directory_siret_parsed() and get_directory_siret()

* version 0.21 dated 2026-09-11

  * New method **check_ereporting_schematron()** Beware of [this bug](https://github.com/fnfempe/France_RFE/issues/60) in the e-reporting schematron for payment e-reporting.
  * New variables **CHORUS_ATTACHMENT_ALLOWED_EXTENSIONS**, **CHORUS_ATTACHMENT_FILENAME_MAX** and **CHORUS_ATTACHMENT_FILESIZE_MAX_MB**
  * New script **pyfrctc-xmlcheck** to check a CDAR file or e-Reporting file against XSD and schematron
  * Fix bad log message in cdar schematron check

* version 0.20 dated 2026-09-10

  * Fix in get_directory_lines_parsed() for routing code directory lines when arg siren_or_siret is a SIREN

* version 0.19 dated 2026-09-07

  * Add method parse_cdar_from_raw()

* version 0.18 dated 2026-09-07

  * Fix compatibility with lxml 4.6.5 or lower

* version 0.17 dated 2026-09-02

  * Add 3 new methods: check_directory_line_peppol_status, get_ereporting_end_date_and_deadline_from_start_date and get_ereporting_types_to_declare_today
  * Add a script pyfrctc-peppol_dir_line_check to easily check the PEPPOL status of a directory line. Run the script with --help for instructions.

* version 0.16 dated 2026-08-30

  * e-reporting XML generation: no need to provide BT-24, we always set it to 'urn.cpro.gouv.fr:1p0:ereporting'
  * e-reporting XML generation: BT-47 is not required in the official specification
  * e-reporting XML generation: Fix for BT-48

* version 0.15 dated 2026-08-06

  * Fix bug #11: add "include": ["routingCode"] in the JSON of the POST query on /v1/directory-line/search

* version 0.14 dated 2026-07-16

  * Update CDAR schematron to latest version
  * generate_cdar(): add missing MDT-124-2
  * parse_cdar(): add missing MDT-124-2

* version 0.13 dated 2026-07-08

  * Fix \_check\_xsd() when XML to check is passed as a string
  * Tune XSD verification code to avoid converting from object to bytes and back to object

* version 0.12 dated 2026-07-05

  * Add support for e-reporting XML generation (transactions and payments) with XSD check
  * remove dependency on the python lib saxonche and replace it by an HTTP query on a standalone Saxon server
  * generate_cdar(): date fields are now passed in data_dict as datetime object.

* version 0.11 dated 2026-06-29

  * new boolean named argument **prefixed_namespaces** in **generate_cdar()** to either generate prefixed namespaces (default) or default namespaces

* version 0.10 dated 2026-06-11

  * \_parse\_flow\_dict(): when AP returns 'Pending', the lib will return 'sent'

* version 0.9 dated 2026-06-09

  * Add support for MDT-129 in parse\_cdar() and parse\_cdar\_raw()
  * in generate\_cdar(), schemeID attributes are not hard-coded any more. Support for several SchemeIDs for GlobalID nodes

* version 0.8 dated 2026-06-09

  * search\_flows\_parsed() now accepts updated\_after as datetime object (timezone aware or timezone naive as UTC)

* version 0.7 dated 2026-05-28 ([OCA code sprint in Santander](https://www.aeodoo.org/event/spanish-oca-days-2026-143/page/introduccion-spanish-oca-days-2026))

  * Restore method get\_session()
  * Add two new methods authorization\_code\_first\_token() and get\_authorization\_url()
  * Code reformatting for better readability

* version 0.6 dated 2026-05-21

  * Remove method get\_session()
  * Method search\_flows\_parsed() accepts flow\_direction argument with only lowercase letters
  * Methods search\_flow\_parsed(), get\_flow\_metadata\_parsed() and send\_flow\_parsed() returnd an additionnal key **flow_direction** in the flow with value in lowercase letters.

* version 0.5 dated 2026-05-15

  * Add support for MDT-96 in CDAR XML for generation and parsing
  * rename keys doc\_status and doc\_characteristics to their designation in the standard (MDG-37 and MDG-43)

* version 0.4 dated 2026-05-14

  * Add methods to generate and parse CDAR XML files for life cycle

* version 0.3 dated 2026-04-30

  * Add methods send\_flow\_parsed(), search\_flows\_parsed() and get\_flow\_metadata\_parsed()
  * Add multi-page support in search\_flows()

* version 0.2 dated 2026-04-23

  * Fixes in re-formatting of directory lines for B2G when SIRET has specific global properties

* version 0.1 dated 2026-04-22

  *  initial release
