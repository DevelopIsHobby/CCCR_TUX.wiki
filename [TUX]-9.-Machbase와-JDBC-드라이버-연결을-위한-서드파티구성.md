
#Machbase Neo
마크베이스는 기본으로 클라이언트용으로 제공하는것과, 개발용으로 sdk 다운 두개를 제공한다.
해당 SDK의 경우 깃헙에도 릴리즈가 제대로 되지않아 직접 기술지원 요청해서 받았다.
sdk를 받은후 /lib나 /3rd-party 폴더를 보면 파이썬모듈을 설치할수있는 서드파티, jdbc드라이버를 구동해주는 .so 파일을 확인가능하다.

```
## machbase neo 최신버전 8.0.25. 단 yaml로 이미 받았기에 대체한다
https://docs.machbase.com/neo/releases/ 

## SDK 다운로드 - 리눅스
https://github.com/machbase/packages/releases/download/8.0.25/machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz

## SDK 다운로드 - 윈도우
https://github.com/machbase/packages/releases/download/8.0.25/machbase-SDK-8.0.25.official-WINDOWS-X86-64-release.zip
```

해당 파일을 받은후 파일을 만들어 압축을 해제한다.
편의를 위해 machbase-sdk 폴더를 만들어 이동시킨후 압축을 푼다

```
cd /home/user
mkdir machbase-sdk
mv ./machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz ./machbase-sdk
cd machbase-sdk
sudo tar -zxf machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz 
```



