# 해상교통 안전경로 예측 시스템

> 출발·도착 항구를 고르면 **거리만 보는 최소경로**와 **교통·사고위험·날씨를 반영한 안전경로**를 지도에 함께 그려 주는 출항 전 계획 도구

![Java](https://img.shields.io/badge/Java_17-437291?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## 한눈에 보기

| 구분        | 내용                                                                     |
| ----------- | ------------------------------------------------------------------------ |
| 팀·기간     | Hello_World 4인 · 2026.10.17 ~ 11.12 (4주)                                |
| **내 담당** | **바다 격자 · 위험도 · 최소경로 안전경로 찾기**                          |
| 기술        | Java 17 · Spring Boot · MyBatis · MariaDB · Leaflet · Python(numpy)       |
| 작업일지    | [Notion](https://scratched-ceramic-15c.notion.site/40090bcc7b0780409d99e0e6757d8e30) |

**바다를 격자로 나누고, 칸마다 위험도를 매긴 뒤, 그 위에서 경로를 찾습니다.** 거리만 보는 최소경로와 위험을 피해 가는 안전경로를 한 번에 구해 지도에 겹쳐 그립니다. 예보(오늘~모레)를 보고 출항 전에 계획을 세우는 도구입니다.

## 내가 담당한 부분

| 기능 | 하는 일 | 파일 |
| --- | --- | --- |
| **바다&nbsp;격자** | 해안선을 500m 칸으로 잘라 육지와 섬을 가려냅니다. | [`SeaGrid.java`](Navigate/src/main/java/com/green/Navigate/route/service/SeaGrid.java) |
| **위험도&nbsp;조립** | 교통·사고위험 예보·기상으로 칸마다 점수를 계산합니다. | [`RiskMap.java`](Navigate/src/main/java/com/green/Navigate/route/service/RiskMap.java) |
| **경로&nbsp;탐색** | A\* 로 길을 찾고, 계단 경로를 직선으로 만듭니다. | [`AStar.java`](Navigate/src/main/java/com/green/Navigate/route/service/AStar.java) |
| **최소·안전&nbsp;경로** | α만 바꿔 두 번 돌리고, 결과를 캐시에 저장합니다. | [`RouteService.java`](Navigate/src/main/java/com/green/Navigate/route/service/RouteService.java) |
| **경로&nbsp;표시** | 지도에 최소경로와 안전경로를 그려 사이드바에서 비교합니다. | [`route.js`](Navigate/src/main/resources/static/js/route.js) |

## 프로젝트 화면

<picture><img src="docs/route-screen.png" alt="경로 탐색 — 군산항 → 제주항" width="900"></picture>

**군산항 → 제주항.** 회색 점선이 최소경로, 파란 실선이 안전경로입니다. 최소경로는 완도항 앞의 붉은 칸을 그대로 지나가고, 안전경로는 그 서쪽으로 비켜 갑니다.

**12km(3.8%) 더 돌아가는 대신 위험 노출이 25.2 → 14.0 으로 44.4% 줄었습니다.** 시간은 30분 늘었습니다.

<picture><img src="docs/demo-route.gif" alt="경로 탐색 — 울산항 → 완도항" width="900"></picture>

**울산항 → 완도항.** 다른 항로에서도 같은 식으로 갈립니다. 5.8km 더 가는 대신 위험 노출이 23.9 → 15.5 로 35.1% 줄고, **고위험 구간은 3km 에서 0km 가 됩니다.** 시간은 18분 늘었습니다.

<picture><img src="docs/demo-risk.gif" alt="위험 격자 — 교통현황과 안전진단" width="900"></picture>

노랑·주황·빨강 칸은 **사고위험 예보 등급**(보통·주의·경계)입니다. 보라색은 선박이 있는 칸으로, 교통량을 나타냅니다. 두 가지와 기상이 위험도를 계산하는 세 입력입니다.

## 핵심 코드

<table>
<thead><tr><th width="185">주제</th><th>판단</th><th width="150">코드</th></tr></thead>
<tbody>
<tr><td nowrap><b>경로가 바다인지 검사</b></td><td>경로 위에 점을 찍어 보는 대신 <b>경로가 밟고 지나는 칸을 하나씩 전부</b> 확인합니다. 점 사이에 좁은 육지가 끼면 그냥 지나치기 때문입니다.</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/AStar.java#L262"><code>AStar.java:262</code></a></td></tr>
<tr><td nowrap><b>대각선 이동</b></td><td>양옆 두 칸이 <b>모두 바다일 때만</b> 허용했습니다.<br>그렇지 않으면 두 육지 사이를 비스듬히 뚫고 지나갑니다.</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/AStar.java#L126"><code>AStar.java:126</code></a></td></tr>
<tr><td nowrap><b>항구 둘레 5km</b></td><td>위험 가중치를 거리에 비례해 줄였습니다. 항구 앞은 배가 몰려 위험도가 높은데 그대로 두면 항만을 빙 돌아 진입합니다. <b>경로를 고를 때만 적용되고 지도 위험도는 그대로입니다.</b></td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/AStar.java#L183"><code>AStar.java:183</code></a></td></tr>
<tr><td nowrap><b>항구를 바다 칸으로</b></td><td>그냥 통과 가능한 칸이 아니라 <b>큰 바다에 이어진 칸</b>만 골랐습니다. 아니면 마산항처럼 2칸짜리로 끊긴 만 안쪽이 잡혀 경로를 못 찾습니다 (마산항은 큰 바다까지 7.1km).</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/SeaGrid.java#L266"><code>SeaGrid.java:266</code></a></td></tr>
<tr><td nowrap><b>날씨 점수</b></td><td>파고 2m 와 4m 가 2배 위험한 게 아닙니다. <b>한계의 절반(2m)까지는 0점</b>, 거기서 운항 한계(4m)까지 비례해 올라가 1에서 멈춥니다. 풍속도 같은 방식(10 → 20m/s)입니다.</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/RiskMap.java#L233"><code>RiskMap.java:233</code></a></td></tr>
<tr><td nowrap><b>안전경로 비용</b></td><td><code>거리 × (1 + α × 위험도)</code>, α = 3 으로 뒀습니다. 위험한 칸을 <b>막지 않고 비싸게</b> 만들어 A* 가 알아서 고르게 했습니다.</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/RouteService.java#L49"><code>RouteService.java:49</code></a></td></tr>
<tr><td nowrap><b>최소경로 캐시 저장</b></td><td>거리만 보기 때문에 <b>출항 시각과 무관합니다.</b> 한 번 찾아 두고 재사용해서, 시각을 바꿔 볼 때 응답 시간이 절반으로 줄었습니다.</td><td nowrap><a href="Navigate/src/main/java/com/green/Navigate/route/service/RouteService.java#L175"><code>RouteService.java:175</code></a></td></tr>
</tbody>
</table>

## 문제 해결

**1. 경로가 계단처럼 꺾였습니다**

A\* 는 칸 단위로 움직여서 결과가 계단 모양으로 나옵니다. 꺾인 점을 줄이려면 직선으로 이을 수 있는 가장 먼 점을 찾아야 하는데, **가까운 쪽부터 한 칸씩 늘려 가면 육지에 처음 걸리는 곳에서 멈춥니다.** 그 너머에 더 멀리 이을 수 있는 점이 있어도 보지 못합니다.

```
가까운 쪽부터 :  ●─●─●─✕              처음 걸리는 곳에서 멈춘다
끝에서부터    :  ●───────────────●     그 너머까지 이어진다
```

**맨 끝에서부터 거꾸로 따져 가장 먼 점을 먼저 찾도록** 바꿨습니다. 울산항 → 제주항이 13km 짧아졌습니다. → [`AStar.java:228`](Navigate/src/main/java/com/green/Navigate/route/service/AStar.java#L228)

**2. 내륙에 있는 무역항**

서울항은 한강 여의도 부근이라 바다까지 29km 이고 그 사이가 전부 육지입니다. 무역항 31곳 중 서울항만 경로를 만들 수 없습니다.
**항구 이름을 코드에 적어 두지 않고 격자로 판정**했습니다. 주변 15km 안에 큰 바다에 이어진 칸이 없으면 경로 없음으로 답합니다. 나중에 다른 내륙 항만이 늘어도 그대로 걸러집니다. → [`SeaGrid.java:266`](Navigate/src/main/java/com/green/Navigate/route/service/SeaGrid.java#L266)

**3. 뒤늦은 응답이 새 결과를 덮어썼습니다**

'내일'을 고르고 이어서 '06시'를 고르니 **화면 라벨은 06시인데 실제로 쓴 예보는 15시**였습니다.

```
① '내일' 클릭 → 요청 A(15시) 출발
② '06시' 클릭 → 요청 B(06시) 출발
③ B 먼저 도착 → 화면에 그림
④ A 늦게 도착 → B를 덮어씀        ← 라벨과 내용이 어긋남
```

경로 계산이 몇 초 걸리고 시각마다 시간이 달라서 생긴 일입니다. **요청마다 번호를 매기고 가장 마지막 요청의 응답만 그리도록** 했습니다. → [`route.js:25`](Navigate/src/main/resources/static/js/route.js#L25)

## 경로 찾기 알고리즘

<picture><img src="docs/astar-vs-dijkstra.png" alt="A* 와 다익스트라가 살펴본 범위" width="900"></picture>

부산항 → 목포항에서 **두 알고리즘이 실제로 살펴본 범위**입니다 (주황색). 찾아낸 경로는 같은데, A\* 가 탐색 범위도 작고 탐색 속도도 빠릅니다.

| 항목            | A\*                            | 다익스트라                 |
| --------------- | ------------------------------ | -------------------------- |
| 살펴본 범위      | 목적지 쪽으로 먼저 뻗습니다.    | 사방으로 고르게 퍼집니다.   |
| 걸린 시간        | **0.82초**                     | 3.24초                     |

## 데이터를 다루는 방식

바다 격자는 2.2MB 짜리 파일 하나를 서버가 뜰 때 메모리에 올려 두고 씁니다. DB 에는 **항구 좌표 한 표만** 둡니다.

사고위험·혼잡 예보는 **3시간 간격**으로 나옵니다. 같은 구간이면 그날 처음 한 번만 받아 두고 다시 씁니다.

최소경로도 같은 이유로 한 번 계산해 메모리에 담아 두고, 쌓인 수가 한도를 넘으면 비웁니다.

> API 키와 항만 영상 주소는 이용 조건에 따라 저장소에 포함하지 않았습니다.

## 보완할 점

- **육지 통과가 0% 는 아닙니다.** 0.136% 가 남아 있어 그대로 항해에 쓸 수 있는 수준이 아닙니다.
- **사고다발 26칸은 가중치를 고를 때 정답지로만** 썼고 경로 비용에는 직접 넣지 못했습니다. 좌초 87곳은 지도 표시만 합니다.
- **α = 3 과 항구 5km 는 검증하지 못한 값**입니다. 가중치(0.5·0.3·0.2)는 채점해서 골랐지만 이 둘은 그러지 못했습니다.
- 속도는 12노트 고정이라 **시간 표시에만** 쓰입니다. 경로와 위험 비교 결과는 이 값과 무관합니다.
- 수심은 2차원 격자라 깊이 축 자체가 없습니다.

## 배운 점

1. **기준 하나로 통과했다고 끝이 아닙니다.** 2.5km 격자로는 육지 통과가 0건이었지만, 110m 해안선에 올려 놓고 다시 재니 3~16% 가 육지 위였습니다. 결과를 화면에 그려 눈으로 확인하는 과정이 필요했습니다.
2. **정확도가 높다고 좋은 게 아니었습니다.** 정확도 77.3% 는 전부 무사고로 찍어도 나오는 점수였습니다.
3. **기준이 없는 값도 근거를 만들 수 있습니다.** 가중치는 어디에도 기준이 없어 감으로 정했는데, 사고다발 26칸을 정답지로 삼아 11가지 조합을 채점해 골랐습니다. 가려내는 확률이 79.8% 에서 85.6% 로 올랐습니다.

