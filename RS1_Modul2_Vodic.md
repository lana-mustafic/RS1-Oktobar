# RS1 — Modul 2 — Vodič (19.10.2026.)

> **Cilj ovog dokumenta:** Da možeš drugi modul doslovno pratiti korak po korak.
> **Pravilo:** Prvo pročitaj šta starter već ima, zatim dopuni. Uzorak za 1:N je `Order` + `OrderItem`.
> **Izvor:** PDF `RS1-ispit-2026-10-19-starter-projekat-II-modul.pdf` + starter projekat.
> **Mjerodavan je tekst zadatka**, ne slike u PDF-u.
> **Ovaj vodič je samostalan** — ne trebaš imati urađen Modul 1 da radiš pakete.

---

## Sadržaj

1. [Šta se traži](#1-šta-se-traži)
2. [Šta ovaj vodič NIJE](#2-šta-ovaj-vodič-nije)
3. [Razlika između Modula 1 i Modula 2](#3-razlika-između-modula-1-i-modula-2)
4. [Priprema okruženja na ispitu](#4-priprema-okruženja-na-ispitu)
5. [Šta starter već ima, a šta ti moraš napraviti](#5-šta-starter-već-ima-a-šta-ti-moraš-napraviti)
6. [Pregled arhitekture](#6-pregled-arhitekture)
7. [Mapa pojmova](#7-mapa-pojmova)
8. [Kako čitati ovaj zadatak](#8-kako-čitati-ovaj-zadatak)
9. [Bodovna tabela](#9-bodovna-tabela)
10. [Backend — korak po korak](#10-backend--korak-po-korak)
11. [Frontend — korak po korak](#11-frontend--korak-po-korak)
12. [Vizuelni tok rješenja](#12-vizuelni-tok-rješenja)
13. [Kako testirati](#13-kako-testirati)
14. [Najčešće greške i debug](#14-najčešće-greške-i-debug)
15. [Završna checklista prije predaje](#15-završna-checklist-prije-predaje)
16. [Kako razmišljati na ispitu](#16-kako-razmišljati-na-ispitu)
17. [Rječnik pojmova](#17-rječnik-pojmova)

---

## 1. Šta se traži

Na ispitu iz **Razvoja softvera I** od **19.10.2026.**, **Modul 2** su **Paketi proizvoda**.

U sidebaru: **„Modul 2 — Paketi proizvoda“** → `/admin/product-bundles`.

Paket je ponuda u kojoj se **više proizvoda prodaje zajedno**, uz popust na ukupnu cijenu. Jedan paket ima:

- **Zaglavlje (master):** oznaka, naziv, popust
- **Stavke (detail):** više redova proizvoda

To je **master-detail**, nije klasičan CRUD.

### Šta korisnik radi

1. Vidi **listu** paketa (paginacija). Na početku je lista **prazna** — to je OK, seed nema paketa.
2. Klikne **Novi paket**.
3. Unese zaglavlje + najmanje dvije stavke.
4. Sačuva. Sistem snimi **roditelja i djecu zajedno**, izračuna iznose na backendu, vrati se na listu.

**Nema** uređivanja paketa. **Nema** brisanja paketa. **Nema** modala. Uklanjanje reda iz forme nije brisanje iz baze.

### Master-detail jednom rečenicom

Jedan `ProductBundleEntity` ima više `ProductBundleItemEntity`. U Angularu to je `FormGroup` + `FormArray`. U bazi relacija **1:N**. Jedan `POST /ProductBundles` šalje cijeli dokument.

### Obavezna pravila (crveni okvir)

- Backend: **CQRS**
- Frontend: **Reactive Forms** (ovdje i `FormArray`)
- **Toast** za uspjeh i grešku
- **Paginacija** na listi
- II modul **nema** delete ni potvrdni modal
- Ne troši vrijeme na dizajn
- **Ne mijenjaj** `Product.Price` ni `Product.StockQuantity`
- Paket **ne mijenja zalihu**
- Ne koristi narudžbe ni plaćanja

### Obavezne rute (imena se ne smiju mijenjati)

```
GET  /ProductBundles?paging.page=1&paging.pageSize=5
POST /ProductBundles
{
  "code": "PAK-0001",
  "name": "Paket za kancelariju",
  "discountPercent": 10,
  "items": [ { "productId": 1, "quantity": 3 } ]
}
```

Uspjeh vraća **novi Id**.

Klijent **ne šalje** `unitPrice`, `lineAmount`, `totalAmount`, `bundlePrice`, `itemsCount`. To backend sam računa iz baze.

---

## 2. Šta ovaj vodič NIJE

### Ovo NIJE Modul 1

Modul 1 su **Nabavke proizvoda** (`RS1_Modul1_Vodic.md`). Ne dodaješ edit/delete kolone na pakete „jer su bile u Modulu 1“.

### Šta NE smiješ izmišljati

- Update/Delete paketa
- GetById paketa (nije u PDF-u)
- filter na listi paketa
- unique indeks u bazi
- frontend uniqueness endpoint
- spajanje duplih proizvoda u jednu stavku
- slanje cijene s frontenda kao autoritativne
- cache kataloga
- vlastiti transakcijski framework — dovoljan je jedan `SaveChangesAsync`
- izmjena postojećeg list handlera (već radi)

---

## 3. Razlika između Modula 1 i Modula 2

| | Modul 1 (Nabavke) | Modul 2 (Paketi) |
|---|-------------------|------------------|
| Operacije | Create, Read, Update, Delete | **Samo lista + Create** |
| Forma | Jedan `FormGroup` | `FormGroup` + **`FormArray`** |
| Novi entitet | Ne | **Da** — `ProductBundleItemEntity` + migracija |
| Veza | FK na Product | 1:N stavke + FK na Product |
| Paginacija | Ti pišeš i BE i FE | BE lista **već radi**; FE paginator spojiš |
| Modal | Da | **Ne** |
| Zaliha | Ne dira je | **Ne dira je** |
| Posebno pravilo | Najviše 3 otvorene nabavke; cijena < prodajna | Popust > 20 % traži najmanje 3 stavke; jedan proizvod jednom |
| Trajanje | 100+20 min | 90+10 min |

Ako znaš CQRS iz Modula 1, ovdje je novi dio: **child entitet, migracija, FormArray, snimak cijene, popust**.

Ako radiš samo Modul 2: lista GET već postoji. Ti praviš child model + POST + FE.

---

## 4. Priprema okruženja na ispitu

Isto okruženje kao i za cijeli ispit. Ako si već pokrenula projekat za Modul 1, **ne radi ovo ispočetka**.

### 4.1. Alati

| Alat | Za šta |
|------|--------|
| Visual Studio 2026 | Backend, migracija |
| VS Code | Frontend |
| SSMS | Provjera nove tabele stavki |
| Browser | UI + Swagger |

### 4.2. Baza

- Server: `10.10.10.18`
- User: `sa` / Password: `test`
- Baza: **broj indeksa**

### 4.3. Connection string

`rs1_backend-2025-26/Market.API/appsettings.json` → `ConnectionStrings:Main` → `Database=TVOJ_INDEKS`.

Placeholder u starteru je `_broj_indeksa2026-10-19`.

### 4.4. FTP (na pravom ispitu)

- `ftp.fit.ba` / `student_aj` / `student_aj`
- `RS1-ispit-2026-10-19-starter-projekat.zip`

### 4.5. NPM

U terminalu prvo `cmd`, zatim `npm install` i `npm start`.
Nove komponente **ne trebaš** generisati — list i add već postoje.

### 4.6. Pokretanje

1. Backend F5 → `http://localhost:7001/swagger`
2. Frontend → `http://localhost:4200`
3. Login: `admin@market.local` / `Admin123!`

Pri startu ide `MigrateAsync` + seed proizvoda. **Paketa u seedu nema.**

### 4.7. Trajanje i predaja

- Trajanje ovog modula: **90 min + 10 min dodatno**
- Upload: jedan ZIP backend+frontend, **bez `node_modules`**

---

## 5. Šta starter već ima, a šta ti moraš napraviti

### Već postoji

| Šta | Gdje |
|-----|------|
| `ProductBundleEntity` **bez kolekcije stavki** | `Market.Domain/Entities/Catalog/ProductBundleEntity.cs` |
| Constraints (Code 20, Name 200, popust 0–50, količina 1–100, `ItemsMin = 2`) | ista klasa |
| EF config roditelja | `ProductBundleConfiguration.cs` |
| `DbSet ProductBundles` | Context + `IAppDbContext` |
| List query/DTO/handler | `Modules/Catalog/ProductBundles/Queries/List/` |
| `GET /ProductBundles` | `ProductBundlesController` — **nema POST** (ima TODO) |
| FE list API `list()` + DTO | `product-bundles-api.service.ts` / `product-bundles-api.models.ts` |
| Create modeli na FE već skicirani | `CreateProductBundleRequest` + `CreateProductBundleItemRequest` |
| TODO za `create()` | u servisu |
| Kostur liste s DEMO redovima | `product-bundles.component.ts/html` |
| Kostur add + `FormArray` add/remove, **dvije** početne stavke | `product-bundle-add` |
| Lookup proizvoda | `GET /ExamProducts/lookup` |

### Ti moraš napraviti

**Backend**

- `ProductBundleItemEntity`
- kolekcija `Items` na `ProductBundleEntity`
- EF konfiguracija stavke
- `DbSet` u `DatabaseContext` i `IAppDbContext`
- **nova migracija**
- `CreateProductBundleCommand` + Handler + Validator
- `POST` u `ProductBundlesController`

**Frontend**

- `create()` u API servisu (modeli za create već postoje)
- lista: zamijeni DEMO, spoji paginator
- add: lookup, validatori, iznosi, reset količine, submit, toast, redirect

### Šta je namjerno pokvareno

1. `ProductBundleEntity` nema kolekciju stavki.
2. Nema tabele stavki.
3. Lista zove prazan `load()`, prikazuje DEMO-0001.
4. Paginator nije povezan.
5. `products = []`, lookup se ne zove.
6. Nema validatora; `save()` je prazan.
7. `productFor`, `lineAmountFor`, `totalAmount`, `bundlePrice` vraćaju `undefined`/`null`.
8. Nema POST metode u servisu (samo TODO).

List handler **ne diraj**. On već sortira `CreatedAtUtc` desc, pa `Id` desc, i vraća `itemsCount`, `totalAmount`, `bundlePrice`, `discountPercent`.

---

## 6. Pregled arhitekture

```
rs1_backend-2025-26/     ← VS
rs1-frontend-2025-26/    ← VS Code
```

| Projekt | Šta diraš u Modulu 2 |
|---------|----------------------|
| Market.Domain | Novi `ProductBundleItemEntity` + kolekcija na `ProductBundleEntity` |
| Market.Application | Create CQRS; List **ne diraš** (već radi) |
| Market.Infrastructure | Config stavke, DbSet, migracija |
| Market.API | POST u postojeći `ProductBundlesController` |

MediatR/FluentValidation se registruju sami. Handler ne moraš javljati u `Program.cs`.

Konfiguracije se pokupe same: `ApplyConfigurationsFromAssembly` u `OnModelCreating`.

---

## 7. Mapa pojmova

| Pojam | Gdje je ovdje |
|-------|----------------|
| Master | `ProductBundleEntity` |
| Detail | `ProductBundleItemEntity` koji ti praviš |
| 1:N | `Items` na roditelju, `ProductBundleId` na stavci |
| Snimak cijene | `UnitPrice = Product.Price` u trenutku snimanja |
| Iznos stavke | `Round(Quantity * UnitPrice, 2, AwayFromZero)` |
| Ukupno bez popusta | suma `LineAmount` → `TotalAmount` |
| Cijena paketa | `Round(TotalAmount * (100 - DiscountPercent) / 100, 2, AwayFromZero)` |
| Forma | `FormGroup` + `FormArray` |
| Pregled na FE | lookup cijena × količina; nije autoritativno |
| 400 | format, raspon, manje od 2 stavke, proizvod ne postoji |
| 409 | dupla oznaka, dupli proizvod, popust > 20 % uz manje od 3 stavke |

---

## 8. Kako čitati ovaj zadatak

### Tri pitanja

1. **Šta već postoji?** → roditelj, GET lista, FE kostur sa dvije prazne stavke
2. **Šta nedostaje u bazi?** → tabela stavki + migracija
3. **Šta se računa samo na serveru?** → `UnitPrice`, `LineAmount`, `ItemsCount`, `TotalAmount`, `BundlePrice`, `CreatedAtUtc`

### Ključne riječi iz PDF-a

| Fraza | Šta znači za tebe |
|-------|-------------------|
| „stavka ne može bez roditelja“ | Cascade sa stavke na `ProductBundle` |
| „FK prema proizvodu je Restrict“ | `OnDelete(DeleteBehavior.Restrict)` + `WithMany()` |
| „nije obavezna kolekcija na ProductEntity“ | ne dodaješ `Bundles` na proizvod |
| „najmanje dvije stavke“ | FE i BE; ovo je 400, ne 409 |
| „jedan proizvod najviše jednom“ | 409, bez spajanja količina, ništa se ne snima |
| „popust veći od 20 % traži tri stavke“ | 20 % sa dvije stavke **prolazi**; 21 % sa dvije **ne** |
| „Trim i case-insensitive“ unique | `ToLower` poslije `Trim` u handleru → 409 |
| „počinje sa PAK- (case-sensitive)“ | `pak-0001` je 400 |
| „cijena koju klijent prikazuje nije autoritativna“ | command nema `unitPrice` |
| „historijske stavke ostaju snimci“ | ne preračunavaš ih ako se cijena proizvoda kasnije promijeni |
| „jedan SaveChangesAsync“ | sve provjere prije `Add` |
| „prazna lista nije greška“ | nema toast kad `items` bude `[]` |
| „prvi izbor proizvoda ne resetuje količinu“ | brišeš količinu samo kad se Id **promijeni** sa već odabranog |
| „nepotpun red prikazuje -“ | `lineAmountFor` vraća `null` |
| „ukupno kad su svi redovi kompletni“ | jedan nepotpun red → ukupno i cijena paketa su `-` |

### Formule

Za svaku stavku:

```text
UnitPrice  = Product.Price
LineAmount = Round(Quantity * UnitPrice, 2, AwayFromZero)
```

Za roditelja:

```text
ItemsCount   = broj stavki
TotalAmount  = suma LineAmount
BundlePrice  = Round(TotalAmount * (100 - DiscountPercent) / 100, 2, AwayFromZero)
CreatedAtUtc = serversko UTC sada
```

Primjer iz PDF-a: Tastatura 20,00 × 3 = 60,00, Monitor 150,00 × 2 = 300,00, Mis 10,00 × 4 = 40,00. `TotalAmount` 400,00, `ItemsCount` 3. Popust 25 % → `BundlePrice` 300,00.

---

## 9. Bodovna tabela

| Br. | Funkcionalnost | BE | FE | Ukupno |
|-----|----------------|----|----|--------|
| 1 | Child model | 10 | — | 10 |
| 2 | Lista iz API-ja | — | 6 | 6 |
| 3 | Paginacija | — | 4 | 4 |
| 4 | Reactive forma | — | 6 | 6 |
| 5 | Lookup i promjena proizvoda | — | 5 | 5 |
| 6 | Zaglavlje | 4 | 2 | 6 |
| 7 | Validacija stavki | 5 | 2 | 7 |
| 8 | Duplikat proizvoda | 6 | 2 | 8 |
| 9 | Popust i broj stavki | 6 | 2 | 8 |
| 10 | Snimak i račun stavke | 7 | 3 | 10 |
| 11 | Zbir, cijena paketa i audit | 7 | — | 7 |
| 12 | Snimanje | 13 | — | 13 |
| 13 | Tok i stanje forme | — | 5 | 5 |
| 14 | Toast | — | 5 | 5 |
| | **Ukupno** | **58** | **42** | **100** |

Stavke 2, 3, 4 i 5 nemaju backend bodove: listanje, paging, lookup i kostur forme su dati. Za njih se BE bodovi ne dodjeljuju — ali FE ih mora spojiti.

---

## 10. Backend — korak po korak

---

### Korak 1 — Pročitaj dato

Otvori redom:

1. `ProductBundleEntity.cs` — polja i `Constraints` (`ItemsMin = 2`, količina 1–100, popust 0–50)
2. `ProductBundleConfiguration.cs` — roditelj je već mapiran, **nema** stavki
3. `ListProductBundlesQueryHandler.cs` — već vraća sve kolone liste. **Ne mijenjaj ga**
4. `ProductBundlesController.cs` — GET radi, POST je TODO
5. `OrderItemEntity.cs` + `OrderItemConfiguration.cs` — obrazac 1:N
6. FE `product-bundles-api.models.ts` — `CreateProductBundleRequest` već ima `code`, `name`, `discountPercent`, `items`

### Provjera

GET `/ProductBundles` u Swaggeru vraća prazan `items` i `totalItems: 0`. To je ispravno.

---

### Korak 2 — Entitet stavke

**Gdje:** `Market.Domain/Entities/Catalog/`

**Fajl:** `ProductBundleItemEntity.cs`

Nasljeđuje `BaseEntity` (`Id`, `IsDeleted`, `CreatedAtUtc`, `ModifiedAtUtc` — ne piši ih ponovo).

| Polje | Tip |
|-------|-----|
| `ProductBundleId` | FK na roditelja |
| `ProductId` | FK na proizvod |
| `Quantity` | `int` |
| `UnitPrice` | `decimal` — cijena **pročitana na backendu** |
| `LineAmount` | `decimal` — iznos stavke |
| navigacije | `ProductBundle`, `Product` |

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

**Zašto nisu u commandu `UnitPrice`/`LineAmount`:** klijent ih ne smije slati. Handler ih puni.

### Provjera

Build. Još nema tabele.

---

### Korak 3 — Kolekcija na roditelju

**Fajl:** `ProductBundleEntity.cs`

Dodaj, ostala polja ne diraj:

```csharp
public ICollection<ProductBundleItemEntity> Items { get; set; } = new List<ProductBundleItemEntity>();
```

`ItemsCount`, `TotalAmount` i `BundlePrice` ostaju na roditelju — handler ih postavlja pri create. List handler već čita ta polja, zato lista prikazuje zbir **bez Include stavki**.

---

### Korak 4 — EF konfiguracija stavke

**Gdje:** `Market.Infrastructure/Database/Configurations/Catalog/`

**Fajl:** `ProductBundleItemConfiguration.cs`

**Uzorak:** `OrderItemConfiguration.cs`

PDF:

- FK prema **proizvodu = Restrict**
- stavka ne može bez roditelja → **Cascade** na `ProductBundle`
- nije obavezna kolekcija na `ProductEntity` → `WithMany()` bez lambde

Postojeće konfiguracije u ovom folderu koriste namespace `Market.Infrastructure.Database.Configurations.Catelog` (tipfeler u starteru). Stavi **isti** namespace da ne lomi projekat. Ne „ispravljaj“ tu riječ u drugim fajlovima.

Precision decimala projekat već postavlja globalno (`HavePrecision(18, 2)` u `ConfigureConventions`). Ipak stavi `HasPrecision(18, 2)` na ova dva polja, kao što roditelj već radi za `TotalAmount` i `BundlePrice`.

```csharp
namespace Market.Infrastructure.Database.Configurations.Catelog;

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

`EntityTypeBuilder` i `DeleteBehavior` dolaze iz Infrastructure `GlobalUsings`. `ProductBundleItemEntity` je u Catalog, koji je takođe globalni using.

### Provjera

Build. Klasa se pokupi sama iz assembly-ja.

---

### Korak 5 — DbSet na oba mjesta

Ako zaboraviš `IAppDbContext`, handler ne vidi `ProductBundleItems`.

**Fajl 1:** `Market.Infrastructure/Database/DatabaseContext.cs`

Pored postojećeg `ProductBundles`:

```csharp
public DbSet<ProductBundleEntity> ProductBundles => Set<ProductBundleEntity>();
public DbSet<ProductBundleItemEntity> ProductBundleItems => Set<ProductBundleItemEntity>();
```

**Fajl 2:** `Market.Application/Abstractions/IAppDbContext.cs`

```csharp
DbSet<ProductBundleEntity> ProductBundles { get; }
DbSet<ProductBundleItemEntity> ProductBundleItems { get; }
```

`ProductBundleItemEntity` je u `Market.Domain.Entities.Catalog`, a taj namespace je u Application `GlobalUsings`.

### Provjera

Build. Još nema tabele u SQL-u — treba migracija.

---

### Korak 6 — Migracija

Bez ovoga child model **ne nosi 10 bodova**.

U **Package Manager Console** (Default project = `Market.Infrastructure`):

```
Add-Migration ProductBundleItems
```

Ili u CMD iz foldera `rs1_backend-2025-26`:

```
dotnet ef migrations add ProductBundleItems --project Market.Infrastructure --startup-project Market.API
```

Zatim ili `Update-Database`, ili samo pokreni API — `DatabaseInitializer` zove `MigrateAsync()`.

Očekuj novu tabelu `ProductBundleItems` s kolonama `ProductBundleId`, `ProductId`, `Quantity`, `UnitPrice`, `LineAmount` + audit iz `BaseEntity`.

**Ne radi unique indeks** na `ProductBundles.Code`. PDF: unique se provjerava u handleru.

### Provjera

SSMS → tvoja baza → Tables → `ProductBundleItems`.
Pokretanje API-ja bez greške. GET `/ProductBundles` i dalje radi.

---

### Korak 7 — Create command

**Folder:** `Market.Application/Modules/Catalog/ProductBundles/Commands/Create/`

Imena polja **propisana**: `code`, `name`, `discountPercent`, `items[].productId`, `items[].quantity`.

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

**Nemoj** staviti `UnitPrice`, `LineAmount`, `TotalAmount`, `BundlePrice` ni `ItemsCount` na command.

---

### Korak 8 — Create validator (400)

U validator ide:

- oznaka: Trim, 5–20, počinje sa `PAK-` **case-sensitive**
- naziv: obavezan, Trim, max 200
- popust: cijeli broj 0–50
- najmanje dvije stavke
- svaka stavka: `ProductId > 0`, količina 1–100

Dupli proizvod, unique oznaka i pravilo „popust > 20 % traži 3 stavke“ **nisu** ovdje. To su **409** u handleru.

```csharp
namespace Market.Application.Modules.Catalog.ProductBundles.Commands.Create;

public sealed class CreateProductBundleCommandValidator : AbstractValidator<CreateProductBundleCommand>
{
    public CreateProductBundleCommandValidator()
    {
        RuleFor(x => x.Code)
            .Cascade(CascadeMode.Stop)
            .NotEmpty().WithMessage("Oznaka je obavezna.")
            .Must(code => code.Trim().Length is >= 5 and <= ProductBundleEntity.Constraints.CodeMaxLength)
                .WithMessage("Oznaka mora imati 5 do 20 znakova.")
            .Must(code => code.Trim().StartsWith("PAK-", StringComparison.Ordinal))
                .WithMessage("Oznaka mora počinjati sa PAK-.");

        RuleFor(x => x.Name)
            .Cascade(CascadeMode.Stop)
            .Must(v => !string.IsNullOrWhiteSpace(v))
                .WithMessage("Naziv je obavezan.")
            .Must(v => v!.Trim().Length <= ProductBundleEntity.Constraints.NameMaxLength)
                .WithMessage("Naziv smije imati najviše 200 znakova.");

        RuleFor(x => x.DiscountPercent)
            .InclusiveBetween(
                ProductBundleEntity.Constraints.DiscountPercentMin,
                ProductBundleEntity.Constraints.DiscountPercentMax)
            .WithMessage("Popust mora biti cijeli broj od 0 do 50.");

        RuleFor(x => x.Items)
            .Must(items => items.Count >= ProductBundleEntity.Constraints.ItemsMin)
            .WithMessage("Paket mora imati najmanje dvije stavke.");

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
    }
}
```

### Provjera

`pak-0001` → 400. Jedna stavka → 400. `quantity: 0` ili `101` → 400. Popust 51 → 400. Dupli proizvod ovdje još **ne** puca — to je sljedeći korak.

---

### Korak 9 — Create handler (izračun + 409 + atomičnost)

Ovo nosi najviše BE bodova (snimak cijene, zbir, cijena paketa, audit, atomičnost).

Redoslijed **svih provjera prije bilo kojeg `Add`**:

1. Trim polja
2. Unique `Code` među neobrisanim → 409
3. Dupli `ProductId` u zahtjevu → 409 (nema spajanja)
4. Ako je popust **veći od 20** i stavki je manje od 3 → 409. Tačno 20 sa dvije stavke prolazi
5. Učitaj sve proizvode iz baze; ako neki Id nedostaje → **400** (ne 500/FK)
6. Računaj `UnitPrice` / `LineAmount` iz `Product.Price`
7. `ItemsCount`, `TotalAmount`, `BundlePrice`
8. **Jedan** `SaveChangesAsync`

`CreatedAtUtc` postavlja `ApplyAuditAndSoftDelete` na `Added` (`UtcNow`). PDF kaže „serversko UTC sada“ — to interceptor i radi. Ne čitaj ga iz klijenta i ne šalji ga u commandu.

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

        var codeExists = await ctx.ProductBundles
            .AnyAsync(x => x.Code.ToLower() == code.ToLower(), ct);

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

**Zašto `ProductBundle = bundle` umjesto `ProductBundleId`:** roditelj još nema Id. EF popuni FK pri save. Isto radi Order handler.

**Zašto `using FluentValidation.Results`:** `ValidationFailure` nije u globalnom `using FluentValidation`. String konstruktor `ValidationException` ostavi `Errors` prazan, pa toast pokaže `Validation failed:`.

**Zašto ne diraš `product.StockQuantity` ni `product.Price`:** 13 bodova za snimanje uključuje da zaliha ostaje ista. `UnitPrice` je kopija, ne referenca koja se kasnije mijenja.

**Dijeljenje:** piši `/ 100m`, ne `/ 100`. Integer dijeljenje bi pokvarilo cijenu.

### Provjera (kad bude POST)

- POST iz primjera (20×3 + 150×2 + 10×4, popust 25) → `totalAmount` 400,00, `bundlePrice` 300,00, `itemsCount` 3
- isti `code` ponovo (`pak-0001` poslije uspješnog `PAK-0001`) → 409, **nema** drugog reda
- dva puta isti `productId` → 409, ništa u bazi
- popust 25 i dvije stavke → 409
- popust 20 i dvije stavke → prolazi
- `productId: 99999` → 400, ne 500
- `Products.Price` i `StockQuantity` poslije create **nepromijenjeni**

---

### Korak 10 — POST u kontroleru

**Fajl:** `Market.API/Controllers/ProductBundlesController.cs`

Zamijeni TODO. GET ostavi.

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

Nema `GetById`. Bitan je **body = novi Id**. GET list **ne diraj**.

### Provjera — Swagger prije frontenda

Id proizvoda uzmi iz `GET /ExamProducts/lookup` (nisu fiksni 1, 2, 3 — zavise od seeda).

```json
POST /ProductBundles
{
  "code": "PAK-0001",
  "name": "Paket za kancelariju",
  "discountPercent": 25,
  "items": [
    { "productId": "<id Tastature>", "quantity": 3 },
    { "productId": "<id Monitora>", "quantity": 2 },
    { "productId": "<id Misa>", "quantity": 4 }
  ]
}
```

Zatim GET lista: jedan red, `itemsCount` 3, `totalAmount` 400, `bundlePrice` 300, `discountPercent` 25.

U SSMS: 1 red `ProductBundles`, 3 reda `ProductBundleItems`, `UnitPrice` 20 / 150 / 10.

**Ne nastavljaj FE dok POST ne upiše stavke.**

---

## 11. Frontend — korak po korak

Rute `/admin/product-bundles` i `/admin/product-bundles/add` već postoje. Komponente su u `AdminModule`.

---

### Korak 11 — API create metoda

**Fajl:** `src/app/api-services/product-bundles/product-bundles-api.service.ts`

Modeli `CreateProductBundleRequest` i `CreateProductBundleItemRequest` **već postoje**. Dodaj import i metodu umjesto TODO.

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

Ako backend vrati `{ id: n }` umjesto sirovog broja, tip može biti `Observable<number | { id: number }>`. Lista ne treba taj Id — poslije uspjeha samo odeš na listu i ponovo zoveš GET.

**Ne šalji** cijene u payloadu.

---

### Korak 12 — Lista HTML (paginator)

**Fajl:** `product-bundles.component.html`

Kolone su već vezane na `code`, `name`, `createdAtUtc`, `itemsCount`, `totalAmount`, `discountPercent`, `bundlePrice`. Pipe za datum i iznose **ne diraj**.

Zamijeni paginator:

```html
<mat-paginator
  [length]="totalItems"
  [pageIndex]="page - 1"
  [pageSize]="pageSize"
  [pageSizeOptions]="[5, 10]"
  (page)="onPage($event)">
</mat-paginator>
```

Nema filtera, nema kolone akcija, nema modala.

---

### Korak 13 — Lista TypeScript

**Fajl:** `product-bundles.component.ts`

```ts
import { Component, inject, OnInit } from '@angular/core';
import { PageEvent } from '@angular/material/paginator';
import { Router } from '@angular/router';
import { ProductBundlesApiService } from '../../../../api-services/product-bundles/product-bundles-api.service';
import {
  ListProductBundlesQueryDto,
  ListProductBundlesRequest,
} from '../../../../api-services/product-bundles/product-bundles-api.models';
import { ToasterService } from '../../../../core/services/toaster.service';
import { getErrorMessage } from '../../../../core/interceptors/error-logging-interceptor.service';

@Component({
  selector: 'app-product-bundles',
  standalone: false,
  templateUrl: './product-bundles.component.html',
  styleUrl: './product-bundles.component.scss',
})
export class ProductBundlesComponent implements OnInit {
  private readonly router = inject(Router);
  private readonly api = inject(ProductBundlesApiService);
  private readonly toaster = inject(ToasterService);

  readonly displayedColumns = [
    'code', 'name', 'createdAtUtc', 'itemsCount', 'totalAmount', 'discountPercent', 'bundlePrice',
  ];

  rows: ListProductBundlesQueryDto[] = [];
  totalItems = 0;
  isLoading = false;
  page = 1;
  pageSize = 5;

  ngOnInit(): void {
    this.load();
  }

  onPage(event: PageEvent): void {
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

Prazna lista: HTML već ima *„Još nema snimljenih paketa.“* **Nemoj** to tretirati kao grešku (nema toast).

### Provjera

Prije ijednog POST-a: prazna tabela, nije DEMO-0001.
Nakon 6 paketa u Swaggeru: strana 1 ima 5, strana 2 ima 1. Najnoviji je na vrhu.

---

### Korak 14 — Validatori forme

Dodaj na dno `product-bundle-add.component.ts` (ili iznad klase).

```ts
import {
  AbstractControl, FormArray, ValidationErrors, ValidatorFn,
} from '@angular/forms';

function bundleCodeValidator(control: AbstractControl): ValidationErrors | null {
  const v = (control.value ?? '').toString().trim();
  if (!v) return { required: true };
  if (v.length < 5 || v.length > 20) return { length: true };
  if (!v.startsWith('PAK-')) return { prefix: true };
  return null;
}

function bundleNameValidator(control: AbstractControl): ValidationErrors | null {
  const v = (control.value ?? '').toString().trim();
  if (!v) return { required: true };
  if (v.length > 200) return { maxlength: true };
  return null;
}

function discountValidator(control: AbstractControl): ValidationErrors | null {
  const v = control.value;
  if (v === null || v === undefined || v === '') return { required: true };
  if (!Number.isInteger(Number(v))) return { integer: true };
  const n = Number(v);
  if (n < 0 || n > 50) return { range: true };
  return null;
}

function integerQuantityValidator(control: AbstractControl): ValidationErrors | null {
  const v = control.value;
  if (v === null || v === undefined || v === '') return { required: true };
  if (!Number.isInteger(Number(v))) return { integer: true };
  const n = Number(v);
  if (n < 1 || n > 100) return { range: true };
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
    .map(c => c.get('productId')?.value)
    .filter((id): id is number => id != null && id !== '');
  if (ids.length !== new Set(ids).size) return { duplicateProducts: true };
  return null;
}

function discountNeedsThreeItems(control: AbstractControl): ValidationErrors | null {
  const items = control.get('items') as FormArray | null;
  const raw = control.get('discountPercent')?.value;
  const discount = Number(raw);
  if (!items || !Number.isInteger(discount)) return null;
  if (discount > 20 && items.length < 3) return { discountNeedsThree: true };
  return null;
}
```

`ValidatorFn` import treba samo ako ga negdje eksplicitno označiš. Ove funkcije su već potpis `ValidatorFn`.

**Zašto form-level za min stavki, duplikat i popust:** PDF traži poruke forme (TODO u HTML-u). CSS klasa `.form-error` već postoji u scss-u.

Prazni redovi se ne broje kao duplikat jedan drugog (`filter` skida `null`).

---

### Korak 15 — Add HTML: greške forme i disabled Sačuvaj

**Fajl:** `product-bundle-add.component.html`

Na oznaku, naziv i popust dodaj `mat-error`. Na proizvod i količinu u redu isto.

Ispod `formArray` bloka (TODO komentar) stavi:

```html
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
```

Primjer `mat-error` na oznaci:

```html
<mat-error>{{ errorText('code') }}</mat-error>
```

Na količini unutar reda poruku možeš vezati na taj kontrol:

```html
<mat-error>{{ itemError(i, 'quantity') }}</mat-error>
```

Dugme:

```html
<button
  mat-flat-button
  color="primary"
  type="submit"
  [disabled]="form.invalid || isSaving">
  <mat-icon>save</mat-icon>Sačuvaj paket
</button>
```

Pregled iznosa u HTML-u već crta `-` kad metoda vrati `null`. Te metode samo implementiraj. Ne računaj ukupno u šablonu.

---

### Korak 16 — Add TypeScript: lookup, FormArray, iznosi, reset, save

**Fajl:** `product-bundle-add.component.ts`

Cijeli fajl ispod već ima validatore na dnu. Ako si ih u koraku 14 već nalijepila u isti fajl, nemoj ih pisati drugi put.

Ključna pravila iz PDF-a:

- početno **dvije** prazne stavke (starter u konstruktoru već zove `addItem()` dvaput — zadrži to)
- lookup `GET /ExamProducts/lookup`
- `productFor(i)` → proizvod iz lookupa, za readonly cijenu
- `lineAmountFor(i)` → cijena × količina samo kad je red kompletan (proizvod + cijeli broj 1–100); inače `null`
- `totalAmount()` i `bundlePrice()` → broj samo kad su **svi** redovi kompletni i popust ispravan; inače `null`
- promjena proizvoda **u tom redu** briše količinu **samo ako je prije već bio odabran drugi proizvod**
- prvi izbor u praznom redu **ne** briše količinu
- ponovni izbor istog Id-a **ne** briše količinu
- drugi redovi i zaglavlje ostaju
- `updateValueAndValidity` poslije add/remove
- uspjeh: toast + lista; greška: toast, ostani, `isSaving = false`

```ts
import { Component, inject, OnInit } from '@angular/core';
import {
  AbstractControl, FormArray, FormBuilder, FormGroup, ValidationErrors, Validators,
} from '@angular/forms';
import { Router } from '@angular/router';
import { ExamProductsApiService } from '../../../../../api-services/exam-products/exam-products-api.service';
import { ExamProductLookupItem } from '../../../../../api-services/exam-products/exam-products-api.models';
import { ProductBundlesApiService } from '../../../../../api-services/product-bundles/product-bundles-api.service';
import { ToasterService } from '../../../../../core/services/toaster.service';
import { getErrorMessage } from '../../../../../core/interceptors/error-logging-interceptor.service';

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
    { validators: [minItemsValidator, duplicateProductsValidator, discountNeedsThreeItems] },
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
        group.controls.quantity.reset(null);
      }
      previousId = id;
      this.form.updateValueAndValidity();
    });

    this.items.push(group);
    this.form.updateValueAndValidity();
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
    this.form.updateValueAndValidity();
  }

  productFor(index: number): ExamProductLookupItem | undefined {
    const id = this.items.at(index).controls['productId'].value;
    return this.products.find(p => p.id === id);
  }

  lineAmountFor(index: number): number | null {
    const product = this.productFor(index);
    const quantity = this.items.at(index).controls['quantity'].value;
    if (!product || quantity === null || quantity === undefined || quantity === '') {
      return null;
    }
    const q = Number(quantity);
    if (!Number.isInteger(q) || q < 1 || q > 100) return null;
    return Math.round(product.price * q * 100) / 100;
  }

  totalAmount(): number | null {
    if (this.items.length < 2) return null;
    let sum = 0;
    for (let i = 0; i < this.items.length; i++) {
      const line = this.lineAmountFor(i);
      if (line === null) return null;
      sum += line;
    }
    return Math.round(sum * 100) / 100;
  }

  bundlePrice(): number | null {
    const total = this.totalAmount();
    const raw = this.form.controls.discountPercent.value;
    if (total === null || raw === null || raw === undefined) return null;
    const discount = Number(raw);
    if (!Number.isInteger(discount) || discount < 0 || discount > 50) return null;
    return Math.round((total * (100 - discount)) ) / 100;
  }

  cancel(): void {
    this.router.navigate(['/admin/product-bundles']);
  }

  save(): void {
    if (this.form.invalid || this.isSaving) {
      this.form.markAllAsTouched();
      this.items.controls.forEach(c => c.markAllAsTouched());
      return;
    }

    this.isSaving = true;
    const v = this.form.getRawValue();

    this.api.create({
      code: (v.code ?? '').trim(),
      name: (v.name ?? '').trim(),
      discountPercent: Number(v.discountPercent),
      items: (v.items ?? []).map((item: { productId: number | null; quantity: number | null }) => ({
        productId: Number(item.productId),
        quantity: Number(item.quantity),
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
    const c = this.form.get(name);
    if (!c || !c.errors || !(c.touched || c.dirty)) return '';
    if (c.errors['required']) return 'Polje je obavezno.';
    if (c.errors['length']) return 'Oznaka mora imati 5 do 20 znakova.';
    if (c.errors['prefix']) return 'Oznaka mora počinjati sa PAK-.';
    if (c.errors['maxlength']) return 'Naziv smije imati najviše 200 znakova.';
    if (c.errors['integer'] || c.errors['range']) return 'Popust mora biti cijeli broj od 0 do 50.';
    return 'Neispravna vrijednost.';
  }

  itemError(index: number, name: string): string {
    const c = this.items.at(index).get(name);
    if (!c || !c.errors || !(c.touched || c.dirty)) return '';
    if (name === 'quantity') return 'Količina mora biti cijeli broj od 1 do 100.';
    if (c.errors['required']) return 'Proizvod je obavezan.';
    return 'Neispravna vrijednost.';
  }
}

function bundleCodeValidator(control: AbstractControl): ValidationErrors | null {
  const v = (control.value ?? '').toString().trim();
  if (!v) return { required: true };
  if (v.length < 5 || v.length > 20) return { length: true };
  if (!v.startsWith('PAK-')) return { prefix: true };
  return null;
}

function bundleNameValidator(control: AbstractControl): ValidationErrors | null {
  const v = (control.value ?? '').toString().trim();
  if (!v) return { required: true };
  if (v.length > 200) return { maxlength: true };
  return null;
}

function discountValidator(control: AbstractControl): ValidationErrors | null {
  const v = control.value;
  if (v === null || v === undefined || v === '') return { required: true };
  if (!Number.isInteger(Number(v))) return { integer: true };
  const n = Number(v);
  if (n < 0 || n > 50) return { range: true };
  return null;
}

function integerQuantityValidator(control: AbstractControl): ValidationErrors | null {
  const v = control.value;
  if (v === null || v === undefined || v === '') return { required: true };
  if (!Number.isInteger(Number(v))) return { integer: true };
  const n = Number(v);
  if (n < 1 || n > 100) return { range: true };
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
    .map(c => c.get('productId')?.value)
    .filter((id): id is number => id != null && id !== '');
  if (ids.length !== new Set(ids).size) return { duplicateProducts: true };
  return null;
}

function discountNeedsThreeItems(control: AbstractControl): ValidationErrors | null {
  const items = control.get('items') as FormArray | null;
  const raw = control.get('discountPercent')?.value;
  const discount = Number(raw);
  if (!items || !Number.isInteger(discount)) return null;
  if (discount > 20 && items.length < 3) return { discountNeedsThree: true };
  return null;
}
```

**Zašto `previousId` kreće od `null`:** PDF: *„ni prvi izbor proizvoda u redu koji još nema proizvod“* ne resetuje unos. Reset ide tek kad `previousId` već ima vrijednost i novi Id je drugačiji. Isti Id ponovo ne dira količinu.

**Zašto preview `Math.round`:** samo prikaz (3 boda). Backend `MidpointRounding.AwayFromZero` je autoritativan (7 bodova). Lista poslije snimanja mora pokazati backend iznose, ne FE preview.

**`bundlePrice` formula:** `Math.round(total * (100 - discount)) / 100` je isto što i zaokruživanje `total * (100 - discount) / 100` na dvije decimale za pozitivne iznose. Primjer 400 i 25 % daje 300,00.

**Payload namjerno nema cijenu.**

### Provjera

1. Dropdown proizvoda nije prazan. Na startu su dva prazna reda, ukupno je `-`.
2. Tastatura × 3 → 60,00. Dok je drugi red prazan, ukupno je `-`.
3. Monitor × 2 i Mis × 4, popust 25 → ukupno 400,00, cijena paketa 300,00.
4. U prvom redu ukucaj količinu **prije** proizvoda, pa odaberi proizvod: količina ostaje.
5. Promijeni taj proizvod u drugi: količina tog reda se briše, drugi redovi ne.
6. Isti proizvod u dva reda → form error, Sačuvaj sivo, količine se ne sabiraju.
7. Popust 25 uz dvije stavke → form error. Popust 20 uz dvije → Sačuvaj smije biti aktivan.
8. Obriši red dok ne ostane jedan → poruka o dvije stavke. Uklanjanje **nema** modal.
9. Snimi → lista pokazuje backend `itemsCount`, `totalAmount`, `bundlePrice`.
10. Namjerni dupli `PAK-0001` → 409 toast, forma ostaje, dugme opet klikabilno.

---

## 12. Vizuelni tok rješenja

```
[Lista prazna] --Novi paket--> [Add FormArray, 2 prazne stavke]
                                    |
                                    | lookup proizvoda (prikaz cijene)
                                    | POST { code, name, discountPercent, items[] }
                                    v
                             Handler: unique, duplikat, popust>20,
                                      proizvodi iz baze, Round cijene,
                                      jedan SaveChanges
                                    |
                       uspjeh ------+------ greška
                          |                    |
                   toast + lista          toast, isSaving=false,
                   novi red s BE          unosi ostaju
                   ItemsCount/Total/BundlePrice
```

Atomičnost:

```
bilo koja 400/409  →  nijedan INSERT u ProductBundles niti ProductBundleItems
sve OK             →  roditelj + sve stavke u jednom SaveChangesAsync
```

---

## 13. Kako testirati

U seedu **nema** paketa. Proizvodi:

| Naziv | Cijena | Zaliha (ne diraš je) |
|-------|--------|----------------------|
| Tastatura | 20.00 | 10 |
| Mis | 10.00 | 50 |
| Monitor | 150.00 | 50 |
| USB memorija | 12.50 | 15 |
| Slusalice | 50.00 | 0 |
| Web kamera | 40.00 | 6 |
| USB kabl | 5.00 | 20 |
| Adapter | 8.00 | 50 |

Zaliha 0 na Slušalicama **ne smije** spriječiti paket — paket ne gleda zalihu.

### Brzi scenario (PDF 400,00 / 300,00)

1. Tastatura × 3 + Monitor × 2 + Mis × 4
2. Popust 25
3. Preview: 60 + 300 + 40 = 400,00; cijena paketa 300,00
4. Snimi `PAK-0001`
5. Lista: stavki 3, ukupno 400,00 KM, popust 25 %, cijena paketa 300,00 KM, datum danas
6. U SSMS: 1 red `ProductBundles`, 3 reda `ProductBundleItems`
7. `Products.StockQuantity` i `Price` **isti** kao prije

### Paging

Snimi 6 paketa (`PAK-0001` … `PAK-0006`). Strana 5+1. Najnoviji je prvi.

### Konflikti

| Ulaz | HTTP |
|------|------|
| `pak-0001` | 400 |
| jedna stavka | 400 |
| količina 101 ili 0 | 400 |
| popust 51 ili −1 | 400 |
| prazan naziv | 400 |
| isti broj `PAK-0001` / `pak-0001` unique | 409 na drugi pokušaj validnog `PAK-0001` |
| dva ista proizvoda | 409 |
| popust 25 i tačno dvije stavke | 409 |
| popust 20 i dvije stavke | prolazi |
| nepostojeći productId | 400 |

---

## 14. Najčešće greške i debug

| Simptom | Uzrok | Šta uraditi |
|---------|-------|-------------|
| DEMO redovi | `load()` prazan | spoji `api.list` |
| Paginator ne radi | šalješ `pageIndex` kao page | `page = pageIndex + 1` |
| 500 pri POST | nema migracije / nema DbSet | `ProductBundleItems` tabela + oba DbSet-a |
| 500 „FK“ | nisi provjerio postojanje proizvoda | 400 *prije* SaveChanges |
| Stavke se ne snime | samo `Add(bundle)` bez items | `ctx.ProductBundleItems.Add` ili `bundle.Items.Add` |
| Total 0 | zaboravio si setovati roditelja poslije petlje | `TotalAmount` i `BundlePrice` prije `SaveChanges` |
| BundlePrice 3 umjesto 300 | `/ 100` bez `m` | `/ 100m` i `Math.Round(..., AwayFromZero)` |
| Unique ne vidi `pak-0001` vs `PAK-0001` | nisi `ToLower` | unique je case-insensitive; prefix je case-sensitive |
| Popust 20 sa 2 stavke pada | uslov `>= 20` | PDF: **veći od** 20 |
| Duplikat se spoji | sabrao količine | zabranjeno; 409, ništa u bazi |
| Prvi izbor briše količinu | reset čim `id !== previous` a previous je null | reset samo ako `previousId != null` |
| Reset svih količina | `valueChanges` na cijeloj formi | samo taj red |
| Cijena s FE u bazi | stavio `unitPrice` na command | obriši; čitaj `product.Price` |
| Zaliha pala | kopirao narudžbu | **ne** diraj StockQuantity |
| Toast generički 409 | nisi `getErrorMessage` | `error.error.message` |
| Dugme ostane disabled poslije greške | `isSaving` ostao true | u `error:` stavi `false` |
| `CreatedAtAction` GetById ne postoji | nema get endpointa | `nameof(List)` kao u koraku 10 |
| Add-Migration ne vidi entitet | nema DbSet ili config nije u Infrastructure | oba DbSet-a + `IEntityTypeConfiguration` |
| Namespace `Catelog` | tipfeler u starteru | koristi ga u novom configu, ne preimenuj stare fajlove |

---

## 15. Završna checklista prije predaje

### Backend

- [ ] `ProductBundleItemEntity` + `Items` na roditelju
- [ ] Restrict na Product, Cascade na paket, `WithMany()`
- [ ] DbSet u Context **i** `IAppDbContext`
- [ ] Migracija primijenjena, tabela `ProductBundleItems` postoji
- [ ] POST `/ProductBundles` vraća Id
- [ ] Body samo code, name, discountPercent, items[].productId/quantity
- [ ] `UnitPrice = Product.Price`
- [ ] `LineAmount = Round(qty * price, 2, AwayFromZero)`
- [ ] `ItemsCount`, `TotalAmount`, `BundlePrice` na roditelju
- [ ] `CreatedAtUtc` je serverski (interceptor), nije s klijenta
- [ ] Unique oznaka Trim+ToLower → 409
- [ ] Dupli proizvod → 409, bez spajanja, bez snimanja
- [ ] Popust > 20 i manje od 3 stavke → 409; popust 20 sa 2 prolazi
- [ ] Manje od 2 stavke, loš prefix, količina van 1–100 → 400
- [ ] Nepostojeći proizvod → 400, ne 500
- [ ] Jedan `SaveChangesAsync` poslije svih provjera
- [ ] Zaliha i prodajna cijena proizvoda nepromijenjene
- [ ] List handler nedirnut

### Frontend

- [ ] Nema DEMO redova; prazna lista nije toast
- [ ] Paginator 5 i 10, `length = totalItems`
- [ ] Iznosi `1.2-2`, popust kao cijeli broj sa %, datum `dd.MM.yyyy`
- [ ] Dvije početne stavke, add/remove bez modala
- [ ] Lookup puni dropdown; cijena i iznos su readonly
- [ ] Nepotpun red je `-`; ukupno i cijena paketa samo kad su svi redovi kompletni
- [ ] Prvi izbor proizvoda ne briše količinu; promjena na drugi proizvod briše samo taj red
- [ ] Validatori: `PAK-`, naziv, popust 0–50, min 2 stavke, količina 1–100, duplikat, popust > 20
- [ ] Sačuvaj disabled dok je invalid ili `isSaving`
- [ ] Uspjeh: toast + lista. Greška: toast, unosi ostaju, `isSaving = false`
- [ ] `node_modules` obrisan prije ZIP-a

---

## 16. Kako razmišljati na ispitu

1. Prvo migracija i POST u Swaggeru. Bez tabele stavki ostatak ne nosi bodove snimanja.
2. Lista je već gotova na backendu. Ne prepisuj je „da liči na Modul 1“.
3. Svako pravilo ima svoj HTTP kod:
   - format, raspon, manje od dvije stavke, proizvod ne postoji → **400**
   - dupla oznaka, dupli proizvod, popust veći od 20 % uz premalo stavki → **409**
4. Frontend preview i backend račun su dva boda. Lista mora pokazati ono što je backend snimio.
5. Kad zapneš na resetu količine, pročitaj rečenicu iz PDF-a još jednom: prvi izbor i isti Id ne brišu unos.

Ako ostane 10 minuta: snimi šest paketa i provjeri drugu stranicu, pa jedan 409 (dupli kod) da toast nije generički.

---

## 17. Rječnik pojmova

| Pojam | Značenje ovdje |
|-------|----------------|
| Paket | Zaglavlje `ProductBundles`: oznaka, naziv, popust, broj stavki, dva iznosa |
| Stavka | Red `ProductBundleItems`: proizvod, količina, snimljena cijena, iznos reda |
| Snimak | `UnitPrice` upisan u trenutku create; kasnija promjena `Product.Price` ga ne dira |
| Ukupno bez popusta | `TotalAmount`, suma iznosa stavki |
| Cijena paketa | `BundlePrice`, ukupno poslije popusta |
| FormArray | Angular niz `FormGroup` stavki unutar jedne forme |
| Kompletan red | Odabran proizvod i količina cijeli broj 1–100 |
| CQRS ovdje | Postojeći List query + tvoj Create command |
| Atomičnost | Ili se snimi cijeli dokument, ili ništa |
