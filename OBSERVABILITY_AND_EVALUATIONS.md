# Observability And Evaluations In Amazon Bedrock AgentCore

This guide explains how to enable and verify Amazon Bedrock AgentCore observability and evaluations from two angles:

- Code point of view: what must exist in the agent code or runtime command
- Configuration point of view: what must be enabled in AWS consoles or resource settings

It is written for teams starting from a plain agent that has no observability or evaluation setup yet.

Official AWS documentation used in this guide:

- [Observability overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Add observability to your Amazon Bedrock AgentCore resources](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)
- [View observability data for your Amazon Bedrock AgentCore agents](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-view.html)
- [Amazon Bedrock AgentCore generated observability data](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-service-provided.html)
- [Evaluations overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)
- [Create online evaluation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/create-online-evaluations.html)
- [Results and output](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/results-and-output.html)
- [Built-in evaluators](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-evaluators-overview.html)
- [Prompt templates for built-in evaluators](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/prompt-templates-builtin.html)
- [SessionConfig API reference](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_SessionConfig.html)

## 1. The Mental Model

There are two layers:

1. Observability
This gets sessions, traces, spans, logs, and metrics into CloudWatch.

2. Evaluations
This scores those sessions, traces, or spans with built-in or custom evaluators.

Important rule:

- Evaluations depend on telemetry
- If your agent is not producing usable traces, evaluations will be weak or empty

Also remember the data model:

- Session = the conversation
- Trace = one request-response cycle inside that conversation
- Span = one operation inside that trace

## 2. What AgentCore Gives You Automatically

For agents running inside AgentCore Runtime, AgentCore automatically generates a default set of service-provided observability data.

- Runtime metrics are available in CloudWatch and GenAI Observability
- Memory, gateway, and built-in tools also emit default CloudWatch data
- More detailed trace and span data still improves when you instrument your code

Reference:

- [Amazon Bedrock AgentCore generated observability data](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-service-provided.html)

## 3. Observability For AgentCore-Hosted Agents

### 3.1 Code POV

This is the code and runtime work required for an agent hosted in AgentCore Runtime.

1. Make sure your agent framework emits traces.
For example, if you use Strands, configure it so it emits OpenTelemetry data.

2. Add ADOT and `boto3` to your Python dependencies.

```txt
aws-opentelemetry-distro>=0.10.0
boto3
```

3. Start the agent with OpenTelemetry auto-instrumentation.

```bash
opentelemetry-instrument python my_agent.py
```

For containers:

```dockerfile
CMD ["opentelemetry-instrument", "python", "main.py"]
```

4. Propagate session IDs correctly.
When invoking the runtime, define the `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id` request header so ADOT can set the session ID downstream.

5. Propagate a trace ID when you want explicit trace correlation.
Invoke the runtime with `traceId=<traceId>`.

Reference:

- [Add observability to your Amazon Bedrock AgentCore resources](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)

### 3.2 Configuration POV

This is the AWS-side setup for an AgentCore-hosted agent.

1. Enable CloudWatch Transaction Search once per account/region.

Console path:

- `CloudWatch`
- `Application Signals (APM)`
- `Transaction search`
- `Enable Transaction Search`
- Check `ingest spans as structured logs`
- Save

2. Enable tracing for the AgentCore resource itself.
Do this in the relevant AgentCore resource configuration.

3. If you use Memory and want memory spans/logs, enable tracing on the memory resource too.

4. Configure CloudWatch log delivery where required.
Runtime log groups are created for runtime logs, but other AgentCore resources can require additional log configuration.

5. Invoke the agent and verify data is arriving.

Reference:

- [Add observability to your Amazon Bedrock AgentCore resources](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)

### 3.3 Verification POV

After setup, verify observability in these places:

1. `CloudWatch -> GenAI Observability -> Bedrock AgentCore`
Use this for agent overview, sessions, traces, and evaluations.

2. `CloudWatch -> Logs -> Log groups`
Look for runtime log groups such as:

- Standard logs: `/aws/bedrock-agentcore/runtimes/<agent_id>-<endpoint_name>/[runtime-logs] <UUID>`
- OTEL structured runtime log groups under `/aws/bedrock-agentcore/runtimes/<agent_id>-<endpoint_name>/...`

3. `CloudWatch -> Transaction Search`
Use this for raw spans and low-level trace inspection.

Reference:

- [View observability data for your Amazon Bedrock AgentCore agents](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-view.html)

## 4. Observability For Agents Hosted Outside AgentCore Runtime

If the agent runs outside AgentCore Runtime, the code story is almost the same, but you must explicitly configure OTEL environment variables and a CloudWatch log group.

### 4.1 Code POV

1. Make the framework emit OTEL traces.
2. Add ADOT and `boto3`.
3. Run the agent with `opentelemetry-instrument`.

### 4.2 Configuration POV

1. Create a CloudWatch log group for the agent.
2. Set your AWS environment variables:

```bash
AWS_ACCOUNT_ID=<account id>
AWS_DEFAULT_REGION=<default region>
AWS_REGION=<region>
AWS_ACCESS_KEY_ID=<access key id>
AWS_SECRET_ACCESS_KEY=<secret key>
```

3. Set the OTEL environment variables AWS documents:

```bash
AGENT_OBSERVABILITY_ENABLED=true
OTEL_PYTHON_DISTRO=aws_distro
OTEL_PYTHON_CONFIGURATOR=aws_configurator
OTEL_RESOURCE_ATTRIBUTES=service.name=<agent-name>,aws.log.group.names=/aws/bedrock-agentcore/runtimes/<agent-id>,cloud.resource_id=<AgentEndpointArn:AgentEndpointName>
OTEL_EXPORTER_OTLP_LOGS_HEADERS=x-aws-log-group=/aws/bedrock-agentcore/runtimes/<agent-id>,x-aws-log-stream=runtime-logs,x-aws-metric-namespace=bedrock-agentcore
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
```

4. If you want session propagation outside runtime, put `session.id` into OTEL baggage.

Example:

```python
from opentelemetry import baggage
from opentelemetry.context import attach

ctx = baggage.set_baggage("session.id", session_id)
attach(ctx)
```

Reference:

- [Add observability to your Amazon Bedrock AgentCore resources](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)

## 5. Evaluations In AgentCore

### 5.1 What Evaluations Need

Before enabling evaluations, make sure:

- traces are already flowing
- the agent or log groups can be selected as a data source
- you understand whether you want session-level, trace-level, or tool-level scoring

AgentCore supports:

- Online evaluations
- On-demand evaluations

For day-to-day monitoring, online evaluations are the normal starting point.

Reference:

- [Evaluations overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)

### 5.2 Evaluations Code POV

For online evaluations, there is usually no extra agent-code change beyond observability.

In practice, the code-side steps are:

1. Enable observability correctly
2. Make sure traces and spans are present
3. Keep session propagation consistent

That is usually enough for online evaluations to work.

If you want programmatic on-demand evaluations later, use the AgentCore APIs and pass session/trace/span context explicitly.

Reference:

- [Evaluations overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)

### 5.3 Evaluations Configuration POV

This is the standard AWS console procedure for online evaluations.

1. Open the `Amazon Bedrock AgentCore` console.
2. In the left navigation pane, choose `Evaluation`.
3. Choose `Create evaluation configuration`.
4. Enter an evaluation name.
5. Optionally enable it immediately.
6. Set `Session idle timeout`.

Important:

- This timeout controls when a session is considered complete and ready for evaluation
- Default is 15 minutes
- The documented minimum is 1 minute

7. Choose the data source.
You have two options:

- `Define with an agent endpoint`
- `Select a CloudWatch log group`

Use `Define with an agent endpoint` when your agent is hosted in AgentCore Runtime.

Use `Select a CloudWatch log group` when your agent runs outside AgentCore Runtime.

For log-group-based evaluations:

- AgentCore-hosted service names follow `<agent-runtime-name>.<agent-runtime-endpoint-name>`
- External agents use the service name set in `OTEL_RESOURCE_ATTRIBUTES`

8. Select one or more evaluators.
AgentCore supports up to 10 evaluators per configuration.

9. Optionally add filters.
AgentCore supports up to 5 filters per configuration.

10. Set sampling percentage.
For learning, `100%` is easiest because every qualifying session is evaluated.

11. Choose an existing IAM service role or create a new one.

12. Create the evaluation configuration.

13. Send fresh traffic after the configuration is enabled.

14. Wait for the session to become idle for at least the configured timeout.

Reference:

- [Create online evaluation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/create-online-evaluations.html)
- [SessionConfig API reference](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_SessionConfig.html)

### 5.4 Where Evaluation Results Appear

AgentCore writes online evaluation results to CloudWatch automatically.

Check these three places:

1. `CloudWatch -> GenAI Observability -> Bedrock AgentCore -> Agents -> <agent> -> Evaluations`

2. `CloudWatch -> Logs -> Log groups`
Evaluation result log groups follow:

```txt
/aws/bedrock-agentcore/evaluations/results/<online-evaluation-config-id>
```

3. `CloudWatch -> Metrics -> All Metrics -> Bedrock-AgentCore/Evaluations`

Reference:

- [Results and output](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/results-and-output.html)

## 6. Recommended Built-In Evaluators To Start With

A good learning sequence is:

1. `Builtin.Helpfulness`
Trace-level. Good first evaluator for general assistant usefulness.

2. `Builtin.Correctness`
Trace-level. Useful when answers can be checked for factual or computational correctness.

3. `Builtin.GoalSuccessRate`
Session-level. Useful for multi-turn workflows.

4. `Builtin.ToolSelectionAccuracy`
Tool-level. Useful when the agent makes tool calls.

5. `Builtin.ToolParameterAccuracy`
Tool-level. Useful when the agent fills tool parameters from context.

References:

- [Built-in evaluators](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-evaluators-overview.html)
- [Prompt templates for built-in evaluators](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/prompt-templates-builtin.html)

## 7. A Practical End-To-End Checklist

If someone asks, "How did you enable observability and evaluations?", this is the shortest complete answer:

### 7.1 Observability Checklist

1. Make the framework emit OpenTelemetry traces.
2. Add `aws-opentelemetry-distro` and `boto3`.
3. Run the agent with `opentelemetry-instrument`.
4. Enable CloudWatch Transaction Search.
5. Enable tracing on the relevant AgentCore resources.
6. If the agent runs outside AgentCore Runtime, create a CloudWatch log group and set the OTEL environment variables.
7. Invoke the agent with stable session IDs and, when useful, explicit trace IDs.
8. Verify data in GenAI Observability, CloudWatch Logs, and Transaction Search.

### 7.2 Evaluations Checklist

1. Confirm traces are already visible.
2. Open `Amazon Bedrock AgentCore -> Evaluation`.
3. Create an online evaluation configuration.
4. Pick the correct data source: endpoint or log group.
5. Pick one built-in evaluator to start.
6. Set sampling.
7. Set a session idle timeout.
8. Enable the configuration.
9. Send fresh traffic after enablement.
10. Wait until the session is complete.
11. View results in the Evaluations tab, Logs, and Metrics.

## 8. Mapping This Back To The `rapidBlue` Repo

This repo already contains some of the code-side prerequisites:

- `aws-opentelemetry-distro` is already listed in [`pyproject.toml`](./pyproject.toml)
- the agent is hosted in AgentCore Runtime
- runtime observability is enabled in [`.bedrock_agentcore.yaml`](./.bedrock_agentcore.yaml)
- the app uses Strands and Code Interpreter in [`src/main.py`](./src/main.py)

That means the repo is already a good sandbox for learning both:

- observability
- evaluation configs

## 9. Notes And Common Pitfalls

- If traces are present but evaluations are empty, first check whether you created the evaluation configuration in the correct region.
- If the evaluation configuration is enabled but results are still missing, wait for the session idle timeout to expire.
- If you are using online evaluations, only fresh traffic after enablement is useful for learning.
- If you are using the CloudWatch Evaluations tab, select the correct agent and endpoint first.
- If the agent is external to AgentCore Runtime, make sure `service.name` matches what you configured in OTEL.

## 10. Suggested One-Sentence Summary

We enabled observability by instrumenting the agent with OpenTelemetry and ADOT, turning on the required CloudWatch and AgentCore tracing settings, and verifying traces, logs, and metrics in CloudWatch. We enabled evaluations by creating AgentCore online evaluation configurations against the agent endpoint or trace log groups, selecting built-in evaluators, then generating fresh traffic and reading the results in CloudWatch.
