<p align="center"><img src="assets/banner.svg" alt="Terraform: One Network Module, Three Environments" width="100%"></p>

| | |
|-|-|
| **Time** | 90-105 min |
| **Cost** | free (no NAT Gateway: it would cost money) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2, Terraform 1.10 or newer, git and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** the team built each environment's network by copying a Terraform folder, and the copies drifted apart. You write one reusable **module** for the network and create dev, staging and QA from it, each with one line.

| You start with | You finish with |
|----------------|-----------------|
| a root configuration with a map of environments and an empty module with a `TODO` list | a `modules/network` with inputs, checks and outputs, used for every environment, QA added and removed with one line, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=45bda4ae" width="300" alt="One module called three times to make three networks"></p>

Dev and staging were built by copying the same folder, and the copies drifted: one has a typo in a route, the other is missing a subnet. This afternoon the new QA team wants a third network. The goal: nobody makes a third copy. You also find out, with your own eyes, why `count` is dangerous here.

> [!IMPORTANT]
> **Your mission**
> - Write the module `modules/network`: a VPC, public and private subnets across availability zones, routes, and an **optional** NAT Gateway (off by default)
> - Give the module a contract: typed variables with descriptions and **validation** that rejects bad input with a clear message
> - Call it from the root with `for_each` over the environments
> - Add the `qa` environment, read the plan, remove it again
> - Run a free experiment that shows what `count` does to your resources when the list changes
> - Tear it down and prove it

**Time:** 90-105 min | **Cost:** free (the NAT Gateway is off: it would cost money every hour) | **You need:** an AWS administrator user, the AWS CLI v2, Terraform 1.10 or newer, git and a terminal. Everything uses `us-east-1`.

> [!NOTE]
> **Note** You share one AWS account with your whole class, so every resource this lab creates carries a `student` tag with your **handle**: your IAM user name in lowercase (`.lab/handle.sh` prints it). The provided `data "external"` block in `terraform/main.tf` adds the tag for you, so leave it alone. The checks and the teardown proof only look at resources with your handle, and never touch your classmates'.


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **module** | a folder of Terraform code you can call several times, like a function. It has inputs (variables) and outputs |
| **input variable / validation** | a value the caller must give. A `validation` block rejects bad values with your own message, before anything is created |
| **output** | a value the module hands back to the caller |
| **`for_each` / `count`** | two ways to make several copies. `for_each` names each copy by a key; `count` numbers them 0, 1, 2 |
| **NAT gateway** | lets private subnets reach the internet; it costs money every hour, so it is off by default here |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Look around

1. **Fork** this repository and clone it. In `terraform/` you have a root configuration with a map of environments (`dev` and `staging`) and an empty `modules/network/` folder with a `TODO` list in each file.
2. Read the TODO list of the module before you write anything. A module is a small API: decide what goes **in** (variables), what comes **out** (outputs) and what stays **inside** (everything else).

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - The module

<p align="center"><img src="assets/gifs/recon.gif?v=03be5a3c" width="640" alt="Terminal recording: verify.sh on the starter with 14 failed checks because the dev and staging networks do not exist yet"></p>

Write the three files in `terraform/modules/network/`, starting with `variables.tf` (the example in `main.tf` already uses its inputs):

**`variables.tf`**: four inputs, each with `type` and `description`:

| Variable | Rules |
|----------|-------|
| `name` | validation: 2 to 20 characters, lowercase letters, digits and `-` |
| `cidr` | validation: a valid CIDR with a prefix between `/16` and `/20` |
| `az_count` | default `2`, validation: 1 to 3 |
| `enable_nat` | `bool`, default `false` |

**`main.tf`**: the zones, the VPC and the internet gateway are already written at the top as an example. Add the resources listed in the TODO below them. Two rules:

- Subnets use **`for_each` over the zone names** (`toset(local.azs)`), not `count`. Each subnet gets a `/24` from `cidrsubnet()`.
- The NAT Gateway, its Elastic IP and the private route table exist **only** when `enable_nat` is true (`count = var.enable_nat ? 1 : 0`). A NAT Gateway costs money every hour.

**`outputs.tf`**: `vpc_id`, `public_subnet_ids` and `private_subnet_ids` (lists). Do not output more than a caller needs.

Try the validation before you ever apply: call the module with `cidr = "10.0.0.0/8"` and read the error.

<details>
<summary>Show a hint for variables.tf (validation)</summary>

Try writing the four variables yourself first. If the validation conditions are the hard part, this is one way (`can(...)` turns an error into `false`, which is what a validation wants):

```hcl
variable "name" {
  description = "Environment name, used in every resource name"
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9-]{2,20}$", var.name))
    error_message = "name must be 2 to 20 characters: lowercase letters, digits and -."
  }
}

variable "cidr" {
  description = "Address range of the VPC"
  type        = string

  validation {
    condition     = can(cidrhost(var.cidr, 0)) && can(regex("/(1[6-9]|20)$", var.cidr))
    error_message = "cidr must be a valid CIDR block with a prefix between /16 and /20."
  }
}

variable "az_count" {
  description = "How many availability zones to use"
  type        = number
  default     = 2

  validation {
    condition     = var.az_count >= 1 && var.az_count <= 3
    error_message = "az_count must be 1, 2 or 3."
  }
}

variable "enable_nat" {
  description = "Create a NAT Gateway for the private subnets (costs money every hour)"
  type        = bool
  default     = false
}
```

</details>

<details>
<summary>Show a hint for main.tf (subnets, routes, optional NAT) and outputs.tf</summary>

Add this **below** the example in `modules/network/main.tf`, then delete the `TODO` block. Read it before you paste it: why is the third number of `cidrsubnet()` the position of the zone in the list (`index(local.azs, each.key)`), and why do the private subnets start at `10 +`?

```hcl
resource "aws_subnet" "public" {
  for_each                = toset(local.azs)
  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = cidrsubnet(var.cidr, 8, index(local.azs, each.key))
  map_public_ip_on_launch = true
  tags                    = merge(local.tags, { Name = "${var.name}-public-${each.key}" })
}

resource "aws_subnet" "private" {
  for_each          = toset(local.azs)
  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = cidrsubnet(var.cidr, 8, 10 + index(local.azs, each.key))
  tags              = merge(local.tags, { Name = "${var.name}-private-${each.key}" })
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = merge(local.tags, { Name = "${var.name}-public" })
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

resource "aws_eip" "nat" {
  count  = var.enable_nat ? 1 : 0
  domain = "vpc"
  tags   = merge(local.tags, { Name = "${var.name}-nat" })
}

resource "aws_nat_gateway" "this" {
  count         = var.enable_nat ? 1 : 0
  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public[local.azs[0]].id
  tags          = merge(local.tags, { Name = "${var.name}-nat" })
  depends_on    = [aws_internet_gateway.this]
}

resource "aws_route_table" "private" {
  count  = var.enable_nat ? 1 : 0
  vpc_id = aws_vpc.this.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.this[0].id
  }
  tags = merge(local.tags, { Name = "${var.name}-private" })
}

resource "aws_route_table_association" "private" {
  for_each       = var.enable_nat ? aws_subnet.private : {}
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private[0].id
}
```

And `outputs.tf`:

```hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "public_subnet_ids" {
  value = [for s in aws_subnet.public : s.id]
}

output "private_subnet_ids" {
  value = [for s in aws_subnet.private : s.id]
}
```

This code passes `terraform validate` together with the rest of the lab. You still have to read your own plan before you apply it.

</details>

> [!NOTE]
> **Think** Validation runs at *plan* time, before anything is created. Why is that worth more than an error from AWS after ten resources already exist?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Call it for every environment

In the root `main.tf` do the `TODO`: one `module "network"` block with `for_each = var.environments`, passing `name = each.key` and `cidr = each.value`. Add an output `vpc_ids` that maps each environment name to its VPC id.

```bash
cd terraform
terraform init
terraform fmt -recursive
terraform validate
terraform plan
```

<details>
<summary>Show the module call</summary>

```hcl
module "network" {
  source   = "./modules/network"
  for_each = var.environments
  name     = each.key
  cidr     = each.value
}

output "vpc_ids" {
  value = { for env, m in module.network : env => m.vpc_id }
}
```

</details>

Count the resources in the plan: how many per environment? Apply it. Look at the resource addresses with `terraform state list`.

Now the point of the whole lab. Add a third environment to the map in the root, **one line**:

```hcl
qa = "10.30.0.0/16"
```

Run `terraform plan`. How many resources does it add, and does it touch `dev` or `staging`? Apply it. Then delete the line and plan again: it must destroy **only** `qa`. Apply that too.

> [!NOTE]
> **Think** The plan for adding `qa` touched nothing else. What property of `for_each` over a map makes that true? What would the addresses look like if the environments were in a list used with `count`?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Why not count? (a free experiment)

In `experiments/count-vs-for-each/` there is a tiny configuration with **no AWS**. It creates the same three zone names twice: once with `count`, once with `for_each`. Nothing leaves your laptop.

```bash
cd experiments/count-vs-for-each
terraform init
terraform apply
```

Now edit `main.tf` and remove the **first** zone from the list (`us-east-1a`), then:

```bash
terraform plan
```

Compare the two halves of the plan. Which resources does the `count` version want to change or destroy? Which does the `for_each` version destroy?

Put the zone back, destroy the experiment (`terraform destroy`) and go back to the main folder.

> [!NOTE]
> **Think** `count` identifies resources by *position* (`[0]`, `[1]`, `[2]`). Imagine those were three subnets with servers in them. What would the `count` plan do to your servers when you removed one zone from the start of the list?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - The NAT switch (optional but worth a minute)

Pass `enable_nat = true` for `dev` only (for example `enable_nat = each.key == "dev"` in the module call) and look at the plan: how many extra resources? Apply it **only if you will destroy it in the next ten minutes**. Switch it back to `false` and apply again; confirm the NAT Gateway is gone in the console.

> [!NOTE]
> **Think** A NAT Gateway costs roughly 32 dollars per month, per gateway, even with no traffic. If every environment in a company had its own, what would you change for dev and what would you keep for production?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=7218e1ed" width="640" alt="Terminal recording: verify.sh checking both environments, the routes and the state, ending with ALL CHECKS PASSED 25 of 25"></p>

```bash
./verify.sh
```

It checks the module (typed variables, validation, `for_each`, the conditional NAT, the outputs), the root, and the **real networks** in AWS: exactly `dev` and `staging` (so `qa` must be gone again), their subnets, routes and no NAT Gateway. It ends by running `terraform plan` and requiring "no changes". Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `Invalid for_each argument`: the keys must be known at plan time (strings from a variable are, ids of resources not yet created are not). `Module not installed`: run `terraform init` again after adding a module block. `A managed resource has not been declared`: check the name in the output (`module.network[each.key]`, or use a `for` expression over `module.network`).

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=59ee0ff0" width="640" alt="Terminal recording: teardown.sh destroying 18 resources, then verify-teardown.sh ending with TEARDOWN VERIFIED 6 of 6"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh` (it runs `terraform destroy`).

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `terraform/` with your root module and `modules/network/`

**Questions to answer**

1. Paste the plan for adding the `qa` environment. How many resources, which addresses? Then paste the plan for removing it again. Why is `for_each` over a map safer than `count` for this?
2. You first wrote `count` for the subnets and then removed the first availability zone. What did the plan want to do to the other subnets, and why? How does `for_each` avoid it?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
