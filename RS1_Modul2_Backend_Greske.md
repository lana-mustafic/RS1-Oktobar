# Modul 2 — greške na backendu

Pregled koda u `Desktop/oktt`. Ostalo (model, veze, migracija, računanje cijena, 409 pravila, jedan `SaveChangesAsync`, zaliha, list handler) odgovara zadatku.

Mijenjaju se samo ova tri mjesta.

---

## 1. Popust 0 se odbija

**Fajl:** `rs1_backend-2025-26/Market.Application/Modules/Catalog/ProductBundles/Commands/Create/CreateProductBundleCommandValidator.cs`

`GreaterThan(0)` vraća 400 za popust `0`. Zadatak dozvoljava cijeli broj od 0 do 50.

**Kod koji stoji:**

```csharp
RuleFor(x => x.DiscountPercent)
    .Cascade(CascadeMode.Stop)
    .GreaterThan(0).WithMessage("Discount is required.")
    .LessThanOrEqualTo(50).WithMessage("Discount cannot be greater than 50.");
```

**Kod koji treba:**

```csharp
RuleFor(x => x.DiscountPercent)
    .InclusiveBetween(
        ProductBundleEntity.Constraints.DiscountPercentMin,
        ProductBundleEntity.Constraints.DiscountPercentMax)
    .WithMessage("Popust mora biti cijeli broj od 0 do 50.");
```

---

## 2. Količina je ograničena na 50

**Fajl:** `rs1_backend-2025-26/Market.Application/Modules/Catalog/ProductBundles/Commands/Create/CreateProductBundleCommandValidator.cs`

`InclusiveBetween` koristi `DiscountPercentMin` i `DiscountPercentMax` (0 i 50), a ne `QuantityMin` i `QuantityMax` (1 i 100). Količina 51–100 vraća 400, iako je ispravna. Poruka kaže „1 and 1000“, a stvarni opseg u kodu je 1–50.

Primjer iz zadatka (količine 3, 2 i 4) i dalje prolazi. Granica 100 ne prolazi.

**Kod koji stoji:**

```csharp
bundles.RuleFor(x => x.Quantity)
    .GreaterThan(0).WithMessage("Quantity is required.")
    .InclusiveBetween(
        ProductBundleEntity.Constraints.DiscountPercentMin,
        ProductBundleEntity.Constraints.DiscountPercentMax)
    .WithMessage("Quantity must be between 1 and 1000.");
```

**Kod koji treba:**

```csharp
item.RuleFor(i => i.Quantity)
    .InclusiveBetween(
        ProductBundleEntity.Constraints.QuantityMin,
        ProductBundleEntity.Constraints.QuantityMax)
    .WithMessage("Količina mora biti cijeli broj od 1 do 100.");
```

---

## 3. POST ne vraća sam Id

**Fajl:** `rs1_backend-2025-26/Market.API/Controllers/ProductBundlesController.cs`

Treći argument `CreatedAtAction` je tijelo odgovora. `new { id }` šalje objekat `{ "id": 7 }`. Zadatak traži broj, na primjer `7`. Status i dalje ostaje 201.

**Kod koji stoji:**

```csharp
int id = await sender.Send(command, ct);

return CreatedAtAction(nameof(List), new { id }, new { id });
```

**Kod koji treba:**

```csharp
var id = await sender.Send(command, ct);
return CreatedAtAction(nameof(List), new { id }, id);
```
