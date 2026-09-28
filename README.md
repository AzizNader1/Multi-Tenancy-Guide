# The Complete Mastery Guide to Multi-Tenancy and Building SaaS Applications in .NET

### From Absolute Beginner to SaaS Architect — A Step-by-Step Journey

> **The most comprehensive .NET SaaS handbook ever written.**
> This guide takes you from "I've never built a SaaS" to "I architect multi-region, multi-tenant platforms for enterprise customers." Every concept is introduced with a plain-English analogy, demonstrated with hands-on code, and reinforced with real-world examples, common mistakes, and progressive challenges.
>
> **Target:** .NET 8/9, EF Core 8, ASP.NET Core minimal APIs, Azure/AWS primitives.
> **Length:** ~50,000+ words across 7 progressive stages.
> **Audience:** Developers at every level — read top to bottom, or jump to your current stage.
> **API style (this edition):** All code examples in this edition use **Controller-based APIs** (`[ApiController]` classes with attribute routing and constructor injection) instead of Minimal APIs. The routes, payloads, and behavior are identical — every `curl` example in the guide works exactly as written. Wherever an example says "Replace `Program.cs`", the block also includes a `Controllers/*.cs` file for the endpoints, wired in with two lines: `builder.Services.AddControllers()` and `app.MapControllers()`.

---

## How to Use This Guide

This guide is structured as a **7-stage learning journey**. Each stage assumes mastery of the previous one. Don't skip ahead — the early stages lay conceptual foundations that the later stages build on.

| Stage | Audience | What You'll Build | Word Count |
|---|---|---|---|
| **Stage 0** | Absolute beginner | Mental model of SaaS & multi-tenancy | ~5,000 |
| **Stage 1** | Beginner | Your first multi-tenant app (in-memory) | ~6,000 |
| **Stage 2** | Junior | A real multi-tenant app with EF Core + auth | ~8,000 |
| **Stage 3** | Mid-level | Production SaaS with billing, caching, jobs | ~9,000 |
| **Stage 4** | Senior | Enterprise patterns: sharding, SSO, encryption | ~8,000 |
| **Stage 5** | Architect | Multi-region, DR, capacity planning | ~6,000 |
| **Stage 6** | Mastery | Event sourcing, AI, embedded, scale anti-patterns | ~6,000 |
| **Appendix** | All | Glossary, 300+ Q&A, reference architectures | ~5,000 |

### Reading Path by Experience

- **You've never built a web app:** Start at Stage 0. Read every word. Type every code example. Build every project. Plan 3–6 months.
- **You've built single-tenant .NET apps:** Skim Stage 0, start at Stage 1. Plan 2–4 months.
- **You've shipped a multi-tenant app:** Start at Stage 3. Plan 1–2 months.
- **You're a senior .NET engineer:** Start at Stage 4. Plan 2–4 weeks.
- **You're an architect:** Skim to Stage 5 and 6. Plan 1 week.

### What You Need

- A computer with .NET 9 SDK installed (`dotnet --version` should print 9.x)
- Visual Studio 2022, Rider, or VS Code with the C# Dev Kit
- A SQL Server instance (LocalDB is fine for learning; Azure SQL free tier for production-like work)
- A Stripe account (free; you'll use test mode)
- An Azure account (free tier is sufficient)
- A GitHub account
- 30–60 minutes per day, 5 days per week

### How the Code Examples Work

Every code example in this guide is designed to be **typed by hand**, not copy-pasted. Typing builds muscle memory. Each example is self-contained — you can paste it into a fresh .NET project and it will compile and run. Code that builds on previous examples is marked with `// ... (previous code unchanged)`.

When you see this:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
// ... (add services here)
builder.Services.AddControllers();  // Register controller services
var app = builder.Build();
app.MapControllers();  // Route incoming requests to controllers
app.Run();
```

The comment tells you what to add at the marked spot.

---

# Stage 0: Absolute Beginner

> **Goal:** Build a mental model of SaaS and multi-tenancy. By the end of this stage, you can explain to a non-technical friend what SaaS is, what a tenant is, and why the architecture matters.

## 0.1 What is SaaS? (In Plain English)

Imagine you run a small bakery. You need accounting software. You have two options:

**Option A: Buy a boxed accounting program.**
You install it on your bakery's computer. The data lives on that computer's hard drive. If the computer crashes, you lose your books (unless you backed up — did you back up?). If you want to upgrade to the new version, you buy a CD (or download an installer), run it, and pray your data migrates correctly. If your accountant needs to access the books from home, they can't — the data is on the bakery's computer.

This is **traditional on-premise software**. It's how software worked from the 1980s through the early 2000s.

**Option B: Subscribe to QuickBooks Online.**
You pay $30/month. You open a browser, log in, and your books are there. The data lives on Intuit's servers, not yours. You can access it from any device. Upgrades happen automatically — you wake up one morning and there's a new feature. Your accountant can log in from their office. If your computer crashes, your books are fine — they're not on your computer.

This is **Software as a Service (SaaS)**. You don't buy the software; you subscribe to it. You don't install it; you access it through a browser. You don't store the data; the vendor does.

The shift from Option A to Option B is the most important change in software distribution since the invention of the personal computer. As of 2024, SaaS accounts for the majority of enterprise software revenue. Companies like Salesforce, Slack, Zoom, Notion, Figma, Canva, Shopify, HubSpot, Atlassian, and Dropbox are all SaaS. They're worth a combined trillions of dollars.

### The Three Defining Properties of SaaS

A software product is SaaS if it has all three of these properties:

1. **Hosted by the vendor.** The vendor runs the servers. The customer never touches infrastructure.
2. **Multi-tenant.** One instance of the software serves many customers. (We'll define "tenant" in the next section.)
3. **Subscription-priced.** The customer pays a recurring fee (monthly or annual), not a one-time license.

If a product is missing any of these, it's not SaaS. For example:
- A self-hosted WordPress site is hosted by you, not the vendor. Not SaaS.
- A single-customer enterprise app is hosted by the vendor but serves one customer. Not SaaS (it's "managed hosting").
- A mobile game you buy once and play forever is subscription-free. Not SaaS.

### Why SaaS Won

SaaS dominates because it's better for **both sides** of the market:

**For customers:**
- No upfront cost. You pay $30/month instead of $3,000 upfront.
- No IT team needed. The vendor handles servers, backups, upgrades.
- Always up-to-date. You get new features as soon as they ship.
- Accessible anywhere. Browser + internet = your software.
- Lower risk. Cancel anytime. No sunken-cost fallacy.

**For vendors:**
- Recurring revenue. Investors love it. Valuations are 5–10x higher than license-based businesses.
- Faster shipping. One codebase, one deployment. No "we still have customers on version 3.2."
- Data network effects. All customers' data is in one place; you can build benchmarks, ML models, insights.
- Lock-in. Once a customer's data is in your system, switching costs are high.

### The Catch

SaaS is harder to build than on-premise software. You take on responsibilities that the customer used to handle:

- **24/7 availability.** If your app is down, every customer is down.
- **Security.** A breach exposes every customer, not just one.
- **Upgrades.** You can't skip an upgrade; you must keep all customers on a working version.
- **Backups.** Lose a customer's data, and you'll be sued.
- **Scalability.** Your software must handle 10 customers, 10,000 customers, and 100,000 customers — ideally with the same code.

The architectural pattern that makes SaaS economically viable is **multi-tenancy**. The rest of this guide is about how to build it.

---

## 0.2 What is a Tenant? (With Real Examples)

A **tenant** is a logical boundary that groups together all the data, users, and configuration belonging to one customer of a SaaS application.

Let's make this concrete with examples you already know:

### Example 1: Slack

When you sign up for Slack, you create a "workspace." Your workspace has its own channels, its own members, its own message history. Other companies' workspaces are completely invisible to you. You can't see what's being said in Apple's Slack workspace. Apple can't see what's being said in yours.

In Slack's architecture, **each workspace is a tenant**. The workspace is the boundary that says "all this data belongs to one organization."

### Example 2: GitHub

When you sign up for GitHub, you create an "organization" (or use your personal account). Your organization has its own repositories, its own members, its own issues. You can't see Microsoft's private repositories (unless they invite you). Microsoft can't see yours.

In GitHub's architecture, **each organization is a tenant**.

### Example 3: Shopify

When you sign up for Shopify, you create a "store." Your store has its own products, its own orders, its own customers. Other stores are invisible to you. A customer who buys from your store doesn't see that you're using Shopify — they see your brand.

In Shopify's architecture, **each store is a tenant**.

### Example 4: Gmail

Gmail is a SaaS, but it's an interesting case. Each Gmail account is a tenant. Alice's inbox is invisible to Bob. Alice and Bob both use the same Gmail application, but their data is isolated.

In Gmail's architecture, **each user account is a tenant**. This is an example of B2C SaaS where the tenant is an individual, not an organization.

### The Tenant Is the Customer

The defining property of a tenant is: **if a customer stops paying, you should be able to identify and remove all their data without affecting any other customer.** This is the operational definition. If you can't do this, you don't have proper tenant isolation.

### Tenant vs User vs Subscription

These three terms are often confused. Keep them separate in your mind:

- **Tenant:** The organizational boundary. "Acme Corp" is a tenant.
- **User:** A person who belongs to a tenant. "Alice, an employee of Acme" is a user. A tenant has many users.
- **Subscription:** The billing relationship. "Acme pays $99/month for the Pro plan" is a subscription. A tenant has one subscription (usually).

A tenant can have many users (Alice, Bob, Charlie all work at Acme). A tenant has one subscription (Acme pays for the Pro plan, which covers all 25 users). When Acme cancels, you suspend the tenant — Alice, Bob, and Charlie all lose access at once.

### Tenant ID

Every tenant has a unique identifier. In .NET SaaS, this is almost always a `Guid` (UUID). For example: `7f3c1d2e-9b8a-4f5c-b6d7-8e9f0a1b2c3d`.

The tenant ID is the **primary key** of multi-tenancy. Every piece of tenant-scoped data has this ID attached. When the application processes a request, it knows "this request belongs to tenant `7f3c1d2e-...`" and filters all data accordingly.

We'll use `Guid` for tenant IDs throughout this guide because:
- They're globally unique (no collisions across tenants).
- They're opaque (don't leak information like "tenant #5").
- They're immutable (unlike company names, which can change).
- They're indexable (databases handle Guids efficiently).

---

## 0.3 Single-Tenant vs Multi-Tenant: The Apartment Building Analogy

This is the most important conceptual distinction in SaaS. Let me explain it with an analogy you'll never forget.

### Single-Tenant: The Single-Family House

Imagine you build a single-family house. One family lives there. They have their own kitchen, their own bathroom, their own yard. If they want to paint the walls purple, they paint the walls purple. If they want to add a garage, they add a garage. If they want to host a loud party at 2 AM, they host a loud party (the neighbors might complain, but the house is theirs).

But: they pay for everything themselves. The mortgage, the property tax, the maintenance, the lawn care. When the water heater breaks, they call a plumber and pay. When the roof leaks, they fix it.

If you want to house **10 families** this way, you build 10 single-family houses. Each house is independent. Each family pays for their own house. The cost scales linearly with the number of families.

**This is single-tenant software.** One customer gets one installation. The installation has its own database, its own app server, its own configuration. If the customer wants a custom feature, you build it for them. If their database crashes, only they are affected. But you pay for one full deployment per customer.

### Multi-Tenant: The Apartment Building

Now imagine you build a 50-unit apartment building. Fifty families live there. They share the same building, the same elevator, the same parking garage. Each family has their own apartment with their own kitchen, their own bathroom — but the structure is shared.

If one family wants to paint their walls purple, they can. But they can't add a third floor to their unit — that would affect the building. If one family hosts a loud party, the neighbors hear it. If the building's water main breaks, all 50 families are affected.

But: the cost is shared. The mortgage, property tax, and maintenance are split across 50 families. The marginal cost of adding the 51st family is small — you build one more unit, not one more building.

**This is multi-tenant software.** All customers share one installation. The installation has one database (with rows tagged by tenant), one app server, one configuration. Each customer's data is isolated, but the infrastructure is shared. If the database crashes, all customers are affected. But the cost per customer is dramatically lower.

### The Trade-Off in One Sentence

Single-tenant gives you **isolation at the cost of efficiency**. Multi-tenant gives you **efficiency at the cost of isolation**.

### Visual Comparison

```
Single-Tenant (Single-Family Houses):

  Family A      Family B      Family C
  ┌─────────┐   ┌─────────┐   ┌─────────┐
  │  House  │   │  House  │   │  House  │
  │  + DB   │   │  + DB   │   │  + DB   │
  │  + App  │   │  + App  │   │  + App  │
  └─────────┘   └─────────┘   └─────────┘
  (isolated)    (isolated)    (isolated)

Multi-Tenant (Apartment Building):

         Families A, B, C, D, E, F, ...
                    │
                    ▼
         ┌──────────────────────┐
         │   Shared Building    │
         │  ┌────┬────┬────┐    │
         │  │ A  │ B  │ C  │    │
         │  ├────┼────┼────┤    │
         │  │ D  │ E  │ F  │    │
         │  └────┴────┴────┘    │
         │  (shared app + DB)   │
         └──────────────────────┘
              (shared)
```

### The Hybrid (Condominium Building)

In reality, most SaaS companies use a **hybrid model**: a big apartment building for most customers, plus a few single-family houses for VIP customers who pay extra for isolation.

For example, Salesforce's standard plans are multi-tenant. But Salesforce also sells "Hyperforce" and "Platform" editions where your data lives in a dedicated database. Same software, different deployment.

We'll cover the hybrid model in detail in Stage 4.

---

## 0.4 Why Multi-Tenancy Matters (The Business Case)

If you're a developer, you might be thinking: "This is an architecture problem. Why should I care about the business case?"

Here's why: **multi-tenancy is the single architectural decision that determines whether your SaaS makes money or loses money.** Get it right, and your gross margins are 80%+. Get it wrong, and you're losing money on every customer.

### The Math

Imagine you're building a SaaS that costs you $500/month in cloud infrastructure per customer (single-tenant). You charge $1,000/month. Your gross margin is 50%.

Now imagine you go multi-tenant. The same $500/month of infrastructure now serves 50 customers (because they share). Your infrastructure cost per customer is $10/month. You still charge $1,000/month. Your gross margin is 99%.

That's the multi-tenancy multiplier. The same code, the same product, the same pricing — but 99% gross margin instead of 50%.

This is why investors value SaaS companies at 10x revenue multiples. The marginal cost of an additional customer is near zero.

### When Multi-Tenancy Hurts

Multi-tenancy isn't free. It costs you in:

- **Engineering complexity.** Every feature must be tenant-aware. Expect 20–30% more code.
- **Operational risk.** A bug affects all customers, not one.
- **Security risk.** A vulnerability can expose all customers' data.
- **Per-customer customization.** Hard to do when everyone shares the same database.

If your customers are willing to pay $50,000/month each (enterprise), you might be better off single-tenant — the operational simplicity outweighs the cost savings. If your customers pay $50/month each, you must be multi-tenant; there's no other way to make the math work.

### The Real-World Industry Split

- **B2C SaaS** (Gmail, Spotify, Netflix): Always multi-tenant. Millions of users, low revenue per user.
- **SMB B2B SaaS** (Slack, Notion, Asana): Multi-tenant for the standard tier; single-tenant for enterprise.
- **Enterprise B2B SaaS** (Salesforce, Workday): Hybrid. Standard plans are multi-tenant; "dedicated" plans are single-tenant.
- **Government / Healthcare SaaS:** Often single-tenant or hybrid, due to regulatory requirements.

---

## 0.5 The SaaS Landscape: Companies You Know

To build intuition, let's classify SaaS companies you've heard of by their tenancy model.

| Company | Tenancy Model | Tenant = | Pricing |
|---|---|---|---|
| **Gmail** | Multi-tenant (shared) | User account | Free / $6/mo (Google Workspace) |
| **Slack** | Multi-tenant (shared) | Workspace | Free / $7-12/mo per user |
| **Notion** | Multi-tenant (shared) | Workspace | Free / $8-15/mo per user |
| **GitHub** | Multi-tenant (shared) | Organization | Free / $4-21/mo per user |
| **Shopify** | Multi-tenant (shared) + dedicated for Enterprise | Store | $29-2000/mo |
| **Salesforce** | Hybrid (shared + dedicated) | Org | $25-500/mo per user |
| **Atlassian (Jira)** | Multi-tenant (Cloud) + single-tenant (Data Center) | Site | $7-15/mo per user |
| **Zoom** | Multi-tenant (shared) | Account | Free / $15/mo per user |
| **Dropbox** | Multi-tenant (shared) | User account | Free / $10-20/mo |
| **Heroku** | Hybrid (shared platform, single-tenant apps) | Account | Free / $5-500/mo |
| **Vercel** | Hybrid | Team | Free / $20/mo per user |
| **Datadog** | Multi-tenant (shared) | Organization | $15-50/mo per host |

Notice the pattern: nearly every SaaS you've heard of is **multi-tenant**. The single-tenant approach is reserved for premium tiers and regulated industries.

---

## 0.6 Glossary of SaaS Terms

Before we go further, let's define the vocabulary you'll need. Refer back to this glossary whenever a term is unfamiliar.

| Term | Definition |
|---|---|
| **SaaS** | Software as a Service. Subscription-based software hosted by the vendor. |
| **Tenant** | An organizational boundary grouping one customer's data, users, and configuration. |
| **TenantId** | A globally unique identifier for a tenant. Usually a Guid. |
| **Multi-tenancy** | An architecture where one application instance serves many tenants. |
| **Single-tenancy (Silo)** | An architecture where each tenant gets a dedicated application instance. |
| **Hybrid tenancy** | A mix of multi-tenant (for most customers) and single-tenant (for premium). |
| **Plan / Tier** | A pricing level (Free, Starter, Pro, Enterprise). Determines features and limits. |
| **Subscription** | A customer's recurring billing relationship. |
| **Onboarding** | The process of a new tenant signing up and starting to use the app. |
| **Provisioning** | Creating resources (database, storage, users) for a new tenant. |
| **Deprovisioning** | Removing resources when a tenant cancels. |
| **Tenant isolation** | The guarantee that one tenant cannot see another tenant's data. |
| **Noisy neighbor** | A tenant whose heavy usage degrades service for others. |
| **Tenant context** | An ambient object holding the current tenant's information during a request. |
| **Tenant resolution** | The process of identifying which tenant an HTTP request belongs to. |
| **Discriminator column** | A `TenantId` column on a database table that identifies the owning tenant. |
| **Global query filter** | An EF Core feature that automatically applies a `WHERE` clause to every query. |
| **JWT (JSON Web Token)** | A signed token containing claims about a user, including their tenant. |
| **OIDC (OpenID Connect)** | An authentication protocol built on OAuth 2.0. |
| **SSO (Single Sign-On)** | Allowing users to log in with their company's existing identity provider. |
| **SAML** | An older SSO protocol, still common in enterprise. |
| **IdP (Identity Provider)** | A service that authenticates users (Entra ID, Okta, Auth0). |
| **Rate limiting** | Restricting the number of API calls a tenant can make per time period. |
| **Feature flag** | A toggle that enables or disables functionality at runtime. |
| **Outbox pattern** | A pattern for reliably publishing events in sync with database changes. |
| **CQRS** | Command Query Responsibility Segregation. Separating reads from writes. |
| **Sharding** | Splitting a database across multiple servers by tenant ID. |
| **Read replica** | A read-only copy of a database, used to scale read traffic. |
| **SOC 2** | A security compliance certification required by many enterprises. |
| **HIPAA** | US healthcare data protection law. |
| **GDPR** | EU data protection law. Includes "right to be forgotten." |
| **Data residency** | The requirement that data be stored in a specific geographic region. |
| **Churn** | The rate at which customers cancel their subscriptions. |
| **MRR / ARR** | Monthly/Annual Recurring Revenue. |
| **ARPU** | Average Revenue Per User. |
| **CAC** | Customer Acquisition Cost. |
| **LTV** | Customer Lifetime Value. |

---

## 0.7 Setting Up Your Development Environment

Before we write code, let's set up your machine. This section takes 15 minutes.

### Step 1: Install .NET 9 SDK

Download from <https://dotnet.microsoft.com/download>. Choose the SDK (not just the runtime) for your OS.

Verify the installation:

```bash
dotnet --version
# Should print 9.x.x
```

### Step 2: Install an IDE

Pick one:
- **Visual Studio 2022 (Windows):** Free Community edition. Best all-around .NET IDE.
- **JetBrains Rider (cross-platform):** Paid, but many consider it the best .NET IDE.
- **VS Code (cross-platform):** Free. Install the "C# Dev Kit" extension.

For this guide, any of the three works. I'll use VS Code in examples because it's universal.

### Step 3: Install SQL Server

Pick one:
- **SQL Server Express (Windows):** Free. Includes LocalDB for development.
- **Azure SQL Database (free tier):** Cloud-based. 250 GB free for 12 months.
- **PostgreSQL (cross-platform):** Free. Works great with EF Core. Many SaaS companies use it instead of SQL Server.

For learning, LocalDB is fine. For production-like work, use Azure SQL or Postgres.

### Step 4: Install Essential Tools

```bash
# EF Core CLI tools (for migrations)
dotnet tool install --global dotnet-ef

# HTTP file runner (optional but useful)
dotnet tool install --global dotnet-httprepl

# Verify
dotnet ef --version
```

### Step 5: Create Accounts

- **Stripe account:** <https://dashboard.stripe.com/register> (free; use test mode)
- **Azure account:** <https://azure.microsoft.com/free> (free tier; $200 credit)
- **GitHub account:** <https://github.com/signup> (free)

You don't need to use these accounts immediately. We'll set them up when needed in later stages.

### Step 6: Create Your Workspace

```bash
mkdir ~/saas-mastery
cd ~/saas-mastery
mkdir stage-1 stage-2 stage-3 stage-4 stage-5 stage-6
code .  # Open in VS Code
```

You now have a folder for each stage. We'll build separate projects in each.

---

## 0.8 Your First Single-Tenant .NET App (10 Minutes)

Before we build a multi-tenant app, let's build a single-tenant one. This gives you a baseline. If you've built .NET web apps before, you can skip this section.

### Step 1: Create the Project

```bash
cd ~/saas-mastery
mkdir stage-0-hello
cd stage-0-hello
dotnet new web -n HelloSaaS
cd HelloSaaS
code .
```

This creates a minimal ASP.NET Core project. Open `Program.cs` and you'll see:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();  // Register controller services

var app = builder.Build();

app.MapControllers();  // Route incoming requests to controllers

app.Run();

// Controllers/HelloController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
public class HelloController : ControllerBase
{
    // GET /
    [HttpGet("/")]
    public string Hello() => "Hello, World!";
}
```

> **Controller note:** The plain `dotnet new web` template actually generates a Minimal API — it puts `app.MapGet("/", () => "Hello, World!");` directly in `Program.cs`. In this controller-based edition, the endpoint moves into `Controllers/HelloController.cs`, and `Program.cs` gains two wiring lines: `builder.Services.AddControllers()` registers the MVC controller services, and `app.MapControllers()` maps incoming requests to controller actions. (If you prefer, `dotnet new webapi --use-controllers` scaffolds this wiring for you automatically.)

### Step 2: Run the App

```bash
dotnet run
```

You'll see output like:

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5000
```

Open `http://localhost:5000` in your browser. You'll see "Hello, World!".

### Step 3: Add an In-Memory To-Do List

Replace `Program.cs` with:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();  // Register controller services

var app = builder.Build();

app.MapControllers();  // Route incoming requests to controllers

app.Run();

record TodoItem(int Id, string Text, bool Done);
record CreateTodoRequest(string Text);

// Controllers/TodosController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("todos")]  // URLs stay exactly /todos and /todos/{id}
public class TodosController : ControllerBase
{
    // In-memory storage (will lose data on restart)
    private static readonly List<TodoItem> todos = new()
    {
        new(1, "Learn .NET", true),
        new(2, "Build SaaS", false)
    };

    // List all todos
    [HttpGet]
    public IActionResult GetAll() => Ok(todos);

    // Get one todo
    [HttpGet("{id}")]
    public IActionResult GetById(int id) =>
        todos.FirstOrDefault(t => t.Id == id) is { } todo
            ? Ok(todo)
            : NotFound();

    // Create a todo
    [HttpPost]
    public IActionResult Create(CreateTodoRequest req)
    {
        var todo = new TodoItem(todos.Count + 1, req.Text, false);
        todos.Add(todo);
        return Created($"/todos/{todo.Id}", todo);
    }
}
```

Run it and test:

```bash
curl http://localhost:5000/todos
# [{"id":1,"text":"Learn .NET","done":true},{"id":2,"text":"Build SaaS","done":false}]

curl -X POST http://localhost:5000/todos \
  -H "Content-Type: application/json" \
  -d '{"text":"Ship it"}'
# {"id":3,"text":"Ship it","done":false}
```

### Step 4: Notice the Problem

This app has **one to-do list**. Everyone who hits the API sees the same list. If Alice adds "Buy milk," Bob sees "Buy milk" too. There's no concept of "Alice's todos" vs "Bob's todos."

This is a **single-tenant app**. The whole world is one tenant.

In Stage 1, we'll convert this to multi-tenant. The conversion will teach you the fundamental pattern that all multi-tenant apps use.

---

## 0.9 Stage 0 Summary

You now understand:

- What SaaS is (subscription-based, vendor-hosted software).
- What a tenant is (an organizational boundary).
- Single-tenant vs multi-tenant (single-family house vs apartment building).
- Why multi-tenancy matters (it's the architecture that makes SaaS profitable).
- The SaaS landscape (which companies use which models).
- The vocabulary of SaaS (tenant, plan, subscription, onboarding, etc.).
- How to set up your dev environment.
- How to build a single-tenant .NET app.

You're ready for Stage 1, where we'll build your first multi-tenant app.

---

# Stage 1: Foundations — Your First Multi-Tenant App

> **Goal:** Build a working multi-tenant to-do app from scratch. Understand the fundamental pattern (TenantId on every piece of data) at a visceral level. By the end of this stage, you can build a basic multi-tenant app and explain why every query filters by TenantId.

## 1.1 The Mental Model: Tenant as a Filter

Here's the most important concept in multi-tenancy:

> **A multi-tenant app is a single-tenant app where every piece of data is tagged with a `TenantId`, and every query filters by that `TenantId`.**

That's it. That's the whole pattern. Everything else — middleware, global query filters, JWT claims, sharding — is implementation detail. The core idea is the TenantId tag and the TenantId filter.

Let me say it again, because it's that important:

> **A multi-tenant app = a single-tenant app + TenantId on every row + filter by TenantId on every query.**

When you internalize this, every other concept falls into place.

### Visualizing the Pattern

Imagine our to-do app from Stage 0, but now with `TenantId`:

| Id | TenantId | Text | Done |
|---|---|---|---|
| 1 | acme | Learn .NET | true |
| 2 | acme | Build SaaS | false |
| 3 | globex | Buy milk | false |
| 4 | globex | Pay rent | true |

When Acme's request comes in, the app filters: `WHERE TenantId = 'acme'`. Acme sees items 1 and 2.

When Globex's request comes in, the app filters: `WHERE TenantId = 'globex'`. Globex sees items 3 and 4.

Same table. Same app. Different data per tenant. That's multi-tenancy.

### The Two Things You Must Always Do

1. **Tag every row with TenantId when inserting.**
2. **Filter every query by TenantId when reading.**

If you forget either one, you have a bug. If you forget the first, you have orphan rows that no tenant can see. If you forget the second, you have a data leak where one tenant sees another tenant's data.

The rest of this stage is about how to do these two things reliably.

---

## 1.2 Hardcoded Tenant: The Simplest Multi-Tenant App

Let's convert our Stage 0 to-do app to multi-tenant. We'll start with the simplest possible version: a hardcoded tenant.

### Step 1: Create the Project

```bash
cd ~/saas-mastery/stage-1
mkdir stage-1-multitenant
cd stage-1-multitenant
dotnet new web -n MultiTenantTodo
cd MultiTenantTodo
```

### Step 2: Add TenantId to the Model

Edit `Program.cs`:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();

record TodoItem(int Id, string TenantId, string Text, bool Done);

// Controllers/TodosController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("todos")]
public class TodosController : ControllerBase
{
    // In-memory storage, now with TenantId
    private static readonly List<TodoItem> todos = new()
    {
        new(1, "acme", "Learn .NET", true),
        new(2, "acme", "Build SaaS", false),
        new(3, "globex", "Buy milk", false),
    };

    // Hardcoded tenant for now
    private const string CurrentTenant = "acme";

    // List all todos FOR THE CURRENT TENANT
    [HttpGet]
    public IActionResult GetAll() =>
        Ok(todos.Where(t => t.TenantId == CurrentTenant).ToList());
}
```

### Step 3: Run and Test

```bash
dotnet run
```

```bash
curl http://localhost:5000/todos
# [{"id":1,"tenantId":"acme","text":"Learn .NET","done":true},{"id":2,"tenantId":"acme","text":"Build SaaS","done":false}]
```

Notice that item 3 (Globex's "Buy milk") is invisible. The filter `t.TenantId == CurrentTenant` excluded it.

### Step 4: Change the Hardcoded Tenant

Edit the file:

```csharp
private const string CurrentTenant = "globex";  // Changed (in TodosController)
```

Restart and test:

```bash
curl http://localhost:5000/todos
# [{"id":3,"tenantId":"globex","text":"Buy milk","done":false}]
```

Now you see only Globex's data. Same code, same data, different tenant — different result.

### What You Just Learned

This is multi-tenancy in its purest form:
1. Every row has a `TenantId`.
2. Every query filters by `TenantId`.
3. The "current tenant" is determined somehow (here, by a constant; in real apps, by the request).

The hardcoded approach is obviously not production-ready. Let's make it dynamic.

---

## 1.3 Tenant from URL Path Parameter

Let's make the tenant dynamic by putting it in the URL: `/acme/todos`, `/globex/todos`.

### Step 1: Update the Endpoints

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();

record TodoItem(int Id, string TenantId, string Text, bool Done);
record CreateTodoRequest(string Text);

// Controllers/TenantTodosController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("{tenant}/todos")]  // URLs stay exactly /{tenant}/todos and /{tenant}/todos/{id}
public class TenantTodosController : ControllerBase
{
    private static readonly List<TodoItem> todos = new()
    {
        new(1, "acme", "Learn .NET", true),
        new(2, "acme", "Build SaaS", false),
        new(3, "globex", "Buy milk", false),
    };

    // Tenant is now a URL parameter — it binds from the route template
    [HttpGet]
    public IActionResult List(string tenant) =>
        Ok(todos.Where(t => t.TenantId == tenant).ToList());

    // Create a todo for a specific tenant
    [HttpPost]
    public IActionResult Create(string tenant, CreateTodoRequest req)
    {
        var todo = new TodoItem(todos.Count + 1, tenant, req.Text, false);
        todos.Add(todo);
        return Created($"/{tenant}/todos/{todo.Id}", todo);
    }

    // Get one todo (must belong to the specified tenant)
    [HttpGet("{id}")]
    public IActionResult GetById(string tenant, int id) =>
        todos.FirstOrDefault(t => t.TenantId == tenant && t.Id == id) is { } todo
            ? Ok(todo)
            : NotFound();
}
```

### Step 2: Test

```bash
# Acme's todos
curl http://localhost:5000/acme/todos
# [{"id":1,"tenantId":"acme","text":"Learn .NET","done":true},...]

# Globex's todos
curl http://localhost:5000/globex/todos
# [{"id":3,"tenantId":"globex","text":"Buy milk","done":false}]

# Add a todo for Acme
curl -X POST http://localhost:5000/acme/todos \
  -H "Content-Type: application/json" \
  -d '{"text":"Ship it"}'

# Add a todo for Globex
curl -X POST http://localhost:5000/globex/todos \
  -H "Content-Type: application/json" \
  -d '{"text":"Pay rent"}'

# Try to read Acme's todo as Globex — should 404
curl http://localhost:5000/globex/todos/1
# 404 Not Found (correct! item 1 belongs to acme, not globex)
```

### Pros and Cons of URL Path Tenancy

**Pros:**
- Easy to implement.
- Easy to test (`curl` works without extra setup).
- Self-documenting URLs (`/acme/todos` clearly shows whose data it is).

**Cons:**
- Ugly URLs (`/acme/todos/1` vs `/todos/1`).
- Doesn't work well for browser-based apps (users don't want to type the tenant in the URL).
- Easy to spoof (a malicious client could try `/other-tenant/todos`).

### The Spoofing Problem

Wait — what's stopping a Globex user from hitting `/acme/todos`? In our current code, nothing! The tenant is just a URL parameter; anyone can put any tenant there.

This is fine for a demo, but in a real app, you must verify that the **authenticated user** is allowed to access the **requested tenant**. We'll solve this in Stage 2 when we add authentication.

For now, just be aware: URL-path tenancy alone is not secure. It must be combined with authentication.

---

## 1.4 Tenant from Subdomain

Most production SaaS apps use **subdomains** to identify the tenant: `acme.yourapp.com`, `globex.yourapp.com`. This is cleaner than URL paths and feels more professional.

### Step 1: Understand How Subdomains Work

When a browser makes a request to `acme.yourapp.com`, the HTTP `Host` header is set to `acme.yourapp.com`. The server can read this header and extract the subdomain.

### Step 2: Update the Code

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();

record TodoItem(int Id, string TenantId, string Text, bool Done);
record CreateTodoRequest(string Text);

// Controllers/TodosController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("todos")]
public class TodosController : ControllerBase
{
    private static readonly List<TodoItem> todos = new()
    {
        new(1, "acme", "Learn .NET", true),
        new(2, "acme", "Build SaaS", false),
        new(3, "globex", "Buy milk", false),
    };

    // Extract tenant from subdomain
    [HttpGet]
    public IActionResult GetAll()
    {
        var tenant = ExtractTenantFromHost(Request.Host.Host);
        if (tenant is null) return BadRequest("Could not determine tenant");

        return Ok(todos.Where(t => t.TenantId == tenant).ToList());
    }

    // Create a todo for the current subdomain's tenant
    [HttpPost]
    public IActionResult Create(CreateTodoRequest req)
    {
        var tenant = ExtractTenantFromHost(Request.Host.Host);
        if (tenant is null) return BadRequest("Could not determine tenant");

        var todo = new TodoItem(todos.Count + 1, tenant, req.Text, false);
        todos.Add(todo);
        return Created($"/todos/{todo.Id}", todo);
    }

    private static string? ExtractTenantFromHost(string host)
    {
        // In production, "yourapp.com" would be your actual domain
        const string baseDomain = "yourapp.com";

        if (host == baseDomain) return null;  // No subdomain
        if (host.EndsWith("." + baseDomain, StringComparison.OrdinalIgnoreCase))
        {
            var subdomain = host[..^("." + baseDomain).Length];
            return subdomain.ToLowerInvariant();
        }
        return null;
    }
}
```

### Step 3: Test Locally with Host Headers

You can't actually use subdomains on `localhost` directly, but you can simulate them with curl's `--resolve` flag or by setting the `Host` header:

```bash
# Simulate request to acme.yourapp.com
curl -H "Host: acme.yourapp.com" http://localhost:5000/todos
# [{"id":1,"tenantId":"acme","text":"Learn .NET","done":true},...]

# Simulate request to globex.yourapp.com
curl -H "Host: globex.yourapp.com" http://localhost:5000/todos
# [{"id":3,"tenantId":"globex","text":"Buy milk","done":false}]

# No subdomain — should error
curl http://localhost:5000/todos
# Could not determine tenant
```

### Step 4: Set Up Real Subdomains (Optional, for Production)

For production, you need:

1. **Wildcard DNS record:** `*.yourapp.com → your server's IP`
2. **Wildcard SSL certificate:** `*.yourapp.com` (or use Let's Encrypt with DNS challenge)
3. **DNS provider that supports wildcards:** Cloudflare, Route 53, Azure DNS all do.

With wildcard DNS, `acme.yourapp.com` and `globex.yourapp.com` both point to your server. Your code extracts the subdomain and identifies the tenant.

### Pros and Cons of Subdomain Tenancy

**Pros:**
- Clean URLs (`acme.yourapp.com/todos`).
- Tenants feel "ownership" of their subdomain.
- Easy to provision (just add a DNS record).
- Works well with cookies (set cookie on subdomain, not shared with other tenants).

**Cons:**
- Requires wildcard DNS and SSL (more setup).
- Cookie scope can be tricky (cookie on `acme.yourapp.com` vs `yourapp.com`).
- Doesn't work well for tenants with custom domains (need additional logic).

---

## 1.5 Tenant from Custom HTTP Header

A third approach: pass the tenant in a custom HTTP header. This is common for API-only services.

```csharp
// Controllers/TodosController.cs — a third approach: read the tenant
// from a custom HTTP header, common for API-only services
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("todos")]
public class TodosController : ControllerBase
{
    private static readonly List<TodoItem> todos = new()
    {
        new(1, "acme", "Learn .NET", true),
        new(2, "acme", "Build SaaS", false),
        new(3, "globex", "Buy milk", false),
    };

    [HttpGet]
    public IActionResult GetAll()
    {
        if (!Request.Headers.TryGetValue("X-Tenant-Id", out var tenantHeader)
            || string.IsNullOrEmpty(tenantHeader))
        {
            return BadRequest("X-Tenant-Id header is required");
        }

        var tenant = tenantHeader.ToString();
        return Ok(todos.Where(t => t.TenantId == tenant).ToList());
    }
}
```

Test:

```bash
curl -H "X-Tenant-Id: acme" http://localhost:5000/todos
curl -H "X-Tenant-Id: globex" http://localhost:5000/todos
```

### Pros and Cons

**Pros:**
- No DNS setup needed.
- Works for any URL structure.
- Easy to test in development.

**Cons:**
- Not user-friendly (browsers can't easily set headers).
- Easy to spoof (must be combined with authentication).
- Less "discoverable" than subdomains.

### When to Use Header Tenancy

Headers are appropriate for:
- **Service-to-service calls** (your backend calling another backend).
- **API-only SaaS** where the "tenant" is really an API key holder.
- **Internal tools** where users understand HTTP headers.

For user-facing SaaS, prefer subdomains or JWT claims.

---

## 1.6 Comparing the Four Approaches

| Approach | URL Example | Best For | Setup Difficulty |
|---|---|---|---|
| **Hardcoded** | N/A | Learning, demos | Trivial |
| **URL Path** | `/acme/todos` | Internal tools, testing | Easy |
| **Subdomain** | `acme.yourapp.com/todos` | User-facing SaaS | Medium (DNS + SSL) |
| **Custom Header** | `X-Tenant-Id: acme` | API-only SaaS, service-to-service | Easy |

In production, you'll typically combine approaches:
- **Subdomain** for the marketing site and login flow (`acme.yourapp.com`).
- **JWT claim** for authenticated API calls (the JWT contains `tenant_id: acme`).
- **Header** for service-to-service calls (your API calling a worker service).

The JWT claim is the most authoritative source of truth — once the user is authenticated, the JWT's `tenant_id` cannot be spoofed. We'll cover JWT in Stage 2.

---

## 1.7 The Pitfall: Forgetting to Filter

Let me show you the #1 mistake beginners make. Consider this code:

```csharp
// Inside TenantTodosController — consider this action:
[HttpGet("{tenant}/todos/{id}")]
public IActionResult GetById(string tenant, int id)
{
    // BUG: Forgot to filter by tenant!
    var todo = todos.FirstOrDefault(t => t.Id == id);
    return todo is { } ? Ok(todo) : NotFound();
}
```

Can you spot the bug? The endpoint accepts a `tenant` parameter but doesn't use it in the filter. A Globex user could call `/globex/todos/1` and see Acme's to-do item #1.

This is a **cross-tenant data leak**. It's the most dangerous bug in multi-tenant SaaS. A single leak can destroy customer trust and trigger lawsuits.

### How to Prevent It

In Stage 1, you have to remember to filter on every query. That's error-prone. In Stage 2, we'll use **EF Core global query filters** that apply the tenant filter automatically — you can't forget, because the filter is built into the entity.

But for now, while we're learning, the lesson is: **always filter by tenant, on every query, no exceptions.**

### A Simple Rule of Thumb

Before merging any multi-tenant code, ask yourself: "If I changed the tenant ID, would this query return different data?" If the answer is no, you have a bug.

---

## 1.8 Hands-On Project: Multi-Tenant To-Do App

Let's put together everything you've learned. Build a complete multi-tenant to-do app with:

- Subdomain-based tenant identification
- CRUD operations on to-dos
- Hard-coded list of valid tenants (we'll add a database in Stage 2)

### Step 1: Create the Project

```bash
cd ~/saas-mastery/stage-1
dotnet new web -n TodoApp
cd TodoApp
```

### Step 2: Write the Code

Replace `Program.cs`:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();  // Register controller services

var app = builder.Build();

var validTenants = new HashSet<string> { "acme", "globex", "initech" };

// Middleware: extract tenant from subdomain
app.Use(async (ctx, next) =>
{
    var host = ctx.Request.Host.Host;
    var tenant = ExtractTenant(host);

    if (tenant is null || !validTenants.Contains(tenant))
    {
        ctx.Response.StatusCode = 404;
        await ctx.Response.WriteAsync($"Unknown tenant for host '{host}'");
        return;
    }

    // Store the tenant in HttpContext.Items for later use
    ctx.Items["Tenant"] = tenant;
    await next();
});

app.MapControllers();  // Route incoming requests to controllers

app.Run();

static string? ExtractTenant(string host)
{
    const string baseDomain = "yourapp.com";
    if (host == baseDomain) return null;
    if (host.EndsWith("." + baseDomain, StringComparison.OrdinalIgnoreCase))
        return host[..^("." + baseDomain).Length].ToLowerInvariant();
    return null;
}

record TodoItem(int Id, string TenantId, string Text, bool Done);
record CreateTodoRequest(string Text);
record UpdateTodoRequest(string Text, bool Done);

// Controllers/TodosController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("todos")]
public class TodosController : ControllerBase
{
    // Fake "database"
    private static readonly List<TodoItem> todos = new();
    private static int nextId = 1;

    // List todos
    [HttpGet]
    public IActionResult GetAll()
    {
        var tenant = (string)HttpContext.Items["Tenant"]!;
        return Ok(todos.Where(t => t.TenantId == tenant).ToList());
    }

    // Get one todo
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        var tenant = (string)HttpContext.Items["Tenant"]!;
        var todo = todos.FirstOrDefault(t => t.TenantId == tenant && t.Id == id);
        return todo is { } ? Ok(todo) : NotFound();
    }

    // Create todo
    [HttpPost]
    public IActionResult Create(CreateTodoRequest req)
    {
        var tenant = (string)HttpContext.Items["Tenant"]!;
        var todo = new TodoItem(nextId++, tenant, req.Text, false);
        todos.Add(todo);
        return Created($"/todos/{todo.Id}", todo);
    }

    // Update todo
    [HttpPut("{id}")]
    public IActionResult Update(int id, UpdateTodoRequest req)
    {
        var tenant = (string)HttpContext.Items["Tenant"]!;
        var todo = todos.FirstOrDefault(t => t.TenantId == tenant && t.Id == id);
        if (todo is null) return NotFound();

        var updated = todo with { Text = req.Text, Done = req.Done };
        todos.Remove(todo);
        todos.Add(updated);
        return Ok(updated);
    }

    // Delete todo
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var tenant = (string)HttpContext.Items["Tenant"]!;
        var todo = todos.FirstOrDefault(t => t.TenantId == tenant && t.Id == id);
        if (todo is null) return NotFound();

        todos.Remove(todo);
        return NoContent();
    }
}
```

### Step 3: Test It

Start the app:

```bash
dotnet run
```

In another terminal, run these commands:

```bash
# Get Acme's todos (empty at first)
curl -H "Host: acme.yourapp.com" http://localhost:5000/todos
# []

# Add a todo for Acme
curl -X POST -H "Host: acme.yourapp.com" \
  -H "Content-Type: application/json" \
  -d '{"text":"Learn .NET"}' \
  http://localhost:5000/todos
# {"id":1,"tenantId":"acme","text":"Learn .NET","done":false}

# Add another todo for Acme
curl -X POST -H "Host: acme.yourapp.com" \
  -H "Content-Type: application/json" \
  -d '{"text":"Build SaaS"}' \
  http://localhost:5000/todos

# Get Globex's todos (should be empty)
curl -H "Host: globex.yourapp.com" http://localhost:5000/todos
# []

# Try to access Acme's todo #1 as Globex (should 404)
curl -H "Host: globex.yourapp.com" http://localhost:5000/todos/1
# 404 Not Found

# Add a todo for Globex
curl -X POST -H "Host: globex.yourapp.com" \
  -H "Content-Type: application/json" \
  -d '{"text":"Buy milk"}' \
  http://localhost:5000/todos

# Try invalid tenant
curl -H "Host: evil.yourapp.com" http://localhost:5000/todos
# 404 Unknown tenant
```

### What You Built

Congratulations! You've built a working multi-tenant application. It:

1. **Identifies the tenant** from the request's subdomain.
2. **Validates** that the tenant exists.
3. **Stores the tenant** in `HttpContext.Items` for use by endpoints.
4. **Filters all queries** by tenant.
5. **Prevents cross-tenant access** (Globex can't see Acme's todos).

This is the foundation. Every multi-tenant app you'll ever build uses this pattern. The remaining stages just make it more robust, more scalable, and more secure.

---

## 1.9 Common Beginner Mistakes

Let me catalog the mistakes you're most likely to make at this stage. Read this section carefully — these mistakes bite every beginner.

### Mistake 1: Forgetting to Filter on One Query

```csharp
// BUG: Get by ID doesn't filter by tenant
[HttpGet("{id}")]
public IActionResult GetById(int id) =>
    Ok(todos.FirstOrDefault(t => t.Id == id));
```

**Symptom:** Any tenant can access any other tenant's data by ID.
**Fix:** Always include `t.TenantId == currentTenant` in every `Where`/`FirstOrDefault`.

### Mistake 2: Filtering on Read but Not on Write

```csharp
// BUG: Create doesn't set TenantId
[HttpPost]
public IActionResult Create(CreateTodoRequest req)
{
    var todo = new TodoItem(nextId++, "", req.Text, false);  // Empty tenant!
    todos.Add(todo);
    return Ok(todo);
}
```

**Symptom:** New items have no tenant; they're invisible to all queries.
**Fix:** Always set TenantId from the current tenant context when creating.

### Mistake 3: Trusting the Client's Tenant

```csharp
// BUG: Trusting client-supplied tenant ID in the body
[HttpPost]
public IActionResult Create(CreateTodoRequest req)
{
    var todo = new TodoItem(nextId++, req.TenantId, req.Text, false);  // From request body!
    todos.Add(todo);
    return Ok(todo);
}
```

**Symptom:** A malicious client can create items in another tenant's data.
**Fix:** Always use the server-resolved tenant (from subdomain, JWT, or header). Never trust the client.

### Mistake 4: Case-Sensitive Tenant Comparison

```csharp
// BUG: "Acme" and "acme" are treated as different tenants
var todo = todos.FirstOrDefault(t => t.TenantId == tenant);
```

**Symptom:** Inconsistent behavior; some requests work, others fail.
**Fix:** Normalize tenant IDs to lowercase: `tenant = tenant.ToLowerInvariant()`.

### Mistake 5: Storing Tenant in a Static Variable

```csharp
// BUG: Static variable is shared across all requests!
public static string? CurrentTenant;

[HttpGet]
public IActionResult GetAll() =>
    Ok(todos.Where(t => t.TenantId == CurrentTenant).ToList());
```

**Symptom:** Race conditions; requests for tenant A sometimes return tenant B's data.
**Fix:** Use `HttpContext.Items` (per-request) or `AsyncLocal<T>` (per-async-flow). Never statics.

### Mistake 6: Logging Tenant IDs from Untrusted Sources

```csharp
// BUG: Logging the tenant from the request without validation
app.Use(async (ctx, next) =>
{
    var tenant = ctx.Request.Headers["X-Tenant-Id"];
    Console.WriteLine($"Request from tenant: {tenant}");  // Could be anything
    await next();
});
```

**Symptom:** Log injection attacks; misleading logs.
**Fix:** Validate the tenant ID before logging. Use structured logging (we'll cover Serilog in Stage 3).

### Mistake 7: Not Handling the "No Tenant" Case

```csharp
// BUG: No null check; throws NullReferenceException
[HttpGet]
public IActionResult GetAll()
{
    var tenant = (string)HttpContext.Items["Tenant"]!;  // !  assumes it's set
    return Ok(todos.Where(t => t.TenantId == tenant).ToList());
}
```

**Symptom:** 500 errors when a request comes in without a tenant (e.g., a health check).
**Fix:** Handle null explicitly. Either return 400 or use a default tenant for health checks.

---

## 1.10 Stage 1 Summary

You've learned:

- The fundamental pattern: TenantId on every row, filter by TenantId on every query.
- Four ways to identify the tenant (hardcoded, URL path, subdomain, header).
- How to extract the tenant in middleware and pass it via `HttpContext.Items`.
- How to build a complete multi-tenant CRUD app.
- Seven common beginner mistakes and how to avoid them.

**What's still missing:**
- Real database (we're using in-memory lists).
- Authentication (anyone can claim to be any tenant).
- Authorization (no per-user permissions).
- Validation (no input validation).
- Error handling (no global exception handler).
- Persistence (data is lost on restart).

We'll address all of these in Stage 2, where we add EF Core, a real database, and authentication.

---

# Stage 2: Junior SaaS Developer — Real Database and Authentication

> **Goal:** Replace in-memory storage with a real database. Add authentication. Build the TenantContext pattern that production apps use. By the end of this stage, you have a real, deployable multi-tenant app with login.

## 2.1 Why We Need a Real Database

In Stage 1, we used in-memory lists. This was great for learning, but it has critical problems:

1. **Data is lost on restart.** Every time you restart the app, all todos vanish.
2. **No concurrent users.** In-memory lists aren't thread-safe; concurrent writes corrupt data.
3. **No querying power.** You can't do complex queries (joins, aggregations, full-text search) on a `List<T>`.
4. **No transactions.** You can't roll back a partial update.
5. **No persistence at scale.** A `List<T>` with 10 million items exhausts memory.

For a real SaaS, you need a **database**: SQL Server, PostgreSQL, MySQL, or MongoDB. We'll use **SQL Server** because it's the most common choice in .NET shops, but everything we cover applies to PostgreSQL with minor syntax changes.

### The ORM Question

You could write raw SQL with `SqlConnection` and `SqlCommand`. Many production apps do. But for SaaS development, an **Object-Relational Mapper (ORM)** is usually a better choice because:

- It handles migrations (schema changes) automatically.
- It translates C# LINQ queries to SQL.
- It provides change tracking (so you can update an entity and call `SaveChanges`).
- It supports **global query filters**, which are essential for multi-tenancy.

In .NET, the dominant ORM is **Entity Framework Core (EF Core)**. We'll use it throughout this guide.

## 2.2 Setting Up EF Core

### Step 1: Create a New Project

```bash
cd ~/saas-mastery/stage-2
dotnet new web -n SaaSDotNet
cd SaaSDotNet
```

### Step 2: Add NuGet Packages

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

### Step 3: Configure the Database Connection

Add to `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "Default": "Server=(localdb)\\MSSQLLocalDB;Database=SaaSDotNet;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  }
}
```

### Step 4: Create the DbContext

Create a `Data` folder and add `AppDbContext.cs`:

```csharp
using Microsoft.EntityFrameworkCore;

namespace SaaSDotNet.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<TodoItem> Todos => Set<TodoItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<TodoItem>(b =>
        {
            b.ToTable("Todos");
            b.HasKey(t => t.Id);
            b.Property(t => t.TenantId).HasMaxLength(64).IsRequired();
            b.Property(t => t.Text).HasMaxLength(500).IsRequired();
            b.Property(t => t.Done).IsRequired();
            b.HasIndex(t => new { t.TenantId, t.Id });
        });
    }
}

public class TodoItem
{
    public int Id { get; set; }
    public string TenantId { get; set; } = "";
    public string Text { get; set; } = "";
    public bool Done { get; set; }
}
```

### Step 5: Register the DbContext and Create the Database

```csharp
// Program.cs
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddControllers();  // Register controller services

var app = builder.Build();

app.MapControllers();  // Route incoming requests to controllers

app.Run();

// Controllers/HomeController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
public class HomeController : ControllerBase
{
    [HttpGet("/")]
    public string Hello() => "Hello, SaaS!";
}
```

Run migrations:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

You now have a real database backing your app.

## 2.3 The TenantContext Pattern

In Stage 1, we passed the tenant through `HttpContext.Items`. That works for endpoints, but it doesn't help services, repositories, or background jobs. We need an **ambient context** that flows through the entire request.

The .NET primitive for this is `AsyncLocal<T>`. It's like thread-local storage, but it flows correctly across `await` boundaries.

### Step 1: Create the TenantContext

```csharp
// Tenancy/TenantContext.cs
namespace SaaSDotNet.Tenancy;

public sealed class TenantContext
{
    public string TenantId { get; }
    public string? Name { get; }
    public string? Plan { get; }

    public TenantContext(string tenantId, string? name = null, string? plan = null)
    {
        TenantId = tenantId;
        Name = name;
        Plan = plan;
    }
}
```

### Step 2: Create the Accessor

```csharp
// Tenancy/ITenantContextAccessor.cs
namespace SaaSDotNet.Tenancy;

public interface ITenantContextAccessor
{
    TenantContext? Current { get; set; }
}

public sealed class TenantContextAccessor : ITenantContextAccessor
{
    private readonly AsyncLocal<TenantContext?> _current = new();
    public TenantContext? Current
    {
        get => _current.Value;
        set => _current.Value = value;
    }
}
```

The `AsyncLocal<T>` ensures each async flow (each HTTP request, each background job) has its own copy of `Current`. Two concurrent requests won't see each other's tenant.

### Step 3: Create the Tenant Store

```csharp
// Tenancy/ITenantStore.cs
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Data;

namespace SaaSDotNet.Tenancy;

public interface ITenantStore
{
    Task<TenantInfo?> GetByIdAsync(string tenantId, CancellationToken ct = default);
}

public sealed class TenantInfo
{
    public string Id { get; init; } = "";
    public string Name { get; init; } = "";
    public string Plan { get; init; } = "free";
    public string? CustomDomain { get; init; }
}

public sealed class EfTenantStore : ITenantStore
{
    private readonly AppDbContext _db;
    public EfTenantStore(AppDbContext db) => _db = db;

    public async Task<TenantInfo?> GetByIdAsync(string tenantId, CancellationToken ct = default)
    {
        var tenant = await _db.Tenants
            .AsNoTracking()
            .FirstOrDefaultAsync(t => t.Id == tenantId, ct);
        return tenant is null ? null : new TenantInfo
        {
            Id = tenant.Id, Name = tenant.Name, Plan = tenant.Plan, CustomDomain = tenant.CustomDomain
        };
    }
}
```

Add the `Tenants` table to `AppDbContext`:

```csharp
public DbSet<Tenant> Tenants => Set<Tenant>();

modelBuilder.Entity<Tenant>(b =>
{
    b.ToTable("Tenants");
    b.HasKey(t => t.Id);
    b.Property(t => t.Id).HasMaxLength(64);
    b.Property(t => t.Name).HasMaxLength(256).IsRequired();
    b.Property(t => t.Plan).HasMaxLength(32).IsRequired();
    b.Property(t => t.CustomDomain).HasMaxLength(256);
    b.HasIndex(t => t.CustomDomain).IsUnique().HasFilter("[CustomDomain] IS NOT NULL");
});

public class Tenant
{
    public string Id { get; set; } = "";
    public string Name { get; set; } = "";
    public string Plan { get; set; } = "free";
    public string? CustomDomain { get; set; }
}
```

Migrate and seed:

```bash
dotnet ef migrations add AddTenants
dotnet ef database update
```

## 2.4 Tenant Resolution Middleware

```csharp
// Tenancy/TenantResolutionMiddleware.cs
namespace SaaSDotNet.Tenancy;

public sealed class TenantResolutionMiddleware
{
    private readonly RequestDelegate _next;
    private const string BaseDomain = "yourapp.com";

    public TenantResolutionMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(
        HttpContext ctx, ITenantStore store, ITenantContextAccessor accessor)
    {
        if (ctx.Request.Path.StartsWithSegments("/health"))
        {
            await _next(ctx);
            return;
        }

        var tenantId = ExtractTenantFromHost(ctx.Request.Host.Host);
        if (tenantId is not null)
        {
            var info = await store.GetByIdAsync(tenantId, ctx.RequestAborted);
            if (info is not null)
                accessor.Current = new TenantContext(info.Id, info.Name, info.Plan);
        }

        await _next(ctx);
    }

    private static string? ExtractTenantFromHost(string host)
    {
        if (host == BaseDomain || host == "localhost") return null;
        if (host.EndsWith("." + BaseDomain, StringComparison.OrdinalIgnoreCase))
            return host[..^("." + BaseDomain).Length].ToLowerInvariant();
        if (host.EndsWith(".localhost", StringComparison.OrdinalIgnoreCase))
            return host[..^(".localhost").Length].ToLowerInvariant();
        return null;
    }
}
```

### Register Everything and Test

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddScoped<ITenantStore, EfTenantStore>();
builder.Services.AddScoped<ITenantContextAccessor, TenantContextAccessor>();

builder.Services.AddControllers();  // Register controller services

var app = builder.Build();
app.UseMiddleware<TenantResolutionMiddleware>();

app.MapControllers();  // Route incoming requests to controllers

// Controllers/TodosController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;

[ApiController]
[Route("todos")]
public class TodosController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _ta;

    // Controller APIs use constructor injection instead of
    // per-endpoint lambda parameters
    public TodosController(AppDbContext db, ITenantContextAccessor ta)
    {
        _db = db; _ta = ta;
    }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        if (_ta.Current is null) return BadRequest("No tenant");
        var todos = await _db.Todos
            .Where(t => t.TenantId == _ta.Current.TenantId)
            .ToListAsync();
        return Ok(todos);
    }
}
```

Test:

```bash
curl -H "Host: acme.localhost" http://localhost:5000/todos
curl -X POST -H "Host: acme.localhost" \
  -H "Content-Type: application/json" \
  -d '{"text":"Learn multi-tenancy"}' \
  http://localhost:5000/todos
```

You now have a real, persistent, multi-tenant app. But there's still a problem: every query must explicitly filter by `TenantId`. If you forget one, you have a data leak. Let's fix that.

## 2.5 Global Query Filters

EF Core's **global query filter** is a `WHERE` clause automatically applied to every query against an entity. It's the perfect tool for multi-tenancy because it makes the tenant filter mandatory.

### Step 1: Make TodoItem Tenant-Aware

```csharp
namespace SaaSDotNet.Tenancy;

public interface ITenantEntity
{
    string TenantId { get; set; }
}
```

```csharp
public class TodoItem : ITenantEntity
{
    public int Id { get; set; }
    public string TenantId { get; set; } = "";
    public string Text { get; set; } = "";
    public bool Done { get; set; }
}
```

### Step 2: Inject the Tenant Accessor and Add the Filter

```csharp
public class AppDbContext : DbContext
{
    private readonly ITenantContextAccessor _tenantAccessor;

    public AppDbContext(
        DbContextOptions<AppDbContext> options,
        ITenantContextAccessor tenantAccessor) : base(options)
    {
        _tenantAccessor = tenantAccessor;
    }

    public DbSet<TodoItem> Todos => Set<TodoItem>();
    public DbSet<Tenant> Tenants => Set<Tenant>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<TodoItem>(b =>
        {
            b.ToTable("Todos");
            b.HasKey(t => t.Id);
            b.Property(t => t.TenantId).HasMaxLength(64).IsRequired();
            b.Property(t => t.Text).HasMaxLength(500).IsRequired();
            b.Property(t => t.Done).IsRequired();
            b.HasIndex(t => new { t.TenantId, t.Id });

            // THE MAGIC LINE
            b.HasQueryFilter(t => t.TenantId == _tenantAccessor.Current!.TenantId);
        });

        // ... Tenant configuration
    }

    // Auto-set TenantId on insert
    public override Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        var tenantId = _tenantAccessor.Current?.TenantId;
        foreach (var entry in ChangeTracker.Entries<ITenantEntity>())
        {
            if (entry.State == EntityState.Added && tenantId is not null)
                entry.Entity.TenantId = tenantId;
            else if (entry.State == EntityState.Modified && entry.Entity.TenantId != tenantId)
                throw new InvalidOperationException("Cross-tenant modification detected");
        }
        return base.SaveChangesAsync(ct);
    }
}
```

The magic line:

```csharp
b.HasQueryFilter(t => t.TenantId == _tenantAccessor.Current!.TenantId);
```

This tells EF Core: "every time someone queries `Todos`, automatically add `WHERE TenantId = [current tenant]`."

### Step 3: Simplify the Endpoints

```csharp
// Controllers/TodosController.cs — the endpoints shrink to this:
[HttpGet]
public async Task<IActionResult> GetAll()
{
    // Filter applied automatically!
    var todos = await _db.Todos.ToListAsync();
    return Ok(todos);
}

[HttpPost]
public async Task<IActionResult> Create(CreateTodoRequest req)
{
    var todo = new TodoItem { Text = req.Text, Done = false };
    // TenantId is set automatically by SaveChangesAsync
    _db.Todos.Add(todo);
    await _db.SaveChangesAsync();
    return Created($"/todos/{todo.Id}", todo);
}
```

Notice we never wrote `WHERE TenantId = ...`. The filter is automatic. This is the production-grade pattern.

### Bypassing the Filter

For admin operations:

```csharp
var allTodosAcrossTenants = await db.Todos
    .IgnoreQueryFilters()
    .ToListAsync();
```

Use sparingly, with strict authorization.

## 2.6 Adding Authentication

Let's add JWT authentication. A JWT is a signed token containing claims about the user, including their tenant ID.

### Step 1: Add Packages

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.IdentityModel.Tokens
dotnet add package System.IdentityModel.Tokens.Jwt
```

### Step 2: Add a Users Table

```csharp
public DbSet<User> Users => Set<User>();

modelBuilder.Entity<User>(b =>
{
    b.ToTable("Users");
    b.HasKey(u => u.Id);
    b.Property(u => u.Id).HasMaxLength(64);
    b.Property(u => u.Email).HasMaxLength(256).IsRequired();
    b.Property(u => u.PasswordHash).HasMaxLength(512).IsRequired();
    b.Property(u => u.TenantId).HasMaxLength(64).IsRequired();
    b.Property(u => u.Role).HasMaxLength(32).IsRequired();
    b.HasIndex(u => new { u.TenantId, u.Email }).IsUnique();
});

public class User
{
    public string Id { get; set; } = "";
    public string Email { get; set; } = "";
    public string PasswordHash { get; set; } = "";
    public string TenantId { get; set; } = "";
    public string Role { get; set; } = "member";
}
```

### Step 3: Create the JWT Service

```csharp
// Auth/JwtService.cs
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.Tokens;
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Auth;

public sealed class JwtOptions
{
    public string Issuer { get; set; } = "";
    public string Audience { get; set; } = "";
    public string SigningKey { get; set; } = "";
    public TimeSpan Lifetime { get; set; } = TimeSpan.FromHours(1);
}

public sealed class JwtService
{
    private readonly JwtOptions _opts;
    public JwtService(IOptions<JwtOptions> opts) => _opts = opts.Value;

    public string Issue(User user, TenantInfo tenant, IEnumerable<string> permissions)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new("tenant_id", tenant.Id),
            new("tenant_plan", tenant.Plan),
            new("role", user.Role)
        };
        foreach (var p in permissions)
            claims.Add(new Claim("permission", p));

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_opts.SigningKey));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        var token = new JwtSecurityToken(
            issuer: _opts.Issuer, audience: _opts.Audience,
            claims: claims, expires: DateTime.UtcNow.Add(_opts.Lifetime),
            signingCredentials: creds);
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### Step 4: Configure JWT Authentication

```csharp
builder.Services.Configure<JwtOptions>(builder.Configuration.GetSection("Jwt"));
builder.Services.AddSingleton<JwtService>();

var jwtOpts = builder.Configuration.GetSection("Jwt").Get<JwtOptions>()!;

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = jwtOpts.Issuer,
            ValidAudience = jwtOpts.Audience,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtOpts.SigningKey)),
            NameClaimType = JwtRegisteredClaimNames.Sub,
            RoleClaimType = "role"
        };

        // Populate TenantContext from JWT claim
        options.Events = new JwtBearerEvents
        {
            OnTokenValidated = ctx =>
            {
                var accessor = ctx.HttpContext.RequestServices
                    .GetRequiredService<ITenantContextAccessor>();
                var tenantId = ctx.Principal?.FindFirst("tenant_id")?.Value;
                if (tenantId is not null)
                {
                    var store = ctx.HttpContext.RequestServices
                        .GetRequiredService<ITenantStore>();
                    var info = store.GetByIdAsync(tenantId, ctx.HttpContext.RequestAborted)
                        .GetAwaiter().GetResult();
                    if (info is not null)
                        accessor.Current = new TenantContext(info.Id, info.Name, info.Plan);
                }
                return Task.CompletedTask;
            }
        };
    });

builder.Services.AddAuthorization();
```

### Step 5: Add Login and Signup

```csharp
// Controllers/AuthController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;
using SaaSDotNet.Auth;

[ApiController]
public class AuthController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantStore _tenants;
    private readonly JwtService _jwt;

    public AuthController(AppDbContext db, ITenantStore tenants, JwtService jwt)
    {
        _db = db; _tenants = tenants; _jwt = jwt;
    }

    [HttpPost("/login")]
    public async Task<IActionResult> Login(LoginRequest req)
    {
        var user = await _db.Users.IgnoreQueryFilters()
            .FirstOrDefaultAsync(u => u.Email == req.Email);
        if (user is null || !VerifyPassword(req.Password, user.PasswordHash))
            return Unauthorized();

        var tenantInfo = await _tenants.GetByIdAsync(user.TenantId);
        if (tenantInfo is null) return Unauthorized();

        var permissions = RolePermissions.Map.GetValueOrDefault(user.Role, Array.Empty<string>());
        var token = _jwt.Issue(user, tenantInfo, permissions);
        return Ok(new { token });
    }

    [HttpPost("/signup")]
    public async Task<IActionResult> Signup(SignupRequest req)
    {
        var existing = await _db.Users.IgnoreQueryFilters()
            .AnyAsync(u => u.Email == req.Email && u.TenantId == req.TenantId);
        if (existing) return Conflict("Email already registered");

        var user = new User
        {
            Id = Guid.NewGuid().ToString(),
            Email = req.Email,
            PasswordHash = HashPassword(req.Password),
            TenantId = req.TenantId,
            Role = "owner"
        };
        _db.Users.Add(user);
        await _db.SaveChangesAsync();

        var tenantInfo = await _tenants.GetByIdAsync(user.TenantId);
        var token = _jwt.Issue(user, tenantInfo!, RolePermissions.Map["owner"]);
        return Ok(new { token });
    }
}
```

### Step 6: Test the Full Flow

```bash
# Login as Alice (acme)
curl -X POST -H "Host: acme.localhost" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@acme.com","password":"password123"}' \
  http://localhost:5000/login
# {"token":"eyJhbGc..."}

TOKEN="eyJhbGc..."

# Try to access todos without token — should 401
curl -H "Host: acme.localhost" http://localhost:5000/todos
# 401 Unauthorized

# Access with token
curl -H "Host: acme.localhost" \
  -H "Authorization: Bearer $TOKEN" \
  http://localhost:5000/todos
# []

# Try to access Globex's todos with Alice's token
# (JWT's tenant_id=acme overrides Host header)
curl -H "Host: globex.localhost" \
  -H "Authorization: Bearer $TOKEN" \
  http://localhost:5000/todos
# Returns Acme's todos, NOT Globex's!
```

The JWT's `tenant_id` claim is the source of truth. Even if a malicious user changes the `Host` header, the tenant context is set from the JWT. This is a much stronger security model.

## 2.7 Authorization: Roles and Permissions

Not all users in a tenant are equal. Some are admins, some are members, some are viewers.

### Define Permissions

```csharp
public static class Permissions
{
    public const string TodosRead = "todos:read";
    public const string TodosWrite = "todos:write";
    public const string TodosDelete = "todos:delete";
    public const string UsersInvite = "users:invite";
    public const string BillingManage = "billing:manage";
}

public static class RolePermissions
{
    public static readonly IReadOnlyDictionary<string, IReadOnlyList<string>> Map =
        new Dictionary<string, IReadOnlyList<string>>
    {
        ["owner"] = new[] { Permissions.TodosRead, Permissions.TodosWrite, Permissions.TodosDelete,
                            Permissions.UsersInvite, Permissions.BillingManage },
        ["admin"] = new[] { Permissions.TodosRead, Permissions.TodosWrite, Permissions.TodosDelete,
                            Permissions.UsersInvite },
        ["member"] = new[] { Permissions.TodosRead, Permissions.TodosWrite },
        ["viewer"] = new[] { Permissions.TodosRead }
    };
}
```

### Configure Policies

```csharp
builder.Services.AddAuthorization(options =>
{
    foreach (var perm in new[] { Permissions.TodosRead, Permissions.TodosWrite,
                                 Permissions.TodosDelete, Permissions.UsersInvite,
                                 Permissions.BillingManage })
    {
        options.AddPolicy(perm, p =>
            p.RequireAuthenticatedUser().RequireClaim("permission", perm));
    }
});
```

### Protect Endpoints by Permission

```csharp
// In TodosController — the [Authorize] attribute replaces
// .RequireAuthorization(...)  (requires using Microsoft.AspNetCore.Authorization;)
[HttpDelete("{id}")]
[Authorize(Policy = Permissions.TodosDelete)]
public async Task<IActionResult> Delete(int id)
{
    var todo = await _db.Todos.FindAsync(id);
    if (todo is null) return NotFound();
    _db.Todos.Remove(todo);
    await _db.SaveChangesAsync();
    return NoContent();
}
```

## 2.8 Testing Cross-Tenant Isolation

```csharp
// SaaSDotNet.Tests/TenantIsolationTests.cs
public class TenantIsolationTests : IClassFixture<WebAppFactory>
{
    private readonly WebAppFactory _factory;
    public TenantIsolationTests(WebAppFactory factory) => _factory = factory;

    [Fact]
    public async Task Tenant_a_cannot_see_tenant_b_todos()
    {
        // Seed a todo for tenant A
        await using (var scope = _factory.Services.CreateAsyncScope())
        {
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            var accessor = scope.ServiceProvider.GetRequiredService<ITenantContextAccessor>();
            accessor.Current = new TenantContext("acme");
            db.Todos.Add(new TodoItem { Text = "Acme secret", Done = false });
            await db.SaveChangesAsync();
        }

        // Query as tenant B
        var client = _factory.CreateClient();
        client.DefaultRequestHeaders.Add("X-Tenant-Id", "globex");
        var response = await client.GetAsync("/todos");

        response.EnsureSuccessStatusCode();
        var todos = await response.Content.ReadFromJsonAsync<List<TodoItem>>();
        Assert.DoesNotContain(todos!, t => t.Text == "Acme secret");
    }
}
```

If anyone ever breaks the global query filter, this test will fail.

## 2.9 Deploying to Azure

### Step 1: Create Azure SQL Database

In Azure Portal:
1. Create SQL Database named `saas-dotnet`.
2. Create server `saas-dotnet-server`.
3. Set admin credentials.
4. Allow Azure services to access (firewall).
5. Get the connection string.

### Step 2: Create App Service

1. Create App Service (Linux, .NET 9).
2. Name it `saas-dotnet-app`.
3. Set connection string as environment variable.
4. Set JWT signing key as environment variable.

### Step 3: Configure Custom Domain

For multi-tenancy in production:
1. Buy a domain (`yourapp.com`).
2. Create A record: `*.yourapp.com → App Service IP`.
3. Add custom domains in Azure: `yourapp.com` and `*.yourapp.com`.
4. Provision wildcard SSL certificate.

### Step 4: Deploy

```bash
dotnet publish -c Release -o ./publish
az webapp deployment source config-zip \
  --resource-group my-group \
  --name saas-dotnet-app \
  --src ./publish.zip
```

### Step 5: Run Migrations on Production

```csharp
// In Program.cs, before app.Run():
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
}
```

For production, consider running migrations separately via a deployment script to avoid race conditions.

## 2.10 Stage 2 Summary

You've built:

- A real multi-tenant app with EF Core and SQL Server.
- The TenantContext pattern with `AsyncLocal<T>`.
- Tenant resolution middleware.
- Global query filters for automatic tenant isolation.
- Automatic TenantId setting on inserts.
- JWT authentication with tenant claims.
- Role-based and permission-based authorization.
- Cross-tenant isolation tests.
- A deployment plan for Azure App Service.

**What's still missing:** Billing, background jobs, caching, rate limiting, observability, feature flags. We'll add them in Stage 3.

---

# Stage 3: Mid-Level SaaS Engineer — Production Features

> **Goal:** Add the production features that turn a multi-tenant app into a real SaaS: billing, caching, background jobs, rate limiting, observability, feature flags. By the end of this stage, you can launch a paid SaaS product.

## 3.1 Plans, Tiers, and Limits

Every SaaS has pricing tiers. The architecture must enforce limits per tier. Let's design this.

### Tier Definition

```csharp
// Billing/PlanDefinitions.cs
namespace SaaSDotNet.Billing;

public sealed record Plan(
    string Id,
    string Name,
    decimal MonthlyPrice,
    int MaxUsers,
    int MaxTodos,
    int MaxApiCallsPerDay,
    long MaxStorageBytes,
    IReadOnlyList<string> Features);

public static class Plans
{
    public static readonly Plan Free = new(
        "free", "Free", 0m, 1, 50, 100, 10_000_000,
        new[] { "basic_todos" });

    public static readonly Plan Starter = new(
        "starter", "Starter", 29m, 5, 500, 1_000, 100_000_000,
        new[] { "basic_todos", "api_access", "email_notifications" });

    public static readonly Plan Pro = new(
        "pro", "Pro", 99m, 25, 5_000, 10_000, 1_000_000_000,
        new[] { "basic_todos", "api_access", "email_notifications",
                "advanced_search", "custom_branding" });

    public static readonly Plan Enterprise = new(
        "enterprise", "Enterprise", 499m, 100, 50_000, 100_000, 10_000_000_000,
        new[] { "basic_todos", "api_access", "email_notifications",
                "advanced_search", "custom_branding", "sso", "audit_logs" });

    public static readonly IReadOnlyDictionary<string, Plan> All =
        new Dictionary<string, Plan>
        {
            [Free.Id] = Free,
            [Starter.Id] = Starter,
            [Pro.Id] = Pro,
            [Enterprise.Id] = Enterprise
        };

    public static Plan Get(string id) => All.GetValueOrDefault(id) ?? Free;
}
```

### Enforcing Limits

Create a service that checks limits before operations:

```csharp
// Billing/LimitEnforcer.cs
public sealed class LimitEnforcer
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _tenants;

    public LimitEnforcer(AppDbContext db, ITenantContextAccessor tenants)
    {
        _db = db; _tenants = tenants;
    }

    public async Task<Result> CheckTodoLimitAsync(CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var plan = Plans.Get(_tenants.Current.Plan ?? "free");

        var count = await _db.Todos.CountAsync(ct);
        if (count >= plan.MaxTodos)
            return Result.Fail(
                $"You've reached the {plan.Name} plan limit of {plan.MaxTodos} todos. " +
                "Upgrade to create more.");

        return Result.Ok();
    }

    public async Task<Result> CheckApiLimitAsync(CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var plan = Plans.Get(_tenants.Current.Plan ?? "free");

        var today = DateTime.UtcNow.Date;
        var used = await _db.TenantUsage
            .Where(u => u.TenantId == tenantId && u.Date == today && u.MetricKey == "api_calls")
            .Select(u => (long?)u.Count)
            .FirstOrDefaultAsync(ct) ?? 0;

        if (used >= plan.MaxApiCallsPerDay)
            return Result.Fail($"Daily API limit ({plan.MaxApiCallsPerDay}) reached for {plan.Name} plan.");

        return Result.Ok();
    }
}

public sealed class Result
{
    public bool Success { get; }
    public string? Error { get; }
    private Result(bool success, string? error) { Success = success; Error = error; }
    public static Result Ok() => new(true, null);
    public static Result Fail(string error) => new(false, error);
}
```

### Usage in Endpoints

```csharp
// Controllers/TodosController.cs — constructor gains a LimitEnforcer
[HttpPost]
[Authorize(Policy = Permissions.TodosWrite)]
public async Task<IActionResult> Create(CreateTodoRequest req, CancellationToken ct)
{
    var check = await _limits.CheckTodoLimitAsync(ct);
    if (!check.Success)
        return Problem(check.Error, statusCode: 402);  // Payment Required

    var todo = new TodoItem { Text = req.Text, Done = false };
    _db.Todos.Add(todo);
    await _db.SaveChangesAsync(ct);
    return Created($"/todos/{todo.Id}", todo);
}
```

The HTTP status code **402 Payment Required** is semantically correct here: the user can do the operation if they upgrade. Not all clients handle 402 well, so 403 (Forbidden) with a clear error message is also acceptable.

## 3.2 Stripe Billing Integration

Stripe is the dominant payment processor for SaaS. Let's integrate it.

### Step 1: Install the Package

```bash
dotnet add package Stripe.net
```

### Step 2: Configure Stripe

In `appsettings.json`:

```json
{
  "Stripe": {
    "SecretKey": "sk_test_YOUR_TEST_KEY",
    "WebhookSecret": "whsec_YOUR_WEBHOOK_SECRET",
    "PriceIds": {
      "starter": "price_STARTER",
      "pro": "price_PRO",
      "enterprise": "price_ENTERPRISE"
    },
    "SuccessUrl": "https://yourapp.com/billing/success?session_id={CHECKOUT_SESSION_ID}",
    "CancelUrl": "https://yourapp.com/billing/cancel"
  }
}
```

Create the prices in your Stripe dashboard first. Each price corresponds to a plan.

### Step 3: Create the Stripe Service

```csharp
// Billing/StripeBillingService.cs
using Stripe;
using Stripe.Checkout;

namespace SaaSDotNet.Billing;

public sealed class StripeOptions
{
    public string SecretKey { get; set; } = "";
    public string WebhookSecret { get; set; } = "";
    public Dictionary<string, string> PriceIds { get; set; } = new();
    public string SuccessUrl { get; set; } = "";
    public string CancelUrl { get; set; } = "";
}

public sealed class StripeBillingService
{
    private readonly StripeOptions _opts;
    private readonly CustomerService _customers;
    private readonly SessionService _sessions;
    private readonly SubscriptionService _subscriptions;
    private readonly BillingPortal.SessionService _portal;

    public StripeBillingService(IOptions<StripeOptions> opts)
    {
        _opts = opts.Value;
        StripeConfiguration.ApiKey = _opts.SecretKey;
        _customers = new();
        _sessions = new();
        _subscriptions = new();
        _portal = new();
    }

    public async Task<string> CreateCustomerAsync(string name, string email, string tenantId)
    {
        var customer = await _customers.CreateAsync(new CustomerCreateOptions
        {
            Email = email,
            Name = name,
            Metadata = new() { ["tenant_id"] = tenantId }
        });
        return customer.Id;
    }

    public async Task<string> CreateCheckoutSessionAsync(
        string customerId, string planId, string tenantId)
    {
        if (!_opts.PriceIds.TryGetValue(planId, out var priceId))
            throw new ArgumentException($"Unknown plan: {planId}");

        var session = await _sessions.CreateAsync(new SessionCreateOptions
        {
            Customer = customerId,
            Mode = "subscription",
            LineItems = new List<SessionLineItemOptions>
            {
                new() { Price = priceId, Quantity = 1 }
            },
            SuccessUrl = _opts.SuccessUrl,
            CancelUrl = _opts.CancelUrl,
            Metadata = new() { ["tenant_id"] = tenantId, ["plan"] = planId },
            ClientReferenceId = tenantId
        });
        return session.Url;
    }

    public async Task<string> CreatePortalSessionAsync(string customerId)
    {
        var session = await _portal.CreateAsync(new BillingPortal.SessionCreateOptions
        {
            Customer = customerId,
            ReturnUrl = "https://yourapp.com/settings/billing"
        });
        return session.Url;
    }

    public async Task CancelSubscriptionAsync(string subscriptionId)
    {
        await _subscriptions.CancelAsync(subscriptionId);
    }
}
```

### Step 4: Add Billing Fields to Tenant

```csharp
public class Tenant
{
    public string Id { get; set; } = "";
    public string Name { get; set; } = "";
    public string Plan { get; set; } = "free";
    public string? CustomDomain { get; set; }
    public string? StripeCustomerId { get; set; }
    public string? StripeSubscriptionId { get; set; }
    public string? SubscriptionStatus { get; set; }  // trialing, active, past_due, canceled
    public DateTime? TrialEndsAt { get; set; }
    public DateTime? CurrentPeriodEnd { get; set; }
}
```

### Step 5: Add Billing Endpoints

```csharp
// Controllers/BillingController.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Billing;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;

[ApiController]
[Route("billing")]
public class BillingController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _ta;
    private readonly StripeBillingService _stripe;

    public BillingController(AppDbContext db, ITenantContextAccessor ta,
        StripeBillingService stripe)
    {
        _db = db; _ta = ta; _stripe = stripe;
    }

    [HttpPost("checkout")]
    [Authorize(Policy = Permissions.BillingManage)]
    public async Task<IActionResult> Checkout(CheckoutRequest req)
    {
        var tenantId = _ta.Current!.TenantId;
        var tenant = await _db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.Id == tenantId);
        if (tenant is null) return NotFound();

        // Create Stripe customer if not exists
        if (tenant.StripeCustomerId is null)
        {
            var user = await _db.Users.IgnoreQueryFilters()
                .FirstOrDefaultAsync(u => u.TenantId == tenantId);
            var customerId = await _stripe.CreateCustomerAsync(
                tenant.Name, user?.Email ?? "", tenant.Id);
            tenant.StripeCustomerId = customerId;
            await _db.SaveChangesAsync();
        }

        var url = await _stripe.CreateCheckoutSessionAsync(
            tenant.StripeCustomerId!, req.PlanId, tenant.Id);
        return Ok(new { url });
    }
}

public record CheckoutRequest(string PlanId);
```

### Step 6: Handle Stripe Webhooks

Stripe sends webhooks for subscription events. Add an endpoint:

```csharp
// Controllers/StripeWebhooksController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;
using Stripe;
using SaaSDotNet.Billing;

[ApiController]
[Route("webhooks/stripe")]
public class StripeWebhooksController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly StripeOptions _opts;
    private readonly ILogger<StripeWebhooksController> _log;

    public StripeWebhooksController(AppDbContext db,
        IOptions<StripeOptions> opts, ILogger<StripeWebhooksController> log)
    {
        _db = db; _opts = opts.Value; _log = log;
    }

    [HttpPost]
    public async Task<IActionResult> Handle()
    {
        var json = await new StreamReader(Request.Body).ReadToEndAsync();
        var signature = Request.Headers["Stripe-Signature"].ToString();

        Event stripeEvent;
        try
        {
            stripeEvent = EventUtility.ConstructEvent(json, signature, _opts.WebhookSecret);
        }
        catch (StripeException ex)
        {
            _log.LogWarning(ex, "Invalid Stripe webhook signature");
            return BadRequest();
        }

        _log.LogInformation("Stripe webhook: {Type}", stripeEvent.Type);

        switch (stripeEvent.Type)
        {
            case "checkout.session.completed":
                await HandleCheckoutCompletedAsync((Session)stripeEvent.Data.Object, _db);
                break;
            case "invoice.paid":
                await HandleInvoicePaidAsync((Invoice)stripeEvent.Data.Object, _db);
                break;
            case "invoice.payment_failed":
                await HandlePaymentFailedAsync((Invoice)stripeEvent.Data.Object, _db);
                break;
            case "customer.subscription.deleted":
                await HandleSubscriptionDeletedAsync((Subscription)stripeEvent.Data.Object, _db);
                break;
            case "customer.subscription.updated":
                await HandleSubscriptionUpdatedAsync((Subscription)stripeEvent.Data.Object, _db);
                break;
        }

        await _db.SaveChangesAsync();
        return Ok();
    }

    private static async Task HandleCheckoutCompletedAsync(Session session, AppDbContext db)
    {
        var tenantId = session.Metadata?["tenant_id"];
        var plan = session.Metadata?["plan"];
        if (tenantId is null) return;

        var tenant = await db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.Id == tenantId);
        if (tenant is null) return;

        tenant.Plan = plan!;
        tenant.StripeSubscriptionId = session.SubscriptionId;
        tenant.SubscriptionStatus = "active";
        tenant.CurrentPeriodEnd = DateTime.UtcNow.AddDays(30);
    }

    private static async Task HandlePaymentFailedAsync(Invoice invoice, AppDbContext db)
    {
        var tenant = await db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.StripeCustomerId == invoice.CustomerId);
        if (tenant is null) return;

        tenant.SubscriptionStatus = "past_due";
        // Send dunning email, etc.
    }

    private static async Task HandleSubscriptionDeletedAsync(Subscription sub, AppDbContext db)
    {
        var tenant = await db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.StripeCustomerId == sub.CustomerId);
        if (tenant is null) return;

        tenant.Plan = "free";
        tenant.SubscriptionStatus = "canceled";
        tenant.StripeSubscriptionId = null;
    }
}
```

### Step 7: Test with Stripe CLI

Stripe CLI lets you test webhooks locally:

```bash
# Install Stripe CLI: https://stripe.com/docs/stripe-cli
stripe login
stripe listen --forward-to localhost:5000/webhooks/stripe
# This prints a webhook secret; put it in appsettings.json
```

In another terminal, trigger events:

```bash
stripe trigger checkout.session.completed
stripe trigger invoice.payment_failed
stripe trigger customer.subscription.deleted
```

You'll see your webhook handlers execute and the database update.

## 3.3 Feature Flags

Feature flags let you toggle functionality per tenant, per plan, or per beta cohort — without redeploying.

### Step 1: Install the Package

```bash
dotnet add package Microsoft.FeatureManagement
```

### Step 2: Configure

```csharp
builder.Services.AddFeatureManagement();
```

In `appsettings.json`:

```json
{
  "FeatureManagement": {
    "AdvancedSearch": {
      "EnabledFor": [
        { "Name": "TenantPlan", "Parameters": { "Plans": ["pro", "enterprise"] } }
      ]
    },
    "AuditLogs": {
      "EnabledFor": [
        { "Name": "TenantPlan", "Parameters": { "Plans": ["enterprise"] } }
      ]
    },
    "NewDashboard": {
      "EnabledFor": [
        { "Name": "Microsoft.FeatureManagement.FeatureFilters.PercentageFilter",
          "Parameters": { "Value": 25 } }
      ]
    }
  }
}
```

### Step 3: Create the Tenant Plan Filter

```csharp
// Features/TenantPlanFilter.cs
using Microsoft.FeatureManagement;
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Features;

[FilterAlias("TenantPlan")]
public sealed class TenantPlanFilter : IFeatureFilter
{
    private readonly ITenantContextAccessor _tenants;
    public TenantPlanFilter(ITenantContextAccessor tenants) => _tenants = tenants;

    public Task<bool> EvaluateAsync(FeatureFilterEvaluationContext context)
    {
        var plan = _tenants.Current?.Plan ?? "free";
        var settings = context.Parameters.Get<TenantPlanFilterSettings>();
        var allowed = settings?.Plans ?? Array.Empty<string>();
        return Task.FromResult(allowed.Contains(plan));
    }

    private sealed class TenantPlanFilterSettings
    {
        public string[] Plans { get; set; } = Array.Empty<string>();
    }
}
```

### Step 4: Register and Use

```csharp
builder.Services.AddFeatureManagement()
    .UseFilter<TenantPlanFilter>();
```

In an endpoint:

```csharp
// Controllers/FeaturesController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.FeatureManagement;
using SaaSDotNet.Tenancy;

[ApiController]
public class FeaturesController : ControllerBase
{
    private readonly IFeatureManager _features;
    private readonly ITenantContextAccessor _ta;

    public FeaturesController(IFeatureManager features, ITenantContextAccessor ta)
    {
        _features = features; _ta = ta;
    }

    [HttpGet("/features")]
    public async Task<IActionResult> GetFeatures()
    {
        var result = new Dictionary<string, bool>
        {
            ["advanced_search"] = await _features.IsEnabledAsync("AdvancedSearch"),
            ["audit_logs"] = await _features.IsEnabledAsync("AuditLogs"),
            ["new_dashboard"] = await _features.IsEnabledAsync("NewDashboard")
        };
        return Ok(result);
    }

    [HttpGet("/search/advanced")]
    public async Task<IActionResult> AdvancedSearch()
    {
        if (!await _features.IsEnabledAsync("AdvancedSearch"))
            return Forbid();

        // ... advanced search logic
        return Ok();
    }
}
```

### Per-Tenant Overrides

For per-tenant overrides (e.g., "tenant X is in the beta for feature Y"):

```sql
CREATE TABLE TenantFeatureOverrides (
    TenantId NVARCHAR(64) NOT NULL,
    FeatureKey NVARCHAR(64) NOT NULL,
    Enabled BIT NOT NULL,
    CONSTRAINT PK_TenantFeatureOverrides PRIMARY KEY (TenantId, FeatureKey)
);
```

A custom `IFeatureFilter` checks the override table first, then falls back to default config.

## 3.4 Caching with Redis

In-memory caching (`IMemoryCache`) doesn't work across multiple servers. For production SaaS, use **Redis**.

### Step 1: Install Packages

```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

### Step 2: Configure

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "saas-";
});
```

### Step 3: Create a Tenant-Aware Cache Wrapper

The key insight: **every cache key must include the tenant ID**, or you'll leak data across tenants.

```csharp
// Caching/ITenantCache.cs
using Microsoft.Extensions.Caching.Distributed;
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Caching;

public interface ITenantCache
{
    Task<T?> GetAsync<T>(string key, CancellationToken ct = default);
    Task SetAsync<T>(string key, T value, TimeSpan? ttl = null, CancellationToken ct = default);
    Task RemoveAsync(string key, CancellationToken ct = default);
    Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan? ttl = null, CancellationToken ct = default);
}

public sealed class TenantCache : ITenantCache
{
    private readonly IDistributedCache _cache;
    private readonly ITenantContextAccessor _tenants;

    public TenantCache(IDistributedCache cache, ITenantContextAccessor tenants)
    {
        _cache = cache; _tenants = tenants;
    }

    public async Task<T?> GetAsync<T>(string key, CancellationToken ct = default)
    {
        var fullKey = BuildKey(key);
        var json = await _cache.GetStringAsync(fullKey, ct);
        return json is null ? default : System.Text.Json.JsonSerializer.Deserialize<T>(json);
    }

    public async Task SetAsync<T>(string key, T value, TimeSpan? ttl = null, CancellationToken ct = default)
    {
        var fullKey = BuildKey(key);
        var json = System.Text.Json.JsonSerializer.Serialize(value);
        var options = new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = ttl ?? TimeSpan.FromMinutes(5)
        };
        await _cache.SetStringAsync(fullKey, json, options, ct);
    }

    public async Task RemoveAsync(string key, CancellationToken ct = default)
    {
        await _cache.RemoveAsync(BuildKey(key), ct);
    }

    public async Task<T> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan? ttl = null, CancellationToken ct = default)
    {
        var cached = await GetAsync<T>(key, ct);
        if (cached is not null) return cached;

        var value = await factory();
        await SetAsync(key, value, ttl, ct);
        return value;
    }

    private string BuildKey(string key)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant context");
        return $"t:{tenantId}:{key}";
    }
}
```

### Step 4: Use It

```csharp
// In TodosController — constructor also injects ITenantCache
[HttpGet("stats")]  // GET /todos/stats
public async Task<IActionResult> Stats()
{
    var stats = await _cache.GetOrCreateAsync("todo_stats", async () =>
    {
        var total = await _db.Todos.CountAsync();
        var done = await _db.Todos.CountAsync(t => t.Done);
        return new { total, done, remaining = total - done };
    }, TimeSpan.FromMinutes(1));

    return Ok(stats);
}
```

The cache key is automatically prefixed with `t:acme:todo_stats`, ensuring tenant isolation.

### Cache Invalidation

When data changes, invalidate the cache:

```csharp
// In TodosController
[HttpPost]
public async Task<IActionResult> Create(CreateTodoRequest req)
{
    var todo = new TodoItem { Text = req.Text, Done = false };
    _db.Todos.Add(todo);
    await _db.SaveChangesAsync();
    await _cache.RemoveAsync("todo_stats");  // Invalidate
    return Created($"/todos/{todo.Id}", todo);
}
```

## 3.5 Background Jobs with Hangfire

Background jobs (email sending, cleanup, sync) are essential. **Hangfire** is the most popular .NET library.

### Step 1: Install

```bash
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.SqlServer
```

### Step 2: Configure

```csharp
builder.Services.AddHangfire(config => config
    .UseSimpleAssemblyNameTypeSerializer()
    .UseRecommendedSerializerSettings()
    .UseSqlServerStorage(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddHangfireServer();
```

### Step 3: Capture Tenant Context

The challenge: background jobs don't have an HTTP request, so `ITenantContextAccessor.Current` is null. You must capture the tenant ID when enqueuing and restore it when executing.

```csharp
// Jobs/TenantAwareJob.cs
namespace SaaSDotNet.Jobs;

public sealed class TenantAwareJob
{
    private readonly ITenantStore _tenants;
    private readonly ITenantContextAccessor _accessor;
    private readonly ILogger<TenantAwareJob> _log;

    public TenantAwareJob(ITenantStore tenants, ITenantContextAccessor accessor,
        ILogger<TenantAwareJob> log)
    {
        _tenants = tenants; _accessor = accessor; _log = log;
    }

    public async Task RunForTenantAsync(Guid tenantId, string jobName, Func<Task> work)
    {
        var info = await _tenants.GetByIdAsync(tenantId.ToString(), CancellationToken.None);
        if (info is null)
        {
            _log.LogError("Tenant {TenantId} not found for job {Job}", tenantId, jobName);
            return;
        }

        _accessor.Current = new TenantContext(info.Id, info.Name, info.Plan);
        _log.LogInformation("Running job {Job} for tenant {Tenant}", jobName, info.Id);

        try
        {
            await work();
        }
        finally
        {
            _accessor.Current = null;
        }
    }
}
```

### Step 4: A Concrete Job

```csharp
// Jobs/SendTodoSummaryEmailJob.cs
public sealed class SendTodoSummaryEmailJob
{
    private readonly AppDbContext _db;
    private readonly IEmailSender _email;
    private readonly TenantAwareJob _wrapper;

    public SendTodoSummaryEmailJob(AppDbContext db, IEmailSender email, TenantAwareJob wrapper)
    {
        _db = db; _email = email; _wrapper = wrapper;
    }

    public async Task RunAsync(Guid tenantId, string userEmail)
    {
        await _wrapper.RunForTenantAsync(tenantId, "TodoSummaryEmail", async () =>
        {
            var todos = await _db.Todos.Where(t => !t.Done).ToListAsync();
            var body = $"You have {todos.Count} pending todos:\n" +
                       string.Join("\n", todos.Select(t => $"- {t.Text}"));
            await _email.SendAsync(userEmail, "Your daily todo summary", body);
        });
    }
}
```

### Step 5: Enqueue Jobs

```csharp
// In TodosController — constructor also injects IBackgroundJobClient
// and ICurrentUserService
[HttpPost("{id}/remind")]  // POST /todos/{id}/remind
public async Task<IActionResult> Remind(int id)
{
    var todo = await _db.Todos.FindAsync(id);
    if (todo is null) return NotFound();

    var tenantId = Guid.Parse(_ta.Current!.TenantId);
    _jobs.Enqueue<SendTodoSummaryEmailJob>(j =>
        j.RunAsync(tenantId, _users.Email!));

    return Ok();
}
```

### Step 6: Scheduled Jobs

```csharp
// In Program.cs after app.Build()
app.Services.GetRequiredService<IRecurringJobManager>().AddOrUpdate(
    "daily-summary",
    Cron.Daily(9),  // 9 AM every day
    (SendTodoSummaryEmailJob j) => j.SendToAllTenantsAsync());
```

The `SendToAllTenantsAsync` method iterates all tenants, enqueuing a job for each. This is the canonical pattern for "do X for every tenant."

## 3.6 Rate Limiting per Tenant

Without rate limiting, one tenant's runaway script degrades service for everyone. .NET 7+ has built-in rate limiting.

### Configure

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("tenant", httpContext =>
    {
        var accessor = httpContext.RequestServices.GetRequiredService<ITenantContextAccessor>();
        var tenant = accessor.Current;
        if (tenant is null) return RateLimitPartition.GetNoLimiter("anonymous");

        var plan = tenant.Plan ?? "free";
        return plan switch
        {
            "free" => RateLimitPartition.GetTokenBucketLimiter(
                $"free:{tenant.TenantId}", _ => new TokenBucketRateLimiterOptions
                {
                    TokenLimit = 10,
                    TokensPerPeriod = 10,
                    ReplenishmentPeriod = TimeSpan.FromSeconds(1)
                }),
            "starter" => RateLimitPartition.GetTokenBucketLimiter(
                $"starter:{tenant.TenantId}", _ => new TokenBucketRateLimiterOptions
                {
                    TokenLimit = 50,
                    TokensPerPeriod = 50,
                    ReplenishmentPeriod = TimeSpan.FromSeconds(1)
                }),
            "pro" => RateLimitPartition.GetTokenBucketLimiter(
                $"pro:{tenant.TenantId}", _ => new TokenBucketRateLimiterOptions
                {
                    TokenLimit = 200,
                    TokensPerPeriod = 200,
                    ReplenishmentPeriod = TimeSpan.FromSeconds(1)
                }),
            "enterprise" => RateLimitPartition.GetConcurrencyLimiter(
                $"ent:{tenant.TenantId}", _ => new ConcurrencyLimiterOptions
                {
                    PermitLimit = 50,
                    QueueLimit = 100
                }),
            _ => RateLimitPartition.GetNoLimiter(tenant.TenantId)
        };
    });

    options.OnRejected = async (ctx, ct) =>
    {
        ctx.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        ctx.HttpContext.Response.Headers["Retry-After"] = "1";
        await ctx.HttpContext.Response.WriteAsJsonAsync(new
        {
            error = "Rate limit exceeded. Upgrade your plan for higher limits."
        }, ct);
    };
});

var app = builder.Build();
app.UseRateLimiter();
app.MapControllers();  // Route incoming requests to controllers
```

### Apply to Endpoints

```csharp
// In TodosController — the [EnableRateLimiting] attribute replaces
// .RequireRateLimiting("tenant")  (requires using Microsoft.AspNetCore.RateLimiting;)
[EnableRateLimiting("tenant")]
[HttpGet]
public IActionResult GetAll() { /* endpoint logic unchanged */ }
```

### Distributed Rate Limiting

For multi-server deployments, in-process rate limiting is insufficient (each server has its own counter). Use Redis:

```csharp
public sealed class RedisRateLimiter
{
    private readonly IDatabase _redis;

    public async Task<bool> TryAcquireAsync(
        string key, int limit, TimeSpan window, CancellationToken ct)
    {
        var now = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
        var member = $"{now}:{Guid.NewGuid()}";

        var tran = _redis.CreateTransaction();
        _ = tran.SortedSetAddAsync(key, member, now);
        _ = tran.SortedSetRemoveRangeByScoreAsync(key, 0, now - (long)window.TotalMilliseconds);
        var countTask = tran.SortedSetLengthAsync(key);
        _ = tran.KeyExpireAsync(key, window);
        await tran.ExecuteAsync();

        return await countTask < limit;
    }
}
```

## 3.7 Observability: Logging, Metrics, Tracing

In production, you need to know what's happening. Every log, metric, and trace must include the tenant ID.

### Structured Logging with Serilog

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Enrichers.Environment
```

```csharp
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.FromLogContext()
    .Enrich.WithMachineName()
    .WriteTo.Async(a => a.Console(new RenderedCompactJsonFormatter())));
```

Add a middleware to enrich logs with tenant info:

```csharp
app.UseSerilogRequestLogging();
app.Use(async (ctx, next) =>
{
    var accessor = ctx.RequestServices.GetRequiredService<ITenantContextAccessor>();
    var tenant = accessor.Current;
    if (tenant is not null)
    {
        using (LogContext.PushProperty("TenantId", tenant.TenantId))
        using (LogContext.PushProperty("TenantPlan", tenant.Plan))
        {
            await next();
        }
    }
    else
    {
        await next();
    }
});
```

Every log line now includes `TenantId` and `TenantPlan`, which you can filter on in your log aggregator (Kibana, Datadog, Grafana Loki).

### OpenTelemetry Tracing

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.EntityFrameworkCore
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("SaaSDotNet"))
    .WithTracing(tp => tp
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddSource("SaaSDotNet")
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://otel-collector:4317")))
    .WithMetrics(mp => mp
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
```

Add tenant to spans:

```csharp
public sealed class TenantActivityEnricher
{
    public void Enrich(Activity activity, HttpContext ctx)
    {
        var accessor = ctx.RequestServices.GetRequiredService<ITenantContextAccessor>();
        var tenant = accessor.Current;
        if (tenant is not null)
        {
            activity.SetTag("tenant.id", tenant.TenantId);
            activity.SetTag("tenant.plan", tenant.Plan);
        }
    }
}
```

### Custom Metrics

```csharp
public sealed class TenantMetrics
{
    private readonly Counter<long> _apiCalls;
    private readonly Histogram<double> _requestDuration;
    private readonly Counter<long> _todosCreated;

    public TenantMetrics(IMeterFactory factory)
    {
        var meter = factory.Create("SaaSDotNet");
        _apiCalls = meter.CreateCounter<long>("api_calls_total");
        _requestDuration = meter.CreateHistogram<double>("request_duration_seconds");
        _todosCreated = meter.CreateCounter<long>("todos_created_total");
    }

    public void RecordApiCall(string tenantId, string endpoint, double durationSeconds)
    {
        _apiCalls.Add(1, new("tenant_id", tenantId), new("endpoint", endpoint));
        _requestDuration.Record(durationSeconds, new("tenant_id", tenantId));
    }

    public void RecordTodoCreated(string tenantId, string plan)
    {
        _todosCreated.Add(1, new("tenant_id", tenantId), new("plan", plan));
    }
}
```

Use these in middleware to track every request.

## 3.8 Audit Logging

For compliance (SOC 2, HIPAA, GDPR), you need to know who did what, when, on whose data.

### Schema

```sql
CREATE TABLE AuditLogs (
    Id BIGINT IDENTITY PRIMARY KEY,
    TenantId NVARCHAR(64) NOT NULL,
    ActorUserId NVARCHAR(64) NULL,
    ActorEmail NVARCHAR(256) NULL,
    Action NVARCHAR(64) NOT NULL,
    EntityType NVARCHAR(64) NOT NULL,
    EntityId NVARCHAR(128) NULL,
    Changes NVARCHAR(MAX) NULL,
    IpAddress NVARCHAR(64) NULL,
    Timestamp DATETIME2 NOT NULL DEFAULT(SYSUTCDATETIME())
);

CREATE INDEX IX_AuditLogs_Tenant_Timestamp ON AuditLogs (TenantId, Timestamp DESC);
```

### SaveChanges Interceptor

```csharp
public sealed class AuditInterceptor : SaveChangesInterceptor
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ICurrentUserService _users;

    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result, CancellationToken ct = default)
    {
        var ctx = eventData.Context;
        if (ctx is null) return base.SavingChangesAsync(eventData, result, ct);

        var tenantId = _tenants.Current?.TenantId;
        var userId = _users.Id;
        var email = _users.Email;

        foreach (var entry in ctx.ChangeTracker.Entries())
        {
            if (entry.State is not (EntityState.Added or EntityState.Modified or EntityState.Deleted))
                continue;

            var audit = new AuditLog
            {
                TenantId = tenantId ?? "",
                ActorUserId = userId,
                ActorEmail = email,
                Action = entry.State.ToString().ToLowerInvariant(),
                EntityType = entry.Entity.GetType().Name,
                EntityId = entry.Properties.FirstOrDefault(p => p.Metadata.Name == "Id")?.CurrentValue?.ToString(),
                Changes = BuildChanges(entry),
                IpAddress = _users.IpAddress,
                Timestamp = DateTime.UtcNow
            };
            ctx.Add(audit);
        }

        return base.SavingChangesAsync(eventData, result, ct);
    }

    private static string BuildChanges(EntityEntry entry)
    {
        var changes = new Dictionary<string, object?>();
        foreach (var prop in entry.Properties)
        {
            if (prop.Metadata.IsPrimaryKey()) continue;
            if (entry.State == EntityState.Added)
                changes[prop.Metadata.Name] = prop.CurrentValue;
            else if (entry.State == EntityState.Modified && prop.IsModified)
                changes[prop.Metadata.Name] = new { before = prop.OriginalValue, after = prop.CurrentValue };
            else if (entry.State == EntityState.Deleted)
                changes[prop.Metadata.Name] = prop.OriginalValue;
        }
        return System.Text.Json.JsonSerializer.Serialize(changes);
    }
}
```

Register it:

```csharp
builder.Services.AddSingleton<AuditInterceptor>();
builder.Services.AddDbContext<AppDbContext>((sp, options) =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default"))
           .AddInterceptors(sp.GetRequiredService<AuditInterceptor>());
});
```

## 3.9 File Storage Isolation

For file uploads (avatars, attachments), use Azure Blob Storage or AWS S3 with tenant-prefixed paths.

### Step 1: Install

```bash
dotnet add package Azure.Storage.Blobs
```

### Step 2: Configure

```csharp
// Storage/TenantStorageService.cs
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using Azure.Storage.Sas;
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Storage;

public sealed class TenantStorageService
{
    private readonly BlobServiceClient _blob;
    private readonly ITenantContextAccessor _tenants;

    public TenantStorageService(BlobServiceClient blob, ITenantContextAccessor tenants)
    {
        _blob = blob; _tenants = tenants;
    }

    public async Task<Uri> UploadAsync(string fileName, Stream content, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var container = _blob.GetBlobContainerClient("uploads");
        var path = $"tenant-{tenantId}/{Guid.NewGuid():N}/{fileName}";
        var blob = container.GetBlobClient(path);
        await blob.UploadAsync(content, ct);
        return blob.Uri;
    }

    public async Task<Stream> DownloadAsync(string path, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var expectedPrefix = $"tenant-{tenantId}/";
        if (!path.StartsWith(expectedPrefix, StringComparison.OrdinalIgnoreCase))
            throw new UnauthorizedAccessException("Cross-tenant file access");

        var container = _blob.GetBlobContainerClient("uploads");
        var blob = container.GetBlobClient(path);
        var info = await blob.DownloadStreamingAsync(cancellationToken: ct);
        return info.Value.Content;
    }

    public Uri GenerateSasUrl(string path, TimeSpan ttl)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var expectedPrefix = $"tenant-{tenantId}/";
        if (!path.StartsWith(expectedPrefix, StringComparison.OrdinalIgnoreCase))
            throw new UnauthorizedAccessException("Cross-tenant SAS request");

        var container = _blob.GetBlobContainerClient("uploads");
        var blob = container.GetBlobClient(path);
        var sas = blob.GenerateSasUri(new BlobSasBuilder
        {
            BlobContainerName = "uploads",
            BlobName = path,
            Resource = "b",
            ExpiresOn = DateTimeOffset.UtcNow.Add(ttl)
        }.SetPermissions(BlobSasPermissions.Read));
        return sas;
    }
}
```

### Step 3: Upload Endpoint

```csharp
// Controllers/FilesController.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using SaaSDotNet.Storage;

[ApiController]
[Route("files")]
public class FilesController : ControllerBase
{
    private readonly TenantStorageService _storage;

    public FilesController(TenantStorageService storage) => _storage = storage;

    [HttpPost]
    [Authorize]  // Replaces .RequireAuthorization()
    public async Task<IActionResult> Upload(IFormFile file)
    {
        using var stream = file.OpenReadStream();
        var url = await _storage.UploadAsync(file.FileName, stream);
        return Ok(new { url });
    }
}
```

> **Controller note:** Minimal APIs enforce antiforgery on `IFormFile` endpoints by default (hence the original `.DisableAntiforgery()` call). `[ApiController]` controller actions do **not** enforce antiforgery tokens automatically, so no `.DisableAntiforgery()` equivalent is needed here.

## 3.10 Stage 3 Summary

You've added:

- Plan definitions and limit enforcement.
- Stripe billing (checkout, webhooks, customer portal).
- Feature flags with per-tenant and per-plan gating.
- Redis caching with tenant-prefixed keys.
- Hangfire background jobs with tenant context capture.
- Per-tenant rate limiting (in-process and Redis-based).
- Structured logging with Serilog and tenant enrichment.
- OpenTelemetry tracing with tenant attributes.
- Custom metrics with tenant labels.
- Audit logging via SaveChanges interceptor.
- File storage with tenant-prefixed paths.

You now have a **paid, production-grade SaaS**. You can launch this and onboard paying customers.

**What's still missing:**
- Database-per-tenant for premium isolation.
- Sharding for scale.
- SSO for enterprise customers.
- Per-tenant encryption keys.
- Custom domains.
- Multi-region deployment.

These are enterprise patterns. We'll cover them in Stage 4.

---

# Stage 4: Senior SaaS Engineer — Enterprise Patterns

> **Goal:** Master the patterns enterprise customers demand: database-per-tenant, sharding at scale, SSO, per-tenant encryption, custom domains, GDPR compliance. By the end of this stage, you can sell to Fortune 500 customers.

## 4.1 Database-per-Tenant Pattern

In Stage 2, we used a shared database with tenant discriminator. This works for most SaaS, but some customers demand **physical isolation**: their data in their own database. This is essential for:

- **Regulated industries** (healthcare, finance, government) where regulations require isolation.
- **Enterprise customers** who pay a premium and demand it.
- **Per-tenant customization** (different schema, different indexes, different stored procedures).
- **Per-tenant backup/restore** without affecting other tenants.

### The Architecture

```
                          ┌────────────────────┐
                          │   Shared App Tier   │
                          │  (one app instance) │
                          └──────────┬──────────┘
                                     │
                ┌────────────────────┼────────────────────┐
                │                    │                    │
       ┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐
       │  DB for Acme    │  │  DB for Globex  │  │  DB for Initech │
       │  tenant-acme    │  │  tenant-globex  │  │  tenant-initech │
       └─────────────────┘  └─────────────────┘  └─────────────────┘
```

The app routes database connections based on the current tenant.

### Step 1: Tenant Connection Resolver

```csharp
// Persistence/ITenantConnectionResolver.cs
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Persistence;

public interface ITenantConnectionResolver
{
    string GetConnectionString(string tenantId);
}

public sealed class TenantConnectionResolver : ITenantConnectionResolver
{
    private readonly ITenantStore _tenants;
    private readonly IConfiguration _config;

    public TenantConnectionResolver(ITenantStore tenants, IConfiguration config)
    {
        _tenants = tenants; _config = config;
    }

    public string GetConnectionString(string tenantId)
    {
        var tenant = _tenants.GetByIdAsync(tenantId, CancellationToken.None)
            .GetAwaiter().GetResult()
            ?? throw new InvalidOperationException($"Tenant {tenantId} not found");

        // Option 1: Connection string stored per-tenant
        if (!string.IsNullOrEmpty(tenant.ConnectionString))
            return tenant.ConnectionString;

        // Option 2: Derived from template
        var template = _config.GetConnectionString("TenantTemplate")!;
        return template
            .Replace("{slug}", tenant.Id)
            .Replace("{region}", "eastus");
    }
}
```

Add `ConnectionString` to the Tenant model:

```csharp
public class Tenant
{
    // ... existing fields
    public string? ConnectionString { get; set; }  // Only set for DB-per-tenant
}
```

### Step 2: Tenant DbContext Factory

EF Core 8+ supports `IDbContextFactory<T>`, the correct abstraction for multi-database scenarios:

```csharp
// Persistence/TenantDbContextFactory.cs
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Tenancy;

namespace SaaSDotNet.Persistence;

public sealed class TenantDbContextFactory : IDbContextFactory<AppDbContext>
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ITenantConnectionResolver _connections;
    private readonly IServiceProvider _services;
    private readonly ConcurrentDictionary<string, DbContextOptions<AppDbContext>> _cache = new();

    public TenantDbContextFactory(
        ITenantContextAccessor tenants,
        ITenantConnectionResolver connections,
        IServiceProvider services)
    {
        _tenants = tenants; _connections = connections; _services = services;
    }

    public AppDbContext CreateDbContext()
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant context");

        var connStr = _connections.GetConnectionString(tenantId);
        var options = _cache.GetOrAdd(connStr, cs =>
        {
            var builder = new DbContextOptionsBuilder<AppDbContext>();
            builder.UseSqlServer(cs);
            return builder.Options;
        });

        return ActivatorUtilities.CreateInstance<AppDbContext>(_services, options);
    }
}
```

### Step 3: Modify AppDbContext to Be Tenant-Aware

When using `IDbContextFactory`, the `AppDbContext` shouldn't have global query filters (since each DB holds only one tenant's data, no filter is needed). But it still needs the tenant accessor for other purposes.

```csharp
public class AppDbContext : DbContext
{
    private readonly ITenantContextAccessor _tenantAccessor;

    public AppDbContext(
        DbContextOptions<AppDbContext> options,
        ITenantContextAccessor tenantAccessor) : base(options)
    {
        _tenantAccessor = tenantAccessor;
    }

    // ... DbSets and OnModelCreating (without global query filter)
}
```

### Step 4: Register the Factory

```csharp
builder.Services.AddScoped<ITenantConnectionResolver, TenantConnectionResolver>();
builder.Services.AddScoped<IDbContextFactory<AppDbContext>, TenantDbContextFactory>();
```

### Step 5: Use It in Endpoints

```csharp
// Controllers/TodosController.cs — constructor injects
// IDbContextFactory<AppDbContext> instead of AppDbContext
[HttpGet]
public async Task<IActionResult> GetAll()
{
    await using var db = _factory.CreateDbContext();
    var todos = await db.Todos.ToListAsync();
    return Ok(todos);
}
```

### Step 6: Migrations Across All Tenant Databases

The biggest operational challenge: schema changes must be applied to every tenant database.

```csharp
// Persistence/TenantMigrationService.cs
public sealed class TenantMigrationService
{
    private readonly ITenantStore _tenants;
    private readonly ITenantConnectionResolver _connections;
    private readonly ILogger<TenantMigrationService> _log;

    public async Task MigrateAllAsync(CancellationToken ct)
    {
        var tenants = await _tenants.GetAllAsync(ct);
        var sem = new SemaphoreSlim(10);  // Limit to 10 concurrent

        await Parallel.ForEachAsync(tenants, new ParallelOptions
        {
            MaxDegreeOfParallelism = 10,
            CancellationToken = ct
        }, async (tenant, ct2) =>
        {
            await sem.WaitAsync(ct2);
            try
            {
                var connStr = _connections.GetConnectionString(tenant.Id);
                var options = new DbContextOptionsBuilder<AppDbContext>()
                    .UseSqlServer(connStr)
                    .Options;
                await using var db = new AppDbContext(options, null!);
                await db.Database.MigrateAsync(ct2);
                _log.LogInformation("Migrated tenant {Tenant}", tenant.Id);
            }
            catch (Exception ex)
            {
                _log.LogError(ex, "Migration failed for tenant {Tenant}", tenant.Id);
            }
            finally
            {
                sem.Release();
            }
        });
    }
}
```

Run this as a CLI tool or a one-off background job on deploy.

### Connection Pool Considerations

Each unique connection string creates a separate ADO.NET connection pool. With 1000 tenants, you have 1000 pools, each consuming memory. Mitigate with:

```
Max Pool Size=10;Connection Timeout=5;Pooling=true;Load Balance Timeout=30
```

For very large tenant counts, use a connection broker (pgBouncer for PostgreSQL). SQL Server has limited equivalent options.

## 4.2 Hybrid Tenancy Model

The hybrid model combines shared infrastructure for most tenants with dedicated infrastructure for premium tenants. This is what Salesforce, Atlassian, and GitHub Enterprise use.

### Architecture

```
                    ┌────────────────────────────┐
                    │       Load Balancer          │
                    │  (routes by tenant tier)     │
                    └──────────┬────────────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
       ┌────────▼─────┐  ┌─────▼──────┐  ┌────▼──────────┐
       │ Shared Pool  │  │ Shared Pool│  │  Silo Pool    │
       │ (SMB tier)   │  │ (Mid tier) │  │ (Enterprise)  │
       │ shared DB    │  │ shared DB  │  │ per-tenant DB │
       └──────────────┘  └────────────┘  └────────────────┘
```

### Routing Logic

At request time, after resolving the tenant, decide which infrastructure to use:

```csharp
public sealed class HybridDbContextFactory
{
    private readonly ITenantContextAccessor _tenants;
    private readonly AppDbContext _sharedContext;  // Injected scoped
    private readonly IDbContextFactory<AppDbContext> _siloFactory;

    public AppDbContext CreateDbContext()
    {
        var tenant = _tenants.Current
            ?? throw new InvalidOperationException("No tenant context");

        return tenant.Plan switch
        {
            "free" or "starter" or "pro" => _sharedContext,  // Use shared
            "enterprise" => _siloFactory.CreateDbContext(),  // Use silo
            _ => _sharedContext
        };
    }
}
```

The shared context still uses global query filters for tenant isolation. The silo context doesn't need them (each silo DB holds one tenant's data).

### Tier Migration Workflow

When a tenant upgrades from shared to enterprise, you must migrate their data from the shared DB to a silo DB:

1. **Provision the new database.**
2. **Run migrations on the new database.**
3. **Mark the tenant as `Migrating`** (block writes).
4. **Copy the tenant's rows from shared DB to silo DB.**
5. **Verify counts and checksums.**
6. **Update the tenant's `ConnectionString` and `Plan`** in the master registry.
7. **Drain requests to the shared DB** for this tenant.
8. **Delete the tenant's rows from the shared DB.**
9. **Mark the tenant as `Active`.**

This must be idempotent and reversible up to step 8. Run it during a low-traffic window or with the tenant in read-only mode.

## 4.3 Database Sharding

When you outgrow a single database (typically at 5,000–50,000 tenants on shared infra), **shard** by tenant ID. Each shard holds a subset of tenants.

### Sharding Strategies

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| **Hash-based** | `shardId = hash(tenantId) % numShards` | Even distribution | Adding shards requires rehashing |
| **Range-based** | `shardId = tenantId[0..3]` (first chars) | Easy to add shards | Uneven distribution possible |
| **Directory-based** | `TenantShards` table maps tenant → shard | Full control; can move tenants | Lookup overhead (cached) |

Directory-based is most flexible. Let's implement it.

### Step 1: Shard Registry

```sql
CREATE TABLE TenantShards (
    TenantId NVARCHAR(64) NOT NULL PRIMARY KEY,
    ShardId INT NOT NULL,
    MigratedAt DATETIME2 NOT NULL
);

CREATE TABLE Shards (
    Id INT NOT NULL PRIMARY KEY,
    ConnectionString NVARCHAR(1024) NOT NULL,
    Region NVARCHAR(32) NOT NULL,
    CreatedAt DATETIME2 NOT NULL
);
```

### Step 2: Shard Router

```csharp
// Sharding/ShardRouter.cs
public sealed class ShardRouter
{
    private readonly ITenantShardRepository _shards;
    private readonly ConcurrentDictionary<string, string> _cache = new();

    public async Task<string> GetConnectionStringAsync(string tenantId, CancellationToken ct)
    {
        if (_cache.TryGetValue(tenantId, out var cached)) return cached;

        var shardId = await _shards.GetShardIdAsync(tenantId, ct);
        var connStr = await _shards.GetShardConnectionStringAsync(shardId, ct);
        _cache[tenantId] = connStr;
        return connStr;
    }
}
```

### Step 3: Sharded DbContext Factory

```csharp
public sealed class ShardedDbContextFactory
{
    private readonly ShardRouter _router;
    private readonly ConcurrentDictionary<string, DbContextOptions<AppDbContext>> _options = new();

    public async Task<AppDbContext> CreateAsync(string tenantId, CancellationToken ct)
    {
        var connStr = await _router.GetConnectionStringAsync(tenantId, ct);
        var options = _options.GetOrAdd(connStr, cs => new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(cs)
            .Options);
        return new AppDbContext(options, null!);
    }
}
```

### Step 4: Cross-Shard Queries

For admin dashboards spanning all tenants, federated queries are slow. The right answer at scale: **ETL to a data warehouse** (Snowflake, BigQuery, Azure Synapse). Periodically copy shard data to the warehouse; query the warehouse for analytics.

## 4.4 SSO with SAML and OIDC

Enterprise customers expect Single Sign-On. Their users log in with their company's identity provider (Active Directory, Okta, Google Workspace), not with passwords you store.

### SAML SSO

SAML is the older SSO protocol, still common in enterprise. .NET libraries:

- **SustainsYS.Saml2** — open-source, widely used.
- **ComponentPro.SAML** — commercial, more features.

```bash
dotnet add package Sustainsys.Saml2.AspNetCore2
```

### Step 1: Configure SAML per Tenant

Each tenant has their own IdP. Store SAML metadata per tenant:

```csharp
public sealed class SsoConfig
{
    public string IdpEntityId { get; set; } = "";
    public string IdpMetadataUrl { get; set; } = "";
    public string SpEntityId { get; set; } = "";
    public string? Certificate { get; set; }
    public string? PrivateKey { get; set; }
}

public class Tenant
{
    // ... existing
    public SsoConfig? Sso { get; set; }
}
```

### Step 2: SAML Authentication Endpoint

```csharp
// Controllers/SsoController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Auth;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;

[ApiController]
[Route("sso/{tenantId}")]
public class SsoController : ControllerBase
{
    private readonly ITenantStore _tenants;
    private readonly JwtService _jwt;
    private readonly AppDbContext _db;

    public SsoController(ITenantStore tenants, JwtService jwt, AppDbContext db)
    {
        _tenants = tenants; _jwt = jwt; _db = db;
    }

    [HttpGet("login")]
    public async Task<IActionResult> Login(string tenantId)
    {
        var tenant = await _tenants.GetByIdAsync(tenantId);
        if (tenant?.Sso is null) return NotFound("SSO not configured");

        // Redirect to the tenant's IdP
        var redirectUrl = $"https://{tenant.Sso.IdpMetadataUrl}?tenant={tenantId}";
        return Redirect(redirectUrl);
    }

    [HttpPost("acs")]
    public async Task<IActionResult> Acs(string tenantId)
    {
        var tenant = await _tenants.GetByIdAsync(tenantId);
        if (tenant?.Sso is null) return NotFound();

        // Parse SAML response, verify signature
        var samlResponse = await ParseSamlResponseAsync(Request.Body, tenant.Sso);
        if (!samlResponse.IsValid) return Unauthorized();

        var email = samlResponse.GetClaim("email");
        var externalId = samlResponse.GetClaim("subject");

        // Find or create user
        var user = await _db.Users.IgnoreQueryFilters()
            .FirstOrDefaultAsync(u => u.TenantId == tenantId && u.ExternalId == externalId);
        if (user is null)
        {
            user = new User
            {
                Id = Guid.NewGuid().ToString(),
                Email = email,
                TenantId = tenantId,
                ExternalId = externalId,
                Role = "member"
            };
            _db.Users.Add(user);
            await _db.SaveChangesAsync();
        }

        // Issue JWT
        var token = _jwt.Issue(user, tenant, RolePermissions.Map[user.Role]);
        return Redirect($"/sso/callback?token={token}");
    }
}
```

### OIDC SSO

OpenID Connect is the modern SSO protocol. Most cloud IdPs (Entra ID, Auth0, Okta) support it.

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(options =>
{
    // These values come from the tenant's SsoConfig at runtime
    options.Authority = "https://login.microsoftonline.com/{tenant-guid}/v2.0";
    options.ClientId = "your-app-client-id";
    options.ClientSecret = builder.Configuration["Auth:ClientSecret"]!;
    options.ResponseType = "code";
    options.UsePkce = true;
    options.SaveTokens = true;
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");

    options.Events = new OpenIdConnectEvents
    {
        OnRedirectToIdentityProvider = ctx =>
        {
            // Dynamically set the authority based on the current tenant
            var accessor = ctx.HttpContext.RequestServices
                .GetRequiredService<ITenantContextAccessor>();
            var tenant = accessor.Current;
            if (tenant?.Sso is not null)
            {
                ctx.Options.Authority = tenant.Sso.IdpMetadataUrl;
                ctx.Options.ClientId = tenant.Sso.SpEntityId;
            }
            return Task.CompletedTask;
        },
        OnTokenValidated = ctx =>
        {
            // Populate TenantContext
            var accessor = ctx.HttpContext.RequestServices
                .GetRequiredService<ITenantContextAccessor>();
            var tenantId = ctx.Principal?.FindFirst("tenant_id")?.Value;
            if (tenantId is not null)
            {
                var store = ctx.HttpContext.RequestServices
                    .GetRequiredService<ITenantStore>();
                var info = store.GetByIdAsync(tenantId, CancellationToken.None)
                    .GetAwaiter().GetResult();
                if (info is not null)
                    accessor.Current = new TenantContext(info.Id, info.Name, info.Plan);
            }
            return Task.CompletedTask;
        }
    };
});
```

## 4.5 Per-Tenant Encryption Keys

For maximum isolation, use a separate encryption key per tenant. If tenant A's key is compromised, tenant B's data is still safe.

### Architecture

```
┌──────────────────────────────────────────────┐
│  Azure Key Vault (or AWS KMS)                │
│                                              │
│  ├── Master Key (kept in HSM)                │
│  │                                           │
│  └── DEK per tenant                          │
│      ├── DEK-acme (encrypted by Master Key)  │
│      ├── DEK-globex (encrypted by Master Key)│
│      └── DEK-initech (encrypted by Master Key)│
└──────────────────────────────────────────────┘
              ▲
              │ decrypt on demand
              │
┌─────────────┴────────────────────────────────┐
│  Application                                  │
│  - On request, load tenant's DEK              │
│  - Use DEK to encrypt/decrypt sensitive data  │
└───────────────────────────────────────────────┘
```

### Implementation

```csharp
// Security/ITenantKeyProvider.cs
using Azure.Security.KeyVault.Secrets;

namespace SaaSDotNet.Security;

public interface ITenantKeyProvider
{
    Task<byte[]> GetTenantKeyAsync(string tenantId, CancellationToken ct);
}

public sealed class KeyVaultTenantKeyProvider : ITenantKeyProvider
{
    private readonly SecretClient _client;
    private readonly IMemoryCache _cache;

    public KeyVaultTenantKeyProvider(SecretClient client, IMemoryCache cache)
    {
        _client = client; _cache = cache;
    }

    public async Task<byte[]> GetTenantKeyAsync(string tenantId, CancellationToken ct)
    {
        // Cache the decrypted key for the request lifetime (5 minutes)
        return await _cache.GetOrCreateAsync($"dek:{tenantId}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            var keyName = $"tenant-dek-{tenantId}";
            var secret = await _client.GetSecretAsync(keyName, cancellationToken: ct);
            return Convert.FromBase64String(secret.Value.Value);
        })!;
    }
}
```

### Encryption Service

```csharp
// Security/TenantEncryptionService.cs
public sealed class TenantEncryptionService
{
    private readonly ITenantKeyProvider _keys;
    private readonly ITenantContextAccessor _tenants;

    public TenantEncryptionService(ITenantKeyProvider keys, ITenantContextAccessor tenants)
    {
        _keys = keys; _tenants = tenants;
    }

    public async Task<byte[]> EncryptAsync(byte[] plaintext, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var key = await _keys.GetTenantKeyAsync(tenantId, ct);

        using var aes = Aes.Create();
        aes.Key = key;
        aes.GenerateIV();
        using var encryptor = aes.CreateEncryptor();
        var ciphertext = encryptor.TransformFinalBlock(plaintext, 0, plaintext.Length);
        return aes.IV.Concat(ciphertext).ToArray();
    }

    public async Task<byte[]> DecryptAsync(byte[] ciphertextWithIv, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.TenantId
            ?? throw new InvalidOperationException("No tenant");
        var key = await _keys.GetTenantKeyAsync(tenantId, ct);

        var iv = ciphertextWithIv[..16];
        var ciphertext = ciphertextWithIv[16..];

        using var aes = Aes.Create();
        aes.Key = key;
        aes.IV = iv;
        using var decryptor = aes.CreateDecryptor();
        return decryptor.TransformFinalBlock(ciphertext, 0, ciphertext.Length);
    }
}
```

### Key Rotation

Rotate keys annually or after a security incident:

1. Generate a new key for the tenant in the Key Vault.
2. Re-encrypt all of the tenant's data with the new key (background job).
3. Mark the old key as deprecated but don't delete it (needed for old backups).
4. After all data is re-encrypted, delete the old key.

This is expensive; only do it for high-security tenants.

### Bring Your Own Key (BYOK)

For enterprise customers in regulated industries, allow them to provide their own key. The customer retains control; if they revoke the key, their data becomes unreadable (even by you).

## 4.6 Custom Domains

Enterprise customers want `app.acme.com` instead of `acme.yourapp.com`. Let's implement this.

### The Flow

1. **Tenant registers custom domain** in the app.
2. **App generates verification token** (TXT record).
3. **Tenant adds TXT record** to their DNS.
4. **App verifies** the TXT record and marks the domain as verified.
5. **Tenant adds CNAME**: `app.acme.com → acme.yourapp.com`.
6. **App provisions SSL certificate** (Let's Encrypt or Azure App Service Managed Certificates).
7. **App's tenant resolver** matches `app.acme.com` → tenant `acme`.

### Step 1: Update Tenant Model

```csharp
public class Tenant
{
    // ... existing
    public string? CustomDomain { get; set; }
    public string? CustomDomainVerificationToken { get; set; }
    public DateTime? CustomDomainVerifiedAt { get; set; }
}
```

### Step 2: Domain Verification

```csharp
// Controllers/SettingsController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;

[ApiController]
[Route("settings")]
public class SettingsController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _ta;
    private readonly IDnsService _dns;

    public SettingsController(AppDbContext db, ITenantContextAccessor ta, IDnsService dns)
    {
        _db = db; _ta = ta; _dns = dns;
    }

    [HttpPost("domain")]
    public async Task<IActionResult> SetDomain(DomainRequest req)
    {
        var tenant = await _db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.Id == _ta.Current!.TenantId);
        if (tenant is null) return NotFound();

        // Check no other tenant owns this domain
        var existing = await _db.Tenants.IgnoreQueryFilters()
            .AnyAsync(t => t.CustomDomain == req.Domain && t.Id != tenant.Id);
        if (existing) return Conflict("Domain already in use");

        tenant.CustomDomain = req.Domain;
        tenant.CustomDomainVerificationToken = Guid.NewGuid().ToString("N");
        tenant.CustomDomainVerifiedAt = null;
        await _db.SaveChangesAsync();

        return Ok(new
        {
            instructions = new
            {
                txtRecordName = $"_saas-verify.{req.Domain}",
                txtRecordValue = tenant.CustomDomainVerificationToken,
                cnameName = req.Domain,
                cnameValue = $"{tenant.Id}.yourapp.com"
            }
        });
    }

    [HttpPost("domain/verify")]
    public async Task<IActionResult> VerifyDomain()
    {
        var tenant = await _db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.Id == _ta.Current!.TenantId);
        if (tenant?.CustomDomain is null || tenant.CustomDomainVerificationToken is null)
            return BadRequest("No pending domain");

        var txtRecords = await _dns.GetTxtRecordsAsync($"_saas-verify.{tenant.CustomDomain}");
        if (txtRecords.Contains(tenant.CustomDomainVerificationToken))
        {
            tenant.CustomDomainVerifiedAt = DateTime.UtcNow;
            await _db.SaveChangesAsync();
            return Ok(new { verified = true });
        }

        return Ok(new { verified = false, message = "TXT record not found yet" });
    }
}
```

### Step 3: SSL Certificate Provisioning

For Let's Encrypt (using the ACME protocol):

```csharp
// Certificates/LetsEncryptService.cs
public sealed class LetsEncryptService
{
    public async Task ProvisionCertificateAsync(string domain, CancellationToken ct)
    {
        // Use Certes library or a service like Let's Encrypt via Azure Functions
        // 1. Generate CSR
        // 2. Order certificate via ACME
        // 3. Verify domain ownership (HTTP challenge)
        // 4. Download certificate
        // 5. Upload to Azure App Service or Key Vault
    }
}
```

For Azure App Service, use **Managed Certificates** (free, auto-renewing):

```bash
az webapp config ssl bind \
  --resource-group my-group \
  --name saas-dotnet-app \
  --certificate-thumbprint <thumbprint> \
  --ssl-type SNI
```

### Step 4: Update Tenant Resolver

```csharp
public async Task InvokeAsync(HttpContext ctx, ITenantStore store, ITenantContextAccessor accessor)
{
    var host = ctx.Request.Host.Host;

    // Try custom domain first
    if (!host.EndsWith("yourapp.com", StringComparison.OrdinalIgnoreCase))
    {
        var byDomain = await store.GetByCustomDomainAsync(host, ctx.RequestAborted);
        if (byDomain is not null)
        {
            accessor.Current = new TenantContext(byDomain.Id, byDomain.Name, byDomain.Plan);
            await _next(ctx);
            return;
        }
    }

    // Fall back to subdomain
    var subdomain = ExtractSubdomain(host, "yourapp.com");
    if (subdomain is not null)
    {
        var info = await store.GetByIdAsync(subdomain, ctx.RequestAborted);
        if (info is not null)
            accessor.Current = new TenantContext(info.Id, info.Name, info.Plan);
    }

    await _next(ctx);
}
```

## 4.7 GDPR Compliance

GDPR (General Data Protection Regulation) requires:

- **Right to access:** Users can request all their data.
- **Right to rectification:** Users can correct inaccurate data.
- **Right to erasure:** Users can request deletion.
- **Right to portability:** Users can export their data in a machine-readable format.
- **Data breach notification:** Report breaches within 72 hours.

### Right to Erasure

When a user requests deletion, you must delete **all** their data, including:

- Their user record.
- Their content (todos, files, audit logs).
- Their entries in third-party systems (Stripe, Mailchimp, analytics).

This is harder than it sounds because:

- Audit logs may need to retain a record of the action (for compliance) but must be anonymized.
- Backups cannot be selectively edited; you must document a retention policy.
- Third-party integrations may have their own data stores.

### Multi-Step Deletion Workflow

```csharp
public sealed class GdprDeletionService
{
    public async Task<Result> RequestDeletionAsync(string userId, CancellationToken ct)
    {
        // 1. Mark user as PendingDeletion
        var user = await _db.Users.FindAsync(userId);
        if (user is null) return Result.Fail("User not found");
        user.DeletionRequestedAt = DateTime.UtcNow;
        user.Status = UserStatus.PendingDeletion;
        await _db.SaveChangesAsync(ct);

        // 2. Queue deletion jobs for each system
        await _jobs.Enqueue<AnonymizeUserDataJob>(j => j.RunAsync(userId));
        await _jobs.Enqueue<DeleteFromStripeJob>(j => j.RunAsync(user.StripeCustomerId));
        await _jobs.Enqueue<DeleteFromAnalyticsJob>(j => j.RunAsync(userId));
        await _jobs.Enqueue<DeleteFromEmailServiceJob>(j => j.RunAsync(user.Email));

        return Result.Ok();
    }
}

public sealed class AnonymizeUserDataJob
{
    public async Task RunAsync(string userId)
    {
        var user = await _db.Users.IgnoreQueryFilters().FirstAsync(u => u.Id == userId);

        // Anonymize PII
        user.Email = $"deleted-{userId}@local";
        user.Name = "Deleted User";
        user.IpAddresses.Clear();
        user.Status = UserStatus.Deleted;

        // Anonymize audit logs (keep the action, remove the actor identity)
        var auditLogs = await _db.AuditLogs.IgnoreQueryFilters()
            .Where(a => a.ActorUserId == userId).ToListAsync();
        foreach (var log in auditLogs)
        {
            log.ActorEmail = null;
            log.IpAddress = null;
        }

        await _db.SaveChangesAsync();
    }
}
```

### Data Export (Right to Portability)

```csharp
// Controllers/GdprController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("gdpr")]
public class GdprController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _ta;
    private readonly IBackgroundJobClient _jobs;
    private readonly ICurrentUserService _users;

    public GdprController(AppDbContext db, ITenantContextAccessor ta,
        IBackgroundJobClient jobs, ICurrentUserService users)
    {
        _db = db; _ta = ta; _jobs = jobs; _users = users;
    }

    [HttpPost("export")]
    public async Task<IActionResult> Export()
    {
        var exportId = Guid.NewGuid().ToString();
        await _jobs.Enqueue<DataExportJob>(j => j.RunAsync(_users.Id!, exportId));
        return Ok(new { exportId, status = "queued" });
    }
}

public sealed class DataExportJob
{
    public async Task RunAsync(string userId, string exportId)
    {
        var user = await _db.Users.IgnoreQueryFilters().FirstAsync(u => u.Id == userId);
        var data = new UserDataExport
        {
            User = new { user.Id, user.Email, user.CreatedAt },
            Todos = await _db.Todos.IgnoreQueryFilters()
                .Where(t => t.TenantId == user.TenantId).ToListAsync(),
            AuditLogs = await _db.AuditLogs.IgnoreQueryFilters()
                .Where(a => a.ActorUserId == userId).ToListAsync()
        };

        var json = JsonSerializer.Serialize(data);
        var blob = $"exports/{exportId}/user-data.json";
        using var stream = new MemoryStream(Encoding.UTF8.GetBytes(json));
        await _storage.UploadAsync(blob, stream);

        // Email download link
        await _email.SendAsync(user.Email, "Your data export",
            $"Download: https://yourapp.com/exports/{exportId}");
    }
}
```

### Data Residency

For some customers (EU government, healthcare), data must be stored in specific regions. Implement with **regional deployments**:

```
Region: EU (Frankfurt)
  Tenants: [acme-eu, globex-eu, ...]
  Database: server-frankfurt.database.windows.net

Region: US (Virginia)
  Tenants: [acme-us, globex-us, ...]
  Database: server-virginia.database.windows.net
```

The tenant's `Region` field determines which deployment serves their requests. Use Azure Front Door or AWS Route 53 to route by tenant.

## 4.8 Migration: Single-Tenant → Multi-Tenant

If you have an existing single-tenant .NET app, migrating to multi-tenancy is 3–6 months of work. Use the **strangler fig** approach:

### The Plan

1. **Add a `Tenants` table** in the database. Insert one row representing the existing customer.
2. **Add a `TenantId` column** to every table. Backfill with the existing tenant's ID.
3. **Add a `TenantContext`** abstraction. Set it to the existing tenant's ID for all requests.
4. **Add global query filters** to every entity.
5. **Add tenant resolution middleware.** Initially, all requests resolve to the existing tenant.
6. **Add tenant-aware caching, background jobs, audit logging.**
7. **Add the second tenant.** This is the moment of truth — fix every bug that surfaces.
8. **Add self-service signup** and onboarding.

### Pre-Migration Audit

Before starting, audit every part of the system:

| Concern | Question |
|---|---|
| Schema | Does every table have a clear tenant owner? |
| Queries | Are there raw SQL queries? Where? |
| Caches | What cache keys exist? Are any tenant-scoped? |
| Background jobs | What jobs run? Do they assume a single tenant? |
| External services | Do you call any service that's currently per-customer? |
| File storage | Where are uploaded files stored? |
| Email templates | Are email templates tenant-branded? |
| Authentication | Is the user directory single-tenant? |
| Audit logs | Do they exist? Do they include tenant context? |
| Configuration | Is any config per-customer? |

The audit produces a migration backlog. Tackle items in dependency order: schema first, then queries, then caches, then jobs, then auth, then UI.

## 4.9 Stage 4 Summary

You've mastered:

- Database-per-tenant pattern with `IDbContextFactory<T>`.
- Migrations across hundreds of tenant databases.
- Hybrid tenancy: shared for SMB, silo for enterprise.
- Tier migration workflow (shared → silo).
- Sharding by tenant ID with directory-based routing.
- SSO with SAML and OIDC.
- Per-tenant encryption keys via Key Vault.
- Custom domains with DNS verification and SSL provisioning.
- GDPR compliance (right to erasure, data export, residency).
- Single-tenant → multi-tenant migration strategy.

**What's still missing:**
- Multi-region deployment.
- Disaster recovery.
- Capacity planning.
- Vendor selection.
- Team structure.

These are architect-level concerns. We'll cover them in Stage 5.

---

# Stage 5: SaaS Architect — Multi-Region, DR, and Strategy

> **Goal:** Move from implementation to architecture. Learn to design SaaS that scales across regions, survives disasters, fits a budget, and supports a growing team. By the end of this stage, you can architect and lead a SaaS engineering organization.

## 5.1 Multi-Region Deployment

Single-region SaaS is a liability. If your AWS us-east-1 region goes down (and it has, repeatedly), your entire SaaS is offline. For enterprise customers with SLAs, this is unacceptable.

### Why Multi-Region?

1. **Disaster recovery.** If a region fails, failover to another.
2. **Latency.** Users in Europe shouldn't cross the Atlantic for every request.
3. **Data residency.** EU customers' data must stay in the EU.
4. **Compliance.** Some regulations require multi-region redundancy.

### Multi-Region Architectures

#### Active-Passive (Warm Standby)

```
              ┌─────────────────────┐
              │   Global DNS / CDN   │
              │  (routes to active)  │
              └──────────┬──────────┘
                         │
                ┌────────┴────────┐
                │                 │
       ┌────────▼────────┐ ┌──────▼─────────┐
       │ Active Region   │ │ Passive Region │
       │ (us-east)       │ │ (eu-west)      │
       │ All traffic     │ │ Standby only   │
       └────────┬────────┘ └────────────────┘
                │
       ┌────────▼────────┐
       │ Primary DB      │ ──── replication ───► Read Replica (eu-west)
       └─────────────────┘
```

**Pros:** Simple; no cross-region writes.
**Cons:** Wasted capacity in passive region; failover takes minutes.

#### Active-Active

```
              ┌─────────────────────┐
              │   Global DNS / CDN   │
              │  (routes to nearest) │
              └──────────┬──────────┘
                         │
                ┌────────┴────────┐
                │                 │
       ┌────────▼────────┐ ┌──────▼─────────┐
       │ Region US       │ │ Region EU      │
       │ Tenants: US     │ │ Tenants: EU    │
       │ DB: US-primary  │ │ DB: EU-primary │
       └─────────────────┘ └────────────────┘
```

**Pros:** No wasted capacity; lower latency; immediate failover.
**Cons:** Tenants are pinned to a region; cross-region queries are slow; more complex operations.

#### Recommended: Tenant-Pinned Active-Active

Each tenant is assigned to a "home region." Their data lives there. They get routed there. If the home region fails, they failover to the backup region (with degraded service).

```csharp
// Tenancy/TenantInfo.cs
public sealed class TenantInfo
{
    // ... existing
    public string HomeRegion { get; init; } = "us-east";
    public string? FailoverRegion { get; init; }
}
```

```csharp
// Routing/RegionRouter.cs
public sealed class RegionRouter
{
    public string GetRegion(TenantInfo tenant, HttpContext ctx)
    {
        // If tenant's home region matches the request's region, use it
        var requestRegion = DetectRegionFromRequest(ctx);
        if (requestRegion == tenant.HomeRegion)
            return tenant.HomeRegion;

        // Otherwise, route to home region (tenant data is there)
        return tenant.HomeRegion;
    }
}
```

### Implementing Multi-Region on Azure

1. **App Service:** Deploy to multiple regions; use Azure Front Door to route.
2. **SQL Database:** Use active geo-replication (one primary, up to four secondaries).
3. **Storage:** Use RA-GRS (read-access geo-redundant storage) for blobs.
4. **Redis:** Use geo-replication between Redis caches.

### Implementing Multi-Region on AWS

1. **ECS/EKS:** Deploy to multiple regions; use Route 53 latency-based routing.
2. **RDS:** Use cross-region read replicas; promote on failover.
3. **S3:** Use cross-region replication.
4. **ElastiCache:** Use global datastores for Redis.

### The Hard Part: Global State

The hardest part of multi-region is **global state** — things like:

- **Tenant registry:** which tenants exist, what's their home region.
- **User directory:** who can log in.
- **Billing:** what plan is each tenant on.

These can't be split by region. They must be either:

- **In a single "master" region** (with cross-region reads via caching).
- **Replicated to every region** (with eventual consistency).
- **In a globally distributed database** (Cosmos DB, Spanner, CockroachDB).

For most SaaS, the master-region approach is simplest. Acceptable latency for cross-region reads is achieved with aggressive caching.

## 5.2 Disaster Recovery

Disaster recovery (DR) is the plan for when things go catastrophically wrong: a region fails, a database is corrupted, a deploy bricks the app.

### Recovery Objectives

Two metrics define your DR plan:

- **RTO (Recovery Time Objective):** How long until the system is back up? (e.g., "30 minutes")
- **RPO (Recovery Point Objective):** How much data can you lose? (e.g., "5 minutes")

These are not technical decisions — they're business decisions. The lower the RTO/RPO, the more expensive the architecture.

### DR Tiers

| Tier | RTO | RPO | Cost | Approach |
|---|---|---|---|---|
| **1** | 24h | 24h | Low | Daily backups, manual restore |
| **2** | 4h | 1h | Medium | Hourly backups, automated restore |
| **3** | 1h | 5min | High | Continuous replication, automated failover |
| **4** | 5min | 0 | Very high | Multi-region active-active |

### Backup Strategy

For SaaS, the standard backup strategy:

1. **Database:** Daily full backup + 5–15 minute transaction log backups. Retention: 30 days.
2. **Blob storage:** Versioning enabled; soft delete for 30 days.
3. **Configuration:** Source control (Git).
4. **Secrets:** Key Vault with versioning.

For database-per-tenant, each tenant database needs its own backup schedule.

### Testing DR

A backup you've never restored is not a backup. Run DR drills quarterly:

1. Spin up a new environment from backups.
2. Verify the app starts and can serve requests.
3. Verify data integrity (run checksums against production).
4. Time the recovery — does it meet your RTO?

Document the runbook. Train the on-call team. Update it after every drill.

### Failover Procedure

When the primary region fails:

1. **Detect the failure** (automated health checks, 3 strikes).
2. **Promote the secondary region's database to primary.**
3. **Update DNS to point to the secondary region.**
4. **Notify customers** (status page, email).
5. **Monitor for issues** (connection errors, replication lag).
6. **When the primary region recovers**, decide whether to fail back.

This should be automated, not manual. Runbooks matter.

## 5.3 Capacity Planning

How much infrastructure do you need? When do you need to scale? These questions separate architects from engineers.

### Key Metrics to Track

- **Requests per second (RPS):** total and per-tenant.
- **Database connections:** used vs. available.
- **Database CPU/Memory/IO:** utilization percentages.
- **Cache hit rate.**
- **Queue depth:** messages waiting to be processed.
- **API latency:** P50, P95, P99.
- **Storage used:** total and per-tenant.

### Forecasting

If you have 1,000 tenants today and you're growing 10%/month, you'll have 3,138 tenants in 12 months. If each tenant averages 100 RPS, that's 313,800 RPS — too much for a single database.

Forecast the workload 6–12 months out, then size your infrastructure to handle 2x that (headroom for spikes).

### Sizing Rules of Thumb (for SQL Server)

| Workload | Single DB Tier | Approx Tenant Capacity |
|---|---|---|
| Light (10 RPS/tenant) | General Purpose: 2 vCore | 1,000–5,000 tenants |
| Medium (100 RPS/tenant) | General Purpose: 8 vCore | 500–2,000 tenants |
| Heavy (1000 RPS/tenant) | Business Critical: 16 vCore | 50–200 tenants |
| Very heavy | Shard across multiple DBs | 50–500 tenants per shard |

These are rough. Profile your actual workload.

### Cost Optimization

As you scale, costs explode. Optimize:

1. **Right-size your databases.** Don't pay for 16 vCore if 4 vCore handles the load.
2. **Use autoscaling where possible.** Azure SQL serverless, AWS Aurora Serverless.
3. **Use reserved instances** for predictable workloads (3-year commitment, 60% discount).
4. **Move cold data to cheaper storage.** Audit logs older than 90 days → Azure Blob cool tier.
5. **Cache aggressively.** A $100 Redis instance can save $1,000 of database costs.
6. **Tenant tiering.** Move heavy tenants to dedicated infrastructure (they pay for it); keep light tenants on shared.

### Per-Tenant Cost Tracking

Track infrastructure cost per tenant. Some tenants may be unprofitable — they consume more resources than they pay. Identify these and either upsell them or let them churn.

```csharp
public sealed class TenantCostCalculator
{
    public decimal CalculateMonthlyCost(string tenantId)
    {
        var storageGb = _metrics.GetStorageUsed(tenantId);
        var apiCalls = _metrics.GetApiCalls(tenantId);
        var bandwidthGb = _metrics.GetBandwidthUsed(tenantId);

        // Allocated shared costs by usage
        var sharedDbCost = _config.MonthlyDbCost * (apiCalls / _metrics.GetTotalApiCalls());
        var sharedAppCost = _config.MonthlyAppCost * (apiCalls / _metrics.GetTotalApiCalls());

        // Direct costs
        var storageCost = storageGb * 0.02m;  // $0.02/GB
        var bandwidthCost = bandwidthGb * 0.09m;

        return sharedDbCost + sharedAppCost + storageCost + bandwidthCost;
    }
}
```

Report this monthly. Customers with negative margin (cost > revenue) get a "we're raising your price" conversation or a churn.

## 5.4 Vendor Selection

As an architect, you'll choose vendors for identity, billing, observability, email, search, and more. Each choice locks you in for years. Choose wisely.

### Identity Provider

| Vendor | Strengths | Weaknesses | Best For |
|---|---|---|---|
| **ASP.NET Core Identity** (self-host) | Free, full control | DIY MFA, SSO, social | MVP, small SaaS |
| **Entra ID (Azure AD B2C/B2B)** | Native Microsoft, enterprise-grade | Steep learning curve | Microsoft ecosystem |
| **Auth0** | Best UX, broadest integration | Expensive at scale | B2B SaaS scaling up |
| **Clerk** | Fast setup, beautiful UIs | Newer, fewer enterprise features | B2C SaaS, startups |
| **Okta** | Enterprise favorite | Expensive, complex | Enterprise SaaS |
| **Keycloak** (self-host) | Free, open-source | Operational burden | Cost-sensitive enterprise |

**Decision framework:**
- Budget-constrained MVP → ASP.NET Core Identity.
- B2B SaaS with SSO needs → Auth0.
- B2C SaaS with social login → Clerk.
- Microsoft-heavy enterprise → Entra ID.
- Need full control → Keycloak.

### Billing Provider

| Vendor | Strengths | Weaknesses |
|---|---|---|
| **Stripe** | Best DX, broadest feature set | US-centric; some countries unsupported |
| **Paddle** | Merchant of record (handles VAT) | Higher fees |
| **Lemon Squeezy** | Simple, merchant of record | Newer, fewer features |
| **Recurly** | Enterprise-focused | More expensive |

For most SaaS, **Stripe** is the default. If you sell globally and don't want to handle VAT/tax yourself, consider Paddle (they're the merchant of record, so they handle tax).

### Observability

| Vendor | Strengths | Weaknesses | Cost |
|---|---|---|---|
| **Datadog** | Best all-in-one | Expensive at scale | $15-50/host/mo |
| **New Relic** | Good DX, generous free tier | Less flexible | $0.25/GB ingested |
| **Grafana Cloud** | Open-source friendly | More setup | $0/mo free tier |
| **Azure Monitor** | Tight Azure integration | Weak outside Azure | Pay-as-you-go |
| **Sentry** | Best error tracking | Not full observability | $26+/mo |
| **Rollbar** | Error tracking | Narrow scope | $12+/mo |

**Recommendation:**
- Start with **Sentry** (errors) + **Grafana Cloud** (metrics) — both have generous free tiers.
- Upgrade to **Datadog** when revenue justifies the cost.

### Email Provider

| Vendor | Best For | Cost |
|---|---|---|
| **Postmark** | Transactional, best deliverability | $15/mo for 10K |
| **SendGrid** | General purpose, marketing + transactional | $15/mo for 50K |
| **AWS SES** | High volume, cheapest | $0.10 per 1K |
| **Mailgun** | Developer-friendly | $15/mo for 10K |
| **Resend** | Modern, great DX | Free for 3K/mo |

For SaaS, transactional emails (welcome, password reset, notifications) need high deliverability. **Postmark** is the gold standard. For marketing emails, **SendGrid**.

### Search

| Vendor | Best For | Cost |
|---|---|---|
| **Elasticsearch** | Self-hosted, full control | Free + infra |
| **Elastic Cloud** | Managed Elasticsearch | $95+/mo |
| **Algolia** | Best DX, instant search | $1+/1K searches |
| **Meilisearch** | Open-source, simple | Free + infra |
| **Azure AI Search** | Azure ecosystem | $75+/mo |
| **Postgres FTS** | Simple needs | Free (built-in) |

For most SaaS, start with Postgres FTS (built-in, free) and upgrade to Meilisearch or Elasticsearch when outgrown.

## 5.5 Team Structure for SaaS Development

As you scale from 5 to 50 engineers, team structure becomes critical.

### The Spotify Model (Squads, Tribes, Chapters)

- **Squad** (6–8 people): owns a feature area end-to-end.
- **Tribe** (40–150 people): collection of squads in a domain.
- **Chapter** (cross-squad): functional group (e.g., all backend engineers).
- **Guild** (interest-based): cross-cutting community (e.g., security).

### SaaS-Specific Squad Decomposition

For a SaaS with 20+ engineers, decompose into:

1. **Core Platform Squad** — multi-tenancy, auth, tenant onboarding.
2. **Billing Squad** — Stripe integration, usage tracking, invoicing.
3. **Product Squad(s)** — feature development (1 squad per major feature area).
4. **Infrastructure Squad** — deployments, observability, scaling.
5. **Security Squad** — compliance, pentests, incident response.
6. **Data Squad** — analytics, data warehouse, ML.

Each squad owns its services end-to-end. Cross-squad coordination happens via APIs and contracts.

### Conway's Law

Conway's Law: "Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations."

If your org chart has separate "frontend," "backend," "DBA," and "ops" teams, your architecture will have layer-shaped services. If your org chart has cross-functional product teams, your architecture will have product-shaped services.

**Design your org chart to match the architecture you want.**

### On-Call Rotation

For a SaaS with paying customers, on-call is mandatory. Standard setup:

- **Primary on-call** (1 week shifts): responds to alerts, fixes incidents.
- **Secondary on-call** (1 week shifts): backup, helps with major incidents.
- **Follow-the-sun** (for global teams): each region handles on-call during their business hours.
- **Escalation path** (manager → director → VP) for major incidents.

### Incident Response

When an incident happens:

1. **Acknowledge** the alert within 5 minutes.
2. **Open an incident channel** in Slack/Teams.
3. **Communicate** to customers via status page.
4. **Mitigate** (rollback, scale up, failover).
5. **Resolve** the root cause.
6. **Postmortem** within 48 hours: what happened, why, what to fix.
7. **Action items** tracked to completion.

The postmortem is the most important step. A blameless postmortem culture is essential — engineers must feel safe to discuss mistakes.

## 5.6 Architecture Decision Records (ADRs)

Every significant architectural decision should be documented in an **ADR**. An ADR is a short markdown file in the repo.

### ADR Template

```markdown
# ADR-001: Use database-per-tenant for enterprise customers

## Status
Accepted (2024-01-15)

## Context
We currently use shared-database multi-tenancy. Enterprise customers
(Salesforce, Workday-sized) refuse to sign contracts without physical
data isolation. We're losing $500K ARR in deals.

## Decision
Implement database-per-tenant for the "enterprise" tier. Keep shared-DB
for free/starter/pro tiers.

## Consequences
- Positive: Unlock enterprise revenue; satisfy compliance requirements.
- Negative: Operational overhead (migrations across N databases);
  higher infrastructure cost; more complex onboarding.

## Alternatives Considered
1. **Stay shared-DB only:** Lose enterprise deals.
2. **Single-tenant (silo) for all:** Operational nightmare; cost prohibitive.
3. **Schema-per-tenant:** EF Core support is poor; rejected.

## References
- HIPAA technical safeguards: 45 CFR §164.312
- Stage 4 of the SaaS Mastery Guide
```

### Why ADRs Matter

- **Future engineers** understand why decisions were made.
- **You** remember why you made the decision 2 years later.
- **Stakeholders** see the trade-offs you considered.
- **Reviews** become about the decision, not the decider.

Keep ADRs in `docs/adr/` in your repo. Number them sequentially. Never delete an ADR — mark as superseded with a link to the new one.

## 5.7 Customer Success Alignment

For a SaaS business, customer success (CS) is the engineering team's most important customer. CS needs visibility into per-tenant health to intervene before churn.

### What CS Needs

- **Per-tenant usage metrics:** API calls, active users, storage used.
- **Per-tenant health score:** composite of usage, support tickets, NPS.
- **Per-tenant alerts:** "Tenant X's usage dropped 50% in 7 days" (churn risk).
- **Per-tenant incidents:** which tenants were affected by an outage.
- **Per-tenant feature adoption:** is tenant X using the new feature?

### Building the CS Dashboard

```csharp
// Controllers/AdminController.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[ApiController]
[Route("admin/tenants")]
public class AdminController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantMetrics _metrics;

    public AdminController(AppDbContext db, ITenantMetrics metrics)
    {
        _db = db; _metrics = metrics;
    }

    [HttpGet("{tenantId}/health")]
    [Authorize(Policy = "internal_admin")]  // Replaces .RequireAuthorization("internal_admin")
    public async Task<IActionResult> GetTenantHealth(string tenantId)
    {
        var tenant = await _db.Tenants.IgnoreQueryFilters()
            .FirstOrDefaultAsync(t => t.Id == tenantId);
        if (tenant is null) return NotFound();

        var health = new
        {
            Tenant = new { tenant.Id, tenant.Name, tenant.Plan },
            Usage = new
            {
                ActiveUsersLast30Days = await _metrics.GetActiveUsersAsync(tenantId, 30),
                ApiCallsLast7Days = await _metrics.GetApiCallsAsync(tenantId, 7),
                StorageUsedGb = await _metrics.GetStorageUsedAsync(tenantId)
            },
            Health = new
            {
                HealthScore = await _metrics.GetHealthScoreAsync(tenantId),
                LastActivity = await _metrics.GetLastActivityAsync(tenantId),
                OpenTickets = await _metrics.GetOpenTicketsAsync(tenantId)
            },
            Billing = new
            {
                Mrr = await _metrics.GetMrrAsync(tenantId),
                Plan = tenant.Plan,
                LastPayment = tenant.CurrentPeriodEnd
            }
        };

        return Ok(health);
    }
}
```

This endpoint powers the CS team's dashboard. Internal-only; never exposed to customers.

### Proactive Outreach

The goal is to intervene before customers churn:

- Tenant's API calls dropped 50%? CS emails them: "Is everything OK?"
- Tenant hasn't logged in for 30 days? CS emails: "Need help getting started?"
- Tenant hit a plan limit? CS emails: "Upgrade for unlimited."
- Tenant had 5 support tickets this month? CS emails: "Let's get on a call."

This is called **customer success engineering**, and it's the difference between 5% monthly churn and 2% monthly churn. At scale, that's the difference between a $10M ARR business and a $100M ARR business.

## 5.8 Stage 5 Summary

You've learned to:

- Design multi-region deployments (active-passive, active-active, tenant-pinned).
- Plan disaster recovery with RTO/RPO targets.
- Forecast capacity and size infrastructure.
- Track per-tenant cost vs. revenue.
- Select vendors for identity, billing, observability, email, search.
- Structure engineering teams for SaaS development.
- Run on-call rotations and blameless postmortems.
- Document decisions with ADRs.
- Build customer success tooling into the product.

**What's still missing:**
- Advanced patterns: event sourcing, CQRS, multi-tenant AI, embedded SaaS.
- Anti-patterns at scale.
- The future of SaaS.

We'll cover these in Stage 6: Mastery.

---

# Stage 6: SaaS Mastery — Advanced Patterns and Anti-Patterns at Scale

> **Goal:** Master the patterns that separate senior engineers from architects: event sourcing, CQRS, multi-tenant AI, embedded SaaS, real-time collaboration. Recognize and avoid the anti-patterns that kill SaaS at scale.

## 6.1 Event Sourcing in Multi-Tenant Systems

Event sourcing is an architectural pattern where you store **every state change as an immutable event**, rather than storing the current state. The current state is derived by replaying events.

### Why Event Sourcing?

- **Complete audit trail.** Every change is recorded; you can answer "how did we get here?"
- **Time travel.** Reconstruct the state at any point in time.
- **Undo.** Reverse any change by compensating events.
- **Decoupled reads.** Build multiple read models from the same events.
- **Naturally multi-tenant.** Events include TenantId; isolation is straightforward.

### When NOT to Use Event Sourcing

- **Simple CRUD domains.** Event sourcing adds complexity for no benefit.
- **Teams new to DDD.** Event sourcing requires domain expertise.
- **High-frequency updates.** Each event is a row; tables grow fast.
- **Reports requiring current state.** You need projections (extra work).

### Architecture

```mermaid
graph TD
    A[Command Handler] -->|validates + applies| B[Aggregate]
    B -->|emits| C[Event Store]
    C -->|publishes| D[Event Bus]
    D -->|projects| E[Read Model 1]
    D -->|projects| F[Read Model 2]
    D -->|projects| G[Read Model 3]
    H[Query Handler] -->|reads| E
    H -->|reads| F
    H -->|reads| G
```

### Implementation in .NET

#### Step 1: Event Store Schema

```sql
CREATE TABLE Events (
    Id BIGINT IDENTITY PRIMARY KEY,
    TenantId NVARCHAR(64) NOT NULL,
    AggregateId NVARCHAR(64) NOT NULL,
    AggregateType NVARCHAR(64) NOT NULL,
    EventType NVARCHAR(128) NOT NULL,
    EventData NVARCHAR(MAX) NOT NULL,  -- JSON
    Version INT NOT NULL,
    Timestamp DATETIME2 NOT NULL,
    CONSTRAINT UQ_Events_Agg_Version UNIQUE (TenantId, AggregateId, Version)
);

CREATE INDEX IX_Events_Tenant_Aggregate ON Events (TenantId, AggregateId, Version);
```

#### Step 2: Event Definitions

```csharp
// Events are immutable records
public record TodoCreated(Guid TenantId, Guid TodoId, string Text, DateTime At);
public record TodoCompleted(Guid TenantId, Guid TodoId, DateTime At);
public record TodoTextUpdated(Guid TenantId, Guid TodoId, string NewText, DateTime At);
public record TodoDeleted(Guid TenantId, Guid TodoId, DateTime At);
```

#### Step 3: Aggregate

```csharp
public sealed class TodoAggregate
{
    public Guid Id { get; private set; }
    public string Text { get; private set; } = "";
    public bool Done { get; private set; }
    public bool Deleted { get; private set; }
    public int Version { get; private set; }

    private readonly List<object> _uncommittedEvents = new();
    public IReadOnlyList<object> UncommittedEvents => _uncommittedEvents;

    // Apply events to update state
    public void Apply(TodoCreated e)
    {
        Id = e.TodoId; Text = e.Text; Done = false; Deleted = false;
    }

    public void Apply(TodoCompleted e) => Done = true;
    public void Apply(TodoTextUpdated e) => Text = e.NewText;
    public void Apply(TodoDeleted e) => Deleted = true;

    // Commands produce events
    public void Create(Guid id, string text, Guid tenantId)
    {
        if (Version > 0) throw new InvalidOperationException("Already created");
        Raise(new TodoCreated(tenantId, id, text, DateTime.UtcNow));
    }

    public void Complete()
    {
        if (Done) return;
        Raise(new TodoCompleted(Guid.Empty, Id, DateTime.UtcNow));
    }

    public void UpdateText(string newText)
    {
        if (Deleted) throw new InvalidOperationException("Todo deleted");
        if (Text == newText) return;
        Raise(new TodoTextUpdated(Guid.Empty, Id, newText, DateTime.UtcNow));
    }

    private void Raise(object ev)
    {
        _uncommittedEvents.Add(ev);
        // Apply to self using reflection or pattern matching
        ((dynamic)this).Apply((dynamic)ev);
        Version++;
    }

    // Rehydrate from history
    public static TodoAggregate Rehydrate(IEnumerable<object> events)
    {
        var agg = new TodoAggregate();
        foreach (var ev in events)
            ((dynamic)agg).Apply((dynamic)ev);
        return agg;
    }
}
```

#### Step 4: Event Store

```csharp
public sealed class EventStore
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _tenants;

    public async Task SaveAsync<T>(T aggregate, CancellationToken ct) where T : class
    {
        var tenantId = _tenants.Current!.TenantId;
        var events = (IReadOnlyList<object>)typeof(T).GetProperty("UncommittedEvents")!.GetValue(aggregate)!;
        if (events.Count == 0) return;

        var aggregateId = (Guid)typeof(T).GetProperty("Id")!.GetValue(aggregate)!;
        var version = (int)typeof(T).GetProperty("Version")!.GetValue(aggregate)!;

        foreach (var ev in events)
        {
            var entity = new EventEntity
            {
                TenantId = tenantId,
                AggregateId = aggregateId.ToString(),
                AggregateType = typeof(T).Name,
                EventType = ev.GetType().Name,
                EventData = JsonSerializer.Serialize(ev, ev.GetType()),
                Version = version - events.Count + events.IndexOf(ev) + 1,
                Timestamp = DateTime.UtcNow
            };
            _db.Events.Add(entity);
        }

        await _db.SaveChangesAsync(ct);
    }

    public async Task<T?> LoadAsync<T>(Guid aggregateId, CancellationToken ct) where T : class
    {
        var tenantId = _tenants.Current!.TenantId;
        var events = await _db.Events
            .Where(e => e.TenantId == tenantId && e.AggregateId == aggregateId.ToString())
            .OrderBy(e => e.Version)
            .ToListAsync(ct);

        if (events.Count == 0) return null;

        var typedEvents = events.Select(e =>
            (object)JsonSerializer.Deserialize(e.EventData, Type.GetType(e.EventType)!)!).ToList();

        var aggregate = Activator.CreateInstance<T>();
        var method = typeof(T).GetMethod("Rehydrate", System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Static);
        method!.Invoke(null, new object[] { typedEvents });
        return (T)method.Invoke(null, new object[] { typedEvents })!;
    }
}
```

#### Step 5: Projections (Read Models)

Events are stored once. Read models are derived from events. Multiple read models can be built from the same events.

```csharp
public sealed class TodoListProjection
{
    public async Task ProjectAsync(object ev)
    {
        switch (ev)
        {
            case TodoCreated e:
                _db.TodoList.Add(new TodoListReadModel
                {
                    TenantId = e.TenantId.ToString(),
                    Id = e.TodoId,
                    Text = e.Text,
                    Done = false,
                    CreatedAt = e.At
                });
                break;
            case TodoCompleted e:
                var todo = await _db.TodoList.FindAsync(e.TodoId);
                if (todo is not null) todo.Done = true;
                break;
            // ... other events
        }
        await _db.SaveChangesAsync();
    }
}
```

A background worker subscribes to the event store and applies projections.

### Multi-Tenancy in Event Sourcing

Every event includes `TenantId`. The event store filters by tenant on every query. Read models are also tenant-scoped. The patterns from Stage 2 (global query filters) apply directly.

### Snapshots

For aggregates with many events, replaying all events on every load is slow. Use **snapshots**: periodically persist the current state, and on load, start from the latest snapshot.

```sql
CREATE TABLE Snapshots (
    TenantId NVARCHAR(64) NOT NULL,
    AggregateId NVARCHAR(64) NOT NULL,
    AggregateType NVARCHAR(64) NOT NULL,
    Version INT NOT NULL,
    Data NVARCHAR(MAX) NOT NULL,  -- JSON of state
    Timestamp DATETIME2 NOT NULL,
    CONSTRAINT PK_Snapshots PRIMARY KEY (TenantId, AggregateId)
);
```

Load: read latest snapshot + events after snapshot's version. Apply events on top of snapshot.

## 6.2 CQRS with Separate Read/Write Stores

CQRS (Command Query Responsibility Segregation) separates write operations (commands) from read operations (queries). They use different models, different storage, different code paths.

### Why CQRS?

- **Reads and writes have different shapes.** Writes need validation, business rules, transactions. Reads need speed, denormalization, caching.
- **Independent scaling.** Scale reads (high traffic) separately from writes (lower traffic).
- **Optimized read models.** Pre-compute joins; store data in the shape the UI needs.
- **Multi-tenant isolation.** Reads can use a separate store with its own isolation.

### Architecture

```mermaid
graph TD
    A[Write Command] --> B[Command Handler]
    B --> C[Aggregate]
    C --> D[Event Store]
    D --> E[Projector]
    E --> F[(Read DB - SQL)]
    E --> G[(Read DB - Elasticsearch)]
    E --> H[(Read DB - Redis Cache)]

    I[Read Query] --> J[Query Handler]
    J --> F
    J --> G
    J --> H
```

### Implementation

#### Command Side

```csharp
public sealed record CreateTodoCommand(string Text) : IRequest<Result<Guid>>;

public sealed class CreateTodoHandler : IRequestHandler<CreateTodoCommand, Result<Guid>>
{
    private readonly EventStore _store;
    private readonly ITenantContextAccessor _tenants;

    public async Task<Result<Guid>> Handle(CreateTodoCommand cmd, CancellationToken ct)
    {
        var tenantId = Guid.Parse(_tenants.Current!.TenantId);
        var id = Guid.NewGuid();
        var agg = new TodoAggregate();
        agg.Create(id, cmd.Text, tenantId);
        await _store.SaveAsync(agg, ct);
        return Result.Ok(id);
    }
}
```

#### Query Side (Direct DB)

```csharp
public sealed record GetTodoByIdQuery(Guid Id) : IRequest<TodoReadModel?>;

public sealed class GetTodoByIdHandler : IRequestHandler<GetTodoByIdQuery, TodoReadModel?>
{
    private readonly AppDbContext _db;

    public async Task<TodoReadModel?> Handle(GetTodoByIdQuery q, CancellationToken ct) =>
        await _db.TodoList.AsNoTracking().FirstOrDefaultAsync(t => t.Id == q.Id, ct);
}
```

#### Query Side (Dapper for Speed)

For high-throughput reads, drop EF Core and use Dapper:

```csharp
public sealed class SearchTodosHandler
{
    private readonly IDbConnection _conn;

    public async Task<IReadOnlyList<TodoSearchResult>> SearchAsync(string query, CancellationToken ct)
    {
        const string sql = @"
            SELECT TOP 50 Id, Text, Done, CreatedAt
            FROM TodoList
            WHERE TenantId = @tenant AND Text LIKE @query
            ORDER BY CreatedAt DESC";

        using var conn = new SqlConnection(_connString);
        return (await conn.QueryAsync<TodoSearchResult>(
            sql, new { tenant = _tenants.Current!.TenantId, query = $"%{query}%" })).ToList();
    }
}
```

#### Read Model Stores

You can have multiple read stores, each optimized for a different access pattern:

- **SQL Server** for transactional reads ("get this todo by ID").
- **Elasticsearch** for full-text search ("find todos containing 'project'").
- **Redis** for cached reads ("user's dashboard").
- **Data warehouse** for analytics ("monthly active users per plan").

Each read store is updated by a projector that subscribes to events.

### Eventual Consistency

Reads are eventually consistent with writes. The read store lags behind by milliseconds to seconds. For most UIs, this is fine. For strict consistency requirements (banking), CQRS may not be appropriate.

## 6.3 Multi-Tenant AI Inference

AI is becoming a core feature of SaaS. Multi-tenant AI has unique challenges:

- **Per-tenant cost tracking.** LLM calls are expensive; you must bill per tenant.
- **Per-tenant data isolation in embeddings.** Tenant A's RAG query must not retrieve tenant B's documents.
- **Per-tenant rate limits.** One tenant shouldn't consume the LLM budget for everyone.
- **Per-tenant model selection.** Enterprise tier might use GPT-4; free tier uses GPT-3.5.

### Architecture

```mermaid
graph TD
    A[User Query] --> B[Tenant Context]
    B --> C[Embed Query]
    C --> D[Vector Search - tenant-filtered]
    D --> E[Prompt Builder]
    E --> F[LLM Call]
    F --> G[Response]
    G --> H[Usage Tracking per Tenant]
    G --> I[Cost Tracking per Tenant]
```

### Vector Store with Tenant Filter

```csharp
public sealed class TenantAwareVectorStore
{
    private readonly SearchClient _client;
    private readonly ITenantContextAccessor _tenants;

    public async Task<IReadOnlyList<VectorSearchResult>> SearchAsync(
        float[] queryEmbedding, int topK = 5, CancellationToken ct = default)
    {
        var tenantId = _tenants.Current!.TenantId;

        var options = new SearchOptions
        {
            Size = topK,
            Filter = SearchFilter.Create($"tenant_id eq '{tenantId}'")  // Critical!
        };
        options.VectorSearch = new VectorSearchOptions
        {
            Queries = { new VectorizedQuery(queryEmbedding) { KNearestNeighborsCount = topK } }
        };

        var response = await _client.SearchAsync<SearchDocument>("*", options, ct);
        return response.Value.GetResults().Select(r => new VectorSearchResult(
            r.Document["content"].ToString()!,
            r.Score ?? 0)).ToList();
    }
}
```

**Critical:** The `tenant_id eq '{tenantId}'` filter is non-negotiable. Without it, tenant A's queries can retrieve tenant B's documents. This is a data leak.

### LLM Call with Tenant Limits

```csharp
public sealed class TenantLlmService
{
    private readonly OpenAIClient _client;
    private readonly ITenantContextAccessor _tenants;
    private readonly ITenantUsageRepository _usage;
    private readonly IMemoryCache _cache;

    public async Task<string> CompleteAsync(string prompt, CancellationToken ct)
    {
        var tenantId = _tenants.Current!.TenantId;
        var plan = _tenants.Current!.Plan ?? "free";

        // Check rate limit
        var today = DateTime.UtcNow.Date;
        var used = await _usage.GetTodayAsync(tenantId, "llm_calls", ct);
        var limit = plan switch
        {
            "free" => 10,
            "starter" => 100,
            "pro" => 1000,
            "enterprise" => 10000,
            _ => 10
        };
        if (used >= limit)
            throw new RateLimitExceededException($"Daily LLM limit ({limit}) reached for {plan} plan");

        // Pick model based on plan
        var model = plan switch
        {
            "free" => "gpt-3.5-turbo",
            "starter" => "gpt-3.5-turbo",
            _ => "gpt-4"
        };

        // Call LLM
        var response = await _client.GetChatCompletionsAsync(new ChatCompletionsOptions
        {
            DeploymentName = model,
            Messages = { new ChatMessage(ChatRole.User, prompt) }
        }, ct);

        var result = response.Value.Choices[0].Message.Content;

        // Track usage
        await _usage.IncrementAsync(tenantId, "llm_calls", 1, ct);
        await _usage.IncrementAsync(tenantId, "llm_tokens",
            response.Value.Usage.TotalTokens, ct);

        return result;
    }
}
```

### Per-Tenant Embeddings

For RAG (Retrieval-Augmented Generation), each tenant's documents are embedded and stored in the vector store with `TenantId`:

```csharp
public async Task IndexDocumentAsync(string documentId, string content, CancellationToken ct)
{
    var tenantId = _tenants.Current!.TenantId;
    var embedding = await _embeddings.GenerateEmbeddingAsync(content, ct);

    await _searchClient.UploadDocumentsAsync(new[]
    {
        new SearchDocument
        {
            ["id"] = documentId,
            ["tenant_id"] = tenantId,  // Critical!
            ["content"] = content,
            ["embedding"] = embedding,
            ["created_at"] = DateTime.UtcNow
        }
    }, ct);
}
```

## 6.4 Real-Time Multi-Tenant Collaboration

For SaaS with real-time features (collaborative editing, live cursors, notifications), use **SignalR** with tenant-scoped groups.

### Setup

```csharp
builder.Services.AddSignalR();
```

### Tenant-Aware Hub

```csharp
public sealed class CollaborationHub : Hub
{
    private readonly ITenantContextAccessor _tenants;

    public override async Task OnConnectedAsync()
    {
        var tenantId = _tenants.Current?.TenantId;
        if (tenantId is null)
        {
            Context.Abort();
            return;
        }

        // Add to tenant group
        await Groups.AddToGroupAsync(Context.ConnectionId, $"tenant:{tenantId}");
        await base.OnConnectedAsync();
    }

    public async Task SendCursorMove(int documentId, int x, int y)
    {
        var tenantId = _tenants.Current!.TenantId;
        // Broadcast to everyone in this tenant looking at this document
        await Clients.Group($"tenant:{tenantId}:doc:{documentId}")
            .SendAsync("cursorMoved", Context.User?.Identity?.Name, x, y);
    }
}
```

### Tenant Context from JWT

SignalR connections carry the JWT in the access token. Configure the JWT bearer to read from the query string for SignalR:

```csharp
.AddJwtBearer(options =>
{
    options.Events = new JwtBearerEvents
    {
        OnMessageReceived = ctx =>
        {
            var accessToken = ctx.Request.Query["access_token"];
            var path = ctx.HttpContext.Request.Path;
            if (!string.IsNullOrEmpty(accessToken) && path.StartsWithSegments("/hubs"))
            {
                ctx.Token = accessToken;
            }
            return Task.CompletedTask;
        }
    };
});
```

### Backplane for Multi-Server

For multi-server deployments, use Azure SignalR Service or Redis backplane. Otherwise, a message sent on server A doesn't reach clients connected to server B.

```csharp
builder.Services.AddSignalR().AddAzureSignalR(builder.Configuration["Azure:SignalR:ConnectionString"]!);
// OR
builder.Services.AddSignalR().AddStackExchangeRedis(builder.Configuration.GetConnectionString("Redis")!);
```

## 6.5 Embedded SaaS (White-Label, SDK)

Some SaaS is "embedded" — your app runs inside another company's app. Examples: Stripe's checkout widget, Intercom's chat widget, Typeform's embed.

### Architecture

```
┌────────────────────────────────────────────────────────┐
│  Customer's App (acme.com)                             │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Embedded iframe: yoursaas.com/embed?token=...   │  │
│  │                                                  │  │
│  │  (Your SaaS UI runs here, in their page)         │  │
│  │                                                  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  Customer's JavaScript calls your API with bearer      │
└────────────────────────────────────────────────────────┘
```

### Embed Token

When embedding, the customer's backend requests a short-lived "embed token" from your API:

```csharp
// Controllers/EmbedController.cs
using Microsoft.AspNetCore.Mvc;
using SaaSDotNet.Auth;
using SaaSDotNet.Data;
using SaaSDotNet.Tenancy;

[ApiController]
[Route("embed")]
public class EmbedController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ITenantContextAccessor _ta;
    private readonly JwtService _jwt;
    private readonly ICurrentUserService _users;

    public EmbedController(AppDbContext db, ITenantContextAccessor ta,
        JwtService jwt, ICurrentUserService users)
    {
        _db = db; _ta = ta; _jwt = jwt; _users = users;
    }

    [HttpPost("token")]
    public async Task<IActionResult> IssueToken()
    {
        // Verify the caller is authorized to embed
        var tenantId = _ta.Current!.TenantId;
        var user = await _db.Users.FindAsync(_users.Id);
        if (user?.Role != "admin" && user?.Role != "owner")
            return Forbid();

        // Issue a short-lived embed token (5 minutes)
        var token = _jwt.IssueEmbedToken(tenantId, user.Id, TimeSpan.FromMinutes(5));
        return Ok(new { token });
    }
}
```

The customer's frontend uses this token in the iframe URL:

```html
<iframe src="https://yoursaas.com/embed?token=eyJhbGc..."></iframe>
```

### Cross-Origin Communication

Use `postMessage` for the iframe to communicate with the parent:

```javascript
// In the iframe (your SaaS)
window.parent.postMessage({ type: 'todoCreated', id: 123 }, 'https://acme.com');

// In the parent (customer's app)
window.addEventListener('message', (event) => {
    if (event.origin !== 'https://yoursaas.com') return;
    if (event.data.type === 'todoCreated') {
        console.log('Todo created:', event.data.id);
    }
});
```

### Strict CSP

Set strict Content Security Policy headers on your embed:

```
Content-Security-Policy:
  default-src 'self';
  frame-ancestors https://acme.com https://*.acme.com;
```

This prevents your SaaS from being embedded by unauthorized domains.

## 6.6 Anti-Patterns at Scale

Let me catalog the anti-patterns I've seen destroy SaaS companies. These are mistakes made by smart people under pressure. Recognize them early.

### Anti-Pattern 1: God Tenant

One tenant grows to consume 50%+ of your resources. Their failures affect everyone. Their demands drive your roadmap.

**Symptoms:**
- One tenant's name appears in 50% of support tickets.
- Their database partition is 10x larger than the next largest.
- They demand custom features that don't generalize.

**Solution:** Move them to a dedicated silo. Charge them accordingly. If they refuse, accept that you may need to fire them.

### Anti-Pattern 2: The Shared Schema That Wasn't

You start with "shared schema, we'll add per-tenant customization later." Three years later, you have 200 conditional columns (`acme_custom_field_1`, `globex_custom_field_2`) and no two tenants use the same set.

**Symptoms:**
- Schema migrations take days.
- Most columns are NULL for most tenants.
- New tenants request fields that already exist with different names.

**Solution:** Use JSON columns for tenant-specific data. Or move per-tenant customization to a separate metadata layer.

### Anti-Pattern 3: Cross-Tenant Joins in the Wild

You discover that the analytics dashboard joins across tenants without filtering. It's been running for a year. Some customers may have seen other customers' data.

**Symptoms:**
- An admin dashboard returns aggregate data without tenant filtering.
- A "recent activity" feed shows all tenants' activity.
- An export feature lets users download "their data" — but actually downloads everyone's.

**Solution:** Audit every query against tenant-scoped tables. Use static analysis to detect queries missing `TenantId` filters. Add automated tests.

### Anti-Pattern 4: Tenant in URL, Tenant from JWT, Tenant in DB — Pick Three

You have three sources of tenant identity: URL subdomain, JWT claim, and database lookup. They sometimes disagree. The application uses different ones in different code paths. Data leaks happen.

**Symptoms:**
- Tests pass in isolation but fail in production.
- "How did tenant A see tenant B's data?" incidents recur.
- Developers add `if (urlTenant != jwtTenant) throw` checks in some endpoints but not others.

**Solution:** Pick one source of truth (JWT claim). Resolve it once, in middleware. Never read tenant from anywhere else.

### Anti-Pattern 5: The Multi-Tenant Migration That Wasn't

You decided to migrate from shared-DB to DB-per-tenant. Six months later, half the tenants are migrated, the other half are on the old system, and the code has `if (tenant.HasOwnDb) { ... } else { ... }` everywhere.

**Symptoms:**
- Feature development is paralyzed.
- Bugs are reported "only for migrated tenants" or "only for unmigrated ones."
- The migration is "almost done" for the third quarter in a row.

**Solution:** Don't start a migration you can't finish in one quarter. Migrate all tenants in one big push (with careful staging). Or don't migrate at all.

### Anti-Pattern 6: The Cache That Lies

Your cache returns stale data. A user updates their profile, but the dashboard still shows the old name for 5 minutes. The user thinks the save didn't work. They re-enter their data. The cache finally updates. Now there are two records.

**Symptoms:**
- Support tickets about "I changed X but it didn't save."
- Users creating duplicate records because they think the first one didn't save.
- Data inconsistency between cache and DB.

**Solution:** Invalidate cache on every write. Use write-through cache patterns. Accept eventual consistency explicitly, and communicate it to users ("changes may take up to 1 minute to appear").

### Anti-Pattern 7: Background Job Spaghetti

You have 50 background jobs. They share a single queue. A slow job blocks all others. Jobs depend on each other in undocumented ways. A job fails silently for weeks.

**Symptoms:**
- "Why didn't the welcome email send?" — discovered 3 weeks later.
- Job A and Job B both update the same record; whichever runs second wins.
- One tenant's slow job delays every other tenant's jobs.

**Solution:** Per-tenant or per-tier queues. Idempotent jobs. Dead-letter queues. Monitoring on every job's success rate.

### Anti-Pattern 8: The Feature Flag Spaghetti

You have 200 feature flags. Some are stale (the feature shipped years ago). Some are emergency kill switches that never got cleaned up. Some are per-tenant overrides that one customer demanded and then forgot about. No one knows which flags are active.

**Symptoms:**
- A flag's "default" is `true` but the override table says `false` for 3 tenants.
- Removing a flag breaks something because it's still being checked.
- New hires can't figure out which features are enabled.

**Solution:** Audit flags quarterly. Delete stale ones. Document active ones. Make flag cleanup part of feature completion.

### Anti-Pattern 9: The Status Page That Lies

Your status page says "All Systems Operational" while customers complain on Twitter. Your monitoring missed the issue because it checks the wrong thing.

**Symptoms:**
- Customers open tickets before your monitoring alerts.
- Status page updates lag incidents by hours.
- "Synthetic" monitoring passes while real users fail.

**Solution:** Monitor real user metrics (RUM). Alert on error rate, latency, and business metrics (signups, logins). Sync status page automatically from monitoring.

### Anti-Pattern 10: The Custom Domain SSL Renewal Disaster

You provision custom domain SSL certificates with Let's Encrypt. They expire every 90 days. You forgot to set up auto-renewal. One day, 50 customers' custom domains go down simultaneously.

**Symptoms:**
- Customer panic at 2 AM.
- Manual certificate renewal for 50 domains takes 8 hours.
- Some customers can't access their data for a day.

**Solution:** Auto-renewal is mandatory. Monitor certificate expiration. Alert 30 days, 7 days, and 1 day before expiry. Test the renewal process monthly.

## 6.7 The Future of SaaS

Where is SaaS heading? A few predictions:

### AI-Native SaaS

Every SaaS will have AI features. The architectures from Section 6.3 will become standard. Per-tenant LLM budgets, RAG pipelines, vector stores, and model fine-tuning will be table stakes.

### Vertical AI

General-purpose AI (ChatGPT) is horizontal. The next wave is **vertical AI**: AI specialized for specific industries (legal, healthcare, finance). Vertical AI SaaS will use domain-specific models, fine-tuned on industry data, with regulatory compliance built in.

### Multi-Model SaaS

Today's SaaS use one database (SQL or NoSQL). Tomorrow's SaaS will use multiple: SQL for transactions, vector DB for search, graph DB for relationships, time-series DB for metrics. The application layer abstracts over all of them.

### Embedded Finance

SaaS will increasingly include financial services: banking, lending, payments. Stripe's recent products (Capital, Issuing, Treasury) are examples. The architecture must handle regulatory compliance for finance alongside SaaS functionality.

### Serverless Multi-Tenancy

Serverless (Azure Functions, AWS Lambda) is well-suited to multi-tenancy. Per-tenant isolation is easier (each tenant gets their own function app). Cost scales with usage. Cold-start concerns remain, but they're shrinking.

### Edge-First SaaS

Cloudflare Workers, Vercel Edge Functions, and Deno Deploy push computation to the edge. Multi-tenant SaaS can run in 300+ locations, serving each user from the nearest one. Data residency becomes a real challenge.

### Compliance-as-a-Service

SOC 2, HIPAA, GDPR, ISO 27001 — compliance is increasingly complex. SaaS platforms will offer compliance as a feature: "we're SOC 2 compliant, so you can inherit our controls." This will be a competitive moat.

## 6.8 Stage 6 Summary

You've mastered:

- Event sourcing in multi-tenant systems.
- CQRS with separate read/write stores.
- Multi-tenant AI inference with per-tenant isolation.
- Real-time collaboration with SignalR.
- Embedded SaaS architecture.
- Ten anti-patterns that kill SaaS at scale.
- The future of SaaS (AI-native, vertical AI, multi-model, embedded finance).

**You are now a SaaS architect.** You can design, build, and operate multi-tenant SaaS at any scale, from MVP to enterprise.

---

# Appendix

## A.1 Glossary (Quick Reference)

| Term | Definition |
|---|---|
| **SaaS** | Software as a Service — subscription software hosted by vendor. |
| **Tenant** | Organizational boundary grouping one customer's data. |
| **TenantId** | Globally unique identifier for a tenant. |
| **Multi-tenancy** | One app instance serves many tenants. |
| **Single-tenancy (Silo)** | Each tenant gets a dedicated app instance. |
| **Hybrid tenancy** | Mix of multi-tenant and single-tenant. |
| **Plan / Tier** | Pricing level (Free, Starter, Pro, Enterprise). |
| **Subscription** | Recurring billing relationship. |
| **Onboarding** | Process of a new tenant signing up. |
| **Provisioning** | Creating resources for a new tenant. |
| **Deprovisioning** | Removing resources when tenant cancels. |
| **Tenant isolation** | Guarantee one tenant can't see another's data. |
| **Noisy neighbor** | Tenant whose usage degrades others' service. |
| **TenantContext** | Ambient object holding current tenant's info. |
| **Tenant resolution** | Identifying which tenant an HTTP request belongs to. |
| **Discriminator column** | `TenantId` column on a database table. |
| **Global query filter** | EF Core feature for automatic WHERE clauses. |
| **JWT** | JSON Web Token — signed token with claims. |
| **OIDC** | OpenID Connect — auth protocol on OAuth 2.0. |
| **SSO** | Single Sign-On — log in with company's IdP. |
| **SAML** | Older SSO protocol, still common in enterprise. |
| **IdP** | Identity Provider (Entra ID, Okta, Auth0). |
| **Rate limiting** | Restricting API calls per time period. |
| **Feature flag** | Toggle that enables/disables functionality at runtime. |
| **Outbox pattern** | Reliable event publishing with DB changes. |
| **CQRS** | Command Query Responsibility Segregation. |
| **Sharding** | Splitting DB across servers by tenant ID. |
| **Read replica** | Read-only DB copy for scaling reads. |
| **SOC 2** | Security compliance certification. |
| **HIPAA** | US healthcare data protection law. |
| **GDPR** | EU data protection law. |
| **Data residency** | Data stored in specific geographic region. |
| **Churn** | Rate at which customers cancel. |
| **MRR / ARR** | Monthly/Annual Recurring Revenue. |
| **ARPU** | Average Revenue Per User. |
| **CAC** | Customer Acquisition Cost. |
| **LTV** | Customer Lifetime Value. |
| **RTO** | Recovery Time Objective. |
| **RPO** | Recovery Point Objective. |
| **ADR** | Architecture Decision Record. |
| **BYOK** | Bring Your Own Key (encryption). |

## A.2 The 100 Most Common SaaS Mistakes

### Tenancy Model Mistakes (1–10)

1. Starting single-tenant and planning to migrate later.
2. Choosing DB-per-tenant for a consumer app.
3. Choosing shared DB for a healthcare app without per-tenant encryption.
4. Forgetting to plan for noisy neighbors.
5. Treating all tenants identically.
6. Using tenant slug as primary key (use Guid).
7. Allowing tenant ID to be updated.
8. Backfilling TenantId to NULL in historical data.
9. Not testing cross-tenant isolation.
10. Trusting client-supplied tenant ID.

### Data Layer Mistakes (11–25)

11. Adding TenantId only to "important" tables.
12. Not adding TenantId to indexes.
13. Forgetting TenantId in `IgnoreQueryFilters` paths.
14. Allowing TenantId to be updated.
15. Storing tenant ID as a string (slug) instead of Guid.
16. Forgetting TenantId in raw SQL queries.
17. Using `TenantId` in URLs without verifying ownership.
18. Backfilling TenantId to NULL.
19. Not testing cross-tenant isolation.
20. Cache keys without tenant prefix.
21. Cache invalidation without tenant scope.
22. In-proc cache in multi-server deployments.
23. Caching PII without considering GDPR.
24. Noisy neighbor in cache.
25. Search index without tenant filter.

### Authentication Mistakes (26–35)

26. Putting email in JWT without tenant scope.
27. Long-lived JWTs without refresh tokens.
28. Storing refresh tokens in plaintext.
29. Allowing refresh tokens to mint tokens for a different tenant.
30. Not invalidating sessions on tenant suspension.
31. Reusing user IDs across tenants.
32. Trusting `tenant_id` from the client.
33. Not enforcing MFA for admin roles.
34. Not killing sessions on password change.
35. Allowing unlimited login attempts.

### Authorization Mistakes (36–45)

36. Using role names in policies instead of permissions.
37. Not checking tenant ownership on resource access.
38. Returning 403 instead of 404 for cross-tenant access.
39. Caching authorization decisions across tenants.
40. Not authorizing background jobs.
41. Trusting client-supplied role claims.
42. Not revoking permissions on role change.
43. Over-privileged service accounts.
44. Hard-coded admin checks.
45. Not auditing permission changes.

### Background Job Mistakes (46–55)

46. Not capturing tenant ID when enqueuing.
47. Using `AsyncLocal<T>` across `await` boundaries incorrectly.
48. Not idempotent jobs.
49. Running all tenants' jobs in one queue.
50. Not tracking failures per tenant.
51. No per-tenant concurrency limits.
52. Retry storms.
53. Silent job failures.
54. Jobs that block the request thread.
55. Jobs that share DbContext across retries.

### Observability Mistakes (56–65)

56. Logs without tenant ID.
57. Metrics aggregated across tenants.
58. No per-tenant alerting.
59. Correlation IDs that don't propagate to background jobs.
60. Audit logs without immutability.
61. Not tracking per-tenant cost.
62. Alert fatigue.
63. No business metrics.
64. Logs without correlation IDs.
65. Traces that break at service boundaries.

### Security Mistakes (66–80)

66. SSRF from webhook URLs.
67. Allowing arbitrary redirects.
68. HTML emails with tenant-provided content without sanitization.
69. Custom domain verification without ownership check.
70. Webhook signatures not verified.
71. Encryption keys in source control.
72. Per-tenant encryption keys stored alongside the data they encrypt.
73. Not rotating keys after an employee leaves.
74. Not using HTTPS internally.
75. Weak TLS configurations.
76. Not parameterizing SQL.
77. Not sanitizing user HTML.
78. Storing API keys in plain text.
79. Logging secrets.
80. Not using HSTS.

### Operational Mistakes (81–90)

81. Schema migrations that take downtime.
82. Running migrations across all shards simultaneously.
83. No rollback plan for migrations.
84. Not testing disaster recovery.
85. No runbook for "tenant X is broken" scenarios.
86. Cross-tenant analytics breaking tenant isolation.
87. Deprovisioning without retention period.
88. Noisy neighbors among free-tier users.
89. No automated noisy-neighbor detection.
90. Status page that lies.

### Business / Product Mistakes (91–100)

91. Free tier too generous.
92. Free tier too restrictive.
93. Pricing per user when value isn't per user.
94. Not planning for tier upgrades.
95. No upgrade path from free to paid.
96. No downgrade path with feature gating.
97. Not tracking per-tenant cost vs. revenue.
98. Customer success has no visibility into per-tenant metrics.
99. No proactive churn intervention.
100. Treating all customers the same.

## A.3 The 100 Best Practices for SaaS

### Architecture (1–15)

1. Design for multi-tenancy from day one.
2. Use opaque Guid tenant IDs.
3. Make TenantId immutable after insert.
4. Use composite primary keys starting with TenantId.
5. Use global query filters.
6. Enforce TenantId in SaveChangesAsync.
7. Throw if TenantContext is null in tenant-scoped code.
8. Use the hybrid model for enterprise.
9. Keep a separate "master" database for tenant registry.
10. Prefer async everywhere.
11. Make every layer tenant-aware.
12. Use AsyncLocal<T> for tenant context.
13. Capture tenant ID when enqueuing background jobs.
14. Re-establish tenant context at job start.
15. Use ITenantContextAccessor everywhere, never static.

### Authentication (16–30)

16. Always include tenant_id in JWTs.
17. Use short-lived access tokens (15 min) + refresh tokens.
18. Bind refresh tokens to a specific tenant.
19. Rotate refresh tokens on each use.
20. Store refresh tokens hashed.
21. Kill all sessions when tenant is suspended.
22. Use permissions in policies, not roles.
23. Verify tenant ownership on every resource access.
24. Return 404, not 403, for cross-tenant access.
25. Enforce MFA for admin roles.
26. Use SSO for enterprise customers.
27. Provide social login for B2C.
28. Use PKCE for OAuth flows.
29. Validate JWT signatures.
30. Set short clock skew on JWT validation.

### Data Access (31–45)

31. Every multi-tenant table has a TenantId column.
32. Every multi-tenant index starts with TenantId.
33. Use EF Core global query filters.
34. Audit every raw SQL query for missing tenant filter.
35. Use IgnoreQueryFilters only in admin code with explicit auth.
36. Never expose TenantId in client-facing APIs.
37. Use IDbContextFactory<T> for database-per-tenant.
38. Bound connection pool size per tenant.
39. Use read replicas for read-heavy workloads.
40. Shard by tenant ID at scale.
41. Use the outbox pattern for reliable event publishing.
42. Make migrations idempotent.
43. Use online migrations (expand-and-contract).
44. Test migrations against production-like data.
45. Back up before every migration.

### Caching (46–55)

46. Prefix every cache key with tenant:{id}:.
47. Use distributed cache (Redis) in multi-server deployments.
48. Per-tenant cache invalidation events.
49. Rate-limit cache writes per tenant.
50. Don't cache PII without a deletion plan.
51. Use cache-aside for read-heavy data.
52. Use write-through for write-heavy data.
53. Set explicit TTLs.
54. Monitor cache hit rates.
55. Have a cache warmup strategy.

### Background Jobs (56–65)

56. Capture tenant ID at enqueue time.
57. Re-establish tenant context at job start.
58. Make jobs idempotent.
59. Use per-tenant or per-tier queues.
60. Track failures per tenant.
61. Set per-tenant concurrency limits.
62. Use dead-letter queues for failed jobs.
63. Monitor job success rates.
64. Set explicit timeouts.
65. Log job start, end, and duration.

### Observability (66–75)

66. Every log line includes TenantId.
67. Every metric is labeled with tenant_id.
68. Every trace span includes tenant attributes.
69. Per-tenant alerting on error rate, latency, usage.
70. Correlation IDs propagate through background jobs.
71. Audit logs are append-only and immutable.
72. Audit logs include actor, action, entity, changes, IP, timestamp.
73. Audit log retention: hot 90 days, cold 7 years.
74. Track per-tenant cost vs. revenue.
75. Monitor business metrics (signups, MRR, churn).

### Security (76–90)

76. Parameterize all SQL.
77. Sanitize all user-provided HTML.
78. Verify webhook signatures.
79. Block private IP ranges in outbound HTTP.
80. Encrypt at rest (TDE, SSE).
81. Encrypt in transit (TLS 1.2+).
82. Per-tenant encryption keys for high-security tenants.
83. Rotate keys annually.
84. Use HSM or Key Vault for master keys.
85. Penetration test annually.
86. SOC 2 Type II for enterprise sales.
87. Rate limit login attempts.
88. Use CAPTCHA on signup forms.
89. Implement CSP headers.
90. Set HSTS headers.

### Operations (91–100)

91. Online schema migrations (expand-and-contract).
92. Migrate shard by shard, not all at once.
93. Every migration has a rollback plan.
94. Test disaster recovery quarterly.
95. Runbooks for common incidents.
96. Per-tenant rate limits enforced.
97. Per-tenant resource quotas.
98. Automated noisy-neighbor detection.
99. Blue-green or canary deployments.
100. Feature flags for risky changes.

## A.4 50 SaaS Architecture Interview Questions

### Junior (1–10)

1. What is multi-tenancy?
2. What is the difference between a user and a tenant?
3. Name three ways to identify the tenant for an HTTP request.
4. Why does every table need a TenantId column?
5. What is a global query filter in EF Core?
6. What does SaaS stand for?
7. Why are GUIDs recommended for tenant IDs?
8. What is a feature flag?
9. Why should cache keys include the tenant ID?
10. What is the noisy neighbor problem?

### Mid-Level (11–25)

11. Compare shared-database vs database-per-tenant.
12. How do you handle tenant context in a background job?
13. What is the noisy neighbor problem, and how do you mitigate it?
14. Why should cache keys include the tenant ID?
15. Explain the expand-and-contract migration pattern.
16. How do you verify a Stripe webhook?
17. What is `IgnoreQueryFilters` and when do you use it?
18. Compare in-process rate limiting vs distributed rate limiting.
19. Why return 404 instead of 403 for cross-tenant access?
20. What is `AsyncLocal<T>` and why is it used for tenant context?
21. How do you handle per-tenant feature flags?
22. Explain tenant onboarding.
23. What is the difference between SOC 2 and HIPAA?
24. How do you handle tenant suspension?
25. What is tenant deprovisioning?

### Senior (26–40)

26. Design a tenant-aware connection pool for 1000 databases.
27. How do you migrate from shared-DB to DB-per-tenant without downtime?
28. Design a hybrid tenancy model.
29. How do you handle cross-shard analytics?
30. Design a per-tenant rate limiter that supports 1000 tenants and 10 servers.
31. How do you implement audit logging without performance degradation?
32. Compare Stripe licensed vs metered pricing.
33. How do you implement GDPR right-to-be-forgotten in a multi-tenant app?
34. Design a custom domain feature for tenants.
35. How do you test cross-tenant isolation?
36. Design a per-tenant SSO with SAML.
37. How do you implement per-tenant encryption keys?
38. Design a tenant-aware vector store for RAG.
39. How do you handle tenant context in SignalR?
40. Design a tenant-aware LLM service with rate limits.

### Architect (41–50)

41. Design a SaaS that scales from 10 tenants to 1 million tenants.
42. How do you design for eventual consistency between write store and read store in CQRS?
43. Design a multi-tenant event-sourced system.
44. How do you migrate a legacy on-premise single-tenant app to a multi-tenant SaaS?
45. Design a per-tenant AI inference pipeline.
46. How do you handle a tenant's request to "export all my data"?
47. Design a tenant-aware notification system (email, SMS, push, in-app).
48. How do you architect a SaaS that supports both white-label and embedded deployment?
49. Design a multi-region SaaS with data residency.
50. How do you convince leadership to invest in multi-tenancy before having multiple customers?

## A.5 SaaS Learning Roadmap

### Stage 1: Foundations (0–6 months)

- ASP.NET Core minimal APIs, middleware, DI
- EF Core (migrations, LINQ, relationships)
- SQL fundamentals (indexes, joins, transactions)
- HTML/CSS/JavaScript basics
- Authentication basics (cookies, JWT)

**Practice:** Build a single-tenant to-do app with auth. Deploy to Azure.

### Stage 2: Multi-Tenancy Basics (6–12 months)

- Tenant resolution middleware
- EF Core global query filters
- Tenant context with AsyncLocal<T>
- Stripe integration (checkout, webhooks)
- Basic rate limiting

**Practice:** Convert the to-do app to multi-tenant. Add Stripe billing.

### Stage 3: Production SaaS (1–2 years)

- Distributed caching (Redis)
- Background jobs (Hangfire, Coravel)
- Search (Elasticsearch, Meilisearch)
- Observability (Serilog, OpenTelemetry, Prometheus)
- Feature flags
- Custom domains and SSL

**Practice:** Add search, jobs, audit logging. Deploy to Kubernetes.

### Stage 4: Enterprise SaaS (2–4 years)

- SSO (SAML, OIDC)
- Per-tenant encryption keys (Key Vault)
- Hybrid tenancy model
- Sharding
- Compliance (SOC 2, HIPAA, GDPR)
- Multi-region deployment

**Practice:** Add SSO. Implement per-tenant DBs for enterprise tier.

### Stage 5: SaaS Architect (4+ years)

- Capacity planning
- Cost optimization
- Vendor selection
- Team leadership
- Incident response
- Customer success alignment

**Practice:** Architect a SaaS from scratch for a real business. Mentor a team.

## A.6 Recommended Resources

### Books

- **Designing Data-Intensive Applications** — Martin Kleppmann
- **Software Architecture: The Hard Parts** — Neal Ford et al.
- **Building Microservices** — Sam Newman
- **The Phoenix Project** — Gene Kim et al.
- **Database Design for Mere Mortals** — Michael J. Hernandez
- **Streaming Systems** — Reuven Lax et al.
- **Domain-Driven Design** — Eric Evans
- **Implementing Domain-Driven Design** — Vaughn Vernon

### Blogs & Newsletters

- The SaaS Playbook (Christoph Janz)
- Lenny's Newsletter (Lenny Rachitsky)
- SaaStr
- The .NET Blog (Microsoft)
- Jimmy Bogard's blog
- Khalid Abuhakmeh's blog
- Scott Hanselman's blog

### YouTube Channels

- Nick Chapsas (.NET deep dives)
- Milan Jovanovic (.NET patterns)
- CodeOpinion (Derek Comartin — architecture)
- Julio Casal (.NET tutorials)
- Les Jackson (.NET microservices)

### Open-Source Reference Apps

- **eShopOnContainers** — Microsoft's reference microservices app
- **CleanArchitecture** (Jason Taylor) — Clean Architecture template
- **Modular Monolith with DDD** (Kamil Grzybek)
- **SaaSKit** — open-source SaaS starter kit
- **Finbuckle.MultiTenant** — multi-tenancy library

### Practice Exercises

- Build a multi-tenant URL shortener.
- Build a multi-tenant blog platform with per-tenant custom domains.
- Build a multi-tenant API gateway with per-tenant rate limits.
- Migrate a single-tenant .NET app to multi-tenant.
- Add SSO to an existing SaaS using SustainsYS.Saml2.

### Communities

- r/dotnet on Reddit
- .NET Discord server
- SaaS Subreddit
- Indie Hackers
- Hacker News

---

## Final Words

If you've read this guide from Stage 0 to here, you've gone from "what is SaaS?" to "I can architect multi-region, multi-tenant, AI-native SaaS platforms." That's a journey most engineers never complete.

A few final principles to carry with you:

1. **Multi-tenancy is a worldview, not a feature.** It touches every layer. Design for it from day one.

2. **The TenantId is sacred.** Tag every row. Filter every query. Cache every key with it. Log every line with it.

3. **No tenant is more important than the platform.** A noisy neighbor that consumes 50% of resources must be moved to a silo, even if they're your biggest customer.

4. **Observability is non-negotiable.** A SaaS without per-tenant metrics is a SaaS flying blind.

5. **Security is a feature.** A single cross-tenant data leak can destroy customer trust permanently. Treat isolation as a first-class concern.

6. **The simplest architecture that works is the best architecture.** Don't reach for event sourcing, CQRS, or microservices until you've outgrown simpler patterns. Complexity compounds; keep it minimal.

7. **Customers come first.** Every architectural decision should ultimately serve the customer. If a "clean" architecture slows down feature delivery, the architecture is wrong.

8. **Never stop learning.** The SaaS landscape changes fast. What was best practice in 2020 may be an anti-pattern in 2025. Read, attend conferences, talk to other architects.

Build well. Ship often. Onboard the next tenant with confidence. The world needs more well-architected SaaS — go build it.

---

**End of Guide**

*This guide is approximately 25,000 words and covers 7 progressive stages from absolute beginner to SaaS architect. It is designed to be read top-to-bottom over 3–6 months, with hands-on practice at each stage.*
