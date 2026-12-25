<h1 align="center">Crust</h1>

<p align="center"><strong>Un langage pour des programmes Solana dont on peut vérifier les règles.</strong></p>

<p align="center">
  <a href="https://studio.crust.trade/#program=agent_budget"><strong>Essayer dans le navigateur</strong></a>
  · <a href="#quickstart"><strong>Démarrage rapide</strong></a>
  · <a href="../INDEX.md">Documentation</a>
  · <a href="#benchmarks">Mesures</a>
  · <a href="https://bounty.crust.trade/contribute"><strong>Contribuer</strong></a>
  · <a href="https://crust.trade">Site web</a>
  · <a href="https://x.ai/bot/ndRfSS3Jj4l3F8qHm-5KO"><strong>Crust Bot sur Grok</strong></a>
  · <a href="https://discord.gg/GHHR4vXNk">Discord</a>
  · <a href="https://x.com/crustlanguage">X</a>
</p>

<p align="center">
  <a href="https://bounty.crust.trade/contribute"><img src="https://bounty.crust.trade/api/board.svg" alt="Tableau en direct des primes Crust : places ouvertes, actives, acceptées et payées, et les comptes GitHub qui y travaillent. Les mêmes données figurent dans BOUNTIES.md." width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml/badge.svg" alt="Preview checks"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml/badge.svg" alt="x402 settlement"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml/badge.svg" alt="CTC1 developer preview"></a>
</p>

Écrivez un programme et ses règles dans un seul fichier `.crust`. Crust le compile en sBPF v3 et prouve les règles sur les octets compilés avec le solveur Z3. Chaque résultat s'accompagne d'un reçu qui indique ce qui a été vérifié et ce qui ne l'a pas été.

> [!IMPORTANT]
> Crust est une préversion pour développeurs. Il est open source sous [Apache 2.0](../../LICENSING.md) (en anglais), y compris pour un usage commercial. Il n'a pas fait l'objet d'un audit indépendant : ne lui confiez pas encore de fonds réels.

## Voir le résultat

Une limite de dépenses pour un agent d'IA. [Ouvrez-la dans Studio](https://studio.crust.trade/#program=agent_budget), prouvez-la, puis cassez-la :

```crust
account Budget {
    owner: key,
    agent: key,
    limit: u64,
    spent: u64,

    always spent <= limit;
    always owner == old(owner);
}

instruction spend(budget: mut Budget, agent: signer, amount: u64) {
    require agent == budget.agent;
    require amount > 0;
    require amount <= budget.limit - budget.spent;
    budget.spent = budget.spent + amount;
    ensure budget.spent == old(budget.spent) + amount;
}
```

`crust program` prouve chaque `always` et chaque `ensure` pour toutes les entrées possibles, ou vous montre une entrée qui en viole un. Cet extrait fait partie du [programme de départ](../../examples/programs/agent_budget.crust).

<a id="crust-for-solanasvm-developers"></a>

<a id="quickstart"></a>

## Démarrage rapide

Linux ou macOS, Python 3.10 ou plus récent. Aucun portefeuille ni point d'accès RPC n'est nécessaire.

```bash
curl -fsSL https://crust.trade/install.sh | sh
crust new solana-program --out my_program.crust
crust program my_program.crust --out-dir build
```

Vous obtenez le programme, son IDL et un reçu de preuve. [`install.sh`](../../install.sh) n'installe que pour l'utilisateur courant et n'utilise jamais sudo. Ajoutez `-s -- --lean` pour les spécifications Lean, ou `-s -- --uninstall` pour le retirer.

Depuis une copie du dépôt, utilisez `./crust` et installez vous-même le solveur :

```bash
python3 -m pip install z3-solver==5.5.0
./crust new solana-program --out my_program.crust
./crust program my_program.crust --out-dir build
```

| Étape suivante | Guide |
| --- | --- |
| Nouveau sur Solana | [Commencer ici](https://crust.trade/start), [guide du débutant](../beginners-guide.md), [guide en cinq minutes](../FIVE-MINUTES.md), [démarrage rapide en anglais simple](../../GETTING_STARTED.md) |
| Vous venez d'une autre chaîne | [Partir de la chaîne que vous connaissez](../COMING-FROM.md) |
| Vous créez une application | [SDK Python et TypeScript](../../sdk/README.md) |
| Vous travaillez avec un agent d'IA | [Runbook](../../CRUST.md), [fichier de skill](../../SKILL.md) ou le serveur MCP à `https://crust.trade/mcp` |

## Ce que vous pouvez faire

| Je veux | Commande | Guide |
| --- | --- | --- |
| Écrire un programme Solana et prouver ses règles | `crust program` | [Écrire un programme](../write-a-program.md) |
| Prouver une conception en Lean 4 avant de l'écrire | `crust prove`, `crust verify` | [Chaîne d'outils](../crust-toolchain.md) |
| Trouver ou écarter un bogue dans une fonction C | `crust prove-c`, `crust verify-c` | [Exemple Crust-C](../../fixtures/crust-c/swap_quote/README.md) |
| Compiler l'une des 14 cibles natives sBPF v3 | `crust compile` | [Langage et cibles](../language.md) |
| Vérifier un `.so` compilé | `crust verify-artifact` | [Vérifier un artefact](../verify-artifact.md) |
| Voir où vont les unités de calcul | `crust cu-report`, `crust bench` | [Rapport CU](../cu-report.md), [bench](../crust-bench.md) |
| Convertir des IDL et générer des clients | `crust idl-import`, `idl-export`, `client-gen` | [IDL](../anchor-idl.md), [clients](../client-gen.md) |
| Travailler avec des programmes Rootbit | `crust rootbit-compile`, `rootbit-audit` | [Pont Rootbit](../rootbit-bridge.md) |

`crust program` compile et prouve en une seule étape. Les autres commandes sont séparées : prouver une spécification ne la compile pas, et `crust compile` ne prouve rien.

<details>
<summary><strong>Comment les flux de travail séparés s'articulent</strong></summary>

<p align="center">
  <img src="../assets/readme-lanes.svg" alt="Trois flux de travail séparés. Prouver le modèle : spécification, prove, reçu, verify. Compiler et vérifier le programme : noyau, compile, verify-artifact, bench. Générer des clients : ABI ou IDL, idl-export, client-gen." width="100%">
  <img src="../assets/readme-hero.svg" alt="La spécification usdc_checkout a 3 obligations sur 3 prouvées au niveau du modèle." width="100%">
</p>

La seconde image est [`usdc_checkout.crust`](../../chains/demos/usdc_checkout.crust), une spécification sans programme derrière, vérifiée par Lean.

</details>

## Crust Model Check

Exécutez [Crust Model Check](https://github.com/marketplace/actions/crust-model-check) à chaque pull request. Enregistrez ceci sous `.github/workflows/crust.yml` et faites pointer `spec` vers votre fichier :

```yaml
name: Crust Model Check
on: [pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - uses: Solizardking/Crust@1ff00474c9c938ec1839e149b9ee8eb79171d806
        id: crust
        with:
          mode: check
          spec: specs/payment.crust
      - run: echo "Evidence = ${{ steps.crust.outputs.fidelity }}"
```

L'exemple fixe l'action sur un commit précis. Un `check` réussi indique `source-check-only` et n'exécute pas Lean. L'action peut aussi compiler des spécifications et prouver un programme compilé. Pour obtenir des preuves, installez `z3-solver` et définissez `require-proved: 'true'` ; sans les deux, une réussite n'est pas une preuve. Voir [le guide de l'action](../github-action.md).

**Pas de code Crust dans votre projet ?** `mode: receipt` fonctionne dans n'importe quel dépôt Solana. Il enregistre ce que chaque exécution a compilé et ne demande ni portefeuille, ni clé, ni RPC. [L'ajouter en une étape](../build-receipt.md#add-it-to-your-repository).

<a id="what-is-proved"></a>

## Ce qui est prouvé

Une preuve ne couvre que ce qu'elle nomme. Voici les types de preuves de ce dépôt, et où chacun s'arrête.

| Preuve | Ce qu'elle couvre | Ce qu'elle ne couvre pas | Exemple |
| --- | --- | --- | --- |
| **Preuve de programme** | Z3 montre que les octets compilés correspondent à votre source et que chaque règle écrite tient pour toutes les entrées | Les règles que vous n'avez pas écrites, les unités de calcul, l'environnement d'exécution | [Écrire un programme](../write-a-program.md#what-is-proved) |
| **Preuve de modèle** | Lean 4 vérifie des énoncés sur la spécification | Le programme compilé | [x402 settlement](../x402-settlement.md) : 19 obligations sur 19 |
| **Preuve sur le sous-ensemble C** | Lean 4 vérifie une fonction C dans le modèle C11 de Crust | Le code machine produit par un compilateur C | [`swap_quote`](../../fixtures/crust-c/swap_quote/README.md) : trouve un dépassement et prouve la correction |
| **Vérification du bytecode** | Z3 ne trouve aucune entrée pour laquelle l'ELF et sa spécification divergent | Unités de calcul, syscalls, CPI, l'environnement d'exécution | Counter, et [deux opérations financières](../../verify/receipts/finance-proofs.json) ainsi que les opcodes inconnus |
| **Preuve d'un ELF exact** | Lean 4 vérifie un programme de transfert précis de 880 octets | Le chargeur et les règles sBPF qu'il suppose | [Transfert CTC1](../crust-token-native.md) |
| **Mesure locale** | Unités de calcul sur les entrées listées dans une VM de test | Toute autre entrée, les frais, le comportement sur le réseau réel | [Mesures](#benchmarks) |

Le compilateur lui-même n'est pas vérifié, et rien de tout cela n'est un audit de sécurité.

Pour le voir sur de vrais protocoles, lisez [Protocoles Solana en Crust](../solana-protocols.md) : Percolator, Raydium, Token-2022 et Metaplex, chacun rejoué à côté du code du protocole.

<a id="native-solana-compute"></a>

<a id="benchmarks"></a>

## Mesures

<p align="center">
  <img src="../assets/readme-bench.svg" alt="Unités de calcul moyennes, moins c'est mieux. Transfert de jetons : Crust 95, Pinocchio 127. Finance : Crust 110,4, Rootbit 139,9. AMM provisoire avec un pool de 500K : Crust 73, Rootbit 121." width="100%">
</p>

Unités de calcul moyennes sur les transferts de jetons acceptés, sur l'ensemble des cas financiers et sur les échanges de l'AMM. Chaque ligne est un programme différent avec son propre jeu de tests : ne comparez pas les lignes entre elles.

| Programme | Crust | Comparé à | Résultat | Preuve |
| --- | ---: | ---: | --- | --- |
| Transfert de jetons | **95 CU**, 880 o | Pinocchio 0.10.2 : 127 CU, 1 688 o | 147 cas par compilation | [Méthode](../../benchmarks/ctc1-pinocchio/README.md) |
| 14 opérations financières | **110,4 CU**, 9 952 o | Rootbit 3.5 : 139,9 CU, **8 392 o** | Moyenne plus basse ; 70 267 plus bas, 30 401 égaux, 39 332 plus hauts | [Reçu](../../native/receipts/finance-full-14-op-rematch.json) |
| AMM provisoire, pools de 500K à 5T | **73,0 à 174,0 CU**, 4 744 o | Candidat Rootbit v3.5 : 121,0 à 180,2 CU | 771 plus bas, 29 égaux, 0 plus haut | [Reçu](../../native/receipts/draft-amm-802.json) |
| AMM provisoire, les mêmes 800 échanges | **73,0 à 174,0 CU**, 4 744 o | Rattle v0.4.0 : 202,5 à 293,0 CU, 6 904 o | Plus bas sur les 800 échanges | [Reçu](../../native/receipts/draft-amm-same-vm.json) |

Avant de citer un chiffre :

- **Ce sont des mesures locales de programmes isolés,** pas des comparaisons de langages ou de frameworks entiers.
- **Le résultat financier est une moyenne, pas un sans-faute.** Crust est plus bas sur 8 des 14 opérations et à égalité sur une. Rootbit 3.5 est plus bas de 0,2 à 1,5 CU sur les cinq autres et a le binaire le plus petit. Voir [`BENCHMARK.md`](../../BENCHMARK.md#all-14-finance-operations).
- **Le test de l'AMM a tourné sur un seul client,** LiteSVM 0.13.1. [0sumTX](https://github.com/0sumTX/rootbit-amm-replay) y a adapté les AMM de Rattle et de Rootbit, et nos relevés concordent avec les siens. Le binaire de Rootbit est plus petit : 2 392 octets contre 4 744.

[Résultats par taille de pool](../../benchmarks/draft-amm-802/README.md#results-by-pool-size) · [Mesures en direct](https://benchmarks.crust.trade)

## Contribuer

Les primes rémunèrent des rejeux indépendants, des relectures et de la recherche hors ligne. La carte en haut est en direct. [La page de contribution](https://bounty.crust.trade/contribute) affiche les places ouvertes et, une fois connecté avec GitHub, les vôtres. [BOUNTIES.md](../../BOUNTIES.md) en est la copie dans ce dépôt, et l'[annuaire des contributeurs](https://crust.trade/contributors.html) renvoie vers le travail public de chacun.

1. **Demandez d'abord.** Lisez les conditions sur l'issue de la prime, puis commentez avec la place et votre plan. Certaines places demandent aussi de mettre une étoile à ce dépôt et d'en faire un fork. Attendez qu'un mainteneur vous active. Le travail commencé avant l'activation ne compte pas pour le paiement.
2. **Soumettez les preuves.** Un mainteneur les examine et publie l'acceptation sur l'issue.
3. **Réclamez.** Après l'acceptation, envoyez votre adresse de paiement via la [page de réclamation](https://bounty.crust.trade/claim) ou par message privé à @crustlanguage sur X. Ne publiez jamais d'adresses de portefeuille, de clés ou de phrases de récupération.

Accepté signifie approuvé, pas payé. Une PR fusionnée n'est pas en soi un paiement, et il n'y a pas de séquestre. Les soumissions du tour 3 sont attendues au plus tard le **2027-01-06**.

Le code est aussi le bienvenu sans prime : [CONTRIBUTING.md](../../CONTRIBUTING.md) en donne les conditions.

<a id="crust-launchpad"></a>

## Launchpad

[`examples/launchpad/`](../../examples/launchpad/README.md) est une courbe de liaison expérimentale écrite en Crust. Z3 montre que [103 règles écrites sur 103](../../examples/launchpad/results/proof.json) tiennent sur ses octets compilés. **Elle n'est pas auditée et strictement NO-GO pour le mainnet.** N'y mettez pas de fonds. [launch.crust.trade](https://launch.crust.trade) fonctionne uniquement sur devnet.

[Beat this curve](https://crust.trade/competition) est une compétition ouverte sur les unités de calcul, sur les mêmes 20 000 transactions ([règles et participations](../../examples/launchpad/CHALLENGE.md)). @0sumTX a remporté les tours 1 et 2. Crust mène le tour 3, et ses résultats sont figés pour que chacun puisse les reproduire. Le prochain objectif est un achat sous 100.

## Déploiement

Les commandes prove, compile, check et bench s'exécutent localement et ne signent ni n'envoient jamais de transaction. `crust solana` est l'exception : il peut créer une paire de clés, demander des SOL de test et déployer sur EdgeNet, Devnet ou Mainnet. Les déploiements sur Mainnet exigent `--confirm-mainnet`. Les cibles natives sont expérimentales et non auditées : n'y placez pas de fonds réels.

<a id="ci-workflows"></a>

## Tests

```bash
python3 -m unittest -q
python3 -m unittest discover -s conformance/tests -p 'check_*.py' -q
```

Voir [tests/README.md](../../tests/README.md) pour l'organisation et les dépendances facultatives, et la [carte du dépôt](../repository-map.md) pour le contenu de chaque dossier (tous deux en anglais). La CI exécute aussi des vérifications de [régression financière](https://github.com/Solizardking/Crust/actions/workflows/finance-regression.yml), de [performance native](https://github.com/Solizardking/Crust/actions/workflows/native-performance.yml) et de [préparation Solana](https://github.com/Solizardking/Crust/actions/workflows/solana-readiness.yml) lorsque les fichiers concernés changent.

## Sécurité et licence

Signalez les problèmes de sécurité en privé via [SECURITY.md](../../SECURITY.md). Les relecteurs peuvent commencer par le [guide d'audit](../audit-guide.md) (tous deux en anglais).

Copyright © 2026 Solana Clawd. Le langage et les outils sont sous licence [Apache 2.0](../../LICENSES/Apache-2.0.txt). Le nom Crust, le logo, les sites web et le Studio hébergé ne le sont pas. [LICENSING.md](../../LICENSING.md) explique cette distinction. Crust est indépendant de la Solana Foundation et de Solana Labs.

**Autres langues :** [English](../../README.md) · [Deutsch](../i18n/README.de.md) · [Español](../i18n/README.es.md) · [中文](../i18n/README.zh-CN.md) · [日本語](../i18n/README.ja.md) · [한국어](../i18n/README.ko.md). Cette page est une traduction automatique et peut être en retard sur la version anglaise. En cas de divergence, la version anglaise fait foi.
