# 1. Git 설치 하기


# 2. curl.cmd 생성하기

vim 관리자 권한으로 열어서 저장.

위치 : C:\Program Files\Git\cmd
 
파일이름 : curl.cmd

파일 내용 :

@rem Do not use “echo off” to not affect any child calls.

@setlocal

 

@rem Get the abolute path to the parent directory, which is assumed to be the

@rem Git installation root.

@for /F “delims=” %%I in (“%~dp0..”) do @set git_install_root=%%~fI

@set PATH=%git_install_root%\bin;%git_install_root%\mingw\bin;%PATH%

 

@if not exist “%HOME%” @set HOME=%HOMEDRIVE%%HOMEPATH%

@if not exist “%HOME%” @set HOME=%USERPROFILE%

 

@curl.exe %*



# 3. 환경변수 추가
C:\Program Files\Git\cmd
C:\Program Files\Git\Mingw64\bin

cmd에서 curl-version 으로 확인 할 수 있다



# 4. Vundle 설치 
홈디렉토리로 돌아와서 (cd %USERPROFILE%)
git clone http://github.com/gmarik/vundle.git .vim/bundle/vundle.vim