# Holm Security - Splunk app

Version 1.0

## About

This Splunk App lets you look up the number of vulnerabilities per severity for a network asset using its IP (IPv4/IPv6) directly inside Splunk. The lookup is done against Holm Security VMP using its REST API to retrieve information about the asset. The app works both for SaaS/cloud and on-prem deployments from Holm Security.

**Example use case**

To get more context about a network asset and understand what the security risk is on it. Use the search lookup command to get enhanced information about it using this app that integrates with Holm Security.

**Severity levels**

- Critical
- High
- Medium
- Low
- Info

## Prerequisites

This guide assumes that the Splunk app package (tar.gz) is available for you and that you have access to install apps on your Splunk instance, as well as edit the files provisioned by the Splunk app inside the apps directory.

## Install

Login to Splunk and install the new app using the tar.gz file.

## Configure

**Edit app config** to configure the app you will need to edit the app config inside the bin/holm.py of the app.

- Splunk\etc\apps\holm-security\bin
- Open for edit: holm.py
- Replace xyz with your API token
- Replace ABC with your API host + port
- Save holm.py

## Use the app

In the search field: | holm asset_ip=x.x.x.x

## Limitations

- There is a UI for configuring the app, but it is not functional. Configure the app using the described steps above.

## Copyright

Copyright Holm Security
