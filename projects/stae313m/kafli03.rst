.. _c.helstu-likindadreifingar:

Helstu líkindadreifingar
========================

Ég geri ráð fyrir að þið þekkið allar helstu líkindadreifingarnar og ætla ekki að fjalla um þær. Ég geri líka ráð fyrir því að þið vitið hvað átt er við þegar við tölum um fjölskyldur falla.

Veldisvísisfjölskyldan
----------------------

Veldisvísisfjölskyldan er ofboðslega mikilvæg fjölskylda falla, því hún lýsir þéttifalli margra helstu líkindadreifinganna.

Veldisvísisfjölskyldan er

.. math::  f(x|\theta) = h(x)c(\theta) e^{\sum_{i=1}^k w_i(\theta)t_i(x)}  

Það borgar sig að staldra við formið. Fallið :math:`h(x) \geq 0` og stærðirnar :math:`t_i(x)` ráðast eingöngu af gögnunum, á meðan :math:`c(\theta) \geq 0` og :math:`w_i(\theta)` ráðast eingöngu af stikanum. Öll snerting stikans við gögnin fer því fram í gegnum summuna :math:`\sum_{i=1}^k w_i(\theta) t_i(x)` í veldisvísinum og það er einmitt þessi hreini aðskilnaður sem gerir fjölskylduna svona þægilega.

Hún hefur gífurlega marga þægilega eiginleika sem þið munuð kynnast betur í haust. Sem dæmi lesum við nægjanlega lýsistærð beint út úr forminu (sjá setningu 6.2.10 í kafla 6) og stærðirnar :math:`\sum_j t_i(x_j)` munu ganga aftur víða í köflunum um metla og próf. Haldið þessu formi til haga, því við vitnum oft í það.

.. admonition:: Reikniæfing 3
   :class: ath

   Hvaða gildi gefa normaldreifinguna? Hvað getið þið skrifað margar líkindadreifingar sem þið þekkið á þessu formi?

Kenniföll
---------

Þið munið oft þurfa að nota kennifallið:

.. math::  I_A(x) = \begin{cases} 1 \quad x\in A \\ 0 \quad x \not \in A \end{cases} 

(skilgreining 3.4.5 í C&B)

Hliðrunar- og skölunarfjölskyldur
---------------------------------

Það er mikilvægt að skilja hvað er átt við þegar við tölum um hliðrunar- og skölunarfjölskyldur.

-  :math:`f(x-\mu)` er hliðrunarfjölskylda :math:`f(x)` með hliðrunarstika :math:`\mu`.
-  :math:`\frac{f(x/\sigma)}{\sigma}` er skölunarfjölskylda :math:`f(x)` með skölunarstika :math:`\sigma`.
-  :math:`\frac{f\left(\frac{x-\mu}{\sigma}\right)}{\sigma}` er hliðrunar- og skölunarfjölskylda :math:`f(x)` með hliðrunarstika :math:`\mu` og skölunarstika :math:`\sigma`.

Innsæið er einfalt: hliðrun færir dreifinguna til á ásnum án þess að breyta löguninni og skölun teygir á henni eða þjappar henni saman, þar sem þátturinn :math:`1/\sigma` sér til þess að heildin sé áfram einn. Kunnuglegasta dæmið er normaldreifingin, því allar normaldreifingar fást út frá stöðluðu normaldreifingunni með hliðrun um :math:`\mu` og skölun um :math:`\sigma`. Þetta hugtak kemur svo aftur við sögu þegar við byggjum til vendistærðir í kafla 9.

Ójafna Chebychev’s
------------------

Þið eigið að þekkja ójöfnu Chebychev’s (setning 3.6.1) úr Inngangi líkindafræðinnar. Ef þið eruð með slembistærð :math:`X` og jákvætt fall :math:`g(x)`, þá gildir fyrir öll :math:`r>0` að

.. math::  P(g(X) \geq r) \leq \frac{E(g(X))}{r} 

.. admonition:: Forritunaræfing 1
   :class: forrit

   Veljið ykkur eitthvað jákvætt fall :math:`g(x)` og einhverja slembistærð :math:`X`. Berið myndrænt saman :math:`P(g(X) \geq r)` og :math:`\frac{E(g(X))}{r}` fyrir öll :math:`r` á einhverju bili.
