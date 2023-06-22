개발팀은 스폰서인 SecureMeet Inc.에게 프로젝트의 진행 내용을 프레젠테이션 한다. SecureMeet Inc.가 만들고자 하는 제품의 오버롤 요구사항은 아래와 같다. SecureMeet Inc.는 고객 요구사항 분석 결과, 주요 요구사항 및 설계, 기존 제품 대비 달성 가능한 품질 스펙, 시연 가능한 데모 일정 등을 확인하고 싶어한다.
* SecureMeet Inc. will select the best architecture/solution based on the results of this competition among the teams in this course.  
* Ensure quality voice and video communication that is also secure and reliable.
* Ensure that the system backend server and user application minimizes network bandwidth as necessary to maintain communication between the parties. 
* Provides the ability to easily add or replace codecs and/or encryption algorithms.

# Milestone 1
The submission can be informal documents describing the team’s current understanding of the items listed below.  Team mentors will be meeting with the teams to ask follow up questions.


## Project Plan
* We will see if the design is sound enough to guide construction.  
=> 네트워크 대역폭을 효율적으로 사용하고자 미디어 송/수신을 위한 오버롤 시스템 아키텍쳐는 스타 토폴로지로 결정했습니다. 또한 네트워크의 결함(loss, drop, low bandwidth)에 대한 저항력을 높일수 있도록 설계하였습니다. 자세한건 뒤에.

* We will evaluate when the team will be able to determine how well the design supports the architectural drivers (based on the planned activities).  
=> 현재는 결정된 아키텍쳐를 검증하는 중이며 언제 완료될거다. 마무리되면 주요 제품의 주요 스펙이 도출될 거다.

* The plan should describe the overall architecture, the division of roles, the specific tasks planned, and the associated milestones.  
=> 자세한 설명은 뒤에(근데 왜자꾸 플랜에서 아키텍쳐를 설명하라고 하지??). 우리 개발팀의 GUI팀, 세션프로토콜 개발팀, 미디어 개발팀으로 구성되어 있다. 각 마일스톤의 일정은 이렇게 되고(병욱님이 작성한것 활용해서 개발부서 정도만 어사인), 각 마일스톤의 종료시점마다 너는 뭘 확인할 수 있다(M2의 종료시점에는 실제 제품에서 오가는 데이터 사이즈로 네트워크부하에 견디는 데모가 가능하면 베스트일듯. 커맨드라인 수행으로 조건을 제한하더라도). 병욱님이 작성한것 활용해서 마일스톤의 백로그들은 이렇게 진행될거다(깃헙의 툴들을 잘 활용하면 보기 좋을듯?).


## Architectural Drivers
* Are the QA requirements “actionable”?  In other words, are they expressed in such a way that the team will be able to determine if a given design supports these drivers or not?  
=> 우리는 이러한 실험을 진행할 것이고 이것을 통해 설계결정이 QA요구사항을 만족시킬 수 있는지 확인할 수 있을것이다.

* Do the drivers seem to relate to the overall objectives of the project?
* Are the measures clearly derived from the overall goals of the project?
=> FR, QA는 이렇게 작성하였으며, 제품이 사용될 실제 환경을 기반으로 고객의 요구사항을 분석했을때 우리는 ASR을 다음과 같이 도출하였다. 동의 하십니까? 혹시 다른 컨선 또는 의견이 있다면 알려주세요. 반영하겠습니다.

* Are the functional requirements understood?  
=> 기능 요구사항을 이렇게 정리하였고 범주로 나누어보면 세션.. 등으로 구분할 수 있다.

* Is there a mechanism for prioritizing the requirements? 
=> voip시스템에 대한 자료조사 및 컨퍼런스콜 경험을 기반으로 투표를 통해서 결정했다. 커뮤니케이션의 기본인 연결성을 최 우선 품질속성으로 두고 허용범위 내에서 최대의 비디오,오디오 품질을 이끌어내고자 설계하였다.


## Risk Assessment/Planned Experiments
* What are the technical and non-technical risks? How do you assess each risk with respect to probability and impact in a H-M-L scale?  
=> 도출된 리스크는 이와같으며 영향도 및 발생 가능성은 이렇습니다.

* Are the open questions/issues clearly related to things that will affect the outcome of the project?  
=> 각 리스크, ASR은 제품의 어떤 요구사항에 관련이 있는지 설명할 수 있어야 함. 즉, 우리가 하고있는 모든것들이 어떤 요구사항에 연관되어 있는지 답할수 있어야 함.

* Have there been any actions identified to address the open questions/issues?  
=> (액션리뷰) 리스크, ASR은 고민으로 끝나면 안되고 이를 해결가능/불가능을 판단할 수 있는 액션으로 이어져야하고 결과가 있어야함.

* Are the technical experiments concretely articulated?  
=> (실험리뷰) 실험 디스크립션을 구체적, 명확하게 작성하야함. 멘토가 실험 디스크립션을 보고도 어떻게 실험이 이뤄질건지, 어떤 결과를 얻을 수 있는지 이해가 안되면 안됨. 일단 디스크립션을 다시 한번 리뷰하고 가능하면 그림 등을 추가하면 더 좋을듯?

* Is it clear what question/issue is being addressed by the experiments?  
  Will it be clear when the experiments are complete?  
=> (실험리뷰) 실험이 끝나면 결과가 명확하고 고민이 해결되는것 또한 명확해야 함. 실험으로 ASR이 해결됨의 근거를 설명할 수 있어야 함.


## Architectural Approaches
* What is the overview-level description of the architecture?  
* What are the main architectural approaches (tactics, patterns, design strategies) in your solution?  
=> 낮은 대역폭에서도 최고의 성능 및 가용성을 위해 다음의 기술 및 아키텍쳐를 시스템을 채택하고 설계하였다.  
스타토폴로지 - overview-level architecture. 미디어 송수신을 위한 링크를 줄임으로써 네트워크 사용량 감소시켜 사용성 및 성능 강화.  
h.264 - mjpeg대비 압출 효율을 높임으로써 네트워크 사용량 감소시켜 사용성 및 성능 강화.
udp - tcp대비 실시간성 보장. tcp대비 신뢰성이 떨어질 수 있지만 h264로 압축효율을 높임으로써 drop rate를 낮출거임.  
rtp - h.264패킷의 udp 전송. 네트워크 오류(drop, loss) 검출 및 리커버리.  
aes128 - 보안 강화.  
gstreamer - 검증된 오픈소스 솔루션을 사용함으로써 개발효율 향상 및 제품 성능/안정성 향상.

* Are the architectural approaches clearly related to the drivers (will they likely impact the properties of interest)?  
=> asr/decision/experiment에 있는 내용. low bandwidth에 대응(네트워크 사용량 감소), drop에 대응(audio는 지터버퍼사용 및 복제. video는 h264로 압축효율을 높임으로써 drop rate를 낮출거임), jitter에 대응(지터버퍼 사용하여 출력rate 일정하게).