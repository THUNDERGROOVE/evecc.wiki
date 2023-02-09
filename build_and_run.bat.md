The example script below can be used to build your compiled.code file and run the game.
The script expects that you have at least generated your keys, dumped CCP's and setup a `patch.ini` file per the README.
```batch
@echo off
REM edit the variables below
SET PY_SRC=C:\path\to\crucible
SET EVECC_WD=C:\path\to\evecc\debug\
SET EVELOADER2_WD=C:\path\to\eveloader2\debug\

pushd %EVECC_WD%
evecc.exe compilecode -o compiled.code -I %PY_SRC%\carbon\client -I %PY_SRC%\carbon\common -I %PY_SRC%\eve\common -I %PY_SRC%\eve\client -I
COPY compiled.code "C:\ProgramData\eveloader2\script"
popd

copy %EVECC_WD%\ccp.keys.pub %EVELOADER2_WD%\patches
copy %EVECC_WD%\evecc.keys.pub %EVELOADER2_WD%\patches
del C:\ProgramData\eveloader2\bin\blue.dll

pushd %EVELOADER2_WD%
eveloader2.exe -h 10.24.1.1 -u groove -p password
popd
```