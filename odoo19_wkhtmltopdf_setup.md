# Odoo 19 WKHTMLTOPDF Setup

## Summary

In Odoo 19 the before used native engine to convert reports in HTML to PDF (WKHTLMTOPDF) got
separated from the Odoo main engine. So if u possibly are seeing something like cannot find
WKHTMTLTOPDF when trying to print a report u must do the following:

- Download WKHTMLTOPDF from <https://wkhtmltopdf.org/downloads.html?utm_source=chatgpt.com>
- Install the binary on yor system
- On Windows, type env in the search bar, then go to the `Edit the system enviroment variables`
- On `System variables` section, add the installed location of WKHTMLTOPDF to the PATH
- Restart your pc
- Run Odoo Server again, test generate a report
- Enjoy!!!!
