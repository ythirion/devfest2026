---
layout: image
image: 04.le-bon-test-couvre-ce-que-tu-nas-pas-pense-a-tester/le-bon-test-couvre-ce-que-tu-nas-pas-imagine.webp
---

---
codeSlide: true
---

# Un exemple, c'est un point. La règle, c'est une droite.

```csharp {all}
[Fact]
public Task AvecPlusieursChasseurs()
{
    var command = DémarrerUnePartieDeChasse()
        .Avec((Chasseurs.Dédé, 20), (Chasseurs.Bernard, 8), (Chasseurs.Robert, 12))
        .SurUnTerrainRicheEnGalinettes(3);

    PartieDeChasseService.Demarrer(command.Terrain, command.Chasseurs);

    return Verify(Repository.SavedPartieDeChasse())
        .DontScrubDateTimes();
}
```

<div class="mt-6 text-lg">3 chasseurs nommés, un terrain à 3 galinettes.</div>

<div class="accent-badge mt-6" v-click="1">Est-ce que ce sont ces valeurs précises qui comptent OU une règle plus générale qu'elles illustrent ?</div>

---
layout: statement
---

# Un seul test avec des exemples fixes ne peut te dire que : "ça marche pour ces valeurs-là"

---
layout: section
---

<div class="relative mx-auto bg-white rounded-xl text-[#1b3b32]" style="width: 640px; height: 360px; font-family: Quicksand, sans-serif;">
  <div class="absolute flex items-center gap-1 rounded-lg overflow-hidden pr-2" style="top: 18px; right: 40px; height: 56px; background: #456a91;">
    <img src="/04.le-bon-test-couvre-ce-que-tu-nas-pas-pense-a-tester/pbt-logo.png" style="height: 56px;" />
    <span class="text-white font-bold text-sm">PBT</span>
  </div>
  <!-- axes -->
  <div class="absolute bg-[#1b3b32]" style="left: 70px; top: 16px; width: 2px; height: 290px;"></div>
  <div class="absolute" style="left: 65px; top: 8px; border-left: 6px solid transparent; border-right: 6px solid transparent; border-bottom: 10px solid #1b3b32;"></div>
  <div class="absolute bg-[#1b3b32]" style="left: 70px; top: 304px; width: 540px; height: 2px;"></div>
  <div class="absolute" style="left: 606px; top: 299px; border-top: 6px solid transparent; border-bottom: 6px solid transparent; border-left: 10px solid #1b3b32;"></div>
  <!-- libellés des axes -->
  <div class="absolute text-xs font-bold" style="left: 12px; top: 20px;">Complet</div>
  <div class="absolute text-xs font-bold" style="left: 12px; top: 290px;">Partiel</div>
  <div class="absolute text-xs font-bold text-center" style="left: -95px; top: 150px; width: 250px; transform: rotate(-90deg);">Nombre d'entrées possibles couvertes</div>
  <div class="absolute text-xs font-bold" style="left: 80px; top: 312px;">Faible</div>
  <div class="absolute text-xs font-bold" style="left: 560px; top: 312px;">Élevée</div>
  <div class="absolute text-sm font-bold text-center" style="left: 70px; top: 330px; width: 540px;">Conformité métier</div>
  <!-- quadrants -->
  <div class="absolute rounded-md p-3" style="left: 80px; top: 18px; width: 260px; height: 96px; background: #fde9b8; border: 2px solid #f2c14e;">
    <div class="font-bold text-lg">Aléatoire</div>
    <div class="text-xs mt-1">- Fuzzing<br/>- Monkey testing</div>
  </div>
  <div class="absolute rounded-md p-3 flex flex-col justify-between" style="left: 80px; top: 122px; width: 260px; height: 174px; background: #d5e8d4; border: 2px solid #5f9a5c;">
    <div>
      <div class="font-bold text-lg">Analyse statique</div>
      <div class="text-xs mt-1">- Fuites mémoire<br/>- Mémoire non initialisée<br/>- Conversions dangereuses</div>
    </div>
    <div class="text-xs">- Compilation<br/>- Variables inutilisées</div>
  </div>
  <div class="absolute rounded-md p-3" style="left: 350px; top: 196px; width: 250px; height: 100px; background: #f8d8c8; border: 2px solid #dd7a4c;">
    <div class="font-bold text-lg">Basés sur des exemples</div>
    <div class="text-xs mt-1">- Tests unitaires<br/>- Tests d'UI<br/>- Tests de recette</div>
  </div>
</div>

<div class="text-center mt-4">Les tests <code>example-based</code> couvrent bien la conformité métier, mal l'espace des entrées possibles</div>

---
layout: section
---
# Le concept : Property-Based Testing

<div class="flex items-center gap-12">

<div class="flex-1">


On fixe une **règle** censée être vraie pour *toute* entrée valide, puis on laisse un framework **générer** des dizaines d'entrées aléatoires pour essayer de la mettre en défaut.

</div>

<a href="https://xtrem-tdd.netlify.app/Flavours/Testing/pbt/" target="_blank" class="link-preview flex-shrink-0">
  <div class="link-preview-title">Property-Based Testing</div>
  <div class="link-preview-url">xtrem-tdd.netlify.app/Flavours/Testing/pbt</div>
</a>

</div>

---
layout: section
---

<div class="relative mx-auto bg-white rounded-xl text-[#1b3b32]" style="width: 780px; height: 340px; font-family: Quicksand, sans-serif;">
  <!-- flèches -->
  <svg class="absolute inset-0" width="780" height="340">
    <defs>
      <marker id="pbt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M0,0 L10,5 L0,10 z" fill="context-stroke" />
      </marker>
    </defs>
    <line x1="200" y1="60" x2="262" y2="98" stroke="#1b3b32" stroke-width="2.5" marker-end="url(#pbt-arrow)" />
    <line x1="574" y1="110" x2="548" y2="110" stroke="#dd7a4c" stroke-width="2.5" marker-end="url(#pbt-arrow)" />
    <line x1="215" y1="156" x2="262" y2="156" stroke="#456a91" stroke-width="2.5" marker-end="url(#pbt-arrow)" />
    <line x1="470" y1="266" x2="470" y2="224" stroke="#5f9a5c" stroke-width="2.5" marker-end="url(#pbt-arrow)" />
  </svg>
  <!-- la propriété -->
  <div class="absolute font-mono text-lg">
    <div class="absolute flex items-center px-2 rounded whitespace-nowrap" style="left: 270px; top: 90px; height: 40px; border: 3px solid #1b3b32;"><b>pour tout</b></div>
    <div class="absolute flex items-center px-2 rounded whitespace-nowrap" style="left: 395px; top: 90px; height: 40px; border: 3px solid #dd7a4c;">(x, y, ...)</div>
    <div class="absolute flex items-center px-2 rounded whitespace-nowrap" style="left: 270px; top: 136px; width: 470px; height: 40px; border: 3px solid #456a91;"><b class="text-[#456a91]">tel que</b>&nbsp;précondition(x, y, ...)&nbsp;<b class="text-[#456a91]">est vraie</b></div>
    <div class="absolute flex items-center px-2 rounded whitespace-nowrap" style="left: 270px; top: 182px; width: 470px; height: 40px; border: 3px solid #5f9a5c;"><b class="text-[#5f9a5c]">propriété</b>&nbsp;(x, y, ...)&nbsp;<b class="text-[#5f9a5c]">est satisfaite</b></div>
  </div>
  <!-- annotations -->
  <div class="absolute text-sm font-bold" style="left: 30px; top: 42px; width: 190px;">l'exécuter plusieurs fois</div>
  <div class="absolute text-sm font-bold text-[#dd7a4c] leading-tight" style="left: 578px; top: 78px; width: 190px;">générer des entrées aléatoires<div class="text-xs font-normal">selon les générateurs définis</div></div>
  <div class="absolute text-sm font-bold text-[#456a91]" style="left: 20px; top: 140px; width: 190px;">vérifier les préconditions<div class="text-xs font-normal">Échec : pas une erreur, l'entrée est ignorée</div></div>
  <div class="absolute text-sm font-bold text-[#5f9a5c] text-center" style="left: 320px; top: 270px; width: 300px;">exécuter le prédicat<div class="text-xs font-normal">Échec : un contre-exemple, que l'on essaie de réduire (shrinking)</div></div>
</div>

---
layout: section
hide: true
---

<img src="/04.le-bon-test-couvre-ce-que-tu-nas-pas-pense-a-tester/pbt-generator.webp" class="w-2/5 mx-auto rounded-lg" />

<div class="text-center mt-4">Un <code>Generator</code> produit les entrées, un <code>Shrinker</code> réduit l'entrée qui a fait échouer la propriété au plus petit cas possible</div>

---
layout: section
---

<div class="flex items-center gap-12">

<div class="flex-1">

# FsCheck

```bash
dotnet add package FsCheck.Xunit
```

```csharp
using FsCheck.Fluent;
using FsCheck.Xunit;
```

</div>

<a href="https://fscheck.github.io/FsCheck/Properties.html" target="_blank" class="link-preview flex-shrink-0">
  <div class="link-preview-title">FsCheck</div>
  <div class="link-preview-url">fscheck.github.io/FsCheck/Properties.html</div>
</a>

</div>

---
codeSlide: true
---

# Écrire une propriété : l'addition

<div class="text-lg mb-2">On annote avec <code>[Property]</code>, on retourne une <code>Property</code> - un prédicat passé à <code>.ToProperty()</code>. FsCheck génère lui-même les paramètres.</div>

```csharp {all|11-14}
// Commutativité : l'ordre des termes n'a pas d'importance -> 2 + 3 = 3 + 2
[Property]
public Property Commutativity(int x, int y) =>
    (Add(x, y) == Add(y, x)).ToProperty();

// Associativité : peu importe comment on regroupe les additions -> (x + 1) + 1 = x + 2
[Property]
public Property Associativity(int x) =>
    (Add(Add(x, 1), 1) == Add(x, 2)).ToProperty();

// Élément neutre : ajouter 0 laisse le nombre inchangé -> x + 0 = x
[Property]
public Property Identity(int x) =>
    (Add(x, 0) == x).ToProperty();
```

---
layout: section
---

# Quelles propriétés identifier ?

<img src="/04.le-bon-test-couvre-ce-que-tu-nas-pas-pense-a-tester/demarrer-example-mapping.webp" class="w-3/5 mx-auto rounded-lg mt-4" />

---
codeSlide: true
---

# Démarrer une partie : identifier la règle

```text
forall (terrain avec des galinettes, groupe de chasseurs tous armés)
La partie de chasse doit démarrer avec succès
```

<div class="mt-6 text-lg space-y-2">

- Peu importe le nom du terrain ou des chasseurs
- Peu importe leur nombre
- Seule compte la précondition : au moins 1 galinette, au moins 1 balle chacun

</div>

---
codeSlide: true
---

# Les générateurs

```csharp {all|4-7}{maxHeight:'380px'}
private static FsCheck.Gen<string> NomGenerator()
    => ArbMap.Default.GeneratorFor<string>().Where(nom => !string.IsNullOrWhiteSpace(nom));

private static FsCheck.Arbitrary<(string nom, int nbGalinettes)> TerrainRicheEnGalinettesGenerator()
    => (from nom in NomGenerator()
        from nbGalinettes in Gen.Choose(1, 1000)
        select (nom, nbGalinettes)).ToArbitrary();

private static FsCheck.Gen<(string nom, int nbBalles)> ChasseurArméGenerator()
    => from nom in NomGenerator()
        from nbBalles in Gen.Choose(1, 1000)
        select (nom, nbBalles);

private static FsCheck.Arbitrary<List<(string nom, int nbBalles)>> GroupeDeChasseursArmésGenerator()
    => (from nbChasseurs in Gen.Choose(1, 50)
        from chasseurs in Gen.ListOf(ChasseurArméGenerator(), nbChasseurs)
        select chasseurs).ToArbitrary();
```

---
codeSlide: true
---

# La propriété

```csharp {all}{maxHeight:'380px'}
[Property]
public FsCheck.Property Sur1TerrainAvecGalinettesEtDesChasseursArmésLaPartieDémarre()
    => Prop.ForAll(
        TerrainRicheEnGalinettesGenerator(),
        GroupeDeChasseursArmésGenerator(),
        (terrain, chasseurs) =>
        {
            var id = PartieDeChasseService.Demarrer(terrain, chasseurs);
            return Repository.SavedPartieDeChasse()!.Id == id;
        });
```

<div class="mt-6 text-lg">1 seul test qui vaut, à lui seul, des dizaines d'exécutions de <code>Demarrer</code> avec des entrées différentes à chaque run.</div>

---
layout: statement
---

# Les cas non-passants aussi sont des propriétés

---
codeSlide: true
---

# Sans galinettes

```csharp {all|1-5|10-11|13-16}
private static FsCheck.Arbitrary<(string nom, int nbGalinettes)> TerrainSansGalinettesGenerator()
    => (from nom in NomGenerator()
        // On généralise au-delà de 0 : n'importe quelle valeur "pas au moins 1" doit échouer
        from nbGalinettes in Gen.Choose(-1000, 0)
        select (nom, nbGalinettes)).ToArbitrary();

[Property]
public FsCheck.Property SurNImporteQuelTerrainSansGalinettesLaPartieNeDémarrePas()
    => Prop.ForAll(
        TerrainSansGalinettesGenerator(),
        GroupeDeChasseursArmésOuVideGenerator().ToArbitrary(),
        (terrain, chasseurs) =>
            EchoueAvec<ImpossibleDeDémarrerUnePartieSansGalinettes>(
                terrain,
                chasseurs,
                savedPartieDeChasse => savedPartieDeChasse == null));
```

<div class="mt-4 text-lg">Le code original ne vérifiait que <code>0</code> galinette. La propriété teste aussi <code>-1</code>, <code>-847</code>, ... - des cas que personne n'aurait pensé à écrire à la main.</div>

---
codeSlide: true
---

Complémentaire avec des tests d'exemples

```csharp {all|3-15|18-28|32-41}{maxHeight:'340px'}
public class DemarrerUnePartieDeChasse : PartieDeChasseServiceTest
{
    // Exemple-based test
    [Fact]
    public Task AvecPlusieursChasseurs()
    {
        var command = DémarrerUnePartieDeChasse()
            .Avec((Chasseurs.Dédé, 20), (Chasseurs.Bernard, 8), (Chasseurs.Robert, 12))
            .SurUnTerrainRicheEnGalinettes(3);

        PartieDeChasseService.Demarrer(command.Terrain, command.Chasseurs);

        return Verify(Repository.SavedPartieDeChasse())
            .DontScrubDateTimes();
    }
    ...
    
    // PBT : cas passant
    [Property]
    public FsCheck.Property Sur1TerrainAvecGalinettesEtDesChasseursArmésLaPartieDémarre()
        => Prop.ForAll(
            TerrainRicheEnGalinettesGenerator(),
            GroupeDeChasseursArmésGenerator(),
            (terrain, chasseurs) =>
            {
                var id = PartieDeChasseService.Demarrer(terrain, chasseurs);
                return Repository.SavedPartieDeChasse()!.Id == id;
            });

    ...
    
    // PBT : cas non passants
    [Property]
    public FsCheck.Property SansChasseursSurNImporteQuelTerrainRicheEnGalinettes()
        => Prop.ForAll(
            TerrainRicheEnGalinettesGenerator(),
            terrain =>
                EchoueAvec<ImpossibleDeDémarrerUnePartieSansChasseur>(
                    terrain,
                    [],
                    savedPartieDeChasse => savedPartieDeChasse == null));
    ...
```

<div class="accent-badge mt-4">Pas un remplacement</div>

---
codeSlide: true
---

# Ce qu'il faut retenir

<div class="mt-4 text-lg space-y-2">

- Une règle générale, pas une valeur : `forall(x, y, ...) la propriété tient`
- Les cas passants **et** les cas d'échec se prêtent aux propriétés
- Une propriété qui échoue se réduit (`shrinking`) au plus petit cas qui casse encore

</div>

<div class="accent-badge mt-6">Le bon test couvre ce que tu n'as pas pensé à tester</div>
