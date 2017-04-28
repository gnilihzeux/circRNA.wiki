# circRNA能否翻译？


## 研究时间轴

> **名词解释**  
> [IRES](http://baike.baidu.com/item/IRES)  指一段序列，能形成发卡结构招募核糖体，从而启动翻译。

  * **1995** [PMID 7536344](https://www.ncbi.nlm.nih.gov/pubmed/?term=7536344)  
  *人工合成*  *IRES*  
  真核circRNA在IRES(internal ribosome entry site)的介导下能够翻译出长的重复多肽。
  * **1998** [PMID: 9740124](https://www.ncbi.nlm.nih.gov/pubmed/?term=9740124)  
  *in vivo* *E.coli* *人工合成*  
  设计的circRNA可以在体内直接翻译出长的重复多肽
  * **1999** [PMID: 10075718](https://www.ncbi.nlm.nih.gov/pubmed/?term=10075718)
  **first possible detection**  
  钠钙交换基因（NCX1）的第二个外显子能转录circRNA：包含正常的起始编码子，新的终止密码子。该环状RNA的线性转录本
  转染进HEK-293能翻译70kDa具有钠钙交换活性的蛋白质——在真正的组织中无法检测到该蛋白，只发现了短了一点的不明显的条带。
  * **2013** [PMID: 23249747](https://www.ncbi.nlm.nih.gov/pubmed/?term=23249747)  
  *ribosome profiling* *IRES*  
  利用ribosome profiling未找到circRNA的IRES
  * **2013** [PMID: 24189219](https://www.ncbi.nlm.nih.gov/pubmed/24189219)  
  *Review* *IRES*  
  RNA结合蛋白影响IRES依赖的翻译启动
  * **2015** [PMID: 25449546](https://www.ncbi.nlm.nih.gov/pubmed/?term=25449546)  
  *人工合成* *IRES*  
  在人类和果蝇细胞中，通过构建单外显子minigene发现**pre-mRNA**能够产生circRNA。侧翼内含子互补能增强环化，
  但不是环化的必要条件。backsplicing是由常规剪切因子和cis元件调控，但形式上却有差异。另外，包含IRES的circRNA成功地翻译出蛋白质，与
  线性mRNA不同，*3'UTR的多聚A或T会抑制circRNA翻译*。
  * **2015** [PMID: 26553571](https://www.ncbi.nlm.nih.gov/pubmed/?term=26553571)  
  *人工合成* *living human cell*  
  利用滚动环扩增（RCA）合成外显子circRNA——**无IRES**、无polyA尾、无5'帽——在兔子的网织红细胞裂解物中翻译出了长的多肽。
  另外，在人类活细胞中也能用RCA有效的得到circRNA的蛋白质产物。
  * **2015** [PMID: 25664725 ](https://www.ncbi.nlm.nih.gov/pubmed/25664725)  
  若成熟的circRNA包含内含子序列，即EIciRNA，那么它可能作为RNA聚合酶II调控宿主表达的正调控子。
  * **2015** [PMID: 25714049](https://www.ncbi.nlm.nih.gov/pubmed/?term=25714049)  
  *polysome profiling*  
  由polysome profiling的小鼠脑、ribosome footprinting的大鼠脑以及海马体的质谱数据，作者发现circRNA的backsplicing junction上有ribosome protection mRNA fraction(RPF)。
  作者结论就是这些脑circRNA无法翻译成多肽。
  * **2016** [PMID: 27725737](https://www.ncbi.nlm.nih.gov/pubmed/?term=27725737)  
  *Database* *IRES* *ORF*  
  [[circRNADb|circRNADb]]预测了IRES以及ORF等信息，并根据序列信息翻译了蛋白质以及预测了相应结构域、磷酸化位点。同时还囊括了46个circRNA对应蛋白质的质谱数据。
  * **2016** [PMID: 27612318](https://www.ncbi.nlm.nih.gov/pubmed/27612318)  
  *Review* *m6A* *eIF3*  
  有限的资料表明circRNA与多聚核糖体不相关，似乎表明circRNA不翻译；然而，circRNA并不需要大的多聚核糖体，只需要一点核糖体就能产生小肽段——病毒circRNA（220nt）能够翻译成16-kDa的蛋白质。
  生信分析发现了几个circRNA包含IRES，表明它们的翻译潜能。5'UTR上的m6A修饰与eIF3互作能介导无帽翻译。
  * **2016** [PMID: 26669964](https://www.ncbi.nlm.nih.gov/pubmed/?term=26669964)  
  *Database* *IRES*  
  [[CircInteractome|CircInteractome]]可以设计backsplicing junction上的引物，并设计siRNA来沉默circRNA，识别潜在的IRES。
  * **2016** [PMID: 27449861](https://www.ncbi.nlm.nih.gov/pubmed/?term=27449861)  
  *Review* *comprehensive*  
  一篇circRNA各个方面都有讨论的综述。介绍了真核生物的翻译起始、延长与终止；讨论了circRNA没有翻译相关的结构并且ribosome profiling无法检测
  到结合位点，同时即使具有预测到的编码区也缺乏保守性，所以circRNA是否翻译还需要进一步探究；收集了一些评估circRNA翻译的实验方法和计算方法。
  * **2017** [PMID: 28281539](https://www.ncbi.nlm.nih.gov/pubmed/?term=28281539)  
  *m6A* *eIF4G2* *YTHDF3* *FTO* *eIF3* **已证实？**  
  m6A修饰能够启动circRNA的翻译，同时能够招募翻译因子eIF4G2和YTHDF3。  
  文章发现了m6A motif在circRNA上富集，并试图逐步地结合生信与实验方法证实m6A能启动翻译。最后发现了几个内源性的circRNA能够翻译出多肽，而这些多肽
  被发现有质谱数据。
  * **2017** [PMID: 28344080](https://www.ncbi.nlm.nih.gov/pubmed/28344080)  
  *circMbl* **已证实？**  
  果蝇大脑，核糖体印记分析表明circRNA能够结合到核糖体上。  
  circMbl的终止密码子处有核糖体结合，并且它所编码的蛋白质能在蛋白质谱中。
  * **2017** [PMID: 28344082](https://www.ncbi.nlm.nih.gov/pubmed/?term=28344082)  
  *circ-ZNF609* **已证实？**
  circ-ZNF609能够翻译并且在肌肉生成过程中发挥功能。
  
  **线索**
  * **1995** [PMID 7497114](https://www.ncbi.nlm.nih.gov/pubmed/?term=7497114)  
  *Review* *ORF*  
  真核生物的ORF可能非常短，而终止密码子的缺失可能使ORF失去意义。  
  * **2007** [PMID: 17439302](https://www.ncbi.nlm.nih.gov/pubmed/?term=17439302)  
  *ORF*
  短的ORF（33nt）编码的多肽能够调控发育，这是一类新的真核基因家族（tarsal-less）。
  * **2009** [PMID: 19213877](https://www.ncbi.nlm.nih.gov/pubmed/19213877)  
  **ribosome profiling** *in vivo*  
  同一段序列多个核糖体位点表明该序列的活性翻译。
  * **2010** [PMID: 19917642](https://www.ncbi.nlm.nih.gov/pubmed/?term=19917642)  
  *tool*
  [IRESite](http://iresite.org/)用来检测IRES的工具
  * **2011** [PMID: 21685081](https://www.ncbi.nlm.nih.gov/pubmed/?term=21685081)  
  *tool*  
  [PhyloCSF](https://github.com/mlin/PhyloCSF/wiki)区分蛋白编码与非编码基因组区域
  * **2013** [PMID: 23810193](https://www.ncbi.nlm.nih.gov/pubmed/23810193)  
  *ribosome poriling*  
  Ribosome profiling方法系统分析了不同种类RNA的核糖体位点结合模式，并开发了ribosome release score(RRS)测度来
  检测序列能否翻译蛋白质。结果显示大部分lncRNA并不编码蛋白质。
  * **2013** [PMID: 23335781](https://www.ncbi.nlm.nih.gov/pubmed/?term=23335781)  
  *tool*  
  [CPAT](https://sourceforge.net/projects/rna-cpat/)RNA编码潜能评估工具。
  * **2014** [PMID: 24705786](https://www.ncbi.nlm.nih.gov/pubmed/?term=24705786)  
  *ribosome printing* *ORF*  
  根据核糖体印记（ribosome printing）识别了斑马鱼与人类数百个小的ORF（< 300nt），随后根据编码保守性模式预测了其他可能的小的ORF。
  * **2015** [PMID: 26593424](https://www.ncbi.nlm.nih.gov/pubmed/?term=26593424)  
  *m6A*  
  5’UTR的m6A能够使mRNA以无帽的方式翻译。
  * **2015** [PMID: 26458103](https://www.ncbi.nlm.nih.gov/pubmed/?term=26458103)  
  *heat shock* *m6A* *YTHDF2* *FTO*  
  m6A对热休克敏感，从而调控蛋白质的翻译。热休克压力能够诱导m6A的reader分子YTHDF2活性，抑制了eraser分子FTO的去甲基化，从而增加了
  5'UTR的m6A，进而促进了无帽翻译启动。
  * **2015** [PMID: 25662225](https://www.ncbi.nlm.nih.gov/pubmed/?term=25662225)  
  *Review*  
  阐释了RNA在体内环化的发生与机制，并总结了体外circRNA产生的方法以及相应的协议。
  * **2016** [PMID: 26673716](https://www.ncbi.nlm.nih.gov/pubmed/26673716)  
  [Pfam](http://pfam.xfam.org)蛋白质家族数据库
  * **2016** [PMID: 26265145](https://www.ncbi.nlm.nih.gov/pubmed/26265145)  
  *tool*  
  提出了方法用于区分蛋白编码与长非编码RNA；探讨lncRNA翻译的生物学意义。
