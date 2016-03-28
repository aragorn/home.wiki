수억건 이상의 문서 집합에서 유사 문서를 찾아 고유한 중복ID를 할당하는 시스템을 어떻게 구현할 것인지 살펴본다.

### 배경

뉴스, 블로그, 웹문서, 이미지, 쇼핑상품 등을 대상으로 하는 검색서비스를 구현할 때, 수억건 이상의 다수 문서를 검색엔진에 색인하여 서비스를 제공하게 된다. 다수의 데이터를 색인하는 경우, 실질적으로 동일한 문서 또는 유사한 문서가 다수 존재하게 되며, 이러한 중복 문서들은 검색결과의 품질을 떨어뜨리는 원인이 된다. 동시에 문서의 중복을 빠르고 정확하게 판별하는 전처리 시스템을 갖추게 되면, 중복된 문서의 정보를 이용해 주요 랭킹 요소로 사용할 수 있다.

### 문서 단위로 유사 중복을 판별하는 방법

텍스트로 구성된 문서에서 유사 중복을 판별하는 방법으로 여러가지가 알고리즘이 있다.

* Longest Common Subsequence - Lian’en Huang et al, 2008, "Achieving both High Precision and High Recall in Near-duplicate Detection" (http://sewm.pku.edu.cn/TianwangLiterature/2008/2008-CIKM-Achieving%20both%20high%20precision%20and%20high%20recall%20in%20near-duplicate%20detection.pdf)
* Moses S. Charikar, "Similarity Estimation Techniques from Rounding Algorithms", In proceedings of the 34th Annual ACM Symposium on Theory of Computing, pp. 380-388, 2002 (http://www.cs.princeton.edu/courses/archive/spr04/cos598B/bib/CharikarEstim.pdf)
* Gurmeet Singh, Manku; Das Sarma, Anish (2007), "Detecting near-duplicates for web crawling", Proceedings of the 16th international conference on World Wide Web. ACM,. (http://www.wwwconference.org/www2007/papers/paper215.pdf)
* Detecting Near-Duplicates for Web Crawling (http://infolab.stanford.edu/~manku/papers/07www-duplicates.ppt‎)
* Tanguy Urvoy, Emmanuel Chauveau, Pascal Filoche, Thomas Lavergne, "Tracking Web spam with HTML style similarities", ACM Transactions on the Web (TWEB), v.2 n.1, pp.1-28, February 2008 (http://oniros.org/papers/urvoy2008acmtweb.pdf)
* Bingfeng Pi, Shunkai Fu, Weilei Wang , and Song Han, "SimHash-based Effective and Efficient Detecting of Near-Duplicate Short Messages", Proceedings of the Second Symposium International Computer Science and Computational Technology(ISCSCT ’09) Huangshan, P. R. China, pp.020-025, 26-28,Dec. 2009
(http://www.academypublisher.com/proc/iscsct09/papers/iscsct09p20.pdf)
* Chuan Xiao , Wei Wang , Xuemin Lin , Jeffrey Xu Yu , Guoren Wang, "Efficient similarity joins for near-duplicate detection", ACM Transactions on Database Systems (TODS), v.36 n.3, pp.1-41, August 2011
(http://www.cse.unsw.edu.au/~lxue/WWW08.pdf)
* Bayardo, R. J., Ma, Y., & Srikant, R. (2007), "Scaling up all pairs similarity search", In Proceedings of the 16th international conference on World Wide Web (WWW ’07), pp. 131–140, New York, NY. ACM.
(http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.102.2601&rep=rep1&type=pdf)

