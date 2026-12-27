# Test Execution Evidence

## How to Generate Local Evidence

Run the collection locally with Newman and generate both reports:

```bash
npm run test:ci
```

## Report Locations

- HTML report: reports/newman-report.html
- JUnit/XML report: reports/newman-results.xml

## GitHub Actions Artifacts

After a workflow run, open the Actions tab in GitHub, select the latest workflow execution, and download the uploaded artifact named newman-reports.

## What Counts as a Successful Execution

A successful run should show:

- All selected requests executed
- All assertions passed
- No Newman runtime errors
- HTML and JUnit reports created
- CI workflow completed successfully

For local troubleshooting, the reports can also be generated separately with npm run test:report and npm run test:junit.
