# Task 2: VPC Network and Subnet Plan

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

**Field:** Cloud Computing · **Level:** Foundation · **Time:** about 12 hours

## The situation

Jharokha Tickets Pvt Ltd (fictional) sells tickets online for concerts, stand-up comedy, theatre and league matches in 14 Indian cities. Its tech team works from Indore. Today only the customer-facing ticket app runs in the cloud, in a quick test account set up in 2025. Everything else runs on old servers in the Indore office server room. The team has decided to build a proper cloud setup and move everything into it before the server-room lease ends on 31 March 2027.

The cloud lead wants an **address plan** before anyone builds anything. Once servers are running on a network, changing its addresses means rebuilding almost everything. And Jharokha's network is already crowded: an office LAN, a staff VPN, a box-office network at 23 venues, a payments partner, a warehouse, a vendor link, an old lab that is still routed, and more. A careless choice would clash with one of them, and traffic would silently go to the wrong place.

Your job is to design the plan on paper: one aggregate block, four VPCs in two regions, 27 subnets sized for real peak load, and route tables that let the right traffic through and keep the wrong traffic out. A checker script tells you which rules your plan breaks.

You do **not** need a cloud account, a credit card or any paid tool for this task.

## What is in this kit

| File | What it is |
| --- | --- |
| `NETWORK-REQUIREMENTS.md` | The cloud lead's requirements: the four VPCs, address rules, sizing rules, routing rules, the meaning of each test and the file formats. **Read this first.** |
| `existing-networks.csv` | 16 networks that already exist, are reserved or are planned (`id, name, owner, address_block, status, notes`). The `address_block` column was collected from old spreadsheets, router configs and vendor forms, so it uses several different notations. |
| `capacity.csv` | 12 rows (`env, tier, zones, peak_hosts_per_zone, what_runs_here`): the peak number of addresses each subnet must hold. |
| `required-flows.csv` | 27 routing tests (`flow_id, from_subnets, to, expect, why`). Your route tables must pass all of them. |
| `existing-networks-normalised.template.csv` | Starting file for your clean CIDR list. Copy it to `existing-networks-normalised.csv`. |
| `network-plan.template.json` | Starting shape for your plan. Copy it to `network-plan.json`. |
| `tools/check_plan.py` | The checker. It prints one PASS or FAIL line per check (38 checks). It tells you what is wrong, not what the answer is. |
| `tools/existing-hashes.json` | Data used by the checker to confirm your normalised networks. Do not edit it. |

You need Python 3.9 or newer (standard library only). Python's built-in `ipaddress` module is very useful here, but you may also work in a spreadsheet and check your maths by hand.

## Steps

1. Create a public GitHub repository, for example `jharokha-network-plan`. Copy every file and folder from this kit into it.
2. Read `NETWORK-REQUIREMENTS.md` twice. Then open `existing-networks.csv` and read every row, including the `status` and `notes` columns.
3. **Clean up the existing networks.** Copy `existing-networks-normalised.template.csv` to `existing-networks-normalised.csv` and write every row in proper CIDR form. Work out what each notation means; some rows need more than one CIDR block. Run the checker until line `N1` passes. (The other lines will fail for now. That is expected.)
4. **Choose the aggregate and the VPC blocks.** Mark every existing network on a simple map of the private address space. Pick one free /14 for `cloud_aggregate`. Place the four VPCs inside it at the sizes the requirements allow.
5. **Size every subnet.** For each row of `capacity.csv`, work out `ceil(peak × 1.3)`, then the smallest subnet size whose usable addresses (size minus 5) are enough. Write your working in a table: you will need it for `ADDRESS-PLAN.md`.
6. **Lay out tier blocks and subnets.** In each VPC, choose one tier block per tier, then place that tier's subnets inside it, one per zone. Fill in the `vpcs` part of `network-plan.json`.
7. **Write the route tables.** Go through `required-flows.csv` row by row and decide which routes each subnet needs. Fill in `route_tables`. Run `python tools/check_plan.py network-plan.json existing-networks-normalised.csv` and fix every FAIL line until you get `38 PASS, 0 FAIL`.
8. **Document it.** Write `ADDRESS-PLAN.md`, draw `network-diagram.png` (or `.svg`), and write your repository `README.md` with the checker output and your answers to the five questions below.

## The five questions (answer them in your README)

1. Why can `10.0.0.0/14` not be the cloud aggregate? Name every existing network it would clash with.
2. Explain, in one or two sentences each, how you converted the `address_block` values of `EX07`, `EX11` and `EX15` into CIDR form.
3. `dr-app` needs 194 addresses at peak. Why is a /24 not enough? Show the numbers.
4. What would go wrong during a zone failure if `prod-app-b` used `nat-a` instead of `nat-b`?
5. Why does the prod data route table send only the DR **data tier block** to `peer-prod-dr`, and not the whole DR VPC?

## Deliverables

One public GitHub repository link. The repository must contain:

- `existing-networks-normalised.csv`: all 16 rows in clean CIDR form.
- `network-plan.json`: your complete plan.
- `ADDRESS-PLAN.md`: one table with every VPC, tier block and subnet. For each subnet show its CIDR, its usable addresses and the number it needs (`ceil(peak × 1.3)`). Add one line saying how much space is left free in prod for a future fourth zone.
- `network-diagram.png` or `network-diagram.svg`: the two regions, four VPCs with their CIDRs, the zones, the tiers, and the gateways (`igw`, NAT gateways, `tgw`, `peer-prod-dr`, `pcx-payments`). Any free tool is fine (diagrams.net, Excalidraw, even a neat hand drawing photographed).
- The kit files and the `tools/` folder, unchanged, so the reviewer can run the checker.
- `README.md` with: the exact checker command, the full checker output pasted as text, and your answers to the five questions.

## Also part of this project: Will it still fit in three years?

Assume that every subnet grows by 40% a year. Find the first one that becomes full and in which year. Then show where a third region would go in your plan without moving anything.

- **Hand in:** A section "Growth" in ADDRESS-PLAN.md with a small table for three years and the block for the third region
- **Your reviewer checks:** The calculation starts with the usable addresses, and the third region overlaps nothing, as the checker or a short script shows.

## How to submit

Make the repository **public** and open it in a private browser window to check that it opens without a login. Paste the repository link (for example `https://github.com/your-name/jharokha-network-plan`) into the Task 2 box on your Torodo dashboard. Do not upload files anywhere else. A person reviews every submission within 24 hours.

## Acceptance criteria

Your submission is accepted when all of these are true:

1. The repository link opens without a login and has every file listed under Deliverables.
2. When the reviewer runs `python tools/check_plan.py network-plan.json existing-networks-normalised.csv`, the result is `38 PASS, 0 FAIL`, and it matches the output pasted in your README.
3. `ADDRESS-PLAN.md` lists all 4 VPCs, 12 tier blocks and 27 subnets, and every CIDR in it is the same as in `network-plan.json`. The usable and needed numbers are correct.
4. The diagram shows both regions, all four VPCs with their CIDRs, the tiers and zones, and all five kinds of gateway or link.
5. All five questions are answered correctly and specifically, with real names and numbers from this kit.

## Before you submit, check yourself

- Did you treat the retired lab network and the partner's reserved block as "in use"? Why?
- How many usable addresses does a /28 have in this cloud? A /27?
- If you change your `prod` route tables to send the whole aggregate to `tgw`, which test fails, and why is that a real security problem?
- Does every number in `ADDRESS-PLAN.md` come from your plan file, not from memory?
- Did you paste the checker output from your last run, after your last change?

Data notice: all data is synthetic and created for Torodo. Jharokha Tickets, its offices, venues, partners and networks are fictional. The internet test address `198.51.100.77` is from a range reserved for documentation.
