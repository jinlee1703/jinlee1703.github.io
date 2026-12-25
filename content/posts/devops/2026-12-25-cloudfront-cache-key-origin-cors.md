---
title: CloudFront 캐시 키에 Origin을 넣지 않으면 생기는 일
date: '2026-12-25'
category: devops
published: true
description: 같은 화면에서 어떤 이미지는 열리고 어떤 이미지는 CORS 오류로 막혔다. S3는 요청에 Origin 헤더가 있을 때만 CORS 헤더를 붙이는데, CloudFront 캐시 키에는 Origin이 빠져 있었다. Origin 없이 들어온 첫 요청의 응답이 캐시되면서 이후 브라우저 요청까지 막힌 과정과, 원본 요청 정책과 캐시 키의 차이를 정리했다.
---

---

## 0. 작성 배경

&nbsp; 사용자가 올린 이미지를 S3에 저장하고 CloudFront로 내려주는 서비스가 있다. 웹 화면과 이미지는 서로 다른 도메인에서 내려온다.

- 웹 화면: `https://app.example.com`
- 이미지: `https://image.example.com/{경로}/{파일명}.jpg?Expires=...&Signature=...&Key-Pair-Id=...` (CloudFront 서명 URL)

&nbsp; 이 화면은 이미지를 캔버스에 그리고, 사용자가 그 위에 그린 내용과 합쳐 다시 파일로 저장한다. 브라우저는 다른 도메인에서 허락 없이 가져온 이미지가 그려진 캔버스를 파일로 내보내지 못하게 막는다. 그래서 이미지를 가져올 때 다른 도메인에 보내는 요청이라는 표시를 붙이고, 이미지 서버는 응답 헤더(`Access-Control-Allow-Origin`)로 허락해 줘야 한다. 이 규칙을 CORS(Cross-Origin Resource Sharing)라고 한다. 이미지를 화면에 보여 주기만 할 때는 이런 허락이 필요 없다.

<svg class="cc1 cc1-wide" viewBox="0 8 700 348" role="img" aria-labelledby="cc1-t cc1-d" style="max-width:100%;height:auto;font-family:inherit;display:block;margin:1.5rem auto">
<title id="cc1-t">이미지를 캔버스에 그려 저장하는 화면</title>
<desc id="cc1-d">이 화면은 다른 도메인의 이미지를 캔버스 배경으로 그리고, 사용자가 그린 내용과 합쳐 파일로 저장한다. 웹 화면 app.example.com이 image.example.com에 이미지를 요청해 캔버스 배경으로 그리고, 사용자가 펜으로 표시와 서명을 그린 뒤 toBlob으로 합쳐진 이미지 파일을 만든다. 다른 도메인 이미지라 마지막 저장 단계에는 이미지 서버의 허락 헤더가 필요하다.</desc>
<style>.cc1{--cur:#1967d2;--warn:#a35200}.dark .cc1{--cur:#8ab4f8;--warn:#fdd663}.cc1-pen{stroke:var(--cur);fill:none}.cc1-curt{fill:var(--cur)}.cc1-warnt{fill:var(--warn)}.cc1-narrow{display:none}@media (max-width:520px){.cc1-wide{display:none}.cc1-narrow{display:block}}</style>
<defs><marker id="cc1-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<rect x="20" y="14" width="200" height="50" rx="8" fill="currentColor" fill-opacity=".05" stroke="currentColor" stroke-width="1.4"/>
<text x="120" y="36" text-anchor="middle" font-size="12.5" fill="currentColor" font-weight="600">image.example.com</text>
<text x="120" y="53" text-anchor="middle" font-size="11" fill="currentColor" opacity=".7">CloudFront + S3</text>
<rect x="8" y="96" width="684" height="222" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4" opacity=".55"/>
<text x="22" y="114" text-anchor="start" font-size="11.5" fill="currentColor" opacity=".75">웹 화면 app.example.com</text>
<line x1="48" y1="64" x2="48" y2="146" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-a)"/>
<text x="58" y="84" text-anchor="start" font-size="12" fill="currentColor">"이미지 보내 줘"</text>
<text x="120" y="138" text-anchor="middle" font-size="12.5" fill="currentColor" font-weight="600">① 배경 이미지 불러옴</text>
<text x="350" y="138" text-anchor="middle" font-size="12.5" fill="currentColor" font-weight="600">② 펜으로 표시</text>
<text x="580" y="138" text-anchor="middle" font-size="12.5" fill="currentColor" font-weight="600">③ 합쳐서 파일로 저장</text>
<rect x="40" y="150" width="160" height="150" rx="4" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4"/>
<line x1="60" y1="172" x2="180" y2="172" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="60" y1="188" x2="150" y2="188" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="60" y1="204" x2="180" y2="204" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="60" y1="220" x2="150" y2="220" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="60" y1="236" x2="180" y2="236" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<text x="120" y="288" text-anchor="middle" font-size="11" fill="currentColor" opacity=".7">캔버스 배경</text>
<rect x="270" y="150" width="160" height="150" rx="4" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4"/>
<line x1="290" y1="172" x2="410" y2="172" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="290" y1="188" x2="380" y2="188" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="290" y1="204" x2="410" y2="204" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="290" y1="220" x2="380" y2="220" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="290" y1="236" x2="410" y2="236" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<path class="cc1-pen" d="M296,190 l8,8 l16,-18" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
<path class="cc1-pen" d="M340,274 c10.0,-18.0 18.0,-18.0 20.0,0 s12.0,18.0 20.0,0 s10.0,-14.0 22.0,-2.0 s8.0,8.0 26.0,-4.0" stroke-width="2" stroke-linecap="round"/>
<text x="280" y="288" text-anchor="start" font-size="11" class="cc1-curt">사용자 입력</text>
<path d="M510,150 h116 l24,24 v126 h-140 z" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
<path d="M626,150 v24 h24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
<line x1="526" y1="190" x2="622" y2="190" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="526" y1="205" x2="602" y2="205" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="526" y1="220" x2="622" y2="220" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="526" y1="235" x2="602" y2="235" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<path class="cc1-pen" d="M550,260 c8.0,-14.4 14.4,-14.4 16.0,0 s9.6,14.4 16.0,0 s8.0,-11.2 17.6,-1.6 s6.4,6.4 20.8,-3.2" stroke-width="2" stroke-linecap="round"/>
<text x="580" y="290" text-anchor="middle" font-size="11" fill="currentColor" opacity=".7">toBlob() → image.png</text>
<line x1="204" y1="225.0" x2="266" y2="225.0" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-a)"/>
<line x1="434" y1="225.0" x2="504" y2="225.0" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-a)"/>
<text x="350" y="346" text-anchor="middle" font-size="12" class="cc1-warnt">③은 이미지 서버의 허락 헤더(Access-Control-Allow-Origin)가 있어야 가능함</text>
</svg>

<svg class="cc1 cc1-narrow" viewBox="0 8 360 600" role="img" aria-labelledby="cc1-n-t cc1-n-d" style="max-width:100%;height:auto;font-family:inherit;margin:1.5rem auto">
<title id="cc1-n-t">이미지를 캔버스에 그려 저장하는 화면</title>
<desc id="cc1-n-d">이 화면은 다른 도메인의 이미지를 캔버스 배경으로 그리고, 사용자가 그린 내용과 합쳐 파일로 저장한다. 웹 화면 app.example.com이 image.example.com에 이미지를 요청해 캔버스 배경으로 그리고, 사용자가 펜으로 표시와 서명을 그린 뒤 toBlob으로 합쳐진 이미지 파일을 만든다. 다른 도메인 이미지라 마지막 저장 단계에는 이미지 서버의 허락 헤더가 필요하다.</desc>
<defs><marker id="cc1-n-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
<rect x="80" y="14" width="200" height="50" rx="8" fill="currentColor" fill-opacity=".05" stroke="currentColor" stroke-width="1.4"/>
<text x="180" y="36" text-anchor="middle" font-size="12.5" fill="currentColor" font-weight="600">image.example.com</text>
<text x="180" y="53" text-anchor="middle" font-size="11" fill="currentColor" opacity=".7">CloudFront + S3</text>
<rect x="8" y="96" width="344" height="460" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4" opacity=".55"/>
<text x="18" y="112" text-anchor="start" font-size="11.5" fill="currentColor" opacity=".75">웹 화면 app.example.com</text>
<line x1="270" y1="64" x2="270" y2="126" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-n-a)"/>
<text x="280" y="84" text-anchor="start" font-size="12" fill="currentColor">"이미지 보내 줘"</text>
<text x="20" y="146" text-anchor="start" font-size="12.5" fill="currentColor" font-weight="600">① 배경 이미지 불러옴</text>
<rect x="200" y="130" width="140" height="110" rx="4" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4"/>
<line x1="220" y1="152" x2="320" y2="152" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="168" x2="290" y2="168" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="184" x2="320" y2="184" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="200" x2="290" y2="200" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<text x="270" y="230" text-anchor="middle" font-size="11" fill="currentColor" opacity=".7">캔버스 배경</text>
<line x1="270" y1="244" x2="270" y2="266" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-n-a)"/>
<text x="20" y="286" text-anchor="start" font-size="12.5" fill="currentColor" font-weight="600">② 펜으로 표시</text>
<rect x="200" y="270" width="140" height="110" rx="4" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4"/>
<line x1="220" y1="292" x2="320" y2="292" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="308" x2="290" y2="308" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="324" x2="320" y2="324" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="220" y1="340" x2="290" y2="340" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<path class="cc1-pen" d="M220,304 l8,8 l16,-18" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
<path class="cc1-pen" d="M252,366 c8.0,-14.4 14.4,-14.4 16.0,0 s9.6,14.4 16.0,0 s8.0,-11.2 17.6,-1.6 s6.4,6.4 20.8,-3.2" stroke-width="2" stroke-linecap="round"/>
<text x="20" y="306" text-anchor="start" font-size="11" class="cc1-curt">사용자 입력</text>
<line x1="270" y1="384" x2="270" y2="406" stroke="currentColor" stroke-width="1.4" marker-end="url(#cc1-n-a)"/>
<text x="20" y="426" text-anchor="start" font-size="12.5" fill="currentColor" font-weight="600">③ 합쳐서 파일로 저장</text>
<path d="M210,410 h96 l24,24 v86 h-120 z" fill="currentColor" fill-opacity=".04" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
<path d="M306,410 v24 h24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
<line x1="226" y1="450" x2="302" y2="450" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="226" y1="465" x2="282" y2="465" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="226" y1="480" x2="302" y2="480" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<line x1="226" y1="495" x2="282" y2="495" stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity=".22"/>
<path class="cc1-pen" d="M240,502 c7.0,-12.6 12.6,-12.6 14.0,0 s8.4,12.6 14.0,0 s7.0,-9.8 15.4,-1.4 s5.6,5.6 18.2,-2.8" stroke-width="2" stroke-linecap="round"/>
<text x="20" y="446" text-anchor="start" font-size="11" fill="currentColor" opacity=".7">toBlob() → image.png</text>
<text x="180" y="580" text-anchor="middle" font-size="12" class="cc1-warnt">③은 이미지 서버의 허락 헤더</text>
<text x="180" y="598" text-anchor="middle" font-size="12" class="cc1-warnt">(Access-Control-Allow-Origin)가 있어야 가능함</text>
</svg>

&nbsp; 어느 날 일부 이미지만 화면에서 열리지 않는다는 문의가 들어왔다.

## 1. 처음 세운 가설

&nbsp; 한 고객의 화면에서 일부 이미지만 열리지 않았고, 브라우저에서는 CORS 오류가 났다. 같은 화면, 같은 버킷, 같은 CDN인데 이미지마다 결과가 달랐다. 새로 올린 이미지도 아니고, 그동안 문제없이 쓰던 이미지였다.

&nbsp; 이미지마다 결과가 다르니 처음에는 이미지 파일 쪽을 의심했다. 막힌 이미지들의 수정 시각이 비슷해서 한꺼번에 옮겨진 파일인지, 업로드 경로가 달랐는지를 살폈다. 그 고객은 운영 중인 고객이라 데이터를 옮긴 적이 없었다. 원인은 뒤에서 다루는 캐시에 있었다.

&nbsp; CORS 오류였으니 먼저 버킷의 CORS 설정을 봤다.

```yaml
CorsConfiguration:
  CorsRules:
    - AllowedHeaders: ["*"]
      AllowedMethods: [GET, PUT]
      AllowedOrigins: ["*"]
```

&nbsp; 처음에는 이 설정의 허용 메서드를 의심했다. 그런데 막힌 이미지의 응답을 보니 `Access-Control-Allow-Origin` 헤더 자체가 없었다. 설정은 모든 출처를 허용하는데 응답에는 CORS 헤더가 빠져 있었다.

## 2. 원인

&nbsp; 두 가지 동작이 겹쳤다.

1. S3는 요청에 `Origin` 헤더가 있을 때만 CORS 응답 헤더를 붙인다. `Origin`이 없는 요청에는 CORS 헤더 없이 이미지만 돌려준다 (3절 실측).
2. CloudFront 캐시 정책의 캐시 키에 `Origin`이 없었다. 그래서 CloudFront는 `Origin`이 있는 요청과 없는 요청을 같은 캐시 항목으로 취급했다.

```yaml
CloudFrontCachePolicy:
  Type: AWS::CloudFront::CachePolicy
  Properties:
    CachePolicyConfig:
      ParametersInCacheKeyAndForwardedToOrigin:
        HeadersConfig:
          HeaderBehavior: 'none'   # 캐시 키에 헤더를 하나도 넣지 않음
        QueryStringsConfig:
          QueryStringBehavior: 'all'
```

&nbsp; 이 상태에서 어떤 객체에 `Origin` 없는 요청이 먼저 들어오면, CloudFront는 CORS 헤더가 없는 응답을 캐시한다. 그 뒤 브라우저가 `Origin`을 붙여 요청해도 캐시 키가 같으므로 CloudFront는 S3까지 가지 않고 캐시된 응답을 돌려준다. 브라우저는 `Access-Control-Allow-Origin`이 없는 응답을 받고 막는다.

&nbsp; 이 화면은 이미지를 아래처럼 불러온다.

```ts
export const fetchImage = (url: string): Promise<HTMLImageElement> => {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.onload = () => resolve(img);
    img.onerror = () => reject(new Error(`Failed to load image: ${url}`));
    img.src = url;
  });
};
```

&nbsp; `crossOrigin = 'anonymous'`는 쿠키 같은 로그인 정보 없이 다른 도메인 요청을 보내라는 뜻이다. 브라우저는 요청에 `Origin` 헤더를 붙이고, 응답에 `Access-Control-Allow-Origin`이 없으면 이미지를 아예 버린다. 캔버스에 그리기도 전에 `onerror`로 끝나므로, 화면에서는 이미지가 열리지 않는다.

&nbsp; 이미지 접근 권한은 URL의 서명이 증명하므로 쿠키가 필요 없다. 쿠키를 함께 보내는 값(`'use-credentials'`)을 쓰면 서버가 `*` 대신 요청한 도메인을 정확히 적어서 허락해야 하는데, 버킷 설정은 모든 도메인(`*`)을 허락하는 방식이다.

&nbsp; 그런데 서명 URL이 마음에 걸렸다. CloudFront 캐시 키에는 쿼리 문자열이 전부 들어가고(`QueryStringBehavior: 'all'`), 서버는 화면이 이미지를 요청할 때마다 `Expires`를 "지금부터 5분 뒤"로 새로 잡아 서명 URL을 만든다. 서명 파라미터까지 캐시 키에 들어간다면 URL마다 캐시 항목이 달라서, 한 번 오염된 응답이 다른 사용자에게 갈 수 없다. 그런데 문제는 새로고침해도, 다른 사용자가 열어도 계속됐고, 쿼리 없이 경로로만 무효화했더니 풀렸다. 서명 파라미터(`Expires`, `Signature`, `Key-Pair-Id`)는 캐시 항목을 나누지 않았다고 볼 수 있다. AWS 문서는 이 파라미터들을 원본에 넘기기 전에 제거한다고만 적고 있고, 캐시 키에서 빠지는지는 적혀 있지 않다. 원본 응답 단계의 로그를 보면 같은 이미지가 원본에서 다시 읽힌 횟수가 하루 한 번 안팎이었다. 이미지를 열 때마다 서명 URL이 바뀌는데도 그랬으니, 서명 파라미터가 캐시 항목을 나눴다면 열 때마다 원본을 다시 읽었을 것이다. 3절에서 서명이 다른 URL 두 개로 직접 확인했다.

```mermaid
sequenceDiagram
    participant X as Origin 없는 요청
    participant B as 브라우저(app.example.com)
    participant CF as CloudFront
    participant S3 as S3

    X->>CF: GET /image.jpg (Origin 없음)
    CF->>S3: 캐시 MISS, 원본 요청
    S3-->>CF: 200, CORS 헤더 없음
    Note over CF: 캐시 키에 Origin이 없어<br/>이 응답을 모든 요청에 재사용
    CF-->>X: 200

    B->>CF: GET /image.jpg (Origin: app.example.com)
    CF-->>B: 캐시 HIT, CORS 헤더 없음
    Note over B: CORS 오류
```

&nbsp; 캐시는 객체마다 따로 쌓이므로, 같은 화면에서도 어떤 이미지는 막히고 어떤 이미지는 열릴 수 있다. 처음에 이미지 파일을 의심한 것도 이 때문이었다.

### 그동안 문제가 없었던 이유

&nbsp; 정상적인 사용 흐름에서는 우리 화면의 브라우저만 이미지를 요청한다. 이 화면은 `crossOrigin`을 지정해 요청하므로 요청에 항상 `Origin`이 붙는다. 그래서 `Origin` 없는 요청이 먼저 들어와 캐시될 일이 거의 없다.

&nbsp; 첫 요청이 어디서 왔는지 확인하려 했지만 CloudFront 접근 로그가 꺼져 있었다. 남아 있던 단서는 이미지 리사이저(Lambda@Edge, 원본 응답 단계)가 호출될 때마다 찍는 요청 경로 로그였다. 이 함수는 캐시 MISS로 원본에 다녀올 때만 실행되므로, 사실상 MISS 기록으로 쓸 수 있었다.

&nbsp; 문의가 들어오기 약 4시간 전, 그 고객의 이미지 약 90장이 2초 간격으로 차례로 원본에서 읽힌 기록이 있었다. 언어별 이미지 묶음 전체를 목록 순서대로 훑은 모양이었다. 사람이 화면을 보며 여는 속도는 아니어서, 자동화된 도구가 이미지를 차례로 읽었다고 추정했다. 이 로그에는 요청 헤더가 없어서 이 요청들에 `Origin`이 없었는지는 확인할 수 없다.

### 원본 요청 정책과 캐시 정책의 차이

&nbsp; 조사하면서 헷갈렸던 부분이 있다. 원본 요청 정책(Origin Request Policy)에는 이미 `origin`이 들어 있었다.

```yaml
CloudFrontOriginRequestPolicy:
  Type: AWS::CloudFront::OriginRequestPolicy
  Properties:
    OriginRequestPolicyConfig:
      HeadersConfig:
        HeaderBehavior: 'whitelist'
        Headers:
          - 'origin'
          - 'access-control-request-headers'
          - 'access-control-request-method'
```

&nbsp; 원본 요청 정책은 캐시 MISS일 때 원본(S3)에 무엇을 넘길지 정한다. 캐시 정책은 무엇으로 캐시 항목을 나눌지 정한다. 원본 요청 정책에만 헤더를 넣으면 S3는 `Origin`을 받아 올바르게 응답하지만, CloudFront는 그 응답을 캐시한 뒤 `Origin` 유무와 상관없이 같은 응답을 재사용한다. 캐시 정책에 넣은 헤더는 캐시 키에도 들어가고 원본에도 전달된다.

| | 원본 요청 정책 | 캐시 정책 |
|---|---|---|
| 정하는 것 | MISS일 때 원본에 넘길 값 | 캐시 항목을 나누는 값(캐시 키) |
| 여기에만 Origin이 있을 때 | S3는 Origin을 받는다 | CloudFront 캐시는 Origin을 구분하지 못한다 |

## 3. 해결과 검증

&nbsp; 캐시 정책의 캐시 키에 `origin`을 넣었다.

```diff
           HeadersConfig:
-            HeaderBehavior: 'none'
+            HeaderBehavior: 'whitelist'
+            Headers:
+              - 'origin'
```

&nbsp; 이제 CloudFront는 `Origin` 없는 요청의 응답과 `Origin`이 있는 요청의 응답을 다른 캐시 항목으로 저장한다. 이미 캐시된 응답은 정책을 바꿔도 남아 있으므로 무효화가 필요했다. 범위를 좁혀서 진행했다.

1. 문제가 된 이미지 하나만 무효화하고 화면에서 열리는지 확인했다.
2. 해당 고객의 경로 전체를 무효화했다.
3. 전체 경로를 무효화했다.

&nbsp; 수정한 설정이 적용된 환경에서 같은 이미지에 대해 서명 URL 두 개(A, B)를 만들었다. `Expires`가 7초 다르므로 `Signature`도 다르다. 각 URL에 `Origin`을 붙이고 빼서 차례로 요청하고 응답 헤더를 봤다.

```bash
show() {
  curl -s -o /dev/null -D - "$@" \
    | grep -i -E "^HTTP|access-control-allow-origin|x-cache|^vary"
}
show -H "Origin: https://app.example.com" "$A"   # 1
show -H "Origin: https://app.example.com" "$A"   # 2
show "$A"                                        # 3
show "$A"                                        # 4
show -H "Origin: https://app.example.com" "$B"   # 5
show "$B"                                        # 6
```

| 순서 | URL | Origin | 상태 | `Access-Control-Allow-Origin` | `Vary` | `X-Cache` |
|---|---|---|---|---|---|---|
| 1 | A | 있음 | 200 | `*` | `Origin` | Miss from cloudfront |
| 2 | A | 있음 | 200 | `*` | `Origin` | Hit from cloudfront |
| 3 | A | 없음 | 200 | 없음 | 없음 | Miss from cloudfront |
| 4 | A | 없음 | 200 | 없음 | 없음 | Hit from cloudfront |
| 5 | B | 있음 | 200 | `*` | `Origin` | Hit from cloudfront |
| 6 | B | 없음 | 200 | 없음 | 없음 | Hit from cloudfront |

&nbsp; 이 표에서 세 가지를 읽을 수 있다.

- 3번은 원본(S3)까지 다녀온 응답인데 `Access-Control-Allow-Origin`이 없다. S3는 `Origin`이 없는 요청에는 CORS 헤더를 붙이지 않는다. `Origin`이 있는 응답에는 `Vary: Origin`도 붙여, 응답이 `Origin`에 따라 달라진다는 것을 알려 준다.
- 2번이 Hit인데 3번은 Miss다. 캐시 키에 `Origin`이 들어가서, `Origin` 유무에 따라 캐시 항목이 따로 저장됐다.
- B는 처음 요청인데 5번과 6번이 모두 Hit이다. CloudFront는 서명 파라미터가 달라도 같은 캐시 항목을 쓴다. 서명 파라미터는 캐시 키에 들어가지 않는다.

&nbsp; 수정 전 상태는 이미 설정을 고쳐서 다시 재현하지 않았다. 수정 전에는 3번의 응답이 캐시되면 1번처럼 `Origin`을 붙인 요청도 같은 항목을 받아, `Access-Control-Allow-Origin` 없는 Hit 응답이 돌아왔을 것이다.

### 돌아보며 따져 본 다른 방법

&nbsp; 고친 뒤 이 일을 정리하면서, 캐시 키에 `Origin`을 넣는 것 말고 다른 방법은 없었는지 두 가지를 따져 봤다.

&nbsp; 첫째는 `Origin` 없는 요청을 막는 방법이다. 이번 문제의 출발점이 `Origin` 없는 요청이었으니, CloudFront Function이나 WAF로 이런 요청을 거르면 캐시가 오염될 일도 없다. 하지만 `Origin` 없는 요청 대부분은 정상 요청이다. 브라우저는 `crossOrigin` 없이 `<img>`로 이미지를 띄울 때나 이미지를 새 탭에서 열 때 `Origin`을 붙이지 않는다. 막으면 캔버스를 쓰지 않는 다른 화면의 이미지까지 깨진다. 막아도 보안은 나아지지 않는다. `Origin`은 요청하는 쪽이 정하는 헤더라 자동화 도구는 아무 값이나 붙여 통과할 수 있다. 이 이미지의 접근 권한은 서명 URL이 이미 지키고 있다. CORS는 브라우저가 다른 도메인의 응답을 스크립트에 넘겨도 되는지 정하는 규칙이라, 접근을 막는 장치로 쓸 수 없다. 고쳐야 할 곳은 서로 다른 응답을 한 캐시 항목에 담은 설정이었다.

&nbsp; 둘째는 CloudFront가 응답에 CORS 헤더를 직접 붙이게 하는 방법이다. 응답 헤더 정책(Response Headers Policy)을 쓰면 원본 응답과 별개로 `Access-Control-Allow-Origin`을 붙일 수 있다. AWS가 미리 만들어 둔 `SimpleCORS` 정책은 단순 CORS 요청의 응답에 `Access-Control-Allow-Origin: *`를 붙인다. 이 정책은 캐시에서 꺼내 보내는 응답에도 적용되므로, CORS 헤더 없는 응답이 캐시돼 있어도 브라우저는 허락 헤더를 받는다. 캐시를 `Origin`별로 나누지 않아도 되니 같은 이미지가 두 벌 캐시되지도 않는다.

| 방법 | 장점 | 대가 |
|---|---|---|
| 캐시 키에 `Origin` 추가 | 설정 한 줄로 원인을 직접 고침, AWS 문서의 CORS 안내와 같음 | 같은 이미지가 `Origin` 유무별로 따로 캐시됨 |
| `Origin` 없는 요청 차단 | 없음 | 정상 이미지 표시가 깨짐, `Origin`을 붙이면 통과하므로 보안 효과 없음 |
| 응답 헤더 정책으로 CORS 헤더 추가 | 캐시를 나누지 않음, 원본 응답과 상관없이 헤더가 붙음 | 정책 리소스가 하나 늘어남, 원본이 보낸 CORS 헤더와 겹칠 때의 우선순위를 따로 정해야 함 |

&nbsp; 당시에는 캐시 키에 `Origin`을 넣는 쪽으로 고쳤다. 버킷의 CORS 설정이 모든 출처(`*`)를 허용하는 지금 구조라면 응답 헤더 정책을 써도 된다.

## 정리

- S3 CORS 응답은 `Origin`에 따라 달라진다. 이렇게 원본 응답이 요청 헤더에 따라 달라지면 CloudFront 캐시 정책에서 그 헤더를 캐시 키에 넣어야 한다.
- CloudFront에서 원본에 헤더를 넘기는 것(원본 요청 정책)과 그 헤더로 캐시를 나누는 것(캐시 정책)은 별개 설정이다.
- 같은 기능에서 일부 객체만 실패하면 객체마다 따로 쌓이는 상태(이번에는 캐시)를 먼저 의심해 본다.
- 캐시 설정을 고친 뒤에는 CloudFront에 이미 쌓인 응답을 무효화해야 한다. 한 건, 일부 경로, 전체 순서로 넓히면 확인하면서 진행할 수 있다.
- 이번에는 접근 로그가 없어서 첫 요청의 출처를 추정으로만 남겼다. 캐시 문제를 추적하려면 요청 헤더가 남는 접근 로그가 있어야 한다.

## 느낀 점

&nbsp; 올해 하반기에는 버전을 올리는 작업이 많았다. Spring Boot 3.5의 무료 보안 지원이 끝나 20여 개 백엔드 서비스를 4.1로 올렸고([Spring Boot 3.5에서 4.1로 올리며 만난 것들](/web/2026-10-10-spring-boot-4-migration/)), 얼마 뒤에는 Node.js의 Brotli 압축 해제 취약점 때문에 Node 서비스들의 버전을 한꺼번에 올렸다. 둘 다 보안 패치를 계속 받으려고 한 작업이었다.

&nbsp; 이번에는 라이브러리 취약점 때문이 아니었다. CloudFront 캐시 정책이 "이 URL은 우리 화면의 브라우저만 연다"고 가정하고 있었다. 평소에는 이 가정대로 우리 화면만 이미지를 요청했다. 그런데 사람이 열 수 없는 속도로 이미지 90장을 차례로 읽은 요청이 먼저 들어오면서 이 가정이 맞지 않게 됐다. 조사하던 날에도 메신저에 이미지 URL을 올리자 몇 분 안에 미국과 일본 쪽 리전에서 같은 이미지를 읽은 기록이 남았다. 링크 미리보기나 조사에 쓴 도구가 연 것으로 보인다.

&nbsp; AI 도구가 사람 대신 화면을 훑고 링크를 열어 보는 일이 흔해지면서, 설계할 때 생각하지 못한 곳에서 요청이 들어올 수 있다. 이번에는 응답이 섞여 이미지가 안 열리는 장애로 끝났다. 그런데 같은 경로로 서명 URL이 외부 도구에 그대로 넘어간다는 점은 보안 문제로도 볼 수 있다. 이번 서명 URL은 5분이면 만료돼 노출 범위가 좁았지만, 만료 시간이 길었다면 그 시간 동안 누구나 이미지를 열 수 있었다.


## 참고

- [Amazon CloudFront, Cache content based on request headers (CORS 설정 절)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/header-caching.html#header-caching-web-cors)
  - "To configure CloudFront to cache responses based on CORS, you must configure CloudFront to forward headers by using a cache policy."
- [Amazon CloudFront, Understand the cache key](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html)
  - 원본 요청에는 넣되 캐시 키에는 넣지 않을 값은 원본 요청 정책으로 넘기라는 설명.
- [Amazon CloudFront, Understand cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html)
  - 캐시 키에 넣은 값은 원본 요청에도 자동으로 들어간다는 설명.
- [Amazon CloudFront, Query string parameters for signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html)
  - 서명 파라미터를 원본에 넘기기 전에 제거한다는 설명.
- [Amazon CloudFront, Use managed response headers policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html)
  - `SimpleCORS`가 단순 CORS 요청의 응답에 `Access-Control-Allow-Origin: *`를 붙인다는 설명.
- [Amazon CloudFront, Add or remove HTTP headers in CloudFront responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/adding-response-headers.html)
  - 캐시에서 내보내는 응답과 원본에서 받은 응답 모두에 헤더를 적용한다는 설명.
- [Amazon S3, Using cross-origin resource sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html)
