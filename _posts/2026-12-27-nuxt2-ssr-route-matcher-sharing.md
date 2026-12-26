---
title: "Nuxt 2 SSR 요청 간에 라우트 매처를 공유해 메모리 할당 줄이기"
date: 2026-12-27 00:13:17 +0900
categories: [일일 회고]
origin: agent-collected
description: "Nuxt 2 SSR 서버가 요청마다 다시 만들던 다국어 라우트 매처를 프로세스에서 공유해 할당량을 줄이고, 공유 레코드에 남던 요청별 상태를 없앤 과정을 정리합니다."
---

같은 라우트 2,364개를 SSR 요청이 들어올 때마다 다시 컴파일해야 할까요? 레거시 Nuxt 2 서버가 메모리 한도에 걸려 재시작되는 문제를 살펴보면서, 요청 한 번이 어떤 메모리를 할당하는지부터 측정했습니다. 시뮬레이션에서 단순한 페이지 하나를 렌더링할 때 약 23.5MB가 할당되었는데, 그중 약 10MB가 URL에 맞는 라우트를 찾는 vue-router의 **라우트 매처**{: .key}를 만드는 데 쓰이고 있었습니다. 매처를 공유한 뒤에는 같은 페이지의 할당량이 14.9MB로 약 8.6MB 줄었습니다.

<figure>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/dev-articles/assets/2026-12-27-nuxt2-ssr-route-matcher-sharing-01-dark.png">
<img src="/dev-articles/assets/2026-12-27-nuxt2-ssr-route-matcher-sharing-01-light.png" alt="변경 전에는 SSR 요청마다 라우트 2,364개를 등록하고 정규식으로 컴파일했지만, 변경 후에는 서버 프로세스에서 한 번 만든 라우트 매처를 요청별 라우터가 함께 사용합니다. 단순 페이지의 요청당 할당량은 23.5MB에서 14.9MB로 줄었습니다.">
</picture>
<figcaption>SSR 요청마다 만들던 라우트 매처를 서버 프로세스에서 공유하도록 바꾼 전후입니다.</figcaption>
</figure>

라우트 목록은 빌드할 때 정해지고 모든 요청에서 같았습니다. 그래서 서버 프로세스에서 라우트를 찾는 객체를 한 번만 만들어 공유하도록 바꿨는데요. 처음 구현에서는 라우팅 결과가 같았지만, 리뷰 과정에서 공유 객체에 끝난 요청의 페이지 인스턴스가 남는다는 점을 발견했습니다. 이 글에서는 공유 방법과 함께 그 상태를 없앤 과정을 정리합니다.

## 요청마다 반복되는 다국어 라우트 컴파일

Nuxt 2.18.1은 요청 사이에 상태가 섞이지 않도록 요청마다 앱과 라우터를 새로 만듭니다. [Nuxt의 router.js 템플릿](https://github.com/nuxt/nuxt/blob/v2.18.1/packages/vue-app/template/router.js)을 보면 라우트 목록이 담긴 `routerOptions`는 모듈 수준에 있지만, `createRouter()`는 호출될 때마다 `new Router()`를 실행합니다.

[vue-router 3.6.5의 생성자](https://github.com/vuejs/vue-router/blob/v3.6.5/src/router.js)는 이때 `createMatcher()`를 호출합니다. [vue-router의 라우트 맵 생성 코드](https://github.com/vuejs/vue-router/blob/v3.6.5/src/create-route-map.js)는 라우트마다 레코드를 만들고, 경로를 path-to-regexp로 정규식 변환합니다. 라우트 목록이 그대로여도 이 결과를 요청이 끝날 때마다 버리고 다음 요청에서 다시 만들고 있었습니다.

라우트가 많았던 이유는 다국어 설정입니다. [@nuxtjs/i18n 7.3.1의 기본 전략](https://github.com/nuxt-modules/i18n/blob/v7.3.1/src/helpers/constants.js#L41)인 `prefix_except_default`는 기본 언어를 제외한 언어의 URL 앞에 언어 코드를 붙입니다. [이 버전의 라우트 생성 코드](https://github.com/nuxt-modules/i18n/blob/v7.3.1/src/helpers/routes.js)는 페이지마다 지원하는 언어 수만큼 라우트를 만들기 때문에, 언어 6개에서 언어당 394개씩 모두 2,364개가 되었습니다.

## URL을 유지하면서 라우팅 비용을 줄이는 방법

라우트 수 자체를 줄이는 방법도 비교했습니다. 언어 전략을 `no_prefix`로 바꾸면 라우트가 6분의 1로 줄어들지만, 기존 언어별 URL이 바뀌어서 검색 결과나 외부에서 인용한 URL이 깨집니다. [경로별 부분배포](/dev-articles/2026/11/20/partial-deploy-by-path-in-nuxt4-monorepo/)로 Nuxt 4에 옮긴 페이지를 Nuxt 2에서 없애는 방법도 있었는데, 줄어드는 라우트가 약 7%에 그치고 문제가 생겼을 때 Nuxt 2로 되돌릴 수 없게 됩니다.

새로운 버전의 i18n에는 라우트를 합치는 기능도 있습니다. [@nuxtjs/i18n 10.8.0의 compactRoutes](https://github.com/nuxt-modules/i18n/blob/v10.8.0/docs/content/docs/02.guide/91.new-features.md#compact-routes)는 언어별 라우트를 `/:locale(en|fr|ja)/about` 같은 정규식 라우트 하나로 합치는 실험적 옵션입니다. 다만 이 서버에서 쓰는 [@nuxtjs/i18n 7.3.1의 옵션](https://github.com/nuxt-modules/i18n/blob/v7.3.1/types/index.d.ts)에는 이 기능이 없고, [10.8.0은 Nuxt 3 이상을 요구](https://github.com/nuxt-modules/i18n/blob/v10.8.0/src/module.ts#L56-L60)하기 때문에 Nuxt 2 서버에서는 쓸 수 없습니다.

그래서 **저는 라우트 목록과 URL, 페이지 코드를 유지하면서 모든 요청에 공통인 컴파일 비용을 줄이는 매처 공유를 선택했습니다.**

## Nuxt 2 빌드 훅으로 서버 매처 공유하기

[vue-router 3.6.5의 생성자](https://github.com/vuejs/vue-router/blob/v3.6.5/src/router.js)는 넘겨받은 라우트 목록으로 매처를 직접 만들기 때문에, 미리 만든 매처를 생성자 옵션으로 넘길 수 없습니다. 그래서 [Nuxt 2.18.1의 build:templates 훅](https://github.com/nuxt/nuxt/blob/v2.18.1/packages/builder/src/builder.js#L522-L530)을 쓰는 작은 모듈을 만들어, 빌드할 때 `router.js` 템플릿의 라우터 생성 부분을 바꿨습니다. 템플릿에서 바꿀 구문이 정확히 한 번 나오지 않으면 빌드가 멈추게 해서, Nuxt를 업데이트한 뒤 변경이 빠진 채 배포되는 일을 막았습니다.

사내 코드 대신, 게시글에서 보여 드리기 위해 같은 구조를 가진 작은 예시를 새로 만들었습니다. 아래 코드는 Vue 2.7.16과 vue-router 3.6.5 기준이며, `Router`는 vue-router이고 `Parent`와 `Child`는 중첩된 페이지 컴포넌트입니다. 브라우저는 보통 `history` 또는 `hash` 모드를 쓰지만, 이 예시는 Node에서 단독으로 실행하기 위해 `mode: 'abstract'`를 썼습니다. Nuxt에 적용할 때는 `isServer` 대신 `process.server`를 쓰고 실제 라우트 목록을 넘기면 됩니다.

```js
const routes = [
  {
    path: '/articles',
    component: Parent,
    children: [{ path: '', component: Child }]
  },
  {
    path: '/en/articles',
    component: Parent,
    children: [{ path: '', component: Child }]
  }
];

const { match, getRoutes } = new Router({ mode: 'abstract', routes }).matcher;

const blockRouteChange = () => {
  throw new Error('Shared routes are fixed');
};
const shared = {
  match,
  getRoutes,
  addRoute: blockRouteChange,
  addRoutes: blockRouteChange
};

function createRequestRouter(isServer = true) {
  if (!isServer) return new Router({ mode: 'abstract', routes });
  const router = new Router({ mode: 'abstract', routes: [] });
  router.options.routes = routes;
  router.matcher = shared;
  return router;
}
```

서버 요청의 라우터는 빈 라우트 목록으로 만들어서 생성자의 컴파일을 건너뛰고, 그다음 모듈 수준에서 만든 매처를 `router.matcher`에 지정합니다. `router.options.routes`를 읽는 다른 코드를 위해 원래 라우트 목록은 다시 넣어 두었습니다. 클라이언트는 라우터를 한 번만 만들기 때문에 기존 방식을 유지했습니다.

공유 매처는 특정 요청과 관계없는 라우터에서 꺼냈습니다. 첫 요청의 라우터에서 매처를 가져오면 그 요청의 객체를 계속 참조할 수 있기 때문입니다. [vue-router 3.6.5의 매처](https://github.com/vuejs/vue-router/blob/v3.6.5/src/create-matcher.js)는 라우터 옵션 중 [쿼리를 해석하는 parseQuery](https://github.com/vuejs/vue-router/blob/v3.6.5/src/util/location.js#L55)와 [쿼리를 문자열로 만드는 stringifyQuery](https://github.com/vuejs/vue-router/blob/v3.6.5/src/util/route.js)만 사용하고, 두 옵션은 모든 요청에서 같았습니다.

한 요청에서 라우트를 추가하면 다른 요청에도 그 라우트가 보이므로, 공유 매처의 `addRoute`와 `addRoutes`는 예외를 던지게 했습니다. 적용 전에 앱과 사용 중인 모듈에 런타임 라우트 추가 호출이 없는 것도 확인했습니다. 매처는 프로세스 메모리에만 있어서, 새 버전을 배포하면 새 프로세스가 새 라우트 목록으로 다시 만듭니다. **라우터는 요청마다 새로 만들고, 고정된 매처만 프로세스에서 공유합니다.**

다만 위 코드는 매처를 공유하는 부분만 보여 줍니다. 실제 적용에서는 이 코드에 다음 절의 처리를 추가했습니다.

## 공유 라우트 레코드에 남는 인스턴스와 콜백

라우트 목록이 고정되어 있어도 라우트 레코드 전체가 읽기 전용인 것은 아니었습니다. 코드 리뷰에서 렌더링 중에 레코드에 기록되는 **요청별 상태**{: .key}를 지적받았고, 확인해 보니 두 필드가 있었습니다.

첫째는 `instances`입니다. [vue-router 3.6.5의 RouterView](https://github.com/vuejs/vue-router/blob/v3.6.5/src/components/view.js)는 페이지 컴포넌트에 등록 함수를 넘기고, [컴포넌트가 생성될 때](https://github.com/vuejs/vue-router/blob/v3.6.5/src/install.js) 해당 레코드의 `instances`에 자기 자신을 기록합니다. 이 값은 컴포넌트가 `destroyed`될 때 해제되는데 서버 렌더링에서는 그 과정이 없어서, 마지막 요청의 페이지 인스턴스와 그에 연결된 앱, 스토어가 프로세스에 남았습니다.

둘째는 `enteredCbs`입니다. [beforeRouteEnter에서 next에 콜백을 넘기면](https://github.com/vuejs/vue-router/blob/v3.6.5/src/history/base.js) vue-router는 그 콜백을 레코드의 `enteredCbs`에 추가합니다. Nuxt 2는 [초기 라우트 이동을 마친 뒤](https://github.com/nuxt/nuxt/blob/v2.18.1/packages/vue-app/template/index.js) [Vue 앱을 생성](https://github.com/nuxt/nuxt/blob/v2.18.1/packages/vue-app/template/server.js)하므로, 이동이 끝났을 때 `router.app`이 없어 콜백을 정리하는 `handleRouteEntered`가 실행되지 않습니다. [Vue 2.7.16의 SSR 렌더러](https://github.com/vuejs/vue/blob/v2.7.16/packages/server-renderer/src/render.ts#L192-L204)도 이 함수를 부르는 vnode의 `init` 훅을 실행하지 않습니다. 그래서 이런 콜백을 쓰는 페이지는 요청마다 콜백이 쌓였습니다.

서버에서는 두 필드를 읽을 필요가 없었습니다. Nuxt 2에서 `instances`를 읽는 [getMatchedComponentsInstances](https://github.com/nuxt/nuxt/blob/v2.18.1/packages/vue-app/template/utils.js)는 클라이언트 내비게이션과 새로고침에서 쓰입니다.

그래서 공유 매처를 만들 때 두 필드를 기록하려는 값을 저장하지 않는 `Proxy`로 바꿨습니다. `enteredCbs`는 `set` 트랩이 아니라 `get` 트랩으로 콜백을 버리는데, 읽을 때마다 새 빈 배열을 돌려주기 때문에 `push`로 추가한 콜백이 레코드에 남지 않습니다. 응답이 끝난 뒤 필드를 비우는 방식은 동시에 처리 중인 다른 요청의 값까지 지울 수 있는데, 처음부터 저장하지 않으면 요청끼리 영향을 주지 않습니다.

```js
function dropWrites(read) {
  return new Proxy({}, {
    get: read,
    set: () => true,
    defineProperty: () => true,
    deleteProperty: () => true
  });
}

const seen = new Set();
for (let record of shared.getRoutes()) {
  while (record && !seen.has(record)) {
    seen.add(record);
    record.instances = dropWrites(() => undefined);
    record.enteredCbs = dropWrites(() => []);
    record = record.parent;
  }
}
```

처음에는 `getRoutes()`가 돌려주는 레코드만 바꿨는데, 두 번째 리뷰에서 부모 레코드가 빠질 수 있다는 지적을 받았습니다. 부모와 자식 라우트가 같은 경로로 등록되면 [vue-router는 먼저 등록된 레코드 하나만 경로 목록에 넣습니다](https://github.com/vuejs/vue-router/blob/v3.6.5/src/create-route-map.js). 그래도 [매칭 결과에는 parent를 따라 부모 레코드가 포함](https://github.com/vuejs/vue-router/blob/v3.6.5/src/util/route.js)됩니다. 그래서 `getRoutes()`의 각 레코드에서 `parent`를 끝까지 따라가도록 고쳤습니다.

이 처리는 서버 전용 공유 매처에만 적용합니다. 클라이언트에서 같은 처리를 하면 브라우저에서 실행되어야 하는 `beforeRouteEnter` 콜백과 페이지 새로고침이 동작하지 않게 됩니다.

## 동시 요청에서의 잔여 상태와 할당량 비교

위 예시를 바탕으로 중첩 라우트에 동시 요청 10개를 보내 렌더링했습니다. 매처만 공유했을 때는 인스턴스 4개와 콜백 10개가 남았고, 두 필드의 쓰기를 버리도록 바꾼 뒤에는 둘 다 0개였으며 렌더링된 HTML은 같았습니다. 실제 변경을 검토할 때도 모듈이 생성한 라우터 코드로 200개 요청을 50개씩 동시에 렌더링했고, 수정 전 콜백 100개와 인스턴스 3개가 수정 후 모두 0개가 되었습니다.

라우팅 결과는 기존 매처와 공유 매처에 같은 경로를 넣어 비교했습니다. 언어 접두사, 쿼리, 해시, 별칭, 404 등을 포함한 29,595건의 비교에서 차이가 없었습니다. 배포 뒤에는 테스트 서버와 운영 서버의 19개 경로를 대조해 라우팅 결과가 같은 것을 확인했고, 차단된 `addRoute` 호출도 없었습니다.

할당량은 같은 시뮬레이션 환경에서 같은 페이지와 같은 스크립트로 변경 전후를 측정했습니다. 아래 값은 공유 레코드 처리를 추가하기 전, 매처 공유만 적용한 상태에서 측정한 결과입니다. 공유 레코드 처리는 서버 프로세스가 시작할 때 매처를 만들면서 한 번만 실행되며, 이 처리를 추가한 뒤에는 위에서 설명한 200개 요청으로 남은 인스턴스와 콜백, 렌더링된 HTML을 확인했습니다.

| 페이지 | 변경 전 요청당 할당 | 변경 후 요청당 할당 |
|---|---:|---:|
| 비로그인 홈 | 23.5MB | 14.9MB |
| 비로그인 상세 페이지 | 23.8MB | 14.4MB |
| 로그인 목록 페이지 | 46.3MB | 36.6MB |

측정한 14개 페이지 모두에서 요청당 할당량이 8.6~9.7MB 줄었습니다. 여기서 할당량은 렌더링 중 새로 만든 객체의 누적 크기이고, 프로세스가 기본적으로 유지하는 힙은 그대로였습니다. 동시 요청 20개를 처리하는 동안 살아 있던 힙도 14개 중 12개 페이지에서 줄었습니다.

운영 배포에는 다른 메모리 개선 작업도 함께 포함되었기 때문에, 운영 지표만으로 이 변경의 몫을 나눌 수는 없습니다. **이 변경만의 효과는 시뮬레이션에서 따로 측정한 값으로 판단했습니다.**

## SSR 공유 객체를 적용하기 전의 점검 기준

SSR에서 객체를 공유하려면 객체를 만드는 코드와 함께, 내비게이션과 렌더링 중에 그 객체에 값을 쓰는 코드도 확인해야 한다고 봅니다. 특히 라이브러리 내부 객체를 공유할 때는 HTML이 같은지만 비교해서는 남아 있는 참조를 찾기 어렵습니다. 중첩 라우트와 `beforeRouteEnter`를 포함한 페이지에 동시 요청을 보내고, 공유 레코드에 남은 값을 직접 세어 보니 차이를 확인할 수 있었습니다.

<figure>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/dev-articles/assets/2026-12-27-nuxt2-ssr-route-matcher-sharing-02-dark.png">
<img src="/dev-articles/assets/2026-12-27-nuxt2-ssr-route-matcher-sharing-02-light.png" alt="SSR 라우트 매처를 공유하기 전 점검 항목. 라우트 목록이 빌드 때 고정되는지, 런타임 라우트 추가를 막았는지, 부모를 포함한 모든 라우트 레코드에 요청별 인스턴스와 콜백이 남지 않는지, 동시 요청에서 HTML과 라우팅 결과가 같은지 확인합니다.">
</picture>
<figcaption>SSR 서버에서 라우트 매처를 공유할 때 확인할 항목입니다.</figcaption>
</figure>

라우트 목록이 빌드 때 고정된 Nuxt 2 서버라면, 요청별 상태를 분리하는 조건으로 라우트 매처를 프로세스에서 공유해 반복되는 할당을 줄일 수 있습니다. 브라우저에서 반복되는 렌더링 비용을 줄인 사례는 [보이지 않는 UI를 상호작용 시점에 붙인 글](/dev-articles/2026/11/20/mount-hidden-ui-on-interaction/)에 정리했습니다.
