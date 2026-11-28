## Description: <br>
Yzl Aiot North lets agents and applications read device data, latest telemetry, history, aggregates and alarms from the YZL-AIoT platform (aiot.yzlkj.com) over its northbound REST API, and send set/get commands. It ships Python and Node.js clients, a REST polling Bridge with Webhook delivery, and notes on northbound MQTT. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[yzlkj](https://clawhub.ai/user/yzlkj) <br>

### License/Terms of Use: <br>
MIT-0 <br>

## Use Case: <br>
Backend and integration developers use this skill to connect platform device data to their own applications, dashboards, databases or incident pipelines, and to adjust per-metric properties such as access, data type, label and visibility. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: The skill can send device commands and change metric access to rw. <br>
Mitigation: Use least-privileged accounts, confirm target device and metric before commands, and keep Bridge command endpoints disabled unless explicitly needed. <br>
Risk: Credentials (JWT, account password, API key, device password) may leak if embedded in code. <br>
Mitigation: Supply credentials only through environment variables or a secret manager; never log Authorization or X-API-Key headers. <br>
Risk: Exceeding the northbound user quota (base + devices x per-device, per second; writes cost 3x) returns 429. <br>
Mitigation: Poll no faster than one request per device per second, prefer MQTT or the Bridge, and back off exponentially on 429. <br>
Risk: Northbound MQTT requires platform-issued credentials; user JWT or API keys are rejected. <br>
Mitigation: Use the REST Bridge when no dedicated MQTT credential exists. <br>

## Reference(s): <br>
- [ClawHub release page](https://clawhub.ai/yzlkj/yzl-aiot-north) <br>
- [YZL AIoT platform](https://aiot.yzlkj.com) <br>
- Contact: 089836692518 / 18689850608 <br>

## Skill Output: <br>
**Output Type(s):** [Text, Code, Shell commands, Guidance] <br>
**Output Format:** [Markdown with Python/JavaScript snippets and shell commands] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Requires Python 3.8+ or Node.js 18+ and platform credentials.] <br>

## Skill Version(s): <br>
2.0.1 (source: server release metadata and artifact _meta.json) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
