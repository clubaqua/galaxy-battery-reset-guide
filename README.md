# Samsung Galaxy S10 5G battery health reset — no root, no paid tools

**Authors / 공동 저자: ClubAqua & ChatGPT**

- ClubAqua: project initiative, hands-on testing and validation / 기획·실증 테스트 및 검증
- ChatGPT: collaborative troubleshooting, technical analysis and documentation / 공동 문제 해결·기술 분석 및 문서화
- First published / 최초 공개: 2026-11-27

[한국어 안내](#한국어)

## Verified case — 2026-11-27

A Galaxy S10 5G (SM-G977N), Android 12, build G977NKSU6HWD3, displayed a weak battery warning in Samsung Members after physical battery replacement. The following procedure reset the recorded battery age without rooting, factory reset, paid software or direct EFS modification. This is a single-device case study, not an official Samsung procedure or a universal compatibility claim.

### Procedure
1. Install Samsung Self Repair Assistant from a trusted source if available. Version 2.0.17 was among the versions tested; compatibility is not guaranteed.
2. Enable developer options and wireless debugging. The free open-source [App Manager](https://github.com/MuntashirAkon/AppManager) was used in wireless debugging mode to access the repair app's activity. Shizuku was also started during troubleshooting, but its necessity was not established.
3. In App Manager locate the package com.samsung.android.app.repaircal and inspect its activities. The ordinary launch initially reported an unsupported device. Access to the repair workflow was subsequently achieved; the exact successful activity launch was not independently recorded.
4. Select battery replacement/calibration. Use the full Data Matrix payload of the actual replacement part if supported, rather than a shortened serial. In this experiment an old genuine battery label was used with an aftermarket replacement; this is disclosed as an experimental deviation, not a recommendation to reuse identifiers or misrepresent a part. If the replacement cannot be validated, seek qualified service instead.
5. Confirm the calibration result. The app reported battery initialization complete.
6. **Power off completely**, disconnect USB, wait about one minute, then power on. This was the decisive step for the saved framework values in this case.
7. Reconnect ADB and run the read-only checks below. Repeat Samsung Members battery diagnostics. Disable debugging when finished.

```cmd
adb shell dumpsys battery | findstr /i "mSavedBattery"
adb shell cat /sys/class/power_supply/battery/battery_cycle
```

| Recorded value | Before | After full power cycle |
|---|---:|---:|
| mSavedBatteryAsoc | 71 | 100 |
| mSavedBatteryUsage | 144680 | 9 |
| battery_cycle | 1446 | 0 |
| mSavedBatteryMaxTemp | 755 | 755 |
| mSavedBatteryMaxCurrent | 5481 | 5481 |

Samsung Members diagnostic success was reported by the device owner. Before the full power cycle, the kernel cycle already read zero but the framework still reported ASOC 71 and usage 144680. SysDump Batterystats Reset did not resolve the warning. The standard adb cmd battery reset command only restores live battery reporting after simulation; it does not reset battery age.

**Safety:** Only consider calibration after an actual battery replacement. Reset counters do not prove real capacity, cell quality or safety. Do not modify charging limits, EFS files or hardware protection. Stop using a battery that swells, overheats or behaves abnormally. Other models and firmware are unverified. No unique device or battery identifiers or raw logs are published.

## 한국어

### 갤럭시 S10 5G 배터리 교체 후 수명 기록 초기화 실증 사례

검증 환경: SM-G977N, Android 12, G977NKSU6HWD3. 사제 배터리로 실제 교체한 뒤 삼성 멤버스에서 수명 약함 경고가 지속된 사례입니다. 루팅, 유료 프로그램, 공장 초기화, EFS 직접 수정 없이 해결했습니다.

1. 신뢰할 수 있는 경로에서 삼성 자가 수리 어시스턴트를 설치합니다. 2.0.17도 시험한 버전 중 하나이며 호환성은 보장되지 않습니다.
2. 개발자 옵션 및 무선 디버깅을 활성화하고 무료 App Manager를 무선 디버깅 모드로 설정합니다. 실험 중 Shizuku도 실행했으나 필수 여부는 확인되지 않았습니다.
3. App Manager에서 com.samsung.android.app.repaircal 패키지의 액티비티를 확인합니다. 일반 실행 시 미지원 기기 안내가 나왔으나 이후 수리 화면에 진입했습니다. 성공한 정확한 액티비티 실행 경로는 별도로 기록되지 않았습니다.
4. 배터리 교체/교정 메뉴에서 실제 교체 부품의 전체 Data Matrix 문자열을 사용합니다. 이번 실험에서는 제거한 정품 배터리 라벨을 사용했지만, 이는 일반 권장 절차가 아닙니다. 교체 부품을 인증할 수 없다면 전문 수리를 권장합니다.
5. 배터리 초기 설정 완료 메시지를 확인합니다.
6. **USB를 분리하고 전원을 완전히 종료한 뒤 약 1분 후 다시 켭니다.** 이번 사례의 결정적 단계였습니다.
7. 위 ADB 명령어로 수치를 확인하고 삼성 멤버스 자가진단을 다시 실행합니다. 작업 후 디버깅을 해제합니다.

검증 결과: ASOC 71 → 100, 누적 사용량 144680 → 9, 사이클 1446 → 0. 최대 온도 및 전류 기록은 유지됐습니다. 삼성 멤버스 정상화는 사용자 확인 결과입니다.

주의: ASOC 100은 초기화된 기록이며 실제 배터리 용량이나 안전성을 증명하지 않습니다. 실제 배터리 교체 없이 수명 기록을 초기화하거나 충전 보호 설정을 변경하지 마십시오. 다른 모델의 호환성은 미검증입니다. 개인정보, 기기 고유번호, 배터리 시리얼 및 원본 로그는 공개하지 않습니다.

## License / 라이선스
Documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Independent case study; not affiliated with Samsung.
