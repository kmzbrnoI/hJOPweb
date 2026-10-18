---
layout: page
title: uLI-daemon
permalink: /uLI-daemon
order: 31
lang: cz
---

uLI-daemon je PC aplikace umožňující používat [uLI-master](/uLI-master).

{% include figure.html url="/assets/img/uLI-daemon.png" caption="uLI-daemon" %}

uLI-daemon se spouští se startem prvního hJOPpanelu na počítači výpravčího
a připojuje se ke třem rozhraním:

 1. K [uLI-master](/uLI-master).
 2. K lokálním [hJOPpanelům](/hJOPpanel).
 3. K [hJOPserveru](/hJOPserver).

uLI-daemon je okenní aplikace, která zobrazuje aktuální stav tzv. *slotů*. Pro provoz
pomocí uLI-daemon a uLI-master je potřeba, aby ovladače ve stanici měly
nastavené adresy 1-n (od nejnižší podle počtu ovladačů). Např. 3 ovladače tedy budou mít
navolené adresy lokomotiv: 1, 2 a 3. Toto jsou ony *sloty*. Pozor: navolené adresy vozidel
nijak nesouvisí s adresami ovladačů na XpressNET sběrnici, ty mohou být libovolné.

uLI-daemon umožňuje každému slotu přiřadit konkrétní vozidlo
z hJOPpanelu. Umožňuje také řízení více vozidel skrze jeden slot -- multitrakci.

Do slotu lze vozidlo předat pár kliky přímo z panelu. Uvolnit vozidlo ze
slotu lze buď přímo z ovladače (Shift+STOP na multiMAUS) nebo z okna uLI-daemon.

<a class="btn" href="https://github.com/kmzbrnoI/uLI-daemon/releases">Stáhnout</a>
<a class="btn" href="https://github.com/kmzbrnoI/uLI-daemon">Zdrojové kódy</a>
