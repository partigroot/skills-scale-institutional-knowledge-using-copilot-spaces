# Release & Deployment Checklist

This checklist standardizes pre-release and post-release activities to improve release safety and observability.

Pre-release:
- [ ] All PRs merged and CI passing
- [ ] Release notes drafted
- [ ] Rollback plan documented and tested
- [ ] Smoke tests defined and automated where possible
- [ ] Required approvals obtained (PM, QA, Security if needed)
- [ ] Monitoring and dashboards validated for new metrics
- [ ] Release window and communications scheduled

Staging Verification:
- [ ] Deploy to staging
- [ ] Run smoke tests and basic e2e flows
- [ ] Performance / load sanity checks (if applicable)
- [ ] Accessibility checks for UI changes

Production Deploy:
- [ ] Execute deployment according to runbook
- [ ] Monitor for errors and latency spikes during rollout
- [ ] Verify key success metrics within agreed timeframe

Post-deploy:
- [ ] Run post-release verification checklist
- [ ] Communicate release completion and known issues
- [ ] Capture post-release notes and follow-up actions

Rollback / Incident Steps:
- [ ] Trigger rollback if critical issues detected
- [ ] Triage and assign owners for root cause analysis
- [ ] Schedule retrospective if incident occurred

Guidance:
- Link this checklist from the release PR and the release notes.
- Keep runbooks and rollback steps up to date per service.
