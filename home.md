# API 전체 보기

## 0. 초기화

| 순번 | 함수명 | 설명                      |
| ---- | ------ | ------------------------- |
| 1    | init   | GenieSDK를 초기화한다.    |
| 2    | deinit | GenieSDK 사용을 해제한다. |

<br>

## 1. 정보 관리

| 순번 | 구분           | 변수명          | 설명                        |
| ---- | -------------- | --------------- | --------------------------- |
| 1    | AppInfoService | isPin           | 유저 비밀번호 설정 여부     |
| 2    | AppInfoService | kwsId           | 호출어 설정 값              |
| 3    | AppInfoService | regSpeaker      | 화자 식별 목소리 등록 여부  |
| 4    | AppInfoService | isRegistWithApp | 기가지니 앱과의 페어링 여부 |
| 5    | AppInfoService | telAvailable    | 통화 서비스 가입 여부       |
| 6    | AppInfoService | otvAvailable    | OTV 서비스 가입 여부        |
| 7    | AppInfoService | userNickname    | 유저가 설정한 닉네임        |

<br>

## 2. Voice

| 순번 | 구분         | 함수명            | 설명                                                         |
| ---- | ------------ | ----------------- | ------------------------------------------------------------ |
| 1    | VoiceService | getVoiceText      | 사용자의 음성 인식을 대기한다.                               |
| 2    | VoiceService | stopGetVoiceText  | 음성 인식 대기를 종료한다.                                   |
| 3    | VoiceService | showConfirmDialog | 확인/취소에 대한 Confirm Dialog를 표시하고 결과를 전달한다.  |
| 4    | VoiceService | setVoiceFilter    | KWS 이후 발화 내용 중 App에서 인식하고자 하는 단어를 설정한다. |
| 5    | VoiceService | resetVoiceFilter  | 음성 필터 설정을 제거한다.                                   |
| 6    | VoiceService | setKwsStatus      | KWS 활성화 상태를 변경한다. 비활성화 상태에서 앱이 종료되면 KWS가 자동 활성화된다. |

<br>

## 3. TTS

| 순번 | 구분       | 함수명  | 설명                                   |
| ---- | ---------- | ------- | -------------------------------------- |
| 1    | TTSService | sendTTS | 입력 Text를 사용자에게 TTS로 전달한다. |
| 2    | TTSService | stopTTS | TTS를 중단한다.                        |

<br>

## 4. Payment

| 순번 | 함수명          | 설명                  |
| ---- | --------------- | --------------------- |
| 1    | requestTotalPay | 간편 결제를 요청한다. |

<br>

## 5. Media

| 순번 | 함수명          | 설명                          |
| ---- | --------------- | ----------------------------- |
| 1    | changeTvChannel | 시청 중인 TV 채널을 변경한다. |

<br>