# Milestone - 1
> 안녕하십니까 ? 존경하는 강사님, 1팀 Milestone-1 발표 시작 하겠습니다.
> 발표는 Project Plan, Architectural drivers 분석 결과, Risks assessment and planned experiments 및 Architectural approaches에 대해 순서대로 설명 드리겠습니다.
## Project plan
- We will see if the design is sound enough to guide construction. 
- We will evaluate when the team will be able to determine how well the design supports the architectural drivers (based on the planned activities).
- The plan should describe the overall architecture, the division of roles, the specific tasks planned, and the associated milestones.
> 저희 1팀은 지난 2주 동안 VoIP 시스템 및 이에 요구되는 기술을 이해하기 위해 팀원들과 많은 시간 토론 및 공부 하였습니다.
> 우리의 고객인 SecureMeet Inc.는 강력하고 안전한 VoIP 및 비디오 통신 시스템 개발을 원하고 있습니다.
> 특히, 안전하고 신뢰할 수 있는 고품질 음성 및 비디오 통신을 보장하고 
> 시스템 백엔드 서버와 사용자 애플리케이션이 당사자 간의 통신을 유지하는 데 필요한 만큼 네트워크 대역폭 최소화를 요구하고 있습니다.   
> 저희 1팀은 이러한 고객의 요구를 만족하기 위해 네트워크 토폴로지 측면에서 Mesh 와 Star topology 중에서 전반적인 아키텍쳐를 검토 및 사전 검증 중에 있습니다.
> 또한, 성공적인 개발을 수행하기 위해 팀원 각자의 역할 분담에 대해 말씀 드리겠습니다.
> 아직 구체화 되진 않았지만 현재까지 검토 된 필요한 모듈 (Module-View 필요 ?)은 다음과 같습니다. 저희 팀원 각자의 역할은 도출 된 모듈을 기준으로 역할을 지정해 보았습니다. 
> Milestone 1에서 계획된 특정 작업들은 Architectural drivers 분석 및 도출, 그리고 QA 요구 사항으로 도출된 항목들을 검증 하기 위한 평가들을 구체화 및 사전 테스트 중에 있습니다.
> 먼저, Architectural drivers 분석 및 도출에 대해 말씀 드리겠습니다.  
## Architectural drivers
- Are the QA requirements “actionable”?  In other words, are they expressed in such a way that the team will be able to determine if a given design supports these drivers or not?
- Do the drivers seem to relate to the overall objectives of the project?
- Are the measures clearly derived from the overall goals of the project?
- Are the functional requirements understood?
- Is there a mechanism for prioritizing the requirements? 
> 먼저, Microsoft Windows user application과 server application 에 기술 된 내용을 Use Case 및 User-Story를 통해 workflow를 분석해 보았습니다. (symbol notation 추가 필요)
> Microsoft Windows user application와 server application 각각 7개와 4개의 Use Case를 통해 Functional Requirements를 도출하였습니다.
> QA 요구사항은 Performance 5개, Availability 3개, Modifiability 2개를 도출 하였습니다.
> QA 요구사항의 우선순위는 고객의 평가와 기술 난이도로 우선순위를 선정 하였습니다.    
> 우선 순위가 가장 높은 QA 요구사항에 대해 말씀 드리겠습니다.
> 성능 1개와 가용성 2개입니다. 각 요구사항에 만족하고 필요한 전술을 적용하기 위해 검토한 Risk와 실험에 대해 설명 드리겠습니다.
## Risks assessment and planned experiments
- What are the technical and non-technical risks? How do you assess each risk with respect to probability and impact in a H-M-L scale? 
- Are the open questions/issues clearly related to things that will affect the outcome of the project?
- Have there been any actions identified to address the open questions/issues?
- Are the technical experiments concretely articulated? 
- Is it clear what question/issue is being addressed by the experiments? 
- Will it be clear when the experiments are complete?
> 저희가 검토한 technical and non-technical risks 는 아래와 같습니다. 
> VoIP System에 대한 기술적 배경과 경험이 많이 부족한 상황입니다. 

## Architectural approaches
- What is the overview-level description of the architecture?
- What are the main architectural approaches (tactics, patterns, design strategies) in your solution? 
- Are the architectural approaches clearly related to the drivers (will they likely impact the properties of interest)?
