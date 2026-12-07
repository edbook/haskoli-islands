.. _c.adfellumot:

Aðfellumöt
==========

Hingað til höfum við eingöngu skoðað endanlega stór slembiúrtök. Í þessum kafla ætlum við að skoða ýmsa hegðun þegar úrtaksstærðin stefnir á að verða óendanlega stór. Við munum leggja sérstaklega áherslu á hegðun sennileikametla.

Metlar
------

Samkvæmni
~~~~~~~~~

Við byrjum á því að skoða metla. Til að sjá hvernig þeir haga sér þegar úrtakstærðin stefnir á að vera óendanlega stór lítum við svo á að við séum með runu af metlum, :math:`W_n= W_n(X_1, \ldots, X_n)`, sem eru sama formúlan, beitt á sístækkandi úrtak.

Fyrsta hugtakið sem lýsir metlum sem við ætlum að skoða fyrir sístækkandi úrtök er *samkvæmni*.

.. admonition:: Samkvæmni (10.1.1)
   :class: skilgr

   Runa af metlum :math:`W_n= W_n(X_1, \ldots, X_n)` er *samkvæm runa af metlum* stikans :math:`\theta`, ef fyrir sérhvert :math:`\varepsilon>0` og :math:`\theta \in \Theta` gildir að

   .. math::  \lim_{n\to \infty} P_\theta \left(|W_n - \theta |< \varepsilon \right)= 1

Með öðrum orðum segjum við að runa af metlum sé samkvæm ef að hún stefnir í líkum á stikann sem þau meta (sjá skilgreiningu 5.5.1 í kafla 5). Þannig getum við litið á samkvæmni sem veik skilyrði fyrir væntigildi metils.

.. admonition:: Dæmi
   :class: example

   Gerum ráð fyrir að :math:`X_1, X_2, \ldots` sé óendanlega stórt slembiúrtak úr :math:`N(\mu, 1)`. Sýnið að runan

   .. math::

      \bar X_n \;=\; \frac{1}{n}\sum_{i=1}^{n} X_i .

   sé samkvæmur metill á :math:`\mu`.

.. admonition:: Lausn
   :class: solution

   Munum að :math:`\bar X_n \sim N(\mu, 1/n)`. Því fæst

   .. math::

      \begin{aligned}
      P_{\mu}\!\left(\left|\bar X_n - \mu\right| < \varepsilon\right)
      &= \int_{\mu-\varepsilon}^{\mu+\varepsilon}
      \left(\frac{n}{2\pi}\right)^{1/2}
      \exp\!\left\{-\frac{n}{2}(\bar x_n-\mu)^2\right\}\, d\bar x_n
      && \text{(skv. skilgreiningu)}\\
      &= \int_{-\varepsilon}^{\varepsilon}
      \left(\frac{n}{2\pi}\right)^{1/2}
      \exp\!\left\{-\frac{n}{2}y^{2}\right\}\, dy
      && \text{(innsetning \(y=\bar x_n-\mu\))}\\
      &= \int_{-\varepsilon\sqrt n}^{\varepsilon\sqrt n}
      \left(\frac{1}{2\pi}\right)^{1/2}
      \exp\!\left\{-\frac{1}{2}t^{2}\right\}\, dt
      && \text{(innsetning \(t=y\sqrt n\))}\\
      &= P\!\left(-\varepsilon\sqrt n < Z < \varepsilon\sqrt n\right),
      \qquad Z\sim  N(0,1)\\
      &\longrightarrow 1 \quad \text{þegar } n\to\infty .
      \end{aligned}

   Þar af leiðandi er :math:`\bar X_n` samkvæmur metill á :math:`\mu`.

Við höfum áður séð að metlar geta verið bjagaðir. En á meðan þeir eru samkvæmir er bjaginn ekki mikið vandamál, svo framanlega sem við erum með nægjanlega stórt slembiúrtak.

.. admonition:: Setning 10.1.3
   :class: theorem

   Ef :math:`W_n` er runa af metlum á :math:`\theta` sem uppfyllir

   1. :math:`\lim_{n \to \infty} \text{Var}_\theta W_n = 0` og
   2. :math:`\lim_{n \to \infty} \text{Bias}_\theta W_n = 0`

   fyrir sérhverja :math:`\theta \in \Theta`, þá er :math:`W_n` samkvæmur metill á :math:`\theta`.

.. admonition:: Sönnun
   :class: proof

   Meðalferskekkja metilsins sundurliðast í

   .. math::  \mathrm{MSE}_\theta(W_n) = E_\theta\!\left[(W_n - \theta)^2\right] = \operatorname{Var}_\theta(W_n) + \left(\mathrm{Bias}_\theta\, W_n\right)^2 

   (sjá kafla 7). Báðir liðirnir stefna á núll samkvæmt forsendu, svo :math:`\mathrm{MSE}_\theta(W_n) \to 0` fyrir sérhvert :math:`\theta`. Fyrir sérhvert :math:`\varepsilon > 0` gefur ójafna Chebyshev, beitt á :math:`(W_n - \theta)^2`, þá

   .. math::  P_\theta\!\left(|W_n - \theta| \ge \varepsilon\right) = P_\theta\!\left((W_n - \theta)^2 \ge \varepsilon^2\right) \le \frac{E_\theta\!\left[(W_n - \theta)^2\right]}{\varepsilon^2} = \frac{\mathrm{MSE}_\theta(W_n)}{\varepsilon^2} \longrightarrow 0. 

   Þar með stefnir :math:`W_n` í líkum á :math:`\theta`, þ.e. runan er samkvæm.

Hugleiðið svo hvað gerist þegar bjaginn okkar er úrtaksbjagi. Getum við þá verið með samkvæma metla?

Það að metill sé samkvæmur er í raun svo veikt skilyrði að það er óeðlilegt að skoða annað en metla sem eru samkvæmir. Það endurspeglast t.d. í næstu setningu:

.. admonition:: Setning 10.1.5
   :class: theorem

   Látum :math:`W_n` vera samkvæman metil á stikanum :math:`\theta`. Látum :math:`a_1, a_2, \ldots` og :math:`b_1, b_2, \ldots` vera runur sem uppfylla að

   1. :math:`\lim_{n \to \infty} a_n=1` og
   2. :math:`\lim_{n \to \infty} b_n = 0`.

   Þá er :math:`U_n = a_n W_n + b_n` samkvæmur metill á :math:`\theta`.

Að lokum fáum við þessa fínu setningu sem segir okkur að sennileikametlar eru samkvæmir svo framanlega sem líkindadreifingar slembistærðanna eru sæmilega þægilegar.

.. admonition:: Samkvæmni sennileikametla (10.1.6)
   :class: theorem

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak með *þægilegt* þéttifall :math:`f(x|\theta)` og :math:`\hat \theta` vera sennileikamatið á :math:`\theta`. Þá gildir fyrir sérhvert samfellt fall :math:`\tau` að :math:`\tau(\hat \theta)` er samkvæmur metill á :math:`\tau(\theta)`

   Þetta gildir s.s. um þéttiföll sem eru eintæk, með þjappaða stoð, diffranleg í :math:`\theta` og skilgreind á opnu mengi sem inniheldur :math:`\theta`.

Takið eftir því að þetta gerir það kleift að bjagaður sennileikametill verði samkvæmur. Skoðum dæmi.

.. admonition:: Reikniæfing 29
   :class: ath

   Gerum ráð fyrir að við séum með normaldreift slembiúrtak Þá er sennileikamatillinn fyrir :math:`\sigma^2`

   .. math::

      \hat{\sigma}^2
      = \frac{1}{n}\sum_{i=1}^n (X_i-\bar X)^2
      = \frac{n-1}{n}\,S^2.

   Sýnið hermunum að metilinn er bjagaður en samt sem áður samkvæmur.

Skilvirkni
~~~~~~~~~~

Við höfum núna séð hvernig líta má á samkvæmni sem veik skilyrði fyrir væntigildi metils. Þá er eðlilegt að skoða næst hvort við getum á sama hátt verið með veik skilyrði fyrir dreifni hans. Þar kemur til sögunnar hugtakið *skilvirkni*. En áður en við skoðum það þurfum við tvær skilgreiningar til.

.. admonition:: Markdreifni (10.1.7)
   :class: skilgr

   Gerum ráð fyrir að við séum með runu af metlum :math:`T_n`. Ef til er runa :math:`\{ k_n \}` þannig að

   .. math::  \tau := \lim_{n\to\infty} \, k_n\text{Var}T_n < \infty 

   þá kallast :math:`\tau` *markdreifni* metilsins.

.. admonition:: Aðfelludreifni (10.1.9)
   :class: skilgr

   Gerum ráð fyrir að við séum með metil :math:`T_n` og runu :math:`\{k_n\}` þ.a.

   .. math::   k_n(T_n - \mu) \xrightarrow{d}n(0, \sigma^2) 

   Þá kallast stikinn :math:`\sigma^2` *aðfelludreifni* metilsins.

Þegar við erum að skoða þægilega metla eins og meðaltöl verða markdreifni og aðfelludreifni eins en það getur breyst þegar við erum með flóknari metla.

Við notum svo aðfelludreifni til að skilgreina *skilvirka* metla en það eru metlar þar sem aðfelludreifni þeirra nær Cramér-Rao neðri mörkunum.

.. admonition:: Aðfelluskilvirkni (10.1.11)
   :class: theorem

   Runa metla :math:`W_n` er *aðfelluskilvirk* fyrir stika :math:`\tau (\theta)` ef

   .. math::  \sqrt n \left( W_n - \tau(\theta)\right) \xrightarrow{d} n(0, \nu (\theta)) 

   þar sem :math:`\nu (\theta)` nær neðri mörkum Cramér-Rao (sjá setningu 7.3.10 í Metlum).

Í kjölfarið fáum við svo setningu sem útskýrir að hluta vinsældir sennileikametla. Því raunin er sú að sérhvert samfellt fall af sennileikametli er samkvæmur og aðfelluskilvirkur metill svo framanlega sem líkindadreifing slembiúrtaksins er *þægileg*.

.. admonition:: Aðfelluskilvirkni sennileikametla (10.1.12)
   :class: theorem

   Gerum ráð fyrir að við séum með óendanlegt slembiúrtak :math:`X_1, \ldots, X_n` sem hefur þéttifall :math:`f(x|\theta)`. Látum :math:`\hat \theta` vera sennileikametilinn fyrir :math:`\theta` og :math:`\tau (\theta)` vera samfellt fall. Ef :math:`f(x|\theta)` er *þægileg* líkindadreifing (sbr 10.1.6) þá gildir að

   .. math::  \sqrt n (\tau(\hat \theta) - \tau (\theta) ) \xrightarrow{d} n(0, \nu (\theta)) 

   þar sem :math:`\nu (\theta)` eru Cramér-Rao neðri mörkin.

Við sleppum svo kafla 10.1.3

Sjálftaka (e. bootstrap)
~~~~~~~~~~~~~~~~~~~~~~~~

Sjálftaka (e. bootstrap) er gífurlega mikið notuð í allri hagnýttri tölfræði. Hugmyndafræðin að baki henni er að búa til ótalmörg gerviúrtök með því að velja af handahófi útkomur úr úrtakinu sem við höfum í höndunum. Það þarf að gæta þess að velja útkomurnar með ísetningu, þ.e. að það sé hægt að velja sömu útkomuna aftur í sama gerviúrtak. Við notum svo gerviúrtökin til að meta dreifni metlanna sem við erum að smíða.

.. admonition:: Reikniæfing 30
   :class: ath

   Gerið ráð fyrir að þið séuð með slembiúrtakið :math:`(4, 7, 4, 0, 3, 4, 3, 2, 3, 5)` sem þið teljið að fylgi Poisson dreifingu. Notið sjálftöku til að meta dreifni meðaltals slembistærðarinnar sem slembiúrtakið kemur úr.

Við sleppum svo kafla 10.2

Tilgátupróf
-----------

Aðfelludreifing sennileikaprófa
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Aðfelluskilvirkni sennileikametla leiðir af sér að sennileikapróf stefna í dreifingu á kí-kvaðratpróf, svo framanlega sem líkindadreifing slembiúrtaksins sé *þægileg*. Við erum þannig komin með einfalda leið til að framkvæma fjöldann allan af ólíkum tilgátuprófum.

.. admonition:: Aðfelludreifing sennileikaprófa (10.3.1)
   :class: theorem

   Gerum ráð fyrir að við séum með slembiúrtak :math:`X_1, \ldots, X_n` sem fylgir *þægilegri* líkindadreifingu :math:`f(x|\theta)` og hefðbundna sennileikahlutfallsprófið :math:`\lambda (X)`. Þá gildir að

   .. math::  -2 \log \lambda (X) \xrightarrow{d} \chi ^2_1

.. admonition:: Reikniæfing 31
   :class: ath

   Endurtakið hermunina í sýnidæmi 10.3.2 í kennslubók

Við getum einnig notað aðfelludreifingu sennileikametla til að smíða aðra gerð af prófum, þ.e. Wald-próf. Þau leiða beint af höfuðsetningu tölfræðinnar.

.. admonition:: Wald próf
   :class: skilgr

   Wald próf er tilgátupróf sem byggir á prófstærðinni

   .. math::  Z_n = \frac{W_n - \theta_0}{S_n} 

   þar sem :math:`W_n` er metill á :math:`\theta`, :math:`\theta_0` er gildið sem prófað er í núlltilgátunni og :math:`S_n` er staðalskekkja metilsins. :math:`Z_n` fylgir stöðluðu normaldreifingunni.

Hallapróf
~~~~~~~~~

Ein útgáfa af Wald-prófum er það mikið notuð að hún hefur sitt eigið nafn: *hallapróf* (e. score test). Hallapróf bygga á nota *hallastærð* sem prófstærð en þið sáuð hana áður í sönnuninni á Cramér-Rao ójöfnunni.

.. admonition:: Hallastærð (score statistic) er lýsistærðin
   :class: skilgr

   .. math::

      S(\theta)=\frac{\partial}{\partial\theta}\log f(\mathbf{X}\mid\theta)
      =\frac{\partial}{\partial\theta}\log L(\theta\mid\mathbf{X}).

Í sönnuninni á Cramér-Rao ójöfnunni (setning 7.3.10 í Metlum) sáum við að

.. math:: E_\theta S(\theta) = 0

\ og

.. math::

    
   \mathrm{Var}_{\theta}\, S(\theta)
   = \mathrm{E}_{\theta}\!\left(\!\left(\frac{\partial}{\partial\theta}\log L(\theta\mid\mathbf{X})\right)^{2}\!\right)
   = -\,\mathrm{E}_{\theta}\!\left(\frac{\partial^{2}}{\partial\theta^{2}}\log L(\theta\mid\mathbf{X})\right)
   = I_{n}(\theta)

Því fáum við að þegar núlltilgátan :math:`H_0: \theta = \theta_0` er fylgir prófstærðin

.. math::  \frac{S(\theta_0)}{\sqrt{I_n(\theta_0)}}   

stöðluðu normaldreifingunni. Þetta próf ber heitið *hallapróf* (e. score test)

.. admonition:: Hallapróf (score test)
   :class: skilgr

   Látum :math:`S(\theta)=\frac{\partial}{\partial\theta}\log L(\theta\mid\mathbf{X})` og :math:`I_n` vera Fisher-upplýsingar :math:`S(\theta)`. *Hallapróf* prófar núlltilgátuna :math:`H_0: \theta=\theta_0` með prófstærðinni

   .. math::  Z= \frac{S(\theta_0)}{\sqrt{I_n(\theta_0)}}   

   Hún fylgir stöðluðu normaldreifingunni þegar núlltilgátan er sönn.

Við sleppum svo kafla 10.4
