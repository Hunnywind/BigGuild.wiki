# 설명
일반적인 게임의 대기상태. 거의 모든 씬에서 즉시 NormalScene으로 이동 할 수 있다.

## 구성요소
* GuildMemberManager: Member들이 무작위로 돌아다닌다. MapManager를 이용해서 충돌체크를 실행한다.
* MapManager: 타일맵을 불러와 화면에 출력한다.
* MenuLayer: Struct, Member, Mission 씬으로 이동하게 해준다.
