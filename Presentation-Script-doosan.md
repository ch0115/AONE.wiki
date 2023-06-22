안녕하세요. 1팀 Milestone 1 발표 진행하도록 하겠습니다.

 발표는 Project plan, Architectural drivers, Risks assessment and planned experiments, 마지막으로 Architectural approaches순으로 진행하도록 하겠습니다.

## Project Plan
>  먼저 project plan에 대해서 설명드리겠습니다.  
> 우리는 그림과 같은 4가지 부분으로 role을 구분하였습니다.
>
> UX, video, audio, session
>
> 이렇게 client담당자, server담당자와 같은 구분이 아니라 기능 위주로 role을 분리한 사유는, 이것이 project 핵심 mission을 해결하는데 도움이 된다고 판단하였기 때문입니다.  
> 
> 추후에 언급 드릴 requirment 분석을 진행한 결과 client/server 각각의 독립적인 기능보다는 client-server간의 network communication이 이 프로젝트에서 중요한 과제라고 확인하였습니다. 이에 client-server간의 network communication 관련 사항에 보다 집중할 수 있도록 각 기능별 network communication을 전담함으로써 보다 높은 완성도를 달성할 것을 기대합니다.
>
> 이와 같은 이유로 우리에 roadmap은 하기와 같습니다.  
> 지난주에 주로 requirement 분석과 overall architecture에 대한 정의를 진행하였습니다.  
> 이번 주는 보다 구체적인 architecture 정의와 함께 각 기능 별로 일부분의 Experiment 또는 feasibility 검증을 진행하였습니다.  
> 이후에는 각 기능 별 디자인 패턴 적용 검토 및 구현을 진행하고 최종적으로 각 기능을 통합하여서 프로젝트를 완료할 예정입니다.  
> 위와 같이 roadmap을 상정한 사유도 동일하게 client-server간의 network communication을 중심으로 사전 검증 및 구현을 진행하기위해서입니다.

## Architectural Drivers
> 그럼 저희가 도출한 Architectural drivers에 대해서 설명드리도록 하겠습니다.
> 
> 먼저 requirement 분석을 진행하고 Architectural drivers 도출을 진행하였습니다.  
> 추가로 Use-case를 작성하면서 기존에 확인하지 못한 Architectural drivers를 추가 도출이 가능하였습니다.  
> 
> 다음이 상기의 작업을 기반으로 도출한 Functional Requirement, Design Constraint, Quality Attribute입니다.  
> Functional Requirement은 주로	User account, call관련 UI 혹은 event처리 관련 사항입니다.
>
> Design Constraint은 주로 테스트 혹은 개발 환경관련 제약 사항으로 이루어졌습니다.
>
> Quality Attribute는 주로 network communication, Modifiability of codecs and encryption관련 사항 이루어졌습니다.
>
> QA 항목에 대해서 Impact와 Technical difficulty관점으로 평가하였습니다.  
> Impact는 requirement 문서와 평가 점수를 기반으로, Technical difficulty는 개발자 경험을 기반으로 score를 부여하였으며 Impact는 60%, Technical difficulty는 40%로 가중치를 부여하여서 우선순위를 선정하였습니다. 가중치는 Impact가 더 중요하다는 판단과 개발자 경험을 토대로 선정하였습니다.
>
> 전반적인 프로젝트의 목적은 다양한 network환경에서도 높은 품질의 voip를 제공하는 것으로 판단되며 ASR에서도 동일한 결과가 나타납니다.

## Risk Assessment/Planned Experiments
> 다음은 Risks assessment and planned experiments입니다. 저희가 도출한 risk는 다음과 같습니다.
> 
> Non-technical risks로는 팀원의 대부분이 관련 도메인 및 technical skill이 부족한 점입니다. 해당 부분은 study와 chatGPT로 개선할 계획입니다.
>
> technical risk는 기본적으로 client-server topology 미정, network condition dection 방안과 worst case의 network 환경 극복 방안의 feasibility 미확보입니다.  
> Risk로 선정된 사유는 대부분 프로젝트의 주된 목적인 다양한 network환경에서의 높은 품질 확보를 위해서는 필요한 사항 중 아직 명확하지 않는 부분이기 때문입니다.
> risk를 해결하기 위해서 다음과 같은 실험을 설계하였습니다.
> 
> 먼저 client-server topology 선정을 하기 위해서 Experiment #1를 진행합니다.  
> Experiment #1에서는 테스트가 진행될 Network 환경의 bandwidth 확보를 통해서 이론상의 각 topology별 성능 평가를 진행함으로써 프로젝트에 맞는 topology를 선정합니다.
> 
> 다음은 video관련 worst case의 network 환경 극복 방안 검증을 위해서 Experiment #2를 진행합니다.  
> Experiment #2에서는 낮은 bandwidth환경에서도 video 품질을 조정해서 network connection이 유지되는 것을 확인함으로서 worst case의 network 환경 극복 방안이 검증 가능해집니다.
> 
> 마지막으로 data loss나 jitter와 같은 condition detection 방안 및 개선 방안 확보를 위해서 Experiment #3, 4를 진행합니다.  
> Experiment #3, #4에서는 각각 buffer와 duplicating previously received packet를 통해서 data loss나 jitter detection 및 개선 여부를 확인함으로서 worst case의 network 환경 극복 방안이 검증 가능해집니다.  
> 지금까지 설명한 것과 같이 Experiment진행을 통해서 risk 사항에 대한 개선이 가능할 것입니다.

## Architectural Approaches
> 마지막으로 Architectural approaches입니다.  
> ASR 1번을 달성하기 위해서 Tactics중 Manage work requests을 기반으로 문제를 해결하고자 합니다.  
> 효율 좋은 topology나 video quality를 낮추는 방식으로 network상의 packet size를 manage함으로서 원활한 network permance를 달성할 것입니다.
> 해당 사항은 기존의 언급드린 Experiment #1, #2에서 검증될 것입니다.
> 
> ASR 2번을 달성하기 위해서 Tactics중 Monitor를 기반으로 문제를 해결하고자 합니다.  
> buffer를 통해서 network jitter량의 monitoring을 진행하고 network jitter량이 일정 수준 이상으로 발생되면 buffer를 통해서 network jitter를 상쇄하여서 Availability를 확보할 것입니다. 해당 사항은 기존의 언급드린 Experiment #3에서 검증될 것입니다.  
>
> ASR 3번을 달성하기 위해서 Tactics중 Monitor를 기반으로 문제를 해결하고자 합니다.  
> 2번과 유사하게 buffer를 통해서 packet loss의 monitoring을 진행하고 packet loss이 발생되면 duplicating previously received packet를 통해서 Availability를 확보할 것입니다. 해당 사항은 기존의 언급드린 Experiment #4에서 검증될 것입니다.
>
> 상기와 같은 Tactics으로 각각의 ASR의 개선하고 또한 전반적인 프로젝트의 목적은 다양한 network환경에서도 높은 품질의 voip를 제공하는 것도 달성될 것이 기대됩니다.  
> 이상으로 1팀 발표를 마치겠습니다.  
> 감사합니다.