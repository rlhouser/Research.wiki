## DNS Manipulation

### DNS Manipulation Detection

*  M. Trevisan, I. Drago, M. Mellia, and M. M. Munafo`.  [Automatic Detection of DNS Manipulations](https://iris.polito.it/retrieve/handle/11583/2697987/183374/paper.pdf), 2017 IEEE International Conference on Big Data (Big Data), Dec 2017.

Note: The project has a [GitHub Repository](https://github.com/SmartData-Polito/DNS_manipulation_detection)

* Manos Antonakakis, David Dagon, Xiapu Luo, Roberto Perdisci, Wenke Lee, and Justin Bellmor. [A Centralized Monitoring Infrastructure for Improving DNS Security](https://astrolavos.gatech.edu/articles/centralmonitor.pdf), Recent Advances in Intrusion Detection, 2010.

* D. Dagon, N. Provos, C.P. Lee, and W. Lee. [Corrupted DNS Resolution Paths: The Rise of a Malicious Resolution Authority](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/33426.pdf), NDSS, 2008.

* J. Xue, Y. Liu, P. Chang and J. Xiao. [Design and Implementation of Domain Hijacking Detection System](https://pdfs.semanticscholar.org/9510/7deb723b7580fb54dd07663e801a2a948de8.pdf?_ga=2.62176556.1818423930.1625260501-1913994264.1625260501), MATEC Web of Conferences, 2015.

* Ben Jones,Nick Feamster, Vern Paxson, Nicholas Weaver and Mark Allman. [Detecting DNS Root Manipulation](http://www.icir.org/mallman/pubs/JFP+16/JFP+16.pdf), PAM, 2016.

* Will Scott, Thomas Anderson, Tadayoshi Kohno, and Arvind Krishnamurthy. [Satellite: Joint Analysis of CDNs and Network-Level Interference](https://www.usenix.org/system/files/conference/atc16/atc16_paper-scott.pdf), USENIX Annual Technical Conference, 2016.

* J. Park, A. Khormali, M. Mohaisen, and A. Mohaisen. [Where Are You Taking Me? Behavioral Analysis of Open DNS Resolvers](https://www.cs.ucf.edu/~mohaisen/doc/dsn19a.pdf), International Conference on Dependable Systems and Networks (DSN), 2019.

* Baojun Liu, Chaoyi Lu, Haixin Duan, Ying Liu, Zhou Li, Shuang Hao, and Min Yang. [Who Is Answering My Queries: Understanding and Characterizing Interception of the DNS Resolution Path](https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-liu_0.pdf), USENIX Security 2018.

### Attacks
* Markus Brandt, Tiaxing Dai, Amit Klein, Haya Shulma and Michael Waidner. [Domain Validation++ For MitM-Resilient PKI](https://dl.acm.org/doi/abs/10.1145/3243734.3243790), CCS, 2018.

* Shuai Hao and Yubao Zhang and Haining Wang and Angelos Stavrou. [End-Users Get Maneuvered: Empirical Analysis of Redirection Hijacking in Content Delivery Networks](https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-hao.pdf), USENIX Security, 2018.

### Dangling DNS and Malicious Re-registration

* Daiping Liu, Shuai Hao, and Haining Wang [All Your DNS Records Point to Us](https://shhaos.github.io/papers/ccs16-dares.pdf), CCS 2016.

* Elkana Pariwono, Daiki Chiba, Mitsuaki Akiyama, and Tatsuya Mori. [Don’t Throw Me Away: Threats Caused by the Abandoned Internet Resources Used by Android Apps](https://www.researchgate.net/publication/325480896_Don%27t_throw_me_away_Threats_Caused_by_the_Abandoned_Internet_Resources_Used_by_Android_Apps), ASIACCS 2018.

* Kalafut, Andrew J. and Gupta, Minaxi and Cole, Christopher A. and Chen, Lei and Myers, Nathan E.[An Empirical Study of Orphan DNS Servers in the Internet](https://conferences.sigcomm.org/imc/2010/papers/p308.pdf), IMC, 2010.

* Johann Schlamp, Josef Gustafsson, Matthias Wa ̈hlisch, Thomas Schmidt, and Georg Carle. [The Abandoned Side of the Internet: Hijacking Internet Resources When Domain Names Expire](http://page.mi.fu-berlin.de/waehl/papers/sgwsc-asihir-15.pdf), Traffic Monitoring and Analysis, 2015

* Thomas Vissers, Timothy Barron, Tom Van Goethem, Wouter Joosen, and Nick Nikiforakis. [The Wolf of Name Street: Hijacking Domains Through Their Nameservers](https://www.securitee.org/files/dnshijack_ccs2017.pdf). CCS 2017.


### Defenses

* Venugopalan Ramasubramanian and Emin Gün Sirer. [The Design and Implementation of a Next Generation Name Service for the Internet] (http://www.cs.cornell.edu/people/egs/papers/codons-sigcomm.pdf), SIGCOMM, 2004

* L. Yuan, C. Chen, P. Mohapatra, C. Chuah, and K. Kant. [A Proxy View of Quality of Domain Name Service, Poisoning Attacks and Survival Strategies](https://dl.acm.org/doi/10.1145/2461321.2461324) ACM Transactions on Internet Technology, 2013.

* A. Kalafut and M. Gupta. [Pollution Resilience for DNS Resolvers](https://www.cis.gvsu.edu/~kalafuta/papers/akalafut_icc09.pdf). In 2009 IEEE International Conference on Communications.

### Domain Shadowing

* Daiping Liu, Zhou Li, Kun Du, Haining Wang, Baojun Liu, and Haixin Duan. [Don’t Let One Rotten Apple Spoil the Whole Barrel: Towards Automated Detection of Shadowed Domains.](https://acmccs.github.io/papers/p537-liuA.pdf), ACM SIGSAC Conference on Computer and Communications Security, 2017.

### Measurements

* David Dagon , Manos Antonakakis , Kevin Day , Xiapu Luo , Christopher P. Lee and Wenke Lee. [Recursive DNS Architectures and Vulnerability Implications](https://astrolavos.gatech.edu/articles/recursive_dns_architectures.pdf), NDSS, 2009.

* Nicholas Weaver, Christian Kreibich, and Vern Paxson. [Redirecting DNS for Ads and Profit](https://www.icsi.berkeley.edu/pubs/networking/redirectingdnsforads11.pdf), USENIX Workshop on Free and Open Communications on the Internet, 2011.

* Christian Kreibich, Nicholas Weaver, Boris Nechaev, and Vern Paxson. [Netalyzr: Illuminating the Edge Network] (http://www1.icsi.berkeley.edu/~nweaver/papers/2010-imc-netalyzr.pdf). IMC, 2010.

* Nicholas Weaver , Christian Kreibich , Boris Nechaev and Vern Paxson. [Implications of Netalyzr’s DNS Measurements](http://www.icsi.berkeley.edu/pubs/networking/implicationsofnetalyzrsdns11.pdf), Securing and Trusting Internet Names (SATIN), 2011.