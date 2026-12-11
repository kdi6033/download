# i2r_server 펌웨어

i2r PLC(i2r-02, i2r-03, i2r-04)와 Otto 로봇(i2r-otto)용 펌웨어입니다. 공식 펌웨어(이 저장소 맨 위, i2r.link 전용)와 따로 둡니다.
소스: https://github.com/kdi6033/i2r-server (폴더 이름이 그룹 이름: standalone, local, aws)

| 폴더 | 구성 | 상태 |
|---|---|:---:|
| `standalone/` | ① 보드 혼자 동작. 보드가 웹서버가 되어 같은 공유기의 휴대폰, PC에서 `http://i2r.local`(Otto는 `http://otto.local`)로 제어 | ✅ |
| `local/` | ② 현장 서버: PLC 여러 대 + i2r-05(MQTT 서버, 홈페이지). 같은 공유기에서 `http://i2r-hub.local`로 여러 대를 함께 제어 | ✅ i2r-05(허브), i2r-02, i2r-03, i2r-04 |
| `aws/` | ③ 아마존(AWS) 서버와 연결 | 🛠️ |

## standalone 쓰는 법

1. 내 보드의 `standalone/i2r-0X.ino.merged.bin`을 **전체 설치**(0x0 주소)합니다. 보드에 저장된 설정은 지워집니다.
2. https://kdi.i2r.link/ble → **COM 포트 (USB)** 에서 SSID와 PW를 넣고 "COM 포트 선택 / 설정 전송"을 누릅니다. Email, Broker는 저장하지 않으니 그대로 두어도 됩니다.
3. 보드가 다시 시작하면 같은 Wi-Fi의 휴대폰이나 PC에서 `http://i2r.local`을 엽니다. Otto 로봇(`i2r-otto.ino.merged.bin`)은 `http://otto.local`이고, 처음 켤 때 1~2분 준비합니다. 설명: https://github.com/kdi6033/i2r-server/tree/main/standalone/i2r-otto

- 버전: `versions.json` (버전 앞에 그룹 이름이 붙습니다: `standalone-0.1.0`)
- 같은 공유기에 붙은 사람은 누구나 이 화면으로 릴레이를 켤 수 있습니다. 공용 Wi-Fi에서 쓰지 마세요.

## local 쓰는 법

가장 쉬운 방법: PC 크롬이나 엣지에서 https://i2r.link/firmware → 맨 아래 **② 현장 서버** → 보드를 고르고 설치합니다. 아래는 파일을 직접 받을 때입니다.

1. i2r-05에 `local/i2r-05.ino.merged.bin`(허브)을, PLC에 `local/i2r-0X.ino.merged.bin`(i2r-02, i2r-03, i2r-04)을 **전체 설치**(0x0 주소)합니다. 보드에 저장된 설정은 지워집니다.
2. https://kdi.i2r.link/ble → **COM 포트 (USB)** 에서 보드마다 같은 공유기의 SSID와 PW를 보냅니다. Email, Broker는 그대로 두어도 됩니다. PLC가 현장 서버(`i2r-hub.local`)를 스스로 찾습니다.
3. 같은 Wi-Fi의 휴대폰이나 PC에서 `http://i2r-hub.local`을 엽니다. 접속한 PLC는 자동으로 등록되고, 더 쓰지 않는 기기는 "기기 지우기"로 지웁니다.

설명과 소스: https://github.com/kdi6033/i2r-server/tree/main/local
