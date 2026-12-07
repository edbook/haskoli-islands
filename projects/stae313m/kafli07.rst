.. _c.metlar:

Metlar
======

Þessi kafli snýst um leiðir til að finna og meta metla fyrir :math:`\theta`, stika líkindadreifingarinnar sem bjó til gögnin okkar. Honum er skipt í tvo hluta, sá fyrri snýst um aðferðir til að *finna* metla, sá seinni snýst um aðferðir til að *meta* þá.

Í þessum kafla verður ofgnótt af orðunum metill, mat og meta, gætið ykkur að rugla þeim ekki saman.

-  **Metill** er fall af slembistærðunum :math:`X_1, \ldots, X_n`. Við táknum hann með :math:`\tilde \theta`.
-  **Mat** er gildi fallsins fyrir mældar útkomur :math:`x_1, \ldots, x_n`. Við táknum það með :math:`\hat \theta`.

og við fjöllum um leiðir til að **meta** metlana og mötin sem þeir gefa.

Þið munuð sjá að það eru nokkrar ólíkar leiðir til að velja metla fyrir stika líkindadreifinga og þær gefa ekki alltaf sömu niðurstöðu. Sömuleiðis eru margar leiðir til að ákveða hvort einn metill sé betri en annar sem geta gefið ólíkar niðurstöður.

.. admonition:: Metill (7.1.1)
   :class: skilgr

   *Metill* á slembistærð :math:`X_1, \ldots, X_n` er einhver vörpun :math:`W(X_1, \ldots, X_n)` af slembiúrtakinu

Leiðir til að finna metla
-------------------------

Við munum leggja aðaláherslu á tvær aðferðir til að finna metla: *Vægisaðferð* sem býr til *vægismetla* og *sennileikaaðferð* sem býr til *sennileikametla*.

Vægismetill
~~~~~~~~~~~

Fyrsta aðferðin sem við notum til að finna metla er *vægjaaðferð*. Nafnið er dregið af því að við notum spanfall vægis til að finna metlana.

Vægjaaðferðin er ein elsta leiðin til að finna metla (a.m.k. allt aftur til Karl Pearson undir lok 19. aldar!). Hún er einföld í notkun og leiðir nánast alltaf til einhvers konar metils en því miður er sá metill ekki alltaf sá besti.

.. admonition:: Vægismetill
   :class: skilgr

   Gerum ráð fyrir að :math:`X_1, \ldots, X_n` sé slembiúrtak með massa- eða þéttifall :math:`f(x, \theta_1, \ldots, \theta_k)`. Þá er *vægismetillinn* lausn á jöfnuhneppinu

   .. math::

      \begin{aligned}
      E X &= \frac{1}{n}\sum_{i=1}^n X_i\\
      EX^2 &= \frac{1}{n}\sum_{i=1}^n X_i^2\\
      & \vdots \\
      E X^k  &= \frac{1}{n}\sum_{i=1}^n X_i^k\\
      \end{aligned}

   Takið eftir því að hver jafna er fall af :math:`\theta_1, \ldots, \theta_k`.

.. admonition:: Dæmi
   :class: example

   Finnum vægismetil fyrir normaldreift slembiúrtak.

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr normaldreifingu með meðaltal :math:`\mu` og staðalfrávik :math:`\sigma^2`. Finnið vægismetil fyrir :math:`\mu` og :math:`\sigma^2`.

.. admonition:: Lausn
   :class: solution

   Við fáum jöfnuhneppið

   .. math::

      \begin{aligned}
      \mu &= \bar X\\
      \sigma^2 + \mu^2 &= \frac{1}{n}\sum_{i=1}^n X_i^2
      \end{aligned}

   Sem leiðir til metlanna

   .. math::

      \begin{aligned}
      \tilde \mu &= \bar X\\
      \tilde \sigma^2  &= \frac{1}{n}\sum_{i=1}^n X_i^2 - \bar X^2 = \frac{1}{n}\sum_{i=1}^n\left( X_i - \bar X \right)^2
      \end{aligned}

.. admonition:: Reikniæfing 16
   :class: ath

   Hermið endurtekið slembiúrtök úr sömu normaldreifingunni. Reiknið bæði :math:`S^2` og vægismetilinn til að meta :math:`\sigma` og berið saman útkomurnar. Skoðið sérstaklega bæði væntigildi og dreifni metlanna. Hvaða mun takið þið eftir?

Sennileikametill
~~~~~~~~~~~~~~~~

*Sennileikaaðferðin* er gífurlega mikið notuð og byggir á því að finna þann metil sem hámarkar sennileikafallið. Það mat sem sennileikaaðferðin gefur köllum við *sennileikamatið*.

.. admonition:: Sennileikametill
   :class: skilgr

   *Sennileikametillinn* er fallið sem að hámarkar sennileikafallið :math:`L(\theta|\mathbf x)` sem fall af :math:`\theta` fyrir gefið :math:`\mathbf x`.

Lauslega orðað er sennileikamatið líklegasta útkoma :math:`\theta` miðað við útkomu slembiúrtaksins sem við höfum í höndunum.

Þegar við finnum sennileikametla er gott að hafa hugfast að þegar við finnum hágildi falls :math:`f(x)`, þá breytist :math:`x` hnit hágildisins ekki þó við vörpum fallinu með strangt vaxandi vörpun. Það reynist oft gott bragð að taka logra af sennileikafallinu til að einfalda útreikninga við að finna sennileikametla.

.. admonition:: Dæmi
   :class: example

   Finnið sennileikametil slembiúrtaks sem fylgir Bernoulli dreifingu

.. admonition:: Lausn
   :class: solution

   Sennileikafall Bernoulli dreifingarinnar er

   .. math::

      \begin{aligned}
      L(p|\mathbf x) &= \prod_{i=1}^np^{x_i}(1-p)^{1-x_i} \\
      &=p^{\sum_{i=1}^n x_i}(1-p)^{n-\sum_{i=1}^n x_i}
      \end{aligned}

   :math:`L(p|\mathbf x)` tekur hágildi þegar :math:`\text{log}\left(L(p|\mathbf x)\right)` tekur hágildi. Við fáum

   .. math::

      \begin{aligned}
      \text{log}\left(L(p|\mathbf x)\right) &= 
      \text{log}\left(p^{\sum_{i=1}^n x_i}(1-p)^{n-\sum_{i=1}^n x_i}\right) \\
      &= \text{log}(p)\sum_{i=1}^n x_i + \text{log}(1-p)\left(n-\sum_{i=1}^n x_i\right) \\
      \end{aligned}

   Diffrum fallið með tilliti til :math:`p` til að finna staðbundin hágildi

   .. math::

      0 = \frac{1}{p}\sum_{i=1}^n x_i - \frac{1}{(1-p)}\left(n-\sum_{i=1}^n x_i\right)

   Sem gefur

   .. math::

      (1-p)\sum_{i=1}^n x_i = p\left(n-\sum_{i=1}^n x_i\right) 

   sem gefur

   .. math::

      \sum_{i=1}^n x_i = pn

   svo sennileikamatið er

   .. math::  \hat p = \frac{1}{n}\sum_{i=1}^nx_i 

   Til að sannfæra okkur um að þetta sé víðfemt hágildi skoðum við :math:`\text{log}\left(L(p|\mathbf x)\right)` í endapunktunum.

   -  Þegar :math:`\sum_{i=1}^n x_i =0` fæst :math:`n\,\text{log}(1-p)` sem tekur hágildi þegar :math:`p=0`.
   -  Þegar :math:`\sum_{i=1}^n x_i =n` fæst :math:`n\,\text{log}(p)` sem tekur hágildi þegar :math:`p=1`.

   Í báðum tilvikum er :math:`\hat p = \frac{1}{n}\sum_{i=1}^nx_i` hágildið.

Við höfum þægilega reiknireglu fyrir sennileikamöt sem getur hjálpað okkur að finna sennileikametla fyrir slembistærðir með flóknar líkindadreifingar.

.. admonition:: Óbreytileiki sennileikametla (7.2.10)
   :class: theorem

   Ef :math:`\hat \theta` er sennileikamatið á :math:`\theta`, þá gildir fyrir sérhvert fall :math:`\tau (\theta)` að :math:`\tau ( \hat \theta)` er sennileikamatið á :math:`\tau (\theta)`

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n` vera óháð og einsdreifð :math:`\mathrm{Exp}(\lambda)`. Finnið sennileikametil fyrir :math:`\tau(\lambda)=1/\lambda`.

.. admonition:: Lausn
   :class: solution

   Sennileikametill fyrir :math:`\lambda` er :math:`\hat\lambda=\dfrac{n}{\sum_{i=1}^n X_i}`. Þá er sennileikametill fyrir :math:`\tau(\lambda)`

   .. math::

      \widehat{\tau}\;=\;\tau(\hat\lambda)\;=\;\frac{1}{\hat\lambda}\;=\;\frac{1}{n}\sum_{i=1}^n X_i\;=\;\bar X.

Helstu gallar sennileikametla eru að stundum eru þeir hreinlega ekki til (ef það er ekki víðfemt hágildi á sennileikafallinu) og einnig getur verið mikill breytileiki í matinu á þeim (ef að sennileikafallið er mjög flatt í kringum hágildið). Könnum það nánar.

.. admonition:: Reikniæfing 17
   :class: ath

   Gerum ráð fyrir að :math:`\mathbf X` sé slembiúrtak úr :math:`n(\mu,1)` og :math:`\mathbf Y` sé slembiúrtak úr samfelldri jafndreifingu yfir :math:`[\,\theta -6, \theta + 6]`.

   -  Hvert er væntigildi og dreifni slembistærða sem fylgja þessum líkindadreifingum fræðilega?

   Látið síðan bæði :math:`\mu=0` og :math:`\theta=0`, hermið 10.000 sinnum úrtök af stærð 10 og reiknið sennileikamötin :math:`\hat \mu` og :math:`\hat \theta` fyrir hvert úrtak.

   -  Hvert er væntigildi og hver er dreifni úrtaksdreifingar sennileikamatanna? Hvers vegna eru þau eins eða ólík?

Bayes metill
~~~~~~~~~~~~

Tölfræði er stundum skipt upp í klassíska tölfræði og Bayesíska tölfræði, munurinn þar á milli liggur í því hvernig við lítum á stikann :math:`\theta` sem við erum að meta. Í klassískri tölfræði lítum við svo á að hann sé einhver ákveðin óþekkt stærð, í Bayesískri tölfræði lítum við svo á að hann sé slembistærð sem hefur líkindadreifingu :math:`\pi(\theta)`.

Við notum svo útkomu slembiúrtaksins til að reikna eftirádreifingu :math:`\theta`, þ.e.

.. math::  \pi(\theta | \mathbf{x}) = \frac{f(\mathbf{x}|\theta)\pi(\theta)}{\int f(\mathbf x|\theta)\pi(\theta)d\theta}  

Þið getið kafað nánar í Bayesíska tölfræði í námskeiðinu STÆ529M, Hagnýt Bayesísk líkön.

Við sleppum svo kafla 7.2.4 um *væntigildishámörkunaraðferðina* en það er algrím til að finna sennileikamat. Ég mæli þó með því að þið lesið kaflann ykkur til gamans þar sem að algrímið er geysimikið notað þó það sé utan efni þessa námskeiðs.

Leiðir til að meta metla
------------------------

Þið hafið núna séð að það eru til ólíkar leiðar til að búa til metla sem geta gefið ólík möt. Þá liggur beint við að finna aðferðir til að bera saman þessa ólíku metla.

Meðalferskekkja
~~~~~~~~~~~~~~~

Fyrsta aðferðin sem við skoðum til að bera saman ólíka metla er *meðalferskekkja*.

.. admonition:: Meðalferskekkja (7.3.1)
   :class: skilgr

   Meðalferskekkja metils :math:`W` fyrir stikann :math:`\theta` er

   .. math::  E_\theta (W - \theta)^2 

Með umritun fáum við

.. math::  E_\theta (W - \theta)^2 = \text{Var}_\theta W + (E_\theta W - \theta)^2

svo meðalferskekkjunni má skipta upp í tvo liði. Annars vegar dreifni metilsins (:math:`\text{Var}_\theta W`) og hins vegar aðra stærð sem er í öðru veldi. Þessa stærð köllum við *bjaga* metilsins.

.. admonition:: Bjagi
   :class: skilgr

   Bjagi metils :math:`W` fyrir stikann :math:`\theta` er

   .. math::  E_\theta W - \theta 

Helst myndum við vilja að væntigildi metils sé jafnt stikanum sem hann á að meta, þ.e. að :math:`E_\theta W = \theta`, þetta köllum við að metill sé *óbjagaður*.

.. admonition:: Óbjagaður metill
   :class: skilgr

   Við segjum að metill sé *óbjagaður* ef

   .. math::  E_\theta W = \theta 

   en *bjagaður* ef

   .. math::  E_\theta W \neq \theta 

Þið hafið nú þegar séð að þegar við erum með normaldreift slembiúrtak er :math:`E \bar X = \mu` og :math:`E S^2 = \sigma^2`. Þau eru því óbjagaðir metlar. Sennileikametilinn á :math:`\sigma^2` er hins vegar bjagaður en við getum reiknað nákvæmlega hver sá bjagi er.

.. admonition:: Dæmi
   :class: example

   Gerum ráð fyrir að við séum með normaldreift slembiúrtak. Reiknið bjaga og meðalferskekkju sennileikametilsins fyrir :math:`\sigma^2`,

   .. math::

      \hat{\sigma}^2
      = \frac{1}{n}\sum_{i=1}^n (X_i-\bar X)^2
      = \frac{n-1}{n}\,S^2.

.. admonition:: Lausn
   :class: solution

   Með umritun sjáum við að

   .. math::

      E\,\hat{\sigma}^2
      = E\!\left(\frac{n-1}{n}S^2\right)
      = \frac{n-1}{n}\,\sigma^2,

   þannig að :math:`\hat{\sigma}^2` er bjagaður metill fyrir :math:`\sigma^2`.

   Dreifni :math:`\hat{\sigma}^2` er hins vegar

   .. math::

      \operatorname{Var}(\hat{\sigma}^2)
      = \operatorname{Var}\!\left(\frac{n-1}{n}S^2\right)
      = \left(\frac{n-1}{n}\right)^{\!2}\operatorname{Var}(S^2)
      = \frac{2(n-1)}{n^2}\,\sigma^4.

   og meðalferskekkjan því

   .. math::

      E\bigl(\hat{\sigma}^2-\sigma^2\bigr)^2
      = \frac{2(n-1)}{n^2}\,\sigma^4
        + \left(\frac{n-1}{n}\sigma^2-\sigma^2\right)^{\!2}
      = \left(\frac{2n-1}{n^2}\right)\sigma^4

   Við fáum þannig

   .. math::

      E\bigl(\hat{\sigma}^2-\sigma^2\bigr)^2
      = \left(\frac{2n-1}{n^2}\right)\sigma^4
      < \left(\frac{2}{\,n-1\,}\right)\sigma^4
      = E\bigl(S^2-\sigma^2\bigr)^2,

   sem sýnir að :math:`\hat{\sigma}^2` hefur minni meðalferskekkju en :math:`S^2`.

   Þannig getum við borið saman tvo metla, einn sem er óbjagaður og annan sem er bjagaður en með minni meðalferskekkju.

.. admonition:: Reikniæfing 18
   :class: ath

   Berið myndrænt saman bjaga og meðalferskekkju sennileikametilsins fyrir :math:`\sigma^2` og :math:`S^2` fyrir ólík gildi á :math:`\sigma`.

Hér hafið þið séð að það eru góðar ástæður fyrir því að við höfum ólíkar gerðir metla. Það er ekki einfalt svar við því hver besti metillinn er.

-  Við getum verið með óbjagaðan metil með háa meðalferskekkju, þ.e. hann gefur að meðaltali rétt mat (ef við myndum endurtaka rannsóknina ótal oft) en matið úr einu stöku slembiúrtaki gæti verið langt frá raunverulegu gildi stikans (þar sem að meðalferskekkjan er há).
-  Hins vegar gætum við verið með bjagaðan metil með lága meðalferskekkju. Hann gæfi að meðaltali skakkt mat (ef við myndum endurtaka rannsóknina ótal oft) en matið úr einu stöku slembiúrtaki gæti verið nær raunverulegu gildi stikans (þar sem að meðalferskekkjan er lág).

Besti óbjagaði metillinn
~~~~~~~~~~~~~~~~~~~~~~~~

Það er ekki nema við einskorðum okkur við óbjagaða metla að það fer að verða einfaldara að ákvarða *bestu* metlana í einhverjum skilningi.

.. admonition:: Besti óbjagaði metilinn
   :class: skilgr

   Metill :math:`W` er sagður vera *besti óbjagaði metilinn* fyrir :math:`\tau (\theta)` ef að:

   -  :math:`E_\theta W^* = \tau(\theta)` fyrir öll :math:`\theta` og
   -  :math:`\text{Var}_\theta W^* \leq \text{Var}_\theta W` fyrir öll :math:`\theta` og alla aðra óbjagaða metla :math:`W`.

   Metillinn :math:`W^*` er einnig kallaður *óbjagður metill með víðfeðmt minnstu dreifnina* yfir gildi stikans.

Ég bendi ykkur á hvað *víðfeðma* skilyrðið er sterkt skilyrði. Það þýðir að dreifnin er minni en dreifni allra annarra metla, fyrir hvert einasta :math:`\theta`.

.. admonition:: Reikniæfing 19
   :class: ath

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr jafndreifingu yfir :math:`[0, \theta]`.

   -  Reiknið formúlu vægismetilsins fyrir :math:`\theta`.
   -  Reiknið formúlu sennileikametilsins fyrir :math:`\theta` og finnið fasta :math:`k` þannig að :math:`E_\theta(k\hat\theta) = \theta`.

   Notið svo hermun til að meta hvor metillinn er með minni dreifni.

Næst fáum við einstaklega öfluga setningu sem gefur okkur neðri mörk á dreifni metla.

.. admonition:: Cramér-Rao ójafnan fyrir slembiúrtök (7.3.10)
   :class: theorem

   Látum :math:`X_1,\ldots,X_n` vera slembiúrtak með þéttleika :math:`f(x\mid \theta)` og :math:`W(\mathbf X)=W(X_1,\ldots,X_n)` vera einhvern metil sem uppfyllir

   .. math::

      \frac{d}{d\theta}\,E_\theta W(\mathbf X)
      = \int_{\mathcal X} \frac{\partial}{\partial \theta}\!\bigl[\,W(x)\,f(x\mid \theta)\,\bigr]\,dx

   og

   .. math::

      \operatorname{Var}_\theta W(\mathbf X) < \infty .

   Þá gildir

   .. math::

      \operatorname{Var}_\theta W(\mathbf X)\;\ge\;
      \frac{\left(\dfrac{d}{d\theta}\, E_\theta W(\mathbf X)\right)^{2}}
      {\,n\, E_\theta\!\left(\left(\dfrac{\partial}{\partial\theta}\log f(X\mid\theta)\right)^{2}\right)}.

Væntigildið í nefnaranum í Cramér-Rao ójöfnunni kallast *Fisher upplýsingar* metilsins.

.. admonition:: Fisher upplýsingar
   :class: skilgr

   Stærðin :math:`E_\theta\!\left(\left(\dfrac{\partial}{\partial\theta}\log f(X\mid\theta)\right)^{2}\right)` kallast *Fisher upplýsingar* slembiúrtaksins

Nafngiftin vísar til þess að stærðin gefur neðra mark á dreifninni á óbjöguðum metli fyrir :math:`\theta`. Eftir því sem Fisher upplýsingarnar aukast og við vitum meira um :math:`\theta`, minnkar neðra markið á dreifninni á besta óbjagaða metlinum.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n` vera slembiúrtak úr :math:`\mathrm{Bern}(p)`. Sýnið að :math:`\bar X` nær neðri mörkum Cramér Rao fyrir mat á :math:`p`.

.. admonition:: Lausn
   :class: solution

   Látum

   .. math::

      U(X)=\frac{\partial}{\partial p}\log f(X\mid p)=\frac{X}{p}-\frac{1-X}{1-p}.

   Fisher upplýsingarnar eru þá

   .. math::

      E[U(X)^2]=\frac{1}{p(1-p)}

   Cramér Rao gefur þá

   .. math::

      \text{Var}(\bar X)\ge \frac{p(1-p)}{n}

   Við vitum nú þegar að :math:`\operatorname{Var}(\bar X)=\dfrac{p(1-p)}{n}`, svo :math:`\bar X` neðri mörkum Cramér-Rao og því er :math:`\bar X` með eins litla dreifni og unnt er fyrir mat á :math:`p`.

.. admonition:: Reikniæfing 20
   :class: ath

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr :math:`\mathrm{Poisson}(\lambda)`. Reiknið Fisher-upplýsingar slembiúrtaksins og sýnið, á sama hátt og í dæminu að ofan, að :math:`\bar X` nær neðri mörkum Cramér-Rao fyrir mat á :math:`\lambda`. Sannreynið svo með hermun að úrtaksdreifni :math:`\bar X` leggist að neðra markinu þegar :math:`n` vex.

Næst fáum við setningu sem er afar gagnleg fyrir slembiúrtök úr veldisvísisfjölskyldunni.

.. admonition:: Hjálparsetning 7.3.11
   :class: theorem

   Ef :math:`f(x\mid\theta)` uppfyllir

   .. math::

      \frac{d}{d\theta}\,E_\theta\!\left(\frac{\partial}{\partial\theta}\log f(X\mid\theta)\right)
      = \int \frac{\partial}{\partial\theta}\!\left(\left[\frac{\partial}{\partial\theta}\log f(x\mid\theta)\right]\,f(x\mid\theta)\right)\,dx,

   sem gildir til dæmis fyrir veldisvísisfjölskyldur, þá

   .. math::

      E_\theta\!\left[\left(\frac{\partial}{\partial\theta}\log f(X\mid\theta)\right)^{2}\right]
      = -\,E_\theta\!\left(\frac{\partial^{2}}{\partial\theta^{2}}\log f(X\mid\theta)\right).

.. admonition:: Dæmi
   :class: example

   Sannreynið setninguna fyrir :math:`X\sim\mathrm{Pois}(\lambda)`.

.. admonition:: Lausn
   :class: solution

   Hér er

   .. math::

      \log f(x\mid\lambda)=x\log\lambda-\lambda-\log(x!) 

   Látum

   .. math::

      U=\frac{\partial}{\partial\lambda}\log f=\frac{X}{\lambda}-1.

   Þá fæst

   .. math::

      E(U^2)=\frac{\operatorname{Var}(X)}{\lambda^2}=\frac{\lambda}{\lambda^2}=\frac{1}{\lambda}.

   sem er vinstri hlið jöfnunnar. Skoðum nú hægri hliðina

   .. math::

      \frac{\partial^2}{\partial\lambda^2}\log f=-\frac{X}{\lambda^2} 

   sem gefur

   .. math::

      \begin{aligned}
      -\,E\!\left(\frac{\partial^2}{\partial\lambda^2}\log f\right)
      &=\frac{E[X]}{\lambda^2}\\
      &=\frac{\lambda}{\lambda^2}\\
      &=\frac{1}{\lambda}.
      \end{aligned}

   sem er jafnt vinstri hliðinni svo jafnan heldur.

Að lokum fáum við enn sterkari setningu sem sýnir okkur skilyrði sem er jafngilt því að metill nái neðri mörkum Cramér-Raó ójöfnunnar.

.. admonition:: Fylgisetning 7.3.15
   :class: theorem

   Látum :math:`X_1,\ldots,X_n` vera slembiúrtak með þéttleika :math:`f(x\mid\theta)` sem uppfyllir skilyrði Cramér Rao setningarinnar.

   Ef :math:`W(\mathbf X)` er óbjagaður metill á :math:`\tau(\theta)`, þá nær hann neðri mörkum Cramér Rao þá og því aðeins að til sé fall :math:`a(\theta)` þannig að

   .. math::

      a(\theta)\left(W(\mathbf x)-\tau(\theta)\right) \;=\; \frac{\partial}{\partial\theta}\log L(\theta\mid \mathbf x)

   þar sem :math:`L(\theta\mid \mathbf x)=\prod_{i=1}^n f(x_i\mid\theta)` er sennileikafallið.

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n` vera óháð og einsdreifð :math:`N(\mu,\sigma^2)` þar sem :math:`\sigma^2` er þekkt. Sýnið að til sé :math:`a(\mu)` þannig að

   .. math::

      a(\mu)\left(\bar X-\mu\right)=\frac{\partial}{\partial\mu}\log L(\mu\mid \mathbf x),

   og dragið ályktun um að :math:`\bar X` nái Cramér Rao mörkunum.

.. admonition:: Lausn
   :class: solution

   Reiknum fyrst hægri hliðina:

   .. math::

      \log L(\mu\mid x)=-\frac{n}{2}\log(2\pi\sigma^2)-\frac{1}{2\sigma^2}\sum_{i=1}^n(x_i-\mu)^2

   sem gefur

   .. math::

      \frac{\partial}{\partial\mu}\log L(\mu\mid x)=\frac{1}{\sigma^2}\sum_{i=1}^n(x_i-\mu)=\frac{n}{\sigma^2}(\bar x-\mu).

   Þá fáum við að með því að velja :math:`a(\mu)` sem

   .. math::

      \begin{aligned}
      a(\mu) &= \frac{\frac{n}{\sigma^2}(\bar x-\mu)}{\bar x - \mu} \\
      &= \frac{n}{\sigma^2}
      \end{aligned}

   þá gildir jafnan. Þar af leiðandi nær :math:`\bar X` neðri mörkum Cramér Rao ójöfnunnar.

Takið vel eftir því að ef einhver metill nær neðri mörkum Cramér Rao ójöfnunnar þá er hann með eins litla dreifni og hægt er! Það væri því ekki hægt að finna betri metil samkvæmt þeim mælikvarða!

Nægjanleiki og óbjögun
~~~~~~~~~~~~~~~~~~~~~~

Hingað til hafa einu kröfurnar sem við höfum sett á metla verið að þeir séu óbjagaðir. Núna skoðum við öfluga setningu sem sýnir hvað bætist við þegar lýsistærðin sem við ætlum að meta er þar að auki nægjanleg.

.. admonition:: Setning Rao-Blackwell (7.3.17)
   :class: theorem

   Látum :math:`W` vera óbjagaðan metil á :math:`\tau(\theta)` og látum :math:`T` vera nægjanlega lýsistærð fyrir :math:`\theta`. Skilgreinum :math:`\phi (T) = E(W|T)`. Þá er :math:`\phi(T)` er víðfeðmt betri óbjagaður metill á :math:`\tau (\theta)` en :math:`W`.

Setningin segir að ef við skilyrðum óbjagaðan metil fyrir fall af stika á nægjanlega lýsistærð fyrir stikann þá verður útkoman enn betri óbjagaður metill fyrir fallið af stikanum. Það segir okkur að þegar við leitum að bestu óbjöguðu metlunum þá nægir okkur að skoða metla sem eru föll af nægjanlegum lýsistærðum. Þar að auki fáum við setningu sem tryggir einkvæmni:

.. admonition:: Setning 7.3.19
   :class: theorem

   Ef :math:`W` er besti óbjagaði metill á :math:`\tau (\theta)` þá er :math:`W` sá eini slíki

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1,\ldots,X_n` vera slembiúrtak úr :math:`N(\mu,\sigma^2)` með þekktu :math:`\sigma^2`. Látum :math:`W_a=\bar X+a\,(X_1-X_2)`. Sýnið með hermunum að dreifnin er eingöngu lágmörkuð þegar :math:`a=0`.

.. admonition:: Lausn
   :class: solution

   :math:`E(W_a)=\mu` svo :math:`W_a` er óbjagaður metill á :math:`\mu`. Þar sem :math:`\bar X` og :math:`X_1-X_2` eru óháðar lýsistærðir gildir

   .. math::

      \begin{aligned}
      \operatorname{Var}(W_a)
      &=\operatorname{Var}(\bar X)+a^2\operatorname{Var}(X_1-X_2)\\
      &=\frac{\sigma^2}{n}+2a^2\sigma^2,
      \end{aligned}

   sem tekur lággildi þegar :math:`a=0`. Því er :math:`\bar X` eini besti óbjagaði metillinn.

Jafnframt fáum við eftirfarandi setningu

.. admonition:: Setning 7.3.20
   :class: theorem

   :math:`W` er besti óbjagaði metill á :math:`\tau (\theta)` þá og því aðeins að :math:`W` hafi enga fylgni við nokkurn óbjagaðan metil á 0.

Takið eftir því að metill sem metur 0 inniheldur engar upplýsingar um stikann sem við erum að reyna að meta. Því væri algjör mótsögn fólgin í því ef að óbjagður metill yrði betri við það að hafa fylgni við metil sem metur ekki neitt.

Að lokum fáum við svo gífurlega sterka setningu sem á við fullkomnar nægjanlega lýsistærðir. Ekki nóg með að fullkomnar og nægjanlegar lýsistærðir séu jafnframt lágmarksnægjanlegar, heldur eru allir metlar sem byggja á einvörðungu þeim bestu óbjöguðu metlarnir fyrir væntigildi sérhvers falls af stikanum sem þær meta.

.. admonition:: Setning 7.3.23
   :class: theorem

   Látum :math:`T` vera fullkomna, nægjanlega lýsistærð fyrir stikann :math:`\theta` og látum :math:`\phi (T)` vera metil á :math:`\tau(\theta)` sem byggir eingöngu á :math:`T`. Þá er :math:`\phi(T)` eini besti óbjagaði metillinn á :math:`E\left(\tau(\theta)\right)`.

Kafli 7.3.4 fjallar svo um kostnaðarföll. Við sleppum þeim í þessu námskeiði en það er farið vel í þau í öðrum námskeiðum.
