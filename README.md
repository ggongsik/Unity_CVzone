# Unity_CVzone
🚀 프로젝트: Python-Unity 연동 3D 핸드 트래킹
1. 요약
Python의 OpenCV/MediaPipe와 Unity 게임 엔진을 UDP 소켓 통신으로 실시간 연동하여, 일반 웹캠으로 3D 공간의 손동작을 추적하고 상호작용하는 기술 데모입니다.

2. 소개
이 프로젝트는 게임 엔진(Unity)과 외부 애플리케이션(Python)이 어떻게 실시간으로 상호작용할 수 있는지 학습하고, 새로운 입력 방식을 탐구하기 위해 진행했습니다. 값비싼 VR 컨트롤러나 깊이(Depth) 센서 없이, 일반 2D 웹캠 하나만으로 사용자의 3D 손 움직임을 인식하고, 그 움직임을 Unity 씬(Scene) 안의 3D 모델로 즉시 반영하는 것을 목표로 했습니다.

3. 핵심 기능
이 프로젝트는 '데이터 송신부(Python)'와 '데이터 수신 및 시각화부(Unity)'로 나뉩니다.

Python (데이터 송신부 - HandTracking.py)

손 감지: OpenCV로 웹캠 피드를 받아, cvzone (MediaPipe) 라이브러리를 통해 실시간으로 21개의 3D 손 랜드마크(x, y, z 좌표)를 감지합니다.

데이터 가공: Unity 좌표계와 호환되도록 Y축 좌표를 (height - lm[1]) 반전시켜 가공합니다.

UDP 송신: socket 라이브러리를 사용해 21개 랜드마크의 모든 좌표(총 63개 값)를 하나의 리스트로 만들어 문자열(String)로 변환한 뒤, UDP 프로토콜을 통해 127.0.0.1:5052 (로컬호스트 Unity)로 실시간 전송합니다.

Unity (데이터 수신 및 시각화부 - C# 스크립트)

UDP 수신: C# 스크립트(UDPReceive.cs 등)를 사용하여 5052 포트에서 UDP 데이터를 리스닝합니다.

실시간 파싱(Parsing): Python이 보낸 "[x1, y1, z1, x2, ...]" 형태의 긴 문자열 데이터를 수신 즉시 파싱합니다.

양 끝의 괄호([])를 제거합니다.

쉼표(,)를 기준으로 문자열을 Split()하여 개별 값으로 분리합니다.

float.Parse()를 통해 모든 문자열 값을 실수(float)로 변환합니다.

3D 시각화: 씬(Scene)에 미리 생성해 둔 21개의 스피어(Sphere) GameObject의 transform.localPosition에 파싱한 21개의 (x, y, z) 좌표를 매 프레임 매핑합니다. (영상에서는 나아가 LineRenderer로 뼈대를 그리고, Rigidbody가 적용된 물체와 물리적 상호작용까지 구현했습니다.)

4. 사용한 기술
Python:

cv2 (OpenCV): 웹캠 제어 및 영상 처리

cvzone (MediaPipe): 3D 핸드 트래킹 및 랜드마크 추출

socket: UDP 소켓 프로그래밍 (데이터 송신)

Unity (C#):

System.Net.Sockets: UDP 소켓 리스닝 (데이터 수신)

String Manipulation: Split(), Remove() 등 문자열 파싱

GameObject 제어: transform.localPosition 실시간 변경

(영상 기준) LineRenderer, Rigidbody (물리)

네트워크:

UDP (User Datagram Protocol)

5. 배운 점
플랫폼 간 비동기 연동: Python의 while True 루프와 Unity의 Update() 함수라는 완전히 다른 두 개의 실행 환경을 네트워크(UDP)를 통해 연결하고 실시간으로 데이터를 동기화하는 방법을 배웠습니다.

데이터 파이프라인 설계: MediaPipe 랜드마크 -> Python 리스트 -> 문자열 변환 -> UDP 송신 -> C# 수신 -> 문자열 파싱 -> C# float 배열 -> Unity 3D 좌표로 이어지는 데이터의 흐름과 파이프라인 전체를 직접 설계하고 구현한 경험이 가장 큰 수확입니다.

네트워크 프로그래밍의 이해: TCP와 달리, 연결 설정(Handshake) 없이 빠르게 데이터를 '방송'하는 UDP 프로토콜의 특성이 실시간 게임/데모에 왜 적합한지 실감했습니다.

좌표계 변환: OpenCV(2D 이미지 기준)의 Y축과 Unity(3D 월드 기준)의 Y축이 다름을 인지하고, height - lm[1]과 같이 데이터를 직접 가공하고 정규화하는 좌표계 변환의 중요성을 이해했습니다.
