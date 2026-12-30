# Matt Amundson

I build data pipelines with Azure Databricks, Microsoft Fabric, SQL and PySpark. Even when a job succeeds, I want to know whether we can account for every source record.

## Featured project · [Power BI gateway monitoring](https://github.com/mattamundson/pbi-gateway-monitoring)

A refresh fails. Two queries share a request ID, the refresh log contains a duplicate, and the closest Windows event came from the wrong host. [Trace the failure](https://github.com/mattamundson/pbi-gateway-monitoring/blob/b48273d1dbf1e6b45d48268eb34a93afcac9c19f/README.md#trace-a-failure) to see how the PySpark pipeline keeps the two executions separate and finds the relevant event.

- [Run the five-minute demo](https://github.com/mattamundson/pbi-gateway-monitoring/blob/b48273d1dbf1e6b45d48268eb34a93afcac9c19f/README.md#run-locally) with Python and synthetic data. No Fabric account is needed.
- [Read the regression tests](https://github.com/mattamundson/pbi-gateway-monitoring/blob/b48273d1dbf1e6b45d48268eb34a93afcac9c19f/starter/tests/test_gateway_regressions.py) for late records, missing query outcomes and historical replay in Delta Lake.
- [Inspect a passing build](https://github.com/mattamundson/pbi-gateway-monitoring/actions/runs/52661349426) or review the [remaining pilot checks](https://github.com/mattamundson/pbi-gateway-monitoring/blob/b48273d1dbf1e6b45d48268eb34a93afcac9c19f/VALIDATED.md).

## Contact

For Senior Data Engineer and Fabric opportunities, reach me on [LinkedIn](https://www.linkedin.com/in/mmamundson/).
