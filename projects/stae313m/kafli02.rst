.. _c.varpanir-vaentigildi:

Varpanir og væntigildi
======================

Varpanir slembistærða
---------------------

Oft þekkjum við líkindadreifingu slembistærðar en höfum áhuga á dreifingu einhverrar vörpunar á henni (kafli 2.1 í C&B). Þetta notum við aftur og aftur síðar, meðal annars við földun slembistærða og við að leiða út innbyrðis tengsl normal-, :math:`\chi^2`-, :math:`t`- og :math:`F`-dreifinganna. Fjölvíða útgáfan kemur í kafla 4.

Gerum ráð fyrir að :math:`X` hafi þekkta líkindadreifingu og að :math:`Y = g(X)`. Til eru tvær meginaðferðir til að finna líkindadreifingu :math:`Y`.

**Dreififallsaðferðin.** Almennasta leiðin er að reikna dreififall :math:`Y` beint út frá skilgreiningu:

.. math::  F_Y(y) = P(Y \leq y) = P\!\left(g(X) \leq y\right) = \int_{\{x\,:\,g(x)\,\leq\, y\}} f_X(x)\,dx, 

og þétta svo með því að diffra. Þessi aðferð virkar alltaf en getur verið snúin ef erfitt er að lýsa menginu :math:`\{x : g(x) \leq y\}`.

Þegar :math:`g` er einhalla (strangt vaxandi eða strangt minnkandi) einfaldast þetta töluvert.

.. admonition:: Setning 2.1.3
   :class: theorem

   Látum :math:`X` hafa dreififall :math:`F_X` og :math:`Y = g(X)`.

   -  Ef :math:`g` er vaxandi er :math:`F_Y(y) = F_X\!\left(g^{-1}(y)\right)`.
   -  Ef :math:`g` er minnkandi og :math:`X` er samfelld er :math:`F_Y(y) = 1 - F_X\!\left(g^{-1}(y)\right)`.

**Þéttifallsaðferðin (skiptibreytuformúlan).** Ef :math:`g` er einhalla og nógu vel hagandi má rita þéttifall :math:`Y` beint.

.. admonition:: Setning 2.1.5
   :class: theorem

   Látum :math:`X` hafa þéttifall :math:`f_X` og :math:`Y = g(X)` þar sem :math:`g` er einhalla með samfellda afleiðu af andhverfunni. Þá er

   .. math::  f_Y(y) = f_X\!\left(g^{-1}(y)\right) \left| \frac{d}{dy}\, g^{-1}(y) \right|, \qquad y \in \mathcal Y. 

Liðurinn :math:`\left| \frac{d}{dy} g^{-1}(y) \right|` leiðréttir fyrir því hvernig vörpunin þjappar saman eða teygir á kvarðanum. Þetta er sami liður og síðar birtist sem Jakobí-ákveðan í fjölvíða tilfellinu.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X \sim U(0,1)` og :math:`Y = -\log X`. Finnum þéttifall :math:`Y`.

.. admonition:: Lausn
   :class: solution

   Hér er :math:`g(x) = -\log x` minnkandi á :math:`(0,1)` með andhverfu :math:`g^{-1}(y) = e^{-y}` og :math:`\frac{d}{dy}g^{-1}(y) = -e^{-y}`. Fyrir :math:`y > 0` fæst því

   .. math::  f_Y(y) = f_X\!\left(e^{-y}\right)\left| -e^{-y} \right| = 1 \cdot e^{-y} = e^{-y}, 

   svo :math:`Y \sim \mathrm{Exp}(1)`.

Ef :math:`g` er ekki einhalla en við getum skipt útkomurúminu upp í svæði :math:`A_1, \ldots, A_k` þar sem hún er einhalla á hverju fyrir sig, þá leggjum við saman framlagið frá hverju svæði (setning 2.1.8 í C&B):

.. math::  f_Y(y) = \sum_{i=1}^k f_X\!\left(g_i^{-1}(y)\right) \left| \frac{d}{dy}\, g_i^{-1}(y) \right|. 

.. admonition:: Dæmi
   :class: example

   Ef :math:`X \sim N(0,1)` og :math:`Y = X^2` er :math:`g(x) = x^2` einhalla á :math:`(-\infty, 0)` og á :math:`(0, \infty)`. Með :math:`g_1^{-1}(y) = -\sqrt y` og :math:`g_2^{-1}(y) = \sqrt y` gefur summan hér að ofan að :math:`Y \sim \chi^2_1`. Þið sjáið þessa útleiðslu líka í kafla 5.

Væntigildi slembistærðar
------------------------

Hér er mikilvægt að þekkja vel skilgreinininguna á væntigildi slembistærðar. Ef slembistærðin :math:`X` er samfelld er væntigildið

.. math::

   E \left[g(X) \right] = \int_{-\infty}^\infty g(x) f_X(x)dx

Ef slembistærðin :math:`X` er strjál er væntigildið

.. math::

   E \left[g(X) \right] = \sum_{x\in \mathcal{X}} g(x)P(X=x)

Vægi og spanfall vægis
----------------------

Vægi slembistærðar
~~~~~~~~~~~~~~~~~~

Í þessum kafla kynnist þið einnig nýju hugtaki sem þið munið nota ofboðslega mikið en það er *vægi* (skilgreining 2.3.1 í C&B).

Vægi slembistærðar er

.. math:: \mu_n' = E\left(X^n\right) 

Vægi um meðalgildi slembistærðar er

.. math:: \mu_n = E\left(\left(X-\mu\right)^n\right) 

.. admonition:: Reikniæfing 1
   :class: ath

   Takið eftir hvað gerist þegar :math:`n=1` og :math:`n=2`.

Spanfall vægis
~~~~~~~~~~~~~~

*Spanfall vægis* er sömuleiðis gífurlega mikið notað og mun reynast hálfgert galdratól í ýmsum útleiðslum.

Spanfall vægis slembistærðar er

.. math::  M_X(t) = E e^{tX} 

(skilgreining 2.3.6 í C&B)

Ef :math:`X` er samfelld er

.. math::  M_X(t) = \int_{-\infty}^\infty e^{tx}f_X(x)dx 

Ef :math:`X` er strjál er

.. math::  M_X(t) = \sum_{x\in \mathcal{X}} e^{tx}P(X=x) 

Setning 2.3.7 í C&B gefur okkur svo að

.. math::  E X^n = M_X^{(n)}(0) 

Þ.e.a.s. að :math:`n`-ta vægi slembistærðar er það sama og :math:`n`-ta afleiða spanfalls vægi hennar í gildinu 0.

.. admonition:: Reikniæfing 2
   :class: ath

   Bókin leiðir bara út tilfellið þegar :math:`n=1`. Klárið þrepin að leiða þetta út fyrir almennt :math:`n`.

Setning 2.3.15 sýnir okkur svo hvaða áhrif hliðrun og skölun hafa á spanfall vægis

.. math::  M_{aX + b}(t) = e^{bt}M_X(at)
