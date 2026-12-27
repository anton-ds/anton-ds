# Anton Dolganin

**Senior Backend Engineer — Go & Java** · Distributed systems, high load, cloud-native

Open to remote work (CET) · employment, EOR or B2B · no visa sponsorship required

**[dolganin.dev](https://dolganin.dev/)** · [Projects](https://dolganin.dev/#projects) · [Write to me](https://dolganin.dev/#contact) · [LinkedIn](https://www.linkedin.com/in/antonds/)

Fifteen years of production backend: event-driven architectures on Kafka, gRPC services, stateful workloads on Kubernetes. The last five on Go, with Java and Spring Boot alongside.

Ten years at Bitrix24, Russia's answer to Salesforce: I joined as a freelancer, earned MVP status in their partner program and became a team lead. Then four years at a major bank. The first taught me to build a product people use every day; the second showed me real high load from the inside.

I take a service end to end — data model, API contract, rollout, on-call. I'm accountable for what ships, not for what's committed.

## Things I've built at work

**Predictive autoscaling for Kubernetes** — a controller on Operator SDK with
its own CRD that reads the marketing campaign calendar and pre-warms JVM pods
before the spike arrives, instead of reacting to it after. Written in Go with
client-go.

**Killed a 120 GB in-memory cluster** — replaced an Apache Ignite deployment
with a single PostgreSQL table of about 8 GB. Same workload, production-like
load test, a fraction of the hardware and none of the operational pain.

**REST → gRPC migration** — moved the hot paths of a distributed backend to
gRPC and Protobuf, which took a visible bite out of p99.

**Event-driven consistency on Kafka** — idempotent consumers keyed on business
identifiers, the outbox pattern for publishing, and reconciliation jobs for
everything the network lost anyway.

**70+ apps on the Bitrix24 marketplace** — installed on 200,000+ portals, one
of them past 100,000 installs. Built from idea to release, paid and B2B.

**Core features inside Bitrix24** — the task kanban, the backend of the site
builder, AI integrations, and the MySQL → PostgreSQL migration.

Plus fifteen years of the things that don't make lists: legacy untangled, incidents closed, migrations that nobody noticed.

## How I work

AI isn't a threat to my craft — it's the strongest tool I've worked with. I build agentically every day: **the agent writes the code, I keep the architecture, the product decisions and the release.** Accountability doesn't move — I decide what gets built and what ships, and I'm the one on the hook when it breaks.

Quality rests on the process, not on luck. Roles are split: one agent writes; a second reviews the code without knowing the business task, so it judges what was written, not what was intended; a third hunts for security holes. The rules are mine, strict and numbered, and the limits are enforced by a script, not by a polite line in a prompt. Every project has its own set of agents and rules: they live and grow with it.

This isn't a theory about productivity. In four months, working this way has produced four live products, with four more in progress, alongside a full-time role. Times have changed: you write far less code by hand, and what matters now is understanding what's under the hood and being able to write the agent a precise spec.

I read its output like an editor, not a reviewer. The code is usually fine; the wording is what lies.

## Projects

These aren't all the projects of my career, of course: that count passed a couple of hundred long ago. This is more about what AI can do: everything below was made in a few months. What comes next, I don't know yet.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/dumpster-royale/"><img src="https://dolganin.dev/assets/cover/dumpster-royale-cover-800.webp" alt="Dumpster Royale" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/dumpster-royale/"><b>Dumpster Royale</b></a> · <i>In development</i><br>
      A play-money casino that shows engineers how fintech and iGaming work inside.
    </td>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/root-node-city/"><img src="https://dolganin.dev/assets/cover/root-node-city-cover-800.webp" alt="ROOT: Node City" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/root-node-city/"><b>ROOT: Node City</b></a> · <i>In development</i><br>
      A story-driven browser game that teaches beginners the Linux terminal by using it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/heavy-water/"><img src="https://dolganin.dev/assets/cover/heavy-water-cover-800.webp" alt="Heavy Water" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/heavy-water/"><b>Heavy Water</b></a> · <i>In development</i><br>
      A dark-comedy browser game about flooded-world pirates, made for phone sessions.
    </td>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/archreview/"><img src="https://dolganin.dev/assets/cover/archreview-cover-800.webp" alt="Archreview" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/archreview/"><b>Archreview</b></a> · <i>Live</i><br>
      Draw a system, get it checked, see what is missing. For backend engineers.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/la-toga/"><img src="https://dolganin.dev/assets/cover/la-toga-cover-800.webp" alt="La Toga" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/la-toga/"><b>La Toga</b></a> · <i>Live</i><br>
      A detective game for curious people: think like a lawyer, on real Spanish law.
    </td>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/loadville-courier/"><img src="https://dolganin.dev/assets/cover/loadville-courier-cover-en-800.webp" alt="The Loadville Courier" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/loadville-courier/"><b>The Loadville Courier</b></a> · <i>Live</i><br>
      Real tech outages retold as small-town news, for engineers and the curious.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dolganin.dev/projects/ni-papa/"><img src="https://dolganin.dev/assets/cover/ni-papa-cover-800.webp" alt="Ni Papa" width="100%"></a><br>
      <a href="https://dolganin.dev/projects/ni-papa/"><b>Ni Papa</b></a> · <i>Live</i><br>
      A comedy game for adults who want to practise Spanish by talking to people.
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## Stack

**Languages** — Go, Java, Spring Boot, TypeScript, Node.js, Python, Rust, C

**Infrastructure** — Kubernetes (Operator SDK, CRD, client-go), Docker, AWS, Linux, Nginx, Jenkins, GitHub Actions

**Data & messaging** — Apache Kafka, Redpanda, PostgreSQL, ClickHouse, Redis, Elasticsearch, Apache Ignite

**Observability** — Prometheus, Grafana, OpenTelemetry, Tempo, Loki

**Practices** — microservices, event-driven architecture, CQRS, DDD, REST and gRPC/Protobuf, high availability and recovery, on-call

**AI** — agentic development, Anthropic API, LLM as a judge with structured output, prompt design

## Open to work

Fully remote, CET. I work with companies worldwide — employment, EOR or B2B. No visa sponsorship required.

English C1 · Russian native

[Write to me](https://dolganin.dev/#contact) · [LinkedIn](https://www.linkedin.com/in/antonds/)
