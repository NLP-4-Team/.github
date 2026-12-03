<div align="center">

# CleanChat

<img width="720" alt="CleanChat 배너. 채팅 시뮬레이터의 판정 상세 화면과 팀원 이름" src="banner.png" />

### 맥락까지 읽는 게임 채팅 악성 발언 탐지와 제재

**변형된 욕설과 비꼬는 말을 함께 다루는 단계형 판정 시스템**

변형된 표현은 정규화한 뒤 사전과 비교하고,  
1차 필터가 보류한 메시지는 앞 대화와 함께 LLM으로 판정합니다.

[**저장소**](https://github.com/NLP-4-Team/nlp-final-project) | [**사용 방법**](https://github.com/NLP-4-Team/nlp-final-project#7-사용-방법) | [**위키**](https://github.com/NLP-4-Team/nlp-final-project/wiki)

</div>

<br>

## 프로젝트 소개

**CleanChat**은 게임 채팅에서 악성 발언을 찾아 가리고, 벌점을 쌓아 경고, 채팅금지, 신고로 제재하는 시스템입니다.

CS1544 자연어처리 기말 팀 프로젝트로 만들었습니다. 채팅 시뮬레이터에서 메시지를 보내고, 판정 이유와 제재 상태를 화면에서 바로 확인할 수 있습니다.

<br>

## 문제 정의

### 글자를 바꾼 표현

사전과 똑같은 단어만 찾으면 글자를 바꾼 표현을 놓칩니다. 정규화는 원문을 그대로 두고 탐지에 쓸 문자열을 따로 만듭니다. 아래는 문자열을 바꾼 예시이며, 모두 악성으로 판정하는 것은 아닙니다.

| 입력 | 바꾼 방법 | 정규화 결과 |
| --- | --- | --- |
| `닥1쳐` | 숫자 끼워 넣기 | `닥쳐` |
| `qkqh` | 한글 자판을 영문으로 입력 | `바보` |
| `ㅋㅋㅋㅋㅋㅋ` | 같은 글자 반복 | `ㅋㅋ` |

### 맥락에 따라 뜻이 바뀌는 말

같은 문장도 앞 대화에 따라 칭찬이 되기도 하고 조롱이 되기도 합니다.

| 앞 대화 | 판정 대상 | 정답 |
| --- | --- | --- |
| 바론을 스틸한 직후 | `와 진짜 잘한다^^` | 정상 |
| 팀원이 연속으로 죽은 직후 | `와 진짜 잘한다^^` | 악성 (조롱) |

<br>

## 처리 흐름

```text
채팅 입력
    ↓
채팅금지 확인
    ↓
정규화
    ↓
1차 필터 ── PASS  → 그대로 표시
    │    └─ BLOCK → 가리고 제재
    ↓
  HOLD
    ↓
LLM 맥락 판정 → 악성이면 가리고 제재
    ↓
채팅 화면과 관리자 대시보드에 반영
```

LLM을 호출하면 응답을 기다려야 하고 비용이 듭니다. 그래서 1차 필터에서 통과와 차단을 먼저 정하고, 보류한 메시지만 LLM으로 판정합니다.

<br>

## 주요 기능

### 01. 정규화

**원문은 그대로 두고 탐지에 쓸 문자열을 만듭니다**

- **끼워 넣은 숫자와 기호 제거**  
  사전에 있는 표현 사이에 끼워 넣은 숫자와 기호를 정리합니다.

- **반복 문자 축약**  
  같은 글자가 여러 번 반복되면 줄입니다.

- **영문 자판 입력을 한글로 변환**  
  한글 자판을 영문 상태로 입력한 문자열을 한글로 바꿉니다.

- **자모 분리**  
  사전과 비슷한 표현을 찾을 때 씁니다.

### 02. 1차 필터

**메시지마다 통과, 차단, 보류 중 하나를 정합니다**

- **BLOCK**  
  허용 표현에 포함된 부분을 빼고 사전과 정확히 맞으면 차단합니다.

- **HOLD**  
  먼저 차단하지 않은 메시지에 유사 표현, 강한 비꼼 신호, 경고 상태 중 하나가 있으면 LLM 판정으로 보냅니다. 약한 비꼼 신호만으로는 보류하지 않습니다.

- **PASS**  
  나머지 메시지는 그대로 보여 줍니다.

### 03. LLM 맥락 판정

**보류한 메시지만 앞 대화와 함께 판정합니다**

- **앞 대화 최대 8줄**  
  판정 대상 앞의 대화를 함께 넣어 비꼬는 말인지 판단합니다.

- **정해진 출력 형식**  
  판정, 유형, 심각도, 이유를 JSON으로 받고 형식을 검증합니다.

- **실패하면 정상 처리**  
  장애 때문에 유저를 잘못 제재하지 않도록, 판정에 실패한 메시지는 정상으로 보여 주고 실패 이유만 남깁니다.

### 04. 제재와 시연 화면

**악성이면 심각도만큼 벌점을 더하고 상태를 정합니다**

| 누적 벌점 | 상태 |
| --- | --- |
| 0~2점 | 정상 |
| 3~5점 | 경고 |
| 6~9점 | 채팅금지 60초, 금지가 끝나면 경고 |
| 10점 이상 | 신고 (채팅금지 60초도 똑같이 적용) |

신고는 대시보드의 상태 표시이며 외부로 신고를 접수하지는 않습니다.

- **채팅 시뮬레이터**  
  발신자와 팀을 골라 채팅을 보냅니다. 메시지를 누르면 판정 결과와 이유를 확인할 수 있습니다.

- **관리자 대시보드**  
  전체 메시지 수, 차단 수, LLM 판정 비율, 평균 처리 시간과 유저별 벌점, 상태, 남은 금지 시간을 봅니다.

<br>

## 실험

단어 사전만 쓸 때, LLM만 쓸 때, 두 방식을 단계로 나눠 쓸 때를 같은 평가 데이터로 비교합니다. 악성 F1, 정상 오탐률, LLM 판정 비율, 처리 시간, 비용을 함께 봅니다.

비교 실험 결과는 아직 미측정입니다. 비교 방법과 평가 조건은 [저장소 README](https://github.com/NLP-4-Team/nlp-final-project#6-실험)에 있습니다.

<br>

## 시연 화면

<img width="720" alt="필터가 차단한 메시지의 판정 상세" src="https://github.com/user-attachments/assets/8955aec5-c07f-498c-b228-ab839298bb25" />

필터가 차단한 메시지의 판정 상세

<img width="720" alt="관리자 대시보드" src="https://github.com/user-attachments/assets/2ea9cffa-3f7b-4c00-808f-0af4e9f0acf7" />

관리자 대시보드의 통계와 유저별 제재 상태

<br>

## 안정성과 예외 처리

| 상황 | 대응 |
| --- | --- |
| API 키 없음, 타임아웃, API 오류 | 정상으로 처리하고 판정 상세에 실패 이유를 보여 줍니다. |
| LLM 응답 형식 오류 | 보정 후에도 검증에 실패하면 한 번 재시도하고, 다시 실패하면 정상으로 처리합니다. |
| 같은 조건의 LLM 판정 | 메시지와 앞 대화, 모델과 프롬프트 설정이 같고 캐시가 있으면 성공한 판정 결과를 다시 씁니다. |
| 채팅금지 중 서버로 들어온 메시지 | 판정하지 않고 거절하며 통계에서 뺍니다. |
| 이전 유저 상태나 대시보드 조회 결과가 늦게 도착 | 더 최근 조회나 채팅 응답, 초기화로 무효가 된 이전 조회 결과는 화면에 반영하지 않습니다. |
| HTML이 들어간 유저 이름 | HTML로 해석하지 않고 글자 그대로 보여 줍니다. |

<br>

## 한계와 사용 범위

- 사전에 있는 단어는 자기 자신에게 한 욕이나 농담도 차단합니다.
- 지금 구현은 사람의 승인 없이 메시지를 가리고 채팅을 막습니다. 실제 서비스에 쓰려면 모더레이터가 판정을 확인하는 절차가 필요합니다.
- 자세한 한계는 [저장소 README](https://github.com/NLP-4-Team/nlp-final-project#8-한계)에 있습니다.

<br>

## Team CleanChat

<table>
<tr>
<th align="center">필터</th>
<th align="center">LLM</th>
<th align="center">제재와 화면</th>
<th align="center">PM</th>
</tr>
<tr>
<td align="center"><a href="https://github.com/2021301057"><img src="https://github.com/2021301057.png" width="100" alt="윤현식 GitHub 프로필" /></a></td>
<td align="center"><a href="https://github.com/jung32111"><img src="https://github.com/jung32111.png" width="100" alt="신정우 GitHub 프로필" /></a></td>
<td align="center"><a href="https://github.com/jominho37"><img src="https://github.com/jominho37.png" width="100" alt="조민호 GitHub 프로필" /></a></td>
<td align="center"><a href="https://github.com/yuupl0125"><img src="https://github.com/yuupl0125.png" width="100" alt="조재호 GitHub 프로필" /></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/2021301057"><b>윤현식</b></a></td>
<td align="center"><a href="https://github.com/jung32111"><b>신정우</b></a></td>
<td align="center"><a href="https://github.com/jominho37"><b>조민호</b></a></td>
<td align="center"><a href="https://github.com/yuupl0125"><b>조재호</b></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/2021301057">@2021301057</a></td>
<td align="center"><a href="https://github.com/jung32111">@jung32111</a></td>
<td align="center"><a href="https://github.com/jominho37">@jominho37</a></td>
<td align="center"><a href="https://github.com/yuupl0125">@yuupl0125</a></td>
</tr>
</table>

<br>

## Tech Stack

### AI와 백엔드

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge)

### 테스트와 배포

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### 화면

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### 협업

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)

<div align="center">

# CleanChat

### 사전으로 먼저 거르고, 보류한 메시지는 맥락과 함께 판정합니다.

**게임 채팅 악성 발언 탐지와 제재**

</div>
