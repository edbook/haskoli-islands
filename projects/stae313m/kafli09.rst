.. _c.bilmot:

Bilmöt
======

Í sjöunda kafla lærðu þið um metla til að meta stika dreifinga og ýmsa mögulega eiginleika þeirra. Í áttunda kafla notuðu þið þá til að framkvæma tilgátupróf. Í þessum kafla notum við þá til að reikna bilmöt. Þessum kafla er skipt í tvennt eins og hinum tveimur köflunum. Fyrst er fjallað um leiðir til að búa til bilmöt. Síðan er fjallað um leiðir tilað meta þau.

Við byrjum fyrst á því að skilgreina hvað *bilmat* er.

.. admonition:: Bilmat (9.1.1)
   :class: skilgr

   *Bilmat* á stika :math:`\theta` er sérhver tvennd af föllum, :math:`L(x_1, \ldots, x_n)` og :math:`U(x_1, \ldots, x_n)` sem uppfyllir að :math:`L(x_1, \ldots, x_n) \leq U(x_1, \ldots, x_n)` fyrir öll :math:`\mathbf x` í útkomurúmi slembiúrtaksins.

   Slembibilið :math:`[ L(\mathbf X), U(\mathbf X) ]` kallast *bilmetill* stikans.

Athugið að hér eru engar líkur komnar í spilið, eina krafan er að við séum með tvö föll af slembistærðum sem búa alltaf til neðri og eftir mörk talnabils (í sömu röð).

Takið eftir því að alveg eins og við gerum greinarmun á *metli*, fallinu til að reikna gildi stika og *mati*, útkomu fallsins fyrir tiltekið slembiúrtak, þá gerum við sama greinarmun á *bilmati* og *bilmetli*. Bilmetill er föllin tvö sem við notum til að reikna endapunkta bilsins, bilmatið eru gildi endapunktanna fyrir tiltekið slembiúrtak.

.. admonition:: Þakningarlíkur (9.1.4)
   :class: skilgr

   *Þakningarlíkur* bilmetils :math:`[L(\mathbf X), U(\mathbf X)]` eru líkurnar á að öryggisbil innihaldi sanna gildi stikans, þ.e.

   .. math::  P_\theta\!\left(\theta \in [L(\mathbf X), U(\mathbf X)]\right)

Gætið ykkar á því að þó að við tölum oft um líkurnar á því að stiki sé innan bilmats, þá lítum við ekki svo á að það sé eitthvað slembið við stikann, hann tekur eitthvað tiltekið fast gildi. Það er hins vegar bilið sem er slembið og það er tilviljun sem ræður því hvort það innihaldi stikann eða ekki.

.. admonition:: Öryggi (9.1.5)
   :class: skilgr

   Öryggi bilmetils :math:`[L(\mathbf X), U(\mathbf X)]` eru neðri mörk þakningarlíkanna, þ.e.

   .. math::  \inf_\theta P_\theta\!\left(\theta \in [L(\mathbf X), U(\mathbf X)]\right)

Öryggi eru því minnstu mögulegu líkur á því að öryggisbilið sem við reiknum út frá einhverju slembiúrtaki innihaldi sanna gildið á stikanum.

.. admonition:: :math:`1-\alpha` öryggisbil
   :class: skilgr

   Bilmetill :math:`[L(\mathbf X), U(\mathbf X)]` með öryggi :math:`1-\alpha = \inf_\theta P_\theta\!\left(\theta \in [L(\mathbf X), U(\mathbf X)]\right)` kallast :math:`1-\alpha` öryggisbil fyrir stikann.

.. admonition:: Reikniæfing 24
   :class: ath

   Látum :math:`X \sim U[\theta,\theta + 1]` og reiknum öryggisbil með metlunum :math:`L(\mathbf X) = \bar X - S` og :math:`U(\mathbf X) = \bar X + S`. Notið hermanir til að áætla öryggi bilmetilsins fyrir :math:`n=5`, :math:`n=10` og :math:`n=30`.

Aðferðir við að búa til bilmöt
------------------------------

Umhverfing samþykktarsvæða
~~~~~~~~~~~~~~~~~~~~~~~~~~

Tilgátupróf leiða af sér aðferð til að búa til öryggisbil á mjög eðlilegan hátt. Skoðum dæmi.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n` vera slembiúrtak úr  :math:`N(\mu,\sigma^2)` og framkvæmum tilgátuprófið

   .. math::

      H_0:\ \mu=\mu_0
      \qquad\text{á móti}\qquad
      H_1:\ \mu\neq \mu_0 .

   Leiðið út :math:`(1-\alpha)` öryggisbil fyrir :math:`\mu` með því að umhverfa samþykktarsvæði tilgátuprófsins af stigi :math:`\alpha`.

.. admonition:: Lausn
   :class: solution

   Fyrir gefið :math:`\alpha` er aflmesta óbjagaða prófið það próf sem hafnar núlltilgátunni þegar

   .. math::

      \bigl\{\mathbf x:\ |\bar X-\mu_0|> z_{\alpha/2}\,\sigma/\sqrt{n}\bigr\}.

   Þar af leiðandi höfnum við :math:`H_0` ekki þegar :math:`\;|\bar X-\mu_0|\le z_{\alpha/2}\,\sigma/\sqrt{n}` sem má umrita sem

   .. math::

      \bar X - z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \;\le\;
      \mu_0
      \;\le\;
      \bar X + z_{\alpha/2}\frac{\sigma}{\sqrt n}.

   Síðan prófið er af stærð :math:`\alpha` höfum við að

   .. math::

      P(H_0 \text{ er hafnað}\mid \mu=\mu_0)=\alpha

   svo

   .. math::

      P(H_0 \text{ er samþykkt}\mid \mu=\mu_0)=1-\alpha .

   Það gefur

   .. math::

      P\!\left(
      \bar X - z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \le \mu_0 \le
      \bar X + z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \;\middle|\; \mu=\mu_0
      \right)=1-\alpha .

   Þessi fullyrðing er sönn fyrir öll :math:`\mu_0`, sér í lagi :math:`\mu_0 = \mu`. Því fæst

   .. math::

      P_{\mu}\!\left(
      \bar X - z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \le \mu \le
      \bar X + z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \right)=1-\alpha .

   Þar af leiðandi er bilmetillin

   .. math::

      \left[
      \bar X - z_{\alpha/2}\frac{\sigma}{\sqrt n},
      \;
      \bar X + z_{\alpha/2}\frac{\sigma}{\sqrt n}
      \right],

   sem er fengið með því að umhverfa samþykktarsvæði tilgátuprófs af stigi :math:`\alpha`, :math:`(1-\alpha)` öryggisbil fyrir :math:`\mu`.

.. admonition:: Reikniæfing 25
   :class: ath

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr :math:`N(\mu, \sigma^2)` með þekkt :math:`\sigma^2`. Umhverfið einhliða prófið :math:`H_0: \mu = \mu_0` á móti :math:`H_1: \mu > \mu_0` af stigi :math:`\alpha` og sýnið að það gefur einhliða neðra öryggismark á :math:`\mu`. Hvernig lítur bilið út og hvernig ber það saman við tvíhliða bilið hér að ofan?

Við getum alhæft þessa aðferð í eftirfarandi setningu.

.. admonition:: Setning 9.2.2
   :class: theorem

   Gefið :math:`\theta_0 \in \Theta`, látum :math:`A(\theta_0)` vera samþykktarpróf tilgátuprófs af stigi :math:`\alpha` sem prófar :math:`H_0:\ \theta=\theta_0`. Fyrir sérhvert :math:`\mathbf{x}\in\mathcal{X}`, skilgreinum mengi :math:`C(\mathbf{x})` með

   .. math::

      C(\mathbf{x})=\{\theta_0:\ \mathbf{x}\in A(\theta_0)\}.

   Þá er slembibilið :math:`C(\mathbf{X})`, :math:`1-\alpha` öryggisbil.

   Á gagnstæða vegu, látum :math:`C(\mathbf{X})` vera :math:`1-\alpha` öryggisbil. Skilgreinum

   .. math::

      A(\theta_0)=\{\mathbf{x}:\ \theta_0\in C(\mathbf{x})\}.

   fyrir sérhverja :math:`\theta_0\in\Theta`. Þá er :math:`A(\theta_0)` samþykttarsvæði tilgátuprófs af stigi :math:`\alpha` sem prófar núlltilgátuna :math:`H_0:\ \theta=\theta_0`.

.. admonition:: Sönnun
   :class: proof

   Sönnum fyrst fyrri hlutann. Þar sem :math:`A(\theta_0)` er samþykktarsvæði tilgátuprófs af stigi :math:`\alpha`, gildir að

   .. math::

      P_{\theta_0}\!\big(X \notin A(\theta_0)\big)\le \alpha 

   og þar af leiðandi er

   .. math::

      P_{\theta_0}\!\big(X \in A(\theta_0)\big)\ge 1-\alpha .

   Þar sem :math:`\theta_0` getur tekið hvaða gildi í stikarúminu sem er, skrifum þá :math:`\theta` í stað :math:`\theta_0`. Þá fáum við að

   .. math::

      P_{\theta}\!\big(\theta \in C(\mathbf{X})\big)
      = P_{\theta}\!\big(\mathbf{X} \in A(\theta)\big)
      \ge 1-\alpha ,

   sem sýnir að :math:`C(\mathbf{X})` er :math:`1-\alpha` öryggisbil.

   Sönnum nú seinni hlutann. Villulíkur tilgátuprófsins :math:`H_0:\ \theta=\theta_0` með samþykktarsvæði :math:`A(\theta_0)` eru

   .. math::

      P_{\theta_0}\!\big(\mathbf{X} \notin A(\theta_0)\big)
      = P_{\theta_0}\!\big(\theta_0 \notin C(\mathbf{X})\big)
      \le \alpha .

   svo tilgátuprófið er af stigi :math:`\alpha`.

Skoðum fleiri dæmi

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n \stackrel{\text{iid}}{\sim} N(\mu,\sigma^2)` með óþekktri :math:`\sigma`. Leiddu út :math:`(1-\alpha)` öryggisbil fyrir :math:`\mu` með því að nota prófstærðina

   .. math::

      T=\frac{\bar X-\mu}{S/\sqrt n},

   þar sem :math:`S^2=\frac{1}{n-1}\sum_{i=1}^n (X_i-\bar X)^2`.

.. admonition:: Lausn
   :class: solution

   Há gildi :math:`|T|` styðja frávik frá :math:`\mu`. Samþykktarsvæði tvíhliða prófs af stigi :math:`\alpha` er

   .. math::

      |T|\le t_{n-1,\,1-\alpha/2}.

   Umhverfum ójöfnunni:

   .. math::

      -\,t_{n-1,\,1-\alpha/2}\le \frac{\bar X-\mu}{S/\sqrt n}\le t_{n-1,\,1-\alpha/2}
      \ \Longleftrightarrow\
      \bar X - t_{n-1,\,1-\alpha/2}\frac{S}{\sqrt n} \le \mu \le
      \bar X + t_{n-1,\,1-\alpha/2}\frac{S}{\sqrt n}.

   Þetta er :math:`(1-\alpha)` öryggisbil fyrir :math:`\mu`.

.. admonition:: Dæmi: Öryggisbil fyrir hlutfall :math:`p` í tvíkostadreifingu
   :class: example

   Látum :math:`X\sim \mathrm{Bin}(n,p)` og :math:`\hat p = X/n`. Notaðu nálgunina

   .. math::

      \frac{\hat p - p}{\sqrt{\hat p(1-\hat p)/n}}\approx N(0,1)

   til að leiða út um það bil :math:`(1-\alpha)` öryggisbil fyrir :math:`p`.

.. admonition:: Lausn
   :class: solution

   Samþykktarsvæði z-prófs er

   .. math::

      \left| \frac{\hat p - p}{\sqrt{\hat p(1-\hat p)/n}}\right|\le z_{1-\alpha/2}.

   Umhverfum:

   .. math::

      - z_{1-\alpha/2}\le \frac{\hat p - p}{\sqrt{\hat p(1-\hat p)/n}}\le z_{1-\alpha/2}
      \ \Longleftrightarrow\
      \hat p - z_{1-\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}
      \le p \le
      \hat p + z_{1-\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}.

   Þetta gefur öryggisbil fyrir :math:`p`.

.. admonition:: Reikniæfing 26
   :class: ath

   Látum :math:`X_1,\ldots,X_n \stackrel{\text{iid}}{\sim}\mathrm{Pois}(\lambda)` og :math:`T=\sum_{i=1}^n X_i`. Leiddu út :math:`(1-\alpha)` öryggisbil fyrir :math:`\lambda` með því að umhverfa samþykktarsvæði prófsins sem byggir á :math:`T`. Sannreyndu niðurstöðuna með hermun.

Vendistærðir
~~~~~~~~~~~~

Takið eftir því að öryggisbil er slembibil sem inniheldur rétta gildið á stikanum :math:`\theta` með einhverjum lágmarkslíkum eftir því hvert gildið á stikanum er. Það væri ákjósanlegt að geta reiknað öryggisbil þar sem líkurnar á því að bilið innihaldi gildið á stikanum :math:`\theta` eru ekki háðar því hvert gildið á :math:`\theta` er. (Hugleiðið hvers vegna það er ákjósanlegt).

Með það að markmiði er gagnlegt að skilgreina hugtakið *vendistærð*.

.. admonition:: Vendistærð (9.2.6)
   :class: skilgr

   Slembistærð :math:`Q(\mathbf{X},\theta)=Q(X_{1},\ldots,X_{n},\theta)` er *vendistærð* ef líkindadreifing :math:`Q(\mathbf{X},\theta)` er óháð :math:`\theta`.Það er, ef :math:`\mathbf{X}\sim F(\mathbf{x}\mid\theta)`, þá hefur :math:`Q(\mathbf{X},\theta)` sömu líkindadreifinguna fyrir öll gildi á :math:`\theta`.

Passið ykkur á að rugla ekki saman vendistærðum og hjálparlýsistærðum (6.2.16). Þó svo að báðar stærðirnar séu óháðar :math:`\theta`, þá eru vendistærðir eru föll af bæði gögnunum og stikanum :math:`\theta` á meðan hjálparlýsistærðir eru eingöngu fall af gögnunum.

Þið hafið nú séð hvað það er gífurlega algengt að við séum að vinna með slembiúrtök sem fylgja hliðrunar- og eða skölunardreifingum. Fyrir þær líkindadreifingar eru til þekktar vendistærðir sem má sjá í eftirfarandi töflu.

.. table:: Vendistærðir fyrir hliðrun og skölun

   +-------------------------------------------------------------+------------------------+--------------------------------+
   | Form falls                                                  | Gerð líkindadreifingar | Vendistærð                     |
   +=============================================================+========================+================================+
   | :math:`f(x-\mu)`                                            | hliðrun                | :math:`\bar X - \mu`           |
   +-------------------------------------------------------------+------------------------+--------------------------------+
   | :math:`\frac{1}{\sigma}f\left( \frac{x}{\sigma}\right)`     | skölun                 | :math:`\frac{\bar X}{\sigma}`  |
   +-------------------------------------------------------------+------------------------+--------------------------------+
   | :math:`\frac{1}{\sigma}f\left( \frac{x-\mu}{\sigma}\right)` | hliðrun og skölun      | :math:`\frac{\bar X - \mu}{S}` |
   +-------------------------------------------------------------+------------------------+--------------------------------+

.. admonition:: Dæmi
   :class: example

   Sýndu að :math:`Z=\dfrac{\bar X-\mu}{\sigma/\sqrt n}` er vendistærð og notaðu það til að leiða út :math:`(1-\alpha)` öryggisbil fyrir :math:`\mu`.

.. admonition:: Lausn
   :class: solution

   Fyrir :math:`X_i\sim N(\mu,\sigma^2)` er :math:`Z\sim N(0,1)` sem er óháð :math:`\mu`, svo :math:`Z` er vendistærð. Með

   .. math::

      P\!\left(-z_{1-\alpha/2}\le Z\le z_{1-\alpha/2}\right)=1-\alpha

   fæst

   .. math::

      \bar X - z_{1-\alpha/2}\frac{\sigma}{\sqrt n}\le \mu \le
      \bar X + z_{1-\alpha/2}\frac{\sigma}{\sqrt n}.

Þið hafið núna séð hvernig við getum vent þéttiföllum til að finna formúlur fyrir öryggisbil. Það má einnig beita þeirri aðferð á dreififöll líkindadreifinganna.

.. admonition:: Vending á dreififöllum (9.2.12)
   :class: theorem

   Látum :math:`T` vera lýsistærð með samfellt dreififall :math:`F_T(t\mid \theta)` og gefum okkur :math:`\alpha_1+\alpha_2=\alpha` með :math:`0<\alpha<1`. Skilgreinum :math:`\theta_L(t)` og :math:`\theta_U(t)` með:

   A) Ef :math:`F_T(t\mid \theta)` er minnkandi fall af :math:`\theta`, skilgreinum :math:`\theta_L(t)` og :math:`\theta_U(t)` með

      .. math::

         F_T\!\left(t\mid \theta_U(t)\right)=\alpha_1, 
         \qquad
         F_T\!\left(t\mid \theta_L(t)\right)=1-\alpha_2 .
   B) Ef :math:`F_T(t\mid \theta)` er vaxandi fall af :math:`\theta`, skilgreinum :math:`\theta_L(t)` og :math:`\theta_U(t)` með

      .. math::

         F_T\!\left(t\mid \theta_U(t)\right)=1-\alpha_2, 
         \qquad
         F_T\!\left(t\mid \theta_L(t)\right)=\alpha_1 .

   Þá er :math:`\bigl[\theta_L(T),\,\theta_U(T)\bigr]` :math:`1-\alpha` öryggisbil fyrir :math:`\theta`.

Bayesísk öryggisbil
~~~~~~~~~~~~~~~~~~~

Þar sem að við lítum á stikann :math:`\theta` er slembistærð getum við reiknað líkurnar á því að stikinn sé í slembibilinu sem við reiknum. Þau bil köllum við *sennileikabil*. En við fjöllum ekki meira um þau nú.

Aðferðir við að meta bilmöt
---------------------------

Öryggisbil hafa þær einu kvaðir að vera bil sem innihalda rétta gildið á stikanum með einhverjum lágmarkslíkum. Það eru margar leiðir til að búa til slík og eðlilega viljum við finna leið til að bera þau saman og jafnvel ákveða að eitt sé betra en annað. Núna skoðum við nokkrar aðferðir til þess.

Stærð og öryggi
~~~~~~~~~~~~~~~

Ef við höfum tvö ólík öryggisbil fyrir sama stikann, þá er eðlilegt að kjósa frekar öryggisbilið sem er styttra. Ef þéttifallið er eintoppa höfum við eftirfarandi setningu:

.. admonition:: Setning 9.3.2
   :class: theorem

   Látum :math:`f(x)` vera eintoppa þéttifall. Ef bilið :math:`[a,b]` uppfyllir

   1. :math:`\displaystyle \int_a^b f(x)\,dx = 1-\alpha,`
   2. :math:`f(a)=f(b)>0,`
   3. :math:`a \leq x^* \leq b` þar sem :math:`x^*` er punkturinn þar sem þéttifallið tekur hágildi sitt,

   þá er :math:`[a,b]` styst allra öryggisbila sem uppfylla :math:`1.`.

.. admonition:: Dæmi
   :class: example

   Gerum ráð fyrir að við séum með normaldreift slembiúrtak. Finnið stysta :math:`(1-\alpha)` öryggisbilið fyrir :math:`\mu` þegar :math:`\sigma` er óþekkt.

.. admonition:: Lausn
   :class: solution

   Notum

   .. math::

      T=\frac{\bar X-\mu}{S/\sqrt n}\ \sim\ t_{n-1}.

   Þéttleiki :math:`f_T(t)` er eintoppa og samhverfur um :math:`0`.

   Stysta bilið :math:`[a,b]` uppfyllir

   .. math::

      \int_a^b f_T(t)\,dt=1-\alpha,\qquad f_T(a)=f_T(b),\qquad a\le 0\le b.

   Þar sem :math:`f_T(t)` er samhverft um 0 fáum við :math:`a=-c` og :math:`b=c`.

   Veljum :math:`c=t_{n-1,\,1-\alpha/2}` svo :math:`P(-c\le T\le c)=1-\alpha`.

   Ójafnan :math:`-c\le T\le c` gefur

   .. math::

      \bar X - c\frac{S}{\sqrt n}\ \le\ \mu\ \le\ \bar X + c\frac{S}{\sqrt n}.

Kjörskilyrði sem leiða af tilgátuprófum
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Það kemur ekki á óvart að þegar öryggisbil eru fengin með því að umhverfa samþykktarsvæðum tilgátuprófa, þá leiða aflmestu prófin af sér mesta öryggið.

.. admonition:: Setning 9.3.5
   :class: theorem

   Látum :math:`X \sim f(x \mid \theta)`. Fyrir sérhvert :math:`\theta_0 \in \Theta`, látum :math:`A^*(\theta_0)` vera samþykktarsvæði aflmesta tilgátuprófs sem prófar :math:`H_0:\ \theta=\theta_0` á móti :math:`H_1:\ \theta>\theta_0`. Látum :math:`C^*(x)` vera :math:`1-\alpha` öryggisbilið sem fæst með því að umhverfa samþykktarsvæði tilgátuprófsins. Þá gildir fyrir sérhvert annað :math:`1-\alpha` öryggisbil :math:`C`,

   .. math::

      P_{\theta}\!\big(\theta' \in C^*(X)\big)\ \le\ P_{\theta}\!\big(\theta' \in C(X)\big)
      \quad\text{fyrir öll }\theta' < \theta.

Alveg eins og við tölum um óbjagaða metla, þá tölum við einnig um óbjöguð öryggisbil.

.. admonition:: Óbjagað öryggisbil (9.3.7)
   :class: skilgr

   :math:`1-\alpha` öryggisbil :math:`C(\mathbf x)` er *óbjagað* ef :math:`P_\theta (\theta' \in C(\mathbf X)) \leq 1 - \alpha` fyrir öll :math:`\theta \neq \theta'`.

Með öðrum orðum, þá eru aldrei meiri líkur á því að óbjagað öryggisbil innihaldi röng gildi (:math:`\theta'`) heldur en rétt gildi á :math:`\theta`.

.. admonition:: Reikniæfing 27
   :class: ath

   Kannið með hermunum hvort öryggisbilin sem þið reiknuðuð í forritunaræfingu 1 séu óbjöguð. Gildir sama niðurstaða fyrir :math:`n=5`, :math:`n=10` og :math:`n=30`?

.. admonition:: Setning Pratt (9.3.9)
   :class: theorem

   Látum :math:`X \sim f(x\mid \theta)` og :math:`C(x)=[L(x),\,U(x)]` vera öryggisbil fyrir :math:`\theta`. Ef :math:`L(x)` og :math:`U(x)` eru bæði vaxandi föll af :math:`x`, þá gildir fyrir sérhvert :math:`\theta^*` að

   .. math::

      E_{\theta^*}\!\big[\mathrm{Length}(C(X))\big]
        \;=\; \int_{\theta \ne \theta^*} \! \Pr_{\theta^*}\!\big(\theta \in C(X)\big)\, d\theta .

Setningin segir að væntigildi lengdar öryggisbils er jöfn heildinu af líkunum á því að bilið innihaldi röng gildi á stikanum :math:`\theta`.

.. admonition:: Reikniæfing 28
   :class: ath

   Sannreynið reglu Pratt á öryggisbilin sem þið reiknuðuð í forritunaræfingu 1 og 2

Ég hvet svo þau sem hafa lært Bayesíska tölfræði til að lesa 9.3.3 og þau sem hafa lært um kostnaðarföll til að lesa 9.3.4.
