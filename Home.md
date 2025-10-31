# Punktum dk RESTful WHOIS Service Wiki

## Release Notes
These are the release notes for the Punktum dk RESRful WHOIS Service. The service specification can be found here: https://github.com/Punktum-dk/whois-restful-service-specification

## RESTful Whois Service Version 5.3.0
### Release Date: 03-11-2025
### Disclosure of registrant email data in accordance with the NIS2 Directive
Email addresses for companies, organizations, and public entity registrants will be made publicly available if they meet the following criteria:

1. Danish Registrants (Based on CVR Data)
Email addresses will be public for Danish registrants who are listed in and locked to the Central Business Register (CVR), unless they are categorized as one of the following:
- Sole Proprietorship (Enkeltmandsvirksomhed)
- Deceased Estate (Dødsbo)
- Personally Owned Small Business (Personligt ejet mindre virksomhed)
- Bankruptcy estate under trustee administration (Konkursbo under kuratorbehandling) 

2. Non-Danish Registrants
Email addresses will be public for Non-Danish registrants with a registered VAT number, excluding those classified as a Sole Proprietorship (Enkeltmandsvirksomhed).

###Email Display Rules
- Email addresses for all other entities will remain hidden as a precautionary measure.
- For the registrants whose email is made public (as defined in Criteria 1 and 2), the secondary email address specified in the user account will be displayed by default.
- If no secondary email is provided, the primary email address will be shown instead.

