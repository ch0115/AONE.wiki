안녕하세요, 1팀, Milestone 1 발표를 시작하겠습니다.

**Introduce**

고객이 기대하는 것은  Network 상에서 구동하는  Video call / Conference call 기능을 가진 Windows application 이며 특히 제한된 대역폭과 불안정인 Network 환경에서도 안정적이고 고품질의 영상 및 음성 통신을 보장하는 것을 가장중요하게 생각한다는 것을 알게 되었습니다. 

**Requirements**

전체적인 설계방향을 수립하기 위해 Project Description 의 내용을 근거로 Use-case 를 분석하고, User-interface 의 Workflow 를 가정해 보는 방법으로, 구체적인 기능 요구사항을 도출하였고, Design contraint 를 나열하고, 이를 기반으로 설계에 큰  영향을 줄 수 있는 Quality attribute들을 도출하였습니다. 저희가 도출한 Quality attribute들은 다음과 같습니다. 

**Architecture Driver**

저희는 Material 에 언급한 데로, Architecture decision 에 줄수 있는 영향도와, 기술적인 어려움을 고려하여 가장 우선순위를 가져야 할 3가지의 Architecture drive를 도출하게 되었습니다.
(ASR설명)

**Risk Assessment/Experiments**

(ASR과 별도로 도출한 Risk 와 ASR와 Risk 를 해결하기 위한 방법들과 Experiment들에 대한 설명)


**Summay & Project Plan**

이렇게 여러가지 Risk 를 해결하기 위한 선택과 실험, 공부를 근거로 

- Windows Application 이고, 
- 사용자 계정기반으로 Direct call 와 Video conference기능을 제공하며, 
- GStreamer open source를 사용해서 개발 일정을 최적화하며, 
- System을 구성하는 Media server와 Client 간 Video/Audio 전송 STAR TOPOLOGY 를 사용함고 동시에, 네트워크 상황에 따라서 송수신 품질을 다양화함으로서 제한된 대역폭안에서 많은 사용자들의 원활한 Video/Audio call 을 보장하고, 
- Network 에서 발생할 수 있는 Packet drop 이나 Jitter 를 빠르게 판단하고, 이를 대처하여 사용자로 하여금 인지 가능한 Delay 나 Lagging을 최소화하는 

모든 기능을 만족하고 최고의 통화품질을 제공할수 있는 Software를 개발하기 위한 계획을 수립하였습니다. 
개별 팀원들이 소규모 그룹을 이루어 독립적/병렬적으로 실험과 초기 개발을 진행하기 적절한 수준에서 Role을 분배하고 이에 따라서 Module 을 지정하여, 모듈별 개발/검증/통합에 적절한 방법으로 구현 요소를 분리하고 업무를 분배하였습니다. 

(Project Plan 대략설명)