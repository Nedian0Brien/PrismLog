# PrismLog

- iOS v2는 `ios/`의 SwiftUI 앱이다. [설계와 인계](docs/ios-v2/HANDOFF.md)를 읽는다. 파일 추가·이동 후 `ios/`에서 `xcodegen generate`를 실행한다. 앱과 위젯의 빌드 번호를 맞춘다.
- [README의 iOS 테스트](README.md)에 따라 PrismLog 스킴으로 검사하고 iPhone Duo의 접힌 화면과 펼친 화면을 확인한다.
- 웹은 루트에서 `npm run lint`, `npm run smoke`, `npm run build`로 검사한다. [배포](DEPLOY.md)는 코드 변경이 있고 운영 반영을 승인받았을 때만 진행한다. 이슈를 게시할 때는 승인을 받고 제목과 본문을 한국어로 쓴다.
