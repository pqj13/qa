---
title: Exemples de shortcodes
description: Page de test avec les shortcodes qa/showcase et qa/split.
toc: false
draft: true
sidebar:
  exclude: true
---
{{< hextra/hero-subtitle >}}
Page de test (brouillon). Les images sont des illustrations d'exemple dans `static/images/ejemplos/`.
{{< /hextra/hero-subtitle >}}

{{< qa/section eyebrow="qa/showcase" title="Image mise en avant pleine largeur" >}}
Fond sombre granuleux (par défaut) avec l'image principale centrée par-dessus, comme sur la page d'accueil de midday.ai.
{{< /qa/section >}}

{{< qa/showcase src="/images/ejemplos/expediente.svg" alt="Vue d'un dossier" caption="Illustration d'exemple." >}}

{{< qa/section eyebrow="qa/showcase" title="Toute la largeur de la fenêtre, fond pierre" />}}

{{< qa/showcase src="/images/ejemplos/expediente.svg" alt="Vue d'un dossier" bg="sand" width="full" height="560px" size="70" >}}

{{< qa/split eyebrow="qa/split" title="Notre méthode de travail" >}}
  {{< qa/split-item title="Première consultation" text="Nous étudions votre dossier avec vous au cabinet et vous expliquons vos options." image="/images/ejemplos/paso-consulta.svg" alt="Agenda avec un rendez-vous" />}}
  {{< qa/split-item title="Étude du dossier" text="Nous analysons les documents et préparons la stratégie." image="/images/ejemplos/paso-estudio.svg" alt="Documents à l'étude" />}}
  {{< qa/split-item title="Défense" text="Nous vous assistons et vous défendons à toutes les étapes de la procédure." image="/images/ejemplos/paso-defensa.svg" alt="Balance de la justice" />}}
  {{< qa/split-item title="Texte seul dans le panneau" text="Le panneau de droite peut aussi afficher du texte au lieu d'une image." >}}
### Texte dans le panneau

Le contenu intérieur de `qa/split-item` apparaît dans le panneau de droite. Il accepte le **Markdown** : paragraphes, listes et liens vers [contact](/contacto).

* Premier point.
* Deuxième point.
  {{< /qa/split-item >}}
{{< /qa/split >}}

{{< qa/split title="Panneau à gauche et sans défilement automatique" side="left" interval="0" height="480px" >}}
  {{< qa/split-item title="Première consultation" text="Nous étudions votre dossier avec vous." image="/images/ejemplos/paso-consulta.svg" alt="Agenda" />}}
  {{< qa/split-item title="Défense" text="Nous vous défendons à toutes les étapes." image="/images/ejemplos/paso-defensa.svg" alt="Balance" />}}
{{< /qa/split >}}

---

{{< qa/split eyebrow="Domaines d'intervention" title="Différents domaines du *droit*" interval="10" border="false" bg="#f4efe6" >}}
  {{< qa/split-item title="Pénal" text="Défense, assistance et intervention dans tout type de procédure pénale." >}}
### Droit pénal

Défense, assistance et intervention dans tout type de procédure pénale et face à tout type d'infraction.

* Assistance aux personnes en garde à vue.
* Constitution de partie civile.
* Procédures rapides et contraventions.

[Plus d'informations →](/servicios/penal)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Famille" text="Divorces, mesures concernant les enfants mineurs, pension alimentaire, etc." >}}
### Droit de la famille

Conseil et défense en matière familiale : divorces, mesures concernant les enfants mineurs, pension alimentaire, etc.

* Divorces et séparations.
* Mesures concernant les enfants mineurs.
* Pension alimentaire.

[Plus d'informations →](/servicios/familia)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Civil" bg="accent" text="Successions, baux, expulsions, recouvrement de créances, etc." >}}
### Droit civil

Conseil et défense dans d'autres affaires civiles : successions, baux, expulsions, recouvrement de créances, etc.

* Successions.
* Baux et expulsions.
* Recouvrement de créances.

[Plus d'informations →](/servicios/civil)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Travail" bg="dark" text="Licenciements, réclamations de salaires, incapacité permanente, etc." >}}
### Droit du travail

Conseil et défense dans les litiges individuels du travail et face à la Sécurité sociale : licenciements, réclamations de salaires, procédures d'incapacité permanente, etc.

* Licenciements.
* Réclamations de salaires.
* Incapacité permanente.

[Plus d'informations →](/servicios/laboral)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Administratif" text="Devant l'Administration et la juridiction administrative." >}}
### Droit administratif

Conseil et défense devant l'Administration et devant la juridiction administrative.

* Procédures devant l'Administration.
* Recours administratifs.
* Contentieux administratif.

[Plus d'informations →](/servicios/administrativo)
  {{< /qa/split-item >}}
{{< /qa/split >}}
