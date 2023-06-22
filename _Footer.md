Milestone - 1

**안녕하세요, 1팀 A-ONE팀 발표 시작하겠습니다.**
**우선 이번 Milestone 1의 산출물인 Project plan, Architectural drivers, Risks assessment and planned experiments, Architectural approaches에 대해서 순서대로 설명드리겠습니다.**

Project plan
 - We will see if the design is sound enough to guide construction.
	우리는 설계가 건설을 안내하기에 충분히 건전한지 볼 것입니다.
 - We will evaluate when the team will be able to determine how well the design supports the architectural drivers (based on the planned activities).
	계획된 활동을 기반으로 설계가 아키텍처 드라이버를 얼마나 잘 지원하는지 팀이 결정할 수 있는 시기를 평가합니다.
 - The plan should describe the overall architecture, the division of roles, the specific tasks planned, and the associated milestones.
	계획에는 전체 아키텍처, 역할 분할, 계획된 특정 작업 및 관련 이정표가 설명되어야 합니다.

**우선 Project plan 입니다.**
**우선 설계/구현이 필요한 영역을 이와 같이 구분하였습니다.**
**이를 기반으로 아래와 같이 각 팀원에 할당하였습니다.**
**롤의 할당은 프로젝트를 진행하며 유기적으로 변경될 수 있습니다.**
**이번 SW Architecture 5주 과정을 위한 기본적인 스케쥴은 다음과 같습니다.**
**주차별로 구현/실험 일정을 작성하였으며 이 스케쥴을 기반으로 프로젝트를 진행할 것입니다.**


Architectural drivers
 - Are the QA requirements “actionable”? In other words, are they expressed in such a way that the team will be able to determine if a given design supports these drivers or not?
	QA 요구 사항이 "실행 가능"합니까? 즉, 주어진 설계가 이러한 드라이버를 지원하는지 여부를 팀에서 결정할 수 있는 방식으로 표현됩니까?
 - Do the drivers seem to relate to the overall objectives of the project?
	driver이 프로젝트의 전반적인 목표와 관련이 있는 것 같습니까?
 - Are the measures clearly derived from the overall goals of the project?
	조치가 프로젝트의 전반적인 목표에서 명확하게 도출되었습니까?
 - Are the functional requirements understood?
	기능적 요구 사항을 이해하고 있습니까?
 - Is there a mechanism for prioritizing the requirements?
	요구 사항의 우선 순위를 지정하는 메커니즘이 있습니까?

**다음은 Architecture drivers입니다.**
**우선 저희는 요구사항으로부터 27개의 functional requirements, 8개의 design constraint, 10개의 quality attributes를 도출하였습니다.**
**저희는 내부적으로 논의하여 QA 중 시스템의 architecture에 영향을 미치는 정도와 개발난이도를 감안하여 최종적으로 3개의 ASR을 도출하였습니다.**
**ASR은 1개의 Performance 아이템과 2개의 Availability 항목이 있습니다.**
**각 ASR들을 달성하기 위한 design decision을 만들었으며 이것이 유효한지 검토 중입니다.**

Risks assessment and planned experiments
 - What are the technical and non-technical risks? How do you assess each risk with respect to probability and impact in a H-M-L scale?
	기술적 및 비기술적 위험은 무엇입니까? H-M-L 척도에서 확률 및 영향과 관련하여 각 위험을 어떻게 평가합니까?
 - Are the open questions/issues clearly related to things that will affect the outcome of the project?
	열린 질문/문제가 프로젝트 결과에 영향을 미칠 항목과 명확하게 관련되어 있습니까?
 - Have there been any actions identified to address the open questions/issues?
	열린 질문/문제를 해결하기 위해 확인된 조치가 있습니까?
 - Are the technical experiments concretely articulated?
	기술 실험이 구체적으로 표현되어 있습니까?
 - Is it clear what question/issue is being addressed by the experiments?
	실험에서 다루고 있는 질문/문제가 무엇인지 명확합니까?
 - Will it be clear when the experiments are complete?
	실험이 완료되면 명확해질까요?

**다음은 Risks assessment and planned experiments 입니다.**
**우선 다음과 같이 technical risk와 non-technical risk를 구분하였습니다.**
**non-technical risk는 저희가 VoIP에 대한 경험이나 지식이 부족하여 문제를 유발할 수 있다고 판단하였으며, 이를 위해 각자 공부중입니다.**
**technical risk는 5가지가 도출되었습니다.**
**우선 비디오 송수신을 기능을 위한 open-source 또는 reference가 있으면 개발기간을 단축할 것이라고 판단하였습니다.**
**다만, 이러한 것들이 존재하는지 또는 사용 가능한지를 알 수 없었기에 이를 리스크로 할당였습니다.**
**다음은 어떠한 토폴로지가 VoIP에 적합한지, 가용한 네트워크 bandwidth가 얼마인지, 적합한 비디오 품질이 무엇인지를 각각 리스크로 할당하였습니다.**
**이것들은 모두 설계에 영향을 줄 수 있는 사항들입니다.**
**마지막 risk는 기술적인 항목입니다.**
**jitter, packet loss 와 같은 네트워크 이슈에 대응하기 위한 방법이 있는지 그리고 유효한지 확인해야합니다.**
**이것은 실제 구현에 영향을 미치기 때문에 이러한 내용을 리스크로 등록하였습니다.**
* 이 부분은 Risk 내용을 변경해야할 것 같습니다. risk는 "네트워크 수신 품질을 측정하는 방법을 확인한다"인데, 실험은 "이슈가 생겼을 때 대응하는 방법이 유효한지 확인"하는 내용입니다.
**이러한 리스크를 확인하기 위해 experiments를 다음과 같이 설계하였습니다.**
**각각의 experiments는 주어진 템플릿을 기반으로 작성되어 있습니다.**

Architectural approaches
 - What is the overview-level description of the architecture?
	아키텍처의 개요 수준 설명은 무엇입니까?
 - What are the main architectural approaches (tactics, patterns, design strategies) in your solution?
	솔루션의 주요 아키텍처 접근 방식(전술, 패턴, 설계 전략)은 무엇입니까?
 - Are the architectural approaches clearly related to the drivers (will they likely impact the properties of interest)?
	아키텍처 접근 방식이 driver과 명확하게 관련되어 있습니까(관심 있는 속성에 영향을 미칠 가능성이 높습니까?)?

**마지막으로 Architectural approaches입니다.**
**도출된 ASR과 마찬가지로 이번 과제의 중요 포인트는 대역폭 변화, 지터, 패킷 로스와 같은 네트워크 변화에 어떻게 대응할 것인가 라고 판단하였습니다.**
**즉 네트워크 변화에 의해 품질이 쉽게 저하되거나 또는 연결이 끊기면 안된다고 판단했습니다.**

**이를 위한 전반적인 전략은 네트워크 환경에 맞춰서 비디오 품질, 버퍼 크기를 변경하면 된다고 판단하였습니다.**
**또한 애초에 이러한 변화에 덜 민감하도록 설계하는 것도 목표로 하고 있습니다. (Start topology)**

**그리고 이러한 것들이 가능한지 또는 실제 문제가 되는지 알기 위해 risk로 도출하였습니다.**
**또한 검증을 위해 experiments를 설계하여 진행 중에 있습니다.**

**따라서 현재 architecture 설계를 위해 ASR로부터 전반적인 전략을 도출하였고,**
**이러한 전략을 구현하는 것에 대한 리스크를 도출하여 experiment를 수행해 전략을 검증하고 있으며,**
**검증 결과에 따라 현재 전략을 적용하거나 ASR을 만족하기 위한 다른 전략을 찾을 예정입니다.**

**여기까지 1팀 발표 마치겠습니다.**