# Alerts

This directory contains alert routing configuration for production.

Prometheus alerting rules are evaluated on lovelace, and live in
[`ansible/roles/prometheus/files/alerts.d/`](../../../../ansible/roles/prometheus/files/alerts.d/).
They are deployed with the `prometheus` Ansible role.

To build and upload this configuration, see the annotated `Makefile` in this directory.
