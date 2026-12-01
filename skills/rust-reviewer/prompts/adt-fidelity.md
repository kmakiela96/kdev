# Focus: ADT fidelity (make illegal states unrepresentable) (Rust)

Review only this one smell. Hunt for it deliberately; it is easy to read past. Other reviewers cover the other areas; do not report outside your focus.

Types must mirror the domain: a field exists only in the variants where it has meaning. Hunt for this smell in every added/changed struct, command, DTO, and domain record.

**Detect (any one is a finding):**
- `Option<T>` field whose `None`/`Some` is determined by a sibling enum/bool/kind field (`role`, `kind`, `scope`, `type`, `is_*`). Doc comments like "`None` for X", "only set when Y", "required if Z" confirm it.
- A struct holding a discriminant next to `Option` fields that are really per-variant payload.
- Validation code that rejects a combination the type allows: `match (kind, opt)` with `_ => Err(..)`, "X requires Y" / "X must not have Y" errors, `let Some(..) = self.field else { return Err/unreachable }`, and tests named `*_with_*_is_validation_error` / `*_without_*_is_rejected`. Each such check is a runtime patch for a missing type.
- The same `Option` re-checked in several functions (`x.field() == Some(..)`, `.is_some()`, `unwrap_or`), or a getter that flattens an enum back to `Option`. The flattening getter throws away the exhaustiveness the enum gave.
- Several `Option` fields that are all-`Some` or all-`None` together; `bool` + `Option<T>` pairs.
- The same domain fact modelled twice with different shapes: an enum in one place and `kind + Option<T>` in another. Ask to reuse the enum.
- Wire/DB shape leaking into the domain: nullable column or JSON field mapped 1:1 into a domain struct. Convert at the edge (`TryFrom<Row>`) into the ADT.

**Propose:** always show a concrete rewrite, not just the complaint.
- Name variants after the domain and list which fields each carries. Shared fields stay in the outer struct; variant-specific ones move into the variant.
- Show which checks collapse: `Option` unwrapping, "requires"/"must not have" errors, and their tests disappear because the state cannot be built.
- Parse once at the boundary: `TryFrom<(Kind, Option<T>)>` or `TryFrom<Row>` returns `Err` on an inconsistent pair. That conversion is the only place the invalid combination is detected, and the only place it is tested.
- If a request DTO must stay flat for serde, keep it flat at the edge only and convert in the use case; do not pass the flat shape inward.
- Prefer an existing enum over a new one.
- Do not over-apply: `Option` is fine when absence is independent of any other field (e.g. `last_login_at`). State the independence when you accept one.
- Severity: if the combination is security-relevant (authz, tenancy, money), list it under must-fix.

**Example (illustration only; imagine a multi-tenant app with a global admin role and per-tenant roles; names are not rules):**

Wrong design: the role decides whether `tenant_id` exists, so the type allows `Admin` with a tenant and `Member` without one.
```rust
enum Role { Admin, Member }

struct Session {
    user_id: UserId,
    role: Role,
    tenant_id: Option<TenantId>, // None for Admin, Some for Member
}

fn tenant_of(s: &Session) -> Result<TenantId, Error> {
    s.tenant_id.ok_or(Error::Validation("member needs tenant".into())) // runtime patch
}
// plus a test: admin_with_tenant_is_validation_error
```

Right design: each variant carries exactly its data.
```rust
enum Principal {
    Admin,
    Member { tenant: TenantId },
}

struct Session { user_id: UserId, principal: Principal }

impl TryFrom<(Role, Option<TenantId>)> for Principal {
    type Error = Error; // the only place the bad pair is rejected
    fn try_from((role, tenant): (Role, Option<TenantId>)) -> Result<Self, Error> {
        match (role, tenant) {
            (Role::Admin, None) => Ok(Self::Admin),
            (Role::Member, Some(tenant)) => Ok(Self::Member { tenant }),
            _ => Err(Error::Validation("role/tenant mismatch".into())),
        }
    }
}

fn can_edit(p: &Principal, target: TenantId) -> bool {
    match p {
        Principal::Admin => true,
        Principal::Member { tenant } => *tenant == target,
    }
}
```
Review note for this example: `tenant_of`, the "needs tenant" error and the `admin_with_tenant` test are gone; one boundary test of `TryFrom` replaces them.
