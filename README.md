# CAPE Check

Checks an IEEPA tariff refund file for CBP's CAPE before upload: drop the ES-003 report from ACE, get the CAPE upload CSV, every entry sorted by its 80-day deadline, and the entries CBP would reject with the reason: https://samsbench.com/cape-check/

Single static page; everything runs in the browser. Source and tests live in the app-bizz project (`apps/cape-check/`); this repo is the published copy.
