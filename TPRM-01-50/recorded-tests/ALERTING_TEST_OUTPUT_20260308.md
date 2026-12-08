# ALERTING TEST OUTPUT 20260308

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `internal/alerting/test_output.txt`, original Git blob `ec26bda77f5ce4c192a1f10355b938c3bdb9fc2a`. Historical development test output. Several assertions failed; no current production alerting pass is established.

```text
=== RUN   TestEvaluateRouteHealthAndSLO
--- FAIL: TestEvaluateRouteHealthAndSLO (0.01s)
=== RUN   TestEvaluateDLRLatency
--- FAIL: TestEvaluateDLRLatency (0.01s)
=== RUN   TestAlertDeduplication
--- PASS: TestAlertDeduplication (0.01s)
=== RUN   TestEvaluateBindFailures
--- FAIL: TestEvaluateBindFailures (0.01s)
=== RUN   TestEvaluateRouteQuarantine
--- FAIL: TestEvaluateRouteQuarantine (0.01s)
FAIL
FAIL
```
