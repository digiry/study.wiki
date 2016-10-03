# 개요

Android Studio 설치 가이드를 정리합니다.

Android 개발자 사이트의 가이드 대로 진행하는 설치되지 않는 항목이 있어 다시 정리합니다.

사이트 : [Install Android Studio](https://developer.android.com/studio/install.html)

# 준비사항

1. [[필수 packages 설치|https://github.com/digiry/study/wiki/Install-android-studio-on-ubuntu-16.04-64bit#%ED%95%84%EC%88%98-package-%EC%84%A4%EC%B9%98]]
2. [[Android studio 설치 zip 파일로 설치|https://github.com/digiry/study/wiki/Install-android-studio-on-ubuntu-16.04-64bit#android-studio-%EC%84%A4%EC%B9%98-zip-%ED%8C%8C%EC%9D%BC%EB%A1%9C-%EC%84%A4%EC%B9%98]]

## 필수 package 설치

> Note: 개발자 사이트에서 가이드한 lib32bz2-1.0 package name 이 변경되어 설치되지 않아 아래 내용을 정리합니다.

`libbz2-1.0:i386` instead of `lib32bz2-1.0`

아래 명령으로 설치하였습니다.

`
sudo apt-get install lib32z1 lib32ncurses5 libbz2-1.0:i386 lib32stdc++6
`

## Android studio 설치 zip 파일로 설치

사이트 가이드대로 /usr/local 에 zip 파일을 압축해제 합니다.

`
sudo unzip android-studio-ide-145.3276617-linux.zip -d /usr/local
`