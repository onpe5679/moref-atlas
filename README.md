# SPS Atlas Workbench

SPS Atlas는 이미지·영상·웹 레퍼런스를 한곳에 모아 검토하는 Windows 작업대입니다. 라이브러리에서 자료를 찾고, 보드에서 카드와 메모를 나란히 배치해 비교할 수 있습니다.

## 시스템 요구 사항

- Windows 11 x64 권장. 동봉된 Qt 런타임의 Windows 10 지원 범위는 1809 이상이며, 이 ZIP의 Windows 10 실행은 별도 검증이 필요합니다.
- 브라우저 연동에는 PC용 Chrome 또는 Edge와 인터넷 연결이 필요합니다. 앱 안 웹 재생에는 Microsoft Edge WebView2 Runtime이 필요할 수 있습니다.
- 기본 실행에 필요한 Qt와 Visual C++ 런타임은 동봉되어 있습니다.

## 이전 판에서 올라오기

실행 중인 Atlas를 닫고 새 폴더에 압축을 푼 뒤 새 `00-Atlas 실행.exe`를 여세요. 설정과 보드는 그대로 이어집니다. `atlas-launcher.ini`를 만들어 쓰셨다면 그 파일과 데이터 폴더도 새 폴더로 옮기세요. 브라우저 확장은 새 폴더의 `browser-extension`으로 다시 로드하세요.

## 설치, 브라우저 연결, 보내기

1. 릴리스 ZIP을 새 폴더에 모두 압축 해제하세요. 폴더 안에서 `00-Atlas 실행.exe` 또는 `SPSAtlasWorkbench.exe`를 엽니다.
2. Atlas의 **파일 → 웹에서 가져오기 → 브라우저 확장 연결 → 확장 폴더 열기**를 선택하세요. Chrome의 `chrome://extensions` 또는 Edge의 `edge://extensions`에서 개발자 모드를 켜고 **압축해제된 확장 프로그램 로드**로 동봉된 `browser-extension` 폴더를 선택합니다. 연결이 필요하면 확장 ID를 Atlas 연결 화면에 넣고 **연결 복구**를 누릅니다. 확장을 새로고침한 뒤 **연결 확인**을 누르세요.
3. Atlas의 **파일 → 웹에서 가져오기 → 브라우저 수집**에서 쓰기 가능한 로컬 라이브러리를 열고 **이 창에서 받기**를 켜세요.
4. MoRef에서 공개 작품 상세를 엽니다. 포털의 **Atlas로 보내기** 버튼이 표시되면 해당 버튼을, 표시되지 않으면 브라우저 툴바의 Atlas 확장 팝업에서 **Atlas로 보내기**를 선택하세요.
5. Atlas에서 라이브러리 저장을 확인한 뒤 필요한 작품을 보드에 올리세요. 수신 안내와 라이브러리 저장 결과는 각각 표시됩니다.

한 번에 작품 한 편을 링크로 저장합니다. 원본 영상과 After Effects 프로젝트는 생성되지 않습니다. 포털 버튼의 제공 상태는 MoRef 안내에서 확인할 수 있습니다. [MoRef Atlas 안내](https://moref.co/tools/atlas)

## SHA-256 확인

ZIP과 릴리스의 `SHA256SUMS`를 같은 폴더에 놓고, PowerShell에서 실제 ZIP 파일 이름을 넣어 비교하세요. 두 값이 같으면 다운로드한 파일이 체크섬과 일치합니다.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\SPSAtlasWorkbench-20261229-win-x64.zip'
Get-Content -LiteralPath '.\SHA256SUMS'
```

## English

SPS Atlas is a Windows workbench for collecting and reviewing image, video, and web references. Find materials in a Library and compare cards and notes side by side on a Board.

### System requirements

- Windows 11 x64 is recommended. The bundled Qt runtime supports Windows 10 version 1809 or later. This ZIP has yet to be verified on Windows 10.
- Browser integration requires desktop Chrome or Edge and an internet connection. In-app web playback may require the Microsoft Edge WebView2 Runtime.
- The Qt and Visual C++ runtimes for basic startup are included.

### Updating from an earlier build

Close Atlas, extract the ZIP into a new folder, and run the new `00-Atlas 실행.exe`. Settings and Boards carry over. If you made an `atlas-launcher.ini`, move it and its data folder along. Load the browser extension again from the new `browser-extension` folder.

### Install, connect, and send

1. Extract the entire release ZIP into a new folder. Run `00-Atlas 실행.exe` or `SPSAtlasWorkbench.exe` from the extracted folder.
2. In Atlas, open **File → From the web → Connect browser extension → Open extension folder**. In Chrome's `chrome://extensions` or Edge's `edge://extensions`, enable **Developer mode**, choose **Load unpacked**, and select the bundled `browser-extension` folder. If setup needs repair, paste the extension ID into Atlas and choose **Repair connection**. Reload the extension, then choose **Check connections**.
3. In **File → From the web → Browser collection**, open a writable local Library and enable **Receive browser captures in this Atlas window**.
4. Open a published work on MoRef. Choose **Send to Atlas** on the detail page when available, or use **Send to Atlas** in the browser toolbar extension.
5. Check the saved item in the Atlas Library, then add it to a Board if needed. The receipt and the save result appear separately.

Atlas saves one work at a time as a link. Sending creates neither a video download nor an After Effects project. See the portal for the availability of its Send button. [MoRef Atlas guide](https://moref.co/tools/atlas?lang=en)

### Verify the SHA-256 checksum

Place the ZIP and the release's `SHA256SUMS` in the same folder. Run the PowerShell commands above with the downloaded ZIP filename and compare the resulting hash with the manifest.
