---
name: fleet-maintenance-management-playbook
description: >-
  Build a free Fleet Maintenance Management module on Semantius. Use for
  requests to build a Fleet Maintenance Management, vehicle maintenance,
  vehicle repair or preventive maintenance system, in any wording. Typical
  entities: Vehicles, Departments, Locations, Maintenance Schedules, Meter
  Readings, Service Tasks, Work Orders, Work Order Tasks, Issues, Inspection
  Form Items, Inspection Forms, Inspection Results, Inspections, Vendors,
  Vehicle Renewals, Drivers, Vehicle Assignments, Fuel Entries, Maintenance
  Programs, Program Services, Stock Levels, Stock Movements, Parts,
  Stockrooms, Work Order Parts, Labor Entries, Technicians. Agent-first system
  of record: entities, relationships, roles, permissions, rules and business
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

- Vehicle register. Entities: Vehicles, Departments, Locations. Enums: Fuel
  Type, Vehicle Type.
- Preventive maintenance. Entities: Maintenance Schedules, Meter Readings,
  Service Tasks. Enums: Meter Type.
- Work orders. Entities: Work Orders, Service Tasks, Work Order Tasks.
  Enums: Repair Priority, Repair Reason.
- Meter readings. Entities: Meter Readings. Enums: Meter Type.
- Issues. Entities: Issues. Enums: Repair Priority.
- Vehicle inspections. Entities: Inspection Form Items, Inspection Forms,
  Inspection Results, Inspections, Issues. Enums: Inspection Type.

**Common:**

- Outside repairs. Entities: Vendors, Work Orders. Enums: Vendor Type.
- Vehicle renewals. Entities: Vehicle Renewals. Enums: Renewal Type.
- Vehicle assignments. Entities: Drivers, Vehicle Assignments.
- Fuel tracking. Entities: Fuel Entries, Meter Readings. Enums: Fuel Type,
  Meter Type.
- Maintenance programs. Entities: Maintenance Programs, Maintenance
  Schedules, Program Services, Service Tasks. Enums: Meter Type, Vehicle Type.
- Parts inventory. Entities: Stock Levels, Stock Movements, Locations,
  Parts, Stockrooms, Work Order Parts, Work Orders. Enums: Part Category,
  Stock Movement Reason.
- Parts used on repairs. Entities: Parts, Work Order Parts, Work Orders.
  Enums: Part Category.
- Technician labor time. Entities: Labor Entries, Technicians, Work Order
  Tasks, Work Orders. Enums: Labor Type.

**Also available:**

- Warranties. Entities: Warranties, Parts.
- Accidents. Entities: Accidents, Drivers. Enums: Accident Type.
- Vehicle expenses. Entities: Vehicle Expenses, Vendors. Enums: Expense
  Type.
- Inspection schedules. Entities: Inspection Schedules, Inspection Forms,
  Inspections.
- Recalls. Entities: Recalls, Vehicle Recalls.
- Engine fault codes. Entities: Fault Codes, Issues.
- Purchase orders. Entities: Purchase Orders, Parts, Purchase Order Lines,
  Vendors.
- Vehicle downtime. Entities: Downtime Periods. Enums: Downtime Reason.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Repair estimates. Entities: Repair Estimate Lines, Repair Estimates,
  Vendors, Work Orders.
- Replacement plans. Entities: Replacement Plans.
- Vehicle disposals. Entities: Vehicle Disposals.
- Work order templates. Entities: Parts, Service Tasks, Template Parts,
  Template Tasks, Work Order Parts, Work Order Tasks, Work Order Templates,
  Work Orders.
- Shop scheduling. Entities: Locations, Service Appointments, Service
  Bays, Work Orders.
- Driver licenses. Entities: Driver Licenses, Drivers.
- Repair invoices. Entities: Repair Invoices, Vendors, Work Orders.
- Technician certifications. Entities: Technician Certifications,
  Technicians.
- Vehicle leases. Entities: Vehicle Leases, Vendors.
- Tire tracking. Entities: Tire Installations, Tire Readings, Tires.
- Equipment. Entities: Equipment.
- Stock counts. Entities: Parts, Stock Count Lines, Stock Counts, Stock
  Levels, Stock Movements, Stockrooms.
- Maintenance budgets. Entities: Departments, Maintenance Budgets, Work
  Orders.
- Roadside inspections. Entities: Roadside Inspections, Roadside
  Violations.
- Trip logs. Entities: Drivers, Trips.
- Warranty claims. Entities: Vendors, Warranties, Warranty Claims, Work
  Orders.
- Part requests. Entities: Part Requests, Parts, Work Orders.
- Shop tools. Entities: Technicians, Tool Checkouts, Tools.
- Repair codes. Entities: VMRS Codes, Work Order Tasks, Work Orders.
- Vehicle reservations. Entities: Drivers, Vehicle Reservations.
- Part kits. Entities: Part Kit Items, Part Kits, Parts, Work Order Parts,
  Work Orders.
- Road calls. Entities: Road Calls, Vendors.
- Approval rules. Entities: Approval Rules, Work Orders.
- Tickets and violations. Entities: Drivers, Traffic Tickets.
- Vendor part prices. Entities: Parts, Vendor Part Prices, Vendors.
- Charging entries. Entities: Charging Entries.
- Core returns. Entities: Core Returns, Parts, Vendors.
- Department chargebacks. Entities: Department Chargebacks, Departments,
  Work Orders.
- Repair billing. Entities: Customers, Departments, Invoice Lines,
  Invoices, Work Orders.
- Fuel tanks. Entities: Fuel Deliveries, Fuel Entries, Fuel Tanks.
- Repair campaigns. Entities: Campaign Vehicles, Repair Campaigns.
- Satisfaction surveys. Entities: Survey Responses, Work Orders.
- Technician shifts. Entities: Technician Shifts, Technicians.
- Axle configurations. Entities: Axle Configurations, Tire Installations,
  Tires.
- Equipment assignments. Entities: Equipment, Equipment Assignments.
- Stock transfers. Entities: Parts, Stock Levels, Stock Transfers,
  Stockrooms.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Vehicle tracking and telematics (Drivers)
- Dispatch and route planning (Departments, Drivers, Locations, Vendors)
- Driver safety and compliance (Drivers)
- Accounting (Customers, Departments, Locations, Vendors)
- Insurance claims
- Fuel tax reporting
- Human resources and payroll (Departments, Locations)

Similar products: AUTOsist, Fleetio, RTA Fleet360, Whip Around, Samsara,
Simply Fleet, Fleet Maintenance Pro, Fullbay.

**Notes (modeling facts the build applies):**

- Issue records who certified that the defect was repaired or needed no
  repair, and when (federal motor carrier safety rules).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- VIN lookup (Vehicles): Fill in the make, model, year and specifications
  of a vehicle from an outside VIN database.
- Odometer sync (Meter Readings, Vehicles): Take odometer and engine hours
  from the vehicle tracking provider every day.
- Fuel card import (Fuel Entries): Take fuel purchases from the fuel card
  provider.
- Fault codes from tracking devices (Fault Codes, Vehicles): Take engine
  fault codes from the vehicle tracking provider as they occur.
- Recall lookup (Recalls, Vehicle Recalls, Vehicles): Check the vehicles
  regularly against the manufacturer or federal recall data.
- Invoice scanning (Work Orders): Read a photo or PDF of an outside shop's
  invoice and fill in the work order from it.
- Work orders created when service is due (Maintenance Schedules, Work
  Orders): Create a work order by itself when a maintenance schedule comes
  due.
- Barcode scanning of parts (Parts, Stock Levels): Scan a barcode with a
  phone or scanner to find, use or count a part.
- Inspections without a connection (Inspection Results, Inspections): Let
  drivers fill in an inspection on a phone without a connection and send it
  later.
- Factory maintenance schedule lookup (Maintenance Schedules, Vehicles):
  Take the recommended service intervals of a vehicle from the
  manufacturer's data.
- Costs to accounting (Purchase Orders, Work Orders): Send approved
  repair, parts and purchase costs to the accounting system.
- Inspection reports from telematics (Inspections, Issues): Take driver
  inspection reports and defects made in the tracking provider's driver app.
- Outside shop repair feed (Repair Estimates, Vendors, Work Orders):
  Exchange estimates, approvals and invoices electronically with outside
  repair shops.
- Parts supplier ordering (Parts, Purchase Orders): Look up prices and
  stock in a parts supplier's catalog and send the order to it.
- Labor time guide lookup (Work Order Tasks, Work Order Templates): Look
  up the standard repair time for a job in an outside labor guide.
- Tolls and tickets from a service provider (Traffic Tickets, Vehicle
  Expenses): Take toll and ticket notices for the license plates from a
  provider that collects them.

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
   Repair estimates, Replacement plans, Vehicle disposals, Work order
   templates, Shop scheduling and 31 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Outside repairs, Vehicle renewals,
   Vehicle assignments, Fuel tracking, Maintenance programs, Parts
   inventory, Parts used on repairs, Technician labor time), and apply any
   feature choices already named in the request. Also available features
   (Warranties, Accidents, Vehicle expenses, Inspection schedules, Recalls,
   Engine fault codes, Purchase orders, Vehicle downtime) are included only
   when the request or questionnaire chooses them.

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

   Before that response, write
   `fleet-maintenance-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
