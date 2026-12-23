# SAP Integration Monitoring for Splunk

**Download:** [sap_integration_monitoring_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_integration_monitoring_for_splunk/raw/main/dist/sap_integration_monitoring_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Integration flows of SAP Cloud Integration: failures, success rate, slow and silent flows, messages to send again. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: SAP Cloud Integration Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The content and the error text of the messages are not collected
- SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.
