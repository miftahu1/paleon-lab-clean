# Site 6 clean-control reconciliation

Reviewed on 29 November 2026 against baseline `fdb9da0`.

- Both HTTP roots returned 308 to HTTPS. Apex HTTPS returned 308 to the
  canonical www host. The www HTTPS root returned 200 with all six
  expected security headers. Certificate verification passed on both
  HTTPS requests, and neither response showed X-Powered-By.
- The canonical root returned `Access-Control-Allow-Origin: *`.
  The captured response had no `Access-Control-Allow-Credentials` header.
  Keep this as an informational observation.
- The public resolver authenticated DS and DNSKEY. DNS returned SPF
  `v=spf1 -all`, DMARC `p=reject`, and CAA entries for Let's Encrypt
  and additional issuers. The published set included wildcard entries.
- The October 20 PALEON result was 100/100, Grade A, with zero scored
  findings and 13 informational observations. This review checked public
  roots and DNS records. DKIM, non-root paths, and ports outside HTTP
  and HTTPS were outside the evidence collected.
