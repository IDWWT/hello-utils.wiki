### 설정 X

```sh
2024-03-01 13:08:11  ✓ Ready in 5.1s
2024-03-01 13:08:46  ○ Compiling / ...
2024-03-01 13:09:01  ✓ Compiled / in 16.3s (2087 modules)
2024-03-01 13:09:05  ○ Compiling /not-found ...
```



### `swcMinify: true`

```sh
2024-03-01 13:10:02  ✓ Ready in 3.7s
2024-03-01 13:10:10  ○ Compiling / ...
2024-03-01 13:10:24  ✓ Compiled / in 14.8s (2087 modules)
2024-03-01 13:10:28  ○ Compiling /favicon.ico ...
2024-03-01 13:10:33  ✓ Compiled /favicon.ico in 5.1s (2119 modules)
```

* next.config.js에서 설정 가능

```js
const nextConfig = {
  swcMinify: true,
};

export default nextConfig;
```

* https://nextjs.org/docs/messages/swc-minify-enabled



### `next dev --turbo`

```sh
2024-03-01 13:11:38  ✓ Ready in 2.1s
2024-03-01 13:11:43  ○ Compiling / ...
2024-03-01 13:11:54  ✓ Compiled / in 11.4s
2024-03-01 13:11:56  ○ Compiling /_error ...
2024-03-01 13:11:57  ✓ Compiled /_error in 1524ms
```

* package.json 파일에서 설정 가능. 단, turbo 모드는 아직까지 실험적이며 dev 모드에서만 실행 가능함

```json
"scripts": {
  "dev": "next dev --turbo",
},
```

* https://nextjs.org/docs/architecture/turbopack



| 빌드 옵션          | 준비 시간 | index 페이지 렌더링 시간 |
| ------------------ | --------- | ------------------------ |
| 설정 X             | 5.1s      | 16.3s                    |
| `swcMinify: true`  | 3.7s      | 14.8s                    |
| `next dev --turbo` | 2.1s      | 11.4s                    |

* `next dev --turbo` 는 development 에서 사용하고, `swcMinify: true` 는 production 에서 사용하기 위해 둘 다 설정하기로 함
