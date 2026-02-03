# YAML Essentials (No Fluff)

This repo is **not** about padding GitHub with syntax dumps.
It exists to document **how YAML actually behaves**, the common traps, and how to write YAML that won’t break tools like Kubernetes, CI/CD, or config loaders.

If you want real value: read this once, then use YAML inside real projects.

---

## What YAML Is (and Isn’t)

* YAML is a **data serialization format**
* It is **not a programming language**
* Indentation **is the structure**
* YAML is designed for **humans first, machines second**

---

## Scalars (Basic Values)

```yaml
string: hello
quoted_string: "hello world"
int: 245000
int_with_separator: 245_000   # parsed as 245000
float: 3.14
boolean_true: true
boolean_false: false
null_value: null
```

### Important

* `_` in numbers is **ignored** → `123_45` becomes `12345`
* Commas in numbers (`245,000`) are **INVALID**

---

## Lists (Arrays)

### Correct (Preferred)

```yaml
ports:
  - 80
  - 443
  - 8080
```

### Inline (Valid but avoid for large configs)

```yaml
ports: [80, 443, 8080]
```

### Nested Lists

```yaml
matrix:
  - - 1
    - 2
  - - 3
    - 4
```

Parsed as:

```
[[1,2],[3,4]]
```

---

## Maps (Key–Value Pairs)

```yaml
database:
  host: localhost
  port: 5432
```

Inline map (valid, rarely worth it):

```yaml
database: { host: localhost, port: 5432 }
```

---

## List of Maps (Most Real‑World YAML)

```yaml
services:
  - name: web
    ports:
      - 80
      - 443
  - name: db
    ports:
      - 5432
```

This pattern appears everywhere: Kubernetes, Docker Compose, CI configs.

---

## Anchors & Aliases (Reuse Without Copy‑Paste)

```yaml
defaults: &defaults
  retries: 3
  timeout: 30

service_a:
  <<: *defaults
  name: a

service_b:
  <<: *defaults
  name: b
```

Use sparingly. Overusing anchors makes configs unreadable.

---

## Comments

```yaml
value: 42  # this is a comment
```

* `#` starts a comment
* Everything after it is ignored

---

## Common Mistakes

❌ Tabs instead of spaces
❌ Assuming commas work like JSON
❌ Treating `"80,443"` as a list
❌ Overusing inline syntax
❌ Deep nesting without reason

Example of a **silent bug**:

```yaml
ports: "80,443"   # THIS IS A STRING, NOT A LIST
```

---

## Best Practices

* Prefer **block style** over inline
* Keep nesting shallow
* Optimize for **diff readability**
* Validate YAML before committing
* YAML syntax ≠ tool semantics (K8s, CI, apps decide meaning)

---

