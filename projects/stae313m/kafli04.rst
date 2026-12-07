.. _c.margar-slembistaerdir:

Margar slembistærðir
====================

Í þessum kafla eru mörg líkindafræðihugtök sem þið verðið að vera með á hreinu. Þá sérstaklega sammassaföll og samþéttiföll og jaðarlíkindadreifingar.

Sam- og jaðarlíkindadreifingar
------------------------------

Samdreifingar
~~~~~~~~~~~~~

Ef :math:`X` og :math:`Y` eru strjálar slembistærðir, þá er *sammassafall* þeirra fallið

.. math::  f_{X,Y}(x,y) = P(X=x, Y=y) 

(skilgreining 4.1.3)

Ef :math:`X` og :math:`Y` eru samfelldar slembistærðir, þá er *samþéttifall* þeirra fallið :math:`f(x,y)` sem er þannig að

.. math::  P( (X,Y)\in A) = \int \int_A f(x,y)dxdy 

(skilgreining 4.1.10)

Jaðarlíkindadreifingar
~~~~~~~~~~~~~~~~~~~~~~

Ef :math:`X` og :math:`Y` eru strjálar slembistærðir er *jaðarlíkindadreifing* :math:`X` yfir :math:`Y` er gefin með

.. math::  f_X(x) = \sum_{y \in \mathcal R} f_{X,Y}(x,y) 

Ef :math:`X` og :math:`Y` eru samfelldar slembistærðir er *jaðarlíkindadreifing* :math:`X` yfir :math:`Y` er gefin með

.. math::

   f_X(x) = \int_{-\infty}^\infty f(x,y)dy 

Skilyrtar líkindadreifingar
---------------------------

Skilyrt massafall/þéttifall
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Skilyrta massafall/þéttifall :math:`Y` gefið :math:`X` er

.. math::  f(y|x) = \frac{f(x,y)}{f_X(x)} 

(skilgreiningar 4.2.1 og 4.2.3 í C&B). Ef :math:`X` er samfelld þarf að gilda að :math:`f_X(x)>0`.

Óháðar slembistærðir
~~~~~~~~~~~~~~~~~~~~

Skilgreining á óháðum slembistærðum (4.2.5 í C&B) er að :math:`X` og :math:`Y` eru óháðar ef

.. math::  f(x,y) = f_X(x)f_Y(y) 

Því fylgir (lemma 4.2.7 í C&B) að :math:`X` og :math:`y` eru óháðar þ.þ.a.a. (þá og því aðeins að)

.. math::  f(x,y) = g(x)h(y) 

Setning 4.2.12 í C&B: Ef :math:`X` og :math:`Y` eru óháðar þá er

.. math::  M_{X+Y}(t) = M_X(t)M_Y(t) 

Fjölvíðar varpanir og Jakobí-ákveðan
------------------------------------

Í kafla 2 sáum við hvernig finna má dreifingu vörpunar á einni slembistærð. Nú alhæfum við það yfir á vörpun á tveimur eða fleiri slembistærðum (kaflar 4.3 og 4.6 í C&B). Segjum að :math:`(X, Y)` hafi samþéttifall :math:`f_{X,Y}` og að við skilgreinum nýjar slembistærðir

.. math::  U = g_1(X, Y), \qquad V = g_2(X, Y). 

Ef vörpunin :math:`(x,y) \mapsto (u,v)` er eintæk og gagntæk yfir á myndmengið :math:`B`, þá má leysa hana fyrir :math:`x` og :math:`y` og fá andhverfurnar :math:`x = h_1(u,v)` og :math:`y = h_2(u,v)`. Hlutverk afleiðunnar úr einvíða tilfellinu tekur nú *Jakobí-ákveðan*:

.. math::  J = \det \begin{pmatrix} \dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v} \\[6pt] \dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v} \end{pmatrix} = \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u}. 

.. admonition:: Fjölvíð skiptibreytuformúla (4.3.2)
   :class: theorem

   Ef vörpunin :math:`(x,y) \mapsto (u,v)` er eintæk með samfelldar hlutafleiður og :math:`J` er ekki alls staðar núll á :math:`B`, þá er samþéttifall :math:`(U,V)`

   .. math::  f_{U,V}(u,v) = f_{X,Y}\!\left(h_1(u,v),\, h_2(u,v)\right)\, |J|, \qquad (u,v) \in B, 

   og núll utan :math:`B`.

Í reynd fylgjum við eftirfarandi uppskrift:

1. Skilgreinum vörpunina :math:`(u,v) = \left(g_1(x,y),\, g_2(x,y)\right)`.
2. Leysum fyrir andhverfurnar :math:`x = h_1(u,v)` og :math:`y = h_2(u,v)`.
3. Reiknum Jakobí-ákveðuna :math:`J` og tökum tölugildið :math:`|J|`.
4. Setjum inn og fáum :math:`f_{U,V}(u,v) = f_{X,Y}(h_1, h_2)\,|J|`.
5. Ákvörðum myndmengið :math:`B`, þ.e. hvaða gildi :math:`(u,v)` getur tekið.
6. Ef okkur vantar bara jaðardreifingu annarrar breytunnar heildum við hina út.

**Bragðið að bæta við hjálparbreytu.** Oftar en ekki höfum við aðeins áhuga á einni vörpun, :math:`U = g_1(X,Y)`, til dæmis summu :math:`U = X + Y`. Þá veljum við þægilega hjálparbreytu, til dæmis :math:`V = X` eða :math:`V = Y`, þannig að vörpunin :math:`(x,y) \mapsto (u,v)` verði eintæk. Við beitum formúlunni hér að ofan og heildum svo :math:`V` út í lokin til að fá jaðarþéttifall :math:`U`. Þetta er nákvæmlega bragðið sem við notum í sönnuninni á földunarreglunni (setning 5.2.9) í næsta kafla: þar er :math:`U = X + Y` og :math:`V = X`.

.. admonition:: Dæmi: Summa og mismunur normaldreifðra slembistærða
   :class: example

   Látum :math:`X, Y \sim N(0,1)` vera óháðar. Skoðum vörpunina :math:`U = X + Y` og :math:`V = X - Y`. Sýnum að :math:`U` og :math:`V` eru óháðar :math:`N(0,2)` slembistærðir.

.. admonition:: Lausn
   :class: solution

   Samþéttifall :math:`(X,Y)` er

   .. math::  f_{X,Y}(x,y) = \frac{1}{2\pi}\,e^{-x^2/2}\,e^{-y^2/2}, \qquad -\infty < x, y < \infty. 

   Vörpunin :math:`u = x + y`, :math:`v = x - y` hefur andhverfurnar

   .. math::  x = h_1(u,v) = \frac{u+v}{2}, \qquad y = h_2(u,v) = \frac{u-v}{2}, 

   sem eru til fyrir öll :math:`(u,v) \in \mathbb R^2`, svo :math:`B = \mathbb R^2` og vörpunin er eintæk. Jakobí-ákveðan er

   .. math::  J = \det \begin{pmatrix} 1/2 & 1/2 \\ 1/2 & -1/2 \end{pmatrix} = -\tfrac{1}{2}, \qquad |J| = \tfrac{1}{2}. 

   Þá fæst

   .. math::  f_{U,V}(u,v) = \frac{1}{2\pi}\,e^{-\left(\frac{u+v}{2}\right)^2/2}\,e^{-\left(\frac{u-v}{2}\right)^2/2}\cdot \tfrac{1}{2}. 

   Í veldisvísinum er :math:`\left(\tfrac{u+v}{2}\right)^2 + \left(\tfrac{u-v}{2}\right)^2 = \tfrac{u^2 + v^2}{2}`, svo

   .. math::  f_{U,V}(u,v) = \frac{1}{4\pi}\,e^{-(u^2+v^2)/4} = \left(\frac{1}{\sqrt{4\pi}}\,e^{-u^2/4}\right)\left(\frac{1}{\sqrt{4\pi}}\,e^{-v^2/4}\right). 

   Hvor þáttur er þéttifall :math:`N(0,2)`-dreifingar. Samþéttifallið þáttast í fall af :math:`u` og fall af :math:`v`, svo samkvæmt lemmu 4.2.7 eru :math:`U` og :math:`V` óháðar, hvor um sig :math:`N(0,2)`.

Almenna :math:`n`-víða tilfellið
--------------------------------

Nákvæmlega sama uppskrift gildir fyrir vörpun á :math:`n` slembistærðum. Ef :math:`(X_1, \ldots, X_n)` hefur samþéttifall :math:`f_{\mathbf X}` og við skilgreinum :math:`U_i = g_i(X_1, \ldots, X_n)` fyrir :math:`i = 1, \ldots, n` með eintæka andhverfu :math:`x_i = h_i(u_1, \ldots, u_n)`, þá er Jakobí-ákveðan ákveða :math:`n \times n` fylkis af hlutafleiðum,

.. math::  J = \det\!\left( \frac{\partial x_i}{\partial u_j} \right)_{i,j=1}^n, 

og samþéttifall :math:`(U_1, \ldots, U_n)` er

.. math::  f_{\mathbf U}(u_1, \ldots, u_n) = f_{\mathbf X}\!\left(h_1(\mathbf u), \ldots, h_n(\mathbf u)\right)\, |J|. 

Ef vörpunin er ekki eintæk en má skipta útkomurúminu upp í svæði :math:`A_1, \ldots, A_k` þar sem hún er eintæk á hverju fyrir sig, þá leggjum við saman framlagið frá hverju svæði, alveg eins og í einvíða tilfellinu (formúla 4.6.7 í C&B):

.. math::  f_{\mathbf U}(\mathbf u) = \sum_{i=1}^k f_{\mathbf X}\!\left(h_{1i}(\mathbf u), \ldots, h_{ni}(\mathbf u)\right)\, |J_i|. 

.. admonition:: Athugasemd
   :class: aths

   Takið eftir hvernig þetta er bein alhæfing á einvíðu formúlunni: afleiðan :math:`\left|\frac{d}{dy}g^{-1}(y)\right|` verður að Jakobí-ákveðunni :math:`|J|` og summan yfir einhalla svæði verður að summu yfir eintæk svæði. Ef þið kunnið vel á einvíða tilfellið kunnið þið líka á það fjölvíða.

Stigskipt líkön
---------------

Þið munuð mikið nota reglur um skilyrt væntigildi og skilyrta dreifni.

Reglan um skilyrt væntigildi er:

.. math::  E(X) = E\left( E(X|Y)  \right)

(Setning 4.4.3)

Reglan um skilyrta dreifni er:

.. math::  Var(X) = Var \left( E(X|Y) \right) + E\left( Var(X|Y)\right)

(Setning 4.4.7)

Samdreifni og samfylgni
-----------------------

Hér er mikilvægt að skilgreiningu á *samdreifni*:

.. math::  \text{Cov}(X,Y) = E \left((X-\mu_X)(Y-\mu_Y)\right) 

og *fylgni*:

.. math::  \rho_{X,Y} = \frac{\text{Cov}(X,Y)}{\sigma_X\sigma_Y} 

Tvær reglur er einfalt að leiða út (setningar 4.5.3 og 4.5.6)

.. math::  \text{Cov}(X,Y) = E(XY) - \mu_X\mu_Y 

og

.. math::  \text{Var}(aX + bY) = a^2\text{Var}X + b^2\text{Var}Y + 2ab\text{Cov}(X,Y) 

Fjölvíðar dreifingar
--------------------

Skilgreining 4.6.5: Slembistærðirnar\ :math:`X_1, \ldots, X_n` eru óháðar ef

.. math::  f(x_1, \ldots, x_n) = \prod_{i=1}^nf_{X_i}(x_i) 

Setning 4.6.7 gefur að ef :math:`X_1, \ldots, X_n` eru óháðar og hafa allar sömu líkindadreifinguna með spanfall vægis :math:`M_X(x)` og :math:`Z= X_1 + \cdots + X_n` þá er

.. math:: M_Z(t) = \left(M_X(t)\right)^n 

.. admonition:: Reikniæfing 4
   :class: ath

   Sannið setningna sjálf

Fylgisetning 4.6.11: Slembistærðirnar :math:`X_1, \ldots, X_n` eru óháðar þ.þ.a.a.

.. math::  f(x_1, \ldots, x_n) = g_1(x_1)\cdots g_n(x_n) 

Mikilvægar ójöfnur
------------------

Ójafna Hölder
~~~~~~~~~~~~~

Ef :math:`X` og :math:`Y` eru slembistærðir og :math:`p` og :math:`q` eru þannig að :math:`\frac{1}{p} + \frac{1}{q} = 1` þá er

.. math::  |EXY| \leq \left(E|X|^p\right)^{1/p}\left(E|Y|^q\right)^{1/q} 

Ójafna Minkowski
~~~~~~~~~~~~~~~~

Ef :math:`X` og :math:`Y` eru slembistærðir og :math:`1 \leq p < \infty`

.. math::  \left| E|X+Y|^p\right|^{1/p} \leq \left(E|X|^p\right)^{1/p}+ \left(E|Y|^p\right)^{1/p} 

Ójafna Jensen
~~~~~~~~~~~~~

Ef :math:`g(x)` er kúpt fall er

.. math::  E(g(X)) \geq g(E(X))
