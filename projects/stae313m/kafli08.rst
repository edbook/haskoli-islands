.. _c.tilgataprof:

Tilgátupróf
===========

Í þessum kafla fáum við að njóta ágóðans af því að hafa kafað svona vel í ýmsa eiginleika lýsistærða því núna sjáum við hvernig má nota þær til að búa til góð tilgátupróf. Líkt og áður er kaflanum skipt upp í tvennt, leiðir til að *finna* tilgátupróf og leiðir til að *meta* tilgátupróf.

.. admonition:: Tilgáta (8.1.1)
   :class: skilgr

   Tilgáta er fullyrðing um stika líkindadreifingar

.. admonition:: Núlltilgáta og gagntilgáta (8.1.2)
   :class: skilgr

   Tilgátupróf samanstanda af tveimur gagnstæðum tilgátum, þ.e. *núlltilgátu*, táknuð :math:`H_0` og *gagntilgátu*, táknuð :math:`H_1`.

Formlega skrifum við

.. math::

   \begin{aligned}
   &H_0: \theta \in \Theta_0 \\
   &H_1: \theta \in \Theta_0^C \\
   \end{aligned}

í samræmi við það að núlltilgátan sé sú að stikinn taki tiltekið eða tiltekin gildi og gagntilgátan er andstæða núlltilgátunnar.

.. admonition:: Dæmi
   :class: example

   Gerum ráð fyrir að við séum að framkvæma tveggja hópa t-próf með þeirri von að geta fullyrt að það sé munur á meðaltali hópanna tveggja. Hver væri núlltilgátan og gagntilgátan ef við værum að framkvæma tvíhliða próf? En ef við framkvæmum einhliða próf?

.. admonition:: Lausn
   :class: solution

   Ef við framkvæmum tvíhliða tilgátupróf eru tilgáturnar

   .. math::

      \begin{aligned}
      &H_0: \mu_1 - \mu_2 = 0 \\
      &H_1: \mu_1 - \mu_2 \neq 0  \\
      \end{aligned}

   Ef við framkvæmum einhliða tilgátupróf eru tilgáturnar

   .. math::

      \begin{aligned}
      &H_0: \mu_1 - \mu_2 \leq 0 \\
      &H_1: \mu_1 - \mu_2 > 0  \\
      \end{aligned}

.. admonition:: Tilgátupróf (8.1.3)
   :class: skilgr

   *Tilgátupróf* er er regla sem ákvarðar: - fyrir hvaða útkomur úrtaks munum við ekki hafna núlltilgátunni :math:`H_0`. - fyrir hvaða útkomur úrtaks munum við hafna núlltilgátunni :math:`H_0` og fullyrða :math:`H_1`.

   *Höfnunarsvæði* er það hlutrúm útkomurúmsins þar sem núlltilgátunni er hafnað.

Þið takið e.t.v. eftir því að höfundar bókarinnar hafa ekki áhyggjur af því að tala um að samþykkja núlltilgátur en ég er þeim ósammála, þar sem það gæti komið ykkur rækilega í koll í hagnýtingum. Ég ætla því að reyna að halda okkur bara við þessi hugtök og þetta orðalag.

Leiðir til að finna tilgátupróf
-------------------------------

Sennileikahlutfallspróf
~~~~~~~~~~~~~~~~~~~~~~~

Hugmyndin að baki sennleikahlutfallsprófi er sú að við berum saman hversu vel gögnin styðja bestu mögulega val á :math:`\theta` innan :math:`H_0` við besta mögulega val á :math:`\theta` án nokkurra takmarkana. Ef hlutfallið er lítið, bendir það til þess að val á :math:`\theta` utan :math:`H_0` útskýri gögnin mun betur.

.. admonition:: Sennileikahlutfallspróf (8.2.1)
   :class: skilgr

   *Sennileikahlutfallspróf* er sérhvert tilgátupróf sem prófar tilgáturnar :math:`H_0: \theta \in \Theta_0` á móti :math:`H_1: \theta \in \Theta_0^C` með prófstærðinni

   .. math::   \lambda(\mathbf x) = \frac{\sup_{\Theta_0} L(\theta|\mathbf x)}{\sup_\Theta L(\theta|\mathbf x)} 

   og hefur höfnunarsvæðið :math:`\{\mathbf x : \lambda (\mathbf x) \leq c \}`, þar sem :math:`c` er einhver tala þannig að :math:`0 \leq c \leq 1`.

Í kafla 8.3 er svo fjallað um leiðir til að velja gildið á :math:`c`. Ef við látum :math:`\hat \theta_0` tákna það gildi á :math:`\theta` sem hámarkar sennileikafallið meðal allra :math:`\theta \in \Theta_0` þá verður prófstærð sennileikahlutfallsprófsins einfaldlega

.. math::   \lambda(\mathbf x) = \frac{ L(\hat \theta_0|\mathbf x)}{ L(\hat \theta|\mathbf x)} 

.. admonition:: Dæmi
   :class: example

   Gerum ráð fyrir að við séum með slembiúrtak :math:`X_1,\ldots,X_n \stackrel{\text{iid}}{\sim} \mathcal N(\mu,\sigma^2)` með þekktu :math:`\sigma^2`.

   Finnið prófstærð sennileikahlutfallsprófs sem prófar tilgáturnar

   .. math::

      H_0:\ \mu=\mu_0
      \qquad\text{á móti}\qquad
      H_1:\ \mu \ne \mu_0.

.. admonition:: Lausn
   :class: solution

   Sennileikafallið er

   .. math::

      L(\mu\mid \mathbf x)=\prod_{i=1}^n \frac{1}{\sqrt{2\pi}\sigma}
      \exp\!\Big\{-\tfrac{1}{2\sigma^2}(x_i-\mu)^2\Big\}.

   :math:`\Theta_0` inniheldur einungis gildið :math:`\mu_0` svo :math:`\hat\mu_0=\mu_0`. :math:`\hat \mu` er svo sennileikametillinn fyrir normaldreifingu sem við höfum áður séð að er :math:`\hat\mu=\bar x`. Þá fæst sennileikahlutfallið

   .. math::

      \lambda(\mathbf x)=\frac{L(\mu_0\mid \mathbf x)}{L(\bar x\mid \mathbf x)}
      =\exp\!\Big\{-\frac{n}{2\sigma^2}(\bar x-\mu_0)^2\Big\}.

   Því höfnum við :math:`H_0` þegar :math:`\lambda(\mathbf x)` er lítið sem samsvarar því að

   .. math::

      \frac{\sqrt n\,|\bar X-\mu_0|}{\sigma} 

   sé stórt.

.. admonition:: Setning 8.2.4
   :class: theorem

   Ef :math:`T(\mathbf X)` er nægjanleg lýsistærð fyrir :math:`\theta`, :math:`\lambda^*(t)` er sennileikametill :math:`T` og :math:`\lambda(\mathbf x)` er sennileikametill :math:`\mathbf X`, þá er :math:`\lambda^*(T(\mathbf x)) = \lambda(\mathbf x)` fyrir sérhvert :math:`x` í útkomurúminu.

.. admonition:: Sönnun
   :class: proof

   Ef :math:`T(\mathbf X)` er nægjanleg má þátta þéttifallið í

   .. math::

      f(\mathbf x\mid \theta)=h(\mathbf x)\,g\big(T(\mathbf x),\theta\big).

   Þá er

   .. math::

      \begin{aligned}
      \lambda(\mathbf x)
      &=\frac{\sup_{\theta\in\Theta_0} f(\mathbf x\mid \theta)}
      {\sup_{\theta\in\Theta} f(\mathbf x\mid \theta)}\\
      &=\frac{\sup_{\theta\in\Theta_0} h(\mathbf x)\,g(T(\mathbf x),\theta)}
      {\sup_{\theta\in\Theta} h(\mathbf x)\,g(T(\mathbf x),\theta)}\\
      &=\frac{\sup_{\theta\in\Theta_0} g(T(\mathbf x),\theta)}
      {\sup_{\theta\in\Theta} g(T(\mathbf x),\theta)} \\
      &=\lambda^{*}\!\big(T(\mathbf x)\big).
      \end{aligned}

   Þar með er :math:`\lambda^{*}(T(\mathbf x))=\lambda(\mathbf x)` fyrir sérhvert :math:`\mathbf x`.

Þáttunarkenningin segir okkur að allar upplýsingar um :math:`\theta` sem snerta sennileika fara í gegnum :math:`T(\mathbf X)`. Því er ekki aðeins þægilegra heldur jafnframt jafngilt (fyrir sennileikahlutfallspróf) að vinna með lýsistærðina :math:`T` í stað hráu gagnana.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n \stackrel{\text{iid}}{\sim} \mathrm{Pois}(\lambda)`. Leiðið út prófstærð fyrir sennleikahlutfallspróf til að prófa

   .. math::

      H_0:\ \lambda=\lambda_0 \qquad \text{á móti} \qquad H_1:\ \lambda\ne \lambda_0.

.. admonition:: Lausn
   :class: solution

   Sennileikafallið er

   .. math::

      L(\lambda\mid \mathbf x)
      = \prod_{i=1}^n \frac{e^{-\lambda}\lambda^{x_i}}{x_i!}
      = e^{-n\lambda}\lambda^{\sum x_i}\,\prod_{i=1}^n \frac{1}{x_i!}
      = \Big(\prod_{i=1}^n \frac{1}{x_i!}\Big)\, e^{-n\lambda}\lambda^{t}.

   :math:`\Theta_0` inniheldur bara eitt gildi, :math:`\lambda_0`, svo :math:`\hat\lambda_0=\lambda_0`.

   Sennileikametillin :math:`\hat\lambda=\bar X = t/n` fæst svo með því að hámarka :math:`\ell(\lambda)=\log L`.

   Sennileikahlutfallið er

   .. math::

      \lambda(\mathbf x)
      = \frac{L(\lambda_0\mid \mathbf x)}{L(\hat\lambda\mid \mathbf x)}
      = \frac{e^{-n\lambda_0}\lambda_0^{t}}
             {e^{-n\hat\lambda}\hat\lambda^{t}}
      = \exp\!\big\{-n(\lambda_0-\hat\lambda)\big\}\,
        \Big(\frac{\lambda_0}{\hat\lambda}\Big)^{t}.

   Þá fæst prófstærðin

   .. math::

      -2\log\lambda
      = -2\Big[-n(\lambda_0-\hat\lambda) + t\log\Big(\frac{\lambda_0}{\hat\lambda}\Big)\Big]
      = 2\Big[n(\hat\lambda-\lambda_0) + t\log\Big(\frac{\hat\lambda}{\lambda_0}\Big)\Big].

   Setjum :math:`\hat\lambda=\bar X` og :math:`t=n\bar X`. Þá

   .. math::

      -2\log\lambda
      = 2n\Big(\bar X\log\frac{\bar X}{\lambda_0} - (\bar X-\lambda_0)\Big).

Bayesísk próf
~~~~~~~~~~~~~

Af sömu ástæðu og áður erum við með snubbótta umræðu um Bayesísk próf þar sem þau eru sérstaklega tekin fyrir í Hagnýtum Bayesískum líkönum.

Í Bayesískri tölfræði er lítum við svo á að :math:`\theta` sé slembistærð með fyrirframdreifingu :math:`\pi(\theta)` sem leiðir af sér eftirádreifinguna

.. math::

   \pi(\theta\mid \mathbf x)\ \propto\ L(\theta\mid \mathbf x)\,\pi(\theta).

Tilgátupróf byggja svo á því að hafna :math:`H_0` ef :math:`P(\Theta_0\mid \mathbf x)=\int_{\Theta_0}\pi(\theta\mid \mathbf x)\,d\theta` er lítið.

Samsettar núlltilgátur
~~~~~~~~~~~~~~~~~~~~~~

Stundum er hægt að nota einfaldar núlltilgátur til að smíða flóknar núlltilgátur, til dæmis

.. math::  H_0: \theta \in \cap_{\gamma\in\Gamma} \, \Theta_\gamma

þá verður höfnunarsvæðið

.. math::  H_0: \theta \in \cap_{\gamma\in\Gamma} \, \Theta_\gamma

Bókin tekur fínt dæmi um tvíhliða :math:`t`-próf til að skoða þetta.

Leiðir til að meta tilgátupróf
------------------------------

Afl og villulíkur
~~~~~~~~~~~~~~~~~

Þegar við skrifum :math:`H_0:\ \theta\in\Theta_0` og :math:`H_1:\ \theta\in\Theta_0^c` erum við að greina á milli *viðmiðunarheims* (þar sem við viljum halda villulíkunum í skefjum) og *gagntilvikanna* þar sem frávik frá viðmiðinu skipta okkur máli. Þessi aðgreining endurspeglast síðar í hugtökunum *stærð* og *afl* prófs.

.. admonition:: Villulíkur
   :class: skilgr

   Villulíkur tilgátuprófs með höfnunarsvæði :math:`R` eru :math:`P(\mathbf X \in R)` ef :math:`\theta \in \Theta_0`.

.. list-table:: Ákvarðanir og villur í tilgátuprófi
   :header-rows: 1
   :stub-columns: 1

   * -
     - Hafna ekki :math:`H_0`
     - Hafna :math:`H_0`
   * - Sannleikur :math:`H_0`
     - Rétt ákvörðun
     - Villa af gerð I
   * - Sannleikur :math:`H_1`
     - Villa af gerð II
     - Rétt ákvörðun

.. admonition:: Afl (8.3.1)
   :class: skilgr

   *Afl* tilgátuprófs með höfnunarsvæði :math:`R` ef fallið

   .. math::  \beta(\theta) = P_\theta(\mathbf X \in R)

   Í fullkomnum heimi væri :math:`\beta(\theta) = 0` ef :math:`\theta \in \Theta_0` en 1 annars, en það er nær aldrei raunin.

.. admonition:: Reikniæfing 21
   :class: ath

   Skoðum núna afl hefðbundins t-prófs. Gerið ráð fyrir að þið séuð með normaldreifð gögn eins og áður en :math:`\sigma` er óþekkt. Búið til tilgátupróf sem notar prófstærðina :math:`T = \frac{\bar x - \mu_0}{S / \sqrt n}` og hafnar núlltilgátunni ef :math:`|T| \geq t_{n - 1, 1 - \alpha/2}`. Skoðið hvernig afl prófsins breytist sem fall af :math:`\mu`, :math:`\sigma` og :math:`n`.

.. admonition:: Stærð tilgátuprófs
   :class: skilgr

   Tilgátupróf með afl :math:`\beta(\theta)` er af stærð :math:`\alpha` ef :math:`\sup_{\theta\in\Theta_0} \beta(\theta) = \alpha`.

.. admonition:: Stig tilgátuprófs
   :class: skilgr

   Tilgátupróf með afl :math:`\beta(\theta)` er af stigi :math:`\alpha` ef :math:`\sup_{\theta\in\Theta_0} \beta(\theta) \leq \alpha`.

Skoðið vel hvernig stærð tilgátuprófs tengist villulíkum þess.

.. admonition:: Óbjagað tilgátupróf
   :class: skilgr

   Tilgátupróf með afl :math:`\beta(\theta)` er *óbjagað* ef

   .. math::  \beta(\theta') \geq \beta(\theta^{''}) 

   fyrir öll :math:`\theta' \in \Theta_0^C` og :math:`\theta^{''} \in \Theta`.

.. admonition:: Reikniæfing 22
   :class: ath

   Gerum núna ráð fyrir að við séum með normaldreift slembiúrtak af stærð :math:`n=30` með :math:`\sigma=1` og við viljum framkvæma tilgátupróf með villulíkurnar :math:`\alpha=0.05` til að prófa núlltilgátuna :math:`H_0: \mu=0`.

   1) Skilgreinið próf A sem hafnar núlltilgátunni ef :math:`|\bar x| ≥ c_A` með :math:`c_A` valið þannig að stærð tilgátuprófsins sé :math:`\alpha`.
   2) Skilgreinið próf B sem hafnar ef :math:`|M| ≥ c_B` þar sem :math:`M` er miðgildi úrtaksins og veljið :math:`c_B` með hermun undir :math:`H_0` þannig að stærð tilgátuprófsins verði :math:`\alpha`.
   3) Berið afl A og B saman sem fall af :math:`\mu`.

Aflmestu prófin
~~~~~~~~~~~~~~~

.. admonition:: Víðfeðmt aflmesta prófið
   :class: skilgr

   Látum C vera safn tilgátuprófa sem prófa :math:`H_{0}: \theta \in \Theta_{0}` á móti :math:`H_{1}: \theta \in \Theta_{1}`. Tilgátupróf í safni :math:`\mathcal C`, með afl :math:`\beta(\theta)`, er *víðfeðmt aflmestal* tilgátuprófið í safni :math:`\mathcal C` ef :math:`\beta(\theta) \ge \beta'(\theta)` fyrir sérhverja :math:`\theta \in \Theta_{1}` og sérhvert :math:`\beta'(\theta)` sem er afl tilgátuprófs í safninu :math:`\mathcal C`.

.. admonition:: Neyman-Pearson (8.3.12)
   :class: theorem

   Gerum ráð fyrir að við séum að prófa :math:`H_{0}:\ \theta=\theta_{0}` á móti :math:`H_{1}:\ \theta=\theta_{1}`, þar sem þéttifallið/massafallið sem svarar til :math:`\theta_i` er :math:`f(x\mid\theta_i)` fyrir :math:`i=0,1`.

   Ef við notum tilgátupróf með höfnunarsvæði :math:`R` sem uppfyllir:

   .. math::

      x\in R \ \text{ef}\ f(x\mid\theta_{1})>k\,f(x\mid\theta_{0})
      \quad\text{og}\quad
      x\in R^{c} \ \text{ef}\ f(x\mid\theta_{1})<k\,f(x\mid\theta_{0}),

   fyrir eitthvað :math:`k\ge 0` og

   .. math::

      \alpha=P_{\theta_{0}}(X\in R).

   Þá

   -  **Nauðsyn** Sérhvert tilgátupróf sem uppfyllir bæði skilyrðin er víðfeðmt aflmesta tilgátuprófið af stigi :math:`\alpha`.
   -  **Nægjanleiki** Ef til er tilgátupróf sem uppfyllir bæði skilyrðin með :math:`k>0`, þá er sérhvert víðfeðma aflmesta tilgátuprófið af stigi :math:`\alpha` einnig af stærð :math:`\alpha`. Jafnframt gildir að sérhvert víðfeðma aflmesta tilgátuprófið af stigi :math:`\alpha` uppfyllir fyrra skilyrðið, nema e.t.v. á mengi :math:`A` sem er þannig að :math:`P_{\theta_0}(\mathbf X\in A) = P_{\theta_1}(\mathbf X\in A) = 0`.

Í framhaldinu fáum við setningu sem nýtir sér það að okkur nægir að skoða nægjanlegar lýsistærðir

.. admonition:: Setning 8.3.13
   :class: theorem

   Gerum ráð fyrir að við séum að prófa :math:`H_{0}:\ \theta=\theta_{0}` á móti :math:`H_{1}:\ \theta=\theta_{1}`, þar sem þéttifallið/massafallið sem svarar til :math:`\theta_i` er :math:`f(x\mid\theta_i)` fyrir :math:`i=0,1`.

   Gerum ráð fyrir að :math:`T(\mathbf X)` sé nægjanleg lýsistærð fyrir :math:`\theta` og :math:`g(t\mid\theta_i)` sé þéttifall/massafall :math:`T` sem svarar til :math:`\theta_i`, :math:`i=0,1`.

   Þá er sérhvert tilgátupróf sem byggir á :math:`T` með höfnunarsvæði :math:`S` víðfeðmt aflmesta tilgátuprófið af stigi :math:`\alpha` ef það uppfyllir að

   .. math::

      t\in S \ \text{ef}\ g(t\mid\theta_{1})>k\,g(t\mid\theta_{0})
      \quad\text{and}\quad
      t\in S^{c} \ \text{ef}\ g(t\mid\theta_{1})<k\,g(t\mid\theta_{0}),

   fyrir eitthvað :math:`k\ge 0`, þar sem

   .. math::

      \alpha=P_{\theta_{0}}\!\big(T\in S\big).

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n \sim \mathcal N(\mu,\sigma^2)` með þekktu :math:`\sigma`. Sýndu að prófið sem hafnar :math:`H_0:\mu=\mu_0` ef

   .. math::

      \bar X>\mu_0+c \quad \text{eða}\quad \bar X<\mu_0-c

   er víðfeðmt aflmesta prófið af stigi :math:`\alpha` og ákvarðaðu :math:`c`.

.. admonition:: Lausn
   :class: solution

   Tökum eftir að :math:`T=\bar X` nægjanleg lýsistærð fyrir :math:`\mu`.

   Þéttifall :math:`T=\bar X` er :math:`\mathcal N(\mu,\sigma^2/n)` og

   .. math::

      \frac{g(t\mid \mu_1)}{g(t\mid \mu_0)}
      =\exp\!\left\{\frac{n}{\sigma^2}(\mu_1-\mu_0)\,t-\frac{n}{2\sigma^2}(\mu_1^2-\mu_0^2)\right\}

   er einhalla í :math:`t`. Með Karlin Rubin fæst að víðfeðmt aflmesta próf af gefnu stigi notar þröskuldareglu á :math:`T` í báðar áttir:

   .. math::

      \text{hafna } H_0 \text{ ef } |\bar X-\mu_0|\ge c.

   Þegar :math:`H_0` er sönn gildir að

   .. math::

      Z=\frac{\bar X-\mu_0}{\sigma/\sqrt n}\sim \mathcal N(0,1).

   Veljum :math:`c` þannig að

   .. math::

      P_{\mu_0}\!\left(|\bar X-\mu_0|\ge c\right)=\alpha
      \quad\Longleftrightarrow\quad
      P\!\left(|Z|\ge \frac{c}{\sigma/\sqrt n}\right)=\alpha.

   Því fæst

   .. math::

      \frac{c}{\sigma/\sqrt n}=z_{1-\alpha/2} 

   sem gefur

   .. math::

      c=\frac{\sigma}{\sqrt n}\,z_{1-\alpha/2}.

   Prófið sem hafnar :math:`H_0` ef :math:`\bar X>\mu_0+c` eða :math:`\bar X<\mu_0-c` er víðfeðmt aflmesta tvíhliða prófið af stigi :math:`\alpha` með

   .. math::

      c=\frac{\sigma}{\sqrt n}\,z_{1-\alpha/2}.

.. admonition:: Einhalla sennileikafall
   :class: skilgr

   Fjölskylda líkindadreifinga hefur *einhalla sennileikafall* ef fyrir sérhvert :math:`\theta_2 > \theta_1` gildir að :math:`\frac{g(t|\theta_2)}{g(t|\theta_1)}` er einhalla fall af :math:`t`.

Þegar líkindahlutfall fjölskyldu er einhalla í :math:`T` fæst sterk niðurstaða: sama þröskuldarregla fyrir :math:`T` er víðfeðmt aflmest fyrir allar :math:`\theta` í gagntilgátunni.

.. admonition:: Setning Karlin-Rubin (8.3.17)
   :class: theorem

   Gerum ráð fyrir að við séum að prófa núlltilgátuna :math:`H_{0}:\ \theta \le \theta_{0}` versus :math:`H_{1}:\ \theta > \theta_{0}`. Ef :math:`T` er nægjanlegur metill á :math:`\theta` og fjölskylda þéttifalla/massafalla :math:`T`, :math:`\{g(t\mid\theta):\ \theta\in\Theta\}`, hefur einhalla sennileikahlutfall. Þá gildir fyrir sérhvert :math:`t_{0}`, að próf sem hafnar :math:`H_{0}` þá og því aðeins að :math:`T>t_{0}` er víðfemt aflmesta :math:`\alpha` prófið, þar sem :math:`\alpha=P_{\theta_{0}}(T>t_{0})`.

Þetta útskýrir hvers vegna svo mörg tilgátupróf byggja á því að prófstærð sé stærri en eitthvað gildi.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n \stackrel{\text{iid}}{\sim}\mathrm{Pois}(\lambda)`. Prófið

   .. math::

      H_0:\ \lambda \le \lambda_0 \qquad \text{á móti} \qquad H_1:\ \lambda > \lambda_0.

   Sýndu að :math:`T=\sum X_i` hefur einhalla sennileikahlutfall og að UMP :math:`\alpha` próf hafnar fyrir stór gildi á :math:`T`.

.. admonition:: Lausn
   :class: solution

   Sennileikahlutfallið

   .. math::

      \frac{g(t\mid \lambda_1)}{g(t\mid \lambda_0)}
      =\Big(\frac{\lambda_1}{\lambda_0}\Big)^t e^{-n(\lambda_1-\lambda_0)}

   er vaxandi í :math:`t` þegar :math:`\lambda_1>\lambda_0`.

   Samkvæmt Karlin Rubin höfnum við þegar :math:`T \ge c_\alpha` með :math:`c_\alpha` valið þannig að :math:`P_{\lambda_0}(T\ge c_\alpha)=\alpha`.

p-gildi
~~~~~~~

.. admonition:: p-gildi
   :class: skilgr

   *p-gildi*, táknað :math:`p(\mathbf X)` er prófstærð sem uppfyllir :math:`0 \le p(x) \le 1` fyrir sérhverja útkomu slembiúrtaks :math:`x`.

   :math:`p`-gildi er *gilt* ef fyrir sérhvert :math:`\theta \in \Theta_{0}` og sérhverja :math:`0 \le \alpha \le 1`, gildir að

   .. math::

      P_{\theta}\big(p(\mathbf X)\le \alpha\big)\le \alpha.

.. admonition:: Setning 8.3.27
   :class: theorem

   Látum :math:`W(\mathbf X)` vera prófstærð sem er þannig að há gildi á :math:`W` benda til þess að :math:`H_{1}` sé sönn.

   .. math::

      p(x)=\sup_{\theta\in\Theta_{0}} P_{\theta}\big(W(\mathbf X)\ge W(x)\big).

   Þá er :math:`p(\mathbf X)` gilt :math:`p`-gildi

.. admonition:: Dæmi: Nákvæmt Fisher próf (8.3.30)
   :class: example

   Látum :math:`S_1` og :math:`S_2` vera óháð slembiúrtök með

   .. math::

      S_1 \sim \mathrm{Binomial}(n_1,p_1), \qquad
      S_2 \sim \mathrm{Binomial}(n_2,p_2).

   og prófum tilgáturnar

   .. math::

      H_0:\ p_1=p_2 \quad \text{vs} \quad H_1:\ p_1>p_2.

.. admonition:: Lausn
   :class: solution

   Gerum ráð fyrir að :math:`H_0` sé sönn og látum :math:`p` tákna sameiginlega gildið :math:`p_1=p_2`. Þá er samþéttifall :math:`(S_1,S_2)`

   .. math::

      \begin{aligned}
      f(s_1,s_2\mid p)
      &= \binom{n_1}{s_1} p^{s_1}(1-p)^{n_1-s_1}
         \binom{n_2}{s_2} p^{s_2}(1-p)^{n_2-s_2} \\
      &= \binom{n_1}{s_1} \binom{n_2}{s_2}
         p^{\,s_1+s_2}(1-p)^{\,n_1+n_2-(s_1+s_2)} .
      \end{aligned}

   Þá er :math:`S=S_1+S_2` nægjanleg lýsistærð. Gefið :math:`S=s`, er rökrétt að nota :math:`S_1` sem prófstærð og hafna :math:`H_0` fyrir stór gildi á :math:`S_1` (þar sem stór :math:`S_1` svar til lítilla :math:`S_2=s-S_1`).

   Skilyrta líkindadreifing :math:`S_1` gefið :math:`S=s` er hýpergeómetríska dreifingin með stikana :math:`(N,K,n)=(n_1+n_2,\,n_1,\,s)`:

   .. math::

      S_1 \mid (S=s) \sim \mathrm{Hypergeometric}(n_1+n_2,\,n_1,\,s),\qquad
      f(j\mid s)=\frac{\binom{n_1}{j}\binom{n_2}{s-j}}{\binom{n_1+n_2}{s}},

   fyrir :math:`j=\max(0,s-n_2),\ldots,\min(n_1,s)`.

   Því fæst fyrir einhliða gagntilgátuna :math:`H_1:\ p_1>p_2` að skilyrta :math:`p`-gildið er

   .. math::

      p(s_1,s_2)
      = \sum_{j=s_1}^{\min(n_1,s)} f(j\mid s)
      = \sum_{j=s_1}^{\min(n_1,s)}
        \frac{\binom{n_1}{j}\binom{n_2}{s-j}}{\binom{n_1+n_2}{s}},
      \qquad s=s_1+s_2.

   Prófið sem hafnar :math:`H_0` fyrir lítil :math:`p`-gildi er kallað nákvæmt Fisher próf

.. admonition:: Reikniæfing 23
   :class: ath

   Látum :math:`S_1\sim\mathrm{Bin}(n_1,p_1)` og :math:`S_2\sim\mathrm{Bin}(n_2,p_2)` vera óháð slembiúrtök með :math:`n_1=12,\ n_2=10`. Gerum ráð fyrir að við séum að prófa tilgáturnar :math:`H_0:\ p_1=p_2` á móti :math:`H_1:\ p_1>p_2`.

   Fyrir tiltekið par :math:`(s_1,s_2)` skilgreinið :math:`s=s_1+s_2` og notið skilyrta dreifingu

   .. math::

      S_1\mid(S=s)\sim \mathrm{Hypergeometric}(n_1+n_2,\ n_1,\ s),

   til að reikna **einhliða** skilyrt p-gildi

   .. math::

      p(s_1,s_2)=\sum_{j=s_1}^{\min(n_1,s)} \frac{\binom{n_1}{j}\binom{n_2}{s-j}}{\binom{n_1+n_2}{s}}.

   Reiknið :math:`p`-gildi fyrir öll tilvik :math:`s_1, s_2` sem eru þannig að :math:`s=s_1+s_2=10` og berið saman niðurstöðurnar.

Kafli 8.3.5 fjallar svo um lágmörkun kostnaðarfalla. Við sleppum þeim í þessu námskeiði en það er farið vel í þau í öðrum námskeiðum.
