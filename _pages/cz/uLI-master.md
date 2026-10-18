---
layout: page
title: uLI-master
permalink: /uLI-master
order: 30
lang: cz
---

uLI-master je zařízení o rozměru 7×5 cm, které umožňuje připojení ovladačů
přímo k obslužnému počítači výpravčího.

{% include figure.html url="/assets/img/uLI-master-out.jpg" caption="Ukázka připojení Roco multiMAUS k uLI-master."
   img-style="max-width: 480px;" %}

## Motivace

V KMŽ Brno I řídíme hnací vozidla často v režimu výpravčích: u vlaku, který
přijede do stanice, posun často provádí výpravčí stanice, ne dedikovaný strojvedoucí.

Ačkoliv hJOP plně podporuje ovladače připojené přímo k centrále a XpressNETu,
v našem klubu jsme zjistili, že nám toto řešení nevyhovuje. Zejména z toho
důvodu, že strojvedoucímu nic nebrání (omylem) řídit vozidla v cizí stanici.
Stačí navolit špatnou adresu na ovladači...

Proto jsme se rozhodli ke každému počítači výpravčího, na kterém běží hJOPpanel,
připojit emulátor DCC centrály, který poskytuje rozhraní XpressNET a ke kterému
se budou připojovat ovladače pouze v této stanici. *uLI-master* je onen emulátor centrály.

Každá stanice má svoji vlastní XpressNET sběrnici.

## Rozhraní

uLI-master obsahuje:

1. USB konektor pro připojení k počítači,
2. napájecí konektor pro vstup 12 V pro napájení ovladačů,
3. dva XpressNET konektory pro připojení až šesti ovladačů.

## Princip funkce

uLI-master komunikuje se SW [uLI-daemon](/uLI-daemon), který běží
na PC výpravčího. uLI-daemon se připojuje

1. k uLI-master,
2. k hJOPserveru, přes který poveluje jízdu,
3. k lokálním hJOPpanelům, z kterých se předávají vozidla do ručního řízení.

Ovládaní přes hJOPserver umožňuje kontrolovat, zda má strojvedoucí oprávnění k řízení vozidla.

Každý ovladač musí mít navolen adresu 1, 2, 3, 4, 5 nebo 6.

<a class="btn" href="uLI-daemon">Stránka aplikace uLI-daemon</a>

## Komponenty

{% include figure.html url="/assets/img/uLI-master-board.jpg" caption="Deska plošných spojů uLI." %}

uLI-master se skládá z krabičky a DPS vlastního návrhu, za návrh původního schématu bych rád
poděkoval Michalu Petrilakovi. Středobodem krabičky je procesor PIC18F14K50 s integrovaným USB rozhraním.
USB část a XpressNET část jsou galvanicky oddělené.

uLI-master je vyvíjen jako opensource a openhardware.

* [DPS](https://github.com/kmzbrnoI/uLI-pcb).
* [Firmware repozitář](https://github.com/kmzbrnoI/uLI-master-fw).
* [Firmware hex soubory ke stažení](https://github.com/kmzbrnoI/uLI-master-fw/releases).
* [Specifikace komunikačního protokolu s PC](https://github.com/kmzbrnoI/uLI-master-fw/blob/master/cdc-protocol.md).

## Podporované ovladače

uLI-master byl úspěšně testován s následujícími ovladači.

1. Roco multiMAUS
2. Lenz LH100

