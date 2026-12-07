---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---
<!-- > ![image](/images/img2.jpg) -->
> <img src="/images/img2.jpg" alt="me" width="50%">
# Dong-Hwan Kim
* Birth : 1996.03.12
* E-mail : hwan6615@gmail.com
* E-mail : hwan6615@koreatech.ac.kr
* Site
	* Lab : [https://sites.google.com/view/dice-lab](https://sites.google.com/view/dice-lab)
	* Blog : [https://hwan6615.github.io/](https://hwan6615.github.io/)
	* GitHub : [https://github.com/hwan6615](https://github.com/hwan6615)
	* LinkedIn : [https://www.linkedin.com/in/kdh0312/](https://www.linkedin.com/in/kdh0312/)

# Education
* 2016.02 ~ 2022.02
	* B.S Course / Computer Science & Engineering / KOREATECH University

* 2022.02 ~ 2025.08
	* M.S Course / Computer Science & Engineering / KOREATECH University

# Research Interests
* Natural Language Processing
	* Text Classification
	* Question Generation
	* Question Answering
	* Text-only Image Captioning
	* Large Language Model
	* Vision-Language Model
	* Text-to-Image Generation
	* OCR & Document AI
	* Multimodal Evaluation
	* Machine Translation
	* Sentiment Analysis
	* Named Entity Recognition
	* Text Summarization
	* Information Retrieval
		* Knowledge Graph & Ontology
	* Text Generation
	* Intent Classification
	* Intent Induction
	* Dialogue System
* Computer Vision
	* 2D Object Detection
	* Image Classification

# Publication Papers
* 김기백, 임상훈, 조성웅, **김동환**, 오흥선. (2021-06-23). 사전학습 언어 모델 기반 텍스트 분류에서 지식 뉴런 분석. 한국정보과학회 학술발표논문집, 제주.

* Im, S., Kim, G., Oh, H. S., Jo, S., & **Kim, D. H**. (2023, June). Hierarchical text classification as sub-hierarchy sequence generation. In _Proceedings of the AAAI Conference on Artificial Intelligence_ (Vol. 37, No. 11, pp. 12933-12941).

* Kim Kyung Min, **Dong Hwan Kim**, Seongung Jo, Heung-Seon Oh, and Myeong-Ha Hwang. 2023. TAGS: Text Augmentation with Generation and Selection. _KIPS Transactions on Software and Data Engineering_, 12, 10, (2023), 455-460. DOI: https://doi.org/10.3745/KTSDE.2023.12.10.455.

# Master Thesis
* Rethinking Text-Only Image Captioning: A Text-Level Noise Approach to Contextual Understanding
	* 한국기술교육대학교 석사 학위논문, 2025.08.28
	* [link](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=8d85ff1c45eceb6affe0bdc3ef48d419&keyword=Rethinking%20Text-Only%20Image%20Captioning:%20A%20Text-Level%20Noise%20Approach%20to%20Contextual%20Understanding)

# Awards
* [국립국어원 인공지능 언어능력 평가 2위](https://kli.korean.go.kr/corpus/task/taskList.do?taskId=1&clCd=END_TASK&subMenuId=sub01), 국립국어원장상 수상, 2021
![image](/images/Private 순위표.png)
* BioASQ Task 11b Phase B Yes/No 공동 1위
(2023, BioASQ Task 11b Phase B: Biomedical Semantic QA, Yes/No 공동 1위) 

# Experiences
* Work Experiences
	* (2026) Typography 특화 이미지 생성 모델 개발을 위한 데이터셋 구축, 벤치마크, 평가 파이프라인 설계
		* (2026.03.03 – 2026.08.28), 네이버클라우드 Foundation Model ML Engineer 체험형 인턴
		* Pretraining/finetuning 데이터셋 구축부터 벤치마크 선정/구축 및 평가까지 학습을 제외한 전 과정 주도
		* 공식 Korean PP-OCRv5 recognizer finetuning (validation exact 32.98% → 69.15%, natural holdout exact 46.51% → 76.74%)
		* Qwen3-VL 기반 reward를 Flow-GRPO 강화학습 진단 훈련에 연결해 검증, 반복 출력으로 인한 reward 왜곡 실패 사례 진단 및 재현 가능한 평가 정책 설계
		* vLLM 기반 추론 최적화 (온보딩 워크숍, V100 8장: 이미지 1만 건대 캡셔닝 파이프라인 처리량 13.63 → 29.24 samples/sec, vLLM 적용/배치 설정/출력 길이 제한/단계 분리를 함께 적용한 결과)
		* 사내 H100 GPU 서버(Kubernetes 클러스터) 환경에서 k9s로 워크로드 관리하며 벤치마크 평가 수행

	* (2025) MLLM을 활용한 소셜 미디어 이미지 참여도 스코어링 모델 개발
		* (2025.09.01 – 2025.10.24), 네이버 AI Machine Learning Engineer 체험형 인턴
		* Aesthetic quality/user preference를 분리한 structured prompt 설계, 중복 제거/stratified sampling 기반 평가셋 구성
		* 정답 데이터 부재 환경에서 pairwise LLM-as-Judge 평가 프레임워크 직접 설계
		* Python 기반 multithreading/mini-batch 배치 스코어링 클라이언트 구현

* Projects
	* (2026.12) 취업 지원 현황을 자연어로 관리하는 MCP 서버 개발과 도구 선택 평가, 개인 프로젝트 [GitHub](https://github.com/hwan6615/job-tracker-mcp), [블로그](https://hwan6615.github.io/posts/job-tracker-mcp/)
		* Python/SQLite로 도구 15개 구현 (단계별 통과율, 공고 URL 가져오기, OneNote 읽기 전용 연동, 토큰 인증 원격 모드), GitHub Actions CI (Linux/Windows, Python 3.10~3.13)
		* 도구 설명이 모델을 제대로 움직이는지 재는 평가 하네스 구축: 41문항 중 38문항 통과 (claude-haiku-5-5, Claude Code 경유, 첫 호출만 채점)
	* (2026.11 – 2026.12) LLM Wiki와 지식 그래프(RDF/SPARQL)를 함께 쓰는 논문 검색 시스템 개발과 위키만/일반 RAG와의 비교 평가, 개인 프로젝트 [GitHub](https://github.com/hwan6615/ontology-llm-wiki), [블로그](https://hwan6615.github.io/posts/llm-wiki-knowledge-graph/)
		* video retrieval 논문 33편에서 모델이 추출한 사실을 코드가 원문 표와 대조해 RDF 그래프와 위키를 자동 구축, SPARQL 조회 결과에 근거(논문/표 번호)를 붙여 답변 (로컬 Ollama qwen3.5:9b)
		* 조건을 가린 LLM 판정자(원문 인용을 코드가 검증)로 평가: 정밀도 0.98 (위키만 0.81, 일반 RAG 0.76), 위키만과의 재현율 차이는 구간이 0을 포함해 확인하지 못함
	* (2026.02) AI Tech Blog Team: 장기 기억(Memory)을 탑재한 자가 발전형 Multi-Agent 시스템 [v2.0 고도화](https://github.com/hwan6615/Multi-Agent-Tech-Blog-Automation)
	* (2026.02) Salesforce xLAM 기반 Self-Correcting Agentic RAG 시스템 개발 [v1.0](https://github.com/hwan6615/RAG-Agent-Demo/tree/v1-basic)
	  - (2026.02) v2.0 고도화: Hybrid Retrieval(BM25+Vector), Self-Correction, 실시간 검색 연동 [v2.0](https://github.com/hwan6615/RAG-Agent-Demo)
	* (2026.02) KMMLU 기반 한국어 법률 질의응답 RAG Agent System 개발 (Hybrid Search, FastAPI 비동기 서빙)
	* (2024.09 – 2025.04) Rethinking Text-Only Image Captioning: A Text-Level Noise Approach to Contextual Understanding, 석사 학위논문
	* (2023.04 – 2023.11) Analysis of Question-wise instruction and Option-wise reasoning in Biomedical QA, 개인연구
	* (2022.06 – 2023.05) 사전 학습 언어모델 기반 질의응답 데이터 셋 생성모델 개발, 전력연구원
	* (2022.06 – 2022.10) Open Intent Discovery and Style-based Generation with Tracked Masking for Intent Induction in Task-oriented Dialog Systems, 개인연구
	* (2021.03 – 2021.09) 감정대화 챗봇, 학부 졸업작품

* AI Challenges
	* (2023) Dialog System Technology Challenge(DSTC 11)
		* Track 2 - Intent Induction from Conversations for Task-Oriented Dialogue(AWS AI)
	* (2023) BioASQ Task 11b Phase B: Biomedical Semantic QA (Yes/No 공동 1위) 
		* Test batch 3, 4 Exact Answers 부문 참가 
	* (2022) 관광데이터 AI 경진대회(7/290 teams), 한국관광공사
	* (2021) BioASQ Task Synergy 10(Task Synergy–version 1), EU, NLM(National Library of Medicine), Google 
	* (2021) 국립국어원 인공지능 언어능력 평가(금상, 국어원장상, 최종 2위), 국립국어원
	* (2021) 월간 데이콘 뉴스 토픽 분류 AI 경진대회, 데이콘
	* (2021) 인공지능 온라인 경진대회(노년층 대상 감성 분류 모델, 6/21 teams), 과학기술정보통신부, 정보통신기획평가원(IITP)
	* (2021) 동서발전 태양관 발전량 예측 AI 경진대회, 한국동서발전㈜
	* (2021) AI Grand Challenge 5차대회 1단계, 과학기술정보통신부, 정보통신기획평가원(IITP)
	* (2020) MZ 인공지능 해커톤 대회(AI 장치용 SST를 위한 의도 분류), 한국정보화진흥원
	* (2020) 한국어 문서 생성요약 AI 경진대회, Bflysoft, 고려대학교 DSBA연구실
	* (2020) 한국어 문서 추출요약 AI 경진대회, Bflysoft, 고려대학교 DSBA연구실
	* (2020) 인공지능 문제해결 경진대회
		1. 민원 분류 모델(육군)
		2. 실시간 댓글 분류 모델(SBS)
	* (2020) 산업제어시스템 보안위협 탐지 AI 경진대회, 국가정보원, 국가보안기술연구소, 한국정보보호학회
	



# Studys
* [CS231N](https://cs231n.stanford.edu/): CNNs for Visual Recognition
* [CS224N](https://web.stanford.edu/class/cs224n/): NLP with Deep Learning
* [CS294-158-SP20](https://sites.google.com/view/berkeley-cs294-158-sp20/home) : Deep Unsupervised Learning
* [CS109](https://web.stanford.edu/class/cs109/) : Probability for Computer Scientists

# Skills
* Frameworks & Libraries:
	* DL/NLP: Pytorch, Huggingface Transformers, Scikit-learn, Pandas, Numpy
	* LLM/Agent: LangGraph, LangChain, LangSmith, OpenAI API, Tavily API, Dify, Ollama, MCP (Model Context Protocol)
	* Web/App: FastAPI, Streamlit, Bruno
* Languages: Python
* Databases & Retrieval: FAISS, Rank_BM25, MinIO, rdflib (RDF/SPARQL), pyshacl
* Research Areas: LLM/MLLM, RAG (Retrieval-Augmented Generation), Hybrid Retrieval, Agentic Workflow, Multi-Agent Systems, Long-term Memory, Function Calling, NLP, Prompt Engineering, LLM Ops, Knowledge Graph, LLM Wiki
* ML/CV Data & Eval Ops: VLM/OCR Pipeline, Typography T2I Data Curation, WebDataset, vLLM Serving, Object Storage, Benchmark Automation
* Tools: Linux, Docker, Docker Compose, Kubernetes (k9s), Git, uv
* Server: A6000, Titan, H100
<!-- > Add Markdown syntax content to file `_tabs/about.md`{: .filepath } and it will show up on this page.
{: .prompt-tip } -->