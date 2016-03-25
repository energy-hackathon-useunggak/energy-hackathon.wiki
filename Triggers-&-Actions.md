#Triggers

## Date & Time
- 매 시간 `$minute`분
- 매 일 `$hour`시 `$minute`분
- 매 주 `$dayofweek`요일 `$hour`시
- 매 달 `$day`일 `$hour`시

## Usage(Watt)
`$minute` 분 동안, `$디바이스`의 `$(평균/합)`이 `$전력` `$(이상/미만)`일 때
- `$minute`: 숫자(분)
- `$디바이스`: 보유한 기기 목록
- `$(평균/합)`: 평균 || 합
- `$전력`: 숫자(Watt)
- `$(이상/미만)`: 이상 || 미만

## Weather (not MVP)

## Web Hook (not MVP)

#Actions

- `Device.on()`
- `Device.off()`
- `Device.toggle()`