# minimal-live-caption
OBS에서 실시간 라이브 자막 오버레이를 사용할 수 있게 도와주는 간단 index.html 파일입니다.

유료 서비스 없이도 생각보다 괜찮은 품질로 실시간 자막을 사용할 수 있어 공유합니다.

## 사용 방법

1. Chrome 설정에서 `실시간 자막` 활성화  
2. `index.html` 실행 후 `start` 버튼 클릭  
3. 마이크 권한 허용  
4. OBS에서 `화면 캡쳐(Window Capture)` 로 자막 창 선택  

## 한계점

```javascript
gain.gain.value = 0;
```

으로 완전히 음소거하면 자막 인식이 멈춥니다.  
브라우저가 인식하는 소리와 실제 출력되는 소리를 분리하는 방법 아시는 분 있으면 코멘트 부탁드립니다.

# minimal-live-caption

A simple `index.html` file that helps create real-time live subtitle overlays for OBS.

Surprisingly decent real-time captions can be achieved without paid services, so I wanted to share this method.

## Usage

1. Enable `Live Caption` in Chrome settings  
2. Run `index.html` and click the `start` button  
3. Allow microphone access  
4. In OBS, add `Window Capture` and select the caption window  

## Limitation

```javascript
gain.gain.value = 0;
```

If fully muted, caption recognition stops working.  

If anyone knows how to separate:
- audio recognized by the browser
- actual speaker output audio

please leave a comment.
