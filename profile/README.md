<div align="center">

# CleanChat

<img width="720" alt="CleanChat 배너. 채팅 시뮬레이터의 판정 상세 화면과 팀원 이름" src="banner.png" />

### 바꿔 쓴 욕설부터 비꼬는 말까지

**게임 채팅 악성 발언을 맥락과 함께 판정하고 제재합니다**

[**저장소**](https://github.com/NLP-4-Team/nlp-final-project) | [**사용 방법**](https://github.com/NLP-4-Team/nlp-final-project#6-사용-방법) | [**위키**](https://github.com/NLP-4-Team/nlp-final-project/wiki)

</div>

<br>

## 프로젝트 소개

**CleanChat**은 게임 채팅의 악성 발언을 찾아 가리고, 쌓인 벌점에 따라 단계별로 제재합니다.

채팅 시뮬레이터에서 메시지를 보내고, 판정 이유와 제재 상태를 화면에서 바로 확인할 수 있습니다.

<br>

## 문제 정의

### 욕은 사전을 피해 가고, 조롱에는 욕이 없습니다

게임 채팅의 악성 발언은 금지어 목록만으로 막기 어렵습니다.  
플레이어는 글자 사이에 숫자를 끼우거나 영문 자판으로 욕을 치고, 욕 한마디 없이 상대를 비꼽니다.

#### 사전을 피해 가는 욕

| 입력 | 바꾼 방법 | 원래 단어 |
| --- | --- | --- |
| `닥1쳐` | 숫자 끼워 넣기 | `닥쳐` |
| `qkqh` | 한글 자판을 영문으로 입력 | `바보` |
| `ㅋㅋㅋㅋㅋㅋ` | 같은 글자 반복 | `ㅋㅋ` |

CleanChat은 끼워 넣은 숫자와 기호를 지우고, 영문 자판으로 친 글자를 한글로 바꾼 뒤 사전과 비교합니다.  
이 과정을 정규화라고 부릅니다.  
바꾼 결과가 사전에 있는 욕과 맞을 때만 바로 차단하며, 바꾼 문자열은 판정에만 씁니다.

#### 욕이 없는 조롱

| 앞 대화 | 판정 대상 | 정답 |
| --- | --- | --- |
| 바론을 스틸한 직후 | `와 진짜 잘한다^^` | 정상 |
| 팀원이 연속으로 죽은 직후 | `와 진짜 잘한다^^` | 악성 (조롱) |

같은 문장이라도 앞 대화에 따라 칭찬이 되고 조롱이 됩니다.  
CleanChat은 이런 메시지를 앞 대화와 함께 판정합니다.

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

모든 메시지를 LLM에 보내면 메시지마다 응답을 기다려야 하고 비용도 듭니다.  
그래서 1차 필터가 사전으로 판단할 수 있는 메시지는 바로 통과시키거나 차단하고,  
사전과 비슷한 표현이나 비꼼 신호가 있는 메시지처럼 더 살펴봐야 하는 메시지만 LLM에 보냅니다.

<br>

## 주요 기능

### 01. 정규화

**`닥1쳐`도 `닥쳐`로 읽습니다**

- **끼워 넣은 숫자와 기호 지우기**  
  `닥1쳐`, `ㅅ ㅂ`처럼 글자 사이에 넣은 숫자, 기호, 띄어쓰기를 지웁니다.

- **영문 자판으로 친 욕 되돌리기**  
  `qkqh`처럼 한글 자판을 영문 상태로 친 글자를 한글로 바꿉니다.

- **반복 문자 줄이기**  
  `ㅋㅋㅋㅋㅋㅋ`처럼 늘여 쓴 글자를 줄여 같은 말로 봅니다.

- **게임 용어는 그대로**  
  `1ㄷ1`, `10킬 3데스`, `gg`처럼 숫자가 섞인 게임 표현은 바꾸지 않습니다.

### 02. 1차 필터

**사전으로 판단할 수 있는 메시지는 LLM 없이 바로 처리합니다**

- **차단 (BLOCK)**  
  사전에 있는 욕과 정확히 맞으면 바로 가립니다.

- **보류 (HOLD)**  
  바로 차단하지 않은 메시지 중 사전과 비슷한 표현, `^^`나 `잘한다` 같은 비꼼 신호, 경고받은 유저의 메시지는 LLM에 넘깁니다.

- **통과 (PASS)**  
  나머지는 그대로 보여 줍니다.

- **욕처럼 보이는 칭찬은 차단에서 제외**  
  `개잘함`, `킬각` 같은 게임 은어는 그 표현만으로 차단하지 않습니다.

### 03. LLM 맥락 판정

**같은 "잘한다^^"도 앞 대화를 보고 칭찬인지 조롱인지 판정합니다**

- **앞 대화 최대 8줄**  
  누가 어떤 상황에서 한 말인지 앞 대화를 함께 읽습니다.

- **유형과 심각도까지**  
  욕설, 패드립, 성별·지역 비하, 조롱 중 무엇인지와 심각도, 판단 이유를 함께 받습니다.

- **판정에 실패해도 잘못 제재하지 않음**  
  응답을 받지 못하거나, 형식을 보정하고 한 번 다시 물어도 맞지 않으면 정상으로 처리하고 실패 이유를 남깁니다.

### 04. 제재

**악성 메시지마다 심각도만큼 벌점이 쌓이고, 벌점에 따라 상태가 바뀝니다**

예를 들어 사전에 있는 욕을 두 번 보내면 3점씩 쌓여 6점이 되고, 60초 동안 채팅할 수 없습니다.

| 누적 벌점 | 상태 | 달라지는 것 |
| --- | --- | --- |
| 0~2점 | 정상 | 없음 |
| 3~5점 | 경고 | 사전으로 바로 차단되지 않은 메시지는 LLM이 한 번 더 확인 |
| 6~9점 | 채팅금지 | 60초 동안 채팅을 막고, 풀리면 경고로 돌아감 |
| 10점 이상 | 신고 | 대시보드에 신고 대상으로 표시, 60초 채팅금지도 함께 적용 |

벌점은 시간이 지나도 줄지 않습니다. 신고는 대시보드의 표시이며 외부로 접수하지는 않습니다.

### 05. 시연 화면

**메시지를 보내고 판정 이유와 제재 상태를 바로 확인합니다**

- **채팅 시뮬레이터**  
  메시지를 보내고, 누르면 왜 그렇게 판정했는지 바로 봅니다.

  <img width="720" alt="차단된 메시지의 판정 결과와 이유" src="https://github.com/user-attachments/assets/8955aec5-c07f-498c-b228-ab839298bb25" />

- **채팅금지 중 입력 잠금**  
  금지된 유저는 입력창이 잠기고 남은 시간이 보입니다.

- **관리자 대시보드**  
  채팅 통계와 유저별 제재 상태를 한 화면에서 봅니다.

  <img width="720" alt="관리자 대시보드의 채팅 통계와 유저별 제재 상태" src="https://github.com/user-attachments/assets/2ea9cffa-3f7b-4c00-808f-0af4e9f0acf7" />

<br>

## 실험

CleanChat을 사전만 쓰는 방식, LLM만 쓰는 방식과 같은 데이터로 비교합니다.

결과는 아직 측정하지 않았습니다. 비교 방법과 지표는 [저장소 README](https://github.com/NLP-4-Team/nlp-final-project#5-실험)에 있습니다.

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
- 자세한 한계는 [저장소 README](https://github.com/NLP-4-Team/nlp-final-project#7-한계)에 있습니다.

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

### 바꿔 쓴 글자보다 그 말의 의도를 봅니다

**게임 채팅 악성 발언 탐지와 제재**

</div>
