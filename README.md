# Fleet Maintenance Management Playbook

Free Fleet Maintenance Management playbook skill: give it to Meta Muse, Grok
Bot or Claude Code and your agent builds it for you: Vehicle, Department,
Location, Meter Reading, and more.

Keep every vehicle on the road and control what each mile costs to maintain.
Your agent builds it as a module on
[Semantius](https://www.semantius.com), the agent-first operational
data platform (free tier, or self-host it and keep your data). No
per-seat Fleet Maintenance Management license, no vendor lock-in: the
records, rules and permissions are yours.

## What you get

A working Fleet Maintenance Management module. The common setup includes
Vehicle register, Meter readings, Preventive maintenance schedules, Work
orders, Outside shop repairs, Parts used on repairs, Registration and permit
renewals, Shared maintenance programs, Problem reports, Technician work
assignment, Driver vehicle inspections, Fuel records.

Common setup entities: Vehicle, Department, Location, Meter Reading,
Maintenance Schedule, Service Task, Work Order, Work Order Task, Vendor,
Part, Work Order Part, Vehicle Renewal, Maintenance Program, Maintenance
Program Task, Vehicle Issue, Driver, Technician, Inspection Form, Vehicle
Inspection, Inspection Form Item, Inspection Result, Fuel Entry.

Also available in the questionnaire: Vehicle assignments, Annual safety
inspections, Technician labor time, Parts stock, Vehicle sale and disposal,
Inspection schedules, Warranty coverage, Parts purchase orders.

We recommend a short questionnaire first, so the setup fits your
company. Or your agent can implement the common setup. If a module
like this already exists, it extends it instead of rebuilding.

## Install

Instruct your agent to install the playbook skill. Give this to your
always-on agent (like Meta Muse or Grok Bot), or to one of the
[20+ coding agents](https://www.skills.sh/agent) that support skills
(like Claude Code):

```
Install the playbook skill from
github.com/semantius/fleet-maintenance-management-playbook
```

## Then instruct your agent

After installation, instruct your agent to build the module:

```
Build my Fleet Maintenance Management module with Semantius.
```

Your agent checks what already exists on your Semantius instance. We
recommend a short questionnaire first, so the setup fits your company.
Or your agent can implement the common setup. Then it shows the
entity list and builds it. You need a Semantius instance; the free tier is
enough to start.

## License

MIT
