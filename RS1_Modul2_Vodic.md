# RS1 — Modul 2 — Vodič (19.10.2026.)

> **Cilj:** Da na ispitu možeš prepisati cijele fajlove, redom. Prvo cijeli backend, pa tek frontend.
> **Pravilo:** Ne izmišljaj edit, delete, modal ni filter. Lista na backendu već radi. Ti dodaješ stavke, migraciju i `POST`.
> **Izvor:** PDF `RS1-ispit-2026-10-19-starter-projekat-II-modul.pdf` + starter.
> **Mjerodavan je tekst zadatka**, ne slike.
> **Ovaj vodič je samostalan.** Modul 1 (nabavke) ne mora biti urađen.

Svaki korak ispod ima **cijeli fajl**. Ako piše „novi fajl“, kreiraš ga i zalijepiš kod. Ako piše „zamijeni cijeli fajl“, obrišeš stari sadržaj i zalijepiš ovaj. Ne lijepe se komadići jedni preko drugih.

---

## Sadržaj

1. [Šta se traži](#1-šta-se-traži)
2. [Šta ne raditi](#2-šta-ne-raditi)
3. [Bodovi](#3-bodovi)
4. [Priprema](#4-priprema)
5. [Šta starter već ima](#5-šta-starter-već-ima)
6. [Backend — kompletni fajlovi](#6-backend--kompletni-fajlovi)
7. [Frontend — kompletni fajlovi](#7-frontend--kompletni-fajlovi)
8. [Kako testirati](#8-kako-testirati)
9. [Najčešće greške](#9-najčešće-greške)
10. [Checklista](#10-checklista)

---

## 1. Šta se traži

Sidebar: **Modul 2 — Paketi proizvoda**, ruta `/admin/product-bundles`.

Paket je zaglavlje + više stavki. Jedan `POST /ProductBundles` snima roditelja i djecu zajedno. Nema izmjene, nema brisanja, nema modala. Uklanjanje reda iz forme nije brisanje iz baze.

Klijent šalje samo:

```json
{
  "code": "PAK-0001",
  "name": "Paket za kancelariju",
  "discountPercent": 10,
  "items": [ { "productId": 1, "quantity": 3 } ]
}
```

Uspjeh vraća **novi Id**.

Backend sam čita cijenu iz baze i računa:

| Polje | Formula |
|-------|---------|
| `UnitPrice` | `Product.Price` u trenutku snimanja |
| `LineAmount` | `Round(Quantity * UnitPrice, 2, AwayFromZero)` |
| `ItemsCount` | broj stavki |
| `TotalAmount` | suma svih `LineAmount` |
| `BundlePrice` | `Round(TotalAmount * (100 - DiscountPercent) / 100, 2, AwayFromZero)` |
| `CreatedAtUtc` | serversko UTC sada (interceptor, ne klijent) |

Primjer iz PDF-a: Tastatura 20,00 × 3 = 60,00, Monitor 150,00 × 2 = 300,00, Mis 10,00 × 4 = 40,00. Ukupno **400,00**. Popust 25 % → cijena paketa **300,00**.

Zaliha se ne mijenja. `Product.Price` i `Product.StockQuantity` se ne diraju. Narudžbe i plaćanja se ne koriste.

### Pravila

| Pravilo | Gdje | HTTP |
|---------|------|------|
| Oznaka nakon Trim: 5–20 znakova i počinje sa `PAK-` (case-sensitive) | FE + BE validator | 400 |
| Naziv obavezan, nakon Trim najviše 200 | FE + BE validator | 400 |
| Popust cijeli broj 0–50 | FE + BE validator | 400 |
| Najmanje dvije stavke | FE + BE validator | 400 |
| Proizvod obavezan, `ProductId > 0`, i postoji neobrisan | FE obavezan; BE postojanje | 400 ako ne postoji |
| Količina cijeli broj 1–100 | FE + BE validator | 400 |
| Jedan proizvod samo jednom; nema spajanja; ništa se ne snima | FE forma + BE handler | 409 |
| Popust **veći od** 20 % traži najmanje 3 stavke. Tačno 20 % sa dvije stavke prolazi | FE forma + BE handler | 409 |
| Oznaka jedinstvena među neobrisanim, Trim + case-insensitive, u handleru | samo BE | 409 |

Nema frontend endpointa za uniqueness. Nema unique indeksa u bazi.

### Lista

Kolone: oznaka, naziv, datum `dd.MM.yyyy`, broj stavki, ukupno bez popusta, popust kao `25 %`, cijena paketa. Iznosi na dvije decimale. Sve to već dolazi iz GET-a. Frontend ih ne računa ponovo.

Prazna lista nije greška. Sort: `CreatedAtUtc` opadajuće, pa `Id` opadajuće. Stranica 5, opcije 5 i 10.

### Forma

Početno **dvije prazne stavke**. Svaka: proizvod (lookup), jedinična cijena samo za prikaz, količina, iznos stavke samo za prikaz.

- Prvi izbor proizvoda u praznom redu **ne** briše količinu.
- Ponovni izbor istog Id-a **ne** briše količinu.
- Promjena na **drugi** proizvod briše količinu **samo tog** reda.
- Nepotpun red prikazuje `-`. Nema pretpostavljene količine 1.
- Ukupno i cijena paketa se prikazuju tek kad su **svi** redovi kompletni (proizvod + cijeli broj 1–100).
- Sačuvaj je disabled dok forma nije ispravna, i dok traje slanje.
- Uspjeh: toast + povratak na listu. Greška: toast sa backend porukom, ostaješ na formi, unosi ostaju, dugme se opet uključi.

---

## 2. Šta ne raditi

- Ne pravi `GetById`, `PUT` ni `DELETE`.
- Ne dodaj filter na listu paketa.
- Ne dodaj kolone Uredi / Obriši.
- Ne pravi modal.
- Ne šalji `unitPrice`, `lineAmount`, `totalAmount`, `bundlePrice`, `itemsCount`.
- Ne sabiri dupli proizvod u jednu stavku.
- Ne diraj `ListProductBundlesQuery`, DTO ni handler. Oni već rade.
- Ne diraj `Product.Price` ni zalihu.
- Ne pravi drugu migraciju ako `ProductBundleItems` već postoji.
- Ne preimenuj namespace `Catelog` u postojećem `ProductBundleConfiguration.cs`. To je tipfeler u starteru. Novi fajl može imati ispravan namespace `Catalog`.

---

## 3. Bodovi

| Br. | Šta | BE | FE | Ukupno |
|-----|-----|----|----|--------|
| 1 | Child model, FK, config, DbSet, migracija | 10 | — | 10 |
| 2 | Lista iz API-ja, kolone, format, prazno stanje | — | 6 | 6 |
| 3 | Paginator 5/10 i total | — | 4 | 4 |
| 4 | Reactive forma, add/remove | — | 6 | 6 |
| 5 | Lookup, readonly cijena, reset količine | — | 5 | 5 |
| 6 | Zaglavlje + unique oznaka | 4 | 2 | 6 |
| 7 | Min 2 stavke, proizvod, količina 1–100 | 5 | 2 | 7 |
| 8 | Duplikat proizvoda, bez spajanja | 6 | 2 | 8 |
| 9 | Popust > 20 % traži 3 stavke | 6 | 2 | 8 |
| 10 | Snimak cijene i iznos stavke | 7 | 3 | 10 |
| 11 | ItemsCount, TotalAmount, BundlePrice, CreatedAtUtc | 7 | — | 7 |
| 12 | Roditelj i stavke zajedno, zaliha netaknuta | 13 | — | 13 |
| 13 | Redirect, čuvanje unosa, isSaving | — | 5 | 5 |
| 14 | Toast uspjeha i backend greške | — | 5 | 5 |
| | **Ukupno** | **58** | **42** | **100** |

Stavke 2–5 nemaju backend bodove jer su list, paging, lookup i kostur forme već u starteru.

---

## 4. Priprema

| Alat | Za šta |
|------|--------|
| Visual Studio 2026 | Backend i migracija |
| VS Code | Frontend |
| SSMS | Tabela `ProductBundleItems` |
| Browser | `http://localhost:4200` i Swagger `http://localhost:7001/swagger` |

Baza: server `10.10.10.18`, user `sa`, password `test`, ime baze = broj indeksa.

U `rs1_backend-2025-26/Market.API/appsettings.json` zamijeni `Database=_broj_indeksa2026-10-19` svojim indeksom.

NPM u učionici: u terminalu prvo `cmd`, pa `npm install` i `npm start`. Nove komponente **ne** generišeš.

Pokretanje: prvo backend (F5), zatim frontend. Login: `admin@market.local` / `Admin123!`.

Trajanje ovog modula: **90 min + 10 min**. Predaja: jedan ZIP backend + frontend, bez `node_modules`.

U Swaggeru, prije POST-a: `POST /api/auth/login` sa `{ "email": "admin@market.local", "password": "Admin123!" }`, kopiraj `accessToken`, klikni Authorize i zalijepi token.

---

## 5. Šta starter već ima

**Ne pišeš iznova:**

- `ProductBundleEntity` osim kolekcije `Items`
- `ProductBundleConfiguration`
- `GET /ProductBundles` (query, DTO, handler, kontroler)
- FE modele `CreateProductBundleRequest` i `ListProductBundlesRequest`
- FE metodu `list()`
- HTML raspored liste i forme
- `GET /ExamProducts/lookup`

**Ti praviš:**

1. `ProductBundleItemEntity`
2. `Items` na roditelju
3. EF config stavke
4. `DbSet` u `DatabaseContext` i `IAppDbContext`
5. migraciju `ProductBundleItems`
6. `CreateProductBundleCommand`, validator, handler
7. `POST` u kontroleru
8. FE `create()`, listu bez DEMO redova, paginator, validatore, lookup, iznose, reset količine, toast i redirect

Ako si child model i migraciju već uradila, ne briši ih. Provjeri da fajlovi iz koraka B1–B6 izgledaju kao ovdje, pa nastavi od **B7**.

---

## 6. Backend — kompletni fajlovi

Radi redom. Poslije B10 zaustavi se i testiraj POST u Swaggeru. Frontend nemoj otvarati prije toga.

---

### B1 — Cijeli entitet stavke (novi fajl)

**Fajl:** `rs1_backend-2025-26/Market.Domain/Entities/Catalog/ProductBundleItemEntity.cs`

Nasljeđuje `BaseEntity`, pa dobija `Id`, `IsDeleted`, `CreatedAtUtc`, `ModifiedAtUtc`. Ta polja ne pišeš ponovo.

```csharp
using Market.Domain.Common;

namespace Market.Domain.Entities.Catalog;

public class ProductBundleItemEntity : BaseEntity
{
    public int ProductBundleId { get; set; }

    public ProductBundleEntity? ProductBundle { get; set; }

    public int ProductId { get; set; }

    public ProductEntity? Product { get; set; }

    public int Quantity { get; set; }

    public decimal UnitPrice { get; set; }

    public decimal LineAmount { get; set; }
}
```

`UnitPrice` i `LineAmount` nisu u JSON-u koji klijent šalje. Handler ih puni iz baze.

---

### B2 — Cijeli roditelj (zamijeni fajl)

**Fajl:** `Market.Domain/Entities/Catalog/ProductBundleEntity.cs`

Jedina izmjena u odnosu na starter je kolekcija `Items` na dnu. Constraints ostaju.

```csharp
using Market.Domain.Common;

namespace Market.Domain.Entities.Catalog;

public class ProductBundleEntity : BaseEntity
{
    public required string Code { get; set; }

    public required string Name { get; set; }

    public int DiscountPercent { get; set; }

    public int ItemsCount { get; set; }

    public decimal TotalAmount { get; set; }

    public decimal BundlePrice { get; set; }

    public static class Constraints
    {
        public const int CodeMaxLength = 20;
        public const int NameMaxLength = 200;
        public const int DiscountPercentMin = 0;
        public const int DiscountPercentMax = 50;
        public const int QuantityMin = 1;
        public const int QuantityMax = 100;
        public const int ItemsMin = 2;
    }

    public ICollection<ProductBundleItemEntity> Items { get; set; } = new List<ProductBundleItemEntity>();
}
```

`ItemsCount`, `TotalAmount` i `BundlePrice` ostaju kolone roditelja. List handler ih već čita, zato lista ne mora raditi `Include` stavki.

---

### B3 — Cijela EF konfiguracija stavke (novi fajl)

**Fajl:** `Market.Infrastructure/Database/Configurations/Catalog/ProductBundleItemConfiguration.cs`

PDF: proizvod je `Restrict` i `WithMany()` bez kolekcije na `ProductEntity`. Stavka ne može bez roditelja, zato je prema paketu `Cascade`.

Postojeći `ProductBundleConfiguration.cs` ima namespace `...Configurations.Catelog` (slovo e). **Ne preimenuj taj fajl.** Novi config ide u ispravan namespace `Catalog`. `ApplyConfigurationsFromAssembly` pokupi oba.

Decimalna preciznost 18,2 već postoji globalno u `ConfigureConventions`. `HasPrecision` ispod je isti ugovor kao na roditelju.

```csharp
namespace Market.Infrastructure.Database.Configurations.Catalog;

public sealed class ProductBundleItemConfiguration : IEntityTypeConfiguration<ProductBundleItemEntity>
{
    public void Configure(EntityTypeBuilder<ProductBundleItemEntity> builder)
    {
        builder.ToTable("ProductBundleItems");

        builder.Property(x => x.Quantity).IsRequired();
        builder.Property(x => x.UnitPrice).HasPrecision(18, 2).IsRequired();
        builder.Property(x => x.LineAmount).HasPrecision(18, 2).IsRequired();

        builder
            .HasOne(x => x.Product)
            .WithMany()
            .HasForeignKey(x => x.ProductId)
            .OnDelete(DeleteBehavior.Restrict);

        builder
            .HasOne(x => x.ProductBundle)
            .WithMany(x => x.Items)
            .HasForeignKey(x => x.ProductBundleId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

`EntityTypeBuilder`, `DeleteBehavior` i `IEntityTypeConfiguration` dolaze iz Infrastructure `GlobalUsings`. Entitet je u Catalog namespaceu, koji je takođe globalni using.

---

### B4 — Cijeli DatabaseContext (zamijeni fajl)

**Fajl:** `Market.Infrastructure/Database/DatabaseContext.cs`

Dodat je samo `ProductBundleItems`. Ostalo je kao u starteru.

```csharp
using Market.Application.Abstractions;
using Market.Domain.Entities.Sales;

namespace Market.Infrastructure.Database;

public partial class DatabaseContext : DbContext, IAppDbContext
{
    public DbSet<ProductCategoryEntity> ProductCategories => Set<ProductCategoryEntity>();
    public DbSet<ProductEntity> Products => Set<ProductEntity>();
    public DbSet<PromotionEntity> Promotions => Set<PromotionEntity>();
    public DbSet<ProductSupplyEntity> ProductSupplies => Set<ProductSupplyEntity>();
    public DbSet<ProductBundleEntity> ProductBundles => Set<ProductBundleEntity>();
    public DbSet<ProductBundleItemEntity> ProductBundleItems => Set<ProductBundleItemEntity>();
    public DbSet<MarketUserEntity> Users => Set<MarketUserEntity>();
    public DbSet<RefreshTokenEntity> RefreshTokens => Set<RefreshTokenEntity>();

    public DbSet<OrderEntity> Orders => Set<OrderEntity>();
    public DbSet<OrderItemEntity> OrderItems => Set<OrderItemEntity>();

    private readonly TimeProvider _clock;
    public DatabaseContext(DbContextOptions<DatabaseContext> options, TimeProvider clock) : base(options)
    {
        _clock = clock;
    }
}
```

---

### B5 — Cijeli IAppDbContext (zamijeni fajl)

**Fajl:** `Market.Application/Abstractions/IAppDbContext.cs`

Bez ovog reda handler ne vidi `ctx.ProductBundleItems`. `ProductBundleItemEntity` je u Catalog namespaceu, a on je u Application `GlobalUsings`.

```csharp
using Market.Domain.Entities.Sales;

namespace Market.Application.Abstractions;

// Application layer
public interface IAppDbContext
{
    DbSet<ProductEntity> Products { get; }
    DbSet<ProductCategoryEntity> ProductCategories { get; }
    DbSet<PromotionEntity> Promotions { get; }
    DbSet<ProductSupplyEntity> ProductSupplies { get; }
    DbSet<ProductBundleEntity> ProductBundles { get; }
    DbSet<ProductBundleItemEntity> ProductBundleItems { get; }
    DbSet<MarketUserEntity> Users { get; }
    DbSet<RefreshTokenEntity> RefreshTokens { get; }

    DbSet<OrderEntity> Orders{ get; }
    DbSet<OrderItemEntity> OrderItems { get; }

    Task<int> SaveChangesAsync(CancellationToken ct);
}
```

Build mora proći prije migracije.

---

### B6 — Migracija

Package Manager Console u Visual Studiju:

- Default project: **Market.Infrastructure**
- Startup project: **Market.API**

```
Add-Migration ProductBundleItems
Update-Database
```

Ili iz foldera `rs1_backend-2025-26`:

```
dotnet ef migrations add ProductBundleItems --project Market.Infrastructure --startup-project Market.API
dotnet ef database update --project Market.Infrastructure --startup-project Market.API
```

Ako ne uradiš `Update-Database`, pokretanje API-ja samo primijeni migraciju (`MigrateAsync`). Novu migraciju aplikacija **ne pravi**.

Očekuj tabelu `ProductBundleItems` sa kolonama `ProductBundleId`, `ProductId`, `Quantity`, `UnitPrice`, `LineAmount`, plus `Id`, `IsDeleted`, `CreatedAtUtc`, `ModifiedAtUtc`.

FK na `ProductBundles` je Cascade. FK na `Products` je Restrict. **Nema** unique indeksa na `Code`.

Ako migracija `ProductBundleItems` već postoji i tabela je u bazi, ne pravi drugu.

Provjera: pokreni API. `GET /ProductBundles?paging.page=1&paging.pageSize=5` vraća prazan `items` i `totalItems: 0`. To je ispravno. U seedu nema paketa.

---

### B7 — Cijeli create command (novi fajl)

**Fajl:** `Market.Application/Modules/Catalog/ProductBundles/Commands/Create/CreateProductBundleCommand.cs`

Imena polja moraju ostati `code`, `name`, `discountPercent`, `items`, `productId`, `quantity`. ASP.NET ih pravi camelCase sam. Na command **ne** stavljaj cijene ni iznose.

```csharp
namespace Market.Application.Modules.Catalog.ProductBundles.Commands.Create;

public sealed class CreateProductBundleCommand : IRequest<int>
{
    public required string Code { get; set; }

    public required string Name { get; set; }

    public int DiscountPercent { get; set; }

    public List<CreateProductBundleItemDto> Items { get; set; } = [];
}

public sealed class CreateProductBundleItemDto
{
    public int ProductId { get; set; }

    public int Quantity { get; set; }
}
```

---

### B8 — Cijeli validator, HTTP 400 (novi fajl)

**Fajl:** `CreateProductBundleCommandValidator.cs` u istom folderu.

Ovdje idu format i rasponi. Dupla oznaka, dupli proizvod i pravilo popusta **ne idu ovdje**, jer moraju biti 409.

`pak-0001` pada (prefix je case-sensitive). `PAK-0001` prolazi ovaj validator.

```csharp
namespace Market.Application.Modules.Catalog.ProductBundles.Commands.Create;

public sealed class CreateProductBundleCommandValidator : AbstractValidator<CreateProductBundleCommand>
{
    public CreateProductBundleCommandValidator()
    {
        RuleFor(x => x.Code)
            .Cascade(CascadeMode.Stop)
            .NotEmpty().WithMessage("Oznaka je obavezna.")
            .Must(code =>
            {
                var value = code.Trim();
                return value.Length is >= 5 and <= ProductBundleEntity.Constraints.CodeMaxLength
                    && value.StartsWith("PAK-", StringComparison.Ordinal);
            })
            .WithMessage("Oznaka mora imati 5 do 20 znakova i počinjati sa PAK-.");

        RuleFor(x => x.Name)
            .Cascade(CascadeMode.Stop)
            .Must(name => !string.IsNullOrWhiteSpace(name))
                .WithMessage("Naziv je obavezan.")
            .Must(name => name!.Trim().Length <= ProductBundleEntity.Constraints.NameMaxLength)
                .WithMessage("Naziv smije imati najviše 200 znakova.");

        RuleFor(x => x.DiscountPercent)
            .InclusiveBetween(
                ProductBundleEntity.Constraints.DiscountPercentMin,
                ProductBundleEntity.Constraints.DiscountPercentMax)
            .WithMessage("Popust mora biti cijeli broj od 0 do 50.");

        RuleFor(x => x.Items)
            .NotNull()
            .Must(items => items != null && items.Count >= ProductBundleEntity.Constraints.ItemsMin)
            .WithMessage("Paket mora imati najmanje dvije stavke.");

        When(x => x.Items != null, () =>
        {
            RuleForEach(x => x.Items).ChildRules(item =>
            {
                item.RuleFor(i => i.ProductId)
                    .GreaterThan(0)
                    .WithMessage("Proizvod je obavezan.");

                item.RuleFor(i => i.Quantity)
                    .InclusiveBetween(
                        ProductBundleEntity.Constraints.QuantityMin,
                        ProductBundleEntity.Constraints.QuantityMax)
                    .WithMessage("Količina mora biti cijeli broj od 1 do 100.");
            });
        });
    }
}
```

`AbstractValidator`, `RuleFor` i `ProductBundleEntity` su vidljivi preko `GlobalUsings`. Validator se registruje sam. Ne diraš `Program.cs`.

---

### B9 — Cijeli handler (novi fajl)

**Fajl:** `CreateProductBundleCommandHandler.cs` u istom folderu.

Redoslijed je bitan. Sve provjere su **prije** `Add`. Jedan `SaveChangesAsync` na kraju. Ako bilo šta padne, u bazi nema ni roditelja ni stavki.

`CreatedAtUtc` ne postavljaš ručno. `SaveChangesAsync` zove `ApplyAuditAndSoftDelete`, a za `EntityState.Added` upisuje serversko `UtcNow`. To je „serversko UTC sada“ iz PDF-a.

`/ 100m` mora imati sufiks `m`. Bez njega je cjelobrojno dijeljenje i cijena paketa ispadne pogrešna.

```csharp
using FluentValidation.Results;

namespace Market.Application.Modules.Catalog.ProductBundles.Commands.Create;

public sealed class CreateProductBundleCommandHandler(IAppDbContext ctx)
    : IRequestHandler<CreateProductBundleCommand, int>
{
    public async Task<int> Handle(CreateProductBundleCommand request, CancellationToken ct)
    {
        var code = request.Code.Trim();
        var name = request.Name.Trim();

        var codeExists = await ctx.ProductBundles.AnyAsync(
            x => x.Code.ToLower() == code.ToLower(),
            ct);

        if (codeExists)
            throw new MarketConflictException("Oznaka paketa već postoji.");

        var productIds = request.Items.Select(i => i.ProductId).ToList();
        if (productIds.Count != productIds.Distinct().Count())
            throw new MarketConflictException("Isti proizvod se ne smije pojaviti više puta u paketu.");

        if (request.DiscountPercent > 20 && request.Items.Count < 3)
        {
            throw new MarketConflictException(
                "Popust veći od 20 % zahtijeva najmanje tri stavke.");
        }

        var products = await ctx.Products
            .Where(p => productIds.Contains(p.Id))
            .ToListAsync(ct);

        var productsMap = products.ToDictionary(p => p.Id);

        foreach (var item in request.Items)
        {
            if (!productsMap.ContainsKey(item.ProductId))
            {
                throw new ValidationException(new[]
                {
                    new ValidationFailure(
                        nameof(item.ProductId),
                        $"Proizvod {item.ProductId} ne postoji ili je obrisan.")
                });
            }
        }

        var bundle = new ProductBundleEntity
        {
            Code = code,
            Name = name,
            DiscountPercent = request.DiscountPercent,
            ItemsCount = 0,
            TotalAmount = 0m,
            BundlePrice = 0m
        };

        ctx.ProductBundles.Add(bundle);

        decimal total = 0m;
        foreach (var item in request.Items)
        {
            var product = productsMap[item.ProductId];
            var unitPrice = product.Price;
            var lineAmount = Math.Round(
                item.Quantity * unitPrice,
                2,
                MidpointRounding.AwayFromZero);

            ctx.ProductBundleItems.Add(new ProductBundleItemEntity
            {
                ProductBundle = bundle,
                ProductId = product.Id,
                Quantity = item.Quantity,
                UnitPrice = unitPrice,
                LineAmount = lineAmount
            });

            total += lineAmount;
        }

        bundle.ItemsCount = request.Items.Count;
        bundle.TotalAmount = total;
        bundle.BundlePrice = Math.Round(
            total * (100 - request.DiscountPercent) / 100m,
            2,
            MidpointRounding.AwayFromZero);

        await ctx.SaveChangesAsync(ct);
        return bundle.Id;
    }
}
```

Zašto `ProductBundle = bundle`, a ne `ProductBundleId`: roditelj još nema Id. EF upiše FK kad sačuva.

Zašto `ValidationException` sa `ValidationFailure`, a ne `new ValidationException("tekst")`: handler grešaka za 400 čita listu `Errors`. String konstruktor ostavi tu listu praznu i toast pokaže samo `Validation failed:`.

Zašto `> 20`, a ne `>= 20`: popust od tačno 20 % sa dvije stavke je dozvoljen.

Globalni filter već skida obrisane proizvode i obrisane pakete. Ne zovi `IgnoreQueryFilters`.

Ne diraj `product.StockQuantity` ni `product.Price`. `UnitPrice` je kopija cijene.

---

### B10 — Cijeli kontroler (zamijeni fajl)

**Fajl:** `Market.API/Controllers/ProductBundlesController.cs`

GET ostaje. Dodaje se samo POST. Nema GetById, zato `CreatedAtAction` pokazuje na `List`. Body odgovora je novi Id (broj).

```csharp
using Market.Application.Modules.Catalog.ProductBundles.Commands.Create;
using Market.Application.Modules.Catalog.ProductBundles.Queries.List;

namespace Market.API.Controllers;

[ApiController]
[Route("[controller]")]
[Authorize(Policy = "Staff")]
public sealed class ProductBundlesController(ISender sender) : ControllerBase
{
    [HttpGet]
    public Task<PageResult<ListProductBundlesQueryDto>> List(
        [FromQuery] ListProductBundlesQuery query,
        CancellationToken ct) => sender.Send(query, ct);

    [HttpPost]
    public async Task<ActionResult<int>> Create(
        CreateProductBundleCommand command,
        CancellationToken ct)
    {
        var id = await sender.Send(command, ct);
        return CreatedAtAction(nameof(List), new { id }, id);
    }
}
```

`[ApiController]`, `[Authorize]`, `ISender` i `PageResult` već dolaze iz `Market.API/GlobalUsings.cs`.

### Provjera backenda u Swaggeru — prije frontenda

1. Uloguj se (`POST /api/auth/login`) i Authorize.
2. `GET /ExamProducts/lookup` i zapiši Id Tastature, Monitora i Miša. Nisu uvijek 1, 2 i 3.
3. `POST /ProductBundles`:

```json
{
  "code": "PAK-0001",
  "name": "Paket za kancelariju",
  "discountPercent": 25,
  "items": [
    { "productId": 0, "quantity": 3 },
    { "productId": 0, "quantity": 2 },
    { "productId": 0, "quantity": 4 }
  ]
}
```

Stavi prave Id-eve. Odgovor je broj (novi Id), status 201.

4. `GET /ProductBundles?paging.page=1&paging.pageSize=5` mora vratiti jedan red: `itemsCount` 3, `totalAmount` 400, `bundlePrice` 300, `discountPercent` 25.
5. U SSMS: jedan red u `ProductBundles`, tri reda u `ProductBundleItems`, `UnitPrice` 20, 150 i 10. `Products.StockQuantity` i `Price` isti kao prije.
6. Ponovi isti `code` → 409, i dalje jedan paket.
7. Dva ista `productId` → 409, broj redova se ne poveća.
8. `"discountPercent": 25` i tačno dvije stavke → 409.
9. `"discountPercent": 20` i dvije stavke → prolazi.
10. `"code": "pak-0099"` → 400.
11. `"productId": 99999` → 400, ne 500.

Dok ovo ne radi, ne prelazi na frontend.

### Šta ne diraš na backendu

Ovaj handler već postoji i već sortira i paginira. **Ne mijenjaj ga.**

`Market.Application/Modules/Catalog/ProductBundles/Queries/List/ListProductBundlesQueryHandler.cs`

---

## 7. Frontend — kompletni fajlovi

Rute već postoje: `/admin/product-bundles` i `/admin/product-bundles/add`. Komponente su već u `AdminModule`. Ne generišeš nove i ne diraš routing.

Modeli u `product-bundles-api.models.ts` su već tačni (`code`, `name`, `discountPercent`, `items`). **Taj fajl ne mijenjaj.**

---

### F1 — Cijeli API servis (zamijeni fajl)

**Fajl:** `rs1-frontend-2025-26/src/app/api-services/product-bundles/product-bundles-api.service.ts`

`list()` ostaje. Dodata je samo `create`. Toast ne ide u servis.

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { buildHttpParams } from '../../core/models/build-http-params';
import {
  CreateProductBundleRequest,
  ListProductBundlesRequest,
  ListProductBundlesResponse,
} from './product-bundles-api.models';

@Injectable({ providedIn: 'root' })
export class ProductBundlesApiService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = `${environment.apiUrl}/ProductBundles`;

  list(request: ListProductBundlesRequest): Observable<ListProductBundlesResponse> {
    return this.http.get<ListProductBundlesResponse>(this.baseUrl, {
      params: buildHttpParams(request as any),
    });
  }

  create(payload: CreateProductBundleRequest): Observable<number> {
    return this.http.post<number>(this.baseUrl, payload);
  }
}
```

---

### F2 — Cijeli HTML liste (zamijeni fajl)

**Fajl:** `src/app/modules/admin/catalogs/product-bundles/product-bundles.component.html`

Kolone i pipe-ovi ostaju. Povezan je samo paginator. Nema filtera i nema dugmadi u redu.

```html
<section class="exam-page">
  <header>
    <div>
      <h1>Paketi proizvoda</h1>
      <p>Kombinacije proizvoda koje se prodaju zajedno uz popust</p>
    </div>
    <button mat-flat-button color="primary" (click)="add()"><mat-icon>add</mat-icon>Novi paket</button>
  </header>
  <div class="table-wrap">
    <div class="loading" *ngIf="isLoading">Učitavanje...</div>
    <table mat-table [dataSource]="rows">
      <ng-container matColumnDef="code">
        <th mat-header-cell *matHeaderCellDef>Oznaka</th>
        <td mat-cell *matCellDef="let row"><strong>{{ row.code }}</strong></td>
      </ng-container>
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef>Naziv paketa</th>
        <td mat-cell *matCellDef="let row">{{ row.name }}</td>
      </ng-container>
      <ng-container matColumnDef="createdAtUtc">
        <th mat-header-cell *matHeaderCellDef>Datum kreiranja</th>
        <td mat-cell *matCellDef="let row">{{ row.createdAtUtc | date: 'dd.MM.yyyy' : 'UTC' }}</td>
      </ng-container>
      <ng-container matColumnDef="itemsCount">
        <th mat-header-cell *matHeaderCellDef>Broj stavki</th>
        <td mat-cell *matCellDef="let row">{{ row.itemsCount }}</td>
      </ng-container>
      <ng-container matColumnDef="totalAmount">
        <th mat-header-cell *matHeaderCellDef>Ukupno bez popusta</th>
        <td mat-cell *matCellDef="let row">{{ row.totalAmount | number: '1.2-2' }} KM</td>
      </ng-container>
      <ng-container matColumnDef="discountPercent">
        <th mat-header-cell *matHeaderCellDef>Popust</th>
        <td mat-cell *matCellDef="let row">{{ row.discountPercent }} %</td>
      </ng-container>
      <ng-container matColumnDef="bundlePrice">
        <th mat-header-cell *matHeaderCellDef>Cijena paketa</th>
        <td mat-cell *matCellDef="let row">
          <strong>{{ row.bundlePrice | number: '1.2-2' }} KM</strong>
        </td>
      </ng-container>
      <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
      <tr mat-row *matRowDef="let row; columns: displayedColumns"></tr>
      <tr class="mat-row" *matNoDataRow>
        <td class="mat-cell empty" [attr.colspan]="displayedColumns.length">
          Još nema snimljenih paketa.
        </td>
      </tr>
    </table>
    <mat-paginator
      [length]="totalItems"
      [pageIndex]="page - 1"
      [pageSize]="pageSize"
      [pageSizeOptions]="[5, 10]"
      (page)="pageChanged($event)">
    </mat-paginator>
  </div>
</section>
```

`page` u komponenti je 1, 2, 3… kao backend. Paginator broji od 0, zato je `page - 1`.

---

### F3 — Cijeli TypeScript liste (zamijeni fajl)

**Fajl:** `product-bundles.component.ts`

DEMO redovi se brišu. Prazan odgovor samo očisti tabelu. Tekst „Još nema snimljenih paketa.“ već je u HTML-u. Na praznu listu **ne** bacaš toast.

```ts
import { Component, inject, OnInit } from '@angular/core';
import { PageEvent } from '@angular/material/paginator';
import { Router } from '@angular/router';
import { ProductBundlesApiService } from '../../../../api-services/product-bundles/product-bundles-api.service';
import {
  ListProductBundlesQueryDto,
  ListProductBundlesRequest,
} from '../../../../api-services/product-bundles/product-bundles-api.models';
import { getErrorMessage } from '../../../../core/interceptors/error-logging-interceptor.service';
import { ToasterService } from '../../../../core/services/toaster.service';

@Component({
  selector: 'app-product-bundles',
  standalone: false,
  templateUrl: './product-bundles.component.html',
  styleUrl: './product-bundles.component.scss',
})
export class ProductBundlesComponent implements OnInit {
  private readonly api = inject(ProductBundlesApiService);
  private readonly router = inject(Router);
  private readonly toaster = inject(ToasterService);

  readonly displayedColumns = [
    'code',
    'name',
    'createdAtUtc',
    'itemsCount',
    'totalAmount',
    'discountPercent',
    'bundlePrice',
  ];

  rows: ListProductBundlesQueryDto[] = [];
  totalItems = 0;
  isLoading = false;
  page = 1;
  pageSize = 5;

  ngOnInit(): void {
    this.load();
  }

  pageChanged(event: PageEvent): void {
    this.page = event.pageIndex + 1;
    this.pageSize = event.pageSize;
    this.load();
  }

  add(): void {
    this.router.navigate(['/admin/product-bundles/add']);
  }

  private load(): void {
    const request = new ListProductBundlesRequest();
    request.paging.page = this.page;
    request.paging.pageSize = this.pageSize;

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

Provjera: poslije Swagger POST-a, lista pokazuje taj paket, ne `DEMO-0001`. Ako imaš 6 paketa, prva strana ima 5, druga 1. Najnoviji je prvi.

---

### F4 — Cijeli HTML forme (zamijeni fajl)

**Fajl:** `product-bundle-add/product-bundle-add.component.html`

Raspored je isti kao kostur. Dodate su poruke uz polja, tri poruke forme i disabled Sačuvaj. Klasa `form-error` već postoji u scss-u.

```html
<section class="form-page">
  <header>
    <button mat-icon-button title="Nazad" (click)="cancel()"><mat-icon>arrow_back</mat-icon></button>
    <div>
      <h1>Novi paket</h1>
      <p>Unesite podatke paketa i proizvode koji ulaze u njega</p>
    </div>
  </header>
  <form [formGroup]="form" (ngSubmit)="save()">
    <div class="master">
      <mat-form-field appearance="outline">
        <mat-label>Oznaka paketa</mat-label>
        <input matInput formControlName="code" placeholder="PAK-0001" />
        <mat-hint>5-20 znakova, prefiks PAK-</mat-hint>
        <mat-error>{{ errorText('code') }}</mat-error>
      </mat-form-field>
      <mat-form-field appearance="outline">
        <mat-label>Naziv paketa</mat-label>
        <input matInput formControlName="name" placeholder="Paket za kancelariju" />
        <mat-error>{{ errorText('name') }}</mat-error>
      </mat-form-field>
      <mat-form-field appearance="outline">
        <mat-label>Popust (%)</mat-label>
        <input matInput type="number" step="1" formControlName="discountPercent" />
        <mat-hint>Cijeli broj od 0 do 50</mat-hint>
        <mat-error>{{ errorText('discountPercent') }}</mat-error>
      </mat-form-field>
    </div>

    <div class="items-header">
      <div>
        <h2>Stavke paketa</h2>
        <span>{{ items.length }} {{ items.length === 1 ? 'stavka' : 'stavki' }}</span>
      </div>
      <button mat-stroked-button type="button" (click)="addItem()">
        <mat-icon>add</mat-icon>Dodaj stavku
      </button>
    </div>
    <div class="column-head">
      <span></span><span>Proizvod</span><span>Jedinična cijena</span><span>Količina</span
      ><span>Iznos stavke</span><span></span>
    </div>
    <div class="items" formArrayName="items">
      @for (item of items.controls; track item; let i = $index) {
        <div class="item-row" [formGroupName]="i">
          <span class="index">{{ i + 1 }}.</span>
          <mat-form-field appearance="outline">
            <mat-label>Proizvod</mat-label>
            <mat-select formControlName="productId">
              @for (product of products; track product.id) {
                <mat-option [value]="product.id">{{ product.name }}</mat-option>
              }
            </mat-select>
            <mat-error>{{ itemError(i, 'productId') }}</mat-error>
          </mat-form-field>
          <div class="readonly">
            {{ productFor(i) ? (productFor(i)!.price | number: '1.2-2') + ' KM' : '-' }}
          </div>
          <mat-form-field appearance="outline">
            <mat-label>Količina</mat-label>
            <input matInput type="number" step="1" formControlName="quantity" />
            <mat-error>{{ itemError(i, 'quantity') }}</mat-error>
          </mat-form-field>
          <div class="readonly amount">
            {{ lineAmountFor(i) === null ? '-' : (lineAmountFor(i)! | number: '1.2-2') + ' KM' }}
          </div>
          <button mat-icon-button type="button" title="Ukloni" (click)="removeItem(i)">
            <mat-icon>delete</mat-icon>
          </button>
        </div>
      }
    </div>

    @if (form.hasError('minItems')) {
      <div class="form-error">
        <mat-icon>error</mat-icon>
        Paket mora imati najmanje dvije stavke.
      </div>
    }
    @if (form.hasError('duplicateProducts')) {
      <div class="form-error">
        <mat-icon>error</mat-icon>
        Isti proizvod se ne smije pojaviti više puta.
      </div>
    }
    @if (form.hasError('discountNeedsThree')) {
      <div class="form-error">
        <mat-icon>error</mat-icon>
        Popust veći od 20 % zahtijeva najmanje tri stavke.
      </div>
    }

    <div class="summary">
      <div>
        <span>Ukupno bez popusta</span
        ><strong>{{ totalAmount() === null ? '-' : (totalAmount()! | number: '1.2-2') + ' KM' }}</strong>
      </div>
      <div class="final">
        <span>Cijena paketa</span
        ><strong>{{ bundlePrice() === null ? '-' : (bundlePrice()! | number: '1.2-2') + ' KM' }}</strong>
      </div>
    </div>
    <div class="actions">
      <button mat-button type="button" (click)="cancel()">Odustani</button>
      <button
        mat-flat-button
        color="primary"
        type="submit"
        [disabled]="form.invalid || isSaving">
        <mat-icon>save</mat-icon>Sačuvaj paket
      </button>
    </div>
  </form>
</section>
```

Uklanjanje reda nema modal. Dugme Dodaj stavku i Ukloni imaju `type="button"` da ne pošalju formu.

---

### F5 — Cijeli TypeScript forme (zamijeni fajl)

**Fajl:** `product-bundle-add/product-bundle-add.component.ts`

Ovo je jedan fajl: klasa i validatori ispod nje. Ne pravi drugi fajl za validatore i ne lijepi ih dvaput.

Reset količine:

- `previousId` kreće od `null`.
- Prvi odabir (`null` → proizvod) ne briše količinu. Možeš prvo ukucati količinu, pa proizvod.
- Isti Id ponovo ne briše količinu.
- Drugi proizvod briše količinu samo tog reda.
- `emitEvent: false` je obavezan. Bez njega `updateValueAndValidity` iz `valueChanges` zna zavrtiti beskonačnu petlju i stranica se zamrzne.

Pregled iznosa je samo prikaz. U POST idu `productId` i `quantity`, ne cijena. Lista poslije snimanja pokazuje backend iznose.

```ts
import { Component, inject, OnInit } from '@angular/core';
import {
  AbstractControl,
  FormArray,
  FormBuilder,
  FormGroup,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { Router } from '@angular/router';
import { ExamProductLookupItem } from '../../../../../api-services/exam-products/exam-products-api.models';
import { ExamProductsApiService } from '../../../../../api-services/exam-products/exam-products-api.service';
import { ProductBundlesApiService } from '../../../../../api-services/product-bundles/product-bundles-api.service';
import { getErrorMessage } from '../../../../../core/interceptors/error-logging-interceptor.service';
import { ToasterService } from '../../../../../core/services/toaster.service';

@Component({
  selector: 'app-product-bundle-add',
  standalone: false,
  templateUrl: './product-bundle-add.component.html',
  styleUrl: './product-bundle-add.component.scss',
})
export class ProductBundleAddComponent implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly productsApi = inject(ExamProductsApiService);
  private readonly api = inject(ProductBundlesApiService);
  private readonly router = inject(Router);
  private readonly toaster = inject(ToasterService);

  products: ExamProductLookupItem[] = [];
  isSaving = false;

  readonly form = this.fb.group(
    {
      code: ['', [bundleCodeValidator]],
      name: ['', [bundleNameValidator]],
      discountPercent: [0 as number | null, [discountValidator]],
      items: this.fb.array<FormGroup>([]),
    },
    {
      validators: [minItemsValidator, duplicateProductsValidator, discountNeedsThreeItems],
    },
  );

  constructor() {
    this.addItem();
    this.addItem();
  }

  ngOnInit(): void {
    this.productsApi.lookup().subscribe({
      next: (items) => (this.products = items),
      error: (err) => this.toaster.error(getErrorMessage(err)),
    });
  }

  get items(): FormArray<FormGroup> {
    return this.form.controls.items;
  }

  addItem(): void {
    const group = this.fb.group({
      productId: [null as number | null, [Validators.required]],
      quantity: [null as number | null, [integerQuantityValidator]],
    });

    let previousId: number | null = null;
    group.controls.productId.valueChanges.subscribe((id) => {
      if (previousId != null && id !== previousId) {
        group.controls.quantity.reset(null, { emitEvent: false });
      }
      previousId = id;
      this.form.updateValueAndValidity({ emitEvent: false });
    });

    this.items.push(group);
    this.form.updateValueAndValidity({ emitEvent: false });
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
    this.form.updateValueAndValidity({ emitEvent: false });
  }

  productFor(index: number): ExamProductLookupItem | undefined {
    const id = this.items.at(index).controls['productId'].value;
    return this.products.find((product) => product.id === id);
  }

  lineAmountFor(index: number): number | null {
    const product = this.productFor(index);
    const quantity = this.items.at(index).controls['quantity'].value;
    if (!product || quantity === null || quantity === undefined || quantity === '') {
      return null;
    }
    const parsed = Number(quantity);
    if (!Number.isInteger(parsed) || parsed < 1 || parsed > 100) {
      return null;
    }
    return round2(product.price * parsed);
  }

  totalAmount(): number | null {
    if (this.items.length === 0) {
      return null;
    }
    let sum = 0;
    for (let i = 0; i < this.items.length; i++) {
      const line = this.lineAmountFor(i);
      if (line === null) {
        return null;
      }
      sum += line;
    }
    return round2(sum);
  }

  bundlePrice(): number | null {
    const total = this.totalAmount();
    const raw = this.form.controls.discountPercent.value;
    if (total === null || raw === null || raw === undefined) {
      return null;
    }
    const discount = Number(raw);
    if (!Number.isInteger(discount) || discount < 0 || discount > 50) {
      return null;
    }
    return round2((total * (100 - discount)) / 100);
  }

  cancel(): void {
    this.router.navigate(['/admin/product-bundles']);
  }

  save(): void {
    if (this.form.invalid || this.isSaving) {
      this.form.markAllAsTouched();
      this.items.controls.forEach((group) => group.markAllAsTouched());
      return;
    }

    this.isSaving = true;
    this.api.create({
      code: String(this.form.controls.code.value ?? '').trim(),
      name: String(this.form.controls.name.value ?? '').trim(),
      discountPercent: Number(this.form.controls.discountPercent.value),
      items: this.items.controls.map((group) => ({
        productId: Number(group.controls['productId'].value),
        quantity: Number(group.controls['quantity'].value),
      })),
    }).subscribe({
      next: () => {
        this.isSaving = false;
        this.toaster.success('Paket je snimljen.');
        this.router.navigate(['/admin/product-bundles']);
      },
      error: (err) => {
        this.isSaving = false;
        this.toaster.error(getErrorMessage(err));
      },
    });
  }

  errorText(name: 'code' | 'name' | 'discountPercent'): string {
    const control = this.form.get(name);
    if (!control || !control.errors) {
      return '';
    }
    if (control.errors['required']) return 'Polje je obavezno.';
    if (control.errors['length']) return 'Oznaka mora imati 5 do 20 znakova.';
    if (control.errors['prefix']) return 'Oznaka mora počinjati sa PAK-.';
    if (control.errors['maxlength']) return 'Naziv smije imati najviše 200 znakova.';
    if (control.errors['integer'] || control.errors['range']) {
      return 'Popust mora biti cijeli broj od 0 do 50.';
    }
    return 'Neispravna vrijednost.';
  }

  itemError(index: number, name: 'productId' | 'quantity'): string {
    const control = this.items.at(index).get(name);
    if (!control || !control.errors) {
      return '';
    }
    if (name === 'quantity') return 'Količina mora biti cijeli broj od 1 do 100.';
    return 'Proizvod je obavezan.';
  }
}

function round2(value: number): number {
  return Math.round((value + Number.EPSILON) * 100) / 100;
}

function bundleCodeValidator(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value ?? '').trim();
  if (!value) return { required: true };
  if (value.length < 5 || value.length > 20) return { length: true };
  if (!value.startsWith('PAK-')) return { prefix: true };
  return null;
}

function bundleNameValidator(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value ?? '').trim();
  if (!value) return { required: true };
  if (value.length > 200) return { maxlength: true };
  return null;
}

function discountValidator(control: AbstractControl): ValidationErrors | null {
  const raw = control.value;
  if (raw === null || raw === undefined || raw === '') return { required: true };
  const value = Number(raw);
  if (!Number.isInteger(value)) return { integer: true };
  if (value < 0 || value > 50) return { range: true };
  return null;
}

function integerQuantityValidator(control: AbstractControl): ValidationErrors | null {
  const raw = control.value;
  if (raw === null || raw === undefined || raw === '') return { required: true };
  const value = Number(raw);
  if (!Number.isInteger(value)) return { integer: true };
  if (value < 1 || value > 100) return { range: true };
  return null;
}

function minItemsValidator(control: AbstractControl): ValidationErrors | null {
  const items = control.get('items') as FormArray | null;
  if (!items || items.length < 2) return { minItems: true };
  return null;
}

function duplicateProductsValidator(control: AbstractControl): ValidationErrors | null {
  const items = control.get('items') as FormArray | null;
  if (!items) return null;
  const ids = items.controls
    .map((group) => group.get('productId')?.value)
    .filter((id): id is number => id != null && id !== '');
  if (ids.length !== new Set(ids).size) return { duplicateProducts: true };
  return null;
}

function discountNeedsThreeItems(control: AbstractControl): ValidationErrors | null {
  const items = control.get('items') as FormArray | null;
  const discount = Number(control.get('discountPercent')?.value);
  if (!items || !Number.isInteger(discount)) return null;
  if (discount > 20 && items.length < 3) return { discountNeedsThree: true };
  return null;
}
```

`getErrorMessage` čita `error.error.message`. Interceptor samo loguje. Toast uspjeha i greške ide iz `save()`.

Poslije 409 ne zovi `this.form.reset()`. Unosi moraju ostati. `isSaving = false` u `error` ponovo uključuje Sačuvaj.

---

## 8. Kako testirati

Proizvodi iz seeda. Zaliha se ne gleda. Slušalice imaju zalihu 0 i paket za njih i dalje prolazi.

| Naziv | Cijena |
|-------|--------|
| Tastatura | 20.00 |
| Mis | 10.00 |
| Monitor | 150.00 |
| USB memorija | 12.50 |
| Slusalice | 50.00 |
| Web kamera | 40.00 |
| USB kabl | 5.00 |
| Adapter | 8.00 |

### Forma, primjer 400 / 300

1. Otvori Novi paket. Dva prazna reda. Ukupno je `-`. Sačuvaj je sivo.
2. Tastatura, količina 3 → iznos 60,00. Drugi red prazan → ukupno i dalje `-`.
3. Monitor × 2 i Mis × 4, popust 25. Ukupno 400,00. Cijena paketa 300,00.
4. Oznaka `PAK-0002`, naziv `Paket za kancelariju`, snimi.
5. Lista: 3 stavke, 400,00 KM, 25 %, 300,00 KM, današnji datum. Brojevi su iz API-ja, ne iz forme.

### Reset količine

1. U prazan red prvo ukucaj 4, pa odaberi Mis. Količina **ostaje** 4.
2. Promijeni Mis u Monitor. Količina tog reda se briše. Drugi redovi i zaglavlje ostaju.
3. Ponovo odaberi Monitor. Količina koju si u međuvremenu ukucala ostaje.

### Greške forme

| Šta uradiš | Šta vidiš |
|------------|-----------|
| `pak-0001` | poruka da oznaka mora počinjati sa `PAK-`, Sačuvaj sivo |
| obrišeš red dok ne ostane jedan | „najmanje dvije stavke“, bez modala |
| isti proizvod u dva reda | „ne smije pojaviti više puta“, količine se ne saberu |
| popust 25 i tačno dva reda | „zahtijeva najmanje tri stavke“, Sačuvaj sivo |
| popust 20 i dva kompletna reda | Sačuvaj smije biti uključen |
| količina 101 ili 1.5 | poruka uz količinu, iznos reda je `-` |
| popust 51 | poruka uz popust |

### Greške backenda

Namjerno snimi drugi paket sa oznakom koja već postoji (`PAK-0001`). Toast mora biti rečenica sa backenda („Oznaka paketa već postoji.“), ne generički „Conflict“. Forma ostaje popunjena i Sačuvaj se opet može kliknuti.

### Paginacija

Snimi šest paketa. Strana 1 ima pet, strana 2 jedan. `length` paginatora je ukupan broj, ne broj redova na stranici.

---

## 9. Najčešće greške

| Simptom | Uzrok |
|---------|--------|
| I dalje piše DEMO-0001 | nisi zamijenila `rows` i `load()` |
| Prazna lista baci toast | `next` tretiraš kao grešku kad je `items` prazan |
| Stranica 2 prazna iako ima 6 | šalješ `pageIndex` (0) umjesto `pageIndex + 1` |
| 500 na POST | nema tabele ili nema `DbSet` na oba mjesta |
| 500 FK | nisi provjerila proizvod prije `SaveChanges` |
| Stavke se ne upišu | `Add` samo na roditelju, bez `ProductBundleItems.Add` |
| Cijena paketa 3 umjesto 300 | napisala si `/ 100` umjesto `/ 100m` |
| `pak-0001` prođe | prefix mora biti `StartsWith("PAK-")`, ordinal, bez `ToLower` |
| `PAK-0001` i `pak-0001` oba prođu kao dva paketa | unique mora `Trim` + `ToLower` |
| Popust 20 sa dvije stavke pada | uslov je `> 20`, ne `>= 20` |
| Dupli proizvod se spoji u jedan red | zabranjeno; 409 i ništa u bazi |
| Prvi izbor proizvoda obriše količinu | reset radiš i kad je stari Id `null` |
| Stranica se zamrzne na odabir proizvoda | `updateValueAndValidity()` bez `{ emitEvent: false }` |
| U bazi je cijena sa frontenda | `unitPrice` je na commandu |
| Zaliha se smanjila | dirala si `StockQuantity` |
| Toast je „Conflict“ ili „Validation failed:“ | nisi `getErrorMessage`, ili `new ValidationException("tekst")` |
| Poslije greške Sačuvaj ostane sivo | u `error` nisi vratila `isSaving = false` |
| Druga migracija se ne može primijeniti | već postoji `ProductBundleItems`; ne pravi novu |

---

## 10. Checklista

### Backend

- [ ] `ProductBundleItemEntity` i `Items` na roditelju
- [ ] Restrict na proizvod, Cascade na paket, `WithMany()`
- [ ] `DbSet` u contextu i u `IAppDbContext`
- [ ] jedna migracija, tabela `ProductBundleItems` postoji
- [ ] POST vraća Id
- [ ] body nema cijene ni iznose
- [ ] `UnitPrice = Product.Price`
- [ ] `LineAmount`, `TotalAmount`, `BundlePrice` preko `MidpointRounding.AwayFromZero`
- [ ] `ItemsCount` je broj stavki
- [ ] `CreatedAtUtc` piše interceptor, ne klijent
- [ ] unique oznaka je 409
- [ ] dupli proizvod je 409 i ništa nije snimljeno
- [ ] popust veći od 20 sa manje od 3 stavke je 409
- [ ] manje od 2 stavke, loš prefix i količina van 1–100 su 400
- [ ] nepostojeći proizvod je 400
- [ ] jedan `SaveChangesAsync` poslije svih provjera
- [ ] zaliha i prodajna cijena proizvoda iste kao prije
- [ ] list handler nedirnut

### Frontend

- [ ] nema DEMO redova
- [ ] prazna lista nije toast
- [ ] paginator 5 i 10, total sa backenda
- [ ] dvije početne stavke
- [ ] lookup puni dropdown
- [ ] nepotpun red je `-`
- [ ] ukupno i cijena paketa samo kad su svi redovi kompletni
- [ ] prvi izbor i isti Id ne brišu količinu
- [ ] promjena proizvoda briše samo taj red
- [ ] poruke: `PAK-`, naziv, popust, min 2, duplikat, popust > 20, količina
- [ ] Sačuvaj disabled dok je forma neispravna ili `isSaving`
- [ ] POST šalje samo code, name, discountPercent, productId, quantity
- [ ] uspjeh: toast i lista
- [ ] greška: toast, unosi ostaju, dugme se vrati
- [ ] nema edita, brisanja ni modala
