## 교육 진행
1. git-hub 사용해보기 
    * id 만들기
    * 위키에 글 작성하기
    * 코드 완료되면 올려보기
1. Mosquitto 설치하기
    * 가장 가볍고 빨리 쓸 수 있는 틀이다.
    * www.mosquitto.org/download 에서 자기 OS에 맞게 다운 받아서 설치
    * Win32OpenSSL_Light-1_0_2o.exe
    * pthreadVC2.dll
    * mosquitto-1.4.15a-install-win32.exe
    * 환경변수 설정: PATH 변수에 경로 추가 - C:\Program Files (x86)\mosquitto 
    * 최신버전 문제가 있을 땐  낮은버전 설치 - https://mosquitto.org/files/binary/win32/mosquitto-1.3.5-install-win32.exe 
1. Mosquitto 사용해보기 
    * cmd에서 ipconfig로 ip주소 확인
    * mosquitto_pub 명령어로 잘 설치되었는지 확인
    * services.msc로 들어가서 Mosquitto Broker찾아서 더블클릭후에 시작 눌러줌
    * mosquitto_sub -h 192.168.123.175(자신의 ip주소) -t test(원하는대로)
    * 다시 cmd창 켜서! mosquitto_pub -h 192.168.123.175 -t test -m "Hi"이렇게 치면 sub쪽에 전송된 것을 확인할 수 있다

## 과제 및 다음 할 일
1. 프로젝트 방향성
1. eyetracker 리눅스에서 돌려 검토해보기
1. 졸업작품에서 보여줄 시나리오 구체화하기
    * 메신저 앱화면 그리기
    * 키보드 화면 확정하기
    * 디바이스의 모습 그리기
    * 졸업 작품 및 시연에 사용할 트랙커를 어떤 것을 사용할 지 결정
1. 사용한 오픈소스 같이 카톡으로 공유하기