<사회적 관계의 앙상블로서의 AI as a Ensemble-of-Social-Relation>

연필로 푸는 AI/ML 101 (AI/ML 101 with Pencil)

[대상]

AI/ML에 관심있는 분들

(기본적으로 수학, Computer Science, IT/개발, AI/데이터 분석 등에 익숙하지 않은 분들의 관점에서 세미나 내용과 형식을 조정할 예정입니다.)


[일시]

2월 14일(금), 3월 7일, 3월 14일, 4월 4일(금), 4/30(수), 5/13(화) 오후 3시~4시30분 (총 6회 예정)
(요일/시간 등 참여자들 일정/상황에 따라 조정 가능)

∙        Objectives & Expectations (10m)
∙        Lecture + Discussion (60m)
∙        Contribution/Comment, Wrap-up, Next-step (20m)

(facilitator: 김해리)


[장소]

8층 회의실 C (참여 인원에 따라 변경 가능)


[Contents / Agenda]

Chap.1 유사성과 거리 – 추천 시스템

- 추천 알고리즘의 원리는 무엇일까요? 유사성을 어떻게 계산할 수 있을까요?
- 실제 추천 서비스를 제공하기 위해 어떤 과정이 필요할까요?

1. 유사도 알고리즘 : Euclidean(거리), Cosine(방향), Jaccard(집합), Pearson(통계/상관관계), …
2. MF(Matrix Factorization) : SVD(Singular Value Decomposition), PCA(Principal Component Analysis)
3. Association Analysis(Association Rule, Market Basket Analysis(MBA)), Graph, …
4. Echo-Chamber Effect, Filter Bubble, …

Distance ➝ classification/regression, clustering, …
Similarity ➝ Word2Vec, LLM(Attention), RAG, …
Singular Value, Principal Component ➝ Topic, Concept, Weight(Parameter), latent vector, latent space, …
Graph ➝ Graph NN, ……


Chap 2. 「계산하는 기계와 지능」 – 컴퓨터 아키텍처와 인공지능의 간략한 역사

- 계산하는 기계는 어떻게, 무엇으로 만들 수 있을까요? 최신 컴퓨팅 아키텍처는 무엇일까요?
- 인공지능의 겨울은 왜 반복되는 걸까요? 생각의 논리를 추론(reasoning)하는 것과 뇌의 구조를 모델링하는 방법론은 어떻게 다를까요? 머신러닝 알고리즘으로 어떻게 인공지능을 구현할 수 있을까요?

1. Brief History of Computer Architecture
1) 튜링 머신(1936) : “모든 수학 문제에 대해 참과 거짓을 판단할 수 있는 (자동결정 문제(1928)를 풀 수 있는) 기계는 없다.”
2) 섀넌(Shannon)(1938) : “모든 회로는 일련의 방정식으로 기술된다. 방정식과 명제의 계산법은 일치한다.”(가산기(adder))
3) 폰 노이만 아키텍처(1945) : CPU=ALU(Arithmetic Logic Unit)+Flip-flop(레지스터), 메모리(프로그램, 데이터), I/O, …
4) 주판 → 기계식 계산기 → 통신, 전기 사용 → 전자 공학(진공관 → 트랜지스터) : PC, Internet, GPU, Physical AI, …
5) 무어의 법칙 : 컴퓨터 아키텍처의 한계, 메모리 기반 아키텍처, Quantum Computing, Probabilistic / Thermodynamic Computing, …

2. Brief History of AI
1) 튜링, 「계산하는 기계와 지능(Computing Machinery and Intelligence)」(1950)
2) Making a Mind (Symbolic Logic) vs Modelling a Brain (Connectionism)
① General Problem Solver(1957), Perceptron(1957), AI Golden Years(1960s), XOR problem, MLP(1969) / Commonsense Knowledge Problem, 1st AI-Winter(1974-1980)
② AI Boom(1980s), Expert System, Back Propagation(1985), RNN(1982), CNN(1989), / Local Minima, Vanishing Gradient, 2nd AI-Winter(1987-1993)
③ Deep Blue(1997), Watson(2011), The Era of Deep Learning(2010s), AlexNet(2012), Alpha Go(2016), Attention/Transformer(2017), GPT(2018), BERT(2020), Chat-GPT(2022), …
3) 주요 AI/ML Algorithms : 규칙 기반(Rule-based) / 지도학습(supervised) / 비지도학습(Unsupervised) / 강화학습(Reinforcement Learning) / 인공생명(Artificial Life) | Analytic(분석) AI / Generative(생성) AI, …
(ex. Eliza, 쉐이키(Shakey), CYC / Decision Tree, Ensemble : Bagging(Random Forests), Boosting(XGBoost, Light GBM) / SVM(Support Vector Machine) / Naïve Bayesian / Extreme Value Theory(EVT), Generalized Pareto Distribution(GPD), …)


Chap.3 미분의 쓸모 – 신경망의 역전파

- 앞에서 살펴본 컴퓨터의 논리 연산(AND, OR, NOT, XOR)을 신경망으로 어떻게 구현할 수 있을까요?
- 차이와 변화(미분)를 이용해서 신경망을 학습(가중치 업데이트)하는 원리는 무엇일까요?
- 딥 러닝의 응용 분야와 한계는 무엇일까요?

1. Perceptron(1957), XOR problem, Multi-Layer Perceptron(1969)
2. 미분의 쓸모 : Back Propagation(1985), Gradient Descent, Chain Rule, …
3. Deep Learning : Vision(CNN, Auto Encoder, GAN), NLP(TF-iDF, BM25, Word2vec, RNN, LSTM, GRU, seq2seq, ...)
4. Local minima, Vanishing Gradients, Adversarial attack, …
5. Diffusion Model


Chap.4 진동과 안정 사이의 딜레마 – 강화학습과 인공생명

- 오늘 점심은 무엇을 드셨나요? 평소 자주 먹는 메뉴였나요? 아니면 새로운 맛집을 찾으셨나요? 강화학습은 어떻게 보상(Reward)에 따라 정책(Policy)을 업데이트하는 걸까요? 진동과 안정 사이의 딜레마(Exploration-Exploitation Dilemma) 등을 해결하기 위해 어떤 방법을 사용하면 좋을까요?
- 정보 처리 관점에서 물질성과 Bottom-up 방식을 중요시하는 인공생명의 방법론은 무엇일까요?

1. 강화학습(Reinforcement Learning)
1) 동적 프로그래밍(Dynamic Programming), 벨만의 최적화 원리(Bellman Optimality Principle), 마코프 결정 과정(Markov Decision Process)
2) Agent, Environment, State, Action, Reward
3) Policy Iteration : Policy Gradient, … / Value Iteration : Sarsa, Q-Learning, …
4) Exploration-Exploitation Dilemma(진동과 안정 사이의 딜레마)
5) CIRL(Cooperative Inverse Reinforcement Learning), POET(Paired Open-Ended Trailblazer), …

2. 인공생명(Artificial Life)
1) Brief History of Artificial Life : 신화 이야기, 고대의 디즈니랜드, 중세의 시계 태엽 장치, 근대의 자동기계, 현대의 오토마타와 사이버네틱스
2) 세포 자동자(Cellular Automata)와 인공생명 : Self-reproduction Automaton, Universal Constructor, Game of Life, Rule 30, Langton’s Loop, Boids, L-systems, Caenorhabditis elegans, Fruit Fly, …
3) ASAL(Automated Search for Artificial Life) with Foundation Models, …


Chap.5 You’re All I Need? – LLM과 Gen AI

- 2010년대, 또 다시 인공지능의 붐이 시작된 계기는 무엇이었을까요? 대용량 언어 모델(LLM) 기반의 Gen AI(생성 AI)는 어떻게 학습(training)하고 추론(inference)하는 걸까요?
- LLM/Gen AI의 최신 트렌드와 한계 및 대안은 무엇일까요?

1. Google, 「Transformer : Attention Is All You Need」(2017), BERT(2018), GPT-3(2020) : Transfer Learning(Pre-training, Fine Tuning), Self-attention, Encoding, Few-shot Learning
2. GPT-3.5, ChatGPT(2022) : RLHF = Supervised Fine-Tuning(SFT) + Reward Model(RM) + Proximal Policy Optimization(PPO)
3. 학습(Training)과 추론(Inference) : 모델의 개발과 배포, GPU Optimization, CUDA, NCCL, 양자화(Quantization), GPU Parallelism / Virtualization, …
4. Foundation Model + Customization : PEFT(Parameter-Efficient Fine-Tuning), RAG(Retrieval-Augmented Generation), MOE(Mixture of Exports), LLM Agents, …
5. 한계/리스크 : 이루다(AI 윤리: 데이터 편향, 혐오 발언, 성희롱, 개인 정보 유출), 환각(Hallucination), 불쾌한 골짜기, Slop, ROI, 스케일링 법칙의 한계, 학습 데이터 고갈, 모델 붕괴, 지속 가능성, …
6. 최신 트렌드 : 오픈 소스(Llama, Deepseek), 합성 데이터(Synthetic Data), TTC(Test-Time Computation), Post-training, 추론(Reasoning) 최적화, Agentic AI, MCP, A2A, 물리적 세계의 이해(JEPA), 공간 지능(Spatial Intelligence), Physical AI, the Era of Experience, …


Chap.6 “Winter is coming?” – 인프라와 데이터, 책임 있는(Responsible) AI

- 인공지능의 물질적 토대가 되는 인프라(Compute, 스토리지, 네트워크)와 데이터 파이프라인은 어떻게 발전해 왔을까요?
- 실제 인공지능 서비스를 개발하고 운영하기 위해 필요한 요소들은 무엇이 있을까요?
- 지속가능하고 투명한 디지털/AI 생태계를 만들기 위해 어떤 고민과 실천이 필요할까요?

1. 네트워크 : 통신의 기초, 엔트로피와 정보 이론(Information Theory), OSI 7 Layer, Internet, Mobile(6G), …
2. 데이터 파이프라인
1) DIKW : Data, Information, Knowledge, Wisdom
2) 데이터 관리 : 파일 시스템, 스토리지, DBMS, …
3) 데이터 시스템 아키텍처 : 빅데이터, Batch / Stream(real-time) Processing, Lambda(λ) Architecture, Data Warehouse, Data Lake, Lakehouse, LakeDB, Data Fabric, Data Product Marketplace, … 
4) AI Lifecycle, AI Stack : DevOps, CI/CD, MSA, Agile, ML/LLMOps(인프라, 데이터 플랫폼, 알고리즘(모델), 어플리케이션(서비스)), …
5) 데이터 센터 : ITSM, 메인프레임, 클라우드, Edge Computing(On-Device AI), 모빌리티, Robot, Digital Twins, Smart City, Meta-verse, Atlas of AI, …
3. 책임 있는(Responsible) AI : AI 정책 및 규제, 디지털 생태학(Digital Ecology), AI singularity or 3rd AI-Winter?


