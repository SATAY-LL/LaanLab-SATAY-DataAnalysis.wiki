This Software Quality Checklist is taken from: https://github.com/eurise-network/technical-reference/blob/v0.1/quality/software-checklist.rst

General
-------

-  [x] Does the software have a descriptive name?
-  [x] Is there a short high-level description of the software?
-  [x] Is the purpose of the software clear?
-  [x] Is the targeted audience of the software clear?
-  [x] Does it (and its dependencies) use OSI approved licenses?
-  [x] Is the software under version control?
-  [x] Is there a website for the software?
-  [ ] Does the software have a release mechanism?
-  [ ] Is the software available in packaged format or only sources?
-  [x] Are maintainer and development status clear, including contact information?
-  [ ] Are the requirements listed and up to date?
-  [ ] Is the interface responsive and accessible?
-  [ ] Is copyright and authorship clear?
-  [x] Is there a contribution guide?

Documentation
-------------

-  [ ] Is there an accessible getting started guide?
-  [ ] Is there an accessible user guide?
-  [ ] Is there a full user documentation?
-  [ ] Does the user interface link to held references?
-  [ ] Are there examples, FAQs and tutorials?
-  [ ] Are known issues documented?

Development
-----------

-  [ ] Is the development setup documented?
-  [ ] Is the build mechanism documented?
-  [ ] Does the build mechanism use a common single-command system (i.e. Maven)?
-  [x] Is the software API documented?
-  [ ] Are all appropriate config options externalised and documented?
-  [x] Does the code allow internationalisation (i18n)?
-  [x] Is the software localised (l10n)? English is mandatory.
-  [x] Is there a test suite?
-  [x] Is test coverage above 80%?

Interoperability
----------------

-  [ ] Are file formats standard compliant and documented?
-  [ ] Is the API standard compliant?
-  [ ] Does it provide a monitoring endpoint?
-  [ ] Does it adhere to an interface style guide?
-  [ ] Does it use existing authentication systems (OAuth2/eduGain)?

Administration
--------------

-  [ ] Are software requirements such as operating system, required libraries and dependencies specified including versions?
-  [ ] Are hardware requirements for CPU, RAM, HDD, Network specified?
-  [ ] Are there deployment instructions?
-  [ ] Is there a comprehensive and fully documented example configuration?
-  [ ] Is a start-up script provided?
-  [ ] Are there troubleshooting guides?