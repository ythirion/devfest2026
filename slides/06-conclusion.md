---
codeSlide: true
---

# Les 4 préceptes
<div class="flex items-center gap-12">

<div class="flex-1 mt-4 text-base space-y-1.5">

**Précepte 1 : Le bon test ne ment pas**
- [ ] Si je casse le code qu'il couvre, passe-t-il au rouge ?

**Précepte 2 : Le bon test, on le lit**
- [ ] Est-ce que je le comprends en 5 secondes, ou dois-je le déchiffrer ?

**Précepte 3 : Le bon test couvre ce que tu n'as pas pensé à tester**
- [ ] Ne couvre-t-il que les valeurs que j'ai pensé à écrire ?

**Précepte 4 : Le bon test protège l'architecture**
- [ ] Protège-t-il aussi la structure, ou seulement le comportement ?

</div>

<img src="/conclusion/win.webp" class="h-72 w-auto object-contain flex-shrink-0" />

</div>

---
class: minute-ia
---

<div class="mia-bg">

<div class="mia-kicker">La minute IA</div>

<h1 class="mia-title">Quand l'agent écrit le code, qui vérifie ?</h1>

<div class="mia-cols">

<div class="mia-left">
  <img src="/conclusion/agentic-pbt.jpg" class="mia-img" />
  <div class="mia-caption">Chez Claude Code, <b>~90 %</b> du code est écrit et relu par Claude. Sans boucle de vérification, impossible de déléguer à plus d'un ou deux agents.</div>
  <div class="mia-code"><span class="mia-kw">forall</span> (terrain sans galinettes, -1000..0)<br/>→ la partie ne démarre pas</div>
</div>

<div class="mia-right">
  <div class="mia-card" v-click="1">
    <div class="mia-num">1</div>
    <div>
      <div class="mia-card-title">Les cas limites, là où l'agent échoue</div>
      <div class="mia-card-text">Ses exemples ont le même biais que son code : <code>0</code> galinette, jamais <code>-847</code>. Le générateur, lui, n'a pas ce biais.</div>
    </div>
  </div>
  <div class="mia-card" v-click="2">
    <div class="mia-num">2</div>
    <div>
      <div class="mia-card-title">Une règle qui ne peut pas casser</div>
      <div class="mia-card-text">Invariant, aller-retour, idempotence, équivalence : on relit la règle, pas le diff. Elle tient même quand la spec a dérivé.</div>
    </div>
  </div>
  <div class="mia-card" v-click="3">
    <div class="mia-num">3</div>
    <div>
      <div class="mia-card-title">Une boucle qui permet de déléguer</div>
      <div class="mia-card-text">Le contre-exemple réduit est une preuve que l'agent corrige seul. Encore rouge après 3 tours ? Là, un humain intervient.</div>
    </div>
  </div>
  <div class="mia-punch" v-click="4">"Notre job" : définir ce que done veut dire et juger les preuves, plus relire chaque diff ?</div>
</div>

</div>

<a href="https://x.com/addyosmani/status/2122590683055993308" target="_blank" class="mia-source">Addy Osmani : How the Claude Code team thinks about verification ↗ (17/11/2026)</a>

</div>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@500;600&family=Lora:ital,wght@0,400;0,600;1,400&display=swap');

.minute-ia { padding: 0 !important; }
.mia-bg {
  position: absolute; inset: 0;
  background: #faf9f5;
  color: #141413;
  padding: 2.2rem 3.5rem;
  font-family: Lora, Georgia, serif;
}
.mia-kicker {
  display: inline-block;
  font-family: Poppins, Arial, sans-serif; font-weight: 600;
  font-size: 0.8rem; letter-spacing: 0.12em; text-transform: uppercase;
  color: #faf9f5; background: #d97757;
  padding: 0.25rem 0.75rem; border-radius: 999px;
}
.mia-title {
  font-family: Poppins, Arial, sans-serif !important; font-weight: 600 !important;
  font-size: 2.1rem !important; color: #141413 !important;
  margin: 0.7rem 0 1rem !important; line-height: 1.15 !important;
}
.mia-cols { display: flex; gap: 1.6rem; align-items: flex-start; }
.mia-left { width: 42%; flex-shrink: 0; }
.mia-img { width: 100%; border-radius: 10px; }
.mia-caption { font-size: 0.8rem; line-height: 1.4; color: #3d3d3a; margin-top: 0.5rem; }
.mia-code {
  margin-top: 0.8rem; padding: 0.6rem 0.8rem; border-radius: 8px;
  background: #141413; color: #faf9f5; font-family: ui-monospace, Menlo, monospace; font-size: 0.78rem; line-height: 1.5;
}
.mia-kw { color: #d97757; font-weight: 600; }
.mia-right { flex: 1; display: flex; flex-direction: column; gap: 0.6rem; }
.mia-card {
  display: flex; gap: 0.75rem; align-items: flex-start;
  background: #f0eee6; border: 1px solid #e8e6dc; border-radius: 12px; padding: 0.65rem 0.9rem;
}
.mia-num {
  font-family: Poppins, Arial, sans-serif; font-weight: 600; flex-shrink: 0;
  width: 1.6rem; height: 1.6rem; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  background: #141413; color: #faf9f5; font-size: 0.85rem;
}
.mia-card:nth-child(2) .mia-num { background: #d97757; }
.mia-card:nth-child(3) .mia-num { background: #6a9bcc; }
.mia-card-title { font-family: Poppins, Arial, sans-serif; font-weight: 600; font-size: 0.92rem; margin-bottom: 0.2rem; }
.mia-card-text { font-size: 0.8rem; line-height: 1.4; color: #3d3d3a; }
.mia-card-text code { background: #e8e6dc; color: #141413; padding: 0 0.25rem; border-radius: 4px; }
.mia-punch {
  font-family: Poppins, Arial, sans-serif; font-weight: 600; font-size: 0.95rem;
  color: #faf9f5; background: #d97757; border-radius: 10px; padding: 0.6rem 0.9rem;
}
.mia-source {
  position: absolute; left: 3.5rem; bottom: 1.6rem;
  font-family: Poppins, Arial, sans-serif; font-size: 0.85rem;
  color: #d97757 !important; border-bottom: 1px solid #d97757 !important; text-decoration: none;
}
</style>

<!--
Source : Addy Osmani, "How the Claude Code team thinks about verification" (X, 17 nov. 2026)
- ~90 % du code de l'équipe Claude Code est écrit et relu par Claude -> la vérification devient LE sujet
- Boucles de vérification = ce qui permet de déléguer : 1-2 agents sans, des dizaines avec
- 3 tests qui valent l'investissement : E2E (difficiles à tromper), Property, Differential (l'ancien système sert d'oracle)
- Property : les cas limites qu'on oublie, là où les agents échouent ; entrées générées sans le biais de l'agent qui a écrit le code ;
  utile aussi pour les réécritures quand la spec a dérivé. Familles : round-trip, invariants, idempotence, équivalence
- Pièges : tests flaky -> l'agent apprend à relancer au lieu de corriger ; tests lents -> moins de vérifications
- Échec après 3 tours de correction -> l'agent s'arrête et appelle un humain
- "Changes can't modify their own checks" -> lien avec le précepte 1 : un test modifié pour passer au vert ment
- Conclusion de l'article : notre job passe de relire chaque diff à définir le "done" et examiner les preuves
-->

---
class: atelier-slide
---

# À vous de chasser !

<div class="flex items-center gap-8 mt-2">

<div class="flex-1 min-w-0">

Tous les préceptes vus aujourd'hui existent sous forme d'**atelier**, sur le code du Bouchonnois :

- **Énoncés** : une histoire par précepte, à faire seul ou en équipe
- **Guides pas à pas** : chaque étape détaillée, avec les commandes et le code
- **Branches `solutions`** : `histoires/01` à `05`, pour comparer ou repartir d'un état propre

<div class="accent-badge mt-5">Bonus : une 5e histoire, « Le bon test ne s'écrit pas (toujours) à la main », pas vue aujourd'hui</div>

</div>

<div class="relative w-1/2 flex-shrink-0 pb-10">
  <img src="/conclusion/atelier-preview.jpg" class="w-full rounded-lg shadow-xl" />
<br/>
  <a href="https://github.com/ythirion/le-bon-chasseur-le-mauvais-chasseur-et-le-bon-test" target="_blank" class="link-preview link-preview-sm absolute bottom-0 -right-4 whitespace-nowrap">
    <div class="link-preview-title">Le bon chasseur, le mauvais chasseur, et le bon test</div>
    <div class="link-preview-url">github.com/ythirion/le-bon-chasseur-le-mauvais-chasseur-et-le-bon-test</div>
  </a>
</div>

</div>

---
layout: image
image: /conclusion/aoc.webp
link: https://coda-dijon.github.io/advent-2026/
---

---
class: merci-slide
---

# Merci

<div class="flex items-center justify-center gap-12">

<img src="/conclusion/merci.webp" class="w-3/5 rounded-lg" />
<img src="/conclusion/feedback.webp" class="w-1/5 rounded-lg" />

</div>
