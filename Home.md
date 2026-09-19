<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>임베디드 시스템 2주차 - 원격 개발 환경 구축</span></h1><h2><span>1. 학습 목표</span></h2><p><span>이번 주차에는 노트북에서 Raspberry Pi를 원격으로 개발하기 위한 환경을 구성하였다.</span></p><ul data-spread="false"><li><p><span>Linux의 파일 시스템과 기본 명령어를 사용한다.</span></p></li><li><p><span>SSH를 통해 Raspberry Pi에 접속하고 원격으로 명령을 실행한다.</span></p></li><li><p><span>VS Code Remote-SSH를 사용하여 Raspberry Pi의 프로젝트를 편집한다.</span></p></li><li><p><span>Python 가상환경으로 프로젝트별 실행 환경을 분리한다.</span></p></li><li><p><span>Git과 GitHub로 코드 변경 이력과 실행 환경을 관리한다.</span></p></li></ul><p><span>원격 개발의 핵심은 단순히 노트북 화면으로 Raspberry Pi를 조작하는 것이 아니다. Raspberry Pi 내부의 파일, Python 실행 환경, 하드웨어 제어 환경을 일관되고 재현 가능한 절차로 관리하는 것이다.</span></p><div><hr></div><h2><span>2. 원격 개발 구조</span></h2><p><span>원격 개발에서는 노트북과 Raspberry Pi의 역할이 분리된다.</span></p>
구분 | 역할
-- | --
노트북 | VS Code 화면, 키보드 입력, 명령 팔레트, 결과 확인
Raspberry Pi | 프로젝트 파일 저장, Linux 셸, Python 실행, VS Code Server 실행
하드웨어 | GPIO, LED, 센서 등 Raspberry Pi에 연결된 장치

<p><span>대표적인 진단 명령은 다음과 같다.</span></p><pre><code class="language-bash"><span># 연결 시간 초과
ping &lt;IP&gt;

# SSH 연결 거부
systemctl status ssh
ss -ltnp | grep :22

# SSH 인증 문제
ssh -v student@&lt;IP&gt;

# Python 패키지 문제
which python
pip show &lt;package&gt;

# Git 푸시 문제
git status
git remote -v</span></code></pre><p><span>오류 메시지는 실패한 위치를 알려주는 단서이다. 예를 들어 </span><code dir="ltr"><span>timed out</span></code><span>은 네트워크 경로를, </span><code dir="ltr"><span>connection refused</span></code><span>는 SSH 서비스나 포트를, Python 패키지 오류는 선택된 인터프리터를 우선 확인해야 한다.</span></p><div><hr></div><h2><span>11. 통합 실습 절차</span></h2><p><span>이번 주차의 전체 실습은 다음 순서로 진행된다.</span></p><ol data-spread="false" start="1"><li><p><span>Raspberry Pi의 IP 주소를 확인한다.</span></p></li><li><p><span>노트북에서 </span><code dir="ltr"><span>ping</span></code><span>으로 네트워크 연결을 확인한다.</span></p></li><li><p><span>SSH로 Raspberry Pi에 접속한다.</span></p></li><li><p><code dir="ltr"><span>hostname</span></code><span>, </span><code dir="ltr"><span>whoami</span></code><span>, </span><code dir="ltr"><span>pwd</span></code><span>로 원격 실행 위치를 확인한다.</span></p></li><li><p><span>VS Code Remote-SSH로 Raspberry Pi에 연결한다.</span></p></li><li><p><code dir="ltr"><span>~/projects/week02</span></code><span> 폴더를 열고 가상환경을 생성하거나 선택한다.</span></p></li><li><p><code dir="ltr"><span>remote_check.py</span></code><span>를 실행하여 Raspberry Pi의 호스트 이름, Python 경로, 실행 시간을 확인한다.</span></p></li><li><p><code dir="ltr"><span>README.md</span></code><span>와 </span><code dir="ltr"><span>.gitignore</span></code><span>를 작성한다.</span></p></li><li><p><span>변경 내용을 커밋하고 GitHub에 푸시한다.</span></p></li><li><p><span>GitHub에서 커밋 ID와 파일이 정상적으로 반영되었는지 확인한다.</span></p></li></ol><div><hr></div><h2><span>12. 마무리</span></h2><p><span>이번 주차에는 SSH와 VS Code Remote-SSH를 사용하여 Raspberry Pi를 원격으로 개발하는 방법을 학습하였다. 또한 Python 가상환경으로 실행 환경을 분리하고, GitHub로 코드와 변경 이력을 관리하는 방법을 익혔다.</span></p><p><span>원격 개발 환경의 목적은 노트북에서 Raspberry Pi 화면을 보는 데 있지 않다. Raspberry Pi에서 실행되는 파일, Python, 패키지, 하드웨어 제어 환경을 누구나 같은 방식으로 다시 구성할 수 있도록 관리하는 데 있다.</span></p><!--EndFragment-->
</body>
</html>