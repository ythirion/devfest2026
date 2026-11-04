---
layout: image
image: 05.le-bon-test-protege-larchitecture/cover.webp
---

---
layout: statement
---

# J'ai déjà retrouvé un connecteur Kafka en plein cœur d'un Domain Model...

---
codeSlide: true
---

# Le Bouchonnois et ailleurs ?

<div class="text-lg space-y-2 mt-4">

- Jour 1 : une belle archi, co-construite, ultra clean
  - Le projet grossit, les devs tournent, les cas d'usage se complexifient
- Résultat : tout dépend de tout, plus personne ne mesure l'impact d'un changement

</div>

<div class="accent-badge mt-6">Coder les règles, les vérifier en continu éviterait ce genre de situation</div>

<!-- exactement ce qui a manqué au Kafka du dessus -->

---
layout: statement
---

# Comment garantir la pérennité de nos principes / guidances d'architecture ?

---
layout: section
---

# Le concept : Architecture (Unit) Tests

<div class="flex items-center gap-12">

<div class="flex-1">


Une règle de conception - une frontière entre couches, un sens de dépendance - vérifiée automatiquement, à chaque run, exactement comme n'importe quel autre test.

</div>

<a href="https://xtrem-tdd.netlify.app/Flavours/Architecture/archunit" target="_blank" class="link-preview flex-shrink-0">
  <div class="link-preview-title">Architecture Unit Tests</div>
  <div class="link-preview-url">xtrem-tdd.netlify.app/Flavours/Architecture/archunit</div>
</a>

</div>

---
layout: section
---

# Onion Architecture

<img src="/05.le-bon-test-protege-larchitecture/onion.webp" class="w-2/5 mx-auto rounded-lg" />

<div class="text-center mt-4">Le <code>Domain Model</code> au centre - les couches externes en dépendent, jamais l'inverse</div>

---
layout: section
---

# Ports & Adapters

<img src="/05.le-bon-test-protege-larchitecture/hexagonal.webp" class="w-3/5 mx-auto rounded-lg" />

<div class="text-center mt-4">Un <code>Port</code> (l'interface) appartient au <code>Domain</code> - seul un <code>Adapter</code> concret appartient à l'infrastructure</div>

<a href="https://xtrem-tdd.netlify.app/Flavours/Architecture/clean-architecture" target="_blank" class="link-preview link-preview-sm absolute top-1 right-1">
  <div class="link-preview-title">Clean Architecture</div>
  <div class="link-preview-url">xtrem-tdd.netlify.app/Flavours/Architecture/clean-architecture</div>
</a>

---
layout: section
---

<div class="flex items-center gap-12">

<div class="flex-1">

# ArchUnitNET

```bash
dotnet add package TngTech.ArchUnitNET.xUnit
```

```csharp
using ArchUnitNET.Fluent;
using ArchUnitNET.Loader;
using ArchUnitNET.xUnit;
using static ArchUnitNET.Fluent.ArchRuleDefinition;
```

</div>

<a href="https://github.com/TNG/ArchUnitNET" target="_blank" class="link-preview flex-shrink-0">
  <div class="link-preview-title">ArchUnitNET</div>
  <div class="link-preview-url">github.com/TNG/ArchUnitNET</div>
</a>

</div>

---
codeSlide: true
---

# Le Domain ne dépend de rien d'autre...

```csharp {1-16|18-22}{maxHeight:'340px'}
private static GivenTypesConjunctionWithDescription ApplicationServices() =>
    ArchUnitExtensions.TypesInAssembly().And()
        .ResideInNamespaceMatching(".*Service.*")
        .As("Application Services");

private static GivenTypesConjunctionWithDescription DomainModel() =>
    ArchUnitExtensions.TypesInAssembly().And()
        .ResideInNamespaceMatching(".*Domain.*")
        .As("Domain Model");

private static GivenTypesConjunctionWithDescription Infrastructure() =>
    ArchUnitExtensions.TypesInAssembly().And()
        .ResideInNamespaceMatching(".*Repository.*")
        .As("Infrastructure");

[Fact]
public void DomainModelRules() =>
    DomainModel().Should()
        .NotDependOnAny(ApplicationServices()).AndShould()
        .NotDependOnAny(Infrastructure())
        .Check();
```

---
codeSlide: true
---

# Démo

<v-click>

```csharp
// Ajout temporaire dans PartieDeChasse.cs
public class PartieDeChasse
{
    public Terrain? Terrain { get; set; }
    private PartieDeChasseService? _service; // <- vrai couplage, cette fois
    ...
}
```

```text
FailedArchRuleException:
	Bouchonnois.Domain.PartieDeChasse does depend on "Bouchonnois.Service.PartieDeChasseService"
```

<div class="mt-4 text-lg">Rouge, avec un message qui pointe la classe et la dépendance en cause. On retire le champ temporaire, on revient au vert.</div>

</v-click>

<!--
DÉMO (repo atelier, branche `histoires/05.le-bon-test-protege-larchitecture`)
1. Montrer `src/Bouchonnois.Tests/Architecture/ArchitectureRules.cs` : `ArchUnitExtensions` (ArchLoader sur l'assembly de `PartieDeChasseService`) + `DomainModelRules`
2. Lancer `DomainModelRules` : VERT
   (sur `main`, le `using Bouchonnois.Service;` mort de `PartieDeChasse.cs` l. 1 ne fait pas échouer la règle : ArchUnitNET lit le compilé, pas le source)
3. Casser volontairement : dans `src/Bouchonnois/Domain/PartieDeChasse.cs`, ajouter un champ
   `private PartieDeChasseService? _service;` (+ `using Bouchonnois.Service;` si absent)
4. Relancer : ROUGE -> `Bouchonnois.Domain.PartieDeChasse does depend on "Bouchonnois.Service.PartieDeChasseService"`
5. Retirer le champ, revenir au vert. "Never trust a test you haven't seen fail"
-->


---
codeSlide: true
---

# Des règles d'équipe

```csharp {1-6|8-15|17-22}{maxHeight:'340px'}
[Fact]
public void NoGetMethodShouldReturnVoid() =>
    Methods()
        .HaveNameMatching("Get[A-Z].*").Should()
        .NotHaveReturnType(typeof(void))
        .Check();

[Fact]
public void IserAndHaserShouldReturnBooleans() =>
    Methods()
        .HaveNameMatching("Is[A-Z].*").Or()
        .HaveNameMatching("Has[A-Z].*").Should()
        .HaveReturnType(typeof(bool))
        .WithoutRequiringPositiveResults()
        .Check();

[Fact]
public void InterfacesShouldStartWithI() =>
    InterfaceTypes().Should()
        .HaveNameMatching("^I[A-Z].*")
        .Because("C# convention...")
        .Check();
```

<div class="mt-4 text-lg"><code>WithoutRequiringPositiveResults()</code> : un Given vide n'est pas toujours un signe que la règle est inutile - certaines conventions restent "vides" pendant des mois, prêtes à réagir.</div>

---
codeSlide: true
---

# Ce qu'il faut retenir

<div class="mt-4 text-lg space-y-2">

- Un `Architecture Test` protège la **structure**, pas le comportement
- Il garantit dans le temps le respect des principes/guidances d'architecture - pas juste au moment où l'archi a été dessinée
- En complément de l'analyse statique de code (`SonarCloud`, ...), pas à sa place : elle regarde le code, lui regarde les dépendances entre composants

</div>

<div class="accent-badge mt-6">Le bon test protège l'architecture - et entretient la confiance qu'on lui porte</div>
