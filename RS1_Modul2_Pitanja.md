# RS1 Modul 2 — Pitanja i odgovori

Kratka objašnjenja koda iz ispita (paketi proizvoda). Svako pitanje ima fajl, kod i objašnjenje običnim jezikom.

---

## 1. Zašto stavka ima `ProductBundle` i `Product`?

**Pitanje:** Zašto u `ProductBundleItemEntity` idu `ProductBundleEntity` i `ProductEntity`?

**Fajl:** `rs1_backend-2025-26/Market.Domain/Entities/Catalog/ProductBundleItemEntity.cs`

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

**Povezani fajl:** `rs1_backend-2025-26/Market.Domain/Entities/Catalog/ProductBundleEntity.cs`

```csharp
public ICollection<ProductBundleItemEntity> Items { get; set; } = new List<ProductBundleItemEntity>();
```

**Povezani fajl:** `rs1_backend-2025-26/Market.Infrastructure/Database/Configurations/Catalog/ProductBundleItemConfiguration.cs`

```csharp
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
```

**Povezani fajl:** `rs1_backend-2025-26/Market.Application/Modules/Catalog/ProductBundles/Commands/Create/CreateProductBundleCommandHandler.cs`

```csharp
ctx.ProductBundleItems.Add(new ProductBundleItemEntity
{
    ProductBundle = bundle,
    ProductId = product.Id,
    Quantity = item.Quantity,
    UnitPrice = unitPrice,
    LineAmount = lineAmount
});
```

### Objašnjenje

Jedna stavka paketa je jedan red u tabeli `ProductBundleItems`. Taj red mora znati dvije stvari: **kojem paketu pripada** i **koji proizvod je u tom redu**.

Zato postoje po dva polja za svaku vezu. Broj je ono što baza stvarno snimi. Objekat pored njega je samo C# pokazivač, da Entity Framework razumije vezu.

| Polje | Šta je | Šta se snima u bazu |
|---|---|---|
| `ProductBundleId` | broj paketa | kolona, strani ključ |
| `ProductBundle` | cijeli objekat paketa u C# | ne, ovo nije kolona |
| `ProductId` | broj proizvoda | kolona, strani ključ |
| `Product` | cijeli objekat proizvoda u C# | ne, ovo nije kolona |

`?` znači da objekat smije biti prazan. Kad praviš stavku, često imaš samo broj, a cijeli proizvod nije učitan u memoriju. To nije greška.

**`ProductBundle` — roditelj.** Jedan paket ima više stavki. Zato na paketu stoji lista `Items`, a na stavci stoji jedan `ProductBundle`. To je veza jedan-prema-više. U konfiguraciji piše `HasOne(...ProductBundle).WithMany(...Items)`. `Cascade` znači: stavka ne može živjeti bez paketa. Ako se paket obriše, idu i njegove stavke.

U handleru se ne upisuje `ProductBundleId = bundle.Id`. Paket je tek napravljen i još nema Id. Upisuje se `ProductBundle = bundle`. EF pri `SaveChanges` prvo sačuva paket, dobije Id, pa taj Id sam upiše u `ProductBundleId` na stavci.

**`Product` — koji proizvod je u redu.** Stavka pokazuje na jedan postojeći proizvod. Na `ProductEntity` se **ne** dodaje lista paketa. Zato u konfiguraciji piše `WithMany()` sa praznim zagradama: „više stavki može pokazivati na isti proizvod, ali proizvod ne drži tu listu kod sebe“. `Restrict` znači: ne možeš obrisati proizvod dok neka stavka još pokazuje na njega.

U handleru se za proizvod upisuje `ProductId = product.Id`, a ne `Product = product`. Proizvod već postoji u bazi i već ima Id, pa je broj dovoljan. Cijena se pročita sa tog proizvoda (`product.Price`) i prepiše u `UnitPrice`. Poslije toga stavka više ne zavisi od žive cijene. Ako se cijena proizvoda kasnije promijeni, snimljena stavka ostaje ista. Zaliha se ne dira.

**`using Market.Domain.Common`** služi samo zato što `BaseEntity` živi u tom namespaceu. Odande stavka dobija `Id`, `IsDeleted`, `CreatedAtUtc` i `ModifiedAtUtc`. `ProductBundleEntity` i `ProductEntity` su u istom namespaceu `Market.Domain.Entities.Catalog`, pa za njih ne treba poseban `using`.
