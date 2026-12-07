.. _c.eiginleikar-slembiurtaka:

Eiginleikar slembiúrtaka
========================

Skilgreining á slembiúrtaki
---------------------------

Grunnforsenda klassískrar tölfræði er að gögnin sem við erum með í höndunum séu slembiúrtak af einhverri gerð. En hvað þýðir það stærðfræðilega?

Ef við erum með :math:`n` mælingar lítum við svo á að við séum með útkomur úr :math:`n` óháðum slembistærðum sem hafa allar sömu líkindadreifingu. Við táknum slembistærðirnar með :math:`X_1, \ldots, X_n`. Í texta skrifum við oft að slembistærðirnar séu *óháðar og einsdreifðar* eða *i.i.d* á ensku.

Formlega skilgreiningin er eftirfarandi:

.. admonition:: Slembiúrtak (5.1.1)
   :class: skilgr

   Slembistærðirnar :math:`X_1,\ldots,X_n` kallast *slembiúrtak af stærð* :math:`n` *úr þýði með þéttifall eða massafall* :math:`f` ef :math:`X_1,\ldots,X_n` eru óháðar og hafa allar sömu dreifingu :math:`f`.

Lýsistærðir
-----------

Lýsistærðir hafa það markmið að lýsa slembiúrtakinu með einni eða fleiri tölum. Þær eru fall af slembiúrtakinu og eru því sjálfar slembistærðir og hafa sjálfar líkindadreifingu.

.. admonition:: Lýsistærð (5.2.1)
   :class: skilgr

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak og :math:`T(x_1, \ldots, x_n)` vera einhverja vörpun sem er skilgreind á útkomumengi :math:`(X_1, \ldots, X_n)` og varpast í :math:`\mathbb R^n`. Slembistærðin

   .. math::

      Y = T(X_1, \ldots, X_n)

   kallast *lýsistærð* og líkindadreifing hennar kallast *úrtaksdreifing lýsistærðarinnar*.

Hugtakið lýsistærð hefur því ansi almenna skilgreiningu en þið munuð svo til eingöngu vinna með lýsistærðir þar sem útkomurúmið er :math:`\mathbb R`. Tvær allra algengustu lýsistærðirnar eru meðaltal og staðalfrávik.

.. admonition:: Meðaltal (5.2.2)
   :class: skilgr

   *Meðaltal* slembsistærðanna :math:`X_1, \ldots, X_n` er táknað með :math:`\bar X`. Jafna þess er

   .. math::  \bar X = \frac{X_1 + \cdots + X_n}{n} = \frac{1}{n}\sum_{i=1}^n X_i 

.. admonition:: Dreifni (5.2.2)
   :class: skilgr

   *Dreifni* slembsistærðanna :math:`X_1, \ldots, X_n` er táknað með :math:`S^2`. Jafna hennar er

   .. math::  S^2 = \frac{1}{n-1} \sum_{i=1}^n (X_i - \bar X)^2 

Önnur dæmi um lýsistærðir eru t.d. miðgildi, minnsta gildi og spönn.

Metilinn fyrir dreifni kemur fólki oft á óvart við fyrstu sýn. Fyrsta hugmynd væri reikna einfaldlega meðalfjarlægð allra mælinganna frá meðaltalinu. En sú niðurstaða gefur bjagað mat.

.. admonition:: Reikniæfing 5
   :class: ath

   Veljið ykkur einhverja líkindadreifingu. Sýnið með hermun að :math:`\frac{1}{n}\sum (X_i-\mu)^2` er bjagað mat á :math:`\sigma^2`. Hvort verður bjaginn stærri eða minni eftir því sem :math:`n` stækkar?

.. admonition:: Dæmi
   :class: example

   Þegar við vinnum með dreifni kemur eftirfarandi jafna oft að góðum notum

   .. math::

      \sum_{i=1}^n (x_i-\bar x)^2=\sum_{i=1}^n x_i^2 - n\bar x^2.

   Leiðið hana út.

.. admonition:: Lausn
   :class: solution

   .. math::

      \begin{aligned}
      \sum_{i=1}^n (x_i-\bar x)^2
      &=\sum_{i=1}^n \big(x_i^2-2x_i\bar x+\bar x^2\big) \\
      &=\sum_{i=1}^n x_i^2 - 2\bar x\sum_{i=1}^n x_i + n\bar x^2 \\
      &=\sum_{i=1}^n x_i^2 - 2n\bar x^2 + n\bar x^2 \\
      &=\sum_{i=1}^n x_i^2 - n\bar x^2.
      \end{aligned}

Meðaltal og staðalfrávik eru mikið notaðar lýsistærðir af góðri ástæðu. Meðal annars hafa þær eftirfarandi eiginleika:

.. admonition:: Setning 5.2.6
   :class: theorem

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr þýði með meðaltal :math:`\mu` og dreifni :math:`\sigma^2`, með :math:`\sigma < \infty`. Þá gildir að

   -  :math:`E\left[\bar X\right] = \mu`
   -  :math:`\text{Var} \left[ \bar X \right] = \frac{\sigma^2}{n}`
   -  :math:`E \left[ S^2 \right] = \sigma^2`

.. admonition:: Sönnun
   :class: proof

   1. 

      .. math::

         E[\bar X]=E\!\left[\frac{1}{n}\sum_{i=1}^n X_i\right]
         =\frac{1}{n}\sum_{i=1}^n E[X_i]=\mu.

   2. Samkvæmt skilgreiningu er

      .. math:: \operatorname{Var}(\bar X) = E[\bar X^2] - (E[\bar X])^2 

   Reiknum fyrst :math:`E[\bar X^2]` beint út frá tvöföldum summum.

   .. math::

      \begin{aligned}
      \bar X^2
      &=\left(\frac{1}{n}\sum_{i=1}^n X_i\right)^2
      = \frac{1}{n^2}\left(\sum_{i=1}^n X_i\right)\left(\sum_{j=1}^n X_j\right)
      = \frac{1}{n^2}\sum_{i=1}^n\sum_{j=1}^n X_i X_j.
      \end{aligned}

   Athugum að þegar :math:`i\neq j` eru :math:`X_i` og :math:`X_j` óháðar en það sama gildir ekki þegar :math:`i=j`. Skiptum því summunni upp í tilvik eftir því hvort :math:`i=j` eða :math:`i\neq j`.

   .. math::

      \begin{aligned}
      E[\bar X^2]
      &= \frac{1}{n^2}\sum_{i=1}^n\sum_{j=1}^n E[X_i X_j] \\
      &= \frac{1}{n^2}\left(\sum_{i=1}^n E[X_i^2] \;+\; \sum_{i\ne j} E[X_i X_j]\right).
      \end{aligned}

   Þegar :math:`i=j` fáum við :math:`E[X_i^2]=\operatorname{Var}(X_i)+(E[X_i])^2=\sigma^2+\mu^2`

   Fyrir :math:`i\ne j` gefur óhæði :math:`X_i` og :math:`X_j` okkur :math:`E[X_i X_j]=E[X_i]E[X_j]=\mu^2`.

   Fjöldi para með :math:`i=j` er :math:`n` á meðan fjöldi para með :math:`i\ne j` er :math:`n(n-1)`. Því fáum við

   .. math::

      \begin{aligned}
      E[\bar X^2]
      &= \frac{1}{n^2}\Big(n(\sigma^2+\mu^2) + n(n-1)\mu^2\Big) \\
      &= \frac{1}{n^2}\Big(n\sigma^2 + n\mu^2 + n^2\mu^2 - n\mu^2\Big) \\
      &= \frac{1}{n^2}\Big(n\sigma^2 + n^2\mu^2\Big) \\
      &= \frac{\sigma^2}{n} + \mu^2.
      \end{aligned}

   Setjum þetta inn í upphaflegu jöfnuna og fáum

   .. math::

      \operatorname{Var}(\bar X)
      = E[\bar X^2] - (E[\bar X])^2
      = \left(\frac{\sigma^2}{n} + \mu^2\right) - \mu^2
      = \frac{\sigma^2}{n}.

   3. Umritum

      .. math::

         \sum_{i=1}^n (X_i-\bar X)^2=\sum_{i=1}^n (X_i-\mu)^2 - n(\bar X-\mu)^2.

   Þá fæst

   .. math::

      \begin{aligned}
      E\!\left[\sum_{i=1}^n (X_i-\bar X)^2\right] &= E\left[ \sum_{i=1}^n (X_i-\mu)^2 - n(\bar X-\mu)^2 \right] \\
      &=\sum_{i=1}^n \operatorname{Var}(X_i) - n\,\operatorname{Var}(\bar X) \\
      &=n\sigma^2 - n\cdot \frac{\sigma^2}{n} \\
      &=(n-1)\sigma^2.
      \end{aligned}

   Deilum með :math:`n-1` og fáum :math:`E[S^2]=\sigma^2`.

Spanföll vægis munu oft reynast okkur notadrjúg í þessu námskeiði. Þar með talin þessi setning:

.. admonition:: Setning (5.2.7)
   :class: theorem

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr þýði með spanfall vægis :math:`M_X(t)`. Þá er spanfall vægis meðaltalsins

   .. math::  M_{\bar X}(t) = \left( M_X(t/n)\right)^n 

.. admonition:: Sönnun
   :class: proof

   .. math::

      \begin{aligned}
      M_{\bar X}(t)
      &=E\!\left[\exp\!\left(t\cdot \frac{1}{n}\sum_{i=1}^n X_i\right)\right] \\
      &=E\!\left[\prod_{i=1}^n \exp\!\left(\tfrac{t}{n}X_i\right)\right] \\
      &=\prod_{i=1}^n E\!\left[\exp\!\left(\tfrac{t}{n}X_i\right)\right] \\
      &=\big(M_X(t/n)\big)^n.
      \end{aligned}

Notum setninguna til að leysa eftirfarandi dæmi:

.. admonition:: Dæmi
   :class: example

   Sýnið að ef :math:`X\sim N(\mu,\sigma^2)` þá er :math:`M_X(t)=\exp(\mu t + \tfrac{1}{2}\sigma^2 t^2)`.

.. admonition:: Lausn
   :class: solution

   Samkvæmt setningu 5.2.7 er :math:`M_{\bar X}(t)=\exp(\mu t + \tfrac{1}{2}(\sigma^2/n) t^2)` sem svarar til þess að :math:`\bar X\sim N(\mu,\sigma^2/n)`.

Að lokum mun földun slembistærða oft reynst okkur nauðsynleg til að reikna út ýmsar líkindadreifingar. Reglan er eftirfarandi:

.. admonition:: Földun óháðra slembistærða (5.2.9)
   :class: theorem

   Ef :math:`X` og :math:`Y` eru óháðar slembistærðir með þéttiföll :math:`f_X(x)` og :math:`f_Y(y)` og :math:`Z=X+Y`, þá er þéttifall :math:`Z` gefið með

   .. math:: f_Z(z) = \int_{-\infty}^\infty f_X(w)f_Y(z-w)dw 

.. admonition:: Sönnun
   :class: proof

   Látum :math:`X` og :math:`Y` vera óháðar slembistærðir með þéttiföll :math:`f_X` og :math:`f_Y`. Samþéttifall þeirra er

   .. math::  f_{X,Y}(x,y) = f_X(x)\,f_Y(y). 

   Skilgreinum vörpunina

   .. math::  T:\ (x,y)\mapsto (u,v) = (x+y,\ x). 

   Leysum hana fyrir :math:`x` og :math:`y` og fáum

   .. math::  x = v, \qquad y = u-v. 

   Jakóbí fylkið er

   .. math::

       J = \frac{\partial(x,y)}{\partial(u,v)} = \begin{pmatrix} \frac{\partial x}{\partial u} & \frac{\partial x}{\partial v} \\
      \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v} \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 & -1 \end{pmatrix}. 

   Ákveðan Jakobí fylkisins er :math:`\det(J) = -1` sem leiðir af sér að :math:`|\det(J)| = 1`.

   Þá verður nýja samþéttifallið

   .. math::  f_{Z,V}(u,v) = f_{X,Y}(x(u,v),\,y(u,v))\,|\det(J)| = f_{X,Y}(v,\,u-v) = f_X(v)\,f_Y(u-v). 

   Finnum núna jaðarþéttifall :math:`f_Z(u)`

   .. math::  f_Z(u) = \int_{-\infty}^{\infty} f_{Z,V}(u,v)\,dv = \int_{-\infty}^{\infty} f_X(v)\,f_Y(u-v)\,dv. 

   Setjum :math:`u=z`. Þá fæst

   .. math::  f_Z(z) = \int_{-\infty}^{\infty} f_X(w)\,f_Y(z-w)\,dw . 

.. admonition:: Reikniæfing 6
   :class: ath

   Hermið :math:`Z=X+Y` þar sem :math:`X,Y\sim U(0,1)`. Hvert virðist þéttifall :math:`f_Z(z)` vera?

Normaldreifð slembiúrtök
------------------------

Líkindadreifingarnar sem við þekkjum svo vel, normaldreifing, :math:`\chi^2`-dreifing, t-dreifing og F-dreifing eru skemmtilega tengdar innbyrðis. Í hagnýtingum reynist fyrir vikið oft svo að þegar hægt er að framkvæma tvö ólík tilgátupróf til að prófa sömu núlltilgátuna, sem byggja á prófstærðum með ólíkar líkindadreifingar, þá verða niðurstöðurnar algjörlega samkvæmar. Þ.e.a.s. annað hvort hafna bæði prófin núlltilgátunni eða hvorugt. En það er utan efni þessa námskeiðs að fara í öll þau tilvik. Þess í stað fáið þið nokkrar góðar reglur:

.. admonition:: Setning 5.3.1
   :class: theorem

   -  Ef :math:`X_1, \ldots X_n` er slembiúrtak úr :math:`n(\mu, \sigma^2)` þá eru lýsistærðinar :math:`\bar X` og :math:`S^2` óháðar slembistærðir
   -  Ef :math:`X_1, \ldots X_n` er slembiúrtak úr :math:`n(\mu, \sigma^2)` þá er :math:`\bar X \sim n(\mu, \sigma^2/n)`
   -  Ef :math:`X_1, \ldots X_n` er slembiúrtak úr :math:`n(\mu, \sigma^2)` þá fylgir :math:`(n-1)S^2/\sigma^2` líkindadreifingunni :math:`\chi^2_{n-1}`

Sjá sönnun í C&B

.. admonition:: Setning 5.3.2
   :class: theorem

   -  Ef að :math:`Z \sim n(0,1)`, þá fylgir :math:`Z^2 \sim \chi^2_1`.
   -  Ef að :math:`X_1, \ldots, X_n` eru óháðar og :math:`X_i \sim \chi^2_{p_i}` , þá fylgir :math:`X_1 + \cdots X_n \sim \chi^2_p` þar sem :math:`p=\sum_{i=1}^n p_i`

Sjá sönnun í C&B

**Leiddar dreifingar: t og F.** Dreifingarnar sem við notum mest í hagnýtingum, t-dreifing og F-dreifing, verða til beint úr normal- og :math:`\chi^2`-dreifingunum hér að ofan. Þær koma upp þegar við þurfum að meta óþekkta dreifni í stað þess að þekkja hana.

Ef :math:`X_1, \ldots, X_n` er slembiúrtak úr :math:`n(\mu, \sigma^2)` vitum við að

.. math::  \frac{\bar X - \mu}{\sigma/\sqrt n} \sim n(0,1). 

Ef :math:`\sigma` væri þekkt mætti nota þessa stærð beint til að álykta um :math:`\mu`. Yfirleitt er :math:`\sigma` hins vegar óþekkt, svo við setjum úrtaksstaðalfrávikið :math:`S` í staðinn og skoðum :math:`\frac{\bar X - \mu}{S/\sqrt n}`. Til að finna líkindadreifingu hennar margföldum við með :math:`\sigma/\sigma` og umröðum:

.. math::  \frac{\bar X - \mu}{S/\sqrt n} = \frac{(\bar X - \mu)\big/(\sigma/\sqrt n)}{\sqrt{S^2/\sigma^2}} = \frac{(\bar X - \mu)\big/(\sigma/\sqrt n)}{\sqrt{\dfrac{(n-1)S^2/\sigma^2}{\,n-1\,}}}. 

Teljarinn er :math:`n(0,1)` og stærðin undir rótinni er :math:`\chi^2_{n-1}/(n-1)`, hvort tveggja samkvæmt setningu 5.3.1. Þar að auki eru teljari og nefnari óháð, því :math:`\bar X` og :math:`S^2` eru óháð. Stærðin er því af gerðinni :math:`U/\sqrt{V/p}` þar sem :math:`U \sim n(0,1)` og :math:`V \sim \chi^2_p` eru óháð. Það er einmitt skilgreiningin á t-dreifingu.

.. admonition:: Skilgreining 5.3.4 (t-dreifing Students)
   :class: skilgr

   Látum :math:`U \sim n(0,1)` og :math:`V \sim \chi^2_p` vera óháðar. Þá segjum við að slembistærðin

   .. math::  T = \frac{U}{\sqrt{V/p}} 

   fylgi *t-dreifingu Students* með :math:`p` frígráður (e. degrees of freedom), ritað :math:`T \sim t_p`. Þéttifall hennar er

   .. math::  f_T(t) = \frac{\Gamma\!\left(\frac{p+1}{2}\right)}{\Gamma\!\left(\frac{p}{2}\right)}\,\frac{1}{\sqrt{p\pi}}\,\frac{1}{\left(1 + t^2/p\right)^{(p+1)/2}}, \qquad -\infty < t < \infty. 

   Sérstaklega, ef :math:`X_1, \ldots, X_n` er slembiúrtak úr :math:`n(\mu, \sigma^2)`, þá er

   .. math::  \frac{\bar X - \mu}{S/\sqrt n} \sim t_{n-1}. 

Þessi síðasta niðurstaða er undirstaða t-prófanna og t-öryggisbilanna sem við notum í köflum 8 og 9.

.. admonition:: Athugasemd
   :class: aths

   t-dreifingin er samhverf um núll með þyngri hala en normaldreifingin og hefur ekki vægi af öllum stigum: :math:`t_p` hefur aðeins :math:`p-1` endanleg vægi. Þannig hefur :math:`t_1`, sem er Cauchy-dreifing, hvorki væntigildi né dreifni. Almennt gildir

   .. math::  E(T) = 0 \ \ (p > 1), \qquad \operatorname{Var}(T) = \frac{p}{p-2} \ \ (p > 2). 

   Þegar :math:`p` vex stefnir :math:`t_p` að :math:`n(0,1)`, sem samræmist því að fyrir stórt :math:`n` er :math:`S \approx \sigma`.

F-dreifingin verður til á svipaðan hátt en með tveimur úrtökum og kemur eðlilega upp sem líkindadreifing hlutfalls tveggja dreifna. Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr :math:`n(\mu_X, \sigma_X^2)` og :math:`Y_1, \ldots, Y_m` óháð slembiúrtak úr :math:`n(\mu_Y, \sigma_Y^2)`. Ef við viljum bera saman breytileika úrtakanna tveggja er hlutfallið

.. math::  \frac{S_X^2/\sigma_X^2}{S_Y^2/\sigma_Y^2} 

áhugavert. Bæði :math:`S_X^2/\sigma_X^2` og :math:`S_Y^2/\sigma_Y^2` eru kvörðuð :math:`\chi^2`-stærð, deilt með sínum frígráðum, og þau eru óháð. Þar með fæst F-dreifingin.

.. admonition:: Skilgreining 5.3.6 (F-dreifing Snedecors)
   :class: skilgr

   Látum :math:`U \sim \chi^2_p` og :math:`V \sim \chi^2_q` vera óháðar. Þá segjum við að slembistærðin

   .. math::  F = \frac{U/p}{V/q} 

   fylgi *F-dreifingu Snedecors* með :math:`p` og :math:`q` frígráður, ritað :math:`F \sim F_{p,q}`. Sérstaklega, með úrtökin tvö að ofan, er

   .. math::  \frac{S_X^2/\sigma_X^2}{S_Y^2/\sigma_Y^2} \sim F_{n-1,\,m-1}. 

   Þéttifall hennar er

   .. math::  f_F(x) = \frac{\Gamma\!\left(\frac{p+q}{2}\right)}{\Gamma\!\left(\frac{p}{2}\right)\Gamma\!\left(\frac{q}{2}\right)}\left(\frac{p}{q}\right)^{p/2}\frac{x^{(p/2)-1}}{\left[\,1 + (p/q)x\,\right]^{(p+q)/2}}, \qquad 0 < x < \infty. 

Innbyrðis tengsl þessara dreifinga eru svo dregin saman í næstu setningu.

.. admonition:: Setning 5.3.8
   :class: theorem

   -  Ef :math:`X \sim F_{p,q}` þá :math:`\frac{1}{X} \sim F_{q,p}`
   -  Ef :math:`X \sim t_q` þá :math:`X^2 \sim F_{1,q}`

Sjá sönnun í C&B

.. admonition:: Reikniæfing 7
   :class: ath

   Sannreynið reglurnar hér að ofan með hermunum

Röðunarstærðir
--------------

Það reynist oft bæði lýsandi og notadrjúgt að geta reiknað út röðunarstærðir.

.. admonition:: Röðunarstærðir
   :class: skilgr

   *Röðunarstærðir* slembiúrtaks :math:`X_1, \ldots, X_n` eru stærðarröð útkomanna í vaxandi röð. Þær eru táknaðar :math:`X_{(1)}, \ldots, X_{(n)}`

Dæmi um röðunarstærðir eru t.d. minnsta gildi slembiúrtaks og miðgildi slembiúrtaks.

.. admonition:: Dæmi
   :class: example

   Skrifið spönn slembiúrtaks með rithættinum hér að ofan

.. admonition:: Lausn
   :class: solution

   Spönn slembiúrtaks er tvenndin :math:`\left( X_{(1)}, X_{(n)} \right)`

Samleitnihugtök
---------------

Að lokum ætlum við að skoða nokkur afar mikilvæg samleitnihugtök sem leiða af sér magnaðar setningar. Nú erum við ekki að vinna með slembiúrtök, þ.e.a.s. mengi óháðra slembistærða með sömu líkindadreifingu, heldur runur af slembistærðum sem hafa ekki sömu líkindadreifinguna en stefna að einhverju markgildi. Þar sem slembistærðir eru í raun föll en ekki tölur er hægt að skoða margar ólíkar gerðir af samleitni. Fyrsta gerðin af samleitni sem við ætlum að skoða er *samleitni í líkum*.

.. admonition:: Samleitni í líkum (5.5.1)
   :class: skilgr

   Runa af slembistærðum :math:`X_1, \ldots, X_n` er *samleitin í líkum* að slembistærð :math:`X`, ef fyrir sérhvert :math:`\varepsilon > 0` gildir að

   .. math::  \lim_{n\to \infty} P(|X_n-X| < \varepsilon) = 1 

   til þæginda er samleitni í líkum oft táknuð

   .. math::  X_n \xrightarrow{p} X 

Sjá sönnun í C&B. Samleitni í líkum leiðir af sér veika lögmál mikils fjölda:

.. admonition:: Veika lögmál mikils fjölda
   :class: skilgr

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak af slembistærðum með væntigildi :math:`\mu` og dreifni :math:`\sigma^2`. Þá gildir fyrir sérhvert :math:`\varepsilon >0` að

   .. math::  \lim_{n\to \infty} P(|\bar X_n-\mu| < \varepsilon) = 1 

.. admonition:: Sönnun
   :class: proof

   Ójafna Chebyshev gefur

   .. math::

      P(|\bar X_n-\mu|\ge \varepsilon)\le \frac{\operatorname{Var}(\bar X_n)}{\varepsilon^2}
      =\frac{\sigma^2}{n\varepsilon^2}\to 0.

Samleitni í líkum hefur þann óskaplega góða eiginleika að hún *varðveitist* þó svo að við beitum einhverri samfelldri vörpun á slembistærðirnar. Þ.e.

.. admonition:: Setning 5.5.4
   :class: theorem

   Ef :math:`X_1, \ldots X_n` eru samleitnar í líkum að :math:`X` og :math:`h` er samfellt fall þá eru :math:`h(X_1), \ldots, h(X_n)` samleitnar í líkum að :math:`h(X)`.

Í kjölfarið á samleitni á líkum fáum við annað samleitnihugtak sem virkar e.t.v. við fyrstu sýn svipað að sjá en er þó í eðli sínu talsvert ólíkt.

.. admonition:: Næstum örugg samleitni
   :class: skilgr

   Runa af slembistærðum :math:`X_1, \ldots, X_n` er *næstum örugglega samleitin* að slembistærð :math:`X` ef

   .. math:: P( \lim_{n\to\infty} |X_n  - X| < \varepsilon) = 1 

   til þæginda er næstum örugg samleitni oft táknuð

   .. math::  X_n \xrightarrow{a.s.} X 

Skoðið vel muninn í samleitni í líkum og næstum öruggri samleitni. Í fyrra tilvikinu skoðum við markgildi af líkum (s.s. bara tölum), í því seinna líkur á markgildi.

Af næstum öryggri samleitni fæst *sterka lögmál mikils fjölda*:

.. admonition:: Sterka lögmál mikils fjölda
   :class: theorem

   Ef :math:`X_1, \ldots X_n` er slembiúrtak af slembistærðum með væntigildi :math:`\mu` og dreifni :math:`\sigma^2 < \infty`, þá gildir fyrir sérhvert :math:`\varepsilon >0` að

   .. math:: P\left( \lim_{n\to \infty} |\bar X_n - \mu| < \varepsilon \right) = 1 

Að lokum skoðum við síðasta samleitnihugtakið en þá skoðum við líkur á fallgildum í einhverjum punkti, fyrir runu af dreififöllum:

.. admonition:: Samleitni í dreifingu
   :class: skilgr

   Runa af slembistærðum :math:`X_1, \ldots, X_n` er samleitin í dreifingu að slembistærð :math:`X` ef

   .. math::  \lim_{n\to\infty}F_{X_n}(x) = F_X(x) 

   í sérhverjum punkti :math:`x` þar sem :math:`F_X(x)` er samfelld. Til þæginda notum við oft ritháttinn

   .. math::  F_n \xrightarrow{d} F

Athugið að hér er öll óvissa farin úr myndinni. Við erum ekki að vinna með slembistærðir heldur dreififöll þeirra.

.. admonition:: Setning 5.5.12
   :class: theorem

   Ef að runa af slembistærðum :math:`X_1, \ldots, X_n` stefnir í líkum að slembistærð :math:`X` þá stefnir runan einnig í dreifingu að slembistærð :math:`X`.

Sönnunin er skilin eftir sem dæmi í C&B. Ég hvet ykkur til að spreyta ykkur á henni :)

Takið eftir að þetta gengur bara í aðra áttina. Samleitni í dreifingu segir ekkert um það hvort slembistærðirnar sjálfar séu að nálgast hver aðra, aðeins að dreififöllin geri það, svo almennt leiðir samleitni í dreifingu ekki af sér samleitni í líkum. Eina undantekningin er þegar markgildið er fasti, því þá falla hugtökin tvö saman. Það er einmitt ástæðan fyrir því að setning Slutsky hér að neðan krefst þess að :math:`Y_n` stefni í líkum að fasta en ekki bara í dreifingu.

Að lokum fáum við nú drottninguna sjálfa, höfuðsetningu tölfræðinnar sem er einnig þýdd sem meginmarkgildissetningin:

.. admonition:: Höfuðsetning tölfræðinnar
   :class: theorem

   Ef :math:`X_1,\ldots,X_n` er slembiúrtak með :math:`E[X_i]=\mu` og :math:`\operatorname{Var}(X_i)=\sigma^2<\infty` þá

   .. math::

      \frac{\bar X_n - \mu}{\sigma/\sqrt n} \xrightarrow{d} N(0,1).

Sönnunin er því miður ekkert sérlega krassandi. Sjá C&B.

Það sem gerir setninguna svona magnaða er hversu almenn hún er: sama hvaða líkindadreifingu :math:`X_i` hafa, svo lengi sem dreifnin er endanleg, þá verður staðlað meðaltal þeirra því sem næst normaldreift fyrir nógu stórt :math:`n`. Þetta er ástæðan fyrir því að normaldreifingin skýtur upp kollinum aftur og aftur í ályktunartölfræði og hún liggur til grundvallar mörgum prófanna og bilanna í köflum 8, 9 og 10.

.. admonition:: Reikniæfing 8
   :class: ath

   Notið hermun til að reikna :math:`\operatorname{Exp}(1)` fyrir nokkur ólík vaxandi gildi á :math:`n` (þ.e.a.s. veldisdreifingu með væntigildi 1). Reiknið :math:`Z=(\bar X-1)/(1/\sqrt n)` og berið við stöðluðu normladreifinguna með QQ-plotti. Við hvaða gildi á :math:`n` virðist samleitni vera náð?

Að lokum fáum við setningu Slutsky sem sömuleiðis mun reynast okkur ansi vel í næstu köflum

.. admonition:: Setning Slutsky (5.5.17)
   :class: theorem

   Ef :math:`X_n \xrightarrow{d} X` og :math:`Y_n \xrightarrow{p} a` þá gildir

   1. :math:`X_n+Y_n \xrightarrow{d} X+a`
   2. :math:`Y_n X_n \xrightarrow{d} aX`.

Sjá sönnun í C&B.

Delta-aðferðin
--------------

Höfuðsetning tölfræðinnar segir okkur hvernig stöðluð útgáfa af meðaltali hegðar sér þegar :math:`n` verður stórt. En oft höfum við ekki áhuga á meðaltalinu sjálfu heldur á einhverju falli af því. Sem dæmi má nefna *oddahlutfallið* :math:`\frac{p}{1-p}` þegar við metum líkindi :math:`p` en það er mikið notað í líftölfræði. *Delta-aðferðin* gefur okkur aðfellulíkindadreifingu slíkra falla.

Aðferðin byggir á Taylor-liðun. Gerum ráð fyrir að :math:`T` sé slembistærð með væntigildi :math:`\theta` og að :math:`g` sé diffranlegt fall. Fyrsta stigs Taylor-liðun um :math:`\theta` gefur

.. math::  g(T) \approx g(\theta) + g'(\theta)(T - \theta). 

Ef við tökum væntigildi beggja vegna fáum við nálgunina

.. math::  E\,g(T) \approx g(\theta), 

og ef við reiknum dreifni beggja vegna fáum við

.. math::  \operatorname{Var} g(T) \approx \left[g'(\theta)\right]^2 \operatorname{Var} T. 

Þessar tvær nálganir eru gagnlegar einar og sér til að áætla væntigildi og dreifni falls af slembistærð með því að nota aðeins væntigildi og dreifni slembistærðarinnar sjálfrar. En þær leiða líka af sér öfluga alhæfingu á höfuðsetningu tölfræðinnar.

.. admonition:: Delta-aðferðin (5.5.24)
   :class: theorem

   Látum :math:`Y_n` vera runu slembistærða sem uppfyllir

   .. math::  \sqrt n\,(Y_n - \theta) \xrightarrow{d} N(0, \sigma^2). 

   Ef :math:`g` er fall þannig að :math:`g'(\theta)` er til og :math:`g'(\theta) \neq 0`, þá gildir

   .. math::  \sqrt n\,\left(g(Y_n) - g(\theta)\right) \xrightarrow{d} N\!\left(0,\ \sigma^2 \left[g'(\theta)\right]^2\right). 

.. admonition:: Sönnun
   :class: proof

   Taylor-liðum :math:`g(Y_n)` um :math:`\theta`:

   .. math::  g(Y_n) = g(\theta) + g'(\theta)(Y_n - \theta) + R_n, 

   þar sem afgangsliðurinn :math:`R_n` stefnir hraðar á núll en :math:`(Y_n - \theta)`. Þar sem :math:`\sqrt n\,(Y_n - \theta)` er samleitin í dreifingu stefnir :math:`Y_n - \theta` á núll í líkum, svo :math:`Y_n \xrightarrow{p} \theta` og þar með stefnir afgangsliðurinn á núll í líkum. Umritum

   .. math::  \sqrt n\,\left(g(Y_n) - g(\theta)\right) = g'(\theta)\,\sqrt n\,(Y_n - \theta) + \sqrt n\, R_n. 

   Fyrri liðurinn stefnir í dreifingu á :math:`N\!\left(0, \sigma^2[g'(\theta)]^2\right)` og seinni liðurinn á núll í líkum. Setning Slutsky (5.5.17) gefur þá niðurstöðuna.

.. admonition:: Dæmi: Oddahlutfall (5.5.19)
   :class: example

   Látum :math:`X_1, \ldots, X_n` vera óháðar :math:`\mathrm{Bernoulli}(p)` slembistærðir og :math:`\hat p = \frac{1}{n}\sum_{i=1}^n X_i`. Áhugastikinn er oddahlutfallið :math:`g(p) = \frac{p}{1-p}`. Finnið aðfelludreifingu :math:`\frac{\hat p}{1 - \hat p}`.

.. admonition:: Lausn
   :class: solution

   Höfuðsetning tölfræðinnar gefur :math:`\sqrt n\,(\hat p - p) \xrightarrow{d} N\!\left(0,\, p(1-p)\right)`. Hér er :math:`g(p) = \frac{p}{1-p}` með

   .. math::  g'(p) = \frac{1}{(1-p)^2}. 

   Delta-aðferðin gefur því

   .. math::  \sqrt n\left( \frac{\hat p}{1 - \hat p} - \frac{p}{1-p} \right) \xrightarrow{d} N\!\left(0,\ \frac{1}{(1-p)^4}\, p(1-p)\right) = N\!\left(0,\ \frac{p}{(1-p)^3}\right). 

   Samsvarandi nálgun á dreifninni er :math:`\operatorname{Var}\!\left(\frac{\hat p}{1-\hat p}\right) \approx \frac{p}{n(1-p)^3}`.

Þegar :math:`g'(\theta) = 0` fellur fyrsta stigs liðurinn niður og fyrsta stigs nálgunin dugar ekki. Þá tökum við einn lið til viðbótar í Taylor-liðuninni og fáum annars stigs útgáfu.

.. admonition:: Annars stigs delta-aðferð (5.5.26)
   :class: theorem

   Látum :math:`\sqrt n\,(Y_n - \theta) \xrightarrow{d} N(0, \sigma^2)`. Ef :math:`g'(\theta) = 0` en :math:`g''(\theta)` er til og ekki núll, þá gildir

   .. math::  n\left(g(Y_n) - g(\theta)\right) \xrightarrow{d} \sigma^2\,\frac{g''(\theta)}{2}\,\chi^2_1. 

Delta-aðferðin á sér líka fjölvíða útgáfu sem nýtist þegar fallið byggir á fleiri en einni slembistærð, til dæmis hlutfalli tveggja meðaltala.

.. admonition:: Fjölvíð delta-aðferð (5.5.28)
   :class: theorem

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak af slembivigrum með :math:`E(X_i) = \mu = (\mu_1, \ldots, \mu_p)` og samdreifni :math:`\operatorname{Cov}(X_{ik}, X_{jk}) = \sigma_{ij}`. Fyrir fall :math:`g` með samfelldar fyrsta stigs hlutafleiður og gildi á :math:`\mu` þar sem

   .. math::  \tau^2 = \sum_i \sum_j \sigma_{ij}\,\frac{\partial g(\mu)}{\partial \mu_i}\,\frac{\partial g(\mu)}{\partial \mu_j} > 0, 

   gildir

   .. math::  \sqrt n\left(g(\bar X_1, \ldots, \bar X_p) - g(\mu_1, \ldots, \mu_p)\right) \xrightarrow{d} N(0, \tau^2). 

Delta-aðferðin leggur grunninn að ýmsu í kafla 10, meðal annars aðfelluskilvirkni sennileikametla, Wald-prófum og hallaprófum. Takið því vel eftir henni.

.. admonition:: Reikniæfing 9
   :class: ath

   Hermið :math:`\hat p` úr :math:`\mathrm{Bernoulli}(p)` fyrir nokkur vaxandi gildi á :math:`n` og berið úrtaksdreifingu :math:`\frac{\hat p}{1 - \hat p}` saman við normaldreifinguna sem delta-aðferðin spáir fyrir um (til dæmis með QQ-riti). Við hvaða gildi á :math:`n` virðist nálgunin orðin góð? Hvað gerist þegar :math:`p` er nálægt 1 og hvers vegna?

Efni sem við sleppum
--------------------

Svo það fari ekki á milli mála þá sleppum við kafla 5.6 (leiðir til að búa til slembiúrtök). Delta-aðferðina (5.5.4) tökum við hins vegar fyrir hér að ofan.
