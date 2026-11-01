# RS1 — Modul 1 — Vodič (19.10.2026.)

> **Cilj ovog dokumenta:** Da možeš ispit doslovno pratiti korak po korak.
> **Pravilo:** Prvo pročitaj šta starter već ima, zatim piši. Koristi `ProductCategories` kao obrazac CRUD-a, ne kao gotovo rješenje.
> **Izvor:** PDF `RS1-ispit-2026-10-19-starter-projekat-I-modul.pdf` + starter projekat.
> **Mjerodavan je tekst zadatka**, ne slike u PDF-u.

---

## Sadržaj

1. [Šta se traži](#1-šta-se-traži)
2. [Šta ovaj vodič NIJE](#2-šta-ovaj-vodič-nije)
3. [Priprema okruženja na ispitu](#3-priprema-okruženja-na-ispitu)
4. [Šta starter već ima, a šta ti moraš napraviti](#4-šta-starter-već-ima-a-šta-ti-moraš-napraviti)
5. [Pregled arhitekture](#5-pregled-arhitekture)
6. [Mapa pojmova](#6-mapa-pojmova)
7. [Kako čitati ovaj zadatak](#7-kako-čitati-ovaj-zadatak)
8. [Bodovna tabela](#8-bodovna-tabela)
9. [Backend — korak po korak](#9-backend--korak-po-korak)
10. [Frontend — korak po korak](#10-frontend--korak-po-korak)
11. [Vizuelni tok rješenja](#11-vizuelni-tok-rješenja)
12. [Kako testirati](#12-kako-testirati)
13. [Najčešće greške i debug](#13-najčešće-greške-i-debug)
14. [Završna checklista prije predaje](#14-završna-checklist-prije-predaje)
15. [Kako razmišljati na ispitu](#15-kako-razmišljati-na-ispitu)
16. [Rječnik pojmova](#16-rječnik-pojmova)

---

## 1. Šta se traži

Na ispitu iz **Razvoja softvera I** od **19.10.2026.**, **Modul 1** je administratorski **CRUD za nabavke proizvoda**.

U starteru je to eksplicitno označeno u sidebaru:

- **„Modul 1 — Nabavke proizvoda“** → ruta `/admin/product-supplies`

**CRUD** znači:

| Slovo | Operacija | Šta korisnik radi |
|-------|-----------|-------------------|
| **C**reate | Dodavanje | Klikne „Nova nabavka“, popuni formu, sačuva |
| **R**ead | Čitanje | Vidi tabelu + učita jednu nabavku za edit |
| **U**pdate | Izmjena | Klikne olovku, mijenja podatke (uključujući primljenost) |
| **D**elete | Brisanje | Klikne kantu, potvrdi u modalu; smije se obrisati **samo neprimljena** |

Radiš **dva sloja iste funkcionalnosti**:

| Sloj | Tehnologija | Gdje pišeš |
|------|-------------|------------|
| **Backend** | .NET Web API + CQRS | Visual Studio, `rs1_backend-2025-26.sln` |
| **Frontend** | Angular + Reactive Forms | VS Code, folder `rs1-frontend-2025-26` |

### Jednom rečenicom

Nabavka veže **jedan proizvod**, **količinu**, **nabavnu cijenu po komadu** i **datum kada se isporuka očekuje**. Status (**Na čekanju / Kasni / Primljena**) se **ne čuva u bazi** — izračunava se. Vrijednost nabavke se također **ne čuva** — računa se kao `Round(nabavna cijena × količina, 2)`.

### Polja entiteta (već postoje)

| Polje | Tip | Značenje |
|-------|-----|----------|
| `Id` | `int` | Iz `BaseEntity` — ne pišeš ga |
| `Code` | `string` | Oznaka, npr. `NAB-0001`, max 20 |
| `ProductId` | `int` | FK na proizvod |
| `Product` | navigacija | Veza na `ProductEntity` |
| `Quantity` | `int` | Naručena količina |
| `UnitCost` | `decimal(18,2)` | Nabavna cijena po komadu |
| `ExpectedAtUtc` | `DateTime` | Datum kada se isporuka očekuje |
| `IsReceived` | `bool` | Da li je roba primljena |
| `CreatedAtUtc`, `ModifiedAtUtc`, `IsDeleted` | audit | Iz `BaseEntity` — ne diraš ručno |

### Status (`SupplyStateType`) — DAT, ne pišeš ga

| Vrijednost | Broj | Pravilo |
|------------|------|---------|
| `NaCekanju` | 1 | nije primljena **i** očekivani datum **nije prije** današnjeg UTC datuma |
| `Kasni` | 2 | nije primljena **i** očekivani datum je **prije** današnjeg UTC datuma |
| `Primljena` | 3 | `IsReceived = true`, **nezavisno od datuma** |

Redoslijed iz PDF-a:

1. Ako je `IsReceived = true` → **Primljena**
2. Inače, ako je očekivani datum prije `DateTime.UtcNow.Date` → **Kasni**
3. Inače → **Na čekanju**

Nabavka čiji je datum **jednak današnjem UTC datumu** još **ne kasni** (seed `NAB-0005`).

Ovo je već urađeno u `ProductSupplyRules.GetState()`. **Ne pišeš tu klasu. Samo je pozivaš u list handleru.**

Vrijednost:

```text
SupplyValue = Round(UnitCost * Quantity, 2, MidpointRounding.AwayFromZero)
```

To radi `ProductSupplyRules.GetSupplyValue()`. Vrijedi i za primljene. **Ne snimaš je u bazu.**

### Obavezna pravila (crveni okvir na ispitu)

- Backend: **CQRS** (Command / Query / Handler / Validator)
- Frontend: **Reactive Forms** za create i edit
- **Toast** za uspjeh i grešku
- **Paginacija** na listi
- **Modal** prije brisanja
- Ne troši vrijeme na dizajn — HTML/CSS već postoji
- **Ne mijenjaj** `Product.Price`, `Product.StockQuantity` niti postojeće module
- Nabavke **ne mijenjaju zalihu** — ni create, ni označavanje primljenom
- Za ovaj modul **nije potrebna nova migracija** niti izmjena postojećih entiteta

### Obavezne rute (ne smiješ mijenjati imena)

```
GET    /ProductSupplies?productId=3&onlyLate=true&paging.page=1&paging.pageSize=5
GET    /ProductSupplies/{id}
POST   /ProductSupplies   { code, productId, quantity, unitCost, expectedAtUtc }
PUT    /ProductSupplies/{id}   { code, productId, quantity, unitCost, expectedAtUtc, isReceived }
DELETE /ProductSupplies/{id}
```

Lista vraća: `id`, `code`, `productId`, `productName`, `unitCost`, `quantity`, `supplyValue`, `expectedAtUtc`, `isReceived`, `state` (broj 1–3).

GET po Id vraća: `id`, `code`, `productId`, `quantity`, `unitCost`, `expectedAtUtc`, `isReceived`.

---

## 2. Šta ovaj vodič NIJE

### Ovo NIJE Modul 2

Sidebar ima i **„Modul 2 — Paketi proizvoda“**. To je drugi ispit (`RS1_Modul2_Vodic.md`). **Ne radi pakete ovdje.**

### Šta NE smiješ izmišljati

Ako to **ne piše** u PDF-u Modula 1:

- novi entitet / novi enum / nova migracija (sve već postoji)
- mijenjanje `StockQuantity` ili `Price` proizvoda
- cache (`ICatalogCacheVersionService`)
- FormArray / stavke paketa
- edit/delete paketa
- poseban frontend endpoint „provjeri otvorene nabavke prije snimanja“ — PDF kaže da se **ne zahtijeva**
- novi exception handler / nova infrastruktura
- unique indeks u bazi — PDF kaže uniqueness u handleru, case-insensitive, uz ignorisanje obrisanih
- čuvanje `State` ili `SupplyValue` kao kolone

---

## 3. Priprema okruženja na ispitu

### 3.1. Alati

| Alat | Za šta |
|------|--------|
| **Visual Studio 2026** | Backend |
| **VS Code** (ili WebStorm) | Frontend |
| **SSMS** | Baza |
| **Browser** | Testiranje + Swagger |

### 3.2. Baza (SSMS)

1. Otvori **SQL Server Management Studio**
2. Server: `10.10.10.18`
3. Authentication: **SQL Server Authentication**
   - User: `sa`
   - Password: `test`
4. Kreiraj **novu bazu** imenom tvog **broja indeksa**

### 3.3. Connection string

Otvori: `rs1_backend-2025-26/Market.API/appsettings.json`

U `ConnectionStrings` → `Main` zamijeni `Database=` na **ime tvoje baze**.

Starter trenutno ima:

```
Server=10.10.10.18,1433;Database=_broj_indeksa2026-10-19;User ID=sa;Password=test;...
```

Stavi svoj indeks umjesto `_broj_indeksa2026-10-19`.

### 3.4. Preuzimanje (na pravom ispitu)

- FTP: `ftp.fit.ba`
- Username: `student_aj`
- Password: `student_aj`
- Fajl: `RS1-ispit-2026-10-19-starter-projekat.zip`
- Kopiraj ZIP na desktop i otpakuj

### 3.5. NPM u učionici

PowerShell blokira `npm.ps1`.

1. U terminalu ukucaj `cmd` i Enter
2. Zatim: `npm install` pa `npm start`

Ako `ng` nije prepoznat:

```
npx ng g c naziv-komponente
```

**Za ovaj ispit ne trebaš generisati nove komponente** — list/add/edit već postoje.

### 3.6. Redoslijed pokretanja

1. **Prvo backend** — `Market.API` (F5). Swagger: `http://localhost:7001/swagger`
2. **Zatim frontend** — u `rs1-frontend-2025-26`: `npm install` → `npm start`
3. Frontend: `http://localhost:4200`
4. Prijava (seed): `admin@market.local` / `Admin123!`

Aplikacija pri startu sama radi `MigrateAsync` i seed. Testni podaci (8 proizvoda + 13 nabavki) ulaze automatski.

### 3.7. Trajanje i predaja

- Trajanje: **100 min + 20 min dodatno**
- Upload: **jedan ZIP** (backend + frontend), **obriši `node_modules`**

---

## 4. Šta starter već ima, a šta ti moraš napraviti

### Već postoji — NE DIRATI

| Šta | Gdje |
|-----|------|
| `ProductSupplyEntity` | `Market.Domain/Entities/Catalog/ProductSupplyEntity.cs` |
| Enum `SupplyStateType` | `SupplyStateType.cs` |
| `ProductSupplyRules.GetState()` i `GetSupplyValue()` | `Market.Application/Modules/Catalog/ProductSupplies/ProductSupplyRules.cs` |
| EF konfiguracija + tabela + migracija `Init` | `ProductSupplyConfiguration.cs`, `20261019003935_Init` |
| `DbSet ProductSupplies` | `DatabaseContext` i `IAppDbContext` |
| Seed 13 nabavki + 8 ispitnih proizvoda | `DynamicDataSeeder.cs` |
| `GET /ExamProducts/lookup` | backend + `ExamProductsApiService` |
| Sidebar, rute, AdminModule deklaracije | već registrovano |
| Kostur liste, add i edit HTML/TS | `catalogs/product-supplies/` |
| Paging, toast, dialog, error interceptor | `core/` i `shared/` |
| Enum + labele na frontendu | `product-supplies-api.models.ts` |

### Ti moraš napraviti

**Backend (nema ničega od CQRS/kontrolera):**

- `Queries/List` — query, DTO, handler
- `Queries/GetById` — query, DTO, handler
- `Commands/Create` — command, handler, validator
- `Commands/Update` — command, handler, validator
- `Commands/Delete` — command, handler
- `ProductSuppliesController`

**Frontend:**

- dopuniti modele u `product-supplies-api.models.ts`
- **kreirati** `product-supplies-api.service.ts` (ne postoji)
- povezati listu, filtere, paginator, delete modal
- validatori + submit na add i edit
- toast, redirect, disabled Sačuvaj / Obriši

### Šta je namjerno pokvareno (profesor to očekuje)

1. Lista ima **DEMO redove**, ne API.
2. Filteri nisu povezani (`mat-select` i `mat-checkbox` bez bindinga).
3. Paginator nema `length` / `pageIndex` / `(page)`.
4. `load()`, `filtersChanged()`, `pageChanged()`, `add()`, `edit()`, `delete()` su prazni.
5. Add/edit forme nemaju validatore, lookup ni HTTP poziv.
6. Nema API servisa za nabavke.
7. Dugme Obriši je aktivno za sve redove — smije samo za **neprimljene**.

---

## 5. Pregled arhitekture

```
RS1-ispit-2026-10-19-starter-projekat/
├── rs1_backend-2025-26/     ← Visual Studio
└── rs1-frontend-2025-26/    ← VS Code
```

| Projekt | Uloga | Gdje pišeš za ovaj zadatak |
|---------|-------|----------------------------|
| **Market.Domain** | Entiteti, enumi | **Ne diraš** — već gotovo |
| **Market.Application** | CQRS | `Modules/Catalog/ProductSupplies/` |
| **Market.Infrastructure** | Baza, EF | **Ne diraš** |
| **Market.API** | REST | `Controllers/ProductSuppliesController.cs` |
| **Market.Shared** | Opcije, ErrorDto | **Ne diraš** |

**Nema Repository patterna.** Handler koristi `IAppDbContext`.

MediatR i FluentValidation se **sami registruju** iz assembly-ja. Novi handler/validator se ne registruje ručno.

---

## 6. Mapa pojmova

| Pojam sa starijih predmeta | Gdje je ovdje |
|----------------------------|---------------|
| Model | `ProductSupplyEntity` — već postoji |
| DbContext | `DatabaseContext` — već ima `DbSet` |
| Repository | **Ne postoji** — `IAppDbContext` u handleru |
| Status kolona | **Ne postoji** — `ProductSupplyRules.GetState()` |
| Vrijednost nabavke | **Ne postoji kao kolona** — `GetSupplyValue()` |
| Forma | `.component.html` + Reactive Forms |
| Tabela | `mat-table` |
| ComboBox | `mat-select` |
| Validacija BE | `*Validator.cs` + poslovna pravila u handleru |
| Validacija FE | `Validators` na `FormGroup` |
| Toast | `ToasterService` |
| Modal | `DialogHelperService` |
| Soft delete | `Remove()` → interceptor stavi `IsDeleted = true` |
| Greška 400/404/409 | `ValidationException` / `MarketNotFoundException` / `MarketConflictException` |

---

## 7. Kako čitati ovaj zadatak

### Tri pitanja

1. **Koji entitet?** → `ProductSupplyEntity` (već postoji)
2. **Koje operacije?** → List + GetById + Create + Update + Delete
3. **Koja poslovna pravila?** → jedinstvena oznaka, najviše tri otvorene nabavke po proizvodu, nabavna cijena strogo manja od prodajne, datum danas/budućnost samo pri create, brisanje samo neprimljenih

### Ključne riječi iz PDF-a

| Fraza | Šta znači za tebe |
|-------|-------------------|
| „status je izveden“ | Ne čuvaš `State` u bazi. Pozivaš `GetState()` u **list** handleru. |
| „vrijednost ne snimati“ | `GetSupplyValue()` u list DTO, ne nova kolona |
| „Trim i case-insensitive“ | `Trim()` pa `ToLower()` pri usporedbi oznake |
| „počinje sa NAB- (case-sensitive)“ | `StartsWith("NAB-")` — `nab-` pada na 400 |
| „izuzimanje trenutnog Id-a“ | `x.Id != request.Id` pri update |
| „ignorisanje obrisanih“ | Globalni filter već skriva `IsDeleted`; ne radi `IgnoreQueryFilters` |
| „AND filteri“ | `productId` i `onlyLate` zajedno, na backendu, prije `Count` |
| „otvorena = nije primljena“ | I **Na čekanju** i **Kasni** se broje. Primljene se ne broje. |
| „najviše tri“ | `Count` otvorenih, ne zbir količina i ne zaliha |
| „strogo manja od prodajne“ | `UnitCost >= Product.Price` → 409. Jednako **ne** prolazi |
| „ako je isReceived = true, provjera se ne primjenjuje“ | Pri izmjeni, ako request kaže primljena, ne brojiš otvorene |
| „HTTP 409“ | `throw new MarketConflictException("...")` |
| „HTTP 404“ | nepostojeći Id nabavke |
| „HTTP 400“ | FluentValidation, plus nepostojeći/obrisan proizvod |
| „soft delete“ | `Remove(entity)` — ne `IsDeleted = true` ručno |
| „CreatedAtUtc se ne mijenja“ | U update handleru ne diraj to polje |
| „IsReceived = false pri create“ | Checkbox se ne šalje; handler postavlja `false` |
| „Sačuvaj disabled“ | `[disabled]="form.invalid \|\| isSaving"` |
| „backend poruku onako kako je vraća“ | `getErrorMessage(err)` — ne generički tekst |
| „Obriši disabled za primljene“ | `[disabled]="row.isReceived"` |

---

## 8. Bodovna tabela

Iz PDF-a. Ako uradiš samo BE ili samo FE, boduje se urađena strana.

| Br. | Funkcionalnost | BE | FE | Ukupno |
|-----|----------------|----|----|--------|
| 1 | Lista | 6 | 3 | 9 |
| 2 | Paginacija | 4 | 2 | 6 |
| 3 | Dva filtera | 6 | 3 | 9 |
| 4 | FE validacija | — | 9 | 9 |
| 5 | BE osnovna validacija | 9 | — | 9 |
| 6 | Jedinstvena oznaka | 7 | — | 7 |
| 7 | Otvorene nabavke i nabavna cijena | 9 | — | 9 |
| 8 | Create | 9 | — | 9 |
| 9 | Get/update | 9 | — | 9 |
| 10 | Datum isporuke | 6 | — | 6 |
| 11 | Modal i delete | 6 | 5 | 11 |
| 12 | Tok nakon akcija | — | 3 | 3 |
| 13 | Toaster | — | 4 | 4 |
| | **Ukupno** | **71** | **29** | **100** |

**Ne boduje se** pisanje `ProductSupplyRules` niti enuma — dati su. Moraš ih **pozvati iz list handlera**.

---

## 9. Backend — korak po korak

**Uzorak za CRUD:** `Market.Application/Modules/Catalog/ProductCategories/` i `Market.API/Controllers/ProductCategoriesController.cs`.

**Uzorak za policy:** `ExamProductsController` i `ProductBundlesController` koriste `[Authorize(Policy = "Staff")]` — isto stavi na nabavke.

**Ne kopiraj** `ICatalogCacheVersionService` iz kategorija. To nije dio ovog zadatka.

Folder koji praviš:

```
Market.Application/Modules/Catalog/ProductSupplies/
├── ProductSupplyRules.cs          ← VEĆ POSTOJI
├── Queries/
│   ├── List/
│   │   ├── ListProductSuppliesQuery.cs
│   │   ├── ListProductSuppliesQueryDto.cs
│   │   └── ListProductSuppliesQueryHandler.cs
│   └── GetById/
│       ├── GetProductSupplyByIdQuery.cs
│       ├── GetProductSupplyByIdQueryDto.cs
│       └── GetProductSupplyByIdQueryHandler.cs
└── Commands/
    ├── Create/
    │   ├── CreateProductSupplyCommand.cs
    │   ├── CreateProductSupplyCommandHandler.cs
    │   └── CreateProductSupplyCommandValidator.cs
    ├── Update/
    │   ├── UpdateProductSupplyCommand.cs
    │   ├── UpdateProductSupplyCommandHandler.cs
    │   └── UpdateProductSupplyCommandValidator.cs
    └── Delete/
        ├── DeleteProductSupplyCommand.cs
        └── DeleteProductSupplyCommandHandler.cs
```

Plus:

```
Market.API/Controllers/ProductSuppliesController.cs
```

---

### Korak 1 — Pročitaj dato, ništa ne piši

Otvori redom:

1. `ProductSupplyEntity.cs` — polja i `Constraints` (`CodeMaxLength = 20`, `QuantityMin = 1`, `QuantityMax = 1000`)
2. `SupplyStateType.cs` — `NaCekanju = 1`, `Kasni = 2`, `Primljena = 3`
3. `ProductSupplyRules.cs` — potpisi `GetState(isReceived, expectedAtUtc, utcToday)` i `GetSupplyValue(unitCost, quantity)`
4. `DynamicDataSeeder.SeedProductSuppliesAsync` — komentari iznad seeda su testni slučajevi
5. Frontend kostur `product-supplies.component.html` — imena kolona koja DTO mora vratiti

### Provjera

Znaš da entitet **ne** ima `State` ni `SupplyValue`.

---

### Korak 2 — List DTO

**Gdje:** `Market.Application/Modules/Catalog/ProductSupplies/Queries/List/`

**Fajl:** `ListProductSuppliesQueryDto.cs`

PDF traži u listi: oznaku, naziv proizvoda, nabavnu cijenu, količinu, vrijednost, datum, tekstualni status. Frontend HTML već očekuje tačno ova imena (camelCase JSON): `code`, `productName`, `unitCost`, `quantity`, `supplyValue`, `expectedAtUtc`, `state`, plus `isReceived` za dugme Obriši.

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.List;

public sealed class ListProductSuppliesQueryDto
{
    public required int Id { get; init; }
    public required string Code { get; init; }
    public required int ProductId { get; init; }
    public required string ProductName { get; init; }
    public required decimal UnitCost { get; init; }
    public required int Quantity { get; init; }
    public required decimal SupplyValue { get; init; }
    public required DateTime ExpectedAtUtc { get; init; }
    public required bool IsReceived { get; init; }
    public required SupplyStateType State { get; init; }
}
```

**Zašto `State` i `SupplyValue` na backendu?** PDF: *„Status i vrijednost vratiti iz list DTO-a; frontend ih ne računa ponovo.“*

### Provjera

Build prolazi. Još nema handler — to je OK.

---

### Korak 3 — List query (filteri + paging)

**Fajl:** `ListProductSuppliesQuery.cs`

Nasljeđuje `BasePagedQuery<>` — to već nosi `Paging.Page` i `Paging.PageSize`.

Imena query parametara su **propisana**: `productId`, `onlyLate`.

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.List;

public sealed class ListProductSuppliesQuery
    : BasePagedQuery<ListProductSuppliesQueryDto>
{
    public int? ProductId { get; init; }
    public bool? OnlyLate { get; init; }
}
```

**Zašto `int?` i `bool?`:** prazan dropdown = svi proizvodi (`null`). Checkbox isključen = sva tri statusa (`null` ili `false`). Filtriraš **samo** kad je `OnlyLate == true`.

### Provjera

U Swaggeru kasnije moraš vidjeti `productId`, `onlyLate`, `paging.page`, `paging.pageSize`.

---

### Korak 4 — List handler

**Fajl:** `ListProductSuppliesQueryHandler.cs`

**Važno:** `ProductSupplyRules.GetState()` i `GetSupplyValue()` EF **ne može** pouzdano prevesti u SQL unutar `.Select()`. Zato:

1. filtriraj i paginiraj u SQL
2. zatim u memoriji pozovi `GetState` i `GetSupplyValue`

Jedna referentna vrijednost današnjeg datuma **po zahtjevu** (PDF):

```csharp
var todayUtc = DateTime.UtcNow.Date;
```

Filter „samo kasne“ mora biti **isti uslov** kao grana `Kasni` u pravilima: nije primljena **i** datum je prije današnjeg. Današnji datum (`NAB-0005`) ostaje van filtera.

`ProductSupplyRules` je u nadređenom namespaceu. U C# se nadređeni namespace **ne** vidi sam — na vrh handlera stavi:

```csharp
using Market.Application.Modules.Catalog.ProductSupplies;
```

```csharp
using Market.Application.Modules.Catalog.ProductSupplies;

namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.List;

public sealed class ListProductSuppliesQueryHandler(IAppDbContext ctx)
    : IRequestHandler<ListProductSuppliesQuery, PageResult<ListProductSuppliesQueryDto>>
{
    public async Task<PageResult<ListProductSuppliesQueryDto>> Handle(
        ListProductSuppliesQuery request,
        CancellationToken ct)
    {
        var todayUtc = DateTime.UtcNow.Date;

        var q = ctx.ProductSupplies.AsNoTracking();

        if (request.ProductId is > 0)
            q = q.Where(x => x.ProductId == request.ProductId);

        if (request.OnlyLate == true)
        {
            q = q.Where(x => !x.IsReceived && x.ExpectedAtUtc.Date < todayUtc);
        }

        q = q
            .OrderByDescending(x => x.CreatedAtUtc)
            .ThenByDescending(x => x.Id);

        var total = await q.CountAsync(ct);

        var raw = await q
            .Skip(request.Paging.SkipCount)
            .Take(request.Paging.PageSize)
            .Select(x => new
            {
                x.Id,
                x.Code,
                x.ProductId,
                ProductName = x.Product!.Name,
                x.UnitCost,
                x.Quantity,
                x.ExpectedAtUtc,
                x.IsReceived
            })
            .ToListAsync(ct);

        var items = raw.Select(x => new ListProductSuppliesQueryDto
        {
            Id = x.Id,
            Code = x.Code,
            ProductId = x.ProductId,
            ProductName = x.ProductName,
            UnitCost = x.UnitCost,
            Quantity = x.Quantity,
            SupplyValue = ProductSupplyRules.GetSupplyValue(x.UnitCost, x.Quantity),
            ExpectedAtUtc = DateTime.SpecifyKind(x.ExpectedAtUtc, DateTimeKind.Utc),
            IsReceived = x.IsReceived,
            State = ProductSupplyRules.GetState(x.IsReceived, x.ExpectedAtUtc, todayUtc)
        }).ToList();

        return new PageResult<ListProductSuppliesQueryDto>
        {
            Items = items,
            PageSize = request.Paging.PageSize,
            CurrentPage = request.Paging.Page,
            IncludedTotal = true,
            TotalItems = total,
            TotalPages = (int)Math.Ceiling(total / (double)request.Paging.PageSize)
        };
    }
}
```

**Zašto filter prije `Count`:** PDF: *„Oba filtera rade na backendu prije brojanja i paginacije.“* Ako filtriraš tek na frontendu, total će biti 13 umjesto 4.

**Zašto `ExpectedAtUtc.Date < todayUtc`:** jednak današnjem datumu **nije** Kasni. Primljena s prošlim datumom (`NAB-0008`) **nije** Kasni, jer je prvo pravilo `IsReceived`.

`SpecifyKind(..., Utc)` drži date pipe sa `'UTC'` na istom kalendarskom danu.

**Ne filtriraj obrisane ručno.** Globalni query filter već radi `IsDeleted == false`.

### Provjera

Još nemaš kontroler. Kad kontroler bude gotov:

- bez filtera, `pageSize=5` → 5 redova, `totalItems=13`, prvi red `NAB-0013`
- `onlyLate=true` → `totalItems=4` (`NAB-0002`, `NAB-0006`, `NAB-0012`, `NAB-0013`)
- `NAB-0005` ostaje van „samo kasne“

---

### Korak 5 — GetById

**Folder:** `Queries/GetById/`

PDF: forma se puni podacima dohvaćenim po Id-u. Nepostojeći Id → **404**.

GET polja su propisana. **Ne** dodaj `state` ni `supplyValue` na ovaj DTO — to je posao liste. Bodovanje kaže da `ProductSupplyRules` zoveš iz **list** handlera.

`GetProductSupplyByIdQuery.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.GetById;

public sealed class GetProductSupplyByIdQuery : IRequest<GetProductSupplyByIdQueryDto>
{
    public int Id { get; init; }
}
```

`GetProductSupplyByIdQueryDto.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.GetById;

public sealed class GetProductSupplyByIdQueryDto
{
    public required int Id { get; init; }
    public required string Code { get; init; }
    public required int ProductId { get; init; }
    public required int Quantity { get; init; }
    public required decimal UnitCost { get; init; }
    public required DateTime ExpectedAtUtc { get; init; }
    public required bool IsReceived { get; init; }
}
```

`GetProductSupplyByIdQueryHandler.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Queries.GetById;

public sealed class GetProductSupplyByIdQueryHandler(IAppDbContext ctx)
    : IRequestHandler<GetProductSupplyByIdQuery, GetProductSupplyByIdQueryDto>
{
    public async Task<GetProductSupplyByIdQueryDto> Handle(
        GetProductSupplyByIdQuery request,
        CancellationToken ct)
    {
        var row = await ctx.ProductSupplies
            .AsNoTracking()
            .Where(x => x.Id == request.Id)
            .Select(x => new
            {
                x.Id,
                x.Code,
                x.ProductId,
                x.Quantity,
                x.UnitCost,
                x.ExpectedAtUtc,
                x.IsReceived
            })
            .FirstOrDefaultAsync(ct);

        if (row is null)
            throw new MarketNotFoundException($"Nabavka (ID={request.Id}) nije pronađena.");

        return new GetProductSupplyByIdQueryDto
        {
            Id = row.Id,
            Code = row.Code,
            ProductId = row.ProductId,
            Quantity = row.Quantity,
            UnitCost = row.UnitCost,
            ExpectedAtUtc = DateTime.SpecifyKind(row.ExpectedAtUtc, DateTimeKind.Utc),
            IsReceived = row.IsReceived
        };
    }
}
```

`MarketNotFoundException` je u `GlobalUsings`. DTO je klasa, ne record — zato nema `with`, nego novi objekat.

### Provjera

GET postojeći Id → 200 i polja forme. GET `99999` → 404.

---

### Korak 6 — Create command + validator

**Folder:** `Commands/Create/`

Body iz PDF-a: `{ code, productId, quantity, unitCost, expectedAtUtc }` — **nema** `isReceived`.

`CreateProductSupplyCommand.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Create;

public sealed class CreateProductSupplyCommand : IRequest<int>
{
    public required string Code { get; init; }
    public required int ProductId { get; init; }
    public required int Quantity { get; init; }
    public required decimal UnitCost { get; init; }
    public required DateTime ExpectedAtUtc { get; init; }
}
```

`CreateProductSupplyCommandValidator.cs`

Osnovna validacija = **400**. FluentValidation pipeline već baca `ValidationException`.

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Create;

public sealed class CreateProductSupplyCommandValidator
    : AbstractValidator<CreateProductSupplyCommand>
{
    public CreateProductSupplyCommandValidator()
    {
        RuleFor(x => x.Code)
            .Cascade(CascadeMode.Stop)
            .NotEmpty().WithMessage("Oznaka je obavezna.")
            .Must(code => code.Trim().Length is >= 5 and <= 20)
                .WithMessage("Oznaka mora imati 5 do 20 znakova.")
            .Must(code => code.Trim().StartsWith("NAB-", StringComparison.Ordinal))
                .WithMessage("Oznaka mora počinjati sa NAB-.");

        RuleFor(x => x.ProductId)
            .GreaterThan(0)
            .WithMessage("Proizvod je obavezan.");

        RuleFor(x => x.Quantity)
            .InclusiveBetween(
                ProductSupplyEntity.Constraints.QuantityMin,
                ProductSupplyEntity.Constraints.QuantityMax)
            .WithMessage("Količina mora biti cijeli broj od 1 do 1000.");

        RuleFor(x => x.UnitCost)
            .GreaterThan(0)
            .WithMessage("Nabavna cijena mora biti veća od 0.");

        RuleFor(x => x.ExpectedAtUtc)
            .Cascade(CascadeMode.Stop)
            .Must(date => date != default)
                .WithMessage("Očekivani datum isporuke je obavezan.")
            .Must(date => date.Date >= DateTime.UtcNow.Date)
                .WithMessage("Očekivani datum mora biti današnji ili budući UTC datum.");
    }
}
```

**Zašto `StartsWith(..., StringComparison.Ordinal)`:** PDF kaže **case-sensitive**. `NAB-` prolazi, `nab-` ne prolazi.

**Zašto datum samo ovdje:** PDF: *„Pri kreiranju mora biti današnji ili budući UTC datum. Pri izmjeni se datum ne provjerava dodatno.“*

`ProductSupplyEntity` je u Catalog namespaceu, a on je u `GlobalUsings`.

### Provjera

Pogrešan prefix, količina 0, cijena 0, jučerašnji datum → 400. Još nema handler.

---

### Korak 7 — Create handler (snimanje + 409 pravila)

**Fajl:** `CreateProductSupplyCommandHandler.cs`

Redoslijed:

1. Trim koda.
2. Proizvod mora postojati i nije obrisan. Ako ne postoji → **400**, ne 404. Treba ti `Price`, pa `Select` + `FirstOrDefaultAsync`.
3. Jedinstvena oznaka, `ToLower`, među neobrisanim → **409**.
4. Najviše **tri otvorene** nabavke tog proizvoda. Otvorena = `!IsReceived` (i ona koja kasni). Ako ih već ima tri → **409**.
5. `UnitCost` mora biti **strogo manji** od `Product.Price` → inače **409**.
6. Snimi. `IsReceived = false`. `CreatedAtUtc` ne postavljaj — `ApplyAuditAndSoftDelete` upisuje serversko UTC sada.

```csharp
using FluentValidation.Results;

namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Create;

public sealed class CreateProductSupplyCommandHandler(IAppDbContext ctx)
    : IRequestHandler<CreateProductSupplyCommand, int>
{
    public async Task<int> Handle(CreateProductSupplyCommand request, CancellationToken ct)
    {
        var code = request.Code.Trim();

        var product = await ctx.Products
            .Where(p => p.Id == request.ProductId)
            .Select(p => new { p.Price })
            .FirstOrDefaultAsync(ct);

        if (product is null)
        {
            throw new ValidationException(new[]
            {
                new ValidationFailure(nameof(request.ProductId), "Proizvod ne postoji ili je obrisan.")
            });
        }

        var codeTaken = await ctx.ProductSupplies.AnyAsync(
            x => x.Code.ToLower() == code.ToLower(),
            ct);

        if (codeTaken)
            throw new MarketConflictException("Oznaka nabavke već postoji.");

        var openCount = await ctx.ProductSupplies.CountAsync(
            x => x.ProductId == request.ProductId && !x.IsReceived,
            ct);

        if (openCount >= 3)
        {
            throw new MarketConflictException(
                "Proizvod već ima tri otvorene nabavke.");
        }

        if (request.UnitCost >= product.Price)
        {
            throw new MarketConflictException(
                "Nabavna cijena mora biti manja od prodajne cijene proizvoda.");
        }

        var entity = new ProductSupplyEntity
        {
            Code = code,
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            UnitCost = request.UnitCost,
            ExpectedAtUtc = request.ExpectedAtUtc,
            IsReceived = false
        };

        ctx.ProductSupplies.Add(entity);
        await ctx.SaveChangesAsync(ct);

        return entity.Id;
    }
}
```

`using FluentValidation.Results` ostaje: `ValidationFailure` nije u globalnom `using FluentValidation`. String `new ValidationException("...")` ne koristi. `MarketExceptionHandler` za 400 čita samo `Errors`, a taj konstruktor ostavi listu praznu, pa toast pokaže `Validation failed:`.

**Zašto `Count` a ne `Sum` količine:** PDF broji nabavke, ne komade. Zaliha se uopšte ne gleda.

**Zašto `!IsReceived` bez datuma:** kasne nabavke su i dalje otvorene. USB kabl ima dvije kasne — ko ih ne broji, pusti previše novih.

**Zašto `>=` na cijeni:** jednako prodajnoj se odbija. Adapter 8,00 + nabavna 8,00 → 409; 7,99 prolazi.

**Ne diraš** `product.StockQuantity` ni `product.Price`.

### Provjera (kad bude kontroler)

- Tastatura: nova nabavka → **409** (već 3 otvorene)
- Mis: prva nova prolazi, druga nova → **409**
- Adapter, `unitCost: 8` → **409**; `unitCost: 7.99` → prolazi
- isti `code` kao `NAB-0001` (bilo koje veličine slova) → **409**
- `productId: 99999` → **400**
- jučerašnji datum → **400**
- `nab-0099` → **400**

---

### Korak 8 — Update command + validator

**Folder:** `Commands/Update/`

Body: `{ code, productId, quantity, unitCost, expectedAtUtc, isReceived }`. Id dolazi iz URL-a.

Kao kod kategorija: `[JsonIgnore] public int Id` da klijent ne može podmetnuti tuđi Id u bodyju.

`UpdateProductSupplyCommand.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Update;

public sealed class UpdateProductSupplyCommand : IRequest<Unit>
{
    [JsonIgnore]
    public int Id { get; set; }

    public required string Code { get; init; }
    public required int ProductId { get; init; }
    public required int Quantity { get; init; }
    public required decimal UnitCost { get; init; }
    public required DateTime ExpectedAtUtc { get; init; }
    public required bool IsReceived { get; init; }
}
```

Validator — **ista pravila kao create, osim datuma** (datum je obavezan, ali se ne poredi sa danas):

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Update;

public sealed class UpdateProductSupplyCommandValidator
    : AbstractValidator<UpdateProductSupplyCommand>
{
    public UpdateProductSupplyCommandValidator()
    {
        RuleFor(x => x.Id).GreaterThan(0);

        RuleFor(x => x.Code)
            .Cascade(CascadeMode.Stop)
            .NotEmpty().WithMessage("Oznaka je obavezna.")
            .Must(code => code.Trim().Length is >= 5 and <= 20)
                .WithMessage("Oznaka mora imati 5 do 20 znakova.")
            .Must(code => code.Trim().StartsWith("NAB-", StringComparison.Ordinal))
                .WithMessage("Oznaka mora počinjati sa NAB-.");

        RuleFor(x => x.ProductId)
            .GreaterThan(0)
            .WithMessage("Proizvod je obavezan.");

        RuleFor(x => x.Quantity)
            .InclusiveBetween(
                ProductSupplyEntity.Constraints.QuantityMin,
                ProductSupplyEntity.Constraints.QuantityMax)
            .WithMessage("Količina mora biti cijeli broj od 1 do 1000.");

        RuleFor(x => x.UnitCost)
            .GreaterThan(0)
            .WithMessage("Nabavna cijena mora biti veća od 0.");

        RuleFor(x => x.ExpectedAtUtc)
            .Must(date => date != default)
            .WithMessage("Očekivani datum isporuke je obavezan.");
    }
}
```

Nema `Must(d => d.Date >= UtcNow.Date)` — PDF to zabranjuje pri izmjeni. Možeš snimiti i prošli datum.

---

### Korak 9 — Update handler

Razlike u odnosu na create:

- 404 ako zapis ne postoji
- jedinstvenost **izuzima trenutni Id**
- broj otvorenih **izuzima trenutni Id**
- ako je u zahtjevu `IsReceived = true`, **provjera otvorenih se ne radi** (čak i ako nabavka prije nije bila primljena)
- pravilo cijene i dalje važi
- **ne diraj** `CreatedAtUtc`

```csharp
using FluentValidation.Results;

namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Update;

public sealed class UpdateProductSupplyCommandHandler(IAppDbContext ctx)
    : IRequestHandler<UpdateProductSupplyCommand, Unit>
{
    public async Task<Unit> Handle(UpdateProductSupplyCommand request, CancellationToken ct)
    {
        var code = request.Code.Trim();

        var entity = await ctx.ProductSupplies
            .FirstOrDefaultAsync(x => x.Id == request.Id, ct);

        if (entity is null)
            throw new MarketNotFoundException($"Nabavka (ID={request.Id}) nije pronađena.");

        var product = await ctx.Products
            .AsNoTracking()
            .Where(p => p.Id == request.ProductId)
            .Select(p => new { p.Price })
            .FirstOrDefaultAsync(ct);

        if (product is null)
        {
            throw new ValidationException(new[]
            {
                new ValidationFailure(nameof(request.ProductId), "Proizvod ne postoji ili je obrisan.")
            });
        }

        var codeTaken = await ctx.ProductSupplies.AnyAsync(
            x => x.Id != request.Id && x.Code.ToLower() == code.ToLower(),
            ct);

        if (codeTaken)
            throw new MarketConflictException("Oznaka nabavke već postoji.");

        if (!request.IsReceived)
        {
            var openCount = await ctx.ProductSupplies.CountAsync(
                x => x.Id != request.Id
                    && x.ProductId == request.ProductId
                    && !x.IsReceived,
                ct);

            if (openCount >= 3)
            {
                throw new MarketConflictException(
                    "Proizvod već ima tri otvorene nabavke.");
            }
        }

        if (request.UnitCost >= product.Price)
        {
            throw new MarketConflictException(
                "Nabavna cijena mora biti manja od prodajne cijene proizvoda.");
        }

        entity.Code = code;
        entity.ProductId = request.ProductId;
        entity.Quantity = request.Quantity;
        entity.UnitCost = request.UnitCost;
        entity.ExpectedAtUtc = request.ExpectedAtUtc;
        entity.IsReceived = request.IsReceived;
        // CreatedAtUtc NE DIRATI

        await ctx.SaveChangesAsync(ct);
        return Unit.Value;
    }
}
```

**Tipične greške koje seed namjerno hvata:**

- Tastatura ima 3 otvorene. Izmjena postojeće prolazi jer se njen Id izuzima. Nova i dalje pada.
- USB memorija: 1 otvorena + 2 primljene. Ko broji primljene, odbija ispravnu novu.
- USB kabl: 2 otvorene, obje kasne. Ko ne broji kasne, pusti previše.
- Ako u PUT staviš `isReceived: true`, limit od tri se ne primjenjuje.

### Provjera

- PUT nepostojeći Id → 404
- PUT `NAB-0001` na tuđi kod `NAB-0002` → 409
- PUT istu svoju oznaku → prolazi (izuzet Id)
- izmjena nabavke Tastature bez mijenjanja proizvoda → prolazi
- `unitCost` jednak `Price` → 409
- `CreatedAtUtc` u bazi ostaje isti
- jučerašnji datum na update → prolazi (nema te provjere)

---

### Korak 10 — Delete

**Folder:** `Commands/Delete/`

PDF:

- smije se brisati **samo nabavka koja nije primljena**
- backend ponavlja provjeru
- zabranjeni zahtjev → **409**, bez izmjene
- brisanje je **meko** (`Remove` → `IsDeleted = 1`)

`DeleteProductSupplyCommand.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Delete;

public sealed class DeleteProductSupplyCommand : IRequest<Unit>
{
    public required int Id { get; init; }
}
```

`DeleteProductSupplyCommandHandler.cs`

```csharp
namespace Market.Application.Modules.Catalog.ProductSupplies.Commands.Delete;

public sealed class DeleteProductSupplyCommandHandler(IAppDbContext ctx)
    : IRequestHandler<DeleteProductSupplyCommand, Unit>
{
    public async Task<Unit> Handle(DeleteProductSupplyCommand request, CancellationToken ct)
    {
        var entity = await ctx.ProductSupplies
            .FirstOrDefaultAsync(x => x.Id == request.Id, ct);

        if (entity is null)
            throw new MarketNotFoundException($"Nabavka (ID={request.Id}) nije pronađena.");

        if (entity.IsReceived)
        {
            throw new MarketConflictException(
                "Primljena nabavka se ne može obrisati.");
        }

        ctx.ProductSupplies.Remove(entity);
        await ctx.SaveChangesAsync(ct);

        return Unit.Value;
    }
}
```

**Ne kopiraj** `if (!appCurrentUser.IsAdmin)` iz delete handlera kategorija. To nije u PDF-u.

**Ne radi** `entity.IsDeleted = true` ručno. `Remove` + interceptor u `DatabaseConfiguration.ApplyAuditAndSoftDelete`.

Primljena s prošlim datumom (`NAB-0008`) i dalje je primljena — DELETE mora biti 409. Kasna (`NAB-0002`) **smije** da se obriše.

### Provjera

- DELETE neprimljene → 204, nestane s liste
- DELETE primljene → 409, zapis ostaje
- DELETE isti Id ponovo → 404 (globalni filter je više ne vidi)

---

### Korak 11 — Kontroler

**Gdje:** `Market.API/Controllers/`

**Fajl:** `ProductSuppliesController.cs`

Ime kontrolera **mora** biti `ProductSuppliesController` da ruta bude `/ProductSupplies`.

```csharp
using Market.Application.Modules.Catalog.ProductSupplies.Commands.Create;
using Market.Application.Modules.Catalog.ProductSupplies.Commands.Delete;
using Market.Application.Modules.Catalog.ProductSupplies.Commands.Update;
using Market.Application.Modules.Catalog.ProductSupplies.Queries.GetById;
using Market.Application.Modules.Catalog.ProductSupplies.Queries.List;

namespace Market.API.Controllers;

[ApiController]
[Route("[controller]")]
[Authorize(Policy = "Staff")]
public sealed class ProductSuppliesController(ISender sender) : ControllerBase
{
    [HttpGet]
    public async Task<PageResult<ListProductSuppliesQueryDto>> List(
        [FromQuery] ListProductSuppliesQuery query,
        CancellationToken ct)
    {
        return await sender.Send(query, ct);
    }

    [HttpGet("{id:int}")]
    public async Task<GetProductSupplyByIdQueryDto> GetById(int id, CancellationToken ct)
    {
        return await sender.Send(new GetProductSupplyByIdQuery { Id = id }, ct);
    }

    [HttpPost]
    public async Task<ActionResult<int>> Create(
        CreateProductSupplyCommand command,
        CancellationToken ct)
    {
        var id = await sender.Send(command, ct);
        return CreatedAtAction(nameof(GetById), new { id }, new { id });
    }

    [HttpPut("{id:int}")]
    public async Task Update(
        int id,
        UpdateProductSupplyCommand command,
        CancellationToken ct)
    {
        command.Id = id;
        await sender.Send(command, ct);
    }

    [HttpDelete("{id:int}")]
    public async Task Delete(int id, CancellationToken ct)
    {
        await sender.Send(new DeleteProductSupplyCommand { Id = id }, ct);
    }
}
```

`[ApiController]`, `[Authorize]`, `ISender` i `PageResult` projekat već vidi (implicit usings / global usings API projekta, isti obrazac kao `ProductBundlesController`). Ako build traži `using`, dodaj onaj koji compiler navede — ne izmišljaj novi sloj.

U Swaggeru se prvo **uloguj** (`POST /Auth/login`, `admin@market.local` / `Admin123!`) i klikni Authorize, inače Staff policy vrati 401.

### Provjera — Swagger prije frontenda

1. GET bez filtera, `paging.pageSize=5` → 5 stavki, `totalItems=13`
2. GET `onlyLate=true` → 4
3. GET po Id jedne nabavke → polja forme
4. POST za Adapter sa `unitCost: 7.99` i današnjim datumom → 201
5. POST za Tastaturu → 409
6. DELETE primljene → 409

**Ne nastavljaj FE dok ovo ne radi.**

---

## 10. Frontend — korak po korak

Rute već postoje u `admin-routing-module.ts`:

- `/admin/product-supplies`
- `/admin/product-supplies/add`
- `/admin/product-supplies/edit/:id`

Komponente su u `AdminModule`. **Ne pravi nove.**

---

### Korak 12 — API modeli

**Fajl (postoji, dopuni):**
`rs1-frontend-2025-26/src/app/api-services/product-supplies/product-supplies-api.models.ts`

Enum i labele **ostavi**. Dodaj request/response/command tipove. Imena moraju pratiti backend **camelCase**.

```ts
import { BasePagedQuery } from '../../core/models/paging/base-paged-query';
import { PageResult } from '../../core/models/paging/page-result';

export enum SupplyStateType {
  NaCekanju = 1,
  Kasni = 2,
  Primljena = 3,
}

export const SUPPLY_STATE_LABELS: Record<SupplyStateType, string> = {
  [SupplyStateType.NaCekanju]: 'Na čekanju',
  [SupplyStateType.Kasni]: 'Kasni',
  [SupplyStateType.Primljena]: 'Primljena',
};

export class ListProductSuppliesRequest extends BasePagedQuery {
  productId?: number | null;
  onlyLate?: boolean | null;
}

export interface ListProductSuppliesQueryDto {
  id: number;
  code: string;
  productId: number;
  productName: string;
  unitCost: number;
  quantity: number;
  supplyValue: number;
  expectedAtUtc: string;
  isReceived: boolean;
  state: SupplyStateType;
}

export type ListProductSuppliesResponse = PageResult<ListProductSuppliesQueryDto>;

export interface GetProductSupplyByIdQueryDto {
  id: number;
  code: string;
  productId: number;
  quantity: number;
  unitCost: number;
  expectedAtUtc: string;
  isReceived: boolean;
}

export interface CreateProductSupplyCommand {
  code: string;
  productId: number;
  quantity: number;
  unitCost: number;
  expectedAtUtc: string;
}

export interface UpdateProductSupplyCommand {
  code: string;
  productId: number;
  quantity: number;
  unitCost: number;
  expectedAtUtc: string;
  isReceived: boolean;
}
```

### Provjera

Nema `subscribe` ovdje. Samo tipovi. `ListProductSuppliesRequest` nasljeđuje `paging`.

---

### Korak 13 — API servis (novi fajl)

**Gdje:** isti folder
**Fajl:** `product-supplies-api.service.ts`
**Klasa:** `ProductSuppliesApiService`

Starter ovaj fajl **nema**. Moraš ga kreirati. Uzorak je `product-bundles-api.service.ts` (`buildHttpParams` + `environment.apiUrl`).

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { buildHttpParams } from '../../core/models/build-http-params';
import {
  CreateProductSupplyCommand,
  GetProductSupplyByIdQueryDto,
  ListProductSuppliesRequest,
  ListProductSuppliesResponse,
  UpdateProductSupplyCommand,
} from './product-supplies-api.models';

@Injectable({ providedIn: 'root' })
export class ProductSuppliesApiService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = `${environment.apiUrl}/ProductSupplies`;

  list(request: ListProductSuppliesRequest): Observable<ListProductSuppliesResponse> {
    return this.http.get<ListProductSuppliesResponse>(this.baseUrl, {
      params: buildHttpParams(request as any),
    });
  }

  getById(id: number): Observable<GetProductSupplyByIdQueryDto> {
    return this.http.get<GetProductSupplyByIdQueryDto>(`${this.baseUrl}/${id}`);
  }

  create(payload: CreateProductSupplyCommand): Observable<{ id: number } | number> {
    return this.http.post<{ id: number } | number>(this.baseUrl, payload);
  }

  update(id: number, payload: UpdateProductSupplyCommand): Observable<void> {
    return this.http.put<void>(`${this.baseUrl}/${id}`, payload);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}
```

**Ne stavljaj** toast, `map` ni `subscribe` u servis.

`buildHttpParams` pretvara `{ paging: { page: 1, pageSize: 5 } }` u `paging.page=1&paging.pageSize=5`. To PDF eksplicitno traži. `null` se preskače.

### Provjera

`providedIn: 'root'` — ne moraš ga dodavati u `AdminModule.providers`.

---

### Korak 14 — Lista: HTML filteri, paginator, Obriši

**Fajl:** `product-supplies.component.html`

Layout ostaje. Dodaš bindinge koje TODO traži.

1. `mat-select` → `[(ngModel)]="productId"` + `(selectionChange)="filtersChanged()"`
2. `mat-checkbox` → `[(ngModel)]="onlyLate"` + `(change)="filtersChanged()"`
3. paginator → `length`, `pageIndex` je `page - 1`, `pageSize`, `(page)`
4. Obriši → `[disabled]="row.isReceived"`

`FormsModule` je već u shared modulu, pa `ngModel` radi.

Zamijeni blok filtera:

```html
<div class="filters">
  <mat-form-field appearance="outline">
    <mat-label>Proizvod</mat-label>
    <mat-select [(ngModel)]="productId" (selectionChange)="filtersChanged()">
      <mat-option [value]="null">Svi proizvodi</mat-option>
      @for (product of products; track product.id) {
        <mat-option [value]="product.id">{{ product.name }}</mat-option>
      }
    </mat-select>
  </mat-form-field>
  <mat-checkbox [(ngModel)]="onlyLate" (change)="filtersChanged()">
    Samo kasne
  </mat-checkbox>
</div>
```

Akcije:

```html
<button mat-icon-button title="Uredi" (click)="edit(row.id)">
  <mat-icon>edit</mat-icon>
</button>
<button
  mat-icon-button
  title="Obriši"
  [disabled]="row.isReceived"
  (click)="delete(row)">
  <mat-icon>delete</mat-icon>
</button>
```

Paginator:

```html
<mat-paginator
  [length]="totalItems"
  [pageIndex]="page - 1"
  [pageSize]="pageSize"
  [pageSizeOptions]="[5, 10]"
  (page)="onPage($event)">
</mat-paginator>
```

Kolone, pipe za cijenu (`number: '1.2-2'`) i datum (`date: 'dd.MM.yyyy' : 'UTC'`) **ne diraj**. Status već ide preko `stateLabel(row.state)`.

**Zašto `[value]="null"`:** da „Svi proizvodi“ ne pošalje filter. `buildHttpParams` preskače `null`.

---

### Korak 15 — Lista: TypeScript

**Fajl:** `product-supplies.component.ts`

`page` u komponenti je **1-based**, isto kao backend. Paginatorov `pageIndex` je 0-based, zato u HTML-u ide `page - 1`, a u `onPage` nazad `event.pageIndex + 1`.

```ts
import { Component, inject, OnInit } from '@angular/core';
import { PageEvent } from '@angular/material/paginator';
import { Router } from '@angular/router';
import { ExamProductsApiService } from '../../../../api-services/exam-products/exam-products-api.service';
import { ExamProductLookupItem } from '../../../../api-services/exam-products/exam-products-api.models';
import { ProductSuppliesApiService } from '../../../../api-services/product-supplies/product-supplies-api.service';
import {
  ListProductSuppliesQueryDto,
  ListProductSuppliesRequest,
  SUPPLY_STATE_LABELS,
  SupplyStateType,
} from '../../../../api-services/product-supplies/product-supplies-api.models';
import { ToasterService } from '../../../../core/services/toaster.service';
import { getErrorMessage } from '../../../../core/interceptors/error-logging-interceptor.service';
import { DialogHelperService } from '../../../shared/services/dialog-helper.service';
import { DialogButton, DialogType } from '../../../shared/models/dialog-config.model';

@Component({
  selector: 'app-product-supplies',
  standalone: false,
  templateUrl: './product-supplies.component.html',
  styleUrl: './product-supplies.component.scss',
})
export class ProductSuppliesComponent implements OnInit {
  private readonly router = inject(Router);
  private readonly api = inject(ProductSuppliesApiService);
  private readonly productsApi = inject(ExamProductsApiService);
  private readonly toaster = inject(ToasterService);
  private readonly dialog = inject(DialogHelperService);

  readonly displayedColumns = [
    'code', 'product', 'unitCost', 'quantity', 'value', 'expectedAt', 'state', 'actions',
  ];
  readonly stateLabels = SUPPLY_STATE_LABELS;
  readonly stateType = SupplyStateType;

  products: ExamProductLookupItem[] = [];
  rows: ListProductSuppliesQueryDto[] = [];

  productId: number | null = null;
  onlyLate = false;
  page = 1;
  pageSize = 5;
  totalItems = 0;
  isLoading = false;

  ngOnInit(): void {
    this.loadProducts();
    this.load();
  }

  stateLabel(state: SupplyStateType): string {
    return this.stateLabels[state];
  }

  add(): void {
    this.router.navigate(['/admin/product-supplies/add']);
  }

  edit(id: number): void {
    this.router.navigate(['/admin/product-supplies/edit', id]);
  }

  filtersChanged(): void {
    this.page = 1;
    this.load();
  }

  onPage(event: PageEvent): void {
    this.page = event.pageIndex + 1;
    this.pageSize = event.pageSize;
    this.load();
  }

  delete(row: ListProductSuppliesQueryDto): void {
    if (row.isReceived) {
      return;
    }

    this.dialog.open({
      type: DialogType.WARNING,
      title: 'Potvrda brisanja',
      message: `Da li želite obrisati nabavku ${row.code}?`,
      icon: 'delete_forever',
      buttons: [
        { type: DialogButton.CANCEL },
        { type: DialogButton.DELETE, color: 'warn' },
      ],
    }).subscribe(result => {
      if (!result || result.button !== DialogButton.DELETE) {
        return;
      }

      this.api.delete(row.id).subscribe({
        next: () => {
          this.toaster.success('Nabavka je obrisana.');
          this.page = 1;
          this.load();
        },
        error: (err) => this.toaster.error(getErrorMessage(err)),
      });
    });
  }

  private loadProducts(): void {
    this.productsApi.lookup().subscribe({
      next: (items) => (this.products = items),
      error: (err) => this.toaster.error(getErrorMessage(err)),
    });
  }

  private load(): void {
    const request = new ListProductSuppliesRequest();
    request.paging.page = this.page;
    request.paging.pageSize = this.pageSize;
    request.productId = this.productId;
    request.onlyLate = this.onlyLate ? true : null;

    this.isLoading = true;
    this.api.list(request).subscribe({
      next: (res) => {
        this.rows = res.items;
        this.totalItems = res.totalItems;
        this.isLoading = false;
      },
      error: (err) => {
        this.isLoading = false;
        this.toaster.error(getErrorMessage(err));
      },
    });
  }
}
```

**Zašto `getErrorMessage(err)`:** PDF: *„Backend poruku greške prikazati onako kako je backend vraća, ne generičkim tekstom.“* Helper čita `error.error.message`. Interceptor **samo loguje** — toast ide iz komponente.

**Zašto `page = 1` u `filtersChanged`:** PDF: promjena filtera vraća na **prvu stranicu**.

**Zašto `onlyLate ? true : null`:** isključeni checkbox ne šalje `onlyLate=false`. Handler filtrira samo kad je `== true`.

**Zašto `dialog.open`:** `confirmDelete` koristi i18n ključeve. `open` s `message` daje tekst sa oznakom. Odustajanje (`CANCEL`) ne zove API.

### Provjera

1. Uloguj se, otvori Modul 1.
2. Vidiš seed redove, ne DEMO-0001. Prvi je `NAB-0013`.
3. Cijene na 2 decimale, datum `dd.MM.yyyy`.
4. Paginator: 5 pa 10, `totalItems` 13.
5. Samo kasne → 4 reda. `NAB-0005` nije među njima.
6. Filter Tastatura → 4 nabavke (3 otvorene + 1 primljena).
7. Tastatura + samo kasne → samo `NAB-0002`.
8. Obriši sivo na primljenima (`NAB-0004`, `NAB-0008`, `NAB-0010`, `NAB-0011`).
9. Obriši na kasnoj → modal → Odustani ništa ne mijenja; Potvrdi skida red i toast.

---

### Korak 16 — Zajednički validatori forme

Add i edit dijele ista lokalna pravila (osim datuma). Funkcije stoje **na dnu** TS fajla. Poruke su u metodi `errorText`.

Pravila iz PDF-a:

- Oznaka nakon Trim: 5–20 i počinje sa `NAB-` (case-sensitive)
- Proizvod obavezan, `ProductId > 0`
- Količina cijeli broj 1–1000
- Nabavna cijena obavezna i veća od 0
- Datum obavezan; **samo pri create** danas ili budućnost

```ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

function supplyCodeValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value ?? '').toString();
    if (!value.trim()) return { required: true };
    const trimmed = value.trim();
    if (trimmed.length < 5 || trimmed.length > 20) return { codeLength: true };
    if (!trimmed.startsWith('NAB-')) return { codePrefix: true };
    return null;
  };
}

function integerValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number.isInteger(Number(value)) ? null : { integer: true };
  };
}

function greaterThanZeroValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number(value) > 0 ? null : { greaterThanZero: true };
  };
}

function notPastUtcDateValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value ?? '').toString();
    if (!value) return null;
    const now = new Date();
    const today = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate()))
      .toISOString()
      .slice(0, 10);
    return value < today ? { pastDate: true } : null;
  };
}

function toUtcDateOnly(value: string): string {
  const [year, month, day] = value.split('-').map(Number);
  return new Date(Date.UTC(year, month - 1, day)).toISOString();
}
```

`input type="date"` daje `yyyy-MM-dd`. `toUtcDateOnly` šalje ponoć UTC, da se dan ne pomjeri.

Tri poslovna pravila (unique, tri otvorene, cijena < prodajna) **ne** računaš na frontendu posebnim API-jem. Njih vraća backend kao 409, a toast prikaže poruku. Info tekst ispod add forme već to kaže.

---

### Korak 17 — Add HTML: poruke i disabled Sačuvaj

**Fajl:** `product-supply-add.component.html`

Na svaki `mat-form-field` dodaj `mat-error`. Na submit dugme `[disabled]`.

Primjer za oznaku:

```html
<mat-form-field appearance="outline">
  <mat-label>Oznaka</mat-label>
  <input matInput formControlName="code" placeholder="NAB-0001" />
  <mat-hint>5-20 znakova, prefiks NAB-</mat-hint>
  <mat-error>{{ errorText('code') }}</mat-error>
</mat-form-field>
```

Isto za `productId`, `quantity`, `unitCost`, `expectedAtUtc`.

Dugme:

```html
<button
  mat-flat-button
  color="primary"
  type="submit"
  [disabled]="form.invalid || isSaving">
  <mat-icon>save</mat-icon>Sačuvaj
</button>
```

Info ispod forme ostavi. To nije validacija.

---

### Korak 18 — Add TypeScript

**Fajl:** `product-supply-add.component.ts`

```ts
import { Component, inject, OnInit } from '@angular/core';
import { AbstractControl, FormBuilder, ValidationErrors, ValidatorFn, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { ExamProductsApiService } from '../../../../../api-services/exam-products/exam-products-api.service';
import { ExamProductLookupItem } from '../../../../../api-services/exam-products/exam-products-api.models';
import { ProductSuppliesApiService } from '../../../../../api-services/product-supplies/product-supplies-api.service';
import { ToasterService } from '../../../../../core/services/toaster.service';
import { getErrorMessage } from '../../../../../core/interceptors/error-logging-interceptor.service';

@Component({
  selector: 'app-product-supply-add',
  standalone: false,
  templateUrl: './product-supply-add.component.html',
  styleUrl: './product-supply-add.component.scss',
})
export class ProductSupplyAddComponent implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly router = inject(Router);
  private readonly api = inject(ProductSuppliesApiService);
  private readonly productsApi = inject(ExamProductsApiService);
  private readonly toaster = inject(ToasterService);

  products: ExamProductLookupItem[] = [];
  isSaving = false;

  readonly form = this.fb.group({
    code: ['', [supplyCodeValidator()]],
    productId: [null as number | null, [Validators.required, Validators.min(1)]],
    quantity: [null as number | null, [
      Validators.required,
      Validators.min(1),
      Validators.max(1000),
      integerValidator(),
    ]],
    unitCost: [null as number | null, [Validators.required, greaterThanZeroValidator()]],
    expectedAtUtc: ['', [Validators.required, notPastUtcDateValidator()]],
  });

  ngOnInit(): void {
    this.productsApi.lookup().subscribe({
      next: (items) => (this.products = items),
      error: (err) => this.toaster.error(getErrorMessage(err)),
    });
  }

  cancel(): void {
    this.router.navigate(['/admin/product-supplies']);
  }

  save(): void {
    if (this.form.invalid || this.isSaving) {
      this.form.markAllAsTouched();
      return;
    }

    const raw = this.form.getRawValue();
    this.isSaving = true;

    this.api.create({
      code: (raw.code ?? '').trim(),
      productId: raw.productId!,
      quantity: Number(raw.quantity),
      unitCost: Number(raw.unitCost),
      expectedAtUtc: toUtcDateOnly(raw.expectedAtUtc!),
    }).subscribe({
      next: () => {
        this.toaster.success('Nabavka je snimljena.');
        this.router.navigate(['/admin/product-supplies']);
      },
      error: (err) => {
        this.isSaving = false;
        this.toaster.error(getErrorMessage(err));
      },
    });
  }

  errorText(name: string): string {
    const c = this.form.get(name);
    if (!c || !c.errors || !(c.touched || c.dirty)) {
      return '';
    }
    if (name === 'quantity' && (c.errors['min'] || c.errors['max'] || c.errors['integer'])) {
      return 'Količina mora biti cijeli broj od 1 do 1000.';
    }
    if (c.errors['greaterThanZero']) return 'Nabavna cijena mora biti veća od 0.';
    if (c.errors['required'] || c.errors['min']) return 'Polje je obavezno.';
    if (c.errors['codeLength']) return 'Oznaka mora imati 5 do 20 znakova.';
    if (c.errors['codePrefix']) return 'Oznaka mora počinjati sa NAB-.';
    if (c.errors['pastDate']) return 'Datum mora biti današnji ili budući.';
    return 'Neispravna vrijednost.';
  }
}

function toUtcDateOnly(value: string): string {
  const [year, month, day] = value.split('-').map(Number);
  return new Date(Date.UTC(year, month - 1, day)).toISOString();
}

function supplyCodeValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value ?? '').toString();
    if (!value.trim()) return { required: true };
    const trimmed = value.trim();
    if (trimmed.length < 5 || trimmed.length > 20) return { codeLength: true };
    if (!trimmed.startsWith('NAB-')) return { codePrefix: true };
    return null;
  };
}

function integerValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number.isInteger(Number(value)) ? null : { integer: true };
  };
}

function greaterThanZeroValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number(value) > 0 ? null : { greaterThanZero: true };
  };
}

function notPastUtcDateValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value ?? '').toString();
    if (!value) return null;
    const now = new Date();
    const today = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate()))
      .toISOString()
      .slice(0, 10);
    return value < today ? { pastDate: true } : null;
  };
}
```

**Tok iz PDF-a:**

- uspjeh → toast + **povratak na listu**
- greška → toast s backend porukom + **ostani na formi** (unosi ostaju jer ne resetuješ formu)
- `isSaving` u `error` se vraća na `false`, da Sačuvaj opet radi

Checkbox Primljena se na add **ne šalje**.

### Provjera

- Prazna forma: Sačuvaj sivo.
- `abc` i `nab-0001`: poruka uz oznaku.
- Cijena 0 ili prazna: poruka.
- Jučerašnji datum: poruka.
- Adapter, 7,99, količina 1, današnji datum: lista se osvježi.
- Tastatura: ostaneš na formi, toast 409, polja i dalje popunjena.
- Adapter 8,00: toast da cijena mora biti manja od prodajne.

---

### Korak 19 — Edit HTML

Isti `mat-error` i `[disabled]="form.invalid || isSaving"` kao na add.

Checkbox `Primljena` već ima `formControlName="isReceived"`. Ne diraj tekst ispod njega.

Datum na edit **nema** `notPastUtcDateValidator` — samo `Validators.required`.

---

### Korak 20 — Edit TypeScript

**Fajl:** `product-supply-edit.component.ts`

Id je već u starteru: `Number(this.route.snapshot.paramMap.get('id'))`.

Datum iz API-ja je ISO. `input type="date"` hoće `yyyy-MM-dd`:

```ts
expectedAtUtc: dto.expectedAtUtc.slice(0, 10)
```

Kopiraj validatore s add fajla, **bez** `notPastUtcDateValidator` na datumu. `save()` zove `api.update` i šalje `isReceived`.

```ts
import { Component, inject, OnInit } from '@angular/core';
import { AbstractControl, FormBuilder, ValidationErrors, ValidatorFn, Validators } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { ExamProductsApiService } from '../../../../../api-services/exam-products/exam-products-api.service';
import { ExamProductLookupItem } from '../../../../../api-services/exam-products/exam-products-api.models';
import { ProductSuppliesApiService } from '../../../../../api-services/product-supplies/product-supplies-api.service';
import { ToasterService } from '../../../../../core/services/toaster.service';
import { getErrorMessage } from '../../../../../core/interceptors/error-logging-interceptor.service';

@Component({
  selector: 'app-product-supply-edit',
  standalone: false,
  templateUrl: './product-supply-edit.component.html',
  styleUrl: '../product-supply-add/product-supply-add.component.scss',
})
export class ProductSupplyEditComponent implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly router = inject(Router);
  private readonly route = inject(ActivatedRoute);
  private readonly api = inject(ProductSuppliesApiService);
  private readonly productsApi = inject(ExamProductsApiService);
  private readonly toaster = inject(ToasterService);

  protected readonly id = Number(this.route.snapshot.paramMap.get('id'));

  products: ExamProductLookupItem[] = [];
  isSaving = false;
  isLoading = false;

  readonly form = this.fb.group({
    code: ['', [supplyCodeValidator()]],
    productId: [null as number | null, [Validators.required, Validators.min(1)]],
    quantity: [null as number | null, [
      Validators.required,
      Validators.min(1),
      Validators.max(1000),
      integerValidator(),
    ]],
    unitCost: [null as number | null, [Validators.required, greaterThanZeroValidator()]],
    expectedAtUtc: ['', [Validators.required]],
    isReceived: [false],
  });

  ngOnInit(): void {
    this.productsApi.lookup().subscribe({
      next: (items) => (this.products = items),
      error: (err) => this.toaster.error(getErrorMessage(err)),
    });

    this.isLoading = true;
    this.api.getById(this.id).subscribe({
      next: (dto) => {
        this.form.patchValue({
          code: dto.code,
          productId: dto.productId,
          quantity: dto.quantity,
          unitCost: dto.unitCost,
          expectedAtUtc: dto.expectedAtUtc.slice(0, 10),
          isReceived: dto.isReceived,
        });
        this.isLoading = false;
      },
      error: (err) => {
        this.isLoading = false;
        this.toaster.error(getErrorMessage(err));
      },
    });
  }

  cancel(): void {
    this.router.navigate(['/admin/product-supplies']);
  }

  save(): void {
    if (this.form.invalid || this.isSaving) {
      this.form.markAllAsTouched();
      return;
    }

    const raw = this.form.getRawValue();
    this.isSaving = true;

    this.api.update(this.id, {
      code: (raw.code ?? '').trim(),
      productId: raw.productId!,
      quantity: Number(raw.quantity),
      unitCost: Number(raw.unitCost),
      expectedAtUtc: toUtcDateOnly(raw.expectedAtUtc!),
      isReceived: !!raw.isReceived,
    }).subscribe({
      next: () => {
        this.toaster.success('Nabavka je izmijenjena.');
        this.router.navigate(['/admin/product-supplies']);
      },
      error: (err) => {
        this.isSaving = false;
        this.toaster.error(getErrorMessage(err));
      },
    });
  }

  errorText(name: string): string {
    const c = this.form.get(name);
    if (!c || !c.errors || !(c.touched || c.dirty)) {
      return '';
    }
    if (name === 'quantity' && (c.errors['min'] || c.errors['max'] || c.errors['integer'])) {
      return 'Količina mora biti cijeli broj od 1 do 1000.';
    }
    if (c.errors['greaterThanZero']) return 'Nabavna cijena mora biti veća od 0.';
    if (c.errors['required'] || c.errors['min']) return 'Polje je obavezno.';
    if (c.errors['codeLength']) return 'Oznaka mora imati 5 do 20 znakova.';
    if (c.errors['codePrefix']) return 'Oznaka mora počinjati sa NAB-.';
    return 'Neispravna vrijednost.';
  }
}

function toUtcDateOnly(value: string): string {
  const [year, month, day] = value.split('-').map(Number);
  return new Date(Date.UTC(year, month - 1, day)).toISOString();
}

function supplyCodeValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value ?? '').toString();
    if (!value.trim()) return { required: true };
    const trimmed = value.trim();
    if (trimmed.length < 5 || trimmed.length > 20) return { codeLength: true };
    if (!trimmed.startsWith('NAB-')) return { codePrefix: true };
    return null;
  };
}

function integerValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number.isInteger(Number(value)) ? null : { integer: true };
  };
}

function greaterThanZeroValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (value === null || value === undefined || value === '') return null;
    return Number(value) > 0 ? null : { greaterThanZero: true };
  };
}
```

Funkcije na dnu moraš imati u **ovom** fajlu (ili ih izvesti). Edit **nema** `notPastUtcDateValidator`.

### Provjera

- Otvorena nabavka Tastature: forma puna, Sačuvaj prolazi iako proizvod već ima tri otvorene (trenutni Id je izuzet).
- Stavi nabavnu cijenu jednaku prodajnoj (Tastatura 20): toast 409, ostaješ na formi.
- Uključi Primljena, snimi, vrati se: status Primljena, Obriši sivo.
- Promijeni datum na juče na neprimljenoj: prolazi, status postane Kasni.

---

## 11. Vizuelni tok rješenja

```
[Lista] --Nova nabavka--> [Add forma]
   |                         |
   | filter productId        | POST bez isReceived
   | filter onlyLate         | BE: IsReceived=false
   | page 5/10               |
   |                         uspjeh --> toast + lista
   |                         greška --> toast, ostani, isSaving=false
   |
   |-- olovka --> [Edit: GET po Id, checkbox Primljena]
   |                 PUT sva polja, CreatedAtUtc netaknut
   |
   |-- kanta (samo ako !isReceived) --> modal
                         Odustani: ništa
                         Potvrdi: DELETE, soft delete, load()
```

Status u listi:

```
IsReceived == true              → Primljena
inače datum < danas (UTC)       → Kasni
inače                           → Na čekanju
```

Otvorena nabavka = `IsReceived == false`. Maksimum 3 po proizvodu.

---

## 12. Kako testirati

Seed proizvodi (cijena je prodajna; zalihu ne diraš):

| Naziv | Cijena | Zaliha | Nabavke u seedu |
|-------|--------|--------|-----------------|
| Tastatura | 20.00 | 10 | 3 otvorene + 1 primljena |
| Mis | 10.00 | 50 | 2 otvorene (jedna je današnji datum) |
| Monitor | 150.00 | 50 | 1 otvorena + 1 primljena s prošlim datumom |
| USB memorija | 12.50 | 15 | 1 otvorena + 2 primljene |
| Slusalice | 50.00 | 0 | nema |
| Web kamera | 40.00 | 6 | nema |
| USB kabl | 5.00 | 20 | 2 otvorene, obje kasne |
| Adapter | 8.00 | 50 | nema |

13 nabavki, sort `CreatedAtUtc` opadajuće: stranica 1 je `NAB-0013` … `NAB-0009`.

| Oznaka | Proizvod | Primljena | Datum | Status |
|--------|----------|-----------|-------|--------|
| NAB-0001 | Tastatura | ne | +10 dana | Na čekanju |
| NAB-0002 | Tastatura | ne | −5 dana | Kasni |
| NAB-0003 | Tastatura | ne | +3 dana | Na čekanju |
| NAB-0004 | Tastatura | da | −30 dana | Primljena |
| NAB-0005 | Mis | ne | danas | Na čekanju |
| NAB-0006 | Mis | ne | −1 dan | Kasni |
| NAB-0007 | Monitor | ne | +45 dana | Na čekanju |
| NAB-0008 | Monitor | da | −20 dana | Primljena |
| NAB-0009 | USB memorija | ne | +14 dana | Na čekanju |
| NAB-0010 | USB memorija | da | −10 dana | Primljena |
| NAB-0011 | USB memorija | da | −3 dana | Primljena |
| NAB-0012 | USB kabl | ne | −7 dana | Kasni |
| NAB-0013 | USB kabl | ne | −2 dana | Kasni |

„Samo kasne“ ostavlja tačno 4: `NAB-0002`, `NAB-0006`, `NAB-0012`, `NAB-0013`.

Vrijednost primjera: Tastatura `NAB-0001` je `14.00 × 10 = 140.00`. To mora doći iz `supplyValue`, ne iz formule u HTML-u.

### Konflikti

| Ulaz | HTTP |
|------|------|
| `nab-0099` | 400 |
| količina 0 ili 1001 | 400 |
| `unitCost` 0 | 400 |
| jučerašnji datum na **create** | 400 |
| `productId` koji ne postoji | 400 |
| druga `NAB-0001` / `nab-0001` | 409 |
| nova nabavka Tastature | 409 (tri otvorene) |
| druga nova nabavka Miša (poslije prve uspješne) | 409 |
| Adapter `unitCost` 8.00 | 409 |
| Adapter `unitCost` 7.99 | prolazi |
| DELETE primljene | 409 |
| DELETE kasne | prolazi, nestane s liste |
| PUT nepostojeći Id | 404 |

U SSMS poslije brisanja: red i dalje postoji, `IsDeleted = 1`. `Products.StockQuantity` i `Price` su isti kao prije.

---

## 13. Najčešće greške i debug

| Simptom | Uzrok | Šta uraditi |
|---------|-------|-------------|
| DEMO-0001 | `load()` prazan | spoji `api.list` |
| `totalItems` 13 i kad je „samo kasne“ | filter na frontendu | `onlyLate` u SQL **prije** `Count` |
| `NAB-0005` u kasnima | koristiš `<=` umjesto `<` | današnji datum još ne kasni |
| Primljena s prošlim datumom je Kasni | prvo gledaš datum | prvo `IsReceived` |
| Tastatura prima 4. otvorenu | brojiš samo Na čekanju | otvorena = svaka `!IsReceived`, uključujući Kasni |
| USB memorija odbija novu | brojiš primljene | primljene se ne broje |
| Izmjena Tastature pada | nisi izuzeo `Id` | `x.Id != request.Id` |
| `isReceived: true` i dalje broji limit | provjera uvijek radi | preskoči brojanje kad je request primljen |
| 8.00 na Adapteru prolazi | uslov je `>` | odbij `>= Price` |
| 409 toast „Conflict...“ | nisi `getErrorMessage` | helper čita `error.error.message` |
| Toast `Validation failed:` prazan | `new ValidationException("tekst")` | `ValidationFailure` niz |
| 404 za nepostojeći proizvod | bacio si NotFound | proizvod je **400** |
| 500 na delete primljene | nema guard | 409 **prije** `Remove` |
| Obrisana se i dalje vidi | `IsDeleted = true` ručno bez `Save`, ili nisi `Remove` | `Remove` + `SaveChangesAsync` |
| Datum pomjeren za jedan dan | šalješ lokalni `new Date(yyyy-mm-dd)` | `toUtcDateOnly` |
| Paginator šalje stranicu 0 | `pageIndex` direktno | `page = pageIndex + 1` |
| Sačuvaj ostane sivo poslije greške | `isSaving` ostao true | u `error` stavi `false` |
| Kopirao si cache iz kategorija | nije u PDF-u | handler prima samo `IAppDbContext` |
| Nova migracija | nije potrebna | ne diraj entitet |

---

## 14. Završna checklista prije predaje

### Backend

- [ ] List DTO ima `supplyValue` i `state`, računate preko `ProductSupplyRules`
- [ ] Filteri `productId` i `onlyLate` prije `Count` i `Skip`
- [ ] Sort `CreatedAtUtc` desc, pa `Id` desc
- [ ] `onlyLate` = nije primljena i datum **prije** danas
- [ ] GET po Id vraća polja forme; nepostojeći Id je 404
- [ ] Create validator: `NAB-`, 5–20, količina 1–1000, cijena > 0, datum danas/budućnost
- [ ] Update validator: isti, **bez** provjere da datum nije u prošlosti
- [ ] Unique Trim + ToLower, izuzet trenutni Id, obrisane se ne vide
- [ ] Najviše 3 `!IsReceived` po proizvodu; izuzet Id; preskočeno kad je request `isReceived`
- [ ] `UnitCost >= Price` → 409 i na create i na update
- [ ] Create snima `IsReceived = false`
- [ ] Update ne dira `CreatedAtUtc`
- [ ] Delete samo neprimljenih; primljena → 409 bez izmjene; `Remove` je soft delete
- [ ] Rute i imena polja tačno kao u PDF-u
- [ ] Policy `Staff`
- [ ] Nema nove migracije, nema izmjene `Product`

### Frontend

- [ ] Nema DEMO redova
- [ ] Dropdown proizvoda + „Samo kasne“, AND, povratak na stranicu 1
- [ ] Paginator 5 i 10, `length = totalItems`
- [ ] Cijene `1.2-2`, datum `dd.MM.yyyy` UTC, status iz `state`
- [ ] Obriši disabled kad je `isReceived`
- [ ] Modal; Odustani ne zove API
- [ ] Reactive Forms, poruke uz polje, Sačuvaj disabled dok je invalid ili `isSaving`
- [ ] Create šalje datum kao UTC ponoć; edit dozvoljava prošli datum
- [ ] Uspjeh: toast + lista. Greška: toast backend poruke, forma ostaje, `isSaving = false`
- [ ] `node_modules` obrisan prije ZIP-a

---

## 15. Kako razmišljati na ispitu

1. Pročitaj entitet i `ProductSupplyRules` prije prvog fajla.
2. Lista prva, pa Swagger, pa forme. Frontend na praznom `load()` ne donosi bodove liste.
3. Svako pravilo ima svoj HTTP kod:
   - format, raspon, datum na create, proizvod ne postoji → **400**
   - dupla oznaka, tri otvorene, cijena nije manja od prodajne, brisanje primljene → **409**
   - nema nabavke s tim Id → **404**
4. Kad zapneš na seedu, pročitaj komentar u `SeedProductSuppliesAsync`. On je napisan kao ispitna zamka.
5. Ne „popravljaj“ zalihu. Ovaj modul je evidencija nabavke, ne ulaz robe.

Ako ostane 15 minuta: prođi checklistu, ne dizajn.

---

## 16. Rječnik pojmova

| Pojam | Značenje ovdje |
|-------|----------------|
| Nabavka | Jedan red `ProductSupplies`: proizvod, količina, nabavna cijena, očekivani datum |
| Otvorena | `IsReceived = false`, bez obzira da li kasni |
| Kasni | Nije primljena i očekivani datum je prije današnjeg UTC datuma |
| Na čekanju | Nije primljena i datum je danas ili u budućnosti |
| Primljena | `IsReceived = true`, status ne zavisi od datuma |
| Vrijednost | `Round(UnitCost * Quantity, 2)`, samo u odgovoru liste |
| CQRS | Poseban tip za čitanje (Query) i poseban za izmjenu (Command), svaki sa handlerom |
| Soft delete | Red ostaje u tabeli, `IsDeleted = 1`, lista ga više ne vraća |
| Staff | Policy na kontroleru; admin iz seeda je smije zvati |
