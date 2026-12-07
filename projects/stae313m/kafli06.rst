.. _c.meginsjonarmid-gagnasamdrattar:

Meginsjónarmið gagnasamdráttar
==============================

Ályktunartölfræði byggir á því nota útkomu slembiúrtaks til að draga ályktanir um líkindadreifinguna sem slembiúrtakið fylgir. Stærðfræðilega setjum við þetta fram þannig að við séum með slembiúrtak :math:`X_1 \ldots, X_n` af óháðum og einsdreifðum slembistærðum sem hafa massafall/þéttifall :math:`f(x|\theta)`, þar sem :math:`\theta` táknar einn eða fleiri stika líkindadreifingarinnar. Við viljum draga ályktanir um :math:`\theta`.

Til þess að draga ályktanir um :math:`\theta` reiknum við einhverja lýsistærð :math:`T(\mathbf{X_1, \ldots, X_n})`. Sá útreikningur er ákveðin gerð gagnasamdráttar, þar sem við vörpum útkomumengi slembiúrtaksins yfir í útkomurúm lýsistærðarinnar. Til að skilja hvers vegna þetta er gagnasamdráttur getið þið t.d. ímyndað ykkur tvær ólíkar útkomur slembiúrtaka sem innihalda ólíkar mælingar en hafa sama mælda meðaltalið. Það eru minni upplýsingar í meðaltalinu heldur en öllu úrtakinu og því er það gagnaminnkun að lýsa úrtakinu öllu með meðaltali þess.

Í þessum kafla ætlum við að fjalla um þrjá ólíka eiginleika sem þessi gagnaminnkun getur falið í sér, þ.e. *nægjanleika*, *sennileika* og *fullkomleika*. Í framhaldi af því ætlum við að fjalla um *sennileikahugtakið*.

Til að einfalda framsetningu skrifum við oft ,,slembiúrtakið :math:`\mathbf X`\ ’’ í þessum kafla þegar við eigum við slembiúrtak :math:`X_1 \ldots, X_n` og notum feitletrun til að gefa til kynna að um er að ræða margar óháðar slembistærðir en ekki bara eina slembistærð. Sömuleiðis tölum við um lýsistærð :math:`T(\mathbf X)` í stað :math:`T(X_1, \ldots, X_n)`.

Nægjanleg lýsistærð
-------------------

Við segjum að lýsistærð :math:`T(\mathbf X)` sé *nægjanleg* fyrir stika :math:`\theta` ef að allar upplýsingar sem að slembiúrtakið hefur að geyma um stikann :math:`\theta` eru innifaldar í lýsistærðinni :math:`T(\mathbf X)`. Formlega setjum við þetta svona fram:

.. admonition:: Nægjanleg lýsistærð (6.2.1)
   :class: skilgr

   Ef lýsistærð :math:`T(\mathbf X)` er *nægjanleg* fyrir stika :math:`\theta`, þá er líkindadreifing slembiúrtaksins, skilyrt á :math:`T(\mathbf X)`, óháð :math:`\theta`, þ.e.a.s.

   .. math::  f(\mathbf X | T(\mathbf X), \theta) = f(\mathbf X | T(\mathbf X)) 

Hugsum okkur sem dæmi að við viljum draga ályktun um það hverjar líkurnar eru á því að króna lendi með skjaldarmerkið vísandi upp þegar við köstum henni. Því má lýsa með slembistærð sem fylgir Bernoulli dreifingu með stikann :math:`p`. Við gætum gastað krónunni írekað og mælt fjöldann allan af 0 og 1 (sem svara til skjaldamerkis niður eða upp). Út frá þeim gætum við reiknað summu tilvika sem skjaldarmerkið vísar upp, þ.e. lýsistærðina :math:`T(\mathbf{X}) = \sum_{i=1}^n X_i`. Ef summan inniheldur jafnmiklar upplýsingar um líkindadreifingu stikans :math:`p` eins og runan öll af 0 og 1 þá er sú lýsistærð *nægjanleg* fyrir stikann :math:`p`.

.. admonition:: Nægjanleikareglan
   :class: theorem

   Ef að lýsistærð :math:`T(X)` er nægjanleg fyrir stika :math:`\theta` þá er hægt að byggja allar ályktanir um :math:`\theta` á einvörðungu :math:`T(X)`.

.. admonition:: Setning 6.2.2
   :class: theorem

   Gerum ráð fyrir að :math:`p(\mathbf x | \theta)` sé samþéttifall slembiúrtaks :math:`X` og :math:`q(\mathbf t|\theta)` sé samþéttifall lýsistærðinnar :math:`T(\mathbf X)`.

   Ef hlutfallið

   .. math::  \frac{p(\mathbf x | \theta)}{q(\mathbf t | \theta)} 

   er fasti m.t.t. :math:`\theta` fyrir öll :math:`\mathbf x` í útkomurúmi slembistærðarinnar, þá er :math:`T(\mathbf X)` nægjanleg lýsistærð fyrir :math:`\theta`.

.. admonition:: Dæmi
   :class: example

   Sýnum að ef :math:`X_1, \ldots X_n` er slembiúrtak úr Bernoulli dreifingu með stikann :math:`p`, þá er

   .. math::

      T(X)=\sum_{i=1}^{n} X_i

   nægjanleg lýsistærð fyrir :math:`p`.

.. admonition:: Lausn
   :class: solution

   Þar sem :math:`X_1, \ldots X_n` eru óháðar og einsdreifðar slembistærðir er samþéttifall þeirra

   .. math::

      \begin{aligned}
      p(\mathbf x | \theta) &=\prod_{i=1}^{n}\theta^{x_i}(1-\theta)^{1-x_i} \\
      &=\theta^{\sum_i x_i}(1-\theta)^{n-\sum_i x_i} \\
      &=\theta^{t}(1-\theta)^{n-t},
      \end{aligned}

   þar sem :math:`t=\sum_{i=1}^{n} x_i`.

   Við vitum úr líkindafræði að summan :math:`X_1, \ldots, X_n` fylgir tvíkostadreifingu með stikana :math:`n` og :math:`p`, þ.e. :math:`T(X)\sim\mathrm{Binomial}(n,\theta)`, svo

   .. math::

      q( \mathbf t | \theta) =\binom{n}{t}\theta^{t}(1-\theta)^{n-t}.

   Þá fáum við hlutfallið

   .. math::

      \begin{aligned}
      \frac{p(\mathbf x | \theta)}{q( \mathbf t | \theta)}
      &=\frac{\theta^{t}(1-\theta)^{n-t}}{\binom{n}{t}\,\theta^{t}(1-\theta)^{n-t}} \\
      &=\frac{1}{\binom{n}{t}}.
      \end{aligned}

   sem er óháð :math:`\theta` fyrir öll :math:`\mathbf x`. Því er :math:`T(X)=\sum_{i=1}^{n} X_i` nægjanleg lýsistærð fyrir :math:`\theta`.

Í kennslubókinni (dæmi 6.2.4) er á sambærilegan hátt sýnt að ef :math:`X_1 \ldots X_n` er slembiúrtak úr normaldreifingu, er :math:`\sum_{i=1}^n X_i` nægjanleg lýsistærð fyrir :math:`\mu`, ef að :math:`\sigma` er þekkt. Sannreynum það með hermun!

.. admonition:: Reikniæfing 10
   :class: ath

   Látið :math:`X_1, \ldots, X_n` vera slembiúrtak úr Poisson-dreifingu með stika :math:`\lambda`. Sýnið, á sama hátt og í Bernoulli-dæminu hér að ofan, að :math:`T(\mathbf X) = \sum_{i=1}^n X_i` er nægjanleg lýsistærð fyrir :math:`\lambda`. Þið megið nýta ykkur að :math:`T(\mathbf X) \sim \mathrm{Poisson}(n\lambda)`. Sannreynið svo niðurstöðuna með hermun.

Eftirfarandi regla gefur okkur svo góða leið til að finna nægjanlegar lýsistærðir

.. admonition:: Þáttunarregla Neyman Fisher (6.2.6)
   :class: theorem

   Látum :math:`f(\mathbf x | \theta)` vera samþéttifall slembiúrtaks :math:`\mathbf X`. Lýsistærðin :math:`T(\mathbf X)` er nægjanleg fyrir :math:`\theta` þá og því aðeins að til séu föll :math:`g(\mathbf t|\theta)` og :math:`h(\mathbf x)` þannig að

   .. math::  f(\mathbf x | \theta) = g(\mathbf t)h(\mathbf x) 

   fyrir öll :math:`\mathbf x` í útkomurúmi slembiúrtaksins.

Skoðið vel hvað reglan segir. Hérna sjáum við að ef við getum skrifað samþéttifall slembistærðarinnar sem margfeldi tveggja falla, eitt sem er fall af lýsistærðinni og annað sem er óháð :math:`\theta`, þá er lýsistærðin nægjanleg.

.. admonition:: Sönnun
   :class: proof

   Auðvelda áttin, þ.e. að þáttun gefi nægjanleika, fæst beint úr setningu 6.2.2. Gerum ráð fyrir að þátta megi :math:`f(\mathbf x \mid \theta) = g(T(\mathbf x) \mid \theta)\,h(\mathbf x)` og táknum með :math:`q(t \mid \theta)` massa- eða þéttifall lýsistærðarinnar :math:`T(\mathbf X)`. Setjum :math:`H(t) = \sum_{\{\mathbf x\,:\, T(\mathbf x) = t\}} h(\mathbf x)`. Í strjála tilfellinu er þá, þar sem :math:`g(t \mid \theta)` er fasti í summunni þegar :math:`T(\mathbf x) = t`,

   .. math::  q(t \mid \theta) = \sum_{\{\mathbf x\,:\, T(\mathbf x) = t\}} f(\mathbf x \mid \theta) = g(t \mid \theta) \sum_{\{\mathbf x\,:\, T(\mathbf x) = t\}} h(\mathbf x) = g(t \mid \theta)\, H(t). 

   \ Fyrir sérhvert :math:`\mathbf x` með :math:`T(\mathbf x) = t` fæst þá

   .. math::  \frac{f(\mathbf x \mid \theta)}{q(t \mid \theta)} = \frac{g(t \mid \theta)\, h(\mathbf x)}{g(t \mid \theta)\, H(t)} = \frac{h(\mathbf x)}{H(t)}, 

   sem er óháð :math:`\theta`. Samkvæmt setningu 6.2.2 er :math:`T(\mathbf X)` því nægjanleg. Samfellda tilfellið er eins með heildi í stað summu og hina áttina má finna í C&B.

.. admonition:: Dæmi: Röðunarstærðir sem nægjanleg lýsistærð (6.2.5)
   :class: example

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr þéttifalli :math:`f` þar sem við gefum okkur enga sérstaka þekkingu á forminu á :math:`f` (eins og gerist til dæmis í ódreifingarbundinni tölfræði). Sýnum að röðunarstærðirnar :math:`X_{(1)}, \ldots, X_{(n)}` eru nægjanleg lýsistærð.

.. admonition:: Lausn
   :class: solution

   Þar sem slembistærðirnar eru óháðar og einsdreifðar er samþéttifallið

   .. math::  f(\mathbf x) = \prod_{i=1}^n f(x_i) = \prod_{i=1}^n f(x_{(i)}), 

   því margfeldi breytist ekki þó við endurröðum þáttunum. Hægri hliðin er einungis fall af röðunarstærðunum, svo samkvæmt setningu 6.2.2 (eða þáttunarreglu Neyman-Fisher) eru :math:`X_{(1)}, \ldots, X_{(n)}` nægjanleg lýsistærð fyrir :math:`f`.

.. admonition:: Athugasemd
   :class: aths

   Takið vel eftir hvað þetta þýðir. Þegar við segjum að *raðaða mælingin* (röðunarstærðirnar) sé nægjanleg erum við í raun að segja að röðin á mælingunum, þ.e. hver útkoman kom fyrst og hver síðust, beri engar upplýsingar um stikann. Það eina sem skiptir máli eru gildin sjálf, ekki í hvaða röð þau bárust.

   Ástæðan sést beint úr samþéttifallinu: það er margfeldi, :math:`\prod_i f(x_i \mid \theta)`, og margfeldi er samhverft fall af mælingunum. Það tekur því sama gildi hvernig sem við endurröðum :math:`x_1, \ldots, x_n`. Þess vegna töpum við engum upplýsingum um stikann við það að henda niðurröðuninni og halda bara eftir röðuðu gildunum. Þetta er sú gagnaminnkun sem felst í því að fara úr :math:`(X_1, \ldots, X_n)` yfir í :math:`(X_{(1)}, \ldots, X_{(n)})`.

   Utan veldisvísisfjölskyldunnar er þar að auki sjaldgæft að hægt sé að draga gögnin meira saman en niður í röðunarstærðirnar. Fyrir til dæmis Cauchy-dreifinguna, :math:`f(x \mid \theta) = \frac{1}{\pi\left(1 + (x-\theta)^2\right)}`, eru röðunarstærðirnar lágmarksnægjanlega lýsistærðin, þrátt fyrir að dreifingin hafi aðeins einn stika. Þar fæst engin frekari samdráttur en að segja að röðin skipti ekki máli.

.. admonition:: Reikniæfing 11
   :class: ath

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr jafndreifingu :math:`U(0,\theta)`. Sýnið með þáttunarreglunni að stærsta röðunarstærðin :math:`X_{(n)} = \max_i X_i` er nægjanleg lýsistærð fyrir :math:`\theta`. Ábending: skrifið þéttifallið með kennifalli, :math:`f(x \mid \theta) = \frac{1}{\theta} I_{[0,\theta]}(x)`, og takið eftir að :math:`\prod_{i=1}^n I_{[0,\theta]}(x_i) = 1` þá og því aðeins að :math:`x_{(n)} \le \theta` (og öll :math:`x_i \ge 0`). Þessi lýsistærð kemur aftur við sögu þegar við finnum sennileikametla í kafla 7.

.. admonition:: Setning 6.2.10
   :class: theorem

   Látum :math:`X_1,\dots,X_n` vera slembiúrtak með þéttifall :math:`f(\mathbf x |\theta)` sem tilheyrir veldisvísisfjölskyldunni

   .. math::

      f(\mathbf x|\theta)=h(\mathbf x)c(\theta)\exp\left(\sum_{i=1}^{k} w_i(\theta)\, t_i(\mathbf x)\right)

   þar sem :math:`\theta=(\theta_1,\theta_2,\dots,\theta_d)` með :math:`d\le k`.

   Þá gildir að

   .. math::

      T(\mathbf X)=\left(\sum_{j=1}^{n} t_1(X_j),\ \dots,\ \sum_{j=1}^{n} t_k(X_j)\right)

   er nægjanleg lýsistærð fyrir :math:`\theta`.

.. admonition:: Sönnun
   :class: proof

   Þar sem slembistærðirnar eru óháðar gildir að

   .. math::

      f_\theta(x_1,\dots,x_n)=\prod_{j=1}^{n} h(x_j)c(\theta)\exp\!\Bigg\{\sum_{i=1}^{k} w_i(\theta)\, t_i(x_j)\Bigg\}.

   Þetta getum við umritað í

   .. math::

      f_\theta(x_1,\dots,x_n)
      = c(\theta)^{n}\exp\!\Bigg\{\sum_{i=1}^{k} w_i(\theta)\sum_{j=1}^{n} t_i(x_j)\Bigg\} \cdot \prod_{j=1}^{n} h(x_j).

   Fyrri þátturinn er fall af :math:`\theta` og af lýsistærðinni :math:`T(\mathbf X) = \big(\sum_{j=1}^{n} t_1(x_j), \dots, \sum_{j=1}^{n} t_k(x_j)\big)` einni en seinni þátturinn er óháður :math:`\theta`. Þetta er því Neyman-Fisher þáttun, svo :math:`T` er nægjanleg lýsistærð fyrir :math:`\theta`.

Lágmarksnægjanleg lýsistærð
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Þið hafið mögulega tekið eftir því að það er ein lýsistærð sem er alltaf nægjanleg, jú slembiúrtakið sjálft, þ.e.a.s. :math:`\mathbf X`. Það er því oft kostur að finna eins hnitmiðaða lýsistærð og mögulegt er án þess að missa neinar upplýsingar um :math:`\theta`. Þar kemur til hugtakið *lágmarksnægjanleg lýsistærð*

.. admonition:: Lágmarksnægjanleg lýsistærð (6.2.11)
   :class: skilgr

   Nægjanleg lýsistærð :math:`T(\mathbf X)` er kölluð *lágmarksnægjanleg* ef um sérhverja aðra nægjanlega lýsistærð :math:`T'(\mathbf X)` gildir að :math:`T(\mathbf X)` er fall af :math:`T'\mathbf X)`.

Þessi skilgreining er því miður ekki hjálpleg við að finna lágmarksnægjanlegar lýsistærðir þó hún lýsi þeim vel. Annað gildir um næstu setningu sem er ansi gagnleg

.. admonition:: Setning 6.2.13
   :class: theorem

   Látum :math:`f(\mathbf x|\theta)` vera samþéttifall slembiúrtaks :math:`\mathbf X`. Gerum ráð fyrir að til sé fall :math:`T(\mathbf x)` sem er þannig að fyrir sérhverjar tvær útkomur :math:`\mathbf x` og :math:`\mathbf y` sé hlutfallið :math:`\frac{f(\mathbf x|\theta)}{ f(\mathbf y|\theta)}` fasti með tilliti til :math:`\theta` þá og því aðeins að :math:`T(\mathbf x ) = T(\mathbf y )`. Þá er :math:`T(\mathbf x)` lágmarksnægjanleg lýsistærð fyrir :math:`\theta`.

.. admonition:: Reikniæfing 12
   :class: ath

   Notum núna aftur hermun til að sýna að :math:`T(\mathbf X) = |\bar X|` er ekki nægjanleg lýsistærð fyrir normaldreifingu. Gerið ráð fyrir að þið séuð með slembiúrtak :math:`X_1, \ldots, X_n` sem fylgir normaldreifingu með stikann :math:`\mu`. Sýnið með hermunum nokkrar útkomur :math:`\mathbf x` og :math:`\mathbf y` sem eru þannig að :math:`T(\mathbf x)= T(\mathbf y)` en :math:`\frac{f(\mathbf x|\theta)}{ f(\mathbf y|\theta)}` er ekki fasti með tilliti til :math:`\theta`. Þið megið aftur gera ráð fyrir að þið þekkið líkindadreifingu summu normaldreifðra slembistærða.

.. admonition:: Dæmi
   :class: example

   Lágmarksnægjanleg lýsistærð fyrir normaldreift slembiúrtak.

   Látum :math:`X_1,\dots,X_n` vera slembiúrtak úr :math:`N(\mu,\sigma^2)` þar sem bæði :math:`\mu` og :math:`\sigma^2` eru óþekkt.

   Sýnið að :math:`(\bar{X},S^2)` er lágmarksnægjanleg lýsistærð fyrir :math:`(\mu,\sigma^2)`.

.. admonition:: Lausn
   :class: solution

   Látum :math:`x=(x_1,\dots,x_n)` og :math:`y=(y_1,\dots,y_n)` tákna tvær útkomur slembiúrtaksins og látum :math:`(\bar{x},s_x^2)` og :math:`(\bar{y},s_y^2)` vera meðaltal og dreifni úrtakanna :math:`x` og :math:`y`, í sömu röð. Þ.e.

   .. math::

      \bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i,\qquad
      s_x^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2,

   og

   .. math::

      \bar{y}=\frac{1}{n}\sum_{i=1}^{n}y_i,\qquad
      s_y^2=\frac{1}{n-1}\sum_{i=1}^{n}(y_i-\bar{y})^2,

   Nýtum okkur regluna

   .. math::

      \sum_{i=1}^{n}(x_i-\mu)^2=n(\bar{x}-\mu)^2+(n-1)s_x^2,

   þá getum við skrifað samþéttiföllin sem

   .. math::

      f(x|\mu,\sigma^2)=(2\pi\sigma^2)^{-n/2}
      \exp\!\left\{-\frac{n(\bar{x}-\mu)^2+(n-1)s_x^2}{2\sigma^2}\right\},

   og sambærilegt fyrir :math:`f(y|\mu,\sigma^2)`. Þar af leiðandi er hlutfall samþéttifallanna

   .. math::

      \begin{aligned}
      \frac{f(x|\mu,\sigma^2)}{f(y|\mu,\sigma^2)}
      &=\frac{(2\pi\sigma^2)^{-n/2}\exp\!\left\{-\frac{n(\bar{x}-\mu)^2+(n-1)s_x^2}{2\sigma^2}\right\}}
      {(2\pi\sigma^2)^{-n/2}\exp\!\left\{-\frac{n(\bar{y}-\mu)^2+(n-1)s_y^2}{2\sigma^2}\right\}} \\
      &=\exp\!\left\{\frac{-n(\bar{x}^2-\bar{y}^2)+2n\mu(\bar{x}-\bar{y})-(n-1)(s_x^2-s_y^2)}{2\sigma^2}\right\}.
      \end{aligned}

   Þetta hlutfall er fasti sem fall af :math:`\mu` og :math:`\sigma^2` þá og því aðeins að :math:`\bar{x}=\bar{y}` og :math:`s_x^2=s_y^2`. Því gefur setning 6.2.13 að :math:`(\bar{X},S^2)` er lágmarksnægjanleg lýsistærð fyrir :math:`(\mu,\sigma^2)`.

Athugið að lokum að lágmarksnægjanlegar lýsistærðir eru ekki einkvæmt ákvarðaðar þar sem sérhver eintæk vörpum af lágmarksnægjanlegri lýsistærð er sömuleiðis lágmarksnægjanleg lýsistærð.

Hjálparlýsistærð
----------------

Núna ætlum við að lýsistærðir sem eru algjör andstæða við nægjanlegar lýsistærðir, það er *hjálparlýsistærðir*.

.. admonition:: Hjálparlýsistærð (6.2.16)
   :class: skilgr

   Gerum ráð fyrir að við séum með slembiúrtak :math:`\mathbf X` af slembistærðum með þéttifall sem hefur stikann :math:`\theta`.

   *Hjálparlýsistærð* er lýsistærð sem er óháð stikanum :math:`\theta`.

.. admonition:: Reikniæfing 13
   :class: ath

   Gerum ráð fyrir að :math:`X_1` og :math:`X_2` sé slembiúrtak með dreififallið

   .. math::  f(x|\alpha) = \alpha x^{\alpha -1}e^{-x^\alpha} 

   þar sem :math:`x>0` og :math:`\alpha >0`. Sýnið með hermun að :math:`\frac{\log X_1}{\log X_2}` er hjálparlýsistærð.

Þrátt fyrir að hjálparlýsistærðir innihaldi engar upplýsingar um :math:`\theta` geta þær reynst mjög gagnlegar samt sem áður. Það reynist t.d. oft gagnlegt “trix” að skilyrða líkindadreifingu slembiúrtaksins á hjálparlýsistærð til þess að einfalda ályktanir um :math:`\theta`. Þið munuð sjá dæmi um slíkt síðar.

.. admonition:: Dæmi
   :class: example

   Hjálparlýsistærð fyrir hliðrunarfjölskyldur.

   Látum :math:`X_1,\dots,X_n` vera slembiúrtak úr hliðrunarfjölskyldu með stikann :math:`F(x-\theta)`, þar sem :math:`-\infty<\theta<\infty`. Sýnið að spönnin

   .. math::

      R=X_{(n)}-X_{(1)}

   er hjálparlýsistærð fyrir :math:`\theta`.

.. admonition:: Lausn
   :class: solution

   Látum :math:`Z_i` svara til tilviksins þegar :math:`\theta =0` og skrifum :math:`X_i = Z_i + \theta`. Þá fæst

   .. math::

      \begin{aligned}
      F_R(r|\theta)
      &=\mathbb P_\theta(R\le r)\\
      &=\mathbb P_\theta\!\left(\max_i X_i-\min_i X_i\le r\right)\\
      &=\mathbb P_\theta\!\left(\max_i(Z_i+\theta)-\min_i(Z_i+\theta)\le r\right)\\
      &=\mathbb P_\theta\!\left(\max_i Z_i-\min_i Z_i+\theta-\theta\le r\right)\\
      &=\mathbb P\!\left(\max_i Z_i-\min_i Z_i\le r\right).
      \end{aligned}

   síðustu líkurnar eru óháðar :math:`\theta` þar sem líkindadreifing :math:`(Z_1,\dots,Z_n)` er óháð :math:`\theta`.

   Þar af leiðandi er dreififall :math:`R` óháð :math:`\theta` og þar af leiðandi er :math:`R` hjálparlýsistærð fyrir :math:`\theta`.

.. admonition:: Dæmi
   :class: example

   Hjálparlýsistærð fyrir skölunarfjölskyldur.

   Látum :math:`X_1,\dots,X_n` vera slembiúrtak úr skölunarfjölskyldu með þéttifall :math:`F(x/\sigma)`, þar sem :math:`\sigma>0`.

   Þá er sérhver lýsistærð sem er eingöngu fall af hlutföllunum

   .. math::

      \frac{X_1}{X_n},\ \dots,\ \frac{X_{n-1}}{X_n}

   hjálparlýsistærð fyrir :math:`\sigma`.

.. admonition:: Lausn
   :class: solution

   Látum :math:`Z_1,\dots,Z_n` svara til tilviksins þegar :math:`\sigma=1` og skrifum :math:`X_i=\sigma Z_i`. Látum einnig :math:`Y_i=X_i/X_n` fyrir :math:`i=1,\dots,n-1`. Fyrir sérhvert :math:`\mathbf y=(y_1,\dots,y_{n-1})` fæst

   .. math::

      \begin{aligned}
      F_Y(\mathbf y| \sigma)
      &=\mathbb P_\sigma\!\left(\frac{X_1}{X_n}\le y_1,\ \dots,\ \frac{X_{n-1}}{X_n}\le y_{n-1}\right) \\
      &=\mathbb P_\sigma\!\left(\frac{\sigma Z_1}{\sigma Z_n}\le y_1,\ \dots,\ \frac{\sigma Z_{n-1}}{\sigma Z_n}\le y_{n-1}\right) \\
      &=\mathbb P\!\left(\frac{Z_1}{Z_n}\le y_1,\ \dots,\ \frac{Z_{n-1}}{Z_n}\le y_{n-1}\right),
      \end{aligned}

   sem er óháð :math:`\sigma`, þar sem líkindadreifing :math:`(Z_1,\dots,Z_n)` er óháð :math:`\sigma`.

   Þar af leiðandi er :math:`(Y_1,\dots,Y_{n-1})`, sem og sérhver vörpun af þessum hlutföllum, hjálparlýsistærð fyrir :math:`\lambda`.

Fullkomin lýsistærð
-------------------

.. admonition:: Fullkomin lýsistærð (6.2.21)
   :class: skilgr

   Látum :math:`f(t|\theta)` vera fjölskyldu af þéttiföllum fyrir lýsistærð :math:`T(\mathbf x)`. Fjölskylda þéttifallanna kallast *fullkomin* ef :math:`E_\theta g(T) = 0` leiðir af sér að :math:`P_\theta (g(T)=0) = 1` fyrir öll :math:`\theta`. Á sambærilegan hátt segjum við að lýsistærðin :math:`T(\mathbf X)` sé fullkomin.

Takið eftir því að hugtakið fullkomleiki á eingöngu við fjölskyldur af líkindadreifingum - en ekki eina staka líkindadreifingu. Regla Basu tengir svo þrjú mikilvæg hugtök saman: fullkomnar og lágmarksnægjanlegar lýsistærðir og hjálparlýsistærðir.

.. admonition:: Regla Basu (6.2.24)
   :class: theorem

   Ef :math:`T(\mathbf X)` er fullkomin og lágmarksnægjanleg lýsistærð, þá er :math:`T(\mathbf X)` óháð sérhverri hjálparlýsistærð.

Eftir að hafa séð reglu Basu verður eftirfarandi setning einstaklega gagnleg:

.. admonition:: Fullkomin lýsistærð fyrir veldisvísisfjölskylduna (6.2.25)
   :class: theorem

   Látum :math:`X_1,\dots,X_n` vera slembiúrtak úr veldisvísisfjölskyldu með samþéttifall

   .. math::

      f(x\mid\theta)=h(x)\,c(\theta)\exp\!\left\{\sum_{j=1}^{k} w_j(\theta)\, t_j(x)\right\},

   þar sem :math:`\theta=(\theta_1,\theta_2,\dots,\theta_k)`.

   Þá er

   .. math::

      T(X)=\left(\sum_{i=1}^{n} t_1(X_i),\ \sum_{i=1}^{n} t_2(X_i),\ \dots,\ \sum_{i=1}^{n} t_k(X_i)\right)

   fullkomin lýsistærð fyrir :math:`\theta`, svo framarlega sem stikarúmið :math:`\Theta` inniheldur opið mengi :math:`\mathbb{R}^k`.

Þið megið ganga út frá því að síðasta skilyrðið sé uppfyllt ef þið notið þessa setningu :)

.. admonition:: Dæmi
   :class: example

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr veldisdreifingu með stikann :math:`\lambda`. Sýnið að lýsistærðirnar

   .. math:: g(\mathbf X) = \frac{X_n}{X_1 + \cdots + X_n}

   og

   .. math::  T(\mathbf X) = \sum_{i=1}^n X_i 

   eru óháðar.

.. admonition:: Lausn
   :class: solution

   Veldisdreifing er skölunarfjölskylda. Við sáum hér á undan að ef við erum með slembiúrtak úr skölunarfjölskyldu, þá er sérhver vörpun af :math:`\left(\frac{X_1}{X_n},\ \dots,\ \frac{X_{n-1}}{X_n}\right)` er hjálparlýsistærð fyrir :math:`\lambda`, þar með talin :math:`g(\mathbf X) = \frac{X_n}{X_1 + \cdots + X_n}`.

   En veldisdreifingin tilheyrir líka veldisvísisfjölskyldunni (með :math:`t(x) = x`), svo samkvæmt setningu 6.2.25 er

   .. math::  T(\mathbf X) = \sum_{i=1}^n X_i 

   fullkomin lýsistærð fyrir :math:`\lambda`.

   Þá gefur regla Basu að :math:`g(\mathbf X)` og :math:`T(\mathbf X)` eru óháðar slembistærðir.

Athugið að neitun reglu Basu er ekki sönn og sér í lagi eru mörg dæmi um lýsistærðir :math:`T(\mathbf X)` sem eru óháðar hjálparlýsistærð :math:`S(\mathbf X)` en :math:`T(\mathbf X)` er ekki nægjanleg, hvað þá fullkomin og lágmarksnægjanleg.

.. admonition:: Reikniæfing 14
   :class: ath

   Látum :math:`X_1, \ldots, X_n` vera slembiúrtak úr hliðraðri veldisvísidreifingu, þ.e. hún hefur þéttifallið :math:`f(x) = e^{-(x-\lambda)}`. Látum :math:`M` tákna miðgildi úrtaksins. Sýnið með hermun að :math:`\bar X - M` er hjálparlýsistærð, með því að bera saman :math:`\bar X - M` og :math:`\lambda` fyrir ólík gildi á :math:`\lambda`.

   Berið einnig saman :math:`\bar X - M` og :math:`|\bar X|`. Virðast þær vera háðar? Þýðir það þá að :math:`|\bar X|` sé lágmarksnægjanleg lýsistærð?

Að lokum sýnir eftirfarandi regla að við getum sleppt kröfunni um lágmarksnægjanleika í reglu Basu, því sérhver fullkomin lýsistærð er einnig lágmarksnægjanleg lýsistærð svo framarlega sem lágmarksnægjanleg lýsistærð er yfir höfuð til.

.. admonition:: Setning 6.2.28
   :class: theorem

   Ef að lágmarksnægjanleg lýsistærð er til fyrir stika :math:`\theta`, þá er sérhver fullkomin lýsistærð einnig lágmarksnægjanleg lýsistærð fyrir stikann.

Sennileikareglan
----------------

Síðasta umfjöllun sem við ætlum að taka í þessum kafla er um sennileikaregluna en hana hafið þið eflaust notað flest hvort sem þið voruð meðvituð um það eða ekki!

Sennileikafallið
~~~~~~~~~~~~~~~~

Byrjum á að skilgreina *sennileikafallið*

.. admonition:: Sennileikafallið (6.3.1)
   :class: skilgr

   Látum :math:`f(\mathbf x |\theta)` tákna samþéttifall slembiúrtaksins :math:`X_1\ldots, X_n`. Gerum ráð fyrir að við séum með útkomu :math:`\mathbf x`. Þá er fallið

   .. math::  L(\theta | \mathbf x) = f(\mathbf x | \theta) 

   kallað *sennileikafallið*.

Með lauslegra orðalagi getum við orðað hana sem líkurnar á þeim gögnum sem við höfum í höndunum, að gefinni líkindadreifingunni sem þau fylgdu.

.. admonition:: Reikniæfing 15
   :class: ath

   Hermið úrtak af stærð 30 úr staðlaðri normaldreifingu og geymið. Reiknið svo :math:`L(\mu| {\bar{ \mathbf x}})` fyrir :math:`\mu` á bilinu frá :math:`[-2, 2]` og teiknið. Teiknið á sama graf sanna þéttleika :math:`\bar X`. Er þetta sama fallið?

.. _sennileikareglan-1:

Sennileikareglan
~~~~~~~~~~~~~~~~

.. admonition:: Sennileikareglan
   :class: theorem

   Ef :math:`\mathbf x` og :math:`\mathbf y` eru tvær útkomur slembiúrtaks þannig að :math:`L(\theta | \mathbf x)` er í hlutfalli við :math:`L(\theta | \mathbf y)`, þ.e.a.s. að til er stærð :math:`C(\mathbf x, \mathbf y)` þannig að

   .. math::  L(\theta | \mathbf x) = C(\mathbf x, \mathbf y)L(\theta|\mathbf y), \forall \theta 

   þá ætti að draga sömu ályktanir af :math:`\mathbf x` og :math:`\mathbf y`.

Við munum kynnast sennileikareglunni betur í næstu köflum.

Við sleppum svo kafla 6.3.2 og öllum kafla 6.4.
