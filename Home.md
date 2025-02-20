# 개요
SCMI SMA-4k (SMA-4100R/SMA-4200R) APPLICATION과 PLC를 연동시켜주는 프로그램입니다.

## 지원 PLC 기종
* [Mitsubishi] MELSEC MxComponent
* [Mitsubishi] MELSEC McProtocol
* [Simens] S7
* (예정) LS XGT

## SMA-4k 통신 방법
TCP/IP Socket을 이용하여 데이터를 전송합니다. IP와 Port 넘버 (기본 127.0.0.1/50001)를 설정해야 합니다.

## Flags
* 측정 요청: PLC가 APP에게 측정을 요청합니다.
* Heartbeat: 타이머를 이용하여 ON/OFF를 toggle 합니다.
* 측정 시작: 측정을 시작하면 ON 됩니다.
* 측정 완료: 측정을 완료되면 ON 됩니다.
* OK: 양품 판정
* NG: 불량 판정
* ALARM: 판정 불가 - 측정 프로그램 이상
> NOTE: 측정 완료 시 OK/NG/ALARM 중 하나만 ON 됩니다.
* BUSY: 측정 시작 시 ON, 측정 종료 시 OFF 됩니다.

## 제어 시퀀스
1. 타이머를 이용 측정 요청 FLAG를 읽어 ON시 측정 실행
2. 모델넘버 READ (필수)
3. 제품정보 READ (선택 - 바코드, 리버전, 자동/수동 모드 등)
4. SMA-4k 측정 시작 메시지 전송 및 대기
5. 측정 완료 FLAG ON, OK/NG/ALARM FLAG 세트, 데이터 업로드
6. 초기 시퀀스로 복귀
