## 第一章：circRNA的历史

> 该文有很大一部分是参考[http:\/\/mt.sohu.com\/20160412\/n443931578.shtml](http://mt.sohu.com/20160412/n443931578.shtml)
> 未经过仔细考证是不是这个时间顺序，对于生命的长河，这些都显得微不足道了……

现在circRNA的研究进行得如火如荼，就像当年发现miRNA一样让人兴奋，主要原因可能是由于与其他RNA分子不同——它是环状的，另外它比线性RNA分子半衰期更长——似乎更可能作为biomarker。

其实circRNA的历史比miRNA的（Lee, et.al.<sup id= "a1">[1](#myfootnote1)</sup>1993年在线虫中发现了第一个miRNA）具有更长远的历史。

---

* **1971年**瑞典学者Theodor Otto Diener在患有纺锤块茎病的马铃薯中发现了第一个具有环状结构的RNA分子**类病毒（viroid\)**<sup id= "a2">[2](#myfootnote2)</sup>。
  而在1976年两次诺奖得主Sanger进一步检测了类病毒的分子结构<sup id= "a3">[3](#myfootnote3)</sup>。

* **1979年**洛克菲勒大学的Hsu和Coca-Prados在显微镜下观测到**真核细胞**的细胞质中包含circRNA<sup id= "a4">[4](#myfootnote4)</sup>。

<p align="center">
  <img src="https://github.com/gnilihzeux/circRNA/blob/master/wiki_images/circRNA_history1.jpg" title="picture1"/>
  <a>1979, Hsu and Coca-Prados</a>
</p>

* **1991年**Nigro，et.al.在Cell上发表了文章《Scrambled exons》，描述了几个肿瘤抑制基因的异常转录本——由外显子构成，没有多聚腺苷，表达低，在**人类和啮齿类**的**癌细胞**和正常细胞的细胞质中存在<sup id= "a10">[10](#myfootnote10)</sup>。

* **1993年**Cocquerelle, et.al.在人类细胞中发现了由back-spliced外显子构成的转录本ets-1——它在细胞质中稳定存在——作者认为这是已知的**第一个**被确认来自核内pre-mRNA的环状转录本<sup id= "a11">[11](#myfootnote11)</sup>。另外，Capel, et.al.在成年**小鼠**精子中发现了精子决定基因Sry具有环状的转录本<sup id= "a5">[5](#myfootnote5)</sup>。

* **2006年**在**果蝇**中发现了来自muscleblind基因的未知环状转录本<sup id= "a6">[6](#myfootnote6)</sup>。


---

但零星的circRNA发现并为引起人们对转录组中的这种环状分子的热情，而且人们对基因组的认识还仅仅停留在可变剪切的线性模型，对于难以比对到参考基因组的reads大都认为是垃圾——当然，更严谨的研究者却从中挖掘出了疾病研究重要的宝藏，例如融合基因——与多种癌症的发生发展密切相关。而且，让人佩服的是，有研究者在发现环状RNA后很快就想到了[融合circRNA](f-circRNA.md)<sup id= "a7">[7](#myfootnote7)</sup>,当然这都是后话了。

其实人们开始重视起circRNA是在2013年：Memczak等人在Nature发表的文章表明circRNA在多个物种中广泛存在并且具有保守性，同时验证了CDR1as与miR-7的互作<sup id= "a8">[8](#myfootnote8)</sup>——一石激起千层浪，circRNA迅速地成为了科研的一颗闪亮的新星……

<p align="center">
  <img src="https://github.com/gnilihzeux/circRNA/blob/master/wiki_images/circRNA_history2.png"/>
  <a>    截止2017.4.21</a>
</p>

实际上利用**RNA-seq**数据大规模在人类中识别circRNA的首家是斯坦福癌症研究所的Salzman,在2012年在多种细胞中发现数百个人类基因中包含circRNA<sup id= "a9">[9](#myfootnote9)</sup>。作者在发表时还发生了让人遗憾的故事：作者发现如此多的circRNA在人类细胞中出现，当然异常兴奋，自信满满地将文章投给了Nature，本以为这份喜悦的心情Nature的编辑也能体会到；但遗憾的是，编辑丝毫没有为这份热情所感动，没有认可作者发现的circRNA；作者当然很不爽，这么好的发现怎么能被浪费了呢，于是将文章又投给了另外的权威，但似乎编辑们都体会不到circRNA的魅力，给作者浇了一通冷水；无奈和气愤，作者最后直接投给了PLOS ONE。（原始资料找不到了，这里似乎黑了一把PLOS ONE，醉过~）

**参考文献**

<a name="myfootnote1">1</a> Lee R C, Feinbaum R L, Ambros V. The C. elegans heterochronic gene lin-4 encodes small RNAs with antisense complementarity to lin-14\[J\].Cell, 1993, 75\(5\): 843-854.[↩](#a1)

<a name="myfootnote2">2</a> Diener T O. Potato spindle tuber “virus”: IV. A replicating, low molecular weight RNA\[J\]. Virology, 1971, 45\(2\): 411-428.[↩](#a2)

<a name="myfootnote3">3</a> Sanger H L, Klotz G, Riesner D, et al. Viroids are single-stranded covalently closed circular RNA molecules existing as highly base-paired rod-like structures\[J\]. Proceedings of the National Academy of Sciences, 1976, 73\(11\): 3852-3856.[↩](#a3)

<a name="myfootnote4">4</a> Hsu M T, Coca-Prados M. Electron microscopic evidence for the circular form of RNA in the cytoplasm of eukaryotic cells\[J\]. 1979.[↩](#a4)

<a name="myfootnote5">5</a> Capel B, Swain A, Nicolis S, et al. Circular transcripts of the testis-determining gene Sry in adult mouse testis\[J\]. Cell, 1993, 73\(5\): 1019-1030.[↩](#a5)

<a name="myfootnote6">6</a> Houseley J M, Garcia-Casado Z, Pascual M, et al. Noncanonical RNAs from transcripts of the Drosophila muscleblind gene\[J\]. Journal of Heredity, 2006, 97\(3\): 253-260.[↩](#a6)

<a name="myfootnote7">7</a> Guarnerio J, Bezzi M, Jeong J C, et al. Oncogenic Role of Fusion-circRNAs Derived from Cancer-Associated Chromosomal Translocations\[J\]. Cell, 2016, 165\(2\): 289-302.[↩](#a7)

<a name="myfootnote8">8</a> Memczak S, Jens M, Elefsinioti A, et al. Circular RNAs are a large class of animal RNAs with regulatory potency\[J\]. Nature, 2013, 495\(7441\): 333-338.[↩](#a8)

<a name="myfootnote9">9</a> Salzman J, Gawad C, Wang P L, et al. Circular RNAs are the predominant transcript isoform from hundreds of human genes in diverse cell types\[J\]. PloS one, 2012, 7\(2\): e30733.[↩](#a9)

<a name="myfootnote10">10</a> Nigro J M, Cho K R, Fearon E R, et al. Scrambled exons\[J\]. Cell, 1991, 64\(3\): 607-613.[↩](#a10)

<a name="myfootnote11">11</a> Cocquerelle C, Mascrez B, Hetuin D, et al. Mis-splicing yields circular RNA molecules\[J\]. The FASEB Journal, 1993, 7\(1\): 155-160.[↩](#a11)