---
layout: image
image: /01.le-bon-test-ne-ment-pas/tests-dont-lie.webp
---

---
codeSlide: true
---

# Un test du Bouchonnois

```csharp {all|1|4|6-15|17-18|20-21}{maxHeight:'380px'}
public class TirerSurUneGalinette
{
    [Fact]
    public void EchoueAvecUnChasseurNayantPlusDeBalles()
    {
        // Arrange
        var id = Guid.NewGuid();
        var repository = new PartieDeChasseRepositoryForTests();
        repository.Add(new PartieDeChasse(id, new Terrain("Pitibon sur Sauldre") {NbGalinettes = 3},
        [
            new("Dédé") { BallesRestantes = 20 },
            new("Bernard") { BallesRestantes = 0 },
            new("Robert") { BallesRestantes = 12 }
        ]));
        var service = new PartieDeChasseService(repository, () => DateTime.Now);

        // Act
        var tirerSansBalle = () => service.TirerSurUneGalinette(id, "Bernard");

        // Assert
        Check.ThatCode(tirerSansBalle).Throws<TasPlusDeBallesMonVieuxChasseALaMain>();
    }
}
```

---
codeSlide: true
---

# Et le code de production qu'il exerce ?

```csharp {all|6-7}{maxHeight:'380px'}
public void TirerSurUneGalinette(Guid id, string chasseur)
{
    ...
    if (chasseurQuiTire.BallesRestantes == 0)
    {
        partieDeChasse.Events.Add(new Event(_timeProvider(), 
            $"{chasseur} veut tirer sur une galinette -> T'as plus de balles mon vieux, chasse à la main"));
        _repository.Save(partieDeChasse);

        throw new TasPlusDeBallesMonVieuxChasseALaMain();
    }
    ...
```

<div class="mt-8 text-lg" v-click="1">

Ce système sert avant tout à répondre à une **exigence de traçabilité** : si un randonneur se fait tirer dessus, on doit pouvoir **retracer les événements**.

</div>

---
codeSlide: true
---

# Démo : mutation

<div class="text-lg space-y-3 max-w-2xl">

- On choisit une ligne du code de production
- On la modifie/supprime à la main - c'est notre `mutant`
- On relance la suite de tests

<div class="accent-badge mt-4" v-click="1">Si les tests passent toujours : le mutant a survécu...</div>

</div>

<!--
PartieDeChasseService.cs -> TirerSurUneGalinette (l. 91)
-->

---
layout: section
---

<div class="flex flex-col items-center gap-6 text-center">

# Quoi ?! 

Mais on a 100% de code coverage...

<div class="accent-badge">100% coverage sur tous les fichiers</div>

</div>

---
layout: section
---

<img src="/01.le-bon-test-ne-ment-pas/coverage-service.webp" class="w-3/4 mx-auto rounded-lg" />

---
codeSlide: true
---

# Code Coverage

> La couverture de code mesure quelle portion du code source est **exécutée** par la suite de tests.

```
Code Coverage (%) = ( Lignes exécutées par les tests / Lignes exécutables totales ) × 100
```

<div class="mt-6 space-y-2 text-lg">

- Une couverture **faible** (ex : 10%) prouve qu'on ne teste pas assez ✅
- Une couverture **élevée** (même 100%) ne prouve **pas** qu'on a de bons tests ❌

</div>

---
layout: statement
---

# Code Coverage : bon indicateur négatif, mauvais indicateur positif

<div class="accent-badge mt-6">Le coverage ne dit jamais si ce que tu as testé est bien testé</div>

---
codeSlide: true
---

<div class="flex items-center gap-12">

<div class="flex-1">

# Le Mutation Testing à la rescousse ?

Introduire volontairement un petit bug (un `mutant`) dans le code de production, puis relancer les tests.

```
Mutation Score (%) = ( Mutants tués / Mutants générés ) × 100
```

<div class="mt-6 space-y-2 text-lg">

- Un test échoue → le mutant est **tué** → le comportement est réellement vérifié
- Tous les tests passent → le mutant **survit** → aucun test ne vérifie ce comportement

</div>

</div>

<img src="/01.le-bon-test-ne-ment-pas/mutant.webp" class="w-56 flex-shrink-0 rounded-lg" />

</div>

---
layout: section
---

<div class="flex items-center gap-12">

<div class="flex-1">

# Stryker : trouve des mutants pour nous

```bash
dotnet tool install -g dotnet-stryker
```

```bash
cd src
dotnet stryker
```

</div>

<div class="flex flex-col items-center gap-4 flex-shrink-0 w-72">

<img src="/01.le-bon-test-ne-ment-pas/stryker.webp" class="w-full rounded-lg" />

<a href="https://stryker-mutator.io/docs/stryker-net/introduction/" target="_blank" class="link-preview w-full">
  <div class="link-preview-title">Stryker.NET</div>
  <div class="link-preview-url">stryker-mutator.io/docs/stryker-net</div>
</a>

</div>

</div>

---
layout: section
---

# Exemples de Mutators

<div class="flex flex-row items-center justify-center gap-4">
  <img src="/01.le-bon-test-ne-ment-pas/arithmetic-mutators.webp" class="w-1/3 rounded-lg" />
  <img src="/01.le-bon-test-ne-ment-pas/logical-mutators.webp" class="w-1/3 rounded-lg" />
  <img src="/01.le-bon-test-ne-ment-pas/removal-mutators.webp" class="w-1/3 rounded-lg" />
</div>

<a href="https://stryker-mutator.io/docs/stryker-net/mutations/" target="_blank" class="link-preview link-preview-sm mt-6 mx-auto w-fit">
  <div class="link-preview-title">Mutators</div>
  <div class="link-preview-url">stryker-mutator.io/docs/stryker-net/mutations</div>
</a>

---
layout: section
---

# Rapport de mutation

<img src="/01.le-bon-test-ne-ment-pas/sample-report.webp" class="mx-auto rounded-lg" />

---
layout: section
---

# Removal / Statement mutation

<div class="flex flex-col items-center gap-4">
  <img src="/01.le-bon-test-ne-ment-pas/statement-mutation1.webp" class="rounded-lg" />
</div>

---
codeSlide: true
---

# Comment tuer un mutant ?

<div class="flex gap-6 items-start">

<div class="w-2/3" style="--slidev-code-font-size: 0.62rem; --slidev-code-line-height: 1.45;">

```csharp {all|4,14|19|20-24}
[Fact]
public void EchoueAvecUnChasseurNayantPlusDeBalles()
{
    var now = new DateTime(2024, 6, 6, 14, 50, 45);
    var id = Guid.NewGuid();
    var repository = new PartieDeChasseRepositoryForTests();
    repository.Add(new PartieDeChasse(id,
        new Terrain("Pitibon sur Sauldre") { NbGalinettes = 3 },
        [
            new("Dédé") { BallesRestantes = 20 },
            new("Bernard") { BallesRestantes = 0 },
            new("Robert") { BallesRestantes = 12 }
        ]));
    var service = new PartieDeChasseService(repository, () => now);
    var tirerSansBalle = () => service.TirerSurUneGalinette(id, "Bernard");

    Check.ThatCode(tirerSansBalle).Throws<TasPlusDeBallesMonVieuxChasseALaMain>();

    var events = repository.SavedPartieDeChasse()!.Events;
    Check.That(events).HasSize(1);
    Check.That(events[0])
        .IsEqualTo(new Event(now,
            "Bernard veut tirer sur une galinette -> " +
            "T'as plus de balles mon vieux, chasse à la main"));
}
```

</div>

<div class="flex-1 space-y-4">

<div v-click="1">

**1. Figer le temps** : `() => now` plutôt que `() => DateTime.Now`, pour pouvoir comparer un `Event`

</div>

<div v-click="2">

**2. Relire la partie sauvegardée** : si `_repository.Save` disparaît, plus de partie à relire

</div>

<div v-click="3">

**3. Vérifier l'événement émis** : s'il disparaît ou change de message, le test échoue

</div>

<div v-click="4" class="accent-badge">On relance Stryker : le mutant est tué</div>

</div>

</div>

<!--
- Le test existant ne vérifiait que le type de l'exception
- Les mutants tués : statement mutation sur `Events.Add` et `_repository.Save` (l. 91-93), string mutation sur le message de l'événement
- Même stratégie sur les tests voisins (`EchoueCarLeChasseurNestPasDansLaPartie` -> `.WithMessage(...)` + `Check.That(repository.SavedPartieDeChasse()).IsNull()`)
-->
---
layout: image
image: /01.le-bon-test-ne-ment-pas/a-few-minutes-later.webp
---

---
layout: section
---

# Plus de mutants !

<img src="/01.le-bon-test-ne-ment-pas/mutation-100.webp" class="mx-auto rounded-lg" />

---
codeSlide: true
---

# Ce qu'il faut retenir

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Code Coverage
Métrique **quantitative**

Combien de lignes/branches sont *exécutées* par les tests

</div>

<div>

### Mutation Testing
Métrique **qualitative**

En quoi ce qui est exécuté est réellement *vérifié* par les tests

</div>

</div>

<div class="mt-8 text-lg space-y-2">

- Permet de jauger la **qualité** de nos tests
- Permet aussi d'identifier des **cas limites** auxquels on n'avait pas pensé

</div>

<div class="accent-badge mt-6">Lent à exécuter</div>
