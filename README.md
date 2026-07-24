# The Complete Guide to Multi-Tenancy and Building SaaS Applications in .NET

### From Single-Tenant Web Apps to Cloud-Native Multi-Tenant SaaS Platforms

> **A principal-level handbook for .NET developers building (or migrating to) Software-as-a-Service.**
> Every architectural decision is explained not just by *what* it is, but by *why* it exists, *what problems it solves*, *when to use it*, *when to avoid it*, and *what trade-offs you accept* when you choose it. Code samples target modern .NET (8/9), EF Core 8, ASP.NET Core minimal APIs, and Azure / AWS cloud primitives.

---

## Table of Contents

1. [Introduction to SaaS & Multi-Tenancy](#1-introduction-to-saas--multi-tenancy)
2. [What is a Tenant?](#2-what-is-a-tenant)
3. [SaaS vs Traditional On-Premise Software](#3-saas-vs-traditional-on-premise-software)
4. [Single-Tenancy vs Multi-Tenancy](#4-single-tenancy-vs-multi-tenancy)
5. [Multi-Tenancy Models](#5-multi-tenancy-models)
6. [Choosing a Tenancy Model](#6-choosing-a-tenancy-model)
7. [Tenant Identification Strategies](#7-tenant-identification-strategies)
8. [Tenant Resolution Middleware](#8-tenant-resolution-middleware)
9. [The Tenant Context Pattern](#9-the-tenant-context-pattern)
10. [Data Isolation Strategies](#10-data-isolation-strategies)
11. [Database-per-Tenant Pattern](#11-database-per-tenant-pattern)
12. [Shared Database with Tenant Discriminator](#12-shared-database-with-tenant-discriminator)
13. [EF Core Multi-Tenancy (Global Query Filters)](#13-ef-core-multi-tenancy-global-query-filters)
14. [Hybrid Tenancy Model](#14-hybrid-tenancy-model)
15. [Tenant-Aware Connection Routing](#15-tenant-aware-connection-routing)
16. [Authentication in Multi-Tenant SaaS](#16-authentication-in-multi-tenant-saas)
17. [User-Tenant Mapping](#17-user-tenant-mapping)
18. [Role-Based Access Control per Tenant](#18-role-based-access-control-per-tenant)
19. [Claims-Based Identity & JWT](#19-claims-based-identity--jwt)
20. [OpenID Connect & OAuth 2.0](#20-openid-connect--oauth-20)
21. [ASP.NET Core Identity vs Entra ID vs Auth0 vs Clerk](#21-aspnet-core-identity-vs-entra-id-vs-auth0-vs-clerk)
22. [Tenant Onboarding & Provisioning](#22-tenant-onboarding--provisioning)
23. [Tenant Configuration & Customization](#23-tenant-configuration--customization)
24. [Feature Management & Feature Flags](#24-feature-management--feature-flags)
25. [Billing & Subscription Management](#25-billing--subscription-management)
26. [Stripe Integration in .NET](#26-stripe-integration-in-net)
27. [Usage-Based Billing](#27-usage-based-billing)
28. [Rate Limiting & Throttling per Tenant](#28-rate-limiting--throttling-per-tenant)
29. [Storage Isolation (Blob, File, CDN)](#29-storage-isolation-blob-file-cdn)
30. [Caching per Tenant](#30-caching-per-tenant)
31. [Background Jobs per Tenant](#31-background-jobs-per-tenant)
32. [Search per Tenant](#32-search-per-tenant)
33. [Logging, Monitoring & Observability](#33-logging-monitoring--observability)
34. [Audit Logging per Tenant](#34-audit-logging-per-tenant)
35. [Security Considerations](#35-security-considerations)
36. [Data Encryption & Key Management](#36-data-encryption--key-management)
37. [GDPR, Compliance & Data Residency](#37-gdpr-compliance--data-residency)
38. [Scaling Multi-Tenant Systems](#38-scaling-multi-tenant-systems)
39. [Database Sharding](#39-database-sharding)
40. [Migration: Single-Tenant → Multi-Tenant](#40-migration-single-tenant--multi-tenant)
41. [Testing Multi-Tenant Apps](#41-testing-multi-tenant-apps)
42. [Real-World SaaS Examples](#42-real-world-saas-examples)
43. [Common Mistakes](#43-common-mistakes)
44. [Best Practices](#44-best-practices)
45. [SaaS Architecture Interview Questions](#45-saas-architecture-interview-questions)
46. [SaaS Learning Roadmap](#46-saas-learning-roadmap)
47. [Summary](#47-summary)

---

## 1. Introduction to SaaS & Multi-Tenancy

If you have ever built a web application for a single customer — a CRM for one company, a booking tool for one hotel, an inventory system for one warehouse — you have built a **single-tenant application**. The application runs in one environment, the database holds one customer's data, and every deployment serves exactly one organization. This model is simple, easy to reason about, and economically catastrophic at scale.

The reason is **unit economics**. A single-tenant application has a fixed cost per customer: one server (or one Kubernetes namespace), one database, one set of monitoring alerts, one set of security reviews. If your customer pays $500 per month and your hosting cost is $300, your gross margin is 40%. Adding a second customer doubles your revenue *and* doubles your cost. You never reach the economies of scale that make software businesses valuable. SaaS, by contrast, allows one deployment to serve hundreds or thousands of customers, spreading the infrastructure cost across the customer base until the marginal cost of an additional tenant approaches zero.

**Software-as-a-Service (SaaS)** is the delivery model where a single application instance serves multiple customers ("tenants") over the internet, on a subscription basis. **Multi-tenancy** is the architectural technique that makes SaaS economically viable: the application, database, infrastructure, and operational overhead are shared across tenants, while each tenant's data and configuration remain logically isolated.

This guide is written for .NET developers who need to either (a) build a new SaaS product from scratch, or (b) migrate an existing single-tenant .NET application to a multi-tenant model. The principles here apply whether you are building a B2B SaaS (e.g., a help-desk tool sold to companies), a B2C SaaS (e.g., a fitness app sold to individuals), or a vertical SaaS (e.g., an electronic health records system sold to clinics).

A warning before we begin: **multi-tenancy is not a feature you can bolt on later**. It touches every layer of the application — authentication, data access, caching, background jobs, logging, billing, deployment, security. Adding multi-tenancy to a single-tenant codebase is a rewrite in all but name. If you suspect your product will ever serve more than one customer, design for multi-tenancy from day one. The cost of designing for multi-tenancy up front is a few extra abstractions; the cost of retrofitting it is months of refactoring and one or two data breaches along the way.

The .NET ecosystem has first-class support for multi-tenancy through libraries like **Finbuckle.MultiTenant**, **SaaSKit**, and **AbpStudio**, alongside native primitives like EF Core global query filters, `HttpContext`, middleware, and dependency injection. This guide uses these primitives where possible and reaches for libraries only when the primitives are insufficient.

---

## 2. What is a Tenant?

A **tenant** is a logical boundary that groups together all the data, users, configuration, and resources belonging to one customer of a SaaS application. In a B2B SaaS, a tenant is typically a company or organization (e.g., "Acme Corp has 50 users who all share Acme's data"). In a B2C SaaS, a tenant might be an individual user (e.g., "Alice's photo library is one tenant; Bob's is another"). In a vertical SaaS, a tenant might be a clinic, a franchise, a department, or any other organizational unit.

The defining property of a tenant is **isolation**: data belonging to tenant A must never be visible to tenant B, even though both tenants use the same application code and (often) the same database. This isolation must hold across every layer — database rows, cached objects, files in blob storage, log entries, background job queues, search indexes, audit trails.

A tenant is **not** the same as a user. A tenant contains many users; a user belongs to (typically) one tenant. The relationship between users and tenants is one of the most important design decisions in a SaaS application, and we cover it in detail in [Section 17](#17-user-tenant-mapping).

A tenant is also **not** the same as a subscription or a plan. A tenant may have multiple subscriptions (e.g., a free trial and a paid plan), and a subscription may span multiple tenants (rare, but possible in holding-company scenarios). Keep these concepts separate in your domain model; conflating them leads to painful refactors when the business model changes.

### Tenant Identity

Every tenant has a stable, globally unique identifier (`TenantId`). This ID is the primary key by which the application routes data to the right place. It should be:

- **Immutable.** Tenants may be renamed, but their ID never changes. (Renaming a tenant is a branding exercise, not a data migration.)
- **Globally unique.** Even in sharded or partitioned systems, no two tenants share an ID.
- **Opaque.** Use a `Guid` or a ULID, not the tenant's domain name or email. Opaque IDs survive rebranding and don't leak information.
- **Indexed.** Every multi-tenant table includes `TenantId` as the first column of its primary key and every secondary index. This is non-negotiable.

### Tenant Metadata

Beyond the ID, a tenant carries metadata: display name, plan tier, billing customer ID, feature flags, custom domain, branding colors, locale, time zone, data residency region, and so on. This metadata lives in a `Tenants` table (or equivalent) and is loaded into a `TenantContext` object at the start of every request. We cover this in [Section 9](#9-the-tenant-context-pattern).

---

## 3. SaaS vs Traditional On-Premise Software

| Aspect | Traditional On-Premise | SaaS |
|---|---|---|
| **Deployment** | Customer installs software on their own servers | Vendor hosts the software; customer accesses via browser/API |
| **Upgrades** | Customer upgrades manually, often lags by years | Vendor upgrades continuously; all customers on latest version |
| **Pricing** | Large upfront license fee + annual maintenance | Monthly/annual subscription, often tiered |
| **Customization** | Heavy customization per customer | Limited customization; configuration-driven |
| **Data location** | Customer's data center | Vendor's cloud |
| **Scalability** | Customer's responsibility | Vendor's responsibility |
| **Time-to-value** | Weeks to months (install, configure, integrate) | Minutes (sign up, log in) |
| **Operational overhead** | Customer runs ops team | Vendor runs ops team |
| **Customer churn cost** | Customer keeps paying maintenance; low churn pain | Customer cancels; revenue stops immediately |
| **Engineering model** | One codebase per customer (often) | One codebase for all customers |

### Why SaaS Won

SaaS dominates modern software delivery for four reasons:

1. **Lower total cost of ownership for customers.** Customers don't need servers, DBAs, or upgrade projects. The vendor amortizes ops across all tenants.
2. **Faster innovation.** The vendor ships updates daily or weekly. Customers get new features without an upgrade cycle. Bugs are fixed centrally.
3. **Predictable revenue.** Subscription revenue is recurring and forecastable. Investors love it.
4. **Data network effects.** With all customers on one platform, the vendor can aggregate usage data, train ML models, benchmark customers against each other, and offer insights that single-tenant vendors cannot.

### What SaaS Costs the Vendor

SaaS is not free for the vendor. The costs include:

- **Multi-tenant architecture complexity.** Every feature must be tenant-aware.
- **Noisy neighbor problems.** One tenant's heavy query can slow down all others.
- **Security and compliance burden.** A breach affects all tenants, not one.
- **Upgrade risk.** A bad deploy affects all tenants simultaneously.
- **Pricing pressure.** Customers expect SaaS to be cheaper than on-prem, which compresses margins unless utilisation is high.
- **Support scale.** With thousands of tenants, support must be largely self-service.

---

## 4. Single-Tenancy vs Multi-Tenancy

The fundamental architectural choice in SaaS is **how much to share**. The two extremes are:

- **Single-tenant (Silo) model.** Each tenant gets a dedicated application instance and a dedicated database. Tenants share nothing but the source code.
- **Multi-tenant (Pool) model.** All tenants share one application instance and one database. Tenant data is distinguished by a `TenantId` column on every row.

Between these extremes are hybrid models, which we cover in [Section 5](#5-multi-tenancy-models).

### Single-Tenancy (Silo) Model

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   App #1    │  │   App #2    │  │   App #3    │
│   for A     │  │   for B     │  │   for C     │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
   ┌───▼───┐        ┌───▼───┐        ┌───▼───┐
   │ DB A  │        │ DB B  │        │ DB C  │
   └───────┘        └───────┘        └───────┘
```

**Advantages:**
- Strong isolation. One tenant's bug cannot leak another tenant's data.
- Easy per-tenant customization (different config, different feature flags, even different schema versions).
- Easy per-tenant backup and restore.
- Easy per-tenant performance tuning.
- Easy compliance with data residency requirements (deploy in the tenant's region).
- Easy to migrate a tenant to a dedicated host if they outgrow shared infra.

**Disadvantages:**
- High cost per tenant. Hosting 1000 tenants means 1000 app instances and 1000 databases.
- Operational nightmare. Upgrades must be applied to 1000 instances.
- Noisy-neighbor-free, but resource-inefficient. Each instance is mostly idle.
- Hard to do cross-tenant analytics.
- Backups, monitoring, alerting scale linearly with tenant count.

### Multi-Tenancy (Pool) Model

```
                ┌─────────────────────┐
                │  Shared Application │
                │   (serves A, B, C)  │
                └──────────┬──────────┘
                           │
                ┌──────────▼──────────┐
                │   Shared Database   │
                │  ┌─────┬─────┬───┐  │
                │  │ T:A │ T:B │T:C│  │
                │  └─────┴─────┴───┘  │
                └─────────────────────┘
```

**Advantages:**
- Low marginal cost per tenant. Adding the 1000th tenant costs almost nothing.
- Easy upgrades. One deploy updates all tenants.
- Efficient resource usage. One app server handles thousands of tenants.
- Cross-tenant analytics is trivial.

**Disadvantages:**
- Noisy neighbor problems. One tenant can degrade service for all others.
- Security risk. A bug in tenant filtering exposes every tenant's data.
- Customization is hard. Per-tenant schema changes affect everyone.
- Backup/restore is tenant-wide. Restoring one tenant's data is complex.
- Compliance with data residency is hard (data may need to be in different regions).

### The Pragmatic Middle

Most production SaaS applications use a **hybrid model**: shared application, shared database for most tenants, but dedicated resources (database, app instance, even dedicated cluster) for "enterprise" tenants who pay a premium for isolation. We cover this in [Section 14](#14-hybrid-tenancy-model).

---

## 5. Multi-Tenancy Models

There are four canonical multi-tenancy models. Each makes different trade-offs between isolation, cost, and operational complexity.

### Model 1: Shared Application, Shared Database (Tenant Discriminator)

All tenants share one app and one database. Every table has a `TenantId` column. The application enforces isolation by filtering on `TenantId` in every query.

| Property | Value |
|---|---|
| Isolation | Logical only (relies on application correctness) |
| Cost per tenant | Lowest |
| Operational complexity | Lowest |
| Customization | Hard (schema is shared) |
| Backup/restore granularity | Hard (per-tenant restore is complex) |
| Best for | Cheap SaaS, B2C, products with many small tenants |
| Example | Slack, GitHub (per-org), most consumer SaaS |

### Model 2: Shared Application, Database-per-Tenant

One app instance serves all tenants, but each tenant has its own database. The app routes queries to the right database based on the current tenant.

| Property | Value |
|---|---|
| Isolation | Strong at the data layer; shared at the app layer |
| Cost per tenant | Moderate (database overhead) |
| Operational complexity | Moderate (schema migrations across N databases) |
| Customization | Easy (per-tenant schema) |
| Backup/restore granularity | Easy (per-tenant backup) |
| Best for | B2B SaaS, regulated industries, premium tiers |
| Example | Freshdesk, some Shopify tiers |

### Model 3: Separate Application Instance, Shared Database

Each tenant gets a dedicated app instance (e.g., a separate App Service or Kubernetes namespace), but they share a database. Rare in practice; combines the worst of both worlds.

| Property | Value |
|---|---|
| Isolation | App-layer isolation; shared data |
| Cost per tenant | High (app instances are expensive) |
| Operational complexity | High (deploy to N instances) |
| Best for | Edge cases (e.g., per-tenant memory limits) |
| Example | Rare; some legacy hosting providers |

### Model 4: Separate Application + Separate Database (Silo)

Each tenant gets a dedicated app instance and a dedicated database. The vendor ships the same code to each silo.

| Property | Value |
|---|---|
| Isolation | Strongest |
| Cost per tenant | Highest |
| Operational complexity | Highest |
| Customization | Easiest (per-tenant code changes possible) |
| Best for | Enterprise tiers, regulated industries, government |
| Example | Salesforce Enterprise, Microsoft Dynamics 365 (some tiers) |

### Comparison Matrix

| Criterion | Shared App + Shared DB | Shared App + DB per Tenant | Separate App + Shared DB | Separate App + Separate DB |
|---|---|---|---|---|
| **Cost efficiency** | ★★★★★ | ★★★★ | ★★ | ★ |
| **Isolation** | ★★ | ★★★★ | ★★★ | ★★★★★ |
| **Customization** | ★★ | ★★★★ | ★★★ | ★★★★★ |
| **Operational simplicity** | ★★★★★ | ★★★ | ★★ | ★ |
| **Scalability (tenant count)** | ★★★★★ | ★★★★ | ★★ | ★ |
| **Per-tenant backup** | ★ | ★★★★★ | ★ | ★★★★★ |
| **Per-tenant restore** | ★ | ★★★★★ | ★ | ★★★★★ |
| **Compliance / data residency** | ★ | ★★★★ | ★★ | ★★★★★ |
| **Noisy-neighbor risk** | ★★★★ (high risk) | ★★ | ★★★ | ★ |
| **Upgrade coordination** | ★★★★★ | ★★★ | ★★ | ★ |
| **Cross-tenant analytics** | ★★★★★ | ★★ | ★★★★★ | ★ |

---

## 6. Choosing a Tenancy Model

The right model depends on (a) your tenant count, (b) your tenants' willingness to pay for isolation, (c) regulatory requirements, and (d) your operational maturity.

### Decision Tree

```mermaid
graph TD
    A[Start] --> B{How many tenants?}
    B -->|< 50| C[Silo Model: app + DB per tenant]
    B -->|50 - 5,000| D{Do tenants require data isolation?}
    B -->|> 5,000| E{Are tenants regulated / enterprise?}
    D -->|Yes| F[Shared App + DB per Tenant]
    D -->|No| G[Shared App + Shared DB]
    E -->|Yes, premium tier| H[Hybrid: shared for SMB, silo for enterprise]
    E -->|No| G
```

### Heuristics

- **Consumer SaaS with millions of free users:** Shared App + Shared DB. You cannot afford any other model.
- **B2B SaaS with SMB customers (5–500 employees):** Shared App + Shared DB. Tenants are small; cost matters more than isolation.
- **B2B SaaS with enterprise customers (1000+ employees):** Hybrid. SMB tier on shared infra; enterprise tier on DB-per-tenant or silo.
- **Healthcare / Finance / Government:** DB-per-tenant or silo, depending on regulation. HIPAA, GDPR, FedRAMP often require data isolation.
- **Vertical SaaS with per-customer customization:** DB-per-tenant. Custom schemas are common; shared schemas become a nightmare.
- **Multi-region SaaS with data residency:** Hybrid. Each tenant pinned to a region; within a region, shared infra.

### The Hidden Cost: Future Migration

The most expensive migration in SaaS is **moving from shared-database to database-per-tenant** (or vice versa) after launch. The earlier you choose correctly, the better. If you're unsure, ask: *what is the worst-case cost of a noisy neighbor or a tenant data leak?* If the answer is "lawsuit," choose DB-per-tenant. If the answer is "a customer service ticket," shared-database is fine.

---

## 7. Tenant Identification Strategies

Before the application can isolate tenant data, it must **identify which tenant the current request belongs to**. There are four common identification strategies, often combined.

### Strategy 1: Subdomain

Each tenant gets a subdomain: `acme.yourapp.com`, `globex.yourapp.com`. The application parses the subdomain from the `Host` header and looks up the tenant by subdomain.

```http
GET /api/orders HTTP/1.1
Host: acme.yourapp.com
```

**Advantages:**
- Clean URLs.
- Works for both API and web UI.
- Easy to onboard tenants (just add a DNS record).
- Supports per-tenant SSL certificates (wildcard cert or SNI).

**Disadvantages:**
- Requires wildcard DNS and SSL.
- Tenants may want custom domains (`app.acme.com` instead of `acme.yourapp.com`); requires CNAME setup and tenant-owned SSL.
- DNS caching can slow tenant switching.

### Strategy 2: Path Prefix

Each tenant gets a path prefix: `yourapp.com/acme/orders`, `yourapp.com/globex/orders`. The application parses the first path segment.

```http
GET /acme/api/orders HTTP/1.1
Host: yourapp.com
```

**Advantages:**
- No DNS changes.
- Easy to test locally (`localhost:5000/acme/...`).
- Single SSL cert for all tenants.

**Disadvantages:**
- URLs are longer.
- Tenant switching requires URL change (harder than subdomain).
- Doesn't work well for SPAs that use the root path.

### Strategy 3: Header

Each request includes a custom header like `X-Tenant-Id: acme`. Useful for API-only services where the tenant is determined by the API key.

```http
GET /api/orders HTTP/1.1
Host: api.yourapp.com
X-Tenant-Id: acme
Authorization: Bearer <JWT>
```

**Advantages:**
- Simple to implement.
- Works for any URL structure.
- Tenant can be derived from the JWT, not the header (more secure).

**Disadvantages:**
- Not user-friendly for browsers (you'd need to inject the header via JS).
- Risk of header spoofing if not combined with authentication.

### Strategy 4: Claim in JWT

The tenant is encoded in the user's JWT as a claim. When the user authenticates, the JWT is minted with `tenant_id: acme`. The application reads the claim from the authenticated user.

```json
{
  "sub": "user-123",
  "tenant_id": "acme",
  "role": "admin",
  "exp": 1735689600
}
```

**Advantages:**
- Most secure: tenant cannot be spoofed, it's cryptographically bound to the user.
- No DNS or URL complexity.
- Works for any URL structure.

**Disadvantages:**
- Requires authentication before tenant is known.
- Switching tenants requires re-issuing the JWT.
- Doesn't work for unauthenticated flows (signup, marketing pages).

### Recommended Combination

For most B2B SaaS applications:

- **Subdomain for marketing and unauthenticated flows.** `acme.yourapp.com/login` shows Acme's branded login page.
- **JWT claim for authenticated API calls.** Once the user logs in, the JWT carries the `tenant_id`. This is the source of truth; the subdomain is just a UX convenience.
- **Custom domains for enterprise tier.** `app.acme.com` CNAMEs to `acme.yourapp.com`; the app resolves the custom domain to a tenant.

---

## 8. Tenant Resolution Middleware

Tenant resolution is the process of determining the current tenant for an incoming HTTP request. This belongs in **middleware**, executed early in the pipeline (before MVC/endpoint routing, before authorization).

### The TenantResolver

```csharp
public interface ITenantResolver
{
    Task<TenantInfo?> ResolveAsync(HttpContext context);
}

public sealed record TenantInfo(
    Guid Id,
    string Slug,
    string Name,
    string Plan,
    string? CustomDomain,
    string? Region);
```

### A Combined Resolver

A production resolver typically tries multiple strategies in order:

```csharp
public sealed class CombinedTenantResolver : ITenantResolver
{
    private readonly ITenantStore _store;
    private readonly ILogger<CombinedTenantResolver> _log;

    public CombinedTenantResolver(ITenantStore store, ILogger<CombinedTenantResolver> log)
    {
        _store = store; _log = log;
    }

    public async Task<TenantInfo?> ResolveAsync(HttpContext ctx)
    {
        // 1. Try JWT claim (most authoritative)
        var claimTenantId = ctx.User?.FindFirst("tenant_id")?.Value;
        if (Guid.TryParse(claimTenantId, out var claimId))
        {
            var t = await _store.GetByIdAsync(claimId, ctx.RequestAborted);
            if (t is not null) return t;
        }

        // 2. Try custom domain
        var host = ctx.Request.Host.Host;
        if (!host.EndsWith(".yourapp.com", StringComparison.OrdinalIgnoreCase))
        {
            var byDomain = await _store.GetByCustomDomainAsync(host, ctx.RequestAborted);
            if (byDomain is not null) return byDomain;
        }

        // 3. Try subdomain
        var subdomain = ExtractSubdomain(host, "yourapp.com");
        if (!string.IsNullOrEmpty(subdomain))
        {
            var bySlug = await _store.GetBySlugAsync(subdomain, ctx.RequestAborted);
            if (bySlug is not null) return bySlug;
        }

        // 4. Try header (for service-to-service calls)
        if (ctx.Request.Headers.TryGetValue("X-Tenant-Id", out var headerId)
            && Guid.TryParse(headerId, out var headerGuid))
        {
            var byHeader = await _store.GetByIdAsync(headerGuid, ctx.RequestAborted);
            if (byHeader is not null) return byHeader;
        }

        _log.LogWarning("Could not resolve tenant for host {Host}", host);
        return null;
    }

    private static string? ExtractSubdomain(string host, string baseDomain)
    {
        if (host.Equals(baseDomain, StringComparison.OrdinalIgnoreCase)) return null;
        if (host.EndsWith("." + baseDomain, StringComparison.OrdinalIgnoreCase))
            return host[..^("." + baseDomain).Length];
        return null;
    }
}
```

### The Middleware

```csharp
public sealed class TenantResolutionMiddleware
{
    private readonly RequestDelegate _next;
    public TenantResolutionMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext ctx, ITenantResolver resolver, ITenantContextAccessor accessor)
    {
        var tenant = await resolver.ResolveAsync(ctx);
        if (tenant is null && !IsPublicPath(ctx.Request.Path))
        {
            ctx.Response.StatusCode = StatusCodes.Status404NotFound;
            return;
        }

        if (tenant is not null)
        {
            accessor.Current = new TenantContext(tenant);
        }

        await _next(ctx);
    }

    private static bool IsPublicPath(PathString path) =>
        path.StartsWithSegments("/health") ||
        path.StartsWithSegments("/marketing") ||
        path.StartsWithSegments("/signup");
}
```

### Registration

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton<ITenantStore, CachedTenantStore>();
builder.Services.AddScoped<ITenantResolver, CombinedTenantResolver>();
builder.Services.AddScoped<ITenantContextAccessor, TenantContextAccessor>();

var app = builder.Build();

app.UseMiddleware<TenantResolutionMiddleware>();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Caching Tenant Lookups

The `ITenantStore` is queried on every request. Caching is essential:

```csharp
public sealed class CachedTenantStore : ITenantStore
{
    private readonly ITenantStore _inner;
    private readonly IMemoryCache _cache;
    private static readonly TimeSpan Ttl = TimeSpan.FromMinutes(5);

    public CachedTenantStore(ITenantStore inner, IMemoryCache cache)
    {
        _inner = inner; _cache = cache;
    }

    public Task<TenantInfo?> GetByIdAsync(Guid id, CancellationToken ct) =>
        _cache.GetOrCreateAsync($"tenant:id:{id}", entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = Ttl;
            return _inner.GetByIdAsync(id, ct);
        })!;
}
```

Cache invalidation: when a tenant's metadata changes (rename, plan upgrade, custom domain added), publish an event that clears the cache entry. Failure to invalidate leads to subtle bugs ("I changed my plan but the app still shows the old one").

---

## 9. The Tenant Context Pattern

Once the tenant is resolved, the rest of the request needs access to it. The standard pattern is an **ambient context**, scoped to the current HTTP request, accessible to every layer of the application.

### The TenantContext

```csharp
public sealed class TenantContext
{
    public TenantInfo Info { get; }
    public Guid Id => Info.Id;
    public string Slug => Info.Slug;
    public string Plan => Info.Plan;

    public TenantContext(TenantInfo info) => Info = info;
}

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

`AsyncLocal<T>` is the correct primitive here. It flows with the async execution context, so a `Task.Run` inside the request still sees the same tenant. A static field would not work — it would mix tenants across concurrent requests.

### Using the TenantContext in Services

```csharp
public sealed class OrderService
{
    private readonly IOrderRepository _orders;
    private readonly ITenantContextAccessor _tenants;

    public OrderService(IOrderRepository orders, ITenantContextAccessor tenants)
    {
        _orders = orders; _tenants = tenants;
    }

    public async Task<Guid> PlaceAsync(PlaceOrderRequest req, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException("No tenant");
        var order = new Order(tenantId, req.Items);
        await _orders.AddAsync(order, ct);
        return order.Id;
    }
}
```

### Throwing When No Tenant

Any code path that touches tenant-scoped data must throw if `ITenantContextAccessor.Current` is null. Silent failures lead to cross-tenant data leaks. The pattern is:

```csharp
var tenantId = _tenants.Current?.Id
    ?? throw new TenantNotResolvedException("Request must have a tenant context");
```

### Background Jobs and the TenantContext

`AsyncLocal<T>` does not flow into background jobs automatically. When you enqueue a job, you must capture the tenant ID explicitly and re-establish the context inside the job:

```csharp
public sealed class SendOrderEmailJob
{
    private readonly ITenantStore _tenants;
    private readonly ITenantContextAccessor _accessor;
    private readonly IEmailSender _email;

    public async Task RunAsync(Guid tenantId, Guid orderId, CancellationToken ct)
    {
        var info = await _tenants.GetByIdAsync(tenantId, ct)
            ?? throw new InvalidOperationException("Tenant not found");
        _accessor.Current = new TenantContext(info);

        // Now the rest of the code can use _accessor.Current as if in a request
        await _email.SendOrderConfirmationAsync(orderId, ct);
    }
}
```

When enqueuing:

```csharp
var tenantId = _accessor.Current?.Id ?? throw new InvalidOperationException();
await _jobs.EnqueueAsync<SendOrderEmailJob>(j => j.RunAsync(tenantId, order.Id, ct));
```

---

## 10. Data Isolation Strategies

Data isolation is the heart of multi-tenancy. There are three strategies, each with different trade-offs.

### Strategy A: Tenant Discriminator Column

Every table has a `TenantId` column. Every query filters on `TenantId`. This is the simplest and most common approach.

```sql
CREATE TABLE Orders (
    Id UNIQUEIDENTIFIER PRIMARY KEY,
    TenantId UNIQUEIDENTIFIER NOT NULL,
    CustomerId UNIQUEIDENTIFIER NOT NULL,
    Total DECIMAL(18,2) NOT NULL,
    CreatedAt DATETIME2 NOT NULL
);

CREATE INDEX IX_Orders_TenantId_CreatedAt ON Orders (TenantId, CreatedAt DESC);
```

Every multi-tenant index starts with `TenantId`. This ensures queries like "give me the latest 50 orders for tenant X" can use an index seek instead of a full scan.

### Strategy B: Separate Schema per Tenant

Each tenant gets its own PostgreSQL/SQL Server schema. Tables are named `acme.Orders`, `globex.Orders`. The application switches schema based on the current tenant.

```sql
CREATE SCHEMA acme;
CREATE SCHEMA globex;
CREATE TABLE acme.Orders (...);
CREATE TABLE globex.Orders (...);
```

This is uncommon in .NET because EF Core doesn't have great support for dynamic schemas, and the operational overhead (migrating N schemas) is high. It's more common in Java/Hibernate ecosystems.

### Strategy C: Separate Database per Tenant

Each tenant has its own database. The application routes queries to the right database based on the current tenant.

```
tenant_acme    → SQL Server database
tenant_globex  → SQL Server database
tenant_initech → SQL Server database
```

The application maintains a connection per tenant (or a connection pool per tenant). We cover this in detail in [Section 11](#11-database-per-tenant-pattern).

### Comparison

| Criterion | Discriminator | Schema per Tenant | DB per Tenant |
|---|---|---|---|
| **Implementation complexity** | Low | High | Medium |
| **Cost** | Lowest | Medium | Highest |
| **Isolation** | Logical only | Logical + schema | Physical |
| **Customization** | Hard | Easy (per-tenant schema) | Easy (per-tenant schema) |
| **Migrations** | One migration for all | N migrations (one per schema) | N migrations (one per DB) |
| **Backup granularity** | Hard (per-tenant restore is complex) | Medium | Easy |
| **Cross-tenant analytics** | Easy | Hard | Hard |
| **EF Core support** | Excellent (global query filters) | Poor | Good (with connection routing) |
| **Best for** | Most SaaS | Niche (rare in .NET) | Enterprise / regulated |

### The Default Choice: Discriminator + Global Query Filters

For 90% of new SaaS applications starting today, the right answer is:

- **Tenant discriminator column on every table.**
- **EF Core global query filter on every entity**, filtering by `TenantId` automatically.
- **Composite indexes** starting with `TenantId` on every multi-tenant table.
- **Per-tenant databases for premium/enterprise tier** as a future option.

This gives you the cost-efficiency of shared infrastructure with logical isolation that's enforced automatically. The next two sections cover the implementation in depth.

---

## 11. Database-per-Tenant Pattern

### What is it?

Each tenant gets a dedicated database. The application maintains one connection string per tenant and routes queries dynamically based on the current `TenantContext`.

### Why use it?

- **Strong isolation.** One tenant's data is physically separated from another's. A bug in tenant filtering cannot leak data because there's nothing to leak.
- **Per-tenant customization.** Tenants can have different schemas, different indexes, different stored procedures.
- **Per-tenant backup and restore.** Backing up tenant A doesn't affect tenant B. Restoring tenant A to yesterday's state is straightforward.
- **Compliance.** Data residency, encryption at rest, and access logging can be configured per tenant.
- **Per-tenant scaling.** A heavy tenant can be moved to a higher-tier database (Premium DTUs on Azure SQL) without affecting others.

### Folder Structure

```
src/
├── MySaaS.Api/
├── MySaaS.Application/
├── MySaaS.Domain/
├── MySaaS.Infrastructure/
│   ├── Persistence/
│   │   ├── TenantDbContextFactory.cs       # Creates DbContext per tenant
│   │   ├── TenantConnectionResolver.cs     # Resolves connection string
│   │   └── Migrations/                     # Shared migration scripts
│   └── ...
└── tests/
```

### The Tenant Connection Resolver

```csharp
public interface ITenantConnectionResolver
{
    string GetConnectionString(Guid tenantId);
}

public sealed class TenantConnectionResolver : ITenantConnectionResolver
{
    private readonly ITenantStore _tenants;
    private readonly IConfiguration _config;

    public TenantConnectionResolver(ITenantStore tenants, IConfiguration config)
    {
        _tenants = tenants; _config = config;
    }

    public string GetConnectionString(Guid tenantId)
    {
        var tenant = _tenants.GetById(tenantId, CancellationToken.None).GetAwaiter().GetResult()
            ?? throw new InvalidOperationException($"Tenant {tenantId} not found");

        // Option 1: connection string stored per-tenant
        if (!string.IsNullOrEmpty(tenant.ConnectionString))
            return tenant.ConnectionString;

        // Option 2: derived from tenant slug + region
        var template = _config.GetConnectionString("TenantTemplate")!;
        return template
            .Replace("{slug}", tenant.Slug)
            .Replace("{region}", tenant.Region ?? "eastus");
    }
}
```

### The DbContext Factory

EF Core 8+ supports `IDbContextFactory<T>`, which is the correct abstraction for multi-database scenarios:

```csharp
public sealed class TenantDbContextFactory : IDbContextFactory<AppDbContext>
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ITenantConnectionResolver _connections;
    private readonly DbContextOptions<AppDbContext> _baseOptions;

    public TenantDbContextFactory(
        ITenantContextAccessor tenants,
        ITenantConnectionResolver connections,
        DbContextOptions<AppDbContext> baseOptions)
    {
        _tenants = tenants; _connections = connections; _baseOptions = baseOptions;
    }

    public AppDbContext CreateDbContext()
    {
        var tenantId = _tenants.Current?.Id
            ?? throw new InvalidOperationException("No tenant context");

        var connStr = _connections.GetConnectionString(tenantId);
        var options = new DbContextOptionsBuilder<AppDbContext>(_baseOptions)
            .UseSqlServer(connStr)
            .Options;
        return new AppDbContext(options);
    }
}
```

### Migrations Across All Tenants

Running migrations across hundreds of tenant databases is a DevOps challenge. The standard approach:

```csharp
public sealed class TenantMigrationService
{
    private readonly ITenantStore _tenants;
    private readonly ITenantConnectionResolver _connections;

    public async Task MigrateAllAsync(CancellationToken ct)
    {
        var tenants = await _tenants.GetAllAsync(ct);
        foreach (var tenant in tenants)
        {
            try
            {
                var connStr = _connections.GetConnectionString(tenant.Id);
                var options = new DbContextOptionsBuilder<AppDbContext>()
                    .UseSqlServer(connStr)
                    .Options;
                await using var db = new AppDbContext(options);
                await db.Database.MigrateAsync(ct);
            }
            catch (Exception ex)
            {
                // Log, alert, continue with next tenant
                Console.Error.WriteLine($"Migration failed for tenant {tenant.Id}: {ex}");
            }
        }
    }
}
```

For hundreds of tenants, parallelize with a `Parallel.ForEachAsync` and a bounded `SemaphoreSlim`. For thousands, consider sharding the tenant list across multiple migration workers.

### Disadvantages

- **Connection pool fragmentation.** Each database has its own connection pool. With 1000 tenants, you have 1000 pools, each consuming memory. Use `Max Pool Size=10` per tenant to bound this.
- **Migration overhead.** Every schema change is replicated N times.
- **Cross-tenant queries are painful.** Analytics that span tenants require a federated query or a separate data warehouse.
- **Cost.** Each database has fixed overhead (Azure SQL Basic is ~$5/month; 1000 tenants = $5000/month just for databases).

### When to use

- Tenants are large enterprises paying premium prices.
- Regulatory requirements mandate physical isolation.
- Tenants require per-tenant schema customization.
- Tenant count is moderate (under ~500).

---

## 12. Shared Database with Tenant Discriminator

This is the most common multi-tenancy model. Let's cover it in depth.

### Schema Design

Every table has a `TenantId` column. Every primary key is composite: `(TenantId, Id)`. Every secondary index starts with `TenantId`.

```sql
CREATE TABLE Orders (
    TenantId UNIQUEIDENTIFIER NOT NULL,
    Id UNIQUEIDENTIFIER NOT NULL,
    CustomerId UNIQUEIDENTIFIER NOT NULL,
    Total DECIMAL(18,2) NOT NULL,
    Status TINYINT NOT NULL,
    CreatedAt DATETIME2 NOT NULL,
    CONSTRAINT PK_Orders PRIMARY KEY (TenantId, Id)
);

CREATE INDEX IX_Orders_Tenant_Created ON Orders (TenantId, CreatedAt DESC);
CREATE INDEX IX_Orders_Tenant_Customer ON Orders (TenantId, CustomerId, CreatedAt DESC);
CREATE INDEX IX_Orders_Tenant_Status ON Orders (TenantId, Status, CreatedAt DESC);
```

The composite primary key ensures that two tenants can have the same `Id` without collision (rare but possible with sequential GUIDs or human-readable IDs). More importantly, the primary key *clustered index* is partitioned by tenant, which improves cache locality.

### EF Core Entity Configuration

```csharp
public sealed class Order
{
    public Guid TenantId { get; private set; }
    public Guid Id { get; private set; }
    public Guid CustomerId { get; private set; }
    public decimal Total { get; private set; }
    public OrderStatus Status { get; private set; }
    public DateTime CreatedAt { get; private set; }

    private Order() { } // EF Core

    public Order(Guid tenantId, Guid customerId, decimal total)
    {
        TenantId = tenantId;
        Id = Guid.NewGuid();
        CustomerId = customerId;
        Total = total;
        Status = OrderStatus.Pending;
        CreatedAt = DateTime.UtcNow;
    }
}

public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> b)
    {
        b.ToTable("Orders");
        b.HasKey(o => new { o.TenantId, o.Id });

        b.Property(o => o.Total).HasColumnType("decimal(18,2)");
        b.Property(o => o.Status).HasConversion<byte>();

        b.HasIndex(o => new { o.TenantId, o.CreatedAt });
        b.HasIndex(o => new { o.TenantId, o.CustomerId, o.CreatedAt });
        b.HasIndex(o => new { o.TenantId, o.Status, o.CreatedAt });
    }
}
```

### Setting TenantId on Insert

The tenant ID must be set automatically when a new entity is created. The cleanest way is in `SaveChangesAsync`:

```csharp
public sealed class AppDbContext : DbContext
{
    private readonly ITenantContextAccessor _tenants;

    public AppDbContext(DbContextOptions<AppDbContext> options, ITenantContextAccessor tenants)
        : base(options)
    {
        _tenants = tenants;
    }

    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);

        // Apply global query filter to all ITenantEntity types
        foreach (var entityType in b.Model.GetEntityTypes())
        {
            if (typeof(ITenantEntity).IsAssignableFrom(entityType.ClrType))
            {
                b.Entity(entityType.ClrType)
                    .HasQueryFilter(e => EF.Property<Guid>(e, "TenantId") == _tenants.Current!.Id);
            }
        }
    }

    public override Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        var tenantId = _tenants.Current?.Id
            ?? throw new InvalidOperationException("No tenant context");

        foreach (var entry in ChangeTracker.Entries<ITenantEntity>())
        {
            if (entry.State == EntityState.Added)
                entry.Entity.TenantId = tenantId;
            else if (entry.State == EntityState.Modified && entry.Entity.TenantId != tenantId)
                throw new InvalidOperationException("Cross-tenant update detected");
        }

        return base.SaveChangesAsync(ct);
    }
}

public interface ITenantEntity
{
    Guid TenantId { get; set; }
}
```

### The Global Query Filter

The line `b.Entity(entityType.ClrType).HasQueryFilter(...)` is the most important piece. It tells EF Core: *every query against this entity must filter by the current tenant*. The filter is applied automatically; developers cannot forget it.

```csharp
// This query automatically becomes:
//   SELECT * FROM Orders WHERE TenantId = @currentTenant
var orders = await db.Orders.Where(o => o.Status == OrderStatus.Pending).ToListAsync();
```

### Bypassing the Filter (Admin Operations)

Sometimes you need to query across tenants (e.g., a super-admin dashboard, or a background job that processes all tenants). Use `IgnoreQueryFilters`:

```csharp
var allOrders = await db.Orders
    .IgnoreQueryFilters()
    .Where(o => o.Status == OrderStatus.Pending)
    .ToListAsync();
```

This must be wrapped in strict authorization checks. A bug here leaks data across tenants.

---

## 13. EF Core Multi-Tenancy (Global Query Filters)

Let's go deeper into EF Core's global query filters, because they are the backbone of discriminator-based multi-tenancy.

### The Filter in Detail

A global query filter is a predicate applied to every query against an entity. EF Core compiles it into the SQL it generates. From the developer's perspective, the filter is invisible — you write `db.Orders.ToListAsync()` and EF Core emits `WHERE TenantId = @p0`.

```csharp
b.HasQueryFilter(o => o.TenantId == _tenants.Current!.Id);
```

The filter expression is captured once, but evaluated at query time, so it picks up the current tenant from the scoped `ITenantContextAccessor`.

### Pitfall 1: Required Navigation Properties

If `Order.Customer` is a required navigation, EF Core will join `Orders` to `Customers`. The query filter is applied to both, so the join becomes:

```sql
SELECT * FROM Orders o
JOIN Customers c ON o.CustomerId = c.Id
WHERE o.TenantId = @p0 AND c.TenantId = @p0
```

This is correct, but if a bug ever caused `Order.TenantId` and `Customer.TenantId` to disagree, the order would silently disappear. The fix is a database-level constraint:

```sql
ALTER TABLE Orders
ADD CONSTRAINT CHK_Orders_CustomerTenant
CHECK (TenantId = (SELECT TenantId FROM Customers WHERE Id = Orders.CustomerId));
```

Or, more pragmatically, never let `CustomerId` be set without verifying the customer belongs to the same tenant.

### Pitfall 2: Soft-Delete Filters

If you also use soft deletes (`IsDeleted`), you must combine filters:

```csharp
b.HasQueryFilter(o => o.TenantId == _tenants.Current!.Id && !o.IsDeleted);
```

Both filters are mandatory; missing either is a security or correctness bug.

### Pitfall 3: AsyncLocal and EF Core's Cached Expression

EF Core caches the compiled query filter expression. The `AsyncLocal<T>` is captured by reference, so the filter always picks up the current tenant. *However*, if you accidentally pass `Guid tenantId = _tenants.Current.Id;` (a snapshot) instead of `_tenants.Current!.Id` (a deferred access), you'll get the wrong tenant.

### Pitfall 4: Tenant Switching Mid-Request

Never switch tenants mid-request. The `DbContext` is scoped to the request, and EF Core caches some state. Switching tenants inside a request can produce inconsistent results. If you need to access data from multiple tenants, create separate `DbContext` instances with `IDbContextFactory<T>`.

### A Helper for Multi-Tenant Entity Configuration

```csharp
public static class MultiTenantModelBuilderExtensions
{
    public static ModelBuilder ApplyMultiTenant<TTenantId>(
        this ModelBuilder b,
        Expression<Func<TTenantId>> currentTenantIdFactory)
        where TTenantId : struct
    {
        foreach (var entityType in b.Model.GetEntityTypes())
        {
            if (typeof(ITenantEntity<TTenantId>).IsAssignableFrom(entityType.ClrType))
            {
                var param = Expression.Parameter(entityType.ClrType, "e");
                var tenantProp = Expression.Property(param, nameof(ITenantEntity<TTenantId>.TenantId));
                var currentId = currentTenantIdFactory.Body;
                var equal = Expression.Equal(tenantProp, currentId);
                var lambda = Expression.Lambda(equal, param);
                b.Entity(entityType.ClrType).HasQueryFilter(lambda);
            }
        }
        return b;
    }
}
```

Usage:

```csharp
protected override void OnModelCreating(ModelBuilder b)
{
    b.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    b.ApplyMultiTenant<Guid>(() => _tenants.Current!.Id);
}
```

---

## 14. Hybrid Tenancy Model

The hybrid model combines shared infrastructure for most tenants with dedicated infrastructure for premium tenants. This is the model used by most mature SaaS companies (Salesforce, Atlassian, GitHub Enterprise).

### Anatomy of a Hybrid System

```
                    ┌────────────────────────────┐
                    │       Load Balancer         │
                    │  (routes by tenant tier)    │
                    └──────────┬──────────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
       ┌────────▼─────┐  ┌─────▼──────┐  ┌────▼──────────┐
       │ Shared Pool  │  │ Shared Pool│  │  Silo Pool    │
       │ (SMB tier)   │  │ (Mid tier) │  │ (Enterprise)  │
       │ ┌─────────┐  │  │ ┌────────┐ │  │ ┌──────────┐  │
       │ │ App + DB│  │  │ │App + DB│ │  │ │App + DB  │  │
       │ │ shared  │  │  │ │ shared │ │  │ │per tenant│  │
       │ └─────────┘  │  │ └────────┘ │  │ └──────────┘  │
       └──────────────┘  └────────────┘  └────────────────┘
```

### Routing by Tenant Tier

At request time, after resolving the tenant, the application decides which infrastructure to use:

```csharp
public sealed class HybridDbContextFactory
{
    private readonly ITenantContextAccessor _tenants;
    private readonly IDbContextFactory<SharedAppDbContext> _sharedFactory;
    private readonly ITenantConnectionResolver _siloResolver;

    public DbContext CreateDbContext()
    {
        var tenant = _tenants.Current ?? throw new InvalidOperationException();
        return tenant.Info.Plan switch
        {
            "free" or "starter" => _sharedFactory.CreateDbContext(),
            "pro" or "business" => _sharedFactory.CreateDbContext(),
            "enterprise" => CreateSiloContext(tenant.Info),
            _ => _sharedFactory.CreateDbContext()
        };
    }

    private DbContext CreateSiloContext(TenantInfo info)
    {
        var connStr = _siloResolver.GetConnectionString(info.Id);
        var options = new DbContextOptionsBuilder<SiloAppDbContext>()
            .UseSqlServer(connStr)
            .Options;
        return new SiloAppDbContext(options);
    }
}
```

### Tier Migration

When a tenant upgrades from SMB to Enterprise, you must migrate their data from the shared database to a silo database. This is a one-way operation that requires:

1. Provision the new database.
2. Run migrations on the new database.
3. Copy the tenant's rows from the shared DB to the new DB.
4. Verify counts and checksums.
5. Update the tenant's `Tier` and `ConnectionString` in the master tenant registry.
6. Drain requests to the shared DB for this tenant.
7. Delete the tenant's rows from the shared DB.

This process must be idempotent and reversible up to step 6. Run it during a low-traffic window or with the tenant in read-only mode.

### Why Hybrid is the Long-Term Answer

Most SaaS startups begin with the shared-database model. As they grow, certain customers demand isolation (HIPAA, SOC 2, custom SLA, custom integrations). The hybrid model lets you serve those customers without rebuilding the entire platform.

The key is to **design for hybrid from day one**, even if you only deploy the shared model initially. The abstractions (`ITenantContextAccessor`, `IDbContextFactory`, `ITenantConnectionResolver`) work for both models. When the first enterprise customer signs, you add the silo infrastructure without rewriting the application code.

---

## 15. Tenant-Aware Connection Routing

When using database-per-tenant or hybrid models, the application must route database connections based on the current tenant. This is non-trivial because EF Core caches connection strings at the `DbContextOptions` level.

### Approach 1: DbContextFactory per Tenant

```csharp
public sealed class TenantDbContextFactory : IDbContextFactory<AppDbContext>
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ITenantConnectionResolver _connections;
    private readonly IServiceProvider _services;

    public AppDbContext CreateDbContext()
    {
        var tenantId = _tenants.Current?.Id
            ?? throw new InvalidOperationException("No tenant context");

        var connStr = _connections.GetConnectionString(tenantId);
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(connStr)
            .Options;

        return ActivatorUtilities.CreateInstance<AppDbContext>(_services, options);
    }
}
```

### Approach 2: Dynamic Connection String in OnConfiguring

```csharp
public sealed class AppDbContext : DbContext
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ITenantConnectionResolver _connections;

    protected override void OnConfiguring(DbContextOptionsBuilder options)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var connStr = _connections.GetConnectionString(tenantId);
        options.UseSqlServer(connStr);
    }
}
```

This is simpler but slower — `OnConfiguring` runs every time a DbContext is created, and you lose EF Core's internal options caching.

### Approach 3: Sharded Connection Pool (Advanced)

For very large tenant counts (10,000+), maintain a pool of `DbContextOptions` per database shard. The resolver maps tenant ID → shard ID, and the factory picks the pre-built options:

```csharp
public sealed class ShardedDbContextFactory
{
    private readonly ConcurrentDictionary<string, DbContextOptions<AppDbContext>> _cache = new();

    public AppDbContext CreateDbContext(Guid tenantId)
    {
        var shardId = ShardMapper.GetShardId(tenantId);
        var connStr = $"Server=shard-{shardId}.database.windows.net;Database=tenant-{tenantId:N};...";

        var options = _cache.GetOrAdd(connStr, cs =>
            new DbContextOptionsBuilder<AppDbContext>()
                .UseSqlServer(cs)
                .Options);

        return new AppDbContext(options);
    }
}
```

### Connection Pool Considerations

Each unique connection string creates a separate ADO.NET connection pool. With 1000 tenants, you have 1000 pools. Each pool reserves a minimum number of connections (default 0) and can grow to a maximum (default 100). With 1000 tenants × 100 max pool size = 100,000 potential connections — far more than the database server can handle.

Practical limits:
- **`Max Pool Size=10`** per tenant (sufficient for most workloads).
- **`Connection Timeout=5`** to fail fast if a shard is unreachable.
- **`Pooling=true;Load Balance Timeout=30`** to recycle stale connections.

For very large tenant counts, consider using **a connection broker** (like pgBouncer for PostgreSQL) that multiplexes connections. SQL Server doesn't have a great equivalent; Azure SQL supports `Connection Multiplexing` (preview) and you can use `Azure SQL Database serverless` with auto-scaling.

---

## 16. Authentication in Multi-Tenant SaaS

Authentication in a SaaS application differs from single-tenant auth in two critical ways:

1. **The user is identified not just by who they are, but by which tenant they belong to.** The same email address (`alice@acme.com`) might exist in tenant A and tenant B with different identities.
2. **The tenant must be resolved before authentication can complete.** Otherwise, the auth system doesn't know which directory to check.

### The Authentication Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant W as Web App
    participant T as Tenant Resolver
    participant A as Auth Provider
    participant D as User Directory

    U->>W: GET acme.yourapp.com/login
    W->>T: Resolve tenant from host
    T-->>W: TenantInfo(acme)
    W->>A: SignIn(tenant=acme)
    A->>U: Show branded login page
    U->>A: Submit credentials
    A->>D: Lookup user in tenant acme
    D-->>A: User found, password matches
    A->>A: Mint JWT with tenant_id=acme
    A-->>W: Redirect with auth code
    W->>A: Exchange code for tokens
    A-->>W: JWT
    W-->>U: Set cookie, redirect to dashboard
```

### Two Auth Models

**Model A: Shared Identity Provider (IdP)** — All tenants share one user directory. Each user is associated with one (or more) tenants. The IdP mints a JWT with `tenant_id` as a claim. Used by GitHub, Slack, most B2B SaaS.

**Model B: Per-Tenant IdP** — Each tenant has its own user directory, often federated with the tenant's own IdP (Active Directory, Okta, Google Workspace). The user signs in via SSO; the tenant is determined by the SSO configuration. Used by enterprise SaaS (Salesforce, Atlassian).

Most SaaS starts with Model A and adds Model B for enterprise customers later.

---

## 17. User-Tenant Mapping

The relationship between users and tenants is one of the most consequential design decisions in SaaS auth.

### Pattern 1: One User → One Tenant

Each user belongs to exactly one tenant. Simplest model; suitable for B2B SaaS where users don't switch between customers.

```
Users: { Id, TenantId (FK), Email, ... }
```

### Pattern 2: One User → Many Tenants

A user can belong to multiple tenants. They see a tenant switcher in the UI. Suitable for consultants, agencies, holding companies.

```
Users: { Id, Email, ... }
UserTenants: { UserId, TenantId, Role, ... }
```

The user logs in once, then picks a tenant from a dropdown. The JWT contains the *selected* tenant ID. Switching tenants re-mints the JWT.

### Pattern 3: One Email → Many Users (One Per Tenant)

The same email exists independently in multiple tenants. The user must specify which tenant they're signing into. Each (email, tenant) pair has its own password, MFA, permissions.

```
Users: { Id, TenantId, Email, ... }
UNIQUE (TenantId, Email)  -- not (Email) alone
```

Used by Atlassian (jira.atlassian.com vs jira.acme.com are separate accounts even with the same email).

### Pattern 4: Federated SSO Only

No local passwords. Users sign in via their tenant's SSO. The user record is created on first SSO login.

```
Tenants: { Id, SsoIssuerUrl, ... }
Users: { Id, TenantId, ExternalId, Email, ... }
```

Increasingly common for B2B enterprise SaaS.

### Choosing a Pattern

| Pattern | Best for | Trade-offs |
|---|---|---|
| One-to-one | Small B2B SaaS | Simple; can't share users across tenants |
| One-to-many | Consultancies, agencies | Complex; need tenant switcher in UI |
| Email-per-tenant | Slack-style B2B | Awkward UX (must specify tenant at login) |
| Federated SSO only | Enterprise SaaS | No password mgmt; depends on tenant IdP availability |

---

## 18. Role-Based Access Control per Tenant

In a multi-tenant app, roles are scoped to a tenant. Alice may be Admin in tenant A but Viewer in tenant B. This is enforced through **per-tenant role assignments**.

### Schema

```sql
CREATE TABLE TenantMemberships (
    UserId UNIQUEIDENTIFIER NOT NULL,
    TenantId UNIQUEIDENTIFIER NOT NULL,
    Role NVARCHAR(32) NOT NULL,  -- 'owner', 'admin', 'member', 'viewer'
    CreatedAt DATETIME2 NOT NULL,
    CONSTRAINT PK_TenantMemberships PRIMARY KEY (UserId, TenantId)
);
```

### Claims in the JWT

```json
{
  "sub": "user-123",
  "email": "alice@acme.com",
  "tenant_id": "acme",
  "tenant_role": "admin",
  "permissions": ["orders:read", "orders:write", "users:invite"],
  "exp": 1735689600
}
```

### ASP.NET Core Authorization

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("OrderWrite", p =>
        p.RequireAuthenticatedUser()
         .RequireClaim("permissions", "orders:write"));

    options.AddPolicy("TenantAdmin", p =>
        p.RequireAuthenticatedUser()
         .RequireClaim("tenant_role", "admin", "owner"));
});

[Authorize(Policy = "OrderWrite")]
[HttpPost("/api/orders")]
public async Task<ActionResult> Place(...) { ... }
```

### Permission vs Role

Don't put role names directly in policies — put *permissions*. Roles are a UI/management concept; permissions are an enforcement concept. The mapping `role → permissions` lives in your application and can change without re-issuing JWTs.

```csharp
public static class RolePermissions
{
    public static readonly IReadOnlyDictionary<string, IReadOnlyList<string>> Map = new Dictionary<string, IReadOnlyList<string>>
    {
        ["owner"] = new[] { "orders:read", "orders:write", "users:invite", "billing:manage" },
        ["admin"] = new[] { "orders:read", "orders:write", "users:invite" },
        ["member"] = new[] { "orders:read", "orders:write" },
        ["viewer"] = new[] { "orders:read" },
    };
}
```

---

## 19. Claims-Based Identity & JWT

JSON Web Tokens (JWT) are the dominant token format in modern SaaS. A JWT is a signed JSON object with three parts: header, payload, signature.

### Multi-Tenant Claims

| Claim | Purpose |
|---|---|
| `sub` | User ID (globally unique) |
| `email` | User email |
| `tenant_id` | Current tenant ID |
| `tenant_role` | Role in the current tenant |
| `permissions` | Space-separated permission strings |
| `tenant_plan` | Tenant's plan tier (feature gating) |
| `tenant_region` | Tenant's data region (for routing) |
| `iss` | Token issuer |
| `aud` | Intended audience |
| `exp` | Expiration time |

### Issuing a JWT

```csharp
public sealed class JwtTokenService
{
    private readonly JwtOptions _opts;
    public JwtTokenService(IOptions<JwtOptions> opts) => _opts = opts.Value;

    public string Issue(User user, TenantInfo tenant, string role, IEnumerable<string> permissions)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new("tenant_id", tenant.Id.ToString()),
            new("tenant_slug", tenant.Slug),
            new("tenant_role", role),
            new("permissions", string.Join(' ', permissions)),
            new("tenant_plan", tenant.Plan),
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_opts.SigningKey));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        var token = new JwtSecurityToken(
            issuer: _opts.Issuer,
            audience: _opts.Audience,
            claims: claims,
            expires: DateTime.UtcNow.Add(_opts.Lifetime),
            signingCredentials: creds);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### Refresh Tokens

JWTs have short lifetimes (15–60 minutes). Issue a refresh token (longer-lived, stored in an HttpOnly cookie). When the access token expires, the client exchanges the refresh token for a new access token.

Refresh tokens must be:
- **Stored hashed** in the database (never plaintext).
- **Revocable** (delete the row to invalidate).
- **Single-use** (rotated on each refresh).
- **Bound to a tenant** (a refresh token for tenant A cannot mint a token for tenant B).

---

## 20. OpenID Connect & OAuth 2.0

Two strategic choices:

1. **Self-hosted auth** using ASP.NET Core Identity + your own JWT issuer.
2. **External IdP** using OIDC — Entra ID, Auth0, Okta, Clerk, Keycloak.

### When to Self-Host

- You want full control over the user experience.
- You don't have enterprise customers demanding SSO.
- You want to avoid per-user pricing from commercial IdPs.
- Your team has security expertise.

### When to Use an External IdP

- Enterprise customers demand SSO (SAML, OIDC).
- You want to offload MFA, password reset, breach detection.
- You want social login without writing integrations.

For most B2B SaaS startups: **start self-hosted, migrate to external IdP when enterprise customers demand SSO**.

### OIDC Configuration in .NET

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(options =>
{
    options.Authority = "https://login.yourapp.com";
    options.ClientId = "your-app-client-id";
    options.ClientSecret = builder.Configuration["Auth:ClientSecret"]!;
    options.ResponseType = "code";
    options.UsePkce = true;
    options.SaveTokens = true;
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");
    options.Scope.Add("tenant_id");
});
```

### Multi-Tenant OIDC (Multiple Issuers)

If each tenant has its own IdP, dynamically pick the OIDC authority based on the tenant using `IOptionsMonitor<OpenIdConnectOptions>` per-tenant configuration.

---

## 21. ASP.NET Core Identity vs Entra ID vs Auth0 vs Clerk

| Feature | ASP.NET Core Identity | Entra ID (Azure AD) | Auth0 | Clerk |
|---|---|---|---|---|
| **Pricing** | Free (self-hosted) | Per-user ($0.10+/mo external) | Per-user ($0.13+/mo) | Per-user ($0.02+/mo free tier) |
| **Setup time** | Hours | Days (enterprise) | Minutes | Minutes |
| **Multi-tenancy** | DIY | Native (B2C/B2B) | Native (organizations) | Native (organizations) |
| **SSO (SAML/OIDC)** | DIY | Native | Native | Native |
| **MFA** | DIY | Native | Native | Native |
| **Social login** | DIY | Limited | Excellent | Excellent |
| **Passwordless** | DIY | Native | Native | Native |
| **Custom branding** | Full | Full | Full | Full |
| **Audit logs** | DIY | Native | Native | Native |

### My Recommendation

- **MVP / small SaaS:** ASP.NET Core Identity. Free, full control, no vendor lock-in.
- **B2B SaaS scaling up:** Auth0 or Clerk. Offload MFA, SSO, social login.
- **Enterprise B2B:** Entra ID (Azure AD B2B). Microsoft's enterprise customers will demand it.
- **Highly regulated (healthcare, finance):** Entra ID or self-hosted with HSM-backed keys.

---

## 22. Tenant Onboarding & Provisioning

Onboarding is the process by which a new tenant signs up and starts using the application:

1. **Signup form** — collect tenant name, admin email, plan selection.
2. **Email verification** — verify the admin email.
3. **Tenant record creation** — insert into `Tenants` table.
4. **Resource provisioning** — create database (if DB-per-tenant), storage containers, default roles, sample data.
5. **Billing setup** — create customer in Stripe, attach payment method, start subscription.
6. **Welcome email** — send branded email with login link.
7. **First-use experience** — wizard to configure tenant settings.

### The Tenant Record

```csharp
public sealed class Tenant
{
    public Guid Id { get; private set; }
    public string Slug { get; private set; }
    public string Name { get; private set; }
    public string Plan { get; private set; }
    public string? CustomDomain { get; private set; }
    public string? Region { get; private set; }
    public string? ConnectionString { get; private set; }
    public TenantStatus Status { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public SsoConfig? Sso { get; private set; }
    public BrandingConfig Branding { get; private set; } = new();
}

public sealed record SsoConfig(string IssuerUrl, string ClientId, string? ClientSecret);
public sealed record BrandingConfig(string? PrimaryColor, string? LogoUrl, string? Locale);
public enum TenantStatus { Provisioning, Active, Suspended, Deleted }
```

### The Provisioning Service

```csharp
public sealed class TenantProvisioningService
{
    private readonly ITenantRepository _tenants;
    private readonly IStorageService _storage;
    private readonly IBillingService _billing;
    private readonly IEmailSender _email;

    public async Task<Result<Guid>> ProvisionAsync(ProvisionTenantCommand cmd, CancellationToken ct)
    {
        if (await _tenants.ExistsBySlugAsync(cmd.Slug, ct))
            return Result.Fail<Guid>("Slug already taken");

        var tenant = new Tenant(cmd.Slug, cmd.Name, cmd.Plan, cmd.Region);
        tenant.MarkProvisioning();
        await _tenants.AddAsync(tenant, ct);

        await ProvisionResourcesAsync(tenant, ct);

        var billingCustomer = await _billing.CreateCustomerAsync(tenant.Name, cmd.AdminEmail, ct);
        if (cmd.Plan != "free")
            await _billing.StartSubscriptionAsync(billingCustomer.Id, cmd.Plan, ct);

        tenant.SetBillingCustomerId(billingCustomer.Id);
        tenant.MarkActive();
        await _tenants.UpdateAsync(tenant, ct);

        await _email.SendAsync(cmd.AdminEmail, "Welcome to YourApp",
            $"Your tenant is ready: https://{tenant.Slug}.yourapp.com/login");

        return Result.Ok(tenant.Id);
    }
}
```

### Provisioning as a Background Job

For enterprise tier (which provisions databases, storage accounts, runs migrations), provisioning can take 30 seconds to 5 minutes. Queue a background job; the user sees a "Setting up your workspace..." page that polls a status endpoint until provisioning completes.

### Tenant Deprovisioning

Deprovisioning is more complex than provisioning because of data retention:

1. **Mark tenant as `Suspended`** — block login immediately.
2. **Notify admin** of cancellation and retention policy (typically 30–90 days).
3. **Schedule deletion** for end of retention period.
4. **Pause billing** but don't cancel yet (in case customer reactivates).
5. **On deletion date:** delete tenant data (or export to backup blob), delete storage container, cancel billing subscription, mark tenant as `Deleted`.

---

## 23. Tenant Configuration & Customization

Tenants want to customize their instance: branding (logo, colors), locale, time zone, custom domain, feature toggles, integrations, email templates.

### Configuration Schema

Store tenant configuration as a JSON column on the `Tenants` table:

```sql
CREATE TABLE Tenants (
    Id UNIQUEIDENTIFIER PRIMARY KEY,
    Slug NVARCHAR(64) NOT NULL,
    Name NVARCHAR(256) NOT NULL,
    Settings NVARCHAR(MAX) NOT NULL,  -- JSON
    ...
);
```

The `Settings` JSON:

```json
{
  "branding": {
    "primaryColor": "#FF5733",
    "logoUrl": "https://cdn.yourapp.com/tenants/acme/logo.png"
  },
  "locale": "en-US",
  "timeZone": "America/New_York",
  "dateFormat": "MM/dd/yyyy",
  "features": { "advancedReports": true, "apiAccess": true, "ssoEnabled": false },
  "integrations": {
    "slack": { "webhookUrl": "..." },
    "smtp": { "host": "smtp.acme.com", "port": 587 }
  }
}
```

### Typed Configuration in .NET

```csharp
public sealed class TenantSettings
{
    public BrandingSettings Branding { get; set; } = new();
    public string Locale { get; set; } = "en-US";
    public string TimeZone { get; set; } = "UTC";
    public string DateFormat { get; set; } = "yyyy-MM-dd";
    public FeatureSettings Features { get; set; } = new();
    public IntegrationSettings Integrations { get; set; } = new();
}

// EF Core 8+ JSON column support:
b.OwnsOne(t => t.Settings, sb =>
{
    sb.ToJson();
    sb.OwnsOne(s => s.Branding);
    sb.OwnsOne(s => s.Features);
});
```

### Custom Domains

For enterprise tenants, allow `app.acme.com` to point to your app:

1. Tenant registers custom domain in app.
2. App generates verification token (TXT record).
3. Tenant adds TXT record to their DNS.
4. App verifies and marks domain as verified.
5. Tenant adds CNAME: `app.acme.com → acme.yourapp.com`.
6. App provisions SSL certificate (Let's Encrypt or Azure App Service Managed Certificates).
7. App's tenant resolver matches `app.acme.com` → tenant `acme`.

---

## 24. Feature Management & Feature Flags

Feature flags toggle functionality per tenant, per plan, or per beta cohort without redeploying. Essential for SaaS:

- **Plan gating:** "Pro plan includes advanced reports; Starter doesn't."
- **Beta features:** "Roll out new dashboard to 5% of tenants first."
- **Kill switches:** "Disable the new search engine if it's misbehaving."
- **A/B testing:** "Half of tenants see the new checkout flow."

### Microsoft.FeatureManagement

```csharp
builder.Services.AddFeatureManagement();
```

```json
{
  "FeatureManagement": {
    "AdvancedReports": {
      "EnabledFor": [{ "Name": "TenantTier", "Parameters": { "Tiers": ["pro", "enterprise"] } }]
    },
    "SsoEnabled": {
      "EnabledFor": [{ "Name": "TenantTier", "Parameters": { "Tiers": ["enterprise"] } }]
    }
  }
}
```

### Custom Tenant Filter

```csharp
[FilterAlias("TenantTier")]
public sealed class TenantTierFilter : IFeatureFilter
{
    private readonly ITenantContextAccessor _tenants;
    public TenantTierFilter(ITenantContextAccessor tenants) => _tenants = tenants;

    public Task<bool> EvaluateAsync(FeatureFilterEvaluationContext context)
    {
        var tier = _tenants.Current?.Info.Plan;
        var allowed = context.Parameters.Get<Configuration>()?.Tiers ?? Array.Empty<string>();
        return Task.FromResult(tier is not null && allowed.Contains(tier));
    }

    private sealed class Configuration { public string[] Tiers { get; set; } = Array.Empty<string>(); }
}
```

### Per-Tenant Overrides

For per-tenant overrides ("tenant X is in the beta"):

```sql
CREATE TABLE TenantFeatureOverrides (
    TenantId UNIQUEIDENTIFIER NOT NULL,
    FeatureKey NVARCHAR(64) NOT NULL,
    Enabled BIT NOT NULL,
    CONSTRAINT PK_TenantFeatureOverrides PRIMARY KEY (TenantId, FeatureKey)
);
```

A custom `IFeatureFilter` checks the override table first, then falls back to default configuration.

---

## 25. Billing & Subscription Management

Billing is the lifeblood of SaaS. A billing bug costs you money directly, and erodes customer trust instantly.

### Subscription Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Trial: Customer signs up
    Trial --> Active: Adds payment, starts paid plan
    Trial --> Canceled: Cancels during trial
    Active --> PastDue: Payment fails
    PastDue --> Active: Payment retried successfully
    PastDue --> Canceled: All retries fail
    Active --> Canceled: Customer cancels
    Canceled --> [*]: After retention period
```

### Schema

```sql
CREATE TABLE Tenants (
    Id UNIQUEIDENTIFIER PRIMARY KEY,
    Slug NVARCHAR(64) NOT NULL,
    Plan NVARCHAR(32) NOT NULL,
    BillingCustomerId NVARCHAR(128),    -- Stripe Customer ID
    SubscriptionId NVARCHAR(128),       -- Stripe Subscription ID
    SubscriptionStatus NVARCHAR(32),
    TrialEndsAt DATETIME2 NULL,
    CurrentPeriodEnd DATETIME2 NULL
);
```

### Plan Tiers

| Plan | Price | Limits | Features |
|---|---|---|---|
| Free | $0 | 1 user, 100 records, 1 GB | Basic |
| Starter | $29/mo | 5 users, 10K records, 10 GB | Basic + API |
| Pro | $99/mo | 25 users, 100K records, 100 GB | Advanced reports, integrations |
| Business | $299/mo | 100 users, 1M records, 500 GB | SSO, priority support |
| Enterprise | Custom | Unlimited | Custom infra, SLA, dedicated DB |

### Usage Tracking

```sql
CREATE TABLE TenantUsage (
    TenantId UNIQUEIDENTIFIER NOT NULL,
    Date DATE NOT NULL,
    MetricKey NVARCHAR(64) NOT NULL,
    Count BIGINT NOT NULL,
    CONSTRAINT PK_TenantUsage PRIMARY KEY (TenantId, Date, MetricKey)
);
```

Atomic increments:

```sql
INSERT INTO TenantUsage (TenantId, Date, MetricKey, Count)
VALUES (@tenant, @date, @metric, 1)
ON CONFLICT (TenantId, Date, MetricKey)
DO UPDATE SET Count = TenantUsage.Count + 1;
```

### Enforcing Limits

```csharp
public sealed class ApiCallLimiter
{
    public async Task<Result> CheckAsync(Guid tenantId, CancellationToken ct)
    {
        var plan = await _tenants.GetPlanAsync(tenantId, ct);
        var limit = _limits.GetApiCallLimit(plan);
        var used = await _usage.GetCountAsync(tenantId, DateTime.UtcNow.Date, "api_calls", ct);
        if (used >= limit) return Result.Fail($"Daily API limit ({limit}) reached for plan {plan}");
        return Result.Ok();
    }
}
```

---

## 26. Stripe Integration in .NET

Stripe is the dominant billing provider for SaaS. The `Stripe.net` NuGet package is the canonical .NET SDK.

### Setup

```bash
dotnet add package Stripe.net
```

```csharp
builder.Services.Configure<StripeOptions>(builder.Configuration.GetSection("Stripe"));
builder.Services.AddSingleton<StripeBillingService>();
```

```csharp
public sealed class StripeOptions
{
    public string SecretKey { get; set; } = "";
    public string WebhookSecret { get; set; } = "";
    public string SuccessUrl { get; set; } = "";
    public string CancelUrl { get; set; } = "";
}
```

### Customer & Subscription Creation

```csharp
public sealed class StripeBillingService : IBillingService
{
    private readonly Stripe.CustomerService _customers;
    private readonly Stripe.SubscriptionService _subscriptions;
    private readonly Stripe.Checkout.SessionService _sessions;
    private readonly StripeOptions _opts;

    public StripeBillingService(IOptions<StripeOptions> opts)
    {
        StripeConfiguration.ApiKey = opts.Value.SecretKey;
        _opts = opts.Value;
        _customers = new();
        _subscriptions = new();
        _sessions = new();
    }

    public async Task<string> CreateCustomerAsync(string name, string email, CancellationToken ct)
    {
        var customer = await _customers.CreateAsync(new Stripe.CustomerCreateOptions
        {
            Email = email,
            Name = name,
        }, cancellationToken: ct);
        return customer.Id;
    }

    public async Task<string> CreateCheckoutSessionAsync(
        string customerId, string priceId, CancellationToken ct)
    {
        var session = await _sessions.CreateAsync(new Stripe.Checkout.SessionCreateOptions
        {
            Customer = customerId,
            Mode = "subscription",
            LineItems = new List<Stripe.Checkout.SessionLineItemOptions>
            {
                new() { Price = priceId, Quantity = 1 }
            },
            SuccessUrl = _opts.SuccessUrl,
            CancelUrl = _opts.CancelUrl,
        }, cancellationToken: ct);
        return session.Url;
    }

    public async Task CancelSubscriptionAsync(string subscriptionId, CancellationToken ct)
    {
        await _subscriptions.CancelAsync(subscriptionId, cancellationToken: ct);
    }
}
```

### Webhook Handling

Stripe sends webhooks for subscription events (payment succeeded, payment failed, subscription canceled, etc.). These must be verified and processed idempotently.

```csharp
[HttpPost("/webhooks/stripe")]
public async Task<IActionResult> StripeWebhook(CancellationToken ct)
{
    var json = await new StreamReader(Request.Body).ReadToEndAsync(ct);
    var signature = Request.Headers["Stripe-Signature"].ToString();

    Stripe.Event stripeEvent;
    try
    {
        stripeEvent = Stripe.EventUtility.ConstructEvent(
            json, signature, _opts.WebhookSecret);
    }
    catch (StripeException ex)
    {
        return BadRequest($"Invalid signature: {ex.Message}");
    }

    await _handler.HandleAsync(stripeEvent, ct);
    return Ok();
}

public sealed class StripeWebhookHandler
{
    public async Task HandleAsync(Stripe.Event ev, CancellationToken ct)
    {
        switch (ev.Type)
        {
            case "invoice.paid":
                await HandleInvoicePaidAsync((Stripe.Invoice)ev.Data.Object, ct);
                break;
            case "invoice.payment_failed":
                await HandlePaymentFailedAsync((Stripe.Invoice)ev.Data.Object, ct);
                break;
            case "customer.subscription.deleted":
                await HandleSubscriptionDeletedAsync((Stripe.Subscription)ev.Data.Object, ct);
                break;
            case "customer.subscription.updated":
                await HandleSubscriptionUpdatedAsync((Stripe.Subscription)ev.Data.Object, ct);
                break;
        }
    }

    private async Task HandlePaymentFailedAsync(Stripe.Invoice invoice, CancellationToken ct)
    {
        var tenant = await _tenants.GetByBillingCustomerIdAsync(invoice.CustomerId, ct);
        if (tenant is null) return;
        tenant.MarkSubscriptionPastDue();
        await _tenants.UpdateAsync(tenant, ct);
        // Send dunning email
    }

    private async Task HandleSubscriptionDeletedAsync(Stripe.Subscription sub, CancellationToken ct)
    {
        var tenant = await _tenants.GetByBillingCustomerIdAsync(sub.CustomerId, ct);
        if (tenant is null) return;
        tenant.DowngradeToPlan("free");
        await _tenants.UpdateAsync(tenant, ct);
        // Schedule deprovisioning
    }
}
```

### Webhook Idempotency

Stripe may retry webhooks. Store processed event IDs to ensure idempotency:

```sql
CREATE TABLE ProcessedStripeEvents (
    EventId NVARCHAR(128) PRIMARY KEY,
    ProcessedAt DATETIME2 NOT NULL
);
```

```csharp
public async Task HandleAsync(Stripe.Event ev, CancellationToken ct)
{
    if (await _processed.ExistsAsync(ev.Id, ct)) return;
    // ... handle event
    await _processed.AddAsync(ev.Id, ct);
}
```

### Using Stripe Billing Portal

For self-service subscription management (upgrade, downgrade, update card), redirect customers to the Stripe Customer Portal:

```csharp
public async Task<string> CreatePortalSessionAsync(string customerId, CancellationToken ct)
{
    var session = await _portal.CreateAsync(new Stripe.BillingPortal.SessionCreateOptions
    {
        Customer = customerId,
        ReturnUrl = _opts.PortalReturnUrl,
    }, cancellationToken: ct);
    return session.Url;
}
```

---

## 27. Usage-Based Billing

Some SaaS charge by usage (e.g., per API call, per record stored, per SMS sent). Stripe supports this via **metered billing**.

### Setup

1. Create a **metered** Price in Stripe (instead of `recurring` with `usage_type=licensed`).
2. Subscribe the customer to the metered price.
3. Report usage periodically via the `UsageRecord` API.

### Reporting Usage

```csharp
public sealed class UsageReporter
{
    private readonly Stripe.UsageRecordService _usage;

    public async Task ReportAsync(string subscriptionItemId, long quantity, CancellationToken ct)
    {
        await _usage.CreateAsync(subscriptionItemId, new Stripe.UsageRecordCreateOptions
        {
            Quantity = quantity,
            Timestamp = DateTimeOffset.UtcNow,
            Action = "set",  // or "increment"
        }, cancellationToken: ct);
    }
}
```

### Aggregation Strategy

Don't report usage on every event — that's too many Stripe API calls. Aggregate locally:

```csharp
public sealed class UsageAggregator
{
    // Buffer in memory, flush to Stripe every 5 minutes
    private readonly ConcurrentDictionary<(string SubItem, DateTime Bucket), long> _buffer = new();
    private readonly TimeSpan _flushInterval = TimeSpan.FromMinutes(5);

    public void Record(string subscriptionItemId, long quantity = 1)
    {
        var bucket = DateTime.UtcNow.Date.AddHours(DateTime.UtcNow.Hour);
        _buffer.AddOrUpdate(
            (subscriptionItemId, bucket),
            quantity,
            (_, current) => current + quantity);
    }

    public async Task FlushAsync(CancellationToken ct)
    {
        foreach (var ((subItem, bucket), qty) in _buffer.ToArray())
        {
            try
            {
                await _reporter.ReportAsync(subItem, qty, ct);
                _buffer.TryRemove((subItem, bucket), out _);
            }
            catch (Exception ex)
            {
                _log.LogError(ex, "Failed to flush usage for {SubItem}", subItem);
            }
        }
    }
}
```

Use a `BackgroundService` with a timer to flush on a schedule. For durability, persist the buffer to a table so it survives restarts.

### Hybrid Billing

Many SaaS combine a fixed base fee with usage-based overages:

- **Pro plan:** $99/mo includes 10,000 API calls; $0.01 per additional call.

Implement this with two Stripe prices on the same subscription:
- A **licensed** price for the base $99/mo.
- A **metered** price for the overage at $0.01/call.

The application reports `max(0, actualCalls - 10000)` to the metered price.

---

## 28. Rate Limiting & Throttling per Tenant

Without rate limiting, one tenant's runaway script can degrade service for everyone. .NET 7+ has built-in rate limiting middleware that supports per-tenant limits.

### Configuration

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("tenant", httpContext =>
    {
        var accessor = httpContext.RequestServices.GetRequiredService<ITenantContextAccessor>();
        var tenant = accessor.Current;
        if (tenant is null) return RateLimitPartition.GetNoLimiter("anonymous");

        var plan = tenant.Info.Plan;
        return plan switch
        {
            "free" => RateLimitPartition.GetTokenBucketLimiter(
                $"free:{tenant.Id}", _ => new TokenBucketRateLimiterOptions
                {
                    TokenLimit = 10,
                    TokensPerPeriod = 10,
                    ReplenishmentPeriod = TimeSpan.FromSeconds(1)
                }),
            "pro" => RateLimitPartition.GetTokenBucketLimiter(
                $"pro:{tenant.Id}", _ => new TokenBucketRateLimiterOptions
                {
                    TokenLimit = 100,
                    TokensPerPeriod = 100,
                    ReplenishmentPeriod = TimeSpan.FromSeconds(1)
                }),
            "enterprise" => RateLimitPartition.GetConcurrencyLimiter(
                $"ent:{tenant.Id}", _ => new ConcurrencyLimiterOptions
                {
                    PermitLimit = 50,
                    QueueLimit = 100
                }),
            _ => RateLimitPartition.GetNoLimiter(tenant.Id.ToString())
        };
    });

    options.OnRejected = async (ctx, ct) =>
    {
        ctx.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        ctx.HttpContext.Response.Headers["Retry-After"] = "1";
        await ctx.HttpContext.Response.WriteAsJsonAsync(new
        {
            error = "Rate limit exceeded. Try again later."
        }, ct);
    };
});

var app = builder.Build();
app.UseRateLimiter();
```

### Distributed Rate Limiting

In-process rate limiting works for a single server. For multi-server deployments, use Redis-backed rate limiting:

```csharp
// Using StackExchange.Redis and a sliding window algorithm
public sealed class RedisRateLimiter
{
    private readonly IDatabase _redis;

    public async Task<bool> TryAcquireAsync(string key, int limit, TimeSpan window, CancellationToken ct)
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

### Best Practices

- **Return `Retry-After` header** so clients can back off intelligently.
- **Don't rate-limit login attempts** with the same limiter as API calls — use a separate, stricter limiter.
- **Track rate limit hits per tenant** for capacity planning.
- **Make limits visible in the UI** (remaining quota, reset time).
- **Use 429 (Too Many Requests), not 503 (Service Unavailable)** for rate limits.

---

## 29. Storage Isolation (Blob, File, CDN)

Files (uploads, exports, attachments) must be isolated per tenant. Three patterns:

### Pattern 1: Shared Container, Tenant Prefix

One Azure Blob Storage container; files are prefixed with `tenant-{id}/...`.

```
container: uploads
  tenant-aaa/file1.pdf
  tenant-aaa/file2.png
  tenant-bbb/file1.pdf
```

**Pros:** Cheapest; one container to manage.
**Cons:** Must enforce prefix in every access; SAS tokens must be tenant-scoped.

### Pattern 2: Container per Tenant

Each tenant gets a dedicated container (`tenant-aaa`, `tenant-bbb`).

**Pros:** Strong isolation; per-container SAS policies.
**Cons:** Azure has limits on containers per storage account (~500,000). For very large tenant counts, shard across storage accounts.

### Pattern 3: Storage Account per Tenant

Each tenant gets a dedicated storage account (typically only for enterprise tier).

**Pros:** Strongest isolation; per-tenant encryption keys; per-tenant retention policies.
**Cons:** Expensive; operational overhead.

### Implementing Pattern 1 Safely

```csharp
public sealed class TenantStorageService
{
    private readonly BlobServiceClient _blob;
    private readonly ITenantContextAccessor _tenants;

    public async Task<Uri> UploadAsync(string fileName, Stream content, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var container = _blob.GetBlobContainerClient("uploads");
        var path = $"tenant-{tenantId:N}/{Guid.NewGuid():N}/{fileName}";
        var blob = container.GetBlobClient(path);
        await blob.UploadAsync(content, ct);
        return blob.Uri;
    }

    public async Task<Stream> DownloadAsync(string path, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var expectedPrefix = $"tenant-{tenantId:N}/";

        if (!path.StartsWith(expectedPrefix, StringComparison.OrdinalIgnoreCase))
            throw new UnauthorizedAccessException("Cross-tenant file access");

        var container = _blob.GetBlobContainerClient("uploads");
        var blob = container.GetBlobClient(path);
        var info = await blob.DownloadStreamingAsync(cancellationToken: ct);
        return info.Value.Content;
    }

    public async Task<Uri> GenerateSasAsync(string path, TimeSpan ttl, CancellationToken ct)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var expectedPrefix = $"tenant-{tenantId:N}/";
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

### CDN Considerations

If files are public (e.g., tenant logos), use a CDN. Make sure the CDN cache key includes the tenant ID so cached files for tenant A aren't served to tenant B. Use signed URLs for private files; never make a private container public.

---

## 30. Caching per Tenant

Caching in multi-tenant apps is tricky because the same cache key may refer to different data for different tenants. The standard solution is **tenant-prefixed cache keys**.

### In-Memory Cache

```csharp
public sealed class TenantAwareMemoryCache
{
    private readonly IMemoryCache _cache;
    private readonly ITenantContextAccessor _tenants;

    public TenantAwareMemoryCache(IMemoryCache cache, ITenantContextAccessor tenants)
    {
        _cache = cache; _tenants = tenants;
    }

    public Task<T?> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan? ttl = null)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var fullKey = $"t:{tenantId:N}:{key}";
        return _cache.GetOrCreateAsync(fullKey, entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = ttl ?? TimeSpan.FromMinutes(5);
            return factory();
        })!;
    }

    public void Invalidate(string key)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        _cache.Remove($"t:{tenantId:N}:{key}");
    }
}
```

### Distributed Cache (Redis)

For multi-server deployments, use Redis. The same prefix pattern applies:

```csharp
public sealed class TenantAwareRedisCache
{
    private readonly IDatabase _redis;
    private readonly ITenantContextAccessor _tenants;

    public async Task<T?> GetOrCreateAsync<T>(string key, Func<Task<T>> factory, TimeSpan ttl)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        var fullKey = $"t:{tenantId:N}:{key}";

        var cached = await _redis.StringGetAsync(fullKey);
        if (cached.HasValue) return JsonSerializer.Deserialize<T>(cached!);

        var value = await factory();
        await _redis.StringSetAsync(fullKey, JsonSerializer.Serialize(value), ttl);
        return value;
    }
}
```

### Cache Invalidation Strategies

- **TTL-based:** Each entry has a TTL; stale data accepted for the duration.
- **Event-based:** Publish a `CacheInvalidated` event when data changes; subscribers remove the entry.
- **Tag-based:** Tag entries by feature ("orders:active", "customers:abc"); invalidate by tag.

### The Noisy Neighbor Problem in Caching

A single tenant's heavy cache usage can evict other tenants' entries from in-memory caches. Mitigate by:
- **Partitioning cache memory per tenant** (limited support in `IMemoryCache`).
- **Using a separate Redis database per tier** (free tier uses one DB, enterprise another).
- **Per-tenant rate limits on cache writes**.

---

## 31. Background Jobs per Tenant

Background jobs (email sending, report generation, cleanup, sync) must be tenant-aware. The job runner must:

1. Capture the tenant ID when enqueuing.
2. Re-establish the tenant context when executing.
3. Apply per-tenant rate limits (don't let one tenant monopolize workers).
4. Track failures per tenant (so a failing tenant doesn't drown out alerts).

### Hangfire Example

Hangfire is the most popular .NET background job library. It supports per-queue routing and filters.

```csharp
// Enqueue with tenant context
public sealed class TenantJobEnqueuer
{
    private readonly IBackgroundJobClient _jobs;
    private readonly ITenantContextAccessor _tenants;

    public void Enqueue<T>(Expression<Func<T, Task>> method)
    {
        var tenantId = _tenants.Current?.Id ?? throw new InvalidOperationException();
        _jobs.Enqueue<TenantJobWrapper>(w => w.RunAsync(tenantId, typeof(T).FullName!, method.Body.ToString()!));
    }
}

// Wrapper re-establishes tenant context
public sealed class TenantJobWrapper
{
    private readonly ITenantStore _tenants;
    private readonly ITenantContextAccessor _accessor;

    public async Task RunAsync(Guid tenantId, string jobType, string jobBody)
    {
        var info = await _tenants.GetByIdAsync(tenantId, CancellationToken.None)
            ?? throw new InvalidOperationException("Tenant not found");
        _accessor.Current = new TenantContext(info);

        // Deserialize and invoke the actual job
        // ...
    }
}
```

### Per-Tenant Queues

For better isolation, use separate queues per tenant (or per tier):

```csharp
// Free tier: shared queue
// Enterprise tier: dedicated queue with dedicated workers
var queue = tenant.Plan switch
{
    "enterprise" => $"tenant-{tenant.Id}",
    _ => "default"
};
_jobs.Enqueue(queue, () => DoWork(tenant.Id));
```

Workers can subscribe to specific queues:

```csharp
app.UseHangfireDashboard("/hangfire", new DashboardOptions { /* ... */ });
app.UseHangfireServer(new BackgroundJobServerOptions
{
    Queues = new[] { "default", "tenant-enterprise-1" }
});
```

### Idempotency

Background jobs may be retried. Make them idempotent:

```csharp
public async Task SendOrderEmailAsync(Guid orderId, CancellationToken ct)
{
    // Check if already sent
    if (await _sent.ExistsAsync(orderId, ct)) return;

    var order = await _orders.GetByIdAsync(orderId, ct);
    await _email.SendAsync(order.CustomerEmail, "Order placed", $"Order {order.Id}");

    await _sent.MarkAsync(orderId, ct);  // Idempotency marker
}
```

---

## 32. Search per Tenant

Full-text search (Elasticsearch, Meilisearch, Azure AI Search, Postgres FTS) must be tenant-aware. The same pitfalls apply as caching: the same search query returns different results per tenant.

### Approach 1: Shared Index, Tenant Filter

One index for all tenants; every query includes a `tenant_id` filter.

```
PUT /orders/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "description": "laptop" } }],
      "filter": [{ "term": { "tenant_id": "acme" } }]
    }
  }
}
```

**Pros:** Cheapest; one index to manage.
**Cons:** Risk of cross-tenant leaks if filter is forgotten; per-tenant relevance tuning is hard.

### Approach 2: Index per Tenant

Each tenant gets a dedicated index (`orders-acme`, `orders-globex`).

**Pros:** Strong isolation; per-tenant relevance tuning; per-tenant reindexing without affecting others.
**Cons:** Index management overhead; Elasticsearch has a recommended maximum of ~10,000 indices per cluster.

### Approach 3: Aliased Indices with Routing

Use one physical index with **custom routing** by tenant ID. Documents and queries are routed to the same shard.

```
PUT /orders/_doc?routing=acme
{ "tenant_id": "acme", ... }

GET /orders/_search?routing=acme
{ "query": { "match": { "description": "laptop" } } }
```

**Pros:** Strong isolation at the shard level; better cache locality.
**Cons:** Requires careful routing; tenant-to-shard distribution must be balanced.

### Recommendation

- **< 100 tenants:** Index per tenant.
- **100–10,000 tenants:** Shared index with strict tenant filter + per-tenant alias for reindexing.
- **> 10,000 tenants:** Shared index with custom routing.

### Reindexing Without Downtime

When the search schema changes, reindex tenant-by-tenant:

1. Create a new index `orders-v2`.
2. For each tenant: copy documents from `orders-v1` to `orders-v2` with transformation.
3. Switch the alias from `orders-v1` to `orders-v2` for that tenant.
4. Delete `orders-v1` documents for that tenant.

This way, you can reindex one tenant at a time, in the background, with zero downtime.

---

## 33. Logging, Monitoring & Observability

In a multi-tenant SaaS, every log entry, metric, and trace must include the tenant ID. Without it, you cannot answer "is tenant X having issues?" or "which tenant caused the spike in CPU?"

### Structured Logging with Tenant Context

```csharp
public sealed class TenantLogEnricher : ILogEventEnricher
{
    private readonly ITenantContextAccessor _tenants;
    public TenantLogEnricher(ITenantContextAccessor tenants) => _tenants = tenants;

    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var tenant = _tenants.Current;
        if (tenant is not null)
        {
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("TenantId", tenant.Id));
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("TenantSlug", tenant.Slug));
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("TenantPlan", tenant.Info.Plan));
        }
    }
}
```

With Serilog:

```csharp
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.With<TenantLogEnricher>()
    .Enrich.FromLogContext()
    .WriteTo.Async(a => a.Console(new RenderedCompactJsonFormatter())));
```

Every log line now includes `TenantId`, `TenantSlug`, `TenantPlan`. In your log aggregator (Datadog, ELK, Grafana Loki, Azure Log Analytics), you can filter by tenant instantly.

### Correlation IDs

For distributed tracing, propagate a correlation ID across service boundaries:

```csharp
public sealed class CorrelationIdMiddleware
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        var correlationId = ctx.Request.Headers.TryGetValue("X-Correlation-Id", out var id)
            ? id.ToString()
            : Guid.NewGuid().ToString();

        ctx.Response.Headers["X-Correlation-Id"] = correlationId;
        using (LogContext.PushProperty("CorrelationId", correlationId))
        {
            await next(ctx);
        }
    }
}
```

### OpenTelemetry

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tp => tp
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://otel-collector:4317")))
    .WithMetrics(mp => mp
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
```

Add tenant ID as a span attribute so traces can be filtered by tenant:

```csharp
public sealed class TenantTraceEnricher : ActivityEnricher
{
    public void Enrich(Activity activity, HttpContext ctx)
    {
        var tenant = ctx.RequestServices.GetRequiredService<ITenantContextAccessor>().Current;
        if (tenant is not null)
        {
            activity.SetTag("tenant.id", tenant.Id.ToString());
            activity.SetTag("tenant.slug", tenant.Slug);
            activity.SetTag("tenant.plan", tenant.Info.Plan);
        }
    }
}
```

### Per-Tenant Metrics

Track business metrics per tenant:

- API calls per minute
- Active users per day
- Storage used
- Records created
- Error rate

Expose these as Prometheus metrics with tenant labels:

```csharp
public sealed class TenantMetrics
{
    private readonly Counter<long> _apiCalls;
    private readonly Histogram<double> _requestDuration;

    public TenantMetrics(IMeterFactory factory)
    {
        var meter = factory.Create("MySaaS");
        _apiCalls = meter.CreateCounter<long>("api_calls_total");
        _requestDuration = meter.CreateHistogram<double>("request_duration_seconds");
    }

    public void RecordApiCall(Guid tenantId, string endpoint, double durationSeconds)
    {
        _apiCalls.Add(1, new("tenant_id", tenantId), new("endpoint", endpoint));
        _requestDuration.Record(durationSeconds, new("tenant_id", tenantId));
    }
}
```

### Alerting per Tenant

Set up per-tenant alerts in your monitoring system:

- "Error rate for tenant X exceeds 1% for 5 minutes."
- "API calls for tenant X exceed plan limit by 50%."
- "Tenant X has not logged in for 30 days (churn risk)."

Without tenant labels, alerts are aggregated and noisy. With tenant labels, customer success can intervene proactively.

---

## 34. Audit Logging per Tenant

Audit logs answer "who did what, when, on whose data?" They are required for compliance (SOC 2, HIPAA, GDPR) and useful for customer support ("when did Alice delete that order?").

### Schema

```sql
CREATE TABLE AuditLogs (
    Id BIGINT IDENTITY PRIMARY KEY,
    TenantId UNIQUEIDENTIFIER NOT NULL,
    ActorUserId UNIQUEIDENTIFIER NULL,  -- NULL for system actions
    ActorEmail NVARCHAR(256) NULL,
    Action NVARCHAR(64) NOT NULL,        -- 'create', 'update', 'delete', 'login', etc.
    EntityType NVARCHAR(64) NOT NULL,    -- 'order', 'customer', 'user'
    EntityId NVARCHAR(128) NULL,
    Changes NVARCHAR(MAX) NULL,          -- JSON of before/after
    IpAddress NVARCHAR(64) NULL,
    UserAgent NVARCHAR(512) NULL,
    Timestamp DATETIME2 NOT NULL DEFAULT(SYSUTCDATETIME())
);

CREATE INDEX IX_AuditLogs_Tenant_Timestamp ON AuditLogs (TenantId, Timestamp DESC);
CREATE INDEX IX_AuditLogs_Tenant_Entity ON AuditLogs (TenantId, EntityType, EntityId);
```

### Audit Filter

Implement audit logging as an EF Core `SaveChanges` interceptor:

```csharp
public sealed class AuditSaveChangesInterceptor : SaveChangesInterceptor
{
    private readonly ITenantContextAccessor _tenants;
    private readonly ICurrentUserService _users;
    private readonly IAuditLogger _logger;

    public override ValueTask<int> SavedChangesAsync(
        SaveChangesCompletedEventData data, int result, CancellationToken ct = default)
    {
        var tenantId = _tenants.Current?.Id;
        var userId = _users.Id;
        var email = _users.Email;

        foreach (var entry in data.Context!.ChangeTracker.Entries())
        {
            if (entry.State is not (EntityState.Added or EntityState.Modified or EntityState.Deleted))
                continue;

            var audit = new AuditLog(
                tenantId ?? Guid.Empty,
                userId,
                email,
                entry.State.ToString().ToLowerInvariant(),
                entry.Entity.GetType().Name,
                entry.Properties.FirstOrDefault(p => p.Metadata.Name == "Id")?.CurrentValue?.ToString(),
                BuildChanges(entry),
                _users.IpAddress,
                _users.UserAgent);

            _logger.Log(audit);
        }

        return base.SavedChangesAsync(data, result, ct);
    }

    private static string? BuildChanges(EntityEntry entry)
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
        return JsonSerializer.Serialize(changes);
    }
}
```

### Audit Log Retention

Audit logs grow unboundedly. Define a retention policy:

- **Hot retention:** 90 days in the operational database (fast queries).
- **Cold retention:** 7 years in cold storage (Azure Blob, S3 Glacier) for compliance.
- **PII redaction:** After 90 days, redact or hash sensitive fields (emails, IP addresses) for GDPR compliance.

### Tamper-Proofing

For high-compliance environments, write audit logs to **append-only storage** (Azure Blob with immutability policy, AWS S3 Object Lock). Once written, they cannot be modified or deleted, even by an admin.

---

## 35. Security Considerations

Multi-tenant SaaS has a larger attack surface than single-tenant software. A single vulnerability can expose every tenant's data. The OWASP Top 10 applies, with extra emphasis on:

### 1. Broken Access Control (Cross-Tenant)

The most dangerous SaaS vulnerability: a bug that lets tenant A read tenant B's data. Mitigations:

- **Global query filters** on every entity (EF Core).
- **Authorization handler** that checks tenant ownership on every read/write.
- **Automated tests** that explicitly try cross-tenant access (red-team tests).
- **Code review checklist** including "does this query filter by tenant?"
- **Runtime assertions** in development: throw if a query doesn't include `TenantId`.

### 2. Injection (SQL, NoSQL, Command)

Parameterize every query. Use EF Core LINQ (which is parameterized by default). For raw SQL, use `FromSqlInterpolated` with interpolated strings, never string concatenation.

```csharp
// Bad: SQL injection
var sql = $"SELECT * FROM Orders WHERE TenantId = '{tenantId}' AND Name = '{name}'";

// Good: parameterized
var orders = await db.Orders
    .FromSqlInterpolated($"SELECT * FROM Orders WHERE TenantId = {tenantId} AND Name = {name}")
    .ToListAsync();
```

### 3. Insecure Direct Object References (IDOR)

Don't trust IDs from the client. If a request comes in with `?orderId=abc-123`, verify that the order belongs to the current tenant before returning it.

```csharp
[HttpGet("/api/orders/{id}")]
public async Task<ActionResult> GetOrder(Guid id, CancellationToken ct)
{
    var order = await _orders.GetByIdAsync(id, ct);
    if (order is null || order.TenantId != _tenants.Current!.Id)
        return NotFound();  // 404, not 403 (don't leak existence)
    return Ok(_mapper.Map<OrderDto>(order));
}
```

### 4. Cross-Site Scripting (XSS)

If you allow tenants to customize their UI (HTML emails, custom branding, rich text), sanitize aggressively. Use `HtmlSanitizer` for any user-provided HTML.

### 5. Cross-Site Request Forgery (CSRF)

For cookie-based auth, always include anti-forgery tokens. For JWT-based auth (Authorization header), CSRF is generally not an issue because the token isn't sent automatically.

### 6. Security Misconfiguration

- **Per-tenant rate limits** to prevent brute force.
- **Per-tenant feature flags** to disable risky features for new tenants.
- **Per-tenant IP allowlisting** for enterprise tier.
- **Strict CORS policies** (don't allow `*`).

### 7. Insecure Deserialization

Never use `BinaryFormatter` or `XmlSerializer` for untrusted input. Use `System.Text.Json` with typed deserialization.

### 8. Sensitive Data Exposure

- **Encrypt at rest** (TDE on SQL Server, server-side encryption on blob storage).
- **Encrypt in transit** (TLS 1.2+ everywhere, including internal service-to-service).
- **Don't log secrets** (API keys, JWTs, passwords). Use Serilog destructuring with `[LogMasked]` attributes.

### 9. Insufficient Logging & Monitoring

- Log every authentication event (login success, login failure, password reset).
- Log every privilege escalation (role change, permission grant).
- Alert on anomalous patterns (multiple login failures, sudden spike in API calls, off-hours admin actions).

### 10. Server-Side Request Forgery (SSRF)

When your app fetches URLs provided by tenants (webhooks, custom OAuth callbacks, image URLs), validate the destination. Block requests to private IP ranges (10.0.0.0/8, 192.168.0.0/16, 169.254.169.254 — the AWS metadata endpoint).

---

## 36. Data Encryption & Key Management

### Encryption at Rest

- **SQL Server:** Enable Transparent Data Encryption (TDE).
- **PostgreSQL:** Use `pgcrypto` for column-level encryption; enable disk encryption on the VM.
- **Blob Storage:** Enable Azure Storage Service Encryption (SSE) — enabled by default on new accounts.
- **Backups:** Encrypt all backups. Rotate backup encryption keys annually.

### Encryption in Transit

- **TLS 1.2 minimum** for all external endpoints. Prefer TLS 1.3.
- **mTLS** for internal service-to-service communication in zero-trust networks.
- **HSTS** header on all responses.

### Per-Tenant Encryption Keys (Advanced)

For maximum isolation, use a separate encryption key per tenant. Tenant A's data cannot be decrypted even if Tenant B's key is compromised.

Architecture:

1. **Master Key** stored in a Hardware Security Module (HSM) or cloud Key Vault (Azure Key Vault, AWS KMS).
2. **Data Encryption Key (DEK)** per tenant, encrypted by the Master Key. Stored alongside tenant metadata.
3. Application loads the tenant's DEK on request, decrypts in memory, uses it for encryption operations.

```csharp
public sealed class TenantKeyProvider
{
    private readonly IKeyVaultClient _vault;

    public async Task<byte[]> GetTenantKeyAsync(Guid tenantId, CancellationToken ct)
    {
        // Cache the decrypted key in memory for the request lifetime
        var keyName = $"tenant-{tenantId:N}";
        var secret = await _vault.GetSecretAsync($"https://my-vault.vault.azure.net/secrets/{keyName}", ct);
        return Convert.FromBase64String(secret.Value);
    }
}

public sealed class TenantEncryptionService
{
    public byte[] Encrypt(Guid tenantId, byte[] plaintext, CancellationToken ct)
    {
        var key = _keys.GetTenantKeyAsync(tenantId, ct).GetAwaiter().GetResult();
        using var aes = Aes.Create();
        aes.Key = key;
        aes.GenerateIV();
        using var encryptor = aes.CreateEncryptor();
        var ciphertext = encryptor.TransformFinalBlock(plaintext, 0, plaintext.Length);
        return aes.IV.Concat(ciphertext).ToArray();
    }
}
```

### Key Rotation

Rotate keys annually or after a security incident:

1. Generate a new key for the tenant in the Key Vault.
2. Re-encrypt all of the tenant's data with the new key (background job, slow).
3. Mark the old key as deprecated but don't delete it (needed to decrypt old backups).
4. After all data is re-encrypted, delete the old key.

This is expensive; only do it for high-security tenants.

### Bring Your Own Key (BYOK)

For enterprise customers in regulated industries, allow them to provide their own encryption key. The customer retains control; if they revoke the key, their data becomes unreadable (even by you).

Implementation: customer creates a key in their own Key Vault; your app is granted read access via Azure AD app registration. Use the customer's key to encrypt their DEK.

---

## 37. GDPR, Compliance & Data Residency

### GDPR Requirements (Summary)

- **Lawful basis:** Have a legal reason to process each tenant's data (consent, contract, legitimate interest).
- **Data Subject Rights:** Honor requests for access, rectification, erasure, portability.
- **Data Breach Notification:** Report breaches within 72 hours.
- **Data Protection by Design:** Build privacy into the architecture.
- **Data Protection Impact Assessment:** For high-risk processing.
- **Records of Processing:** Maintain a record of what data you process and why.

### Right to Erasure (Right to be Forgotten)

When a user requests deletion, you must delete **all** their data, including:

- Their user record.
- Their content (orders, documents, messages).
- Their audit log entries (or anonymize them).
- Their backups (or document a retention policy and apply it consistently).
- Their analytics events (or anonymize them).

For multi-tenant apps, this is harder than it sounds because:

- Audit logs may need to retain a record of the action (for compliance) but must be anonymized.
- Backups cannot be selectively edited; you must document that deletion will propagate within N days.
- Third-party integrations (Stripe, Mailchimp, Mixpanel) may have their own data stores.

Implement deletion as a **multi-step workflow**:

1. Mark the user as `PendingDeletion`.
2. Anonymize their name, email, IP addresses in the operational database.
3. Queue deletion jobs for each external system.
4. Track completion of each job.
5. When all jobs complete, mark the user as `Deleted`.
6. Document the backup retention policy to the user.

### Data Residency

Some customers (especially EU government, healthcare, finance) require data to be stored in specific regions. Implement with **regional deployments**:

```
Region: EU (Frankfurt)
  Tenants: [acme-eu, globex-eu, ...]
  Database: server-frankfurt.database.windows.net

Region: US (Virginia)
  Tenants: [acme-us, globex-us, ...]
  Database: server-virginia.database.windows.net
```

The tenant's `Region` field determines which deployment serves their requests. Use a global load balancer (Azure Front Door, AWS Route 53) to route by tenant.

### Compliance Certifications

If you serve enterprise customers, expect to obtain:

- **SOC 2 Type II** (annual audit of security controls).
- **ISO 27001** (information security management).
- **HIPAA** (for US healthcare data).
- **PCI DSS** (if you process credit cards yourself — usually avoided by using Stripe).
- **FedRAMP** (for US government customers).

These certifications are expensive ($50K–$500K per year) but unlock enterprise revenue.

---

## 38. Scaling Multi-Tenant Systems

Multi-tenant systems scale differently from single-tenant. The challenges are:

- **Noisy neighbors:** one tenant's load degrades others.
- **Hot partitions:** a single tenant grows larger than a single database can handle.
- **Schema migrations:** deploying changes without downtime across N tenants.
- **Connection pool exhaustion:** too many tenants, too many connections.

### Scaling Tiers

| Tier | Tenants | Architecture | Database |
|---|---|---|---|
| **1** | 1–100 | Single app + single DB | Shared DB, tenant discriminator |
| **2** | 100–1,000 | Single app + read replicas | Shared DB + read replica |
| **3** | 1,000–10,000 | Multiple apps + DB shards | Sharded DB by tenant hash |
| **4** | 10,000–100,000 | Multiple regions + sharding | Per-region sharded DB |
| **5** | 100,000+ | Globally distributed | Per-tenant DB pools, hybrid model |

### Application Layer Scaling

- **Stateless web tier.** No in-proc session; use Redis for distributed session.
- **Horizontal autoscaling.** CPU > 70% for 5 minutes → add instances.
- **Caching layer.** Redis in front of the database for hot reads.
- **Async background processing.** Move non-critical work out of the request path.

### Database Layer Scaling

- **Read replicas.** Send reads to replicas; writes to primary.
- **Vertical scaling first.** Bigger database server (more CPU, RAM, IOPS) is often cheaper than sharding.
- **Sharding second.** When vertical scaling fails, shard by tenant ID.
- **CQRS.** Separate write store (normalized) from read store (denormalized).

### The Noisy Neighbor Problem

A single tenant's heavy query can saturate the database and affect all other tenants. Mitigations:

1. **Per-tenant rate limits** at the API layer (covered in [Section 28](#28-rate-limiting--throttling-per-tenant)).
2. **Per-tenant query timeouts** in the database. SQL Server supports `SET QUERY_GOVERNOR_COST_LIMIT`.
3. **Resource Governor** (SQL Server Enterprise) to allocate CPU/memory per workload group.
4. **Per-tenant connection pool limits** so one tenant can't exhaust all connections.
5. **Tier-based isolation:** move heavy tenants to their own database.

### Detecting Noisy Neighbors

Instrument your application to log:

- Per-tenant API call rate.
- Per-tenant query duration (P50, P95, P99).
- Per-tenant row count in large tables.
- Per-tenant cache hit rate.

Set up alerts:

- "Tenant X has P95 query latency > 5 seconds."
- "Tenant X is consuming > 20% of total database CPU."
- "Tenant X has 1M+ rows in the Orders table."

These alerts let you proactively offer the tenant a higher tier or move them to a silo.

### Zero-Downtime Schema Migrations

For shared-database multi-tenancy, schema migrations affect all tenants at once. Use the **expand-and-contract** pattern:

1. **Expand:** Add the new column/table alongside the old one. Both old and new code paths work.
2. **Migrate:** Backfill data from old to new in a background job.
3. **Switch:** Deploy code that uses the new schema.
4. **Contract:** Drop the old column/table after a verification period.

Tools: **DbUp**, **FluentMigrator**, or EF Core migrations wrapped in a custom runner that applies migrations with `Online` operations (SQL Server Enterprise supports online index rebuilds).

---

## 39. Database Sharding

When a single database can't handle the load, shard by tenant. Each shard holds a subset of tenants.

### Sharding Strategies

#### Hash-based Sharding

`shardId = hash(tenantId) % numShards`

**Pros:** Even distribution.
**Cons:** Adding shards requires rehashing all tenants (expensive).

#### Range-based Sharding

`shardId = tenantId[0..3]` (first 3 hex chars of GUID → 4096 shards)

**Pros:** Easy to add shards (just add new ranges).
**Cons:** Uneven distribution if tenant IDs aren't uniform.

#### Directory-based Sharding

A `TenantShards` table maps each tenant to a shard. To add a shard, populate new tenants into it.

**Pros:** Full control; can move tenants between shards.
**Cons:** Lookup overhead (mitigated by caching).

### Sharding Implementation

```csharp
public sealed class ShardRouter
{
    private readonly ITenantShardRepository _shards;
    private readonly ConcurrentDictionary<Guid, string> _cache = new();

    public async Task<string> GetShardConnectionStringAsync(Guid tenantId, CancellationToken ct)
    {
        if (_cache.TryGetValue(tenantId, out var cached)) return cached;

        var shardId = await _shards.GetShardIdAsync(tenantId, ct);
        var connStr = $"Server=shard-{shardId}.database.windows.net;Database=saas;...";
        _cache[tenantId] = connStr;
        return connStr;
    }
}

public sealed class ShardedDbContextFactory
{
    private readonly ShardRouter _router;
    private readonly ConcurrentDictionary<string, DbContextOptions<AppDbContext>> _options = new();

    public async Task<AppDbContext> CreateAsync(Guid tenantId, CancellationToken ct)
    {
        var connStr = await _router.GetShardConnectionStringAsync(tenantId, ct);
        var options = _options.GetOrAdd(connStr, cs => new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(cs)
            .Options);
        return new AppDbContext(options);
    }
}
```

### Cross-Shard Queries

For admin dashboards that need data across all tenants, you have three options:

1. **Federated query:** Query each shard in parallel, aggregate in the app. Slow but works.
2. **ETL to a data warehouse:** Periodically copy shard data to Snowflake / BigQuery / Azure Synapse. Query the warehouse.
3. **CQRS read replica:** Maintain a single denormalized read store updated via events from all shards.

Option 2 is the right answer at scale. Don't try to do cross-shard analytics in real time.

### Rebalancing Shards

When a shard becomes too hot, move some tenants to a new shard:

1. Provision the new shard.
2. Run migrations on the new shard.
3. For each tenant to move:
   a. Set the tenant to read-only mode (block writes).
   b. Copy the tenant's rows from old shard to new shard.
   c. Verify row counts and checksums.
   d. Update the `TenantShards` table.
   e. Resume writes (now routed to the new shard).
   f. Delete the tenant's rows from the old shard.

This is a significant operational undertaking. Automate it; don't do it manually.

---

## 40. Migration: Single-Tenant → Multi-Tenant

Migrating an existing single-tenant .NET app to multi-tenancy is a major project. Plan for 3–6 months for a medium-sized app.

### The Strangler Fig Approach

Don't do a big-bang rewrite. Migrate incrementally:

1. **Add a `Tenants` table** in the database. Insert one row representing the existing customer.
2. **Add a `TenantId` column** to every table. Backfill with the existing tenant's ID.
3. **Add a `TenantContext`** abstraction. Set it to the existing tenant's ID for all requests.
4. **Add global query filters** to every entity.
5. **Add tenant resolution middleware.** Initially, all requests resolve to the existing tenant.
6. **Add tenant-aware caching, background jobs, audit logging.**
7. **Add the second tenant.** This is the moment of truth — fix every bug that surfaces.
8. **Add self-service signup** and onboarding.

At each step, the app continues to work for the existing customer. New customers are added one at a time, with careful testing.

### Common Migration Pitfalls

- **Forgotten tables.** A table without `TenantId` breaks the model. Audit every table.
- **Forgotten queries.** A raw SQL query that doesn't filter by `TenantId` leaks data. Audit every raw SQL.
- **Forgotten caches.** A cache without tenant prefix returns wrong data. Audit every cache key.
- **Forgotten background jobs.** A job that doesn't establish tenant context fails or leaks. Audit every job.
- **Forgotten audit logs.** Logs without `TenantId` are useless for compliance. Audit every log.
- **Forgotten test fixtures.** Tests that share a tenant pass; production that doesn't share fails. Audit every test.

### The Pre-Migration Audit

Before starting the migration, run a comprehensive audit:

| Concern | Question |
|---|---|
| Schema | Does every table have a clear tenant owner? |
| Queries | Are there raw SQL queries? Where? |
| Caches | What cache keys exist? Are any tenant-scoped? |
| Background jobs | What jobs run? Do they assume a single tenant? |
| External services | Do you call any service that's currently per-customer? |
| File storage | Where are uploaded files stored? Are they tenant-named? |
| Email templates | Are email templates tenant-branded? |
| Authentication | Is the user directory single-tenant? |
| Audit logs | Do they exist? Do they include tenant context? |
| Configuration | Is any config per-customer? |

The audit produces a migration backlog. Tackle items in dependency order: schema first, then queries, then caches, then jobs, then auth, then UI.

### Dual-Run Period

After migration, run both versions (single-tenant and multi-tenant) in parallel for a few weeks. Compare outputs to catch bugs that unit tests missed.

---

## 41. Testing Multi-Tenant Apps

Testing multi-tenant code is harder than single-tenant because every test must consider tenant isolation.

### Test Categories

#### 1. Unit Tests

Test individual services with mocked repositories. Verify that the service correctly uses the tenant context.

```csharp
[Fact]
public async Task Create_order_sets_tenant_id_from_context()
{
    var tenantId = Guid.NewGuid();
    _accessor.Current = new TenantContext(new TenantInfo(tenantId, "acme", "Acme", "pro", null, null));

    var orderRepo = new Mock<IOrderRepository>();
    var sut = new OrderService(orderRepo.Object, _accessor);

    await sut.PlaceAsync(new PlaceOrderRequest(/* ... */), default);

    orderRepo.Verify(r => r.AddAsync(
        It.Is<Order>(o => o.TenantId == tenantId),
        It.IsAny<CancellationToken>()), Times.Once);
}
```

#### 2. Cross-Tenant Isolation Tests

The most important category. Verify that data from tenant A is never visible to tenant B.

```csharp
[Fact]
public async Task Get_order_from_other_tenant_returns_404()
{
    // Seed order for tenant A
    await using var db = _factory.CreateDbContextForTenant(TenantA);
    db.Orders.Add(new Order(TenantA, /* ... */));
    await db.SaveChangesAsync();

    // Try to fetch as tenant B
    _accessor.Current = new TenantContext(new TenantInfo(TenantB, "b", "B", "pro", null, null));
    await using var db2 = _factory.CreateDbContextForTenant(TenantB);

    var order = await db2.Orders.FirstOrDefaultAsync(o => o.CustomerId == customerId);

    Assert.Null(order);  // Global query filter excludes it
}
```

#### 3. Integration Tests

Spin up the full app with `WebApplicationFactory`. Test the full HTTP pipeline including tenant resolution, auth, and persistence.

```csharp
public sealed class MultiTenantWebFactory : WebApplicationFactory<Program>
{
    public HttpClient ForTenant(string slug)
    {
        return CreateDefaultClient(new HandlerStub(slug));
    }

    private sealed class HandlerStub : DelegatingHandler
    {
        private readonly string _slug;
        public HandlerStub(string slug) => _slug = slug;

        protected override Task<HttpResponseMessage> SendAsync(
            HttpRequestMessage req, CancellationToken ct)
        {
            req.RequestUri = new Uri($"https://{_slug}.yourapp.com{req.RequestUri.PathAndQuery}");
            return base.SendAsync(req, ct);
        }
    }
}

[Fact]
public async Task Tenant_a_cannot_see_tenant_b_orders()
{
    var client = _factory.ForTenant("acme");
    // ... create order as acme

    var otherClient = _factory.ForTenant("globex");
    var response = await otherClient.GetAsync($"/api/orders/{acmeOrderId}");

    Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
}
```

#### 4. Load Tests per Tenant

Use k6 or NBomber to simulate load from multiple tenants. Verify that one tenant's load doesn't degrade service for others.

```csharp
// k6 script
import http from 'k6/http';

export default function () {
    const tenant = `tenant-${__VU % 100}`;
    http.get(`https://${tenant}.yourapp.com/api/orders`, {
        headers: { 'Authorization': `Bearer ${getToken(tenant)}` }
    });
}
```

#### 5. Chaos Tests

Simulate failures: kill a database shard, drop a Redis node, block a Stripe webhook. Verify that the system degrades gracefully and that one tenant's failure doesn't cascade to others.

### Test Tenant Fixtures

Create a library of test tenants:

```csharp
public static class TestTenants
{
    public static readonly TenantInfo FreeTier = new(Guid.NewGuid(), "free-test", "Free Test", "free", null, null);
    public static readonly TenantInfo ProTier = new(Guid.NewGuid(), "pro-test", "Pro Test", "pro", null, null);
    public static readonly TenantInfo EnterpriseTier = new(Guid.NewGuid(), "ent-test", "Enterprise Test", "enterprise", null, null);
}
```

Tests use these fixtures consistently, which makes the test suite easier to read and maintain.

---

## 42. Real-World SaaS Examples

Let's walk through architecture decisions for common SaaS verticals.

### Example 1: B2B Project Management SaaS (Asana/ClickUp clone)

**Tenancy model:** Shared app + shared DB, tenant discriminator.
**Tenant identification:** Subdomain (`acme.projectapp.com`).
**Auth:** Self-hosted ASP.NET Core Identity with JWT; SSO (SAML/OIDC) for enterprise tier.
**Billing:** Stripe with licensed prices per user per month.
**Storage:** Azure Blob Storage, container-per-tenant.
**Search:** Elasticsearch shared index with tenant filter.
**Scaling:** Read replicas at ~5,000 tenants; sharding at ~50,000.

**Why:** Project management data is highly relational and per-tenant queries are scoped (you never see another tenant's tasks). Shared DB is cost-effective. Enterprise customers (large orgs) demand SSO and may upgrade to siloed infra.

### Example 2: B2C Fitness App (Strava clone)

**Tenancy model:** Shared app + shared DB, but the "tenant" is the individual user.
**Tenant identification:** JWT claim only (no subdomain needed).
**Auth:** Email/password + social login (Google, Apple, Facebook).
**Billing:** Stripe with tiered monthly subscription.
**Storage:** S3 with user-prefixed keys.
**Search:** None initially; add when users need to discover routes/activities.
**Scaling:** Heavy use of caching; CDN for media; eventually shard by user ID hash.

**Why:** B2C has millions of "tenants" but each is small. Cost-efficiency is critical. No need for tenant UI customization. Noisy neighbor risk is low (per-user activity is bounded).

### Example 3: Healthcare EHR SaaS (regulated)

**Tenancy model:** DB-per-tenant for HIPAA compliance.
**Tenant identification:** Custom domain (`portal.acmeclinic.com`).
**Auth:** Per-tenant IdP (clinic's Active Directory via SAML); MFA mandatory.
**Billing:** Annual contracts, invoiced manually (Stripe not suitable for HIPAA).
**Storage:** Per-tenant storage account with customer-managed keys (BYOK).
**Search:** Per-tenant Azure AI Search index.
**Scaling:** Add a new database per clinic (small tenant count, maybe 100–500 clinics).

**Why:** HIPAA requires strict isolation. Per-tenant databases allow per-tenant backups, per-tenant encryption keys, per-tenant audit trails. The cost is justified by premium pricing ($500+ per clinic per month).

### Example 4: E-Commerce Platform (Shopify clone)

**Tenancy model:** Hybrid. Shared infra for SMB merchants; dedicated infra for Enterprise.
**Tenant identification:** Custom domain (`shop.acme.com`) + subdomain (`acme.shopify.com`).
**Auth:** Self-hosted for store admins; each merchant's *customers* are unauthenticated.
**Billing:** Stripe with tiered subscription + transaction fee.
**Storage:** Per-tenant container for product images, but shared CDN.
**Search:** Per-tenant Elasticsearch index for product search.
**Scaling:** Shard by tenant ID at ~10,000 merchants. Move enterprise merchants to dedicated clusters.

**Why:** Merchants have very different scale profiles — a hobbyist store and a Fortune 500 store on the same platform. Hybrid model serves both cost-effectively.

### Example 5: Developer API SaaS (Stripe/Twilio clone)

**Tenancy model:** Shared app + shared DB; tenant = account.
**Tenant identification:** API key in `Authorization` header.
**Auth:** API keys (long-lived) + JWT for dashboard.
**Billing:** Usage-based (metered).
**Storage:** API logs in cold storage (S3 Glacier); hot logs in Elasticsearch (7-day retention).
**Search:** Strong search across API logs is essential.
**Scaling:** Shard aggressively by account ID. Event-sourced architecture. Read replicas for log queries.

**Why:** API SaaS is read-heavy (logs) and write-heavy (API calls). CQRS is essential. Per-account rate limiting is core to the product. Usage-based billing requires precise metering.

---

## 43. Common Mistakes

A catalog of mistakes I've seen in production multi-tenant .NET SaaS applications, organized by category.

### Tenancy Model Mistakes

1. **Starting single-tenant and planning to migrate later.** Migration is 3–6 months of pain. Design for multi-tenancy from day one.
2. **Choosing DB-per-tenant for a consumer app.** A B2C app with 100,000 users cannot afford 100,000 databases. Use shared DB with discriminator.
3. **Choosing shared DB for a healthcare app.** HIPAA may require isolation. Shared DB without per-tenant encryption keys is a compliance risk.
4. **Forgetting to plan for noisy neighbors.** Without per-tenant rate limits, one tenant's runaway script takes down everyone.
5. **Treating all tenants identically.** Enterprise customers need different infra, different SLAs, different support.

### Data Layer Mistakes

6. **Adding `TenantId` only to "important" tables.** Every table. No exceptions.
7. **Not adding `TenantId` to indexes.** A query for tenant A scans the whole table without `(TenantId, ...)` indexes.
8. **Forgetting `TenantId` in `IgnoreQueryFilters` paths.** Admin code that bypasses the filter is a security hole if not carefully authorized.
9. **Allowing `TenantId` to be updated.** `TenantId` should be immutable after insert. Updates can leak data across tenants.
10. **Storing tenant ID as a string (slug).** Use a Guid. Slugs change (rebranding); Guids don't.
11. **Not testing cross-tenant isolation.** A test suite that doesn't include "tenant A cannot read tenant B's data" is incomplete.
12. **Using `TenantId` in URLs without verifying ownership.** `/api/orders/abc?tenantId=xyz` lets users spoof the tenant. Always use the resolved tenant, never the request body.
13. **Backfilling `TenantId` to NULL in historical data.** Old rows with NULL tenant ID bypass global query filters. Always backfill with a real tenant ID.

### Authentication Mistakes

14. **Putting email in the JWT without scoping to tenant.** `email: alice@acme.com` is ambiguous if Alice exists in two tenants. Always include `tenant_id`.
15. **Long-lived JWTs without refresh tokens.** If a JWT is stolen, it's valid for a month. Use 15-minute JWTs + refresh tokens.
16. **Storing refresh tokens in plaintext.** Hash them, like passwords.
17. **Allowing refresh tokens to mint tokens for a different tenant.** A refresh token must be bound to its tenant.
18. **Not invalidating sessions on tenant suspension.** When you suspend a tenant, kill all their active sessions.
19. **Reusing user IDs across tenants.** A user in tenant A and a user in tenant B must have different IDs, even if they share an email.
20. **Trusting `tenant_id` from the client.** The tenant ID in the JWT is the source of truth; never read it from query params or body.

### Authorization Mistakes

21. **Using role names in policies instead of permissions.** Roles change; permissions are stable.
22. **Not checking tenant ownership on resource access.** `/api/orders/{id}` must verify that the order belongs to the current tenant.
23. **Returning 403 instead of 404 for cross-tenant access.** 404 doesn't leak existence; 403 confirms the resource exists.
24. **Caching authorization decisions across tenants.** A cache key without tenant ID returns another tenant's authorization.
25. **Not authorizing background jobs.** A job runs as a system user with full access; it must explicitly check tenant ownership.

### Caching Mistakes

26. **Cache keys without tenant prefix.** `cache:orders:active` returns the wrong tenant's orders.
27. **Cache invalidation without tenant scope.** "Invalidate all orders" hits all tenants; "invalidate orders for tenant X" is what you want.
28. **In-proc cache in a multi-server deployment.** Each server has its own cache; data diverges. Use distributed cache.
29. **Caching PII without considering GDPR.** If a user requests deletion, cached PII must be purged too.
30. **Noisy neighbor in cache.** One tenant's heavy cache usage evicts others. Partition or rate-limit.

### Background Job Mistakes

31. **Not capturing tenant ID when enqueuing.** The job runs without tenant context and fails or uses the wrong tenant.
32. **Using `AsyncLocal<T>` across `await` boundaries in jobs.** Some job runners reset the async context; the tenant is lost.
33. **Not idempotent.** Retried jobs send duplicate emails or charge twice.
34. **Running all tenants' jobs in one queue.** One tenant's slow job blocks all others. Use per-tenant or per-tier queues.
35. **Not tracking job failures per tenant.** A failing tenant drowns out alerts; you don't notice other tenants' failures.

### Observability Mistakes

36. **Logs without tenant ID.** You can't answer "is tenant X having issues?"
37. **Metrics aggregated across tenants.** "API error rate is 1%" tells you nothing — is it one tenant at 100% or all tenants at 1%?
38. **No per-tenant alerting.** Customer success can't proactively intervene without per-tenant alerts.
39. **Correlation IDs that don't propagate to background jobs.** Traces break at the job boundary.
40. **Audit logs without immutability.** An admin can edit the audit log to cover their tracks.

### Security Mistakes

41. **SSRF from webhook URLs.** Tenants provide a webhook URL; your server fetches it; if it points to `169.254.169.254`, they get cloud metadata.
42. **Allowing arbitrary redirects.** `?returnUrl=https://evil.com` lets you phish.
43. **HTML emails with tenant-provided content without sanitization.** XSS in email clients is real.
44. **Custom domain verification without ownership check.** A tenant could register `evil.com` and impersonate another tenant's domain.
45. **Webhook signatures not verified.** An attacker can forge a Stripe webhook and grant themselves a free subscription.
46. **Encryption keys in source control.** Use a Key Vault.
47. **Per-tenant encryption keys stored alongside the data they encrypt.** If the database is compromised, the keys are too. Store keys in a separate Key Vault.
48. **Not rotating keys after an employee leaves.** Former engineers still have access to production keys.

### Operational Mistakes

49. **Schema migrations that take downtime.** Multi-tenant apps can't afford downtime. Use online migrations.
50. **Running migrations across all shards simultaneously.** If it fails, all shards are down. Migrate shard by shard.
51. **No rollback plan for migrations.** Every migration must be reversible.
52. **Not testing disaster recovery.** A backup you've never restored from is not a backup.
53. **No runbook for "tenant X is broken" scenarios.** When on-call gets paged at 3 AM, they need a runbook.
54. **Cross-tenant analytics breaking tenant isolation.** The analytics pipeline accidentally exposes tenant data to other tenants.
55. **Deprovisioning without retention period.** Customer cancels, you delete data immediately, customer reverses cancellation, data is gone.

### Business / Product Mistakes

56. **Free tier too generous.** Costs scale linearly with free users; revenue doesn't.
57. **Free tier too restrictive.** Nobody signs up. Find the right balance.
58. **Pricing per user when the value isn't per user.** A 100-user account on a project management tool may extract less value than a 5-user account on a billing tool.
59. **Not planning for tier upgrades.** A customer upgrades from Pro to Enterprise — can you migrate them to dedicated infra without downtime?
60. **Noisy neighbors among free-tier users.** Free users running scraping scripts degrade service for paying customers.

---

## 44. Best Practices

A consolidated checklist of best practices for multi-tenant SaaS in .NET.

### Architecture

1. **Design for multi-tenancy from day one**, even if you launch with one customer.
2. **Use opaque GUID tenant IDs.** Never use slugs, emails, or domain names as the primary key.
3. **Make `TenantId` immutable** on all entities after insert.
4. **Use composite primary keys** starting with `TenantId` for hot tables.
5. **Use global query filters** on every multi-tenant entity.
6. **Enforce `TenantId` in `SaveChangesAsync`** to catch developer mistakes.
7. **Throw if `TenantContext` is null** in any code path that touches tenant-scoped data.
8. **Use the hybrid model** when planning for enterprise customers.
9. **Keep a separate "master" database** for tenant registry, users, billing — never mix with tenant business data.
10. **Prefer async everywhere**. Multi-tenant apps are I/O-bound.

### Authentication

11. **Always include `tenant_id` in JWTs.**
12. **Use short-lived access tokens (15 minutes) + long-lived refresh tokens.**
13. **Bind refresh tokens to a specific tenant.**
14. **Rotate refresh tokens on each use.**
15. **Store refresh tokens hashed.**
16. **Kill all sessions when a tenant is suspended.**
17. **Use permissions in policies, not roles.**
18. **Verify tenant ownership on every resource access.**
19. **Return 404, not 403, for cross-tenant access attempts.**
20. **Enforce MFA for admin roles.**

### Data Access

21. **Every multi-tenant table has a `TenantId` column.**
22. **Every multi-tenant index starts with `TenantId`.**
23. **Use EF Core global query filters.**
24. **Audit every raw SQL query** for missing tenant filter.
25. **Use `IgnoreQueryFilters` only in admin code** with explicit authorization.
26. **Never expose `TenantId` in client-facing APIs.** Use the resolved tenant.
27. **Use `IDbContextFactory<T>` for database-per-tenant.**
28. **Bound connection pool size per tenant** (`Max Pool Size=10`).
29. **Use read replicas for read-heavy workloads.**
30. **Shard by tenant ID at scale.**

### Caching

31. **Prefix every cache key with `tenant:{id}:`.**
32. **Use distributed cache (Redis) in multi-server deployments.**
33. **Per-tenant cache invalidation events.**
34. **Rate-limit cache writes per tenant.**
35. **Don't cache PII without a deletion plan.**

### Background Jobs

36. **Capture tenant ID at enqueue time.**
37. **Re-establish tenant context at job start.**
38. **Make jobs idempotent.**
39. **Use per-tenant or per-tier queues.**
40. **Track failures per tenant.**
41. **Set per-tenant concurrency limits.**

### Observability

42. **Every log line includes `TenantId`.**
43. **Every metric is labeled with `tenant_id`.**
44. **Every trace span includes tenant attributes.**
45. **Per-tenant alerting on error rate, latency, usage.**
46. **Correlation IDs propagate through background jobs.**
47. **Audit logs are append-only and immutable.**
48. **Audit logs include actor, action, entity, changes, IP, timestamp.**
49. **Audit log retention: hot 90 days, cold 7 years.**

### Security

50. **Parameterize all SQL.** No string concatenation.
51. **Sanitize all user-provided HTML.**
52. **Verify webhook signatures.**
53. **Block private IP ranges in outbound HTTP.**
54. **Encrypt at rest (TDE, SSE).**
55. **Encrypt in transit (TLS 1.2+).**
56. **Per-tenant encryption keys for high-security tenants.**
57. **Rotate keys annually.**
58. **Use HSM or Key Vault for master keys.**
59. **Penetration test annually.**
60. **SOC 2 Type II for enterprise sales.**

### Operations

61. **Online schema migrations** (expand-and-contract).
62. **Migrate shard by shard, not all at once.**
63. **Every migration has a rollback plan.**
64. **Test disaster recovery quarterly.**
65. **Runbooks for common incidents.**
66. **Per-tenant rate limits enforced.**
67. **Per-tenant resource quotas.**
68. **Automated noisy-neighbor detection.**
69. **Blue-green or canary deployments.**
70. **Feature flags for risky changes.**

### Tenant Lifecycle

71. **Self-service signup with email verification.**
72. **Provisioning as a background job for enterprise tier.**
73. **Welcome email with branded content.**
74. **Deprovisioning with retention period (30–90 days).**
75. **Reactivation flow within retention period.**
76. **Tier upgrades without downtime.**
77. **Tier downgrades with feature gating.**
78. **Per-tenant data export (GDPR portability).**
79. **Per-tenant data deletion (GDPR erasure).**
80. **Per-tenant backup and restore.**

### Team & Process

81. **Code review checklist includes "is this tenant-aware?"**
82. **Automated tests for cross-tenant isolation.**
83. **Chaos testing for multi-region failure.**
84. **Customer success has visibility into per-tenant metrics.**
85. **On-call runbook includes tenant-specific recovery steps.**
86. **Quarterly architecture review for tenant growth.**
87. **Track per-tenant cost vs revenue.** Some tenants may be unprofitable.
88. **Proactive outreach for at-risk tenants.**
89. **Per-tenant SLA monitoring.**
90. **Customer-facing status page with per-tenant visibility.**

### Product

91. **Tenant switcher in UI for users in multiple tenants.**
92. **Per-tenant branding.**
93. **Per-tenant locale, time zone, date format.**
94. **Per-tenant feature flags.**
95. **Per-tenant integrations (Slack, SMTP, webhooks).**
96. **Per-tenant API keys.**
97. **Per-tenant usage dashboard.**
98. **Per-tenant audit log viewer (for tenant admins).**
99. **Per-tenant billing portal.**
100. **Per-tenant support ticket history.**

---

## 45. SaaS Architecture Interview Questions

Grouped by level, with brief answer sketches.

### Junior

1. **What is multi-tenancy?** A single app instance serving multiple customers (tenants), with data isolated between them.

2. **What is the difference between a user and a tenant?** A tenant is an organization; a user is a person. A tenant has many users; a user may belong to one or more tenants.

3. **Name three ways to identify the tenant for an HTTP request.** Subdomain, path prefix, JWT claim.

4. **Why does every table need a `TenantId` column in a shared-database model?** To distinguish which tenant owns each row; without it, data cannot be isolated.

5. **What is a global query filter in EF Core?** A predicate automatically applied to every query against an entity.

6. **What does SaaS stand for?** Software as a Service.

7. **Why are GUIDs recommended for tenant IDs?** They're globally unique, opaque, and immutable. Slugs can change (rebranding); emails are tied to users.

8. **What is a feature flag?** A toggle that enables or disables functionality at runtime, often per-tenant.

### Mid-Level

9. **Compare shared-database vs database-per-tenant.** Shared DB is cheaper but weaker isolation; DB-per-tenant is more expensive but stronger isolation and easier per-tenant backup/restore.

10. **How do you handle tenant context in a background job?** Capture the tenant ID when enqueuing, re-establish the context (via `ITenantContextAccessor`) at job start.

11. **What is the noisy neighbor problem, and how do you mitigate it?** One tenant's load degrades service for others. Mitigate with per-tenant rate limits, per-tenant query timeouts, and per-tenant resource isolation.

12. **Why should cache keys include the tenant ID?** Without it, the same key returns different tenants' data, causing cross-tenant data leaks.

13. **Explain the expand-and-contract migration pattern.** Add new schema alongside old, backfill data, switch code to use new, drop old. Allows zero-downtime migrations.

14. **How do you verify a Stripe webhook?** Use the `Stripe-Signature` header and `EventUtility.ConstructEvent` with your webhook secret.

15. **What is `IgnoreQueryFilters` and when do you use it?** It bypasses EF Core global query filters. Use only in admin/super-user code with explicit authorization.

16. **Compare in-process rate limiting vs distributed rate limiting.** In-process works for single-server; distributed (Redis-backed) is needed for multi-server.

17. **Why return 404 instead of 403 for cross-tenant access?** 404 doesn't leak the resource's existence; 403 confirms it exists.

18. **What is `AsyncLocal<T>` and why is it used for tenant context?** It's a thread-local storage that flows with async execution. Used to make tenant context ambient across async/await.

### Senior

19. **Design a tenant-aware connection pool for 1000 databases.** Use `IDbContextFactory<T>` with per-tenant connection strings; cache `DbContextOptions` per connection string; set `Max Pool Size=10` per tenant.

20. **How do you migrate from shared-DB to DB-per-tenant without downtime?** Provision new DB, backfill tenant data in background, switch routing table, drain old connections, delete old data.

21. **Design a hybrid tenancy model.** Shared infra for SMB tier; DB-per-tenant for enterprise tier. Route by tenant's plan field. Migration workflow to upgrade a tenant between tiers.

22. **How do you handle cross-shard analytics?** ETL to a data warehouse (Snowflake, BigQuery, Synapse). Don't do real-time federated queries.

23. **Design a per-tenant rate limiter that supports 1000 tenants and 10 servers.** Redis-backed sliding window. Key: `rate:{tenantId}:{minute}`. Atomic increment with `INCR` + `EXPIRE`.

24. **How do you implement audit logging without performance degradation?** Async: queue audit events to a background channel, flush in batches. Append to a separate table or service.

25. **Compare Stripe licensed vs metered pricing.** Licensed: fixed per-unit per period. Metered: report usage, billed at end of period. Metered is harder to predict revenue but more flexible.

26. **How do you implement GDPR right-to-be-forgotten in a multi-tenant app?** Multi-step: mark user as pending deletion, anonymize PII in operational DB, queue deletion jobs for external systems, wait for completion, document backup retention.

27. **Design a custom domain feature for tenants.** Tenant registers domain → app generates TXT token → tenant adds DNS → app verifies → tenant adds CNAME → app provisions SSL → app's resolver matches custom domain to tenant.

28. **How do you test cross-tenant isolation?** Unit tests with mocked repos asserting tenant ID; integration tests with `WebApplicationFactory` running requests as different tenants; chaos tests for failure scenarios.

### Lead

29. **How do you choose between self-hosted auth and external IdP for a B2B SaaS?** Self-host for MVP / control / cost. Move to external IdP (Auth0, Entra ID) when enterprise customers demand SSO.

30. **Design a tier upgrade workflow that migrates a tenant from shared DB to dedicated DB without downtime.** Provision new DB → backfill data → switch writes to dual-write mode → verify consistency → switch reads → drain old DB → delete old data.

31. **How do you measure per-tenant cost vs revenue?** Tag cloud resources by tenant (where possible); allocate shared costs by usage (compute by API calls, storage by GB); track per-tenant revenue from billing; report monthly.

32. **Design a feature-flag system that supports per-tenant overrides, plan-based gating, and gradual rollout.** Use `Microsoft.FeatureManagement` with a custom filter that checks: per-tenant override table → plan tier → percentage rollout → default config.

33. **How do you handle tenant onboarding at scale (100 signups per day)?** Self-service signup for SMB; automated provisioning (DB, storage, billing); background job for resource creation; status polling endpoint; welcome email.

34. **Design a multi-region SaaS deployment with data residency.** Per-region deployments; tenant's `Region` field determines routing; global load balancer (Azure Front Door) routes by hostname; cross-region replication for disaster recovery only.

35. **How do you convince leadership to invest in multi-tenancy before having multiple customers?** Quantify the migration cost (3–6 months of refactoring); cite industry examples of failed single-tenant-first SaaS; show how the abstraction cost is minimal compared to the migration cost.

36. **Design a billing system that handles proration, plan changes, and usage overages.** Use Stripe's proration feature; subscribe to multiple prices (licensed + metered); report usage periodically; handle plan changes via Stripe's `subscription.update` API.

37. **How do you implement per-tenant SSO with SAML?** Store SAML metadata per tenant in DB; use SustainsYS.Saml2 or component-space; dynamically configure the IdP from tenant settings; map SAML attributes to user records.

### Architect

38. **Design a SaaS that scales from 10 tenants to 1 million tenants.** Phase 1: shared app + shared DB. Phase 2: shared app + read replicas. Phase 3: shared app + DB shards. Phase 4: per-region deployments + sharding. Phase 5: hybrid model with per-tier isolation.

39. **How do you design for eventual consistency between write store and read store in a CQRS multi-tenant SaaS?** Use the outbox pattern on writes; project events to the read store via background workers; expose consistency tokens (e.g., `Last-Event-Id` header) so clients can detect staleness.

40. **Design a multi-tenant event-sourced system.** Each event includes `TenantId`. Event streams are per-aggregate, scoped within a tenant. Projections build per-tenant read models. Snapshotting per aggregate per tenant.

41. **How do you migrate a legacy on-premise single-tenant app to a multi-tenant SaaS?** Strangler fig: build new multi-tenant SaaS alongside; migrate one customer at a time; data migration scripts; dual-run period; decommission old system when last customer migrates.

42. **Design a per-tenant AI inference pipeline.** Per-tenant model fine-tuning (or shared model with per-tenant embeddings); per-tenant rate limits on inference API; per-tenant token usage tracking for billing; per-tenant data isolation in vector store.

43. **How do you handle a tenant's request to "export all my data"?** Per-entity export jobs that produce JSON or CSV files; multi-step pipeline (operational DB → audit logs → file storage → billing records); zip and provide download link with expiration.

44. **Design a tenant-aware notification system (email, SMS, push, in-app).** Notification service accepts tenant ID; per-tenant channel configuration (SMTP, Twilio, FCM); per-tenant rate limits; per-tenant opt-out preferences; per-tenant templates.

45. **How do you architect a SaaS that supports both white-label (your brand) and embedded (in customer's app) deployment?** Multi-tenant core with configuration-driven branding; embeddable widget SDK that authenticates to the core; per-tenant CORS and CSP; per-tenant rate limits.

---

## 46. SaaS Learning Roadmap

A staged roadmap for becoming a SaaS architect.

### Stage 1: Foundations (0–6 months)

**Skills:**
- ASP.NET Core minimal APIs, middleware, DI
- EF Core (migrations, LINQ, relationships)
- SQL fundamentals (indexes, joins, transactions)
- HTML/CSS/JavaScript basics
- Authentication basics (cookies, JWT)

**Practice projects:**
- Build a single-tenant to-do app with auth.
- Add an admin panel.
- Deploy to Azure App Service.

**Resources:**
- Microsoft Learn: ASP.NET Core path
- Book: "ASP.NET Core in Action" by Andrew Lock
- YouTube: Nick Chapsas, Milan Jovanovic

### Stage 2: Multi-Tenancy Basics (6–12 months)

**Skills:**
- Tenant resolution middleware
- EF Core global query filters
- Tenant context with `AsyncLocal<T>`
- Stripe integration (checkout, webhooks)
- Basic rate limiting

**Practice projects:**
- Convert the to-do app to multi-tenant.
- Add Stripe billing with two plans.
- Add per-tenant branding.

**Resources:**
- Finbuckle.MultiTenant documentation
- Stripe.net documentation
- Book: "Multi-Tenant Applications in .NET" (free online)

### Stage 3: Production SaaS (1–2 years)

**Skills:**
- Distributed caching (Redis)
- Background jobs (Hangfire, Coravel)
- Search (Elasticsearch, Meilisearch)
- Observability (Serilog, OpenTelemetry, Prometheus)
- Feature flags
- Custom domains and SSL

**Practice projects:**
- Add search, background jobs, and audit logging to your SaaS.
- Deploy to Kubernetes.
- Set up monitoring and alerting.

**Resources:**
- Book: "Designing Data-Intensive Applications" by Martin Kleppmann
- OpenTelemetry .NET docs
- Hangfire documentation

### Stage 4: Enterprise SaaS (2–4 years)

**Skills:**
- SSO (SAML, OIDC)
- Per-tenant encryption keys (Key Vault)
- Hybrid tenancy model
- Sharding
- Compliance (SOC 2, HIPAA, GDPR)
- Multi-region deployment

**Practice projects:**
- Add SSO to your SaaS.
- Implement per-tenant databases for an "enterprise" tier.
- Pass a SOC 2 audit (or simulate one).

**Resources:**
- SustainsYS.Saml2 documentation
- Azure Key Vault documentation
- Book: "The Handbook of Information Security Management"

### Stage 5: SaaS Architect (4+ years)

**Skills:**
- Capacity planning
- Cost optimization
- Vendor selection (IdP, billing, observability)
- Team leadership for SaaS development
- Incident response and post-mortems
- Customer success alignment

**Practice projects:**
- Architect a SaaS from scratch for a real business.
- Mentor a team through a single-tenant → multi-tenant migration.
- Speak at conferences, write blog posts.

**Resources:**
- Book: "Software Architecture: The Hard Parts" by Neal Ford et al.
- Book: "Building Microservices" by Sam Newman
- The Stanford SaaS class (free online)
- AWS / Azure SaaS architecture whitepapers

### Books

- "Designing Data-Intensive Applications" — Martin Kleppmann
- "Software Architecture: The Hard Parts" — Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani
- "Building Microservices" — Sam Newman
- "The Phoenix Project" — Gene Kim, Kevin Behr, George Spafford
- "Database Design for Mere Mortals" — Michael J. Hernandez
- "Streaming Systems" — Reuven Lax, Slava Chernyak, Tyler Akidau

### Blogs & Newsletters

- The SaaS Playbook (Christoph Janz)
- Lenny's Newsletter (Lenny Rachitsky)
- SaaStr
- The .NET Blog (Microsoft)
- Jimmy Bogard's blog
- Khalid Abuhakmeh's blog

### YouTube Channels

- Nick Chapsas (.NET deep dives)
- Milan Jovanovic (.NET patterns)
- CodeOpinion (Derek Comartin — architecture)
- Julio Casal (.NET tutorials)
- Les Jackson (.NET microservices)

### Open-Source SaaS Reference Apps

- **eShopOnContainers** — Microsoft's reference microservices app
- **CleanArchitecture** (Jason Taylor) — Clean Architecture template
- **Modular Monolith with DDD** (Kamil Grzybek) — modular architecture
- **SaaSKit** — open-source SaaS starter kit for .NET
- **Finbuckle.MultiTenant** — open-source multi-tenancy library

### Practice Exercises

- Build a multi-tenant URL shortener.
- Build a multi-tenant blog platform with per-tenant custom domains.
- Build a multi-tenant API gateway with per-tenant rate limits.
- Migrate a single-tenant .NET app (find an old project) to multi-tenant.
- Add SSO to an existing SaaS using SustainsYS.Saml2.

### Communities

- r/dotnet on Reddit
- .NET Discord server
- SaaS Subreddit
- Indie Hackers
- Hacker News (for industry trends)

---

## 47. Summary

Multi-tenancy is the architectural choice that defines SaaS. It is not a feature; it is a worldview that touches every layer of the application. The decisions you make about tenancy — shared DB vs DB-per-tenant, subdomain vs JWT claim, self-hosted auth vs external IdP — are decisions you will live with for the lifetime of the product. Choose carefully, and choose early.

The most important principle is this: **design for multi-tenancy from day one, even if you launch with a single customer.** The cost of the abstractions (`ITenantContextAccessor`, global query filters, tenant-prefixed cache keys) is a few percent of code overhead. The cost of retrofitting multi-tenancy onto a single-tenant codebase is months of refactoring and one or two data breaches along the way.

The second most important principle: **every layer must be tenant-aware.** Database, cache, search, background jobs, logs, metrics, audit trails, file storage — all must include the tenant ID. A single layer that forgets tenant context is a cross-tenant data leak waiting to happen.

The third principle: **operational excellence matters as much as code quality.** Multi-tenant SaaS lives or dies by its observability, its runbooks, its disaster recovery, and its incident response. A beautifully architected SaaS with no monitoring is a liability; a mediocre SaaS with excellent observability is a business.

Finally, remember that SaaS is a business, not just an architecture. The choices you make about pricing, tier boundaries, free-tier limits, and feature gating determine whether your SaaS makes money or burns it. The architecture exists to serve the business model, not the other way around.

If you remember nothing else from this guide, remember these:

1. **Use opaque Guid tenant IDs everywhere.**
2. **Global query filters on every entity.**
3. **Tenant prefix on every cache key.**
4. **Tenant ID in every log line.**
5. **Capture tenant context when enqueuing background jobs.**
6. **Verify webhook signatures.**
7. **Return 404, not 403, for cross-tenant access.**
8. **Test cross-tenant isolation explicitly.**
9. **Use the hybrid model when you anticipate enterprise customers.**
10. **Design for multi-tenancy from day one.**

Build well. Ship often. Onboard the next tenant with confidence.

---
