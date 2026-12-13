# Webhook Integration Troubleshooting Checklist

## Common Failure Checks
- [] Verify server responds with HTTP `200` or `204` within 5 seconds.
- [] Confirm `X-Signature-Timestamp` clock drift is under 300 seconds.
- [] Check that duplicate `X-Event-Id` deliveries are safely ignored.
- [] Confirm TLS 1.2 or higher is enabled on the receiving endpoint.
