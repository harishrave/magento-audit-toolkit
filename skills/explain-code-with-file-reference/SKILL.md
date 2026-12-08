---
name: explain-code-with-file-reference
description: >-
  Explain Magento 2 / PHP code with precise file and line references, linked to
  /code-audit. Traces controllers, models, plugins, observers, layouts, and
  templates. Use after a code-audit finding to understand the cited file:line,
  or before /code-audit to map a module. Use when the user says
  /explain-code-with-file-reference, asks to explain a module, trace code flow,
  or walk through audit evidence with file paths and line numbers.
disable-model-invocation: true
---

# Explain Code with File Reference

Explain Magento / PHP code with **exact file paths and line numbers**.
Every explanation must cite where things happen — no vague "somewhere in the code."

## Link with `/code-audit`

These skills work as a pair:

| Flow | What to do |
|---|---|
| **After `/code-audit`** | User points at a finding (`file:line` or module) → explain that path with full context, callers/callees, and why the audit flagged it |
| **Before `/code-audit`** | User wants to understand a module first → explain it, then offer `/code-audit app/code/Vendor/Module` for formal findings |
| **During explanation** | If clear audit issues appear, list them as **candidate findings** and recommend `/code-audit` on that scope (do not run a full audit unless asked) |

Accept audit-style inputs:

```
/explain-code-with-file-reference from code-audit finding app/code/Vendor/Module/Plugin/Cart.php:42
/explain-code-with-file-reference evidence: ObjectManager in OrderExport
```

## How to run

```
/explain-code-with-file-reference <module, file, feature, or code-audit evidence>
```

**Examples:**

```
/explain-code-with-file-reference app/code/Vendor/CustomCheckout
/explain-code-with-file-reference how the checkout cart works in this project
/explain-code-with-file-reference app/code/Vendor/Payment/Model/Payment.php
/explain-code-with-file-reference from code-audit finding app/code/Vendor/Module/Plugin/Cart.php:42
```

## Explanation workflow

```
Explain Progress:
- [ ] Step 1: Identify the target (module / file / audit evidence)
- [ ] Step 2: Map the module structure
- [ ] Step 3: Trace execution flow
- [ ] Step 4: Explain with references
- [ ] Step 5: Link to /code-audit (candidate findings + handoff)
```

### Step 1: Identify the target

Determine what to explain:

| Input type | Action |
|---|---|
| Module name (e.g., `Vendor/CustomCheckout`) | Map full module structure |
| File path (e.g., `Model/Payment.php`) | Explain file + trace callers/callees |
| Feature (e.g., "checkout flow") | Find all related files across modules |
| Class/method (e.g., `OrderExport::execute`) | Deep-dive with call chain |
| `/code-audit` finding (`file:line` / title) | Open that evidence first, then explain surrounding flow |

### Step 2: Map the module structure

For a module, show its file tree with purpose:

```bash
# List module files
find app/code/Vendor/Module -type f | sort
```

**Standard Magento module anatomy:**

```
app/code/Vendor/Module/
├── registration.php              → Module registration
├── etc/
│   ├── module.xml                → Module declaration + sequence
│   ├── di.xml                    → Dependency injection preferences/plugins
│   ├── events.xml                → Observer event bindings
│   ├── frontend/routes.xml       → Frontend route declarations
│   ├── adminhtml/routes.xml      → Admin route declarations
│   ├── db_schema.xml             → Database table definitions
│   └── config.xml                → Default configuration values
├── Model/                        → Business logic
├── Api/                          → Service contracts (interfaces)
├── Controller/                   → Request handlers
├── Block/                        → View models for templates
├── view/
│   ├── frontend/
│   │   ├── layout/*.xml          → Layout instructions
│   │   ├── templates/*.phtml     → HTML templates
│   │   └── web/js/*.js           → Frontend JavaScript
│   └── adminhtml/                → Admin UI files
├── Plugin/                       → Interceptors (before/after/around)
├── Observer/                     → Event observers
├── Setup/Patch/                  → Data & schema patches
└── Ui/Component/                 → Admin grid/form data providers
```

### Step 3: Trace execution flow

For any feature or file, trace the full path:

**Frontend request flow:**
```
1. URL hit → routes.xml → Controller
2. Controller → execute() → calls Model/Service
3. Model → Repository/Resource → Database
4. Controller → returns ResultPage
5. Layout XML → Block assignment → Template rendering
6. Template (.phtml) → renders HTML with Block data
```

**Admin request flow:**
```
1. Admin URL → adminhtml/routes.xml → Admin Controller
2. ACL check → _isAllowed() → acl.xml
3. Controller → UI Component or Block
4. ui_component XML → DataProvider → Collection → DB
5. Template renders grid/form
```

**Plugin/Observer flow:**
```
1. Original method called
2. di.xml → Plugin intercepts (before/after/around)
3. events.xml → Observer fires on dispatch
4. Observer/Plugin logic executes
5. Original flow continues
```

### Step 4: Explain with references

**Required citation format** — always use this pattern:

```markdown
**`app/code/Vendor/Module/Controller/Index/Save.php:45`**
The `execute()` method receives the POST data and validates the form:

​```php
public function execute()
{
    $data = $this->getRequest()->getPostValue();  // line 47
    if (!$data) {
        return $this->resultRedirectFactory->create()->setPath('*/*/');  // line 49
    }
    // ...
}
​```

This calls the repository at **`app/code/Vendor/Module/Model/ItemRepository.php:72`**:

​```php
public function save(ItemInterface $item): ItemInterface
{
    $this->resource->save($item);  // line 74 — delegates to ResourceModel
    return $item;
}
​```
```

**Rules for references:**
- Always include the **full file path** from project root
- Always include the **line number** after colon
- Show **relevant code snippet** (5–15 lines, not entire file)
- Explain **what it does and why** after each snippet
- Connect files with arrows: "This calls → that file:line"

### Step 5: Link to `/code-audit`

While explaining, flag **clear** problems as **candidate findings** (explanation first — not a full audit):

```
CANDIDATE FINDING (for /code-audit)
Title: Direct ObjectManager usage
Severity: High
Evidence: app/code/Vendor/Module/Model/Export.php:89
Why it matters: Breaks DI / testability; Magento2 PHPCS will flag
Suggested next: /code-audit app/code/Vendor/Module
```

**Handoff rules:**
- If the user came from `/code-audit` → tie the explanation back to that finding’s `file:line` and say whether the evidence still holds
- If explaining a module with multiple candidates → list them, then recommend:
  `/code-audit app/code/Vendor/Module`
- Do **not** invent audit scores or a full Google Doc report here — that belongs to `/code-audit`
- Do **not** implement fixes unless asked

## Explanation templates

### Module overview

```markdown
# Module: Vendor/ModuleName

**Purpose:** [One sentence — what this module does]
**Location:** `app/code/Vendor/ModuleName/`
**Dependencies:** [Other modules it requires — from module.xml sequence]

## File map

| File | Purpose |
|---|---|
| `etc/module.xml` | Declares module, version, dependencies |
| `etc/di.xml` | 3 plugins, 1 preference |
| `Model/Order.php` | Core business logic for order processing |
| ... | ... |

## How it works

### Entry point
Request enters at **`Controller/Index/Process.php:32`** ...

### Data flow
1. Controller validates input (`:35`)
2. Calls `Model/OrderProcessor.php:58` to transform data
3. Repository saves via `Model/ResourceModel/Order.php:44`
4. Event `vendor_order_save_after` dispatched (`:67`)

### Key integrations
- **Plugin** on `Magento\Sales\Api\OrderRepositoryInterface::save` at `Plugin/OrderSave.php:22`
- **Observer** on `sales_order_place_after` at `Observer/OrderPlaced.php:30`
```

### Single file deep-dive

```markdown
# File: `app/code/Vendor/Module/Model/Payment.php`

**Class:** `Vendor\Module\Model\Payment`
**Extends:** `Magento\Payment\Model\Method\AbstractMethod`
**Purpose:** Custom payment method implementation

## Constructor dependencies (line 25–38)

| Parameter | Type | Purpose |
|---|---|---|
| `$orderRepository` | `OrderRepositoryInterface` | Fetch/save orders |
| `$logger` | `LoggerInterface` | Error logging |
| `$config` | `ScopeConfigInterface` | Read payment config |

## Key methods

### `authorize()` — line 52
Authorizes payment with gateway. Called during checkout place order.
[code snippet + explanation]

### `capture()` — line 89
Captures authorized payment. Called on invoice creation.
[code snippet + explanation]

## Called by
- `Magento\Sales\Model\Order\Payment::place()` during checkout
- Admin "Invoice" action triggers `capture()`

## Calls
- `Gateway/Client.php:34` — API request to payment gateway
- Logs errors to `var/log/payment.log`
```

## Tips

- Start broad (module overview), then drill into specific files if asked
- Always verify file exists before citing — use `find` or `ls` first
- For inherited methods, cite the parent class too
- Show the **connection** between files — don't explain in isolation
- If a file is very large (500+ lines), summarize and cite key sections
- Use the actual code from the project, not generic Magento examples
- When audit evidence is the input, open that `file:line` before expanding the flow

## Related skills

| Skill | When |
|---|---|
| `/code-audit` | Formal findings, health scores, Google Doc finding cards on `app/` |
| `/code-audit app/code/Vendor/Module` | After this explanation, when candidates need a full audit |
| `/reproduce-step` | Log error explanation / reproduce steps only |
| `/phpcs-phpstan-audit` | Deep PHPCS + PHPStan on the same module |
