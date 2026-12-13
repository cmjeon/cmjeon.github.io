---
title: "왜 여러 API를 호출하는 화면에서만 토큰 갱신이 실패할까?"
categories:
  - "개발하며 든 생각"
tags:
  - "Flutter"
  - "refresh token"
  - "토큰 갱신"
---

## 요약

- 여러 API를 동시에 호출하는 화면에서 만료된 access token을 사용하면 호출마다 토큰 갱신 요청이 나감
- 인증 서버는 갱신할 때 access token과 refresh token을 새로 주고, 기존의 refresh token은 폐기함. 그래서 두 번째 갱신 요청은 이미 폐기된 refresh token을 써서 갱신 실패로 판단되고, 이로 인해 사용자가 로그아웃될 수 있었음
- 갱신을 맡는 객체가 진행 중인 갱신을 들고 있게 하고, 갱신이 끝나기 전에 후속 요청이 오면 대기 후 갱신 결과를 함께 받게 하여 문제를 해결함

<!--more-->

## 원인: 두 번째 갱신은 폐기된 refresh token을 썼음

- [북펀치 앱](https://bookpunch.ymjm.kr/)에서는 Dio(Flutter에서 많이 쓰는 HTTP 클라이언트)의 인터셉터가 401(인증 실패 응답)을 받으면 토큰을 갱신하고 원래 요청을 다시 보냄
- access token이 만료된 채로 여러 API를 동시에 호출하는 화면에 들어가면, 요청마다 401을 받고 각자 갱신 요청을 보냄
- 인증 서버는 첫 번째 갱신 요청이 들어오면 새 refresh token을 주고, 기존의 refresh token은 폐기함
- 두 번째 갱신은 기존의 refresh token, 즉 이미 폐기된 refresh token을 써서 실패함. 앱은 이걸 갱신 실패로 보고 사용자를 로그아웃시킴
- 사용한 refresh token을 바로 폐기하는 건 rotation이라는 방식임. refresh token이 유출되어도 한 번밖에 못 쓰게 하려는 것임

## 선택지: 요청을 한 줄로 세울까, 갱신만 하나로 합칠까

- 첫 번째로, 요청을 들어온 순서대로 하나씩 처리하는 `QueuedInterceptor`로 인터셉터를 바꾸는 방법을 생각해 볼 수 있음. 그러면 두 번째 갱신은 첫 번째 갱신이 받아 온 새 refresh token을 쓰게 되어 실패하지 않음
- 이 방법은 다른 요청을 기다리게 하는 코드를 따로 짜지 않아도 되지만, 갱신은 여전히 요청 수만큼 일어나고, 갱신이 아닌 다른 요청도 인터셉터를 하나씩 지나가게 됨
- 두 번째로 갱신 요청을 하나로 합치는 방법도 있음. 갱신이 이미 진행 중이면 새로 시작하지 않고 그 결과를 함께 기다리게 함
- 이 방법은 갱신 경로만 바뀌고 나머지 요청은 지금처럼 동시에 나감. 대신 진행 중인 갱신을 한 곳에 보관하고 있어야 함
- 서버 쪽에서 직전 refresh token을 몇 초 더 받아 주는 유예 기간(grace period)을 두는 방법도 있지만, 이번 문제는 앱이 갱신을 여러 번 보내서 생긴 것이라 앱에서 처리하기로 함

## 결정: 진행 중인 갱신을 함께 기다리게 함

- 갱신이 한 번으로 줄고, 바뀌는 범위도 갱신 경로에 제한되는 두 번째 방법을 고름. 갱신은 인증 상태를 관리하는 객체(예: `TokenRefresher`)에 맡김
- `TokenRefresher`는 진행 중인 갱신의 Future(나중에 끝나는 작업의 결과를 담는 객체)를 저장해 두고, 갱신이 끝나기 전에 다른 요청이 오면 같은 결과를 기다리게 함. 갱신이 끝나면 저장해 둔 Future를 비움

```dart
class TokenRefresher {
  Future<Tokens>? _refreshing;

  Future<Tokens> refresh() {
    // 이미 갱신 중이면 새로 시작하지 않고 같은 결과를 기다림
    return _refreshing ??= _requestNewTokens()
        .whenComplete(() => _refreshing = null);
  }

  Future<Tokens> _requestNewTokens() async {
    // refresh token으로 새 토큰 쌍을 받아 저장하고 돌려줌 (생략)
    throw UnimplementedError();
  }
}
```

- 이제 요청 다섯 개가 동시에 401을 받아도 첫 번째 요청만 갱신 요청을 보내고, 나머지 요청은 첫 번째 갱신 요청에 합류해 같은 응답을 받음
- Dart는 Node.js 같은 싱글 스레드 방식이라 한 번에 코드 하나만 실행하고, `await`에서 기다릴 때만 다른 코드로 넘어감. `refresh()`에는 중간에 `await`가 없어서 여러 요청이 동시에 불러도 하나씩 차례로 실행되고, 뒤의 요청은 앞 요청이 저장해 둔 갱신을 반드시 보게 됨
- 진행 중인 갱신이 있으면 합류하고 없으면 새로 시작하며, 갱신이 실패하면 기다리던 요청이 모두 같은 실패를 받음. Spring `@Transactional`의 기본 전파(REQUIRED)와 비슷한 모습임
- access token이 만료된 뒤 API를 불러 보니, 서버에서 refresh token 교체가 한 번만 일어났음

## 참고

- [RFC 9700: Best Current Practice for OAuth 2.0 Security (T. Lodderstedt 외, 2025-01)](https://www.rfc-editor.org/rfc/rfc9700)
- [Refresh Token Rotation (Auth0 공식 문서)](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation)
