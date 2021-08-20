***
### [CB-WaterStrider(CB-Webtool) 활용 개요]
***

![image](https://github.com/cloud-barista/cb-webtool/blob/master/src/static/wiki/image/cb-waterstrider-process.png)

***

```
그림에서 보는 바와 같이, CB-WaterStrider(CB-Webtool)를 이용하여 멀티클라우드를 활용하는 주요 순서는 다음과 같다.
    0. 웹 도구 다운로드/설치 및 환경 구성
    1. 클라우드 연결 정의
    2. 자원 등록 및 동기화
    3. 서비스 등록/배포
    4. 서비스 운영/관리
    5. 모니터링 및 대시보드
```

***

### 웹 도구의 목적
  - 멀티 클라우드 환경에 특화된 인프라/서비스를 관리하고 운용하기 위한 직관적이고 사용이 편한 GUI 도구
    - 멀티 클라우드 환경의 사용 편의성을 위한 웹 UI 제공
    - 멀티 클라우드 환경의 사용/운용 편의성 강화
  
### 웹 도구가 제공하는 것
  - 멀티 클라우드 운용을 위한 유의미한 기능을 가시적으로 제공
    - 네임스페이스를 활용한 작업환경 격리
	- 멀티 클라우드 인프라/서비스 운영
	- 멀티 클라우드 서비스 시각화 대시보드 및 Map
	- 멀티 클라우드 서버 모니터링 시각화
  - 반복적인 작업의 용이성과 복잡한 작업의 간결성을 제공
    - 멀티 클라우드 환경의 인프라/서비스 생성
	- 멀티 클라우드 인프라/서비스 운용(Life Cycle)
	
### 웹 도구의 특징
  - MCC를 갖는 NS환경에서 MCIS/MCAS를 운용
    ```  
    ※ MCC : Multi Cloud Connection, MCIS : Multi Cloud Infra Service, MCAS : Multi Cloud Application Service
    ```
    - NS는 이용자 또는 제공자의 역할에 따라 분리
    - 멀티 클라우드 서비스(MCIS, MCAS)는 서비스 내용 및 역할에 따라 세분화	

### 웹 도구 서비스 생성 Guide

Step 1. Namespace 생성<br>
  (1) Namespace 생성<br>
    1. List of Name space 우측의 [Action▼]을 클릭하고 [Add]를 클릭<br>
    2. Namespace Resource를 등록하겠냐는 창이뜨면 [OK] 클릭<br>
    3. Create Name Space의 Name과 Description 값을 입력하고 [OK] 클릭<br>
	
Step 2. Connection 생성<br>
  (1) Region 등록<br>
    1. 입력 버튼 클릭<br>
    2. Region을 등록하겠냐는 창이뜨면 [OK] 클릭<br>
    3. Add Region 창의 Name, Region ID, Zone ID을 입력하고 Provider를 선택하고 [OK] 클릭<br>
  (2) Credential 등록<br>
    1. 입력 버튼 클릭<br>
    2. Credential을 등록하겠냐는 창이뜨면 [OK] 클릭<br>
    3. Add Credential 창의 Name을 입력하고 Provider를 선택하면 Provider에 따라 필요한 Key, Value 값을 입력하고 [OK] 클릭<br>
  (3) Driver 등록<br>
    1. 입력 버튼 클릭<br>
    2. Driver를 등록하겠냐는 창이뜨면 [OK] 클릭<br>
    3. Add Credential 창의 Name, LibFileName을 입력하고 Provider를 선택하고 [OK] 클릭<br>  
  (4) Connection 생성<br>
    1. Provide, Connection Name을 입력한다.<br>
    2. 앞서 등록한 Region, Credential, Driver를 선택하고 [OK] 클릭<br>
<br>
Step 3. Resource 생성<br>
  (1) Network 생성<br>
  (2) Security 생성<br>
  (3) SSH Key 생성<br>
  (4) Server Image 생성<br>
  (5) Server Spec 생성<br>
<br>  
Step 4. Service 생성<br>
  (1) MCIS 생성<br>
     1. MCIS 이름, 설명을 입력한다<br>
     2. VM추가( +버튼) 버튼을 누른다<br>
       . VM 이름, 설명을 입력한다.<br>
       . Connection, VM Image, VM Spec 을 선택한다<br>
       . 생성할 VM 갯수를 선택한다.<br>
       . Done 버튼을 누르면 VM 목록에 추가된다<br>
     3. Deploy 버튼을 누른다.<br>
<br>
<br>
  (2) MCKS 생성<br>
     1. MCKS 이름, NetworkCni, PodCidr, ServiceCidr, ServiceDnsDomain을 입력한다.<br>
     2. Control Plane을 설정한다.<br>
       . Connection, control plane 갯수, VM Spec을 선택한다<br>
     3. Worker 를 설정한다.<br>
       . Connection, worker 갯수, VM Spec을 선택한다.<br>
       . 다른 Connection, Spec 등으로 worker를 추가할 경우에는 Worker Add 버튼을 눌러 worker 정보를 입력한다.<br>
     4. Deploy 버튼을 누른다<br>

<br>