---
title: Shortcode examples
description: Test page with the qa/showcase and qa/split shortcodes.
toc: false
draft: true
sidebar:
  exclude: true
---
{{< hextra/hero-subtitle >}}
Test page (draft). The images are sample illustrations in `static/images/ejemplos/`.
{{< /hextra/hero-subtitle >}}

{{< qa/section eyebrow="qa/showcase" title="Full-width featured image" >}}
Dark grainy background (default) with the main image centred on top, as on the midday.ai home page.
{{< /qa/section >}}

{{< qa/showcase src="/images/ejemplos/expediente.svg" alt="View of a case file" caption="Sample illustration." >}}

{{< qa/section eyebrow="qa/showcase" title="Full window width, stone background" />}}

{{< qa/showcase src="/images/ejemplos/expediente.svg" alt="View of a case file" bg="sand" width="full" height="560px" size="70" >}}

{{< qa/split eyebrow="qa/split" title="How we work" >}}
  {{< qa/split-item title="First consultation" text="We study your case with you at our office and explain your options." image="/images/ejemplos/paso-consulta.svg" alt="Diary with an appointment" />}}
  {{< qa/split-item title="Case review" text="We analyse the documents and prepare the strategy." image="/images/ejemplos/paso-estudio.svg" alt="Documents under review" />}}
  {{< qa/split-item title="Defence" text="We assist and defend you at every stage of the proceedings." image="/images/ejemplos/paso-defensa.svg" alt="Scales of justice" />}}
  {{< qa/split-item title="Text only in the panel" text="The right-hand panel can also show text instead of an image." >}}
### Text in the panel

The inner content of `qa/split-item` appears in the right-hand panel. It supports **Markdown**: paragraphs, lists and links to [contact](/contacto).

* First point.
* Second point.
  {{< /qa/split-item >}}
{{< /qa/split >}}

{{< qa/split title="Panel on the left and no auto-advance" side="left" interval="0" height="480px" >}}
  {{< qa/split-item title="First consultation" text="We study your case with you." image="/images/ejemplos/paso-consulta.svg" alt="Diary" />}}
  {{< qa/split-item title="Defence" text="We defend you at every stage." image="/images/ejemplos/paso-defensa.svg" alt="Scales" />}}
{{< /qa/split >}}

---

{{< qa/split eyebrow="Practice areas" title="Various areas of *Law*" interval="10" border="false" bg="#f4efe6" >}}
  {{< qa/split-item title="Criminal" text="Defence, assistance and representation in all kinds of criminal proceedings." >}}
### Criminal Law

Defence, assistance and representation in all kinds of criminal proceedings and against all kinds of offences.

* Assistance to detained persons.
* Private prosecution.
* Fast-track trials and minor offences.

[More information →](/servicios/penal)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Family" text="Divorces, measures concerning minor children, child maintenance, etc." >}}
### Family Law

Advice and defence in family matters: divorces, measures concerning minor children, child maintenance, etc.

* Divorces and separations.
* Measures concerning minor children.
* Child maintenance.

[More information →](/servicios/familia)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Civil" bg="accent" text="Inheritance, leases, evictions, debt claims, etc." >}}
### Civil Law

Advice and defence in other civil matters: inheritance, leases, evictions, debt claims, etc.

* Inheritance.
* Leases and evictions.
* Debt claims.

[More information →](/servicios/civil)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Employment" bg="dark" text="Dismissals, wage claims, permanent incapacity, etc." >}}
### Employment Law

Advice and defence in individual employment matters and before Social Security: dismissals, wage claims, permanent incapacity proceedings, etc.

* Dismissals.
* Wage claims.
* Permanent incapacity.

[More information →](/servicios/laboral)
  {{< /qa/split-item >}}
  {{< qa/split-item title="Administrative" text="Before the Administration and in the administrative courts." >}}
### Administrative Law

Advice and defence before the Administration and in the administrative courts.

* Proceedings before the Administration.
* Administrative appeals.
* Administrative court proceedings.

[More information →](/servicios/administrativo)
  {{< /qa/split-item >}}
{{< /qa/split >}}
