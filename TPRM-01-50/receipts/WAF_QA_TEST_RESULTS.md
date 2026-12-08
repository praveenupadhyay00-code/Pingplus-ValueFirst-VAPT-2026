# WAF isolated QA qualification — recorded test output

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/public-evidence/monitoring-soc/WAF_QA_QUALIFICATION_REPORT.md`, source Git blob `e486c2820c40222b616870122cb1c451871548a3`. Historical source material, not a new test or auditor approval.

The source reports 14 passing QA test cases (11 malicious request cases blocked; 3 legitimate requests admitted). This does not establish production WAF or SMPP inspection. Configuration rules and bypass details are excluded.

```text
=== RUN   TestQAEdgeWAFQualification
=== RUN   TestQAEdgeWAFQualification/Legitimate_health_probe_passes
=== RUN   TestQAEdgeWAFQualification/Keycloak_OIDC_discovery_endpoint_passes
=== RUN   TestQAEdgeWAFQualification/Legitimate_API_query_passes
=== RUN   TestQAEdgeWAFQualification/Block_sqlmap_scanner_user-agent
=== RUN   TestQAEdgeWAFQualification/Block_nikto_scanner_user-agent
=== RUN   TestQAEdgeWAFQualification/Block_UNION_SELECT_SQL_injection
=== RUN   TestQAEdgeWAFQualification/Block_OR_1=1_boolean_SQL_injection
=== RUN   TestQAEdgeWAFQualification/Block_DROP_TABLE_SQL_injection
=== RUN   TestQAEdgeWAFQualification/Block_script_tag_in_query_parameter
=== RUN   TestQAEdgeWAFQualification/Block_javascript:_pseudo-protocol_XSS
=== RUN   TestQAEdgeWAFQualification/Block_onerror_handler_XSS
=== RUN   TestQAEdgeWAFQualification/Block_dot-dot_directory_traversal
=== RUN   TestQAEdgeWAFQualification/Block_/etc/passwd_path_traversal_probe
=== RUN   TestQAEdgeWAFQualification/Block_command_injection_/bin/bash
=== RUN   TestQAEdgeWAFQualification/Block_powershell_injection
--- PASS: TestQAEdgeWAFQualification (0.00s)
PASS
ok      github.com/smpp-hub/engine/internal/api 0.771s
```
