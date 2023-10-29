# VsCode

## 설정

### 디버그로 시작할때 콘솔창 안뜨게

launch.json
```json
// "console":"externalTerminal"
```
`"console":"externalTerminal` 기본값은 `internalConsole`임

### Region Viewer

맥스스크립트에 적용

설정에 다음을 추가
```json
"maxscript": {
"start": "^\\s*--\\s*#?region\\b(?<name>.*)",
"end": "\\s&--\\s*#?endregion\\b"
}
```

## 기능

### 대소문자 변경
ctrl + shift + p : 대문자, case, 소문자
> ![image](https://github.com/nobodyoutside/nobodyoutside/assets/19432509/9e3d6b06-d624-4523-8c3b-f5fcf9ef3f84)

### 주소 변환
확장기능 : [url-encoder]

> URL Decode Selected Text



[url-encoder]: <https://marketplace.visualstudio.com/items?itemName=lrwx00t.url-encoder>