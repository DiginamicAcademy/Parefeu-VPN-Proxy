# Syllabus : Pare-feu, proxy et VPN

## 1. Fiche signalétique

| Élément | Contenu |
|---|---|
| Intitulé du module | Pare-feu, proxy et VPN |
| Titres et blocs visés | **TSSR (RNCP42463)**, bloc RNCP42463BC02 "Exploiter les éléments de l'infrastructure"<br>**AIS (RNCP37680)**, bloc RNCP37680BC01 "Administrer et sécuriser les infrastructures" |
| Durée | 1 jour, soit 7 heures |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent le titre professionnel de
Technicien Supérieur Systèmes et Réseaux (TSSR, RNCP42463), bloc
RNCP42463BC02, et le titre d'Administrateur d'Infrastructures Sécurisées (AIS,
RNCP37680), bloc RNCP37680BC01.

## 3. Prérequis

Ce module suppose acquises les notions suivantes :

- le modèle OSI et la distinction entre les couches 3, 4 et 7 ;
- l'adressage IPv4 : adresses privées et publiques, masques de sous-réseau ;
- les protocoles TCP, UDP et ICMP, ainsi que les ports et services usuels
  (HTTP/HTTPS, DNS, SMTP, SSH…) ;
- le principe du routage IP entre réseaux.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce module, les apprenants savent :

1. Définir un pare-feu, en distinguer les types et citer les principaux
   constructeurs.
2. Découper un réseau en zones de sécurité et justifier la place d'une DMZ.
3. Construire une matrice de flux et en déduire des règles de filtrage.
4. Expliquer le NAT et ses variantes : statique, dynamique, PAT, DNAT.
5. Distinguer les pare-feu sans état, à état et applicatifs, ainsi que les IDS
   et les IPS.
6. Présenter les types de proxy et le principe de l'inspection SSL.
7. Expliquer le fonctionnement d'un VPN et comparer ses principaux protocoles.

### Contribution au bloc

Le module travaille les compétences suivantes, pour les blocs visés :

- **TSSR (RNCP42463), bloc RNCP42463BC02 "Exploiter les éléments de l'infrastructure"** : "Exploiter un réseau IP".
- **AIS (RNCP37680), bloc RNCP37680BC01 "Administrer et sécuriser les infrastructures"** : "Appliquer les bonnes pratiques dans l'administration des infrastructures" ; "Administrer et sécuriser les infrastructures réseaux".

## 5. Programme

La journée se déroule en six séquences, pour un total de 7 heures.

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 1 | Le pare-feu | 1 h | Définition, types de pare-feu, constructeurs, zones et DMZ |
| 2 | Matrices de flux et règles de filtrage | 1 h 30 | Politique de flux, critères et types de règles, ordre d'évaluation, exercice d'écriture de règles |
| 3 | Le NAT | 1 h | Traduction d'adresses, NAT statique et dynamique, PAT, DNAT |
| 4 | Inspection : stateless, stateful, applicatif, IDS, IPS | 1 h | Niveaux d'inspection, détection et prévention d'intrusion |
| 5 | Le proxy | 1 h | Types de proxy, trafic HTTPS et inspection SSL, filtrage |
| 6 | Le VPN | 1 h 30 | Tunneling, usages, caractéristiques, protocoles de niveau 2 et 3 |
| | **Total** | **7 h** | |

## 6. Méthodes pédagogiques

Exposés illustrés de schémas, suivis d'exercices d'application corrigés :
construction d'une matrice de flux, écriture de règles de filtrage, lecture
d'une traduction NAT. Chaque chapitre se termine par des questions de
vérification des acquis, accompagnées de leur correction.

## 7. Moyens

Support de cours numérique en Markdown, consultable en ligne, avec schémas
Mermaid, exemples et exercices corrigés.

## 8. Modalités d'évaluation

L'évaluation est formative : questions "Vérifier ses acquis" et exercices
corrigés à la fin des chapitres.

## 9. Accessibilité

Le support de cours est diffusé en Markdown, consultable en ligne. Les schémas
sont des diagrammes Mermaid, également explicités dans le texte des chapitres.

## 10. Ressources

- Support de cours : [DiginamicAcademy/Parefeu-VPN-Proxy](https://github.com/DiginamicAcademy/Parefeu-VPN-Proxy), version v1.0.2
- Chapitres : [01 Le pare-feu](01-Le-pare-feu.md), [02 Matrices de flux et règles de filtrage](02-Matrices-de-flux-et-regles.md), [03 Le NAT](03-NAT.md), [04 Inspection, IDS et IPS](04-Inspection-IDS-IPS.md), [05 Le proxy](05-Proxy.md), [06 Le VPN](06-VPN.md)
- Référentiels : [fiche RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et [fiche RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/)

## 11. Mise à jour

- Dernière mise à jour du syllabus : 4 décembre 2026.
- Version du cours : v1.0.2.
- Référentiel RNCP consulté le 4 décembre 2026 : [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).
