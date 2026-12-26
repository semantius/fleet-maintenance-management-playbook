---
name: fleet-maintenance-management-playbook
description: >-
  Build a free Fleet Maintenance Management module on Semantius. Use for
  requests to build a Fleet Maintenance Management, vehicle maintenance,
  vehicle repair or preventive maintenance system, in any wording. Typical
  entities: Vehicle, Department, Location, Meter Reading, Maintenance
  Schedule, Service Task, Work Order, Work Order Task, Vendor, Part, Work
  Order Part, Vehicle Renewal, Maintenance Program, Maintenance Program Task,
  Vehicle Issue, Driver, Technician, Inspection Form, Vehicle Inspection,
  Inspection Form Item, Inspection Result, Fuel Entry. Agent-first system of
  record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
---

# Fleet Maintenance Management Playbook

Build a Fleet Maintenance Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Vehicle register. Entities: Vehicle, Department, Location. Enums: Vehicle
  Type.
- Meter readings. Entities: Meter Reading.
- Preventive maintenance schedules. Entities: Maintenance Schedule, Service
  Task, Meter Reading.
- Work orders. Entities: Work Order, Work Order Task, Service Task. Enums:
  Issue Priority, Repair Reason.

**Common:**

- Outside shop repairs. Entities: Vendor, Work Order, Work Order Task.
- Parts used on repairs. Entities: Part, Work Order Part, Work Order. Enums:
  Part Category.
- Registration and permit renewals. Entities: Vehicle Renewal. Enums:
  Renewal Type.
- Shared maintenance programs. Entities: Maintenance Program, Maintenance
  Program Task, Maintenance Schedule, Meter Reading, Service Task. Enums:
  Vehicle Type.
- Problem reports. Entities: Vehicle Issue, Driver, Work Order. Enums: Issue
  Priority.
- Technician work assignment. Entities: Technician, Work Order, Work Order
  Task.
- Driver vehicle inspections. Entities: Inspection Form, Vehicle Inspection,
  Driver, Inspection Form Item, Inspection Result, Vehicle Issue.
- Fuel records. Entities: Fuel Entry, Driver, Meter Reading. Enums: Fuel
  Type.

**Also available:**

- Vehicle assignments. Entities: Vehicle Assignment, Driver.
- Annual safety inspections. Entities: Annual Inspection, Technician,
  Vendor.
- Technician labor time. Entities: Labor Entry, Technician, Work Order, Work
  Order Task.
- Parts stock. Entities: Stock Movement, Part. Enums: Part Category, Stock
  Movement Reason.
- Vehicle sale and disposal. Entities: Vehicle Disposal.
- Inspection schedules. Entities: Inspection Schedule, Inspection Form,
  Vehicle Inspection.
- Warranty coverage. Entities: Warranty, Meter Reading.
- Parts purchase orders. Entities: Parts Purchase Order, Parts Purchase
  Order Line, Part, Vendor.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Other vehicle costs. Entities: Vehicle Expense.
- Work order templates. Entities: Part, Service Task, Work Order, Work
  Order Part, Work Order Task, Work Order Template, Work Order Template
  Line.
- Accident records. Entities: Driver, Vehicle Accident, Work Order.
- Engine fault codes. Entities: Vehicle Fault, Work Order.
- Standard repair codes. Entities: Repair Code, Work Order, Work Order
  Task.
- Vehicle downtime. Entities: Downtime Period.
- Parts stock counts. Entities: Part, Stock Count, Stock Count Line, Stock
  Movement.
- Vehicle recalls. Entities: Recall, Vehicle Recall, Work Order.
- Equipment and tools. Entities: Tool.
- Repair estimates and approval. Entities: Repair Estimate, Repair
  Estimate Line, Vendor, Work Order.
- Charging repairs to departments. Entities: Department, Department
  Charge, Work Order.
- Maintenance budgets. Entities: Department, Maintenance Budget, Work
  Order.
- Roadside inspection reports. Entities: Driver, Roadside Inspection,
  Roadside Violation, Work Order.
- Supplier part prices. Entities: Part, Supplier Part, Vendor.
- Tire tracking. Entities: Tire, Tire Check, Tire Mounting.
- Vehicle leases and loans. Entities: Meter Reading, Vehicle Lease,
  Vendor.
- Vehicle replacement planning. Entities: Replacement Plan.
- Roadside breakdowns. Entities: Driver, Roadside Breakdown, Vendor, Work
  Order.
- Part warranties. Entities: Meter Reading, Part, Warranty, Work Order,
  Work Order Part.
- Shop scheduling. Entities: Service Appointment, Service Bay, Work Order.
- Own fuel tanks. Entities: Fuel Delivery, Fuel Entry, Fuel Tank.
- Parts requests. Entities: Part, Parts Request, Technician, Work Order.
- Warranty claims. Entities: Vendor, Warranty, Warranty Claim, Work Order.
- Core returns. Entities: Core Return, Part, Vendor.
- Invoicing customers for repairs. Entities: Customer, Customer Invoice,
  Customer Invoice Line, Work Order.
- Major component tracking. Entities: Component Installation, Vehicle
  Component.
- Part kits. Entities: Part, Part Kit, Part Kit Item, Work Order, Work
  Order Part.
- Pool vehicle reservations. Entities: Driver, Vehicle Reservation.
- Repair campaigns. Entities: Repair Campaign, Repair Campaign Vehicle,
  Work Order.
- Technician qualifications. Entities: Technician, Technician
  Qualification.
- Trip logs. Entities: Driver, Trip Log.
- Wheel position layouts. Entities: Axle Configuration, Tire, Tire
  Mounting.
- Technician shifts. Entities: Technician, Technician Shift.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Telematics and GPS Tracking (Driver, Vehicle)
- Driver Safety and Compliance (Driver)
- Dispatch and Route Planning (Customer, Department, Driver, Location,
  Vehicle)
- Insurance and Claims
- Accounting (Customer, Department, Location, Vehicle, Vendor)
- Human Resources (Department, Location)
- Motor Pool Booking (Vehicle)

Similar products: AUTOsist, Fleetio, RTA Fleet360, Whip Around, Samsara,
Simply Fleet, Fleet Maintenance Pro, Cetaris, Eptura Asset.

**Notes (modeling facts the build applies):**

- Vehicle Inspection records which driver reviewed the last report before
  driving, and when (motor carrier safety rules).
- Annual Inspection keeps the inspection report as a file (motor carrier
  safety rules).
- Vehicle Disposal keeps a copy of the written odometer statement given to
  the buyer (odometer disclosure law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `fleet-maintenance-management` ("Fleet Maintenance Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Other vehicle costs, Work order templates, Accident records, Engine fault
   codes, Standard repair codes and 28 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Outside shop repairs, Parts used
   on repairs, Registration and permit renewals, Shared maintenance
   programs, Problem reports, Technician work assignment, Driver vehicle
   inspections, Fuel records), and apply any feature choices already named
   in the request. Also available features (Vehicle assignments, Annual
   safety inspections, Technician labor time, Parts stock, Vehicle sale and
   disposal, Inspection schedules, Warranty coverage, Parts purchase orders)
   are included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Fleet Maintenance Management" with slug `fleet-maintenance-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
