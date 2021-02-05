#Lustre 설치 가이드 자료

## 목차 ##
**************
1. Lustre 정의
2. Lustre 특징
3. Lustre 설치
**************

 
#### Lustre 정의

 - Lustre 파일 시스템은 전세계 Top100 슈퍼컴 시장에서 60% 이상의 고객이 이미 사용 하고 있는 검증된 고성능 파일 시스템 입니다. 또한, HPC시장 뿐만 아니라 최근 BigData환경에서도 Lustre를 사용 할 수 있도록 Hadoop 제품들과 함께 연계 할 수 있는 인터페이스도 제공합니다.


#### Lustre 특징
 
 - Lustre 의 기본구성은 Metadata 스토리지와 data 스토리지를 분할하여 구성한다.
   
  	 https://drive.google.com/file/d/1C6J-DIrEhcHKqWWt-pfRIv_BS5MqLr5K/view?usp=sharing

 - Lustre는 시장의 표준 스토리지 여러 대로 하나의 파일시스템을 구성할 수 있으며,  하나의 파일을 여러 스토리지에 분산/병렬로 저장 가능하며, 각각의 스토리지 성능을 하나로 합해서 운용 가능 합니다. 이러한 방법으로 Lustre 와 함께 저렴한 스토리지로 대규모의 병렬 파일시스템을 제공 가능 합니다.

 - Lustre 파일 시스템의 I/O 는 Ethernet or Infiniband와  같은 다양한 종류의 네트웍과 함께 구성이 가능 합니다. 
  
 - 여러 노드에서 동시에 하나의 파일을 읽고 쓰기 작업을 할 때에 Lustre는 병렬로  처리를 하며, 이를 기반으로 응용프로그램이 IO  성능을 최대한 사용 할 수 있도록 만들어 줍니다.

 - Lustre 파일시스템은 여러 개의 Disk를 하나의 파일시스템으로 구성하여 단일 마운트 포인트로 사용 할 수 있으며, 운용 중에 Disk를 추가 하여 파일시스템 확장도 가능합니다. 

 - Lustre 는 고가용성 및 복원력을 가지고 있으며, 이것은 대규모의 HPC환경을 위한 고가용성 및 장애 대응 구성을 지원 합니다.


#### Lustre 설치
 1)  Lustre 구분

     - MDS(Meta Data Server) : 메타데이터에 대한 서비스를 제공하는 서버
     - MDT(Meta Data Target) : 파일이름, 디렉터리구조, 액세스 권한과 같은 파일의 메타데이터를 저장하는 볼륨타겟 
     - OSS(Object Storage Server) : 파일 I/O 서비스, 하나 이상의 로컬 OST에 대한 네트워크 요청 처리를 제공하는 서버
     - OST(Object Storage Target) : 사용자 파일 데이터를 Object 형태로 저장하는 볼륨 타켓
     - MGS(ManageMent Server) : Lustre 파일시스템에 대한 구성정보를 저장, 관리

 2)  Lustre download

     - Lustre rpm 은 아래 사이트에서 다운로드 가능하다.
     #  https://downloads.whamcloud.com/public/lustre/

     - Lustre rpm download 후 local repository 를 구성한다.
     
      [lustre-server]
		name=lustre-server
		baseurl=http://10.10.10.2/gpfs/Lustre/server_2.13
		gpgcheck=0
		enabled=1

     [lustre-e2fsprogs]
		name=lustre-e2fsprogs
		baseurl=http://10.10.10.2/gpfs/Lustre/e2fsprogs
		gpgcheck=0
		enabled=1
 





